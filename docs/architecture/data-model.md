# 数据模型 · Data Model

> 风洞 WindHole 的人口、事件、反应、历史都落在 **Postgres + pgvector**(nestify 的 Kysely 约定)。
> 本文是这些表的唯一事实源:结构、字段语义、为什么社会网络存矩阵而非边、`representative_id` 怎么映射、快照如何"历史复利"。
>
> 相关文档:三层智能体见 [`./agent-model.md`](./agent-model.md);谁在什么时候读写这些表见 [`./event-lifecycle.md`](./event-lifecycle.md);a3s 组件与版本见 [`./a3s-stack.md`](./a3s-stack.md);快照怎么用于回测见 [`./validation.md`](./validation.md);总览见 [根 README](../../README.md)。

---

## 0. 一句话与三条铁律

> **百万级人口 = 一张表 + 一个向量;LLM 智能体 = 几千个抽样代表。**

数据模型只服务一个目标:让"事件来 → 百万行一次刷新 → 落历史"全程是**向量化 SQL 批处理,零 LLM**。由此三条铁律贯穿全表设计:

1. **当前态可变,历史不可变**。`citizen` 是百万行的**可变当前态**,事件原地 `UPDATE`;`snapshot` 是**不可变历史**,只追加。
2. **画像可查询,状态是向量**。人口画像用**结构化列**(能 `GROUP BY` 分层),状态(观点/信任/情绪/易感性)是**低维向量/标量**(能批量算)。不要把画像塞进不透明 blob,否则分层就废了。
3. **Postgres 是 system-of-record**。a3s-event 的 NATS JetStream 只是 7×24 持久扇出的**总线**(默认 `max_age` 7 天 / `max_events` 10 万,a3s-event 0.3.0),不是档案;焦点记忆在 a3s-memory 的**文件存储**里,不在 pgvector 里。三处存储各司其职,见 §6 / §9。

建表依赖顺序:`focal_agent` → `citizen` → `event` → `event_reaction` → `cohort_group` / `cohort_mixing` → `snapshot`。

```sql
CREATE EXTENSION IF NOT EXISTS vector;   -- pgvector
```

---

## 1. 表关系总览

```
focal_agent (1k–5k)  ──┐ representative_id (反范式 FK)
   │ stratum_key       │
   │ memory_path ──────┼──▶ a3s-memory FileMemoryStore 目录(磁盘,非 DB)
   ▼                   │
citizen (1M+) ◀────────┘
   │ stratum_key  ─────────▶ cohort_group / cohort_mixing (K×K 混合矩阵)
   │ opinion_vec vector(d)
   ▼
event (uuid) ──▶ event_reaction (焦点结构化输出)  ──校准──▶ 向量化 SQL 扩散 ──▶ snapshot (历史)
                 raw = a3s-code generate_object 对象
```

LLM 只在 `event_reaction` 的产出(④)与影响报告(⑦)处发生,几千次量级。`citizen` 的更新(⑥)是百万级但纯数学。

---

## 2. `citizen` —— 群体层(1M+,无进程,就是数据)

每个公民一行。**人口画像**是结构化列(分层主键),**状态**是随事件演化的低维向量与标量。

```sql
CREATE TABLE citizen (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    region          text     NOT NULL,                 -- 地域(同质性主轴之一)

    -- ── 人口画像(结构化:可 GROUP BY、可建分层桶;不是不透明向量) ──
    education       smallint NOT NULL,                 -- 文化水平等级
    family          text,                              -- 家庭结构
    occupation      text,                              -- 职务
    income_band     smallint NOT NULL,                 -- 收入带
    experience_tags text[]   NOT NULL DEFAULT '{}',    -- 社会经历 / 经历标签

    -- ── 低维状态向量(随事件演化的动力学量) ──
    opinion_vec     vector(8) NOT NULL,                -- 对 d=8 个议题的立场,逐维 ∈ [-1,1]
    trust           real      NOT NULL DEFAULT 0.5,    -- 对信息源的信任 ∈ [0,1]
    susceptibility  real      NOT NULL DEFAULT 0.5,    -- 易感性 / 被说服速度 ∈ [0,1]
    emotion         real      NOT NULL DEFAULT 0.0,    -- 情绪 / 唤起度 ∈ [-1,1]

    -- ── 分层与代表 ──
    stratum_key       text   NOT NULL,                 -- 见 §4,= region|edu_bucket|income_band|...
    representative_id bigint REFERENCES focal_agent(id),-- 我被哪个焦点代表(见 §5)

    updated_at      timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX ON citizen (stratum_key);          -- 分层卷积 / 回灌的主路径
CREATE INDEX ON citizen (representative_id);     -- 按代表回灌
CREATE INDEX ON citizen (region);
```

### 2.1 人口画像向量 vs 状态向量

| 维度 | 字段 | 类型 | 为什么这样存 |
|---|---|---|---|
| 文化水平 | `education` | `smallint` | 画像。要按它分层、过滤、报分组统计,必须可 `GROUP BY` |
| 家庭 | `family` | `text` | 画像 |
| 职务 | `occupation` | `text` | 画像 |
| 收入带 | `income_band` | `smallint` | 画像。分层主轴之一 |
| 经历标签 | `experience_tags` | `text[]` | 画像。多值,`GIN` 可索引 |
| 观点 | `opinion_vec` | `vector(d)` | **状态**。d=议题数;扩散就是对它做批量线性更新 |
| 信任 / 易感性 / 情绪 | `trust` / `susceptibility` / `emotion` | `real` | **状态**。扩散动力学系数与被驱动量 |

> **"人口画像向量"是概念框架,不是一根不透明列。** 画像之所以拆成结构化列,是因为分层抽样(§4)、爆炸半径定向(议题×地域×显著度)、聚合报告全都要 `WHERE` / `GROUP BY` 这些维度。若要做同质性/最近代表的相似度计算,可**派生**一个 `demo_vec vector(m)`(把画像编码成嵌入)——但这是可选优化,默认不建,避免无谓维护成本(见 §10 推迟项)。

### 2.2 pgvector `vector(d)` 与索引取舍

- `d` = 议题数 N。P0 阶段 `d=1`,随维度放大到 8 / 16 / …(`ALTER` 或新列迁移)。逐维 ∈ [-1,1] 表示对每个议题的立场。
- **扩散写路径是全表/分层 `UPDATE`,不需要 `opinion_vec` 的 ANN 索引**。HNSW/IVFFlat 只在"按观点相似度找最近代表/相似公民"时才有用,默认不建:

```sql
-- 仅当需要"最近代表"或"相似公民检索"时才建(否则纯属维护负担):
-- CREATE INDEX ON citizen USING hnsw (opinion_vec vector_cosine_ops);
```

- 1M+ 行可按 `region` 或 `stratum_key` 做 `LIST` / `HASH` 分区,让分层 `UPDATE` 落在单分区。P0 单表足够,分区是放大期(P1)再加。

```ts
// nestify:Kysely 表类型(pgvector 列以文本 '[...]' 读写)
import { Generated } from 'kysely';
export interface CitizenTable {
  id: Generated<number>;
  region: string;
  education: number;
  family: string | null;
  occupation: string | null;
  income_band: number;
  experience_tags: string[];
  opinion_vec: string;            // '[0.1,-0.3,...]' —— pgvector 文本表示
  trust: number;
  susceptibility: number;
  emotion: number;
  stratum_key: string;
  representative_id: number | null;
  updated_at: Generated<Date>;
}
```

---

## 3. `focal_agent` —— 焦点层(1k–5k,每个 = 一个 a3s-code 会话)

跨人口维度的**分层抽样代表**。本表只存"会话的种子与指针",真正的人设进 LLM、记忆进文件。

```sql
CREATE TABLE focal_agent (
    id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    stratum_key   text  NOT NULL,        -- 它代表的人口分层(与 citizen.stratum_key 对齐)
    sample_weight real  NOT NULL,        -- 分层抽样权重:外推到人口用,必须可审计(见 validation)
    persona_prompt text NOT NULL,        -- 人设;进 a3s-code system prompt(with_prompt_slots)
    memory_path   text  NOT NULL,        -- a3s-memory FileMemoryStore 目录(见 §3.1)
    model         text,                  -- 'provider/model',喂给 a3s-code with_model
    created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON focal_agent (stratum_key);
```

### 3.1 `memory_path` → a3s-memory(文件,不在 DB)

`memory_path` 指向 **a3s-memory 0.1.1** 的 `FileMemoryStore::new(dir)` 落盘目录,经 a3s-code SDK 4.1.0 的 `SessionOptions.with_file_memory(dir)`(SDK 仅暴露 `FileMemoryStore` 一种后端对象)注入会话。关键事实(用于正确预期,不要误用):

- **磁盘布局**:`index.json` + `items/{id}.json`,原子写(tmp + rename),进程内内存索引,可 `rebuild_index()` 恢复(a3s-memory 0.1.1)。
- **不进 pgvector**。焦点的 episodic 记忆是磁盘文件;百万公民向量才在 Postgres。两套存储不要混。
- **默认 `search` 仅子串匹配**(`content.contains`),无语义/向量检索;语义检索只在可选 `sqlite-vec` feature 下存在,而 a3s-code 路径未启用该 feature——所以从焦点会话拿到的是纯文件存储 + 子串检索(a3s-memory 0.1.1 / a3s-code 4.1.0)。
- **老化由 a3s-memory 负责**,不是这张表:`relevance_score = importance×0.7 + exp(-age_days/30)×0.3`,`PrunePolicy` 默认 `max_age_days=90` / `min_importance_to_keep=0.5`。这正是焦点层的"历史复利"载体(见 §9)。

> `focal_agent` 行是会话的稳定标识(`id` / `stratum_key` / `persona_prompt` / `memory_path` / `model`),会话的运行态、人生经历不回写 Postgres——它们活在 a3s-code 会话与 a3s-memory 文件里。Postgres 只持有指针。

---

## 4. 分层键 `stratum_key`

`stratum_key` 是把百万公民切成 K 个**群体**的复合键,也是 `citizen` ↔ `focal_agent` ↔ `cohort_group` 的对齐锚。

```
stratum_key = "{region}|{edu_bucket}|{income_band}"     # 示例;桶定义由场景 HCL 给
```

- 它决定爆炸半径定向、扩散参数回灌、聚合报告的分组,以及混合矩阵的群体粒度。
- K(群体数)由分桶粒度控制,目标 **几十到几百**,这样混合矩阵(§7)是几万行级、可全载内存。
- 场景里的人口参数 / 议题维度 / 扩散常数用 a3s-acl 0.2.1 的 HCL 配置(纯语法层,解析成 `Document/Block/Value`,**不求值、不校验**;语义校验由 nestify 上层做):

```hcl
population "th_demo" {
  size       = 1000000
  issue_dims = 8                       # = citizen.opinion_vec 的 d
  strata     = ["region", "education", "income_band"]
}

diffusion {
  homophily         = 0.7              # 同群接触权重基线 → cohort_mixing
  decay_to_baseline = 0.02             # ambient 车道:观点向基线衰减速率
}
```

---

## 5. `representative_id` 映射

逻辑上"谁代表谁"由 `stratum_key` 决定;`representative_id` 是把它**物化成反范式 FK** 的列,目的只有一个:**把某焦点的反应回灌给它代表的所有公民,是一次索引 join,而不是每次重算分层**。

### 5.1 分配:同分层可有多个代表,均摊挂载

一个 `stratum_key` 通常抽样**多个**焦点代表(降方差)。把公民均摊到本层各代表上:

```sql
-- 按 id 取模,把同分层公民轮询分配到该分层的若干焦点代表
UPDATE citizen c
SET representative_id = f.id
FROM (
  SELECT id, stratum_key,
         row_number() OVER (PARTITION BY stratum_key ORDER BY id) - 1 AS slot,
         count(*)     OVER (PARTITION BY stratum_key)               AS n_rep
  FROM focal_agent
) f
WHERE c.stratum_key = f.stratum_key
  AND (c.id % f.n_rep) = f.slot;
```

可选:若给焦点也存观点锚点 `opinion_vec`,可改为"按观点相似度挂最近代表"(pgvector 最近邻),让代表内异质性更贴合——这要 §2.2 的 HNSW 索引,属优化项。

### 5.2 两种回灌路径(校准 → 传播)

| 路径 | join 键 | 含义 | 何时用 |
|---|---|---|---|
| **整层回灌** | `stratum_key` | 整个分层用同一组扩散参数 | 默认、最廉价 |
| **按代表回灌** | `representative_id` | 每个代表把自己那一簇灌成自己的反应 | 想保留代表内差异时 |

`representative_id` 的存在让"按代表回灌"无需在百万行上重算分层归属——直接 `JOIN event_reaction ON representative_id = focal_agent_id`。

---

## 6. `event` —— 用户发布的新闻 / 政策

Postgres `event` 行是**事件的 system-of-record**;nestify 再经 a3s-event 把它发到总线做扇出。

```sql
CREATE TABLE event (
    id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    category    text NOT NULL,            -- a3s-event subject 段:events.<category>.<topic>
    topic       text NOT NULL,
    summary     text NOT NULL,
    source      text NOT NULL,
    payload     jsonb NOT NULL DEFAULT '{}',

    -- ── 定向 / 爆炸半径 ──
    issue_id       smallint,              -- 主要命中的议题(= opinion_vec 的下标)
    target_regions text[],                -- 地域显著度过滤
    salience       real,                  -- 人口显著度基线 ∈ [0,1]

    published_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON event (category, topic);
```

### 6.1 与 a3s-event Event 信封的映射(a3s-event 0.3.0)

nestify 经 Rust 服务/sidecar 调用 a3s-event 的 `EventBus::publish(category, topic, summary, source, payload)`(a3s-event 0.3.0 仅 Rust crate、无 Node SDK,nestify 不能直接 import),得到 subject `events.<category>.<topic>`;焦点按议题/地域用通配订阅(如 `events.policy.>` / `events.*.tax`)。`publish()` 产生的是 **untyped** `Event`(`event_type` 为空串 `""`、`version` 为数值 `1`;要带类型须改用 `Event::typed`)。本表列与 a3s-event 的 `Event{ id, subject, category, event_type, version, payload, summary, source, timestamp, metadata }` **不是一一对应**,逐字段说明如下:

- `topic` → 进入 **subject 末段** `events.<category>.<topic>`,**不是** `event_type` 字段;
- `category` ↔ `Event.category`;`summary` / `source` / `payload` ↔ 同名字段;`published_at` ↔ `timestamp`;
- `event.id`(本表 `uuid`)与 a3s-event 的 `Event.id`(形如 `evt-<uuid>`)**各自独立、属不同 ID 空间**,谁都不是谁的主键;
- `event_type` / `version` / `metadata` **不落本表**:publish 路径下 `event_type=""`、`version=1`(无业务信息),`metadata` 为总线信封字段,与 system-of-record 无关。

> **诚实边界:总线 ≠ 档案。** a3s-event 的 NATS JetStream 是 7×24 持久扇出(`File` 存储 + 默认 `max_age` 7 天 / `max_events` 10 万,RetentionPolicy::Limits),用于把事件可靠投递给焦点订阅者——**不是历史档案**。要查全量历史事件,查 Postgres `event` 表,不要依赖 `history()`(它是 best-effort 取近期消息)。

---

## 7. `event_reaction` —— 焦点的结构化输出

每个被命中焦点对每个事件产出一行。`raw` 是 a3s-code 4.1.0 `generate_object` 校验过的结构化对象。

```sql
CREATE TABLE event_reaction (
    id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id       uuid   NOT NULL REFERENCES event(id),
    focal_agent_id bigint NOT NULL REFERENCES focal_agent(id),
    stratum_key    text   NOT NULL,                 -- 冗余:便于按分层卷积、免再 join

    -- ── 结构化字段(从 raw 抽平,供 SQL 直接卷积) ──
    opinion_delta  vector(8) NOT NULL,              -- 对各议题的观点增量
    sentiment      real      NOT NULL CHECK (sentiment BETWEEN -1 AND 1),  -- ∈ [-1,1]
    action         text      NOT NULL,              -- 枚举:share / protest / ignore / ...
    rationale      text,                            -- 自然语言理由(审计 / 影响报告引用)

    raw            jsonb     NOT NULL,              -- a3s-code generate_object 原样对象
    model          text,
    created_at     timestamptz NOT NULL DEFAULT now(),
    UNIQUE (event_id, focal_agent_id)
);
CREATE INDEX ON event_reaction (event_id, stratum_key);
```

结构化输出形状(进 `raw`,关键字段抽平到列):

```json
{
  "opinion_delta": [0.0, 0.31, 0.0, -0.12, 0.0, 0.0, 0.0, 0.0],
  "sentiment": -0.4,
  "action": "share",
  "rationale": "加 VAT 直接压缩我的可支配收入,我会在群里转发抱怨。"
}
```

> **诚实边界:`generate_object` 的"结构化"是合成 tool-call,不是 provider 原生 json_schema。** a3s-code 4.1.0 把 `Auto/Strict/Json` 模式统一回退到 `Tool` 模式(合成 `emit_<schema>` 工具调用,`generate_object.rs:148-156`);内置 JSON-Schema 校验只覆盖子集(`type/enum/required/properties/...`,`$ref` 跳过不校验)。所以 schema 是"强约束但非硬保证",落库时仍要 `NOT NULL` + 应用侧兜底。形状定义与召回细节见 [`./agent-model.md`](./agent-model.md)。

---

## 8. 社会网络 = 群体间混合矩阵(不存逐条边)

### 8.1 为什么不存 1M×1M 边

- **存不下也算不动**:1M×1M ≈ 10¹² 条边,即便稀疏也远超合理预算;每个事件还要在它上面跑传播,吞吐不可能。
- **扩散不需要具名边**:观点动力学要的是"群体 A 对群体 B 的平均接触/影响强度",而不是"张三认识李四"。同质性(homophily)/随机块模型(SBM)正是用**群体间混合率**刻画这件事。
- **K×K 就够**:K 个群体 → K² 条混合权重。K 取几十到几百,矩阵几千到几万行,可全载内存、可被审计、可被场景 HCL 配置。

### 8.2 存法

```sql
-- 群体定义(K 个,= stratum_key 的去重集合)
CREATE TABLE cohort_group (
    id          smallint PRIMARY KEY,
    stratum_key text   UNIQUE NOT NULL,
    member_est  bigint NOT NULL              -- 该群体公民数(外推权重)
);

-- 群体间混合矩阵:K×K 条,不是 1M×1M 边
CREATE TABLE cohort_mixing (
    src    smallint NOT NULL REFERENCES cohort_group(id),
    dst    smallint NOT NULL REFERENCES cohort_group(id),
    weight real     NOT NULL,                -- 接触 / 影响强度 ∈ [0,1]
    PRIMARY KEY (src, dst)
);
```

- 对角线 `src = dst` = 群体内同质接触(由 `diffusion.homophily` 设基线);非对角 = 跨群溢出。
- 传播时按矩阵把"已动群体"的增量扩散给相邻群体(见 §10 写路径第二趟)。

> **何时才上真实图(推迟,YAGNI):** 只有要模拟**具名个体的真实关系网**(如特定 KOL 的传播链)时,才另建 `edge(src_citizen, dst_citizen, weight)` 表或外接图库。扩散统计不需要它,混合矩阵已覆盖。明确推迟。

---

## 9. `snapshot` —— 人口状态时间序列与历史复利

```sql
-- 人口状态时间序列:按分层聚合,默认不是 1M 行/快照
CREATE TABLE snapshot (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id     uuid REFERENCES event(id),      -- 触发本次推进的事件(NULL = ambient tick)
    stratum_key  text NOT NULL,
    tick         timestamptz NOT NULL DEFAULT now(),

    n            bigint    NOT NULL,              -- 该分层样本数
    opinion_mean vector(8) NOT NULL,              -- 分层观点均值
    opinion_var  real[]    NOT NULL,              -- 各议题方差 → 误差棒
    trust_mean   real      NOT NULL,
    emotion_mean real      NOT NULL,
    UNIQUE (event_id, stratum_key, tick)
);
CREATE INDEX ON snapshot (stratum_key, tick);
```

### 9.1 历史复利怎么实现

- `citizen` 是**当前态**,事件 ⑥ 原地 `UPDATE`,不回退。下一个事件从新当前态出发——状态**复利**累积。
- `snapshot` 是**历史**,事件 ⑧ 每个分层落一行,捕获推进后的聚合态。它让你**回放、做差分、报误差棒、回测**(见 [`./validation.md`](./validation.md))。
- **规模权衡(诚实)**:默认存**分层聚合**(K 行/快照,廉价,K~数百)。需要逐公民精确回放时,在 checkpoint 处另落**全量物化**(`citizen` 全表 `COPY` 到 `snapshot_full` 分区表)——这是按需的、贵的,不是每个 tick 都做。

### 9.2 两层复利,两套存储

| 层 | 复利载体 | 机制 |
|---|---|---|
| 群体层 | `citizen`(当前态)+ `snapshot`(历史) | 原地 UPDATE + 追加聚合行 |
| 焦点层 | a3s-memory `FileMemoryStore`(`memory_path`) | episodic 记忆按 `relevance_score`(importance×0.7 + exp(−age/30d)×0.3)衰减,`PrunePolicy` 老化(a3s-memory 0.1.1) |

`focal_agent.memory_path` 这一列就是把两层复利关联起来的指针:群体在 Postgres 复利,代表在文件存储里复利"人生经历"。

---

## 10. 写路径:从焦点反应到百万行刷新(向量化 SQL)

把 §5–§9 串起来,对应事件生命周期 ⑤⑥(详见 [`./event-lifecycle.md`](./event-lifecycle.md))。**以下 SQL 为示意**:pgvector 的向量加减与标量缩放算子以所用 pgvector 版本为准,逐维平均可能需 `unnest` 或自定义聚合,不保证逐字可跑。

```sql
-- ⑤ 校准:把本事件下各焦点反应卷成"每分层驱动量"(每个 event 一次)
CREATE TEMP TABLE stratum_drive AS
SELECT stratum_key,
       /* 逐维平均 opinion_delta → delta(向量),pgvector 无内置 avg(vector),
          实际用 unnest+array_agg 或自定义聚合;此处示意 */
       avg(sentiment) AS sentiment
FROM event_reaction
WHERE event_id = $1
GROUP BY stratum_key;
```

```sql
-- ⑥a 直接命中:被事件直接波及的分层,按自身易感性×信任吸收驱动量
UPDATE citizen c
SET opinion_vec = c.opinion_vec + (c.susceptibility * c.trust) * d.delta,  -- 示意:标量×向量
    emotion     = 0.7 * c.emotion + 0.3 * d.sentiment,
    updated_at  = now()
FROM stratum_drive d
WHERE c.stratum_key = d.stratum_key;
```

```sql
-- ⑥b 邻群溢出:按混合矩阵把已动群体的增量扩散给相邻群体(第二趟)
UPDATE citizen c
SET opinion_vec = c.opinion_vec + (c.susceptibility * m.weight) * d.delta   -- 示意
FROM cohort_group g_src
JOIN cohort_mixing m   ON m.src = g_src.id AND m.src <> m.dst
JOIN cohort_group g_dst ON g_dst.id = m.dst
JOIN stratum_drive d   ON d.stratum_key = g_src.stratum_key
WHERE c.stratum_key = g_dst.stratum_key;
```

整条路径**零 LLM**:LLM 的产物(`event_reaction`)已落库,⑥ 只是百万行的线性代数。这就是"成本 ∝ 焦点样本量,不 ∝ 人口"在数据层的落地。

---

## 11. 索引与规模小结

| 表 | 主要索引 | 不建什么 / 为什么 |
|---|---|---|
| `citizen` | `stratum_key`、`representative_id`、`region` | **默认不建 `opinion_vec` 的 ANN 索引**——扩散是批 UPDATE 不是检索;仅最近代表/相似公民检索才加 HNSW |
| `focal_agent` | `stratum_key` | 量小(1k–5k),无需更多 |
| `event` | `(category, topic)` | — |
| `event_reaction` | `(event_id, stratum_key)`、`UNIQUE(event_id, focal_agent_id)` | 按事件按分层卷积的主路径 |
| `cohort_mixing` | PK `(src, dst)` | K×K 全载内存,无需额外索引 |
| `snapshot` | `(stratum_key, tick)` | 时间序列查询 |

放大期(P1)按 `region` / `stratum_key` 对 `citizen` 分区,让分层 `UPDATE` 落单分区。

---

## 12. 推迟项(YAGNI,明确标注)

| 项 | 状态 | 触发条件 |
|---|---|---|
| 派生 `demo_vec vector(m)` 画像嵌入 | **推迟** | 仅当需要同质性/最近代表的向量相似度计算时再加;默认结构化列足够 |
| `opinion_vec` 的 HNSW/IVFFlat 索引 | **推迟** | 仅当真的做最近代表/相似公民检索;扩散写路径用不到 |
| 字面 1M 节点真实社会图(`edge` 表/图库) | **推迟** | 仅当模拟具名个体真实关系网;混合矩阵已覆盖扩散 |
| `snapshot_full` 逐公民全量物化 | **按需** | 仅在需要精确逐公民回放的 checkpoint 落,不每 tick 做 |
| PII 列加密 / TEE | **推迟(P3)** | a3s-power 0.4.2 的 TEE(SEV-SNP/TDX)与加密模型真实存在,但风洞无真实 PII 时不启用;真喂民调数据再上,见 [`./a3s-stack.md`](./a3s-stack.md) |

---

## 13. 派生 / 校准产物表

§5–§10 的校准与扩散会产出几张**派生表**:它们不是公民/事件的原始记录,而是从 `event_reaction` 卷积、向人口外推时落库的中间产物与基线。集中定义于此,其余文档(尤其 [`./validation.md`](./validation.md))引用并互链。

### 13.1 `diffusion_params` —— 每事件 × 每分层的校准扩散参数

校准步(事件生命周期 ⑤)把本事件下各焦点反应卷成"每分层一组扩散系数",落本表供 ⑥ 的向量化 `UPDATE` 与 [`./validation.md`](./validation.md) 回测引用。

```sql
CREATE TABLE diffusion_params (
    event_id          uuid NOT NULL REFERENCES event(id),
    stratum_key       text NOT NULL,
    decay_to_baseline real NOT NULL,        -- ambient 车道:观点向 stratum_baseline 衰减速率
    homophily_weight  real NOT NULL,        -- 同群接触权重(→ cohort_mixing 对角线基线)
    confidence_bound  real NOT NULL,        -- 置信带 / 观点更新的有界约束
    drive_gain        real NOT NULL,        -- 驱动增益:把分层驱动量缩放到吸收尺度
    n_focal           int  NOT NULL,        -- 本分层参与卷积的焦点数(外推 / 方差审计)
    ci95_halfwidth    real,                 -- 该分层估计的 95% 置信半宽(误差棒)
    PRIMARY KEY (event_id, stratum_key)
);
```

> **canonical 扩散参数名**就是 `decay_to_baseline` / `homophily_weight` / `confidence_bound` / `drive_gain`。其余文档(含 [`./validation.md`](./validation.md) 的 SQL 绑定参数与 HCL 配置)一律用这四个名,不要写 `baseline_decay` / `homophily_beta` / `susceptibility_k`。

### 13.2 `stratum_baseline` —— 每分层观点基线

ambient 衰减(`decay_to_baseline`)把观点拉回的目标,就是各分层的**基线观点向量**。一张小表,join 键 `stratum_key`(与 `diffusion_params` / `snapshot` / `citizen` 对齐):

```sql
CREATE TABLE stratum_baseline (
    stratum_key  text PRIMARY KEY,
    baseline_vec vector(8) NOT NULL          -- d 与 citizen.opinion_vec 对齐
);
```

### 13.3 `snapshot`(分层聚合)vs `snapshot_full`(逐公民按需)

两张快照表分工明确,不要混用(见 §9):

| 表 | 粒度 | 行数 / 快照 | 何时写 | 用途 |
|---|---|---|---|---|
| `snapshot` | **按分层聚合**(默认 canonical) | K 行(K~数百) | 每个推进 tick / 事件(⑧) | 时间序列、误差棒、回测 |
| `snapshot_full` | **逐公民** | 1M 行 | **按需**,仅在 checkpoint | 精确逐公民回放 |

```sql
-- 逐公民全量物化:贵,按需,不每 tick 做(见 §9.1 / §12)
CREATE TABLE snapshot_full (
    tick        timestamptz NOT NULL,
    citizen_id  bigint      NOT NULL REFERENCES citizen(id),
    opinion_vec vector(8)   NOT NULL,        -- 逐公民观点,d 与 citizen.opinion_vec 对齐
    taken_at    timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tick, citizen_id)
);
```

> 任何"逐公民写快照"都写 `snapshot_full`,**不要**往 `snapshot`(分层聚合)塞 1M 行。
>
> 此外,`snapshot_full` 对命中分层 `hit_strata` **每 tick** 写入(供第⑦步逐公民按 `prev_tick` 对比),不仅在 checkpoint。

### 13.4 `opinion_vec[k]` 逐议题访问约定

逐议题标量一律用 **pgvector 的 1-indexed 元素访问** `opinion_vec[k]`(`k` = 议题下标,`1..d`)——**不存在** `opinion_k` 列、也**不存在** `issue_axis` 列。例如取第 2 个议题的立场:

```sql
SELECT opinion_vec[2] AS issue2_stance FROM citizen WHERE id = $1;
```

同理 `event_reaction.opinion_delta[k]`、`snapshot.opinion_mean[k]` 按相同 1-indexed 约定逐议题取值。

### 13.5 `action` 枚举说明

`event_reaction.action`(§7)是文本枚举,P0 默认集合 = `{share, protest, ignore}`,**按场景可扩展**(由场景 HCL 追加更多行为标签)。落库为 `text` 而非 PG `enum`,正是为了可扩展、免迁移。它是焦点结构化输出恰 4 字段(`opinion_delta` / `sentiment` / `action` / `rationale`)之一,详见 [`./agent-model.md`](./agent-model.md)。

---

## 相关文档

- [`./agent-model.md`](./agent-model.md) —— 三层智能体、抽样权重、`generate_object` 结构化输出形状与召回
- [`./event-lifecycle.md`](./event-lifecycle.md) —— 八步核心循环:谁在何时读写这些表
- [`./a3s-stack.md`](./a3s-stack.md) —— a3s 组件映射与版本(a3s-memory / a3s-event / a3s-code / a3s-power)
- [`./validation.md`](./validation.md) —— 用 `snapshot` 回测、分层权重审计、误差棒
- [根 README](../../README.md) —— 风洞总览
