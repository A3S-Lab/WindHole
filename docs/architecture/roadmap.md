# 风洞 WindHole · 落地路线 Roadmap

> 唯一事实源:本文是风洞落地顺序(P0→P3)与 YAGNI 推迟项的权威文档。其它架构决策见兄弟文档,本文只在交叉处引用、不重复推导。
>
> 相关文档(同目录,相对路径):
> 三层智能体模型 [`./agent-model.md`](./agent-model.md) · 数据模型与 schema [`./data-model.md`](./data-model.md) · 事件生命周期 [`./event-lifecycle.md`](./event-lifecycle.md) · a3s 组件映射 [`./a3s-stack.md`](./a3s-stack.md) · 车道调度 [`./runtime-operations.md`](./runtime-operations.md) · 7×24 与缩容到零 [`./runtime-operations.md`](./runtime-operations.md) · 校验与验证 [`./validation.md`](./validation.md)

风洞的全局判断只有一条,后面所有阶段都建立在它之上:**绝不为每个公民跑常驻 LLM 智能体**。1M agent 各跳一次 LLM ≈ 数百万美元/月且吞吐撑不住,naive 方案直接否掉。方案成立靠三件事——分层保真(tiered fidelity)+ 事件驱动激活(event-driven)+ 样本外推(sample extrapolation)。**LLM 成本随样本量增长,不随人口增长。** 路线图的每个阶段都不许违背这一条。

---

## 0. 这份文档管什么 / 不管什么

**管**:四阶段(P0→P3)各自的范围 / 产出 / 故意不做 / 退出标准;最薄垂直切片优先的理由;YAGNI 跳过清单及各自"何时再加"的触发条件。

**不管**(交给兄弟文档,本文只引用):

- 三层智能体的本质与为什么不是凑合 → [`./agent-model.md`](./agent-model.md)
- 表结构、向量维度、混合矩阵 → [`./data-model.md`](./data-model.md)
- ①→⑧ 核心循环的逐步语义 → [`./event-lifecycle.md`](./event-lifecycle.md)
- 每个 a3s 组件的完整能力与边界 → [`./a3s-stack.md`](./a3s-stack.md)

**关于 a3s 能力的纪律**:本文凡引用 a3s 组件,一律注明组件名 + 版本,且只断言仓库里真实存在的 API。任何"真实存在但本阶段不启用"的能力都显式标注【推迟】,绝不把推迟项写成已落地。

---

## 1. 指导原则:最薄垂直切片优先

### 1.1 为什么纵切,不横切

横切(先把群体层引擎做完、再做完整调度、再接 LLM)的诱惑在于"每层都做扎实"。但它的致命问题是:**风洞真正的风险不是工程,是科研**——"分层抽样代表能否外推到百万人口"这件事,直到端到端跑出一份影响报告、和历史事件对一次,才第一次被检验。横切会把这个检验推到最后,等于把项目最大的不确定性留到最贵的时候才暴露。

所以纵切:**P0 用最少的料把 ①→⑧ 整条循环跑通一次**(见 [`./event-lifecycle.md`](./event-lifecycle.md)),哪怕每层都缩到玩具规模。一条能从"用户发事件"走到"看板出报告"的细线,胜过三个做完但没接起来的子系统。

### 1.2 风险前置的次序

1. **先证科研可行**(P0):一条线能不能产出"看起来像那么回事"的人口迁移?校准接口能不能插上历史数据?
2. **再证规模可行**(P1):画像变厚、维度变多、抽样分层、调度上量后,数学和成本还成不成立?
3. **再证常驻可行**(P2):7×24 空转时成本能不能压到趋零?
4. **最后才硬化**(P3):审计、护栏、隐私、灰度。

### 1.3 成本纪律贯穿每一阶段

每个阶段新增能力前先问一句:**它增加的是样本量还是人口规模?** 增加人口(citizen 行数)近乎零 LLM 边际成本(传播是向量化 SQL),因为传播是向量化 SQL(⑥,零 LLM);增加样本(focal_agent 数)直接烧钱,因为每个都是真 LLM 推理(④)。路线图刻意把"放大人口"(便宜)排在前(P1),把"更多常驻样本/更勤的 ambient 抽样"(贵)往后压并交给 ahp 监督限额(P2)。

### 1.4 推迟项的判据

一项能力被推到后面或干脆 YAGNI(见 §7),判据只有两条,**两条同时成立才推迟**:

- 不在当前阶段的关键路径上(去掉它,这条线照样端到端跑通);
- 触发条件尚未出现(没有真实 PII、没有代码执行、没有具名关系网需求……)。

只要其一不成立就不能推。比如"校准接口"虽然 P0 不硬化,但它在关键路径上(没有它 P0 的报告无法被验证),所以 P0 就要预留数据钩子——它不是 YAGNI,只是"实现推迟、接口前置"。

---

## 2. 阶段总览

| 阶段 | 一句话 | 规模 | LLM 在哪 | 涉及 a3s(版本) | 故意不做 |
|---|---|---|---|---|---|
| **P0** 打通一条线 | 端到端最薄切片 | 1万公民 / 1维度 / 10焦点 / 1事件 | ④焦点反应 + ⑦一份报告 | a3s-code 4.1.0、a3s-acl 0.2.1、(可选 a3s-event 0.3.0 Memory) | lane / NATS / gateway / observer / sentry / ahp / TEE 全不要 |
| **P1** 放大人口与维度 | 数学与成本在规模下成立 | 1M 公民 / 多维画像 / 1k–5k 焦点 / 分层抽样 | 同上,样本量上到千级 | + a3s-lane 0.4.0、a3s-event 0.3.0(NATS)、a3s-memory 0.1.1 | 7×24 / gateway / 护栏类 |
| **P2** 上 7×24 | 常驻 + 空闲趋零成本 | 持续运行 | event 车道抢占 ambient 车道 | + a3s-ahp 2.4、a3s-gateway 1.0.11 | observer / sentry / TEE / 灰度 |
| **P3** 生产硬化 | 审计 / 护栏 / 隐私 / 灰度 | 生产 | 同 P2 | + a3s-observer 0.11.0、a3s-sentry 0.6.0、a3s-power 0.4.2 TEE | —— |

下面逐阶段展开。每阶段给:**范围 → 产出 → 故意不做 → a3s 用法(精确)→ 退出标准**。

---

## 3. P0 — 打通一条线

### 3.1 范围

最薄垂直切片:**1 个群体(1 万公民,opinion 退化为 1 维)→ 10 个焦点 a3s-code 会话 → 1 种事件 → 向量化 SQL 扩散 → 1 份影响报告**。目的是让 ①→⑧ 整条循环第一次端到端跑通,并验证校准接口可插。

### 3.2 产出

- `citizen` / `focal_agent` / `event` / `event_reaction` / `snapshot` 五张表的最小版(完整版见 [`./data-model.md`](./data-model.md))。
- 一个 nestify 编排:发事件 → 跑 10 个焦点反应 → 用焦点反应设扩散参数 → 一条 SQL 刷 1 万行 → 卷出一份报告。
- 焦点反应的结构化输出形状 `{opinion_delta, sentiment, action, rationale}` 落地并落库。
- 历史回测的**数据钩子**(只留接口,不做完整校验流程,见 [`./validation.md`](./validation.md))。

P0 数据模型(1 维退化版,完整版见 [`./data-model.md`](./data-model.md)):

```sql
-- P0:opinion_vec 退化为单标量;画像只留驱动扩散的最小字段
create table focal_agent (
  id             bigserial primary key,
  stratum_key    text not null,
  persona_prompt text not null,
  memory_path    text                       -- a3s-memory FileMemoryStore 目录;P0 可空
);

create table citizen (
  id                bigint generated always as identity primary key,
  region            text   not null,
  susceptibility    double precision not null default 0.3,   -- 易感性
  trust             double precision not null default 0.5,
  opinion           double precision not null default 0.0,    -- [-1,1],P0 单维
  representative_id bigint not null references focal_agent(id)
);
```

### 3.3 故意不做(P0)

- **不用 a3s-lane**:10 个焦点反应直接在编排里顺序/有限并发跑即可,引入车道调度纯属负债。调度在 P1 样本上千、需要抢占与并发封顶时才有意义。
- **不用 NATS**:事件就是一行数据库记录;若想提前用 a3s-event 0.3.0,只用进程内 `MemoryProvider` 即可(注意其语义见 §4.4)。
- **不要 gateway / observer / sentry / ahp / TEE**:这一阶段没有 7×24、没有外部入口、没有真实 PII、没有代码执行,这些全是后续阶段的料。
- **不要字面社会图**:扩散用单一全局 `k`,P1 才上混合矩阵。

### 3.4 a3s 用法(精确)

**焦点推理 —— a3s-code 4.1.0(`@a3s-lab/code` 或 `a3s-code`,SDK 同表面)。** 每个焦点 = 一个会话:`Agent.create(acl)` → `agent.session(workspace, opts)`;人设进 system prompt(`with_prompt_slots`/`promptSlots`);结构化输出走内置工具 `generate_object`。

```ts
// 焦点反应:nestify 编排调用 @a3s-lab/code 4.1.0
const agent = await Agent.create("focal.acl");
const session = agent.session(workspace, {
  promptSlots: { persona: focal.personaPrompt },        // 人设进 system prompt
  // 指向 a3s-power 0.4.2 的 OpenAI 兼容 /v1:SDK 路径用 with_model('provider/model') + base URL 指向 a3s-power /v1
  // (with_llm_client(Arc<dyn LlmClient>) 是 Rust 核心 API,SDK 不暴露此选项)
  // P0 也可直接配公共 OpenAI 兼容端点,a3s-power 留到需要本地推理/限流时
});
const r = await session.tool("generate_object", {
  schema, schemaName: "reaction",
  prompt: renderEvent(event),
});
const reaction = JSON.parse(r.output).object;            // {opinion_delta, sentiment, action, rationale}
```

结构化输出 schema(④ 的产物形状):

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["opinion_delta", "sentiment", "action", "rationale"],
  "properties": {
    "opinion_delta": { "type": "array", "items": { "type": "number", "minimum": -1, "maximum": 1 }, "minItems": 1, "maxItems": 1 },
    "sentiment":     { "type": "number", "minimum": -1, "maximum": 1 },
    "action":        { "type": "string", "enum": ["share","protest","ignore"] },
    "rationale":     { "type": "string",  "maxLength": 280 }
  }
}
```

`action` 的 P0 默认枚举 = `{share, protest, ignore}`,按场景可扩展(如 boycott / comply / voice_support)。

> 诚实标注(a3s-code-core 4.1.0):`generate_object` 的 `Auto/Strict/Json` 模式在当前实现里**全部回退到 Tool 模式**(合成一个 `emit_<schema>` 工具调用),而**不是** OpenAI 原生 `response_format: json_schema`——provider 级 `response_format` 尚未接线。对风洞无影响:上面这个 schema 完全落在 a3s-code 4.1.0 内置校验器支持的子集内(`type`/`enum`/`required`/`properties`/`additionalProperties:false`/`minimum`/`maximum`/`maxLength`/`array`/`items`/`minItems`/`maxItems`),且带自动 repair 回灌。若日后要 GBNF 约束级的强保证,可直连 a3s-power 0.4.2 的 `response_format=json_schema`(power 侧把 JSON Schema 编译成 GBNF),但风洞焦点走 a3s-code 会话路径,以 Tool 模式为准。

**场景配置 —— a3s-acl 0.2.1。** 人口参数 / 事件 / 扩散常数写成 `.hcl`,`parse()` 成 AST 供编排读取:

```hcl
# scenario.hcl —— a3s-acl 0.2.1 只解析为 AST(Document/Block/Value),不求值、不校验
scenario "vat_hike_2026" {
  population {
    size       = 10000               # P0
    dimensions = ["fiscal_trust"]    # P0 仅 1 维
  }
  event "policy.tax.vat.raise" {
    magnitude       = 0.4
    topic_relevance = { fiscal_trust = 0.9 }   # 议题相关度(② 爆炸半径用)
  }
  diffusion {
    k              = 0.15            # 扩散速率;P1 起由焦点反应校准(⑤)
    decay_to_baseline = 0.02           # ambient 向基线衰减(P2 才启用)
  }
}
```

> 诚实标注(a3s-acl 0.2.1):它是**纯语法层**——`env()`/`concat()` 只被解析成 `Value::Call`,ACL 自身不执行、不读环境变量、不做插值;也**无 schema/类型校验**。所以"size 必须是正整数""topic_relevance 键必须是已声明维度"这类语义校验必须由 nestify 上层做。另:未加引号且含 `/` 的值会被当注释吞掉,路径/正则要加引号。

### 3.5 退出标准(P0 Done 的定义)

1. 一条命令能从 `scenario.hcl` 跑到一份影响报告,中途 LLM 调用次数 = 焦点数 + 1(④ 的 10 次 + ⑦ 的 1 次),与人口规模无关——**亲眼证明"成本 ∝ 样本量"**。
2. 1 万行 citizen 的扩散更新是一条 SQL(见下),不出现按行循环、不出现按行 LLM。
3. 校验数据钩子能吃进一条历史事件的"事前/事后"民调数字(哪怕只是手填),为 P3 回测留好接口。

⑥ 传播的向量化 SQL(零 LLM,百万级在这里发生):

```sql
-- ⑥ 一条 SQL 刷全部命中行;:event_pull 与 :k 来自焦点校准(⑤)
update citizen c
set opinion = greatest(-1, least(1,
      c.opinion + c.susceptibility * :k * (:event_pull - c.opinion)))
where c.representative_id = any(:hit_reps);   -- P0:命中分层物化为 representative_id 集合(仅爆炸半径命中)
```

---

## 4. P1 — 放大人口与维度

### 4.1 范围

把 P0 的玩具放大到**真实形状**:1M 公民、多维人口画像 + 多议题 `opinion_vec vector(d)`、按人口维度分层抽样出 1k–5k 焦点代表、事件走 NATS 持久扇出、用 a3s-lane 给反应排队并保护推理后端、落时间序列快照。这一阶段证明"数学与成本在规模下成立"。

### 4.2 产出

- 完整画像 `demo{education,family,occupation,income_band,experience_tags[]}` + `opinion_vec vector(d)`(pgvector),混合矩阵替代单一全局 `k`(社会网络见 [`./data-model.md`](./data-model.md):存**群体间混合矩阵**,不存 1M×1M 边)。
- 分层抽样:每个 stratum 选一个 focal_agent 代表,`citizen.representative_id` 回填。
- a3s-event 0.3.0 `NatsProvider`:7×24 持久扇出,智能体按议题/地域订阅。
- a3s-lane 0.4.0:`event`(P=1)车道抢占 `ambient`(P=5)车道,`max_concurrency` 给 a3s-power 做并发封顶。
- a3s-memory 0.1.1:焦点跨事件的 episodic 记忆落盘。
- `snapshot` 时间序列,历史复利(⑧)。

### 4.3 故意不做(P1)

- **还不上 7×24**:ambient 后台仿真、gateway 入口、缩容到零留到 P2。P1 仍是"发一个事件、跑一轮、落快照"的批式运行,只是规模真实。
- **不做 observer/sentry/TEE**:无审计、无护栏、无机密计算。
- **不做真实社会图**:混合矩阵够用(触发条件见 §7.2)。

### 4.4 a3s 用法(精确)

**事件总线 —— a3s-event 0.3.0。** subject 形如 `events.<category>.<topic>`(如 `events.policy.tax.vat.raise`),按议题/地域订阅用 NATS 通配(`events.policy.>`、`events.*.forex`)。生产用 `NatsProvider::connect(NatsConfig)`:JetStream + `StorageType::File` + `max_age_secs`(默认 7 天)+ durable pull consumer + `AckPolicy::Explicit`,符合 7×24 持久扇出。

```rust
// P1:从 MemoryProvider 换成 NatsProvider,应用代码不变(provider 无关)
// a3s-event 0.3.0 仅 Rust crate,无 TS/Py SDK:nestify(TS 控制面)不能 import @a3s-lab/event,
// 须经 Rust 服务/sidecar 直连 NATS——以下即该 Rust sidecar 形态。NatsConfig 字段为 snake_case。
let bus = EventBus::new(NatsProvider::connect(NatsConfig {
    url:            "nats://...".into(),
    stream_name:    "A3S_EVENTS".into(),
    subject_prefix: "events".into(),
    storage:        StorageType::File,
    max_age_secs:   604800,                  // 7 天
    ..Default::default()
}).await?);
bus.publish("policy", "tax.vat.raise", summary, source, payload).await?;
```

> 诚实标注(a3s-event 0.3.0):
> - **DLQ 不会自动接到消费链路**。`EventBus` 存了 `dlq_handler`,但投递路径从不自动调用它;消费者必须自己用 `should_dead_letter(received, max_deliver)` 判定 `num_delivered` 超限再手动 `dlq.handle()`。`EventMetrics.record_dlq` 也不会自动触发。
> - **鉴权只支持 token**:`NatsConfig.credentials_path` 字段存在但未接线(NKey/JWT 凭证被忽略)。P1 用 token 或无鉴权。
> - **MemoryProvider 不回放历史**(只能收到订阅之后发布的事件,`subscribe_durable==subscribe`,`unsubscribe` 是 no-op)。真正的 durable consumer 只有 NATS provider 有——这正是 P0 可用 Memory、P1 必须换 NATS 的原因。
> - `history()` 用 `DeliverPolicy::Last` 拉近期消息,是 best-effort 取数,不是从头全量扫描。

**车道调度 —— a3s-lane 0.4.0。** ③ 把受影响分层的焦点反应以高优先级入队、抢占后台。

```rust
// 以下为 Rust 核心 API 示意:Node SDK @a3s-lab/lane 不暴露 QueueManagerBuilder,
// 其表面是 Lane.with_lanes([LaneConfig])/submit/subscribe/drain。
// event(P=1)/ambient(P=5) 是【自建】车道,不是 with_default_lanes 的内置车道
let qm = QueueManagerBuilder::new(emitter)
    .with_lane("event",   LaneConfig::new(1, 8).with_timeout(Duration::from_secs(60))
                            .with_retry_policy(RetryPolicy::exponential(2)), /*priority*/ 1)
    .with_lane("ambient", LaneConfig::new(0, 2), /*priority*/ 5)
    .with_dlq(1024)   // 只收一个 size:usize(emitter 已在 ::new 传入)
    .build();
```

> 诚实标注(a3s-lane 0.4.0):
> - **`event`/`ambient` 不是内置默认车道**。内置 6 车道是 `system(0)/control(1)/query(2)/session(3)/skill(4)/prompt(5)`;风洞要的语义车道必须用 `with_lane(id, LaneConfig, priority)` 自建。
> - **百万级反应绝不靠 lane 派发**。调度器是 10ms 轮询且每个 tick 只派发一条命令,稳态派发上限 ≈ **100 条/秒/调度器**,与车道 `max_concurrency` 无关(README 的 "33k–50k ops/sec" 与该实现不一致)。1k–5k 焦点的扇出,单调度器需 ~10–50 秒才能全部 spawn 完;若要更快,按 stratum 分片起多个 `QueueManager`。**百万级只能来自 ⑥ 的向量化 SQL,lane 只调度几千个焦点反应。**
> - **"抢占"只是"选下一条派发时高优先级车道优先"**,不会取消/暂停在跑的低优先级任务;`execute()` 一旦 spawn 就跑到完成或超时。没有运行中抢占。
> - **没有全局并发总闸**,只有 per-lane `max_concurrency`;"保护 a3s-power" = 各车道 max 之和,需要自己算好上限。
> - **持久化是元数据记账,不是可重放**:enqueue 时 payload 写成空 `{}`,重启后只 `load_commands` 元数据、无代码重新入队执行;挂掉时未完成命令实际丢失。所以"反应丢了能重放"这件事 P1 不能依赖 lane,要靠 a3s-event 的 durable consumer 重投。
> - DLQ 是内存有界环形(淘汰最旧),且走 DLQ 时只进内存队列 + emit 事件,**不落盘**。

**焦点记忆 —— a3s-memory 0.1.1。** `focal_agent.memory_path` 的真实后端是 `FileMemoryStore`(原子写 `index.json` + `items/{id}.json`,可恢复索引);`relevance_score = importance×0.7 + exp(-age/30d)×0.3`,配 `PrunePolicy` 做记忆老化。

> 诚实标注(a3s-memory 0.1.1):从 a3s-code 路径**只能拿到 `FileMemoryStore` / `InMemoryStore`**——a3s-code 依赖 a3s-memory 时未启用任何 feature,SQLite/sqlite-vec 后端在此路径不可达。默认 `search` 是**子串匹配,无语义/向量检索**;a3s-code 循环里的自动召回还固定 top-5、固定按 relevance、条数不可调。因此"按 opinion/议题语义相似度召回记忆"P1 做不到——焦点记忆只用于"这个人设经历过什么"的事实性回忆,不当语义检索用。**1M cohort 的向量检索本就走 Postgres/pgvector,正确地不用此 crate。**

### 4.5 退出标准(P1)

1. 1M 行 citizen 的一轮传播仍是少数几条向量化 SQL,墙钟时间与"1 万行"同数量级(只是常数变大),LLM 调用次数仍 = 焦点数 + 报告数。
2. 同一份应用代码,把 event provider 从 Memory 换成 NATS 不改业务逻辑。
3. focal 抽样的分层权重可导出、可审计(为 [`./validation.md`](./validation.md) 的误差棒做准备)。
4. 焦点记忆能跨两个先后事件复利(第二个事件的反应能召回第一个事件留下的记忆)。

---

## 5. P2 — 上 7×24

### 5.1 范围

让风洞**常驻运行**且**空闲时成本趋零**:ambient 后台日常仿真(观点向基线衰减、随机人生事件、偶尔抽样)+ a3s-ahp 监督 + a3s-gateway 做入口/SSE 看板/缩容到零。细节见 [`./runtime-operations.md`](./runtime-operations.md)。

### 5.2 产出

- ambient 车道(P1 已自建,P2 真正喂活):低优先级后台任务,被 event 车道抢占。
- a3s-ahp 2.4 监督:用 `idle`/`heartbeat` 事件驱动后台节奏,用 `depth` + `max_depth` 防失控递归。
- a3s-gateway 1.0.11:外部入口、SSE 看板透传、事件间歇期缩容。
- 成本模型落地:**成本 ∝ 焦点样本量**,空闲 GPU 成本趋零。

### 5.3 故意不做(P2)

- **不做 observer/sentry/TEE/灰度**:审计与护栏属生产硬化(P3)。P2 先把"能 7×24 且空转便宜"证出来。
- **不强求 a3s-box**:见下方缩容到零的诚实标注与 §7.1——风洞 YAGNI 明确不做 a3s-box。

### 5.4 a3s 用法(精确)

**后台监督 —— a3s-ahp 2.4(crate 2.4.0,协议 2.4)。** ambient 车道的后台 worker 在控制点发结构化事件,harness 评估回决策。最贴风洞的是 `idle` 事件 → `IdleDecision::Allow/Defer`(idle 时由 harness 决定是否跑后台整合/抽样)。

```ts
// ahp harness:idle 时决定是否跑一轮 ambient 整合;depth 防失控递归
// IdleEvent{idle_duration_ms, idle_reason, suggested_action} -> IdleDecision::Allow|Defer
```

> 诚实标注(a3s-ahp 2.4):
> - **AHP 没有内置 daemon/cron/存储/审计落库**。"7×24" 不是 AHP 自带的常驻进程——要靠 harness server 常驻并响应 `idle`/`heartbeat`;真正的定时、扩散计算、成本核算都在上层(nestify / ambient 车道)。
> - **harness 不强制执行决策**:它只回 `Decision`,执行(allow/block/defer)由 agent 自己做。
> - **无内置成本/token 计量与封顶**:`SessionStats.total_tokens` 只是 context 透传的数字,AHP 不计算不限额;`RateLimitDecision` 是机制,限额策略要自己写。
> - `depth` + `HarnessConfig.max_depth`(默认 10)可防递归失控,但"病态正反馈封顶"这类策略仍属用户代码(P3 sentry 也只提供机制,见 §6)。

**入口 / SSE 看板 / 缩容到零 —— a3s-gateway 1.0.11。**

```hcl
# gateway 缩放配置要点(ScalingConfig)
scaling {
  min_replicas        = 0       # 缩容到零
  max_replicas        = 10
  target_utilization  = 0.7
  scale_down_delay_secs = 300
  buffer_enabled      = true    # 冷启动时挂起请求等待 scale-up
  executor            = "k8s"   # 见下方诚实标注:"box" 依赖 a3s-box,风洞不做
}
```

> 诚实标注(a3s-gateway 1.0.11):
> - **看板 SSE 是"代理透传",不是网关内置推流**。gateway 自身没有产生/推送 SSE 的 dashboard 端点(管理 API 全是请求/响应 JSON)。⑦"gateway SSE 推看板"的正确含义是:**上游**(a3s-power 0.4.2 的真 token 级 SSE `chat/completions`,或 nestify 分析服务)发出 `text/event-stream`,gateway `forward_streaming()` 零缓冲透传到客户端。影响报告这一次 LLM 调用天然适合走 power 的 SSE,gateway 透传即可。
> - **缩容到零不是网关自己起停 GPU 进程**。`min_replicas=0` + Knative 式 `Autoscaler` 公式真实存在,但伸缩动作委托外部执行器:`executor="box"` 依赖 **a3s-box 的 Scale API**(而风洞 YAGNI 明确不做 a3s-box,见 §7.1),`executor="k8s"` 依赖 Kubernetes(feature=kube)。**所以风洞 P2 的缩容到零有两条诚实路径**:(a) 上 K8s,用 `K8sScaleExecutor` patch Deployment replicas;(b) 不上 K8s,则 gateway 只承担入口 + SSE 透传 + 请求缓冲,焦点 worker 池的"空闲缩到零"由编排层(nestify/ahp)自己停起进程实现,不依赖 gateway 的 executor。二选一,别假设 gateway 脱离 box/k8s 还能自动伸缩。
> - **请求缓冲的"就绪唤醒"接线待验证**:`RequestBuffer::signal_ready()`(唤醒等待者、置 Ready)被标 `#[allow(dead_code)]`,生产路径是否有调用者未确认;若 P2 依赖"冷启动缓冲后自动放行",需先验证此接线,否则缓冲请求可能多走 `Timeout`(504)路径。

### 5.5 退出标准(P2)

1. 系统能连续运行数日:event 来时 event 车道抢占、ambient 车道持续低速跑基线衰减/随机人生事件。
2. 事件间歇期焦点 worker 实例数能落到 0(经 K8s 或编排层),空闲账单接近只剩数据库 + 总线。
3. 一份影响报告能经 SSE 实时推到看板(上游产 SSE,gateway 透传)。
4. ahp 监督能在后台失控(深度/频率异常)时 `Defer`/`Block`,且这套限额逻辑是风洞自己写的(不假设 ahp 现成提供)。

---

## 6. P3 — 生产硬化

### 6.1 范围

加审计、护栏、隐私、灰度,把风洞从"能跑"变成"敢喂真实数据、敢长期生产"。

### 6.2 产出与 a3s 用法(精确)

**ground truth 审计 —— a3s-observer 0.11.0。** eBPF 零侵入审计每个智能体实际跑了什么工具、调了哪个 LLM 提供商、碰了哪些文件、连了哪些端点、是否提权。`LlmCall{sni,peer,req_bytes,resp_bytes,latency,ttft}` 在内核按 (pid,fd) 累计、socket close 时 flush——用于核对焦点 agent 的真实 LLM 调用次数/成本代理。

> 诚实标注(a3s-observer 0.11.0):
> - **仅 Linux、需 root**(CAP_BPF+CAP_PERFMON),在 Linux 6.8 + Aya 0.13 验证。
> - **"抓失控循环"是用法,不是现成功能**。observer 只提供 ground truth 事件,失控循环/速率异常的判定逻辑要风洞在消费侧自建。
> - always-on 核心只用内核 hook,**没有 LLM prompt/model/精确 token 内容**;内容需 opt-in OpenSSL uprobe(`A3S_OBSERVER_SSL=1`)且仅覆盖 OpenSSL(不含 Go crypto/tls、BoringSSL)。
> - egress 拦截 guard 仅 IPv4;argv 每槽截断 64 字节、最多 12 槽。这些是 ground truth 的边界,不是 bug,但风洞的审计规则不能假设看得到全部内容。

**运行时护栏 —— a3s-sentry 0.6.0。** 消费 observer NDJSON,经 L1 规则(µs 正则)/ L2 LLM(二次意见)/ L3 a3s-code agent(深查攻击链)三级升级判决;`Block` 时把 deny 追加到 observer 的 deny-file,由内核拦截(EPERM)。

> 诚实标注(a3s-sentry 0.6.0):
> - **默认 fail-OPEN**:升级无下一级时 allow;rules-only + fail-open 等于不执行任何 escalate 规则。风洞要安全优先必须 `A3S_SENTRY_FAIL_CLOSED=1` 或配 L2/L3。
> - **"封顶花费 / 掐死病态正反馈"没有现成原语**。sentry 内置规则全是安全向(privesc/RCE/exfil/injection),无花费追踪、无反馈环检测——风洞背景里这两项必须自写 ACL 规则或外部控制器实现。sentry 提供的是判决/拦截机制,不是成本策略。
> - **反应式**:observer 事件路径拦的是"下一个"危险动作/未来连接,被标记的动作本身已执行;真正的预执行门只在 inline `inspect_wire`(经 gateway wire feature 代理)路径。
> - 执行粗粒度且 identity-blind(按二进制路径/IP、节点全局),IPv6 egress 字面量被丢,裸名 exec-deny 被丢(须绝对路径)。
> - SAE 层代码在 sentry 内已实现,但其输入 `LlmActivations` 需 a3s-power 在 TEE 内产出,**端到端尚未打通**——风洞不应宣称 SAE/TEE 可用。

**机密推理 —— a3s-power 0.4.2 TEE【推迟启用,真实存在】。** 当且仅当喂真实人口/民调 PII 时,启用 SEV-SNP/TDX:`/v1/attestation?nonce&model` 出 attestation(报告绑定 `[nonce][model_sha256]`)、AES-256-GCM 加密模型(临时文件 drop 清零 / mlock RAM / 逐层流式)、`PrivacyProvider` 日志脱敏 + token 数舍入。

> 诚实标注(a3s-power 0.4.2):
> - **TEE 真隐私需要真实 SEV-SNP/TDX 硬件**(`/dev/sev-guest`、`/dev/tdx-guest` ioctl);无硬件时仅 `A3S_TEE_SIMULATE=1` 模拟,attestation 为占位(report_data 全 `0xAA`),**不可作真实抗读证明**。
> - **`ProxyBackend` 转发的推理脱离 TEE**:Power 作可验证前门把百万级推理转发到现有 vLLM/TGI/SGLang/OpenAI(`proxy_upstreams`),但代理推理跑在上游、不受硬件 attestation 覆盖(明确标注 "non-confidential fast path")。
> - **无 OpenAI 批处理 API**(不存在 `/v1/batches`)。"批处理"语义(百万样本离线批量推理)要在上层(a3s-lane / nestify)编排,Power 只提供单请求级并发 + 准入(`rate_limit_rps` 令牌桶 429 + `max_concurrent_requests` 排队 + `power_requests_waiting` gauge)。该准入可与 a3s-lane 的 per-lane `max_concurrency` 协同,双侧对 power 做并发封顶防 OOM。

**模型灰度 —— a3s-gateway 1.0.11。** `RevisionRouter`(按 `traffic_percent` 分流,和必须=100)+ `RolloutController::advance(error_rate, latency_p99)`(超 `error_rate_threshold=0.05` / `latency_threshold_ms=5000` 自动 rollback);另有 `mirror{service,percentage}` 影子测试新模型。

> 诚实标注(a3s-gateway 1.0.11):`RolloutController` 的类型与单步 `advance()` 真实存在,但"自动按 `step_interval_secs` 定时推进"的 driver loop 在所读代码中未确认。风洞 P3 灰度应按"手动/编排触发 `advance()`"使用,先验证是否有定时驱动再决定是否依赖自动迁移。`scale_to_zero/autoscaler/rollout` 等模块为 `pub(crate)`,稳定公开面只有 `Gateway/GatewayConfig/GatewayState` + ACL + 管理 API。

### 6.3 退出标准(P3)

1. observer 跑在所有焦点/聚光 worker 节点(Linux/root),NDJSON 落 OTel;能用其 `LlmCall` 计数核对账单。
2. sentry 以 `fail_closed` 或带 L2/L3 运行,且**封顶花费 / 反馈环检测的 ACL 规则是风洞自写的**,经 dry-run 验证。
3. 若喂真实 PII:在真 SEV-SNP/TDX 硬件上启用 power TEE,`/v1/attestation` 能出可校验报告(`a3s-power-verify` 离线校验);否则明确标注"仍用普通推理,未启 TEE"。
4. 模型升级走 revision 分流 + 手动/编排推进 rollout,错误率/延迟超阈能 rollback。

---

## 7. YAGNI 跳过清单 + 何时再加

下面四项是**真实存在或可实现、但风洞刻意不做**的能力。每项给:为什么现在不做(否则是负债)+ 触发条件(满足才加)。判据见 §1.4——**不在关键路径 且 触发条件未到,才推迟**。

| 跳过项 | 现在不做的理由 | 触发条件(满足才加) |
|---|---|---|
| **a3s-box 沙箱** | 风洞是纯推理,焦点/聚光智能体只产出结构化观点,不执行生成的代码/工具,无需 MicroVM 隔离 | 焦点/聚光开始**执行生成的代码或外部工具**(bash/工具链/插件) |
| **字面 1M 社会图** | 混合矩阵(同质性/随机块模型)已覆盖扩散;存 1M×1M 边是平方级负债 | 需模拟**具名个体的真实关系网**,或出现混合矩阵解释不了的网络效应(关键桥接节点、定向级联) |
| **每公民一次 LLM** | 违背全局判断:成本 ∝ 人口 = 数百万美元/月且撑不住吞吐;且更不准只更吵 | **永不**(样本即产品)。除非单次推理成本降几个数量级 **且** 有人愿为百万级账单买单——届时也应先质疑需求是否真实存在 |
| **TEE(power 机密计算)** | 无真实 PII;mock/合成数据用普通推理即可;TEE 需真硬件、增加构建与运维负担 | 喂**真实 PII / 受限民调数据** **且** 有合规/attestation 要求 **且** 有真 SEV-SNP/TDX 硬件 |

逐项展开:

### 7.1 a3s-box 沙箱 —— 何时再加

**现在不做**:风洞智能体的输出是 `{opinion_delta, sentiment, action, rationale}` 这类结构化数据,不是要执行的代码。a3s-code 4.1.0 虽有 `bash`/`write_file` 等直连工具,但风洞编排根本不调用它们(只调 `generate_object`)。没有不可信代码执行 = 没有沙箱需求。

**连带影响**:a3s-box 不做,直接影响 §5.4 gateway 缩容到零的 `executor="box"` 路径——所以 P2 的伸缩要么走 `executor="k8s"`,要么由编排层自管 worker 池。这是个被刻意接受的约束,不是疏漏。

**触发条件**:聚光层开始让人设"真的去做某件事"(运行用户提交的脚本、调用真实外部 API/工具链、生成并执行代码)。届时按"每个执行型会话一个 box"引入,并可顺势启用 gateway 的 `BoxScaleExecutor` 统一缩放。

### 7.2 字面 1M 社会图 —— 何时再加

**现在不做**:社会网络存**群体间混合矩阵**(`cohort mixing matrix`),公民按地域 + 人口相似度相连,而非逐条边。1M×1M 邻接是 10^12 量级,既存不下也算不动;混合矩阵把"谁影响谁"压成 stratum×stratum 的小矩阵,扩散建模够用(见 [`./data-model.md`](./data-model.md))。

**触发条件**:(a) 用户要模拟**具名个体的真实关系网**(如某具体社区/组织的真实人际图);或 (b) 出现混合矩阵无法解释的现象——关键意见领袖的定向级联、桥接节点引发的跨群体扩散。届时才对**相关子图**上真实图存储(不是全人口),其余仍走混合矩阵。

### 7.3 每公民一次 LLM —— 何时再加

**永不**。这是风洞存在的前提的反面:整个分层保真 + 样本外推架构就是为了不做这件事。LLM 成本随样本量(千级)而非人口(百万级)增长,是 agent-based modeling 几十年的常规做法,不是凑合。跑 1M 次独立 LLM 不会更准——准度靠校准/验证(见 [`./validation.md`](./validation.md)),不靠堆调用量。**唯一假想的解除条件**:单次推理成本下降几个数量级**且**确有买单方——即便如此也应先质疑"逐个体 LLM"是不是真需求,而不是默认它好。

### 7.4 TEE / power 机密计算 —— 何时再加

**现在不做**:P0–P2 用 mock/合成或公开聚合数据,没有需要硬件 attestation 保护的隐私。a3s-power 0.4.2 的 TEE 能力**真实存在但推迟启用**(见 §6.2),无硬件时只有 `A3S_TEE_SIMULATE=1` 占位模式,不能作真实证明,启用反而是构建/运维负担。

**触发条件**:三者同时满足——喂真实 PII / 受限民调数据 + 有合规或对外 attestation 要求 + 有真 SEV-SNP/TDX 硬件。届时按 §6.2 启用,并注意 `ProxyBackend` 转发的推理仍脱离 TEE(机密路径不能走 proxy)。

---

## 8. 横切关注点(贯穿全程,但不阻塞 P0)

这些不是某一阶段的特性,而是贯穿四阶段、需要在早期就留好接口、在后期才硬化的事:

- **校验闭环**(详见 [`./validation.md`](./validation.md)):P0 就留历史回测的数据钩子(接口前置、实现推迟,见 §1.4);P1 让分层权重可导出;P3 用 observer ground truth 发现仿真退化。**报误差棒,不报假装精确的点估计。** 这是项目真正的科研风险,架构只让它**可被验证**,不替你验证。
- **可观测性演进**:P0–P2 用普通日志 + a3s 各组件自带的 metrics(lane 的 p50/p99、event 的 EventMetrics、power 的 Prometheus `/metrics`);P3 才上 observer eBPF ground truth。早期别过早上 observer(仅 Linux/root,是负债)。
- **配置统一走 a3s-acl 0.2.1**:从 P0 起场景就是 `.hcl`(符合工作区 HCL 约定);但记住它是纯语法层,语义校验始终在 nestify 上层(§3.4 诚实标注)。
- **成本观测**:每阶段都要能回答"这次运行 LLM 调了几次、花了多少",且数字应始终 ≈ 焦点样本量 + 报告数,而非人口规模。一旦发现成本随人口涨,说明有人偷偷给 cohort 跑了 LLM——这是架构告警。

---

## 9. 退出标准汇总(阶段门禁)

| 阶段 | 进入下一阶段的硬门槛 |
|---|---|
| **P0 → P1** | ①→⑧ 端到端跑通;LLM 调用次数 = 焦点数 + 1,与人口无关;扩散是向量化 SQL;校验数据钩子可插历史民调 |
| **P1 → P2** | 1M 行传播仍是向量化 SQL(墙钟同数量级);Memory→NATS 不改业务码;分层权重可审计;焦点记忆跨事件复利 |
| **P2 → P3** | 连续运行数日;事件间歇期焦点实例可落到 0;报告经上游 SSE 经 gateway 透传到看板;失控限额逻辑(风洞自写)生效 |
| **P3 完成** | observer 审计落 OTel 并可核账;sentry 以 fail-closed 或带 L2/L3 运行且封顶/反馈环 ACL 自写并验证;真 PII 才启 power TEE 否则明确标注未启;模型灰度可分流可 rollback |

---

## 一句话总览

> **P0** 用 a3s-code 4.1.0 + a3s-acl 0.2.1 把 ①→⑧ 一条线跑通(10 焦点 / 1 万公民 / 零基础设施),先证科研可行;**P1** 上 a3s-event 0.3.0(NATS)/ a3s-lane 0.4.0 / a3s-memory 0.1.1,放大到 1M 人口 + 千级焦点,证规模与成本(成本 ∝ 样本量)成立;**P2** 上 a3s-ahp 2.4 + a3s-gateway 1.0.11,做 7×24 与缩容到零(诚实面对 box/k8s 执行器依赖);**P3** 上 a3s-observer 0.11.0 / a3s-sentry 0.6.0 / a3s-power 0.4.2 TEE 做审计护栏隐私灰度。全程不做 a3s-box / 字面 1M 图 / 每公民 LLM / TEE,各有明确触发条件;校验闭环接口前置、实现后置,**报误差棒不报假精确**。
