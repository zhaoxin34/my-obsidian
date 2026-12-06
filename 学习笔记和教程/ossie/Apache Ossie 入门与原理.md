---
title: "Apache Ossie 入门与原理 - 语义元数据交换标准"
description: "Apache Ossie（孵化中）是什么、解决什么语义漂移问题、四层规范架构（模型定义 / 关系型查询 / 宽表查询 / 本体）、模型格式与表达式语言、治理现状与路线图"
tags: [Apache, Ossie, OSI, 语义层, Semantic Layer, 语义元数据, 数据标准, Open Semantic Interchange]
created: 2026-12-06
---

# Apache Ossie 入门与原理

> 面向**数据/数仓工程师与技术决策者**。读完后你应该能：说清 Ossie 解决的是哪一层问题，看懂一个 Ossie 语义模型文件，理解它与 dbt Semantic Layer、Apache Polaris、MetricFlow 等方案的关系，并判断它现在能不能进生产。

> 版本说明：本文基于 **Ossie `0.3.0.dev0`**（未发布开发版，规范仍在变，官方明确"不要在生产中依赖此版本"）与 Apache Incubator 提案页（2026 年 12 月读取）。

---

## 目录

- [1. 一句话定位](#1-一句话定位)
- [2. 它要解决的问题：语义漂移](#2-它要解决的问题语义漂移)
- [3. 起源与现状](#3-起源与现状)
- [4. 四层规范架构](#4-四层规范架构)
- [5. Layer 1：模型格式](#5-layer-1模型格式)
- [6. Layer 1：可移植表达式语言 OSSIE_SQL_2026](#6-layer-1可移植表达式语言-ossie_sql_2026)
- [7. Layer 2：关系型查询接口与 AGG()](#7-layer-2关系型查询接口与-agg)
- [8. Layer 3：宽表查询接口](#8-layer-3宽表查询接口)
- [9. Layer 4：本体层](#9-layer-4本体层)
- [10. AI 语义上下文：ai_context](#10-ai-语义上下文ai_context)
- [11. 治理：Apache 方式与路线图](#11-治理apache-方式与路线图)
- [12. 与相关方案的关系](#12-与相关方案的关系)
- [13. 成熟度判断与风险](#13-成熟度判断与风险)
- [14. 一分钟总结](#14-一分钟总结)
- [15. 参考链接](#15-参考链接)

---

## 1. 一句话定位

**Apache Ossie 是一份"语义元数据交换"的规范，不是运行时系统。**

它定义一套厂商中立的 JSON/YAML 格式，用来表达业务指标（metrics）、维度（fields/dimensions）及其关系，让分析、AI、BI 工具之间能交换"这段数据到底是什么意思"，而不是只交换"这段数据长什么样"。

> Apache Ossie (incubating) is an industry-wide specification effort to standardize how we exchange semantic metadata across analytics, AI and BI platforms, providing a vendor neutral, single source of truth for semantic data.
> —— ossie.apache.org

它是**规范 + 参考实现（Python SDK、转换器、校验工具）**，不是一个能直接部署的查询引擎。真正干活的引擎（Snowflake Semantic View、Dremio、dbt MetricFlow、Looker…）是它的实现方。

---

## 2. 它要解决的问题：语义漂移

### 2.1 数据栈的现状

历史上行业擅长"搬运数据"（syntax interop），但不擅长"保住含义"（semantic interop）：

- 一张表的 `id` 在另一张表里叫 `purchase_number`；
- `profit` 在销售语境是毛利，在财务语境是利润，在研发语境是 overhead；
- 同一个业务概念「月活跃用户」在 5 个工具里有 5 套定义。

提案页把这称为 **semantic drift（语义漂移）**，并把它类比为数据领域的 **"巴别塔化"**。

### 2.2 三个立论支柱

| 支柱 | 论证 |
|---|---|
| **手工映射必然崩塌** | 实体关系随系统数量**平方级**增长。销售库的 `Customer_Code` ↔ 客户库的 `Id`，每加一个实体/服务就要多一批映射，且必须人工标注。 |
| **AI 需要确定性** | LLM 擅长语法不擅长业务逻辑。问"Q3 流失率"，库里可能有 `cancellations`、`churn_final`、`user_dropouts` 三张表，没有语义标准时 Agent 只能猜 → "幻觉"的业务逻辑。 |
| **数据主权与去围墙** | 专有语义格式是平台的锁定机制。业务逻辑困在某家 BI 的私有层里，换厂商就是千万级迁移工程。 |

### 2.3 与 schema mapping 的区别

Ossie 的路线**不是**做字段级点对点翻译，而是：

- **标准化本体（ontology）+ 去中心化**：系统直接读源端的语义元数据，而不是维护一堆两两映射；
- **可组合**：模型可组合、可组合出跨数据集的指标。

---

## 3. 起源与现状

| 时间 | 事件 |
|---|---|
| 2025-09 | Snowflake、Salesforce、dbt Labs 等发起 **Open Semantic Interchange (OSI)** 计划 |
| 2025-11 | 仓库开放，Apache-2.0 许可，CONTRIBUTING.md + 行为准则 |
| 2026-06 | Jean-Baptiste Onofré（Dremio，Apache Polaris 孵化主导者）向 Apache 孵化器提案，投票通过 |
| 2026-07 | 以 **Apache Ossie** 之名进入 Apache Incubator（改名原因：OSI 与 Open Source Initiative 等重名） |
| 2026-09~12 | 规范推进至 `0.3.0.dev0`；转换器仓库 `apache/ossie-converters` 独立成仓；Python SDK、校验工具、compliance 测试陆续就位 |

**社区现状**（来自提案页）：50+ 参与组织、100+ commits、35+ merged PR、GitHub 上 76+ 设计讨论；贡献者来自 Snowflake、Salesforce、Databricks、dbt Labs、AtScale、Atlan、RelationalAI、ThoughtSpot、GoodData、Hex 等。核心开发团队来自 **Snowflake、Dremio、dbt Labs** 三家。

**五个工作组**：Metric Language、Composability、Catalog、Ontology、Sync API。

**治理**：规范变更走公开流程，最少 7 天讨论期，+1/0/-1 投票，绑定投票归 TSC。

---

## 4. 四层规范架构

Ossie 按"层"组织，**每层可独立采用**。这是理解 Ossie 最重要的结构。

```mermaid
graph TD
    A["Layer 4 本体 Ontology<br/>概念/知识图谱/更高阶语义"] --> B["Layer 3 宽表查询接口<br/>声明式：dimensions+metrics+filter<br/>引擎负责 join"]
    B --> C["Layer 2 关系型查询接口<br/>SQL 原生 + AGG() 度量<br/>无 fan-out / chasm trap"]
    C --> D["Layer 1 模型定义<br/>模型格式 + OSSIE_SQL_2026 表达式"]
    D --> E["物理表 / 视图"]
```

| Layer | 名称 | 角色 | 状态 |
|---|---|---|---|
| 1 | Model Definition | 模型格式（`spec.md`）+ 可移植表达式语言（`expression_language.md`） | 规范核心 |
| 2 | Relational Query Interface | 把模型暴露为 SQL 关系，用 `AGG()` 求值度量 | draft |
| 3 | Wide Table Query Interface | 声明式查询：给维度、指标、过滤器，引擎自己解 join | draft |
| 4 | Ontology | 高阶语义与知识图谱概念（接近 OWL / (Py)Rel / Legend） | 独立工作流 |

关键区分（Layer 1 明确强调）：

- **Declaration（声明）**：用表达式定义"模型是什么"；
- **Querying（查询）**：针对已声明模型求值并返回行。

写进表达式 `nonportable_dialects` 的某个方言**不代表** Ossie 支持用该方言查询；`OSSIE_SQL_2026` 是唯一被本规范定义语义的可移植方言。

---

## 5. Layer 1：模型格式

### 5.1 文档结构

**一个 JSON/YAML 文档 = 一个语义模型**（`0.3.0.dev0` 起为扁平结构，不再有 `semantic_model` 数组包装）。

顶层字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| `version` | 是 | 规范版本，如 `0.3.0.dev0` |
| `name` | 是 | 模型唯一标识 |
| `description` | 否 | 人类可读描述 |
| `ai_context` | 否 | 给 AI 工具的额外上下文 |
| `datasets` | 是 | 逻辑数据集（事实表/维度表） |
| `relationships` | 否 | 数据集之间的连接（外键约束） |
| `metrics` | 否 | 模型级指标（跨数据集） |
| `nonportable_extensions` | 否 | 厂商私有属性 |

### 5.2 四个核心对象

```mermaid
graph LR
    M["模型 Model"] --> D["数据集 Dataset<br/>= 逻辑表"]
    D --> F["字段 Field<br/>= 维度 / 行级属性"]
    D --> DM["数据集级指标<br/>Metric"]
    M --> R["关系 Relationship<br/>from/to + 外键字段"]
    M --> MM["模型级指标<br/>Metric"]
    DM -.命名空间.-> F
    MM -.通过关系跨数据集.-> DM
```

- **Dataset（数据集）**：`name`、`source`（物理表/视图 `db.schema.table` 或查询）、`primary_key`、`unique_keys`、`fields`、`metrics`、`description`、`ai_context`。
- **Field（字段/维度）**：`name`、`expression`（必填）、`dimension.is_time`、`datatype`、`label`、`display_name`、`description`、`ai_context`、`extended_metadata`。
- **Relationship（关系）**：`name`、`from`（多方）、`to`（一方）、`from_columns`、`to_columns`（**引用 field 名，不是 source 列名**），可选 `cardinality`（`ManyToOne` 默认 / `OneToMany` / `OneToOne`，仅信息性，不隐含外键约束、join 类型或过滤传播，不支持多对多），支持复合键。
- **Metric（指标）**：分两级；字段与数据集级指标同名空间，二者不可重名。

`extended_metadata` 放"不影响查询结果"的元数据：field 侧 `default_aggregation`（sum/avg/min/max/count/count_distinct/median/stddev/variance/none）、`default_time_granularity`、`hidden`、`group_labels`；metric 侧 `desired_direction`（higher_is_better/lower_is_better/neutral）、`hidden`、`group_labels`。

### 5.3 指标的两级作用域（最容易踩坑的地方）

| | Dataset-scoped（`datasets[].metrics`） | Model-scoped（模型根 `metrics`） |
|---|---|---|
| 表达式可引用 | 本数据集的 field（单段名 `field`）；本数据集 source 的列（`source.column`）；`AGG(source.measure)` | 任意数据集的 field（多段名 `dataset.field`）；`AGG(dataset.metric)` |
| 是否跨数据集 | 否 | 是（经由 relationships） |
| 被引用时写成 | `dataset_name.metric_name` | `metric_name` |

`0.3.0.dev0` 的破坏性变更把"引用 field"和"引用 source 列"严格区分开了：

- `SUM(orders.o_totalprice)` ❌ —— `o_totalprice` 是 source 列不是 field；
- `SUM(orders.total_usd)` ✅ —— field；
- 数据集级指标里 `SUM(source.o_totalprice)` ✅；
- 模型级指标里 `SUM(total_usd)` ❌ —— 必须写成 `SUM(orders.total_usd)`。

### 5.4 数据类型与时间角色

`datatype` 描述**值类型**：`String / Integer / Decimal / Float / Boolean / Date / Time / DateTime / DateTimeTz / Opaque`。

`dimension.is_time` 描述**角色**（是否时间维度），与 `datatype` 相互独立。规则：

- 未显式设置时，`datatype` ∈ {Date, Time, DateTime, DateTimeTz} → `is_time` 默认 `true`，否则 `false`；
- 显式值优先。审计列 `created_at` 想退出时间轴，就显式写 `is_time: false`。

---

## 6. Layer 1：可移植表达式语言 OSSIE_SQL_2026

### 6.1 基本设定

- 基于 **ANSI SQL:2003 Core**（ISO/IEC 9075-2:2003），另加可选特性 T612：聚合的 `FILTER (WHERE ...)`。
- 标识符遵循 SQL 惯例：`dataset.field` 多段命名；未加引号的大小写不敏感；加引号则大小写敏感（ANSI 行为）；标识符长度上限 128 字符。
- 名字空间有三处：模型级、dataset 级、field 表达式作用域。**同一 dataset 内 field 名与 dataset-scoped metric 名共享一个命名空间，不能重名。**
- 标识符引号用双引号（ANSI），其他数据库的转义差异由方言扩展处理。

### 6.2 关键语义（0.3.0.dev0 破坏性变更）

- `ROUND(x, d)` 采用 **half away from zero**（远离零四舍五入）；
- `/` 是 **真除法**：`5 / 2 = 2.5`。

这两条此前未规定，各引擎默认值不同，**引擎若默认不同必须求值成等价表达式**。

### 6.3 声明 vs 查询（再强调）

表达式语言只管**声明模型**（指标、字段、过滤谓词怎么定义），不管查询接口。加一个方言 ≠ 支持用该方言查询。

---

## 7. Layer 2：关系型查询接口与 AGG()

### 7.1 动机

普通 SQL 无法保证度量正确性：

- **fan-out（扇出）** 与 **chasm trap（沙坑陷阱）**：join 后 `SUM` 重复计数；
- 不同工具各算各的，同一指标结果不一致。

### 7.2 机制

把 Ossie 模型的 dataset 暴露为**带度量的 SQL 关系**，度量用 `AGG()` 求值：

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

保证：

- **G1**：度量在自己的源行上求值，`WHERE`/`GROUP BY` 正常切片；
- **G2**：多对多 join 不会放大任何一侧的度量。

理论基础是 Hyde & Fremlin 的 *Measures in SQL*（arXiv:2406.00251）。

**不覆盖**：自动 join 解析（属于 Layer 3）、过滤传播策略。

---

## 8. Layer 3：宽表查询接口

面向**没有自己数据模型的 Agent / ad-hoc 查询 / BI 工具**。查询只声明维度、指标、过滤器，引擎负责选 join 路径与顺序。

```json
{
  "dimensions": ["customers.region"],
  "metrics": ["orders.total_revenue", "returns.total_returns"]
}
```

- 逻辑上是一张**宽表**（每个 field 和 metric 一列），但**不是 SQL relation**，返回的分组取决于请求了哪些 metric；
- 降级（lowering）到 Layer 2：每个 metric 一条分支，各自 LEFT JOIN 到共享维度，再 FULL JOIN 回来；
- 空输入语义：`SUM` 空输入为 `NULL`，`COUNT(*)` 为 `0`；
- 当前版本只覆盖**共享维度**场景（star schema、多事实表共享维度）；歧义场景**报错而不是猜**。

---

## 9. Layer 4：本体层

本体层描述"企业里的概念"，独立于物理表结构。

- **ConceptType** 两类：
  - `EntityType`：真实世界概念，需要靠其他信息引用（如 Person 可由 SSN 或邮箱引用）；
  - `ValueType`：带语义的数据类型（如"社会保障号 = 恰好 9 位的正整数"）。
- 内置概念：`Any / Boolean / Date / DateTime / Decimal / Float / Integer / String`。
- 关系多重性：`ManyToOne`（后一个角色由前一个唯一决定）、`OneToOne`。
- 概念字段：`concept`、`type`、`description`、`extends`（父类型）、`derived_by`（派生规则，支持递归）、`identify_by`、`requires`（约束表达式）、`relationships`、`iri`。
- 关系支持 **ring relationship**（同一概念扮演两个角色，用角色名区分，如 Employee 的 `manager`）、`verbalizes`（自然语言模板）、`derived_by` 的 base-case / recursive-case 形式。
- **Mapping 文档**：把本体（概念层）与语义模型（物理层）连起来，用 `referent_mappings` / `link_mappings` / `object_mappings` 描述对应关系。

这一层解决的是**概念互操作**（不同模型用不同名字描述同一业务概念），而 Layer 1 解决的是**结构互操作**。

---

## 10. AI 语义上下文：ai_context

每个模型/数据集/字段/指标都可以带 `ai_context`，两种形态：

```yaml
ai_context:
  instructions: "Use this model for sales analysis"
  synonyms: ["orders", "purchases", "sales"]
  examples: ["Show total sales last month", "What's the revenue by region?"]
```

或简单字符串：`ai_context: "orders, purchases, sales"`。

这是 Ossie 面向 AI Agent 的直接抓手：**把业务口径、别名、示例问题随模型一起分发**，避免 Agent 靠猜。

---

## 11. 治理：Apache 方式与路线图

### 11.1 治理

Apache-2.0 许可，公开 CONTRIBUTING.md 与行为准则；规范变更最少 7 天讨论窗口 + +1/0/-1 投票，绑定投票归 TSC。孵化期承诺继续扩大贡献者来源（good first issue、onboarding workshop、contributor sprint，参考 Apache Polaris 的做法）。

### 11.2 路线图（社区讨论归纳）

当前工作组：

1. **Metric Semantics & Core Semantic Model** —— 不同粒度的度量、过滤、聚合语义、metric 之间的关系（当前模型对 grain 表达不足）；
2. **Catalog Integration & Semantic Services** —— 语义模型要可发现、可治理、可共享（对应 Sync API 工作组）；
3. **Ontology & Semantic Interoperability** —— 概念层与物理层解耦。

未来方向：数据集抽象与逻辑建模、语义查询语言与参考引擎、SQL 方言与执行边界、维度/层级/时间语义、AI 相关议题。

---

## 12. 与相关方案的关系

| 方案 | 定位 | 与 Ossie 的关系 |
|---|---|---|
| **dbt Semantic Layer / MetricFlow** | 商业语义层 + 引擎 | MetricFlow 已能直接消费 Ossie 模型作为原生 YAML 的替代；dbt 转换器已在 `ossie-converters` |
| **Apache Polaris** | Iceberg 的 Iceberg REST Catalog，多表联邦治理 | Polaris 转换器已合并；Ossie 长期愿景是让 Polaris 成为语义元数据的登记处 |
| **Looker / Cube / Malloy / AtScale** | 各家语义层 / BI | 各家都是实现方；AtScale、Malloy、Denodo 的人参与表达式语言 WG；Cube/Thoughtspot 有转换器 |
| **Palantir Foundry / Goldman Legend / RelationalAI** | 本体/知识图谱语义层 | Ossie Layer 4 明确对标这些方案 |
| **OpenLineage / DataHub** | 数据血缘与元数据目录 | 互补：Ossie 管"含义"，它们管"血缘与目录"；Catalog 工作组负责对接 |
| **Apache Iceberg / Spark** | 表格式 / 计算引擎 | Ossie 不与之竞争，计划提供 Iceberg 表达式方言提案与 Spark 转换器（评审中） |
| **DBT MetricFlow / Semantic View** | 同上 | 见上 |

**一句话**：Ossie 想当的是**语义层的"HTTP 语义"**——大家保留各自引擎，但交换语义时用同一套格式。

---

## 13. 成熟度判断与风险

**成熟度**
- 规范核心（Layer 1）已相当完整且可读，但版本号 `0.3.0.dev0` 且官方明确 schema 会变。
- Layer 2 / Layer 3 均为 **draft**。
- Layer 4 本体层是独立工作流，示例丰富但采用度有限。
- 生态已有 30+ 个转换器方向（dbt、GoodData、Polaris、Salesforce、Snowflake、Sigma、Tableau、Cube、Lightdash、Hex、Palantir、RelationalAI、OWL、LinkML、Celonis、Microsoft、NVIDIA、Atlan、Holistics、Databricks、BigQuery、Thoughtspot…）。

**风险**
1. **规范未定型**：0.3.0 是破坏性变更版本，字段引用语义刚改过，写生产配置要等 release。
2. **贡献者集中**：核心开发集中在 Snowflake / Dremio / dbt Labs 三家，孵化期目标是多元化。
3. **只解决"定义交换"，不解决"查询一致"**：Layer 2/3 仍是 draft，真正的跨引擎一致性保证还未落地。
4. **生态摩擦**：BI 工具厂商各有既成格式，采纳 Ossie 意味着多一层转换与维护成本。
5. **本体层概念重**：映射文档的编写成本不低，非所有场景都值得。

**实践建议**
- 观察期用：把 Ossie 模型当作**语义单一事实来源的候选格式**，用官方转换器与自家工具做往返验证。
- 不建议：现在就把它写进生产 SLA 依赖的链路。

---

## 14. 一分钟总结

- Ossie = 语义元数据的**交换格式规范**，解决"同一业务概念在不同工具里定义不同"。
- 四层：**模型定义（可移植 SQL 表达式）/ SQL 关系型查询（`AGG()`）/ 宽表声明式查询 / 本体概念层**。
- 核心对象：**dataset（逻辑表）+ field（维度）+ relationship（外键关系）+ metric（两级作用域）**。
- 最容易被忽略的细节：**field 名与 source 列名严格分离**、**dataset-scoped vs model-scoped metric 引用规则不同**、**`/` 是真除法**、**`ROUND` 远离零**。
- 现状：2026-07 进入 Apache 孵化，规范 `0.3.0.dev0`，查询层仍是 draft，生态在长。

---

## 15. 参考链接

- 官网：https://ossie.apache.org/
- 主仓库：https://github.com/apache/ossie
- 转换器仓库：https://github.com/apache/ossie-converters
- 孵化提案：https://cwiki.apache.org/confluence/spaces/INCUBATOR/pages/430408796/OssieProposal
- 分层总览：https://github.com/apache/ossie/blob/main/core-spec/spec_layers.md
- 核心规范：https://github.com/apache/ossie/blob/main/core-spec/spec.md
- 表达式语言：https://github.com/apache/ossie/blob/main/core-spec/expression_language.md
- 关系型接口：https://github.com/apache/ossie/blob/main/core-spec/relational_semantics.md
- 宽表接口：https://github.com/apache/ossie/blob/main/core-spec/wide_table_semantics.md
- 本体规范：https://github.com/apache/ossie/blob/main/ontology/ontology.md
- Measures in SQL：https://arxiv.org/abs/2406.00251

---

## 相关笔记

- [[Apache Ossie 实践应用指南]] —— 手写模型、Python SDK 校验、转换器与查询接口实操
