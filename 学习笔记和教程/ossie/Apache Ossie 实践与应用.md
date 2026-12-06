---
title: "Apache Ossie 实践与应用 - 手写语义模型、校验、转换与查询"
description: "Apache Ossie 动手实践：环境准备、YAML 语义模型编写、官方校验器与 Python SDK、与 dbt/Polaris 互转、Layer 2/3 查询写法、接入 AI Agent、常见坑与落地路线"
tags: [Apache, Ossie, 语义层, Semantic Layer, YAML, Python, dbt, Apache Polaris, AI-Agent]
created: 2026-12-06
---

# Apache Ossie 实践与应用

> 面向**要动手的工程师**。读完后你应该能：手写一个通过官方校验的 Ossie 语义模型，用 Python SDK 读写与校验文档，用官方转换器和 dbt/Polaris 互转，按 Layer 2/3 两种接口写查询，并把模型喂给 AI Agent。

> 配套笔记：[[Apache Ossie 入门与原理]] —— 概念、四层架构与治理背景。

---

## 目录

- [1. 环境准备](#1-环境准备)
- [2. 从最小模型开始](#2-从最小模型开始)
- [3. 手写一个完整模型](#3-手写一个完整模型)
- [4. 校验：官方 validator](#4-校验官方-validator)
- [5. Python SDK 读写](#5-python-sdk-读写)
- [6. 转换器：dbt / Polaris 等](#6-转换器dbt--polaris-等)
- [7. 查询：Layer 2 关系型接口](#7-查询layer-2-关系型接口)
- [8. 查询：Layer 3 宽表接口](#8-查询layer-3-宽表接口)
- [9. 本体层与映射文档实践](#9-本体层与映射文档实践)
- [10. 接入 AI Agent](#10-接入-ai-agent)
- [11. 合规测试与可移植性](#11-合规测试与可移植性)
- [12. 常见坑清单](#12-常见坑清单)
- [13. 落地路线建议](#13-落地路线建议)
- [14. 参考链接](#14-参考链接)

---

## 1. 环境准备

### 1.1 拉仓库

```bash
git clone https://github.com/apache/ossie.git
cd ossie
```

仓库结构（选读）：

| 目录 | 内容 |
|---|---|
| `core-spec/` | 核心规范：`spec.md`、`expression_language.md`、`relational_semantics.md`、`wide_table_semantics.md`、`spec_layers.md`，机器可读 schema `spec.yaml` / `ossie-schema.json` |
| `ontology/` | 本体规范 `ontology.md` + `ontology.json` / `mapping.json` |
| `python/` | Python SDK（`apache-ossie` 包，Pydantic v2） |
| `validation/` | `validate.py` 校验器 |
| `compliance/` | 合规测试：表达式用例、转换器可移植性 fixture、Layer 2/3 查询用例与 grader |
| `examples/` | 示例模型：`minimal.yaml`、`tpcds_semantic_model.yaml`、`people.*`、`flights.*`、`sap_business_partner.*` |
| `bi-sql-examples/` | 目标支持的 BI 工具生成的 SQL 形态样本 |
| `extensions/` | 方言与厂商 token 的社区注册表 |
| 转换器 | 独立仓库 `apache/ossie-converters` |

### 1.2 依赖

- Python **3.11+**
- `uv >= 0.9.0`（推荐）或 pip

```bash
# SDK 开发
cd python && uv sync
```

---

## 2. 从最小模型开始

官方 `examples/minimal.yaml` 全文（去掉许可头）：

```yaml
version: "0.3.0.dev0"
name: minimal
description: The smallest useful Ossie semantic model
datasets:
  - name: orders
    description: One row per order
    source: sales.public.orders
    primary_key: [order_id]
    fields:
      - name: order_id
        description: Unique order identifier
        expression:
          sql: order_id
        datatype: Integer
metrics:
  - name: order_count
    description: Number of orders
    expression:
      sql: COUNT(orders.order_id)
```

三个要点：

1. `version` 必填，且**只能是** `0.3.0.dev0`（schema 用 `const` 钉死，其它版本一律拒绝）。
2. 顶层**没有** `semantic_model` 包装 —— 旧版（0.2.x 开发快照）有，现在移除了，单模型直接放根上。
3. 指标写在**模型根**的 `metrics` 里 → 这是 **model-scoped metric**，引用字段必须写成 `orders.order_id`（多段名）。

---

## 3. 手写一个完整模型

目标：电商语义模型，含事实表 + 维度表、关系、两类作用域的指标、多方言表达式、AI 上下文。

```yaml
version: "0.3.0.dev0"
name: ecommerce_analytics
description: E-commerce sales and customer analytics

ai_context:
  instructions: "Use this model for analyzing sales trends, customer behavior, and product performance"
  synonyms: ["电商分析", "ecommerce"]
  examples: ["上月销售额", "各地区收入占比"]

datasets:
  # ---------- 事实表：订单 ----------
  - name: orders
    description: One row per order line
    source: sales.public.orders
    primary_key: [order_id]
    unique_keys:
      - [order_number]
    fields:
      - name: order_id
        description: 订单主键
        expression:
          sql: order_id
        datatype: Integer
      - name: order_number
        description: 业务订单号
        expression:
          sql: order_number
        datatype: String
      - name: customer_id
        description: 客户外键
        expression:
          sql: customer_id
        datatype: Integer
      - name: order_date
        description: 下单日期
        expression:
          sql: order_date
        datatype: Date
        dimension:
          is_time: true
      - name: created_at
        description: 审计时间戳，不参与时间轴
        expression:
          sql: created_at
        datatype: DateTime
        dimension:
          is_time: false        # 显式退出时间维度默认
      - name: amount
        description: 订单金额
        expression:
          sql: amount
        datatype: Decimal
      - name: email_normalized
        description: 归一化邮箱
        expression:
          sql: LOWER(email)
          nonportable_dialects:
            - dialect: SNOWFLAKE
              expression: LOWER(email)::VARCHAR
            - dialect: BIGQUERY
              expression: SAFE_CAST(LOWER(email) AS STRING)
    # 数据集级指标：只在本表内解析
    metrics:
      - name: total_amount
        description: 本表订单总额
        expression:
          sql: SUM(amount)
        datatype: Decimal
        ai_context:
          synonyms: ["订单总额", "sales"]

  # ---------- 维度表：客户 ----------
  - name: customers
    description: One row per customer
    source: crm.public.customers
    primary_key: [id]
    fields:
      - name: id
        expression:
          sql: id
        datatype: Integer
      - name: region
        description: 大区
        expression:
          sql: region
        datatype: String
      - name: signup_date
        expression:
          sql: signup_date
        datatype: Date
        dimension:
          is_time: true

# ---------- 关系：外键 ----------
relationships:
  - name: orders_to_customers
    from: orders          # 多方
    to: customers        # 一方
    from_columns: [customer_id]
    to_columns: [id]

# ---------- 模型级指标：跨数据集 ----------
metrics:
  - name: revenue_per_customer
    description: 每客户平均收入
    expression:
      sql: SUM(orders.amount) / COUNT(DISTINCT customers.id)
    datatype: Decimal
    ai_context:
      synonyms: ["客单价"]
      examples: ["客单价是多少？"]
```

### 3.1 写法要点

| 要点 | 规则 |
|---|---|
| `expression` | 必须有 `sql`（`OSSIE_SQL_2026` 可移植形式）或 `nonportable_dialects`，二者至少一个；两者都有时顶层 `sql` 权威。**注意方言列表写在 `expression` 内部**，不是字段的同级键 |
| `expression.sql` | **标量**表达式，不得含聚合；不得引用 source 的 measure 列 |
| 指标表达式 | 可以含聚合；数据集级用单段 field 名，模型级用 `dataset.field` |
| `primary_key` / `unique_keys` | 引用**字段名**，不是 source 列名；一个 key 里每个字段只能出现一次（大小写不敏感，所以 `[email, EMAIL]` 非法） |
| `from_columns` / `to_columns` | 引用**字段名**；两数组长度必须相等、顺序一一对应 |
| `datatype` vs `is_time` | 前者是值类型，后者是角色；`is_time` 缺省时按 `datatype` 推断，显式值优先 |
| `nonportable_extensions` | 厂商私有数据：`vendor_name` + `data`（必须是纯 JSON 值，日期/时间戳/非有限浮点会被拒） |

### 3.2 源码列名 ≠ 字段名（最容易错的地方）

假设 `orders` 的物理表列叫 `o_orderkey / o_custkey / o_totalprice`：

```yaml
datasets:
  - name: orders
    source: sales.public.orders
    fields:
      - name: order_id
        expression: { sql: o_orderkey }      # field 名 → 物理列
      - name: customer_id
        expression: { sql: o_custkey }
      - name: total_amount
        expression: { sql: o_totalprice }
relationships:
  - name: orders_to_customers
    from: orders
    to: customers
    from_columns: [customer_id]     # 字段名，不是 o_custkey
    to_columns: [id]
metrics:
  - name: total_revenue
    expression: { sql: SUM(orders.total_amount) }   # 字段名，不是 o_totalprice
```

编译回物理 SQL 时，引擎把 field 引用替换成其表达式：`SUM(orders.total_amount)` → `SUM(o_totalprice)`。

### 3.3 多方言与厂商扩展

```yaml
    - name: revenue
      expression:
        sql: SUM(order.sales) / COUNT(DISTINCT order.customer_id)
        nonportable_dialects:
          - dialect: BIGQUERY
            expression: SAFE_DIVIDE(SUM(order.sales), COUNT(DISTINCT order.customer_id))
```

> `nonportable_dialects` 里的非 `OSSIE_SQL_2026` 方言，对 Ossie 自身语义是**不透明**的，它们的价值在于保住转换器往返（converter round trip）不丢信息；Ossie 只用顶层的 `sql` 作为可移植形式。社区已登记的方言 token 见 `extensions/dialects.md`（ANSI_SQL、BIGQUERY、SNOWFLAKE、TRINO、POSTGRES、DAX、MDX、SIGMA、TABLEAU、THOUGHTSPOT、SPARQL、PYICEBERG …）。

厂商私有信息放 `nonportable_extensions`：

```yaml
nonportable_extensions:
  - vendor_name: DBT
    data:
      project_name: ecommerce
      models_path: models/semantic
```

---

## 4. 校验：官方 validator

`validation/validate.py` 校验 JSON Schema + 语义检查 + SQL 语法（用 sqlglot）。

```bash
# 在仓库根目录
uv run validation/validate.py examples/minimal.yaml

# 带可移植性报告
uv run validation/validate.py examples/tpcds_semantic_model.yaml --report

# 本体 / 映射文档要用对应 schema
uv run validation/validate.py examples/flights.yaml --schema ontology/ontology.json
uv run validation/validate.py examples/flights.mapping.yaml --schema ontology/mapping.json

# 不用项目环境（脚本自带 PEP 723 依赖头）
uv run --no-project validation/validate.py model.yaml
```

### 4.1 校验器做什么

1. **JSON Schema**：结构、类型、枚举；
2. **唯一性**：dataset / field / metric / relationship 名字不重复；key 声明不重复字段；
3. **关系引用有效性**：`from`/`to` dataset 存在、`from_columns`/`to_columns` 指向的字段存在、两侧**元数（arity）相等**；
4. **SQL 语法**：用 sqlglot 解析表达式；
5. **方言一致性与表达式纯度**：仅告警（GitHub issue #279）。

本体文档额外检查：概念/关系名唯一、前缀 IRI 合法、`extends`/`identify_by`/`roles` 能解析、EntityType/ValueType 的 extends 规则。

映射文档做**三方交叉校验**：映射声明的每个概念必须在本体中存在或为内置；每个 relationship 必须在该概念上声明（或通过 extends 继承）；每个 `dataset.field` 表达式引用的字段必须在语义模型中声明。

### 4.2 常用参数

| 参数 | 作用 |
|---|---|
| `--schema <file>` | 换 schema（默认 `core-spec/ossie-schema.json`） |
| `--vendor <name>` | 对指定厂商的 `nonportable_extensions` 调用该厂商自己的校验器（可重复）。厂商校验器需自行安装，如 `uv run --with <pkg> validation/validate.py --vendor THOUGHTSPOT model.yaml` |
| `--report` | 打印可移植性报告：多少 field/metric 有可移植 `sql`、多少只有其他方言、`nonportable_extensions` 占比 |
| `--` | 其后参数都当文件名（包括以 `-` 开头的） |

退出码：全部通过 0，有失败或参数/schema 非法 1；**告警不影响退出码**。

`--report` 输出很适合做体检：它直接告诉你"这个模型还有多少比例绑死在厂商方言上"。

---

## 5. Python SDK 读写

包名 `apache-ossie`，类 `OssieSemanticModel` / `OssieOntologyModel`，Pydantic v2 模型。

> **包还没发到 PyPI**（截至 2026-12，`pip install apache-ossie` 与 `apache-ossie-dbt` 在 PyPI 上均为 404）。目前只能从源码装。

```bash
# 方式一：从仓库目录做 editable 安装
git clone https://github.com/apache/ossie.git
pip install -e ./ossie/python

# 方式二：uv
cd ossie/python && uv sync
```

包名 `apache-ossie`（版本 `0.3.0.dev0`），导入名 `ossie`，依赖 `pydantic>=2.0` 与 `PyYAML>=6.0`，要求 Python 3.11+。

### 5.1 加载与校验

```python
from ossie import OssieSemanticModel

text = open("semantic_model.yaml", encoding="utf-8").read()
doc = OssieSemanticModel.from_ossie_yaml(text)   # 解析即校验

print(doc.name, len(doc.datasets))
for ds in doc.datasets:
    print(ds.name, [f.name for f in (ds.fields or [])])
```

`from_ossie_yaml` / `from_ossie_json` 比裸 `model_validate` 更严，会拒绝：

- 重复的 mapping key（含嵌套对象），避免"旧值被静默覆盖"；
- 属性被显式设为 `null`；
- 缺少 `version`（文档本身，或本体映射里内嵌的 `semantic_model`）；
- 非有限浮点、循环 YAML alias；
- `nonportable_extensions.data` 或本体 `annotations` 里出现 YAML 日期/时间戳/set/bytes/`!!omap`/`!!pairs` 等非 JSON 值，或非字符串 mapping key。

YAML alias、重复 merge 指令、merge 的显式覆盖都会被保留。诊断信息最多列出有限条路径并统计其余条数——修完列出的那些，再跑一次可能暴露更多。

### 5.2 构造与序列化

```python
from ossie import (
    OssieSemanticModel, OssieDataset, OssieField, OssieMetric,
    OssieExpression, OssieRelationship,
)

model = OssieSemanticModel(
    name="ecommerce_analytics",
    description="E-commerce analytics",
    datasets=[
        OssieDataset(
            name="orders",
            source="sales.public.orders",
            primary_key=["order_id"],
            fields=[
                OssieField(
                    name="order_id",
                    expression=OssieExpression(sql="order_id"),
                ),
            ],
            metrics=[
                OssieMetric(
                    name="total_amount",
                    expression=OssieExpression(sql="SUM(amount)"),
                ),
            ],
        ),
    ],
    relationships=[
        OssieRelationship(
            name="orders_to_customers",
            from_dataset="orders",   # 字段名是 from_dataset，别名是 "from"
            to="customers",
            from_columns=["customer_id"],
            to_columns=["id"],
        ),
    ],
    metrics=[
        OssieMetric(
            name="order_count",
            expression=OssieExpression(sql="COUNT(orders.order_id)"),
        ),
    ],
)

print(model.to_ossie_yaml())
print(model.to_ossie_json())
```

要点：

- 序列化时 `version` 排在最前；
- `to_ossie_yaml()` 默认 `by_alias=True, exclude_none=True`；
- `OssieSemanticModel` 与 `OssieOntologyModel` 都继承 `OssieDocument`（持有 `version` 与 `to_ossie_*`/`from_ossie_*`）；
- `model_config` 是 `frozen=True, extra="forbid"` —— 未知字段直接报错，拼错字段名会立刻暴露；
- **旧 API 已移除**：`OssieDocument(...)` / `OssieDocument.from_ossie_yaml(...)` → 换成 `OssieSemanticModel`。旧的 `semantic_model` 数组包装会被拒绝。

### 5.3 从旧版迁移到 0.3.0.dev0

| 旧写法 | 新写法 |
|---|---|
| `semantic_model: [ {...} ]` 包装 | 模型属性直接放根上，删掉 `semantic_model` |
| `custom_extensions` | 改名 `nonportable_extensions`；`data` 必须是对象（不是 JSON 字符串） |
| 根级 `dialects` / `vendors` | 删掉；方言信息放每个表达式的 `nonportable_dialects`，厂商信息放 `nonportable_extensions` |
| 表达式里的 `dialects` 键 | 0.3.0.dev0 改名为 `nonportable_dialects`（**在 `expression` 内部**，不是字段同级），旧名不被接受 |
| 指标引用 source 列 | 改为引用 field；source 列写 `source.column` |
| 模型级指标写单段名 | 必须 `dataset.field` |
| 一个文件多个模型 | 拆成多个文件，各自一个模型；**不要只取第一个，也不要覆盖原文件** |
| `version: 0.2.0.dev0` | 改 `0.3.0.dev0`（0.2.0 根本不存在正式发布） |

---

## 6. 转换器：dbt / Polaris 等

转换器在独立仓库 `apache/ossie-converters`（191+ commits），按厂商分子目录。

### 6.1 dbt（MetricFlow Semantic Interface）

```bash
# 同样还没发到 PyPI，从源码装
git clone https://github.com/apache/ossie-converters.git
pip install -e ./ossie-converters/dbt
# 或 uv add --editable ./ossie-converters/dbt
```

依赖：`apache-ossie>=0.3.0.dev0`、`metricflow>=0.213.0`、`sqlglot`、`jinja2`、`PyYAML`；CLI 入口 `ossie-dbt = ossie_dbt.cli:main`。

```bash
# dbt → Ossie
dbt parse                       # 产出 target/semantic_manifest.json
ossie-dbt msi-to-ossie -i target/semantic_manifest.json -o semantic_model.yaml
ossie-dbt msi-to-ossie -i target/semantic_manifest.json -o semantic_model.yaml --model-name my_project

# Ossie → dbt
ossie-dbt ossie-to-msi -i semantic_model.yaml -o semantic_manifest.json
```

Python API：

```python
from pathlib import Path
from ossie_dbt import MSIToOssieConverter, OssieToMSIConverter
from metricflow_semantics.model.dbt_manifest_parser import (
    parse_manifest_from_dbt_generated_manifest,
)

# dbt → Ossie
manifest = parse_manifest_from_dbt_generated_manifest(
    Path("target/semantic_manifest.json").read_text()
)
result = MSIToOssieConverter().convert(manifest, ossie_model_name="my_project")

for issue in result.issues:                       # 每个丢失都记在这里
    print(f"[warning] {issue.issue_type.value}: {issue.element_name}")

ossie_yaml = result.output.to_ossie_yaml()

# Ossie → dbt
import yaml
from ossie import OssieSemanticModel

document = OssieSemanticModel.model_validate(
    yaml.safe_load(Path("semantic_model.yaml").read_text())
)
result = OssieToMSIConverter().convert(document)
manifest_json = result.output.model_dump_json(by_alias=True, exclude_none=True, indent=2)
```

注意事项：

- 转换丢失的信息会记成 `ConverterIssue`（CLI 模式下打到 stderr 作为 warning，**文件照写**）—— CI 里要检查 stderr，别让静默丢指标；
- 一个 dbt semantic model → 一个 Ossie dataset；dbt manifest 里可以有多个 `semantic_models`；
- Ossie 输入必须是扁平根格式，不能有 `semantic_model` 包装；
- RATIO 指标会转成 `(numerator) / NULLIF(denominator, 0)`：MetricFlow 对分母为 0 的分组返回 NULL，Ossie 表达式保持同样语义，不把除零丢给引擎。

**已知的有损转换**（`ConverterIssue` 类型）：

| Issue 类型 | 原因 |
|---|---|
| `CONVERSION_METRIC_DROPPED` | Ossie 没有转化漏斗指标类型 |
| `PRIVATE_METRIC_DROPPED` | Ossie 没有可见性修饰符（private metric 被丢弃并逐一报告） |
| `NATURAL_ENTITY_DROPPED` | Ossie 没有自然键实体类型 |
| `CUMULATIVE_SEMANTICS_LOSS` | 窗口/粒度语义无法写进表达式字符串，只保留基础聚合 |
| `NON_PORTABLE_METRIC_SEMANTICS` | 用了 window / grain / offset / time-spine / 不可加维度 / 转化语义，指标被丢弃 |
| `AMBIGUOUS_REFERENCE_METRIC_DROPPED` | 同一 reference 下同一输入指标出现多次且过滤不同 → 引用有歧义；给每次出现起不同别名 |
| `CONSTANT_METRIC_SEMANTIC_MODEL_LOSS` | 常量指标（如 `SUM(1)`）没有列承载语义模型；manifest 里有多个时会记录，转回 dbt 时会被拒 |
| `AGG_TIME_DIMENSION_LOSS` | 派生/比率指标由聚合时间维度不同的简单指标构成，一个 Ossie 指标只能带一个 |

### 6.2 其它已有转换方向

`apache/ossie-converters` 目录（2026-12 快照）里可见到 30+ 个方向：ataccama、atlan、bigquery、celonis、cube、databricks、dbt、gooddata、hex、holistics、honeydew、lightdash、linkml、microsoft、nvidia、omni、ontology、owl、orionbelt、palantir、polaris、rdfs、relationalai、salesforce、shacl、sigma、slayer、snowflake、solid、tableau、thoughtspot、wisdom / wisdom-semantic-view。

另有 `interop/`（转换器互操作测试）与 `test_support/`。

主仓库内的参考转换器：dbt Semantic Layer ↔ OSI、Apache Polaris（已合并）、Apache Spark（评审中）、Apache Iceberg 表达式方言（提案讨论中）。

---

## 7. 查询：Layer 2 关系型接口

把模型的 dataset 当成**带度量的 SQL 关系**，度量用 `AGG()` 求值。

```sql
SELECT o.region,
       AGG(o.total_revenue),
       AGG(s.ticket_count),
       AGG(o.total_revenue) / AGG(s.ticket_count) AS revenue_per_ticket
FROM model.orders o
JOIN model.support s ON o.customer_id = s.customer_id
WHERE o.order_date >= DATE '2025-01-01'
GROUP BY o.region
ORDER BY AGG(o.total_revenue) DESC;
```

要点：

- 消费者把 `SUM(x)` 换成 `AGG(x)`，其余 SQL 照写；
- 度量在**自己的源行**上求值，join 不会放大（无 fan-out / chasm trap）；
- `WHERE` / `GROUP BY` 像普通聚合一样切片，可作用在任何字段上（不必是 join key）；
- 工具侧需要能发现模型的表、度量、关系（discovery 机制由接口规范定义）；
- **Layer 2 不做自动 join 解析**，join 类型与过滤传播由工具决定。

消费者义务（规范要求）：写 `AGG(name)` 而非裸聚合，生成 SQL 时保留该形式。

---

## 8. 查询：Layer 3 宽表接口

面向 Agent / ad-hoc 查询：给维度、指标、过滤器，引擎解 join。

```json
{
  "dimensions": ["customers.region"],
  "metrics": ["orders.total_revenue", "returns.total_returns"]
}
```

- 引用形式：`dataset.field`、`dataset.metric`（数据集级）、`metric`（模型级）；
- 至少要有一个 dimension 或 metric；
- 引擎内部降级到 Layer 2：每个 metric 一条分支 → `LEFT JOIN` 到共享维度 → `FULL JOIN` 回来；
- 空输入语义：`SUM` → `NULL`，`COUNT(*)` → `0`；
- 只支持"共享维度"路径；歧义场景**报错不猜**；
- 这是逻辑接口，**不是 SQL relation**，返回行的分组取决于请求了哪些 metric；
- 传输语法（binding）不在本规范内，JSON 是一种，未来可能做 SQL table function。

---

## 9. 本体层与映射文档实践

三个文件构成一组：

```text
people.ontology.yaml        # 概念层：Employee / Department / ExitEvent ...
people.semantic_model.yaml  # 物理层：HR 表的语义模型
people.mapping.yaml         # 映射：把两者对上
```

### 9.1 本体文档要点

```yaml
version: "0.3.0.dev0"
name: people
ontology:
  - concept: EmployeeNumber
    type: ValueType            # ValueType 带语义的数据类型
    extends: [String]

  - concept: EmploymentStatus
    type: ValueType
    extends: [String]
    requires:
      - "EmploymentStatus == 'ACTIVE' OR EmploymentStatus == 'ON_LEAVE' OR EmploymentStatus == 'TERMINATED'"

  - concept: Employee
    type: EntityType
    identify_by: [nr]
    relationships:
      - name: nr
        roles:
          - concept: EmployeeNumber
        multiplicity: OneToOne
        verbalizes:
          - "{Employee} is identified by {EmployeeNumber}"
```

- `identify_by`：唯一标识该概念对象的关系；
- `requires`：约束表达式（人口约束）；
- `derived_by`：派生规则，可递归（示例里的 `reports_up_to` 管理链）；
- `verbalizes`：自然语言模板，用于把关系渲染成句子（给 LLM 用）；
- **ring relationship**：`Employee` 同时扮演被管理者与管理者两个角色，用角色名 `manager` 区分。

### 9.2 映射文档要点

```yaml
version: "0.3.0.dev0"
name: people_mapping
ontology_ref:
  name: people
  iri: ./people.ontology.yaml
semantic_model_ref:
  name: people_hr
  iri: ./people.semantic_model.yaml
concept_mappings:
  - concept: Employee
    object_mappings:
      - referent_mappings:
          - relationship: nr
            expression: "EMPLOYEE.EMPLOYEE_ID"
    link_mappings:
      - object_mapping:
          referent_mappings:
            - relationship: nr
              expression: "EMPLOYEE.EMPLOYEE_ID"
        children:
          - relationship: works_in
            object_mapping:
              concept: Department
              referent_mappings:
                - relationship: code
                  expression: "EMPLOYEE.DEPARTMENT_CODE"
          - relationship: reports_to          # ring 关系
            object_mapping:
              concept: Employee
              referent_mappings:
                - relationship: nr
                  expression: "EMPLOYEE.MANAGER_ID WHERE ( EMPLOYEE.MANAGER_ID IS NOT NULL )"
```

- `object_mappings`：概念 ←→ 数据实体的**同一性**映射；
- `link_mappings`：概念之间**关系**的映射，`children` 表达嵌套角色；
- 表达式里可以带 `WHERE` 过滤（例如没有上级的人不生成 `reports_to` 边）；
- 映射文档校验时会与本体、语义模型交叉核对。

---

## 10. 接入 AI Agent

Ossie 对 AI 的支持是**规范原生**的，不需要额外机制：

### 10.1 用 `ai_context` 携带业务口径

```yaml
ai_context:
  instructions: "计算收入时排除测试订单（order_status = 'TEST'）"
  synonyms: ["GMV", "成交额", "revenue"]
  examples: ["上周华东区 GMV 环比多少？"]
```

挂在**模型 / dataset / field / metric** 四个层级都可以。模型级给全局指令，指标级给具体口径。

### 10.2 把模型作为 Agent 的"工具契约"

```text
Agent
  ├── 读取 Ossie 模型 → 得到 datasets / relationships / metrics
  ├── 按 Layer 3 提交查询：{"dimensions": [...], "metrics": [...]}
  └── 或按 Layer 2 生成带 AGG() 的 SQL
```

这条路径的价值：**Agent 不再需要自己猜"churn 是哪张表"**，因为模型里已经声明了 `churn_rate` 这个指标和它依赖的字段。

### 10.3 推荐的 prompt 骨架

```text
你被授予一个 Apache Ossie 语义模型（见 <model>）。
规则：
1. 只使用模型中声明的 dataset、field、metric。
2. 提问涉及指标时，直接使用同名 metric，不要自行拼聚合。
3. 需要跨数据集时，走 relationships 声明的 join 路径。
4. 输出 SQL 时，度量一律用 AGG(metric_name)。
5. 语义不确定时，引用 metric 的 description 与 ai_context.synonyms 判断，不要猜字段名。
```

---

## 11. 合规测试与可移植性

`compliance/` 目录是判定"实现是否合规"的基线：

| 子目录 | 内容 |
|---|---|
| `expressions/` | 合法 / 非法的表达式用例 |
| `portability/` | 转换器可移植性 fixture + grader |
| `query/` | Layer 2 查询用例 |
| `wide_table/` | Layer 3 宽表查询用例 |

`bi-sql-examples/` 收录目标支持的 BI 工具生成的 SQL 形态，用来反推"现实世界的 BI 会写出什么形状的 SQL"。

对使用者的实际用法：**拿自己的模型跑一遍 validator + `--report`**，看可移植形式覆盖率和厂商扩展占比。扩展占比高 = 被锁在某个厂商生态里。

---

## 12. 常见坑清单

| # | 坑 | 后果 | 正解 |
|---|---|---|---|
| 1 | 指标里写 source 列名 `SUM(orders.o_totalprice)` | 校验失败 / 语义错误 | 写 field 名 `SUM(orders.total_amount)`；确需 source 列时数据集级写 `SUM(source.o_totalprice)` |
| 2 | 模型级指标用单段名 `SUM(total_amount)` | 失败 | 必须 `dataset.field` |
| 3 | `primary_key` 写物理列名 | 关系对不上 | key 只认 field 名 |
| 4 | 同一个 key 里字段重复 `[email, EMAIL]` | 失败（大小写不敏感，等于重复） | 每个 key 字段只写一次 |
| 5 | `from_columns` / `to_columns` 长度不等 | 失败 | 复合外键要一一对应、等长 |
| 6 | 表达式里写聚合到 field 层 | 失败 | field 是标量表达式；聚合只能出现在 metric |
| 7 | 顶层 `semantic_model` 包装 | 拒绝加载 | 扁平根结构 |
| 8 | `version: 0.2.0.dev0` | 拒绝加载 | `0.3.0.dev0` |
| 9 | `custom_extensions` | 拒绝加载 | `nonportable_extensions` |
| 10 | 误以为加了个 `nonportable_dialects` 就等于支持该方言查询 | 期望落空 | dialect 只影响**声明**；查询只认 `OSSIE_SQL_2026` |
| 11 | 把方言列表写在字段同级（`dialects:` 与 `expression:` 平级） | schema 拒绝 | 方言列表在 `expression` 内部，键名 `nonportable_dialects` |
| 12 | 用 `SUM(a)/COUNT(b)` 期望整数除法 | 结果差 1 | `/` 是真除法，`5/2 = 2.5` |
| 13 | `ROUND` 期望银行家舍入 | 结果不一致 | 规范是 half away from zero |
| 14 | 审计时间戳 `created_at` 意外进时间轴 | 时间分组异常 | 显式 `dimension.is_time: false` |
| 15 | 以为 Layer 2 会自动解 join | 查询写不出来 | 自动 join 是 Layer 3 的事 |
| 16 | 转换器 warning 不看 stderr | 静默丢指标 | CI 里检查 stderr |

---

## 13. 落地路线建议

**Phase 0 — 观察（现在就能做）**
- 用 validator 把现有 dbt Semantic Layer 模型转成 Ossie，跑 `--report` 看可移植性；
- 对比"同一指标在 Snowflake / dbt / 你的 BI 里定义几套"，量化语义漂移成本。

**Phase 1 — 单向事实来源**
- 选一个业务域（销售/客服），把 Ossie 模型作为**语义单一事实来源**；
- 用 `ossie-dbt msi-to-ossie` 或手写维护一份，CI 里跑 validator；
- BI/查询侧仍走各自工具，但口径引用 Ossie 里的 metric 名。

**Phase 2 — 双向交换**
- 引入转换器，把 Ossie 模型分发到多个消费端（dbt、Polaris、BI）；
- 本体层（Layer 4）落地，把"客户/订单"这类概念从物理表名里解耦。

**Phase 3 — 查询一致性（待 Layer 2/3 稳定）**
- 用 `AGG()` 接口接 BI 与 Agent，把"指标值不一致"从治理问题变成协议保证；
- Agent 走 Layer 3 声明式查询，降低幻觉。

**别做的事**
- 不要把 `0.3.0.dev0` 写进需要 SLA 的生产链路；
- 不要在没有 `version` 固定的前提下写大量 YAML（破坏性变更会来）。

---

## 14. 参考链接

- 官网：https://ossie.apache.org/
- 主仓库：https://github.com/apache/ossie
- 转换器：https://github.com/apache/ossie-converters
- 核心规范：https://github.com/apache/ossie/blob/main/core-spec/spec.md
- 表达式语言：https://github.com/apache/ossie/blob/main/core-spec/expression_language.md
- 关系型接口：https://github.com/apache/ossie/blob/main/core-spec/relational_semantics.md
- 宽表接口：https://github.com/apache/ossie/blob/main/core-spec/wide_table_semantics.md
- 本体规范：https://github.com/apache/ossie/blob/main/ontology/ontology.md
- 校验器：https://github.com/apache/ossie/blob/main/validation/README.md
- 示例：https://github.com/apache/ossie/tree/main/examples
- dbt 转换器：https://github.com/apache/ossie-converters/tree/main/dbt

---

## 相关笔记

- [[Apache Ossie 入门与原理]] —— 概念、四层架构、治理与路线图
