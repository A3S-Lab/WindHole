# 事件生命周期 Event Lifecycle

> 一个用户事件(新闻/政策)从发布到落快照,在风洞里走完的完整一圈。这是风洞的"主循环"。
> 关联文档:[根 README](../../README.md) · [三层智能体模型](./agent-model.md) · [数据模型](./data-model.md) · [车道调度](./runtime-operations.md) · [校准与验证](./validation.md) · [7×24 运行](./runtime-operations.md)

---

## 0. 这一圈要解决什么

核心约束(单一事实源):**LLM 成本随【样本量】增长,而非随【人口】增长**。所以这一圈里 LLM 推理只在两处发生——④ 焦点反应(几百~几千次)与 ⑦ 影响报告(一次)。其余步骤要么是纯调度(③),要么是纯向量化 SQL(⑥),零 LLM。百万级的算力发生在 ⑥,但它是数学,不是推理。

涉及的 a3s 组件与版本(以仓库为准,断言不超出其真实 API):

| 组件 | 版本 | 在本循环里的职责 |
|---|---|---|
| a3s-event | 0.3.0 | ① 发布、⑧ 完成事件;按议题/地域订阅扇出 |
| a3s-lane | 0.4.0 | ③ 焦点反应入队 + 优先级抢占 + 并发上限 |
| a3s-code(-core) | 4.1.0 | ④ 焦点会话推理 + 结构化输出 |
| a3s-memory | 0.1.1 | ④ 焦点 episodic 记忆召回/回写 |
| a3s-power | 0.4.2 | ④⑦ OpenAI 兼容推理后端;② 事件 embedding |
| a3s-gateway | 1.0.11 | ⑦ 透传上游 SSE 到看板(推迟 · P2) |
| a3s-ahp | 2.4.0 | ambient 车道的 idle 监督(推迟 · P2) |
| Postgres + pgvector | — | ⑥⑧ citizen 表、向量化 SQL、快照(非 a3s 组件) |

> 进程拓扑说明:a3s-event / a3s-lane / a3s-code-core / a3s-memory 都是 **Rust crate**(a3s-event 0.3.0 仅有 Rust crate,无 Node/Python SDK)。因此风洞的"仿真引擎"是一个 **Rust 进程**,内嵌这几个 crate;`nestify`(NestJS/TS 控制面)通过内部 API 触发场景/事件,并从 Postgres + SSE 读结果。下文 ①④⑧ 用 Rust 片段,因为它们跑在仿真引擎里。

---

## 1. 全景:核心循环 ①→⑧

```
① 发布      用户 → a3s-event.publish("policy","tax.vat.raise", …)
                     ↓  subject = events.policy.tax.vat.raise
② 定向      爆炸半径 = 议题相关度 × 人口显著度  → 命中分层集合 hit_strata
                     ↓
③ 入队      a3s-lane:event 车道(P=1)submit 每个命中分层的焦点反应,抢占 ambient(P=5)
                     ↓
④ 焦点反应   a3s-code 会话:人设(system prompt)+ 记忆(top-5 召回)+ 事件
                     →  结构化输出 {opinion_delta, sentiment, action, rationale}
                     ↓
⑤ 校准      聚合焦点反应 → 分层驱动量 delta 落 stratum_drive,扩散增益 drive_gain 等写 diffusion_params
                     ↓
⑥ 传播      对 citizen 表跑一次向量化 SQL 观点动力学 → 百万行一次 UPDATE,零 LLM
                     ↓
⑦ 聚合分析   SQL 卷出"按人口维度的迁移 + 误差棒" → 一次 LLM 写影响报告 → SSE 看板
                     ↓
⑧ 落快照    写 snapshot(时间序列)+ 发 events.sim.snapshot.committed;历史复利
```

LLM 推理只在 **④⑦**。② 可能用一次 `/v1/embeddings`(便宜,非生成式推理)。⑥ 是百万级,但零 LLM。

---

## 2. 主题命名约定(a3s-event,dot-separated)

a3s-event 0.3.0 的 subject 由 provider 的 `build_subject(category, topic)` 生成,默认布局:

```
{subject_prefix}.{category}.{topic}      // 默认 subject_prefix = "events"
```

`category_subject(category)` 默认是 `{prefix}.{category}.>`,配合 NATS 通配 `>`(多段)与 `*`(单段),`subject::subject_matches` 支持这两种通配。风洞固定如下命名空间:

```text
# 用户发布的外部事件(② 定向的入口)
events.policy.tax.vat.raise          # 政策:增值税上调
events.policy.fuel.subsidy.cut       # 政策:燃油补贴削减
events.news.factory.layoff           # 新闻:工厂裁员
events.market.fuel.price.spike       # 市场:油价飙升

# 仿真内部生命周期事件(阶段状态机)
events.sim.targeting.done            # ② 完成,带 hit_strata
events.sim.reaction.ready            # ④ 单个焦点反应就绪
events.sim.diffusion.done            # ⑥ 完成
events.sim.report.ready              # ⑦ 报告就绪
events.sim.snapshot.committed        # ⑧ 已落快照
```

订阅约定(焦点 worker 池按议题/地域订阅):

```text
events.policy.>          # 订阅所有政策类事件
events.*.fuel.price.spike # 跨 category 订阅同一具体事件类型
```

> **地域不进 subject,进 payload/metadata。** 因为 ② 的"命中分层"是算出来的(议题相关度×人口显著度),不是靠 subject 静态路由。`Event.metadata.region` 携带地域,`payload.issue_axes` 携带议题轴。需要按属性扇出时可用 routing feature 的 `Broker/Trigger`(`by_subject`/`by_attribute`,AND 语义,fire-and-forget),但它失败只记日志、不重试,不能当可靠投递用。

publish 调用(Rust,`EventBus::publish(category, topic, summary, source, payload) -> Event`):

```rust
// ① 仿真引擎接到 nestify 的"发布事件"请求后:
let evt = bus.publish(
    "policy",                        // category
    "tax.vat.raise",                 // topic → subject = events.policy.tax.vat.raise
    "增值税标准税率 7% → 10%",        // summary
    "windhole.console",              // source
    json!({                          // payload(camelCase 序列化)
        "issue_axes": ["tax", "cost_of_living"],
        "magnitude": 0.4,            // 事件强度 ∈ [0,1]
        "region_scope": "national",
        "effective": "2026-09-01"
    }),
).await?;
```

得到的 `Event`(camelCase JSON,`id` 形如 `evt-<uuid>`):

```json
{
  "id": "evt-2f9c8d1a-…",
  "subject": "events.policy.tax.vat.raise",
  "category": "policy",
  "eventType": "",
  "version": 1,
  "summary": "增值税标准税率 7% → 10%",
  "source": "windhole.console",
  "payload": { "issue_axes": ["tax","cost_of_living"], "magnitude": 0.4 },
  "timestamp": "2026-06-28T09:00:00Z",
  "metadata": { "scenarioId": "sc-thai-vat-2026", "region": "national" }
}
```

> **`publish()` 产 untyped Event:** `event_type` 为**空串**、`version` 为**数值 `1`**;`topic` 只进 subject 末段(`events.policy.tax.vat.raise`),**不**写进 `eventType` 字段。要带类型(非空 `event_type` / 指定 `version`)须改用 `Event::typed(...)` 构造后再发布。

> **持久化分工(诚实标注):** 生产用 `NatsProvider`(NATS JetStream,File 存储,默认 stream `A3S_EVENTS`,`max_age` 7 天 / `max_events` 10 万)做 **7×24 持久扇出**;但这是"近期扇出层",`history()` 走 `DeliverPolicy::Last` 是 best-effort 取数,不是全量回放。**长期历史在 Postgres 的 `snapshot` 表**(⑧),不依赖事件总线留存。`MemoryProvider` 只能收到订阅之后发布的事件(无回放、`subscribe_durable==subscribe`、`unsubscribe` 是 no-op),P0 用它够了;P1 换 `NatsProvider`,应用代码不变。

---

## 3. ① 发布

1. nestify 校验场景与事件(议题轴是否在 d 维议题空间内、强度范围、地域 scope)。
2. nestify 触发仿真引擎(内部 API),引擎用 `EventBus::publish(...)`(见 §2)把事件投上总线,subject = `events.<category>.<topic>`。
3. 焦点 worker 池与 ② 的定向器都按 subject 订阅(`events.policy.>` 等)。

P0 用 `MemoryProvider`(单进程);P1 起用 `NatsProvider` 让多 worker / 重启后仍能 durable 消费。

> at-least-once 与去重:`PublishOptions.msg_id`(`Nats-Msg-Id`)做发布去重;消费侧用 `next_manual_ack()` 拿 `ack()/nak()`,配 `SubscribeOptions{max_deliver, backoff_secs, max_ack_pending}` 暴露 NATS 原生重试与背压。**DLQ 不会自动触发**:必须消费者自己用 `should_dead_letter(received, max_deliver)` 判定 `num_delivered` 超限后手动 `dlq.handle()`。

---

## 4. ② 定向:爆炸半径 = 议题相关度 × 人口显著度

目标:不给每个分层都点火,只让**真正被这件事波及**的分层进焦点反应。对每个分层 `s` 算一个命中分数 `hit(s)`,超过阈值 `τ` 才进 `hit_strata`。

```
hit(s) = relevance(event, s) · salience(s)

relevance(event, s) = max_k∈event.issue_axes  cos( e_event , axis_k ) · |centroid_s,k|
                      ── 事件落在哪些议题轴上 × 该分层在这些轴上的立场强度

salience(s)         = w_demo(s) · susceptibilitȳ_s · region_overlap(event, s)
                      ── 人口显著度:人口权重 × 平均易感性 × 地域重叠
```

- `e_event`:事件文本经 a3s-power `/v1/embeddings` 得到的向量(② 唯一一次模型调用,便宜,非生成式)。也可跳过 embedding,直接用 `payload.issue_axes` 显式标注的议题集合 + 强度,P0 推荐后者(零模型调用)。
- `axis_k` / `centroid_s,k`:议题轴向量与分层在该议题的观点质心(来自 citizen 表聚合)。
- `τ`:命中阈值,场景级常数,写在 `.hcl`(见 [校准与验证](./validation.md))。

纯 SQL 算命中分层(P0 用显式 `issue_axes`,无需 embedding):

```sql
-- ② 命中分层:对每个分层算 hit 分,过阈进爆炸半径
WITH ev AS (
  SELECT $1::text AS event_id,
         ARRAY['tax','cost_of_living'] AS issue_axes,   -- event.payload.issue_axes
         0.4::float8 AS magnitude
),
stratum_axis AS (                 -- 分层在受影响议题上的立场强度 × 平均易感性
  SELECT c.stratum_key,
         avg(abs(c.opinion_vec[k]))  AS stance_strength,  -- |centroid_s,k|;k=受影响议题轴在向量中的索引(P0 d=1 → k=1)
         avg(c.susceptibility)      AS suscept,
         count(*)::float8 / sum(count(*)) OVER () AS w_demo  -- 人口权重
  FROM citizen c
  GROUP BY c.stratum_key
)
SELECT stratum_key,
       (stance_strength) * (w_demo * suscept) * ev.magnitude AS hit
FROM stratum_axis, ev
WHERE (stance_strength) * (w_demo * suscept) * ev.magnitude >= 0.15  -- τ
ORDER BY hit DESC;
```

输出 `hit_strata`(命中分层集合)发一条 `events.sim.targeting.done`,并交给 ③。**爆炸半径越小 = 点火的焦点越少 = LLM 花费越省**,这是成本控制的第一道闸。

---

## 5. ③ a3s-lane:入队与优先级抢占

每个命中分层下的焦点代表,各生成一个**焦点反应命令**入队。风洞用两条**自定义车道**:

> ⚠️ **诚实标注:`event` / `ambient` 不是 a3s-lane 0.4.0 的内置车道。** 内置 6 条默认车道是 `system`(P=0)/`control`(P=1)/`query`(P=2)/`session`(P=3)/`skill`(P=4)/`prompt`(P=5)。风洞用 `with_lane(...)` 自建 `event`(P=1)与 `ambient`(P=5),不调用 `with_default_lanes()`。

```rust
use a3s_lane::*;
use std::time::Duration;

let qm = QueueManagerBuilder::new(EventEmitter::new(1024))
    // event 车道:用户刚发布,高优先级(数字越小越高)
    .with_lane("event",
        LaneConfig::new(8, 64)                       // (min, max) 并发
            .with_timeout(Duration::from_secs(60))
            .with_retry_policy(RetryPolicy::exponential(2)), // 100ms 起,2x,封顶 30s
        1)
    // ambient 车道:7×24 后台日常仿真,低优先级,可被抢占
    .with_lane("ambient",
        LaneConfig::new(1, 8).with_timeout(Duration::from_secs(120)),
        5)
    .with_dlq(256)                                   // 内存有界环形 DLQ
    .build().await?;
qm.start().await?;
```

入队一个焦点反应并取回结果:

```rust
// submit(lane_id, Box<dyn Command>) 同步返回 oneshot::Receiver<Result<Value>>(无外层 Result,submit 后不加 ?)
let rx = qm.submit("event", Box::new(FocalReactionCommand { focal_id, event: evt.clone(), session }));
let reaction: serde_json::Value = rx.await??;   // {opinion_delta, sentiment, action, rationale}
```

**抢占语义(诚实标注,务必读):**

- "抢占"= 调度器选**下一条**派发时,高优先级车道(event)排在 ambient 前面。**它不会取消/暂停正在跑的 ambient 任务**——`execute()` 一旦 spawn 就跑到完成或超时。没有运行中抢占。
- 调度器是 **10ms 轮询、每个 tick 只派发一条命令**。稳态派发上限 **≈100 条/秒/调度器**,与 `max_concurrency` 无关。对于几千个焦点反应,这意味着"全部进入执行"要数十秒铺开——对风洞完全够用,因为焦点是**几千个,不是几百万个**。
- ⚠️ **严禁宣称 lane 提供百万级派发。** 百万级只来自 ⑥ 的向量化 SQL 批处理,不是 lane。lane 调度的是几千个焦点反应。
- **没有全局并发总闸**,只有 per-lane `max_concurrency`。"保护 a3s-power 不被打爆"= `event.max(64) + ambient.max(8)` 之和,再叠加 a3s-power 自身的 `max_concurrent_requests`(vLLM 式信号量,超额排队不拒)+ `rate_limit_rps`(令牌桶,超限 429)。两层一起,才是真正的并发封顶。

失败处理:`RetryPolicy::exponential(2)` 失败后 sleep 再 push 回本车道队尾重排;仍失败进 DLQ(内存有界环形,淘汰最旧)。

> **持久化是"元数据记账",不是"可重放"(诚实标注):** lane 入队时把 payload 记成空 `{}`,重启后 `load_commands` 只返回元数据、**没有任何代码重新入队执行**。引擎挂掉时未完成的焦点反应实际丢失。风洞的容错策略是:把"哪些分层待反应"记在 Postgres(`event_reaction.status`),引擎重启后由 nestify 比对 `pending` 重新 `submit`,**不依赖 lane 自身做可靠恢复**。

事件流喂看板:`qm.subscribe()` / `subscribe_filtered(fn)` 产出 `queue.command.submitted/started/completed/failed/timeout/retry/dead_lettered` 与 `queue.lane.pressure/idle` 事件,可作为 SSE 进度源(透传见 ⑦)。详见 [车道调度](./runtime-operations.md)。

---

## 6. ④ 焦点 a3s-code:结构化反应

每个焦点代表 = 一个 a3s-code 4.1.0 会话(详见 [三层智能体模型](./agent-model.md)):人设进 system prompt,记忆 = 人生经历(a3s-memory `FileMemoryStore` 落盘),推理后端指向 a3s-power。

会话装配:

```rust
let session = Agent::create("focal.acl")?
    .session(workspace, SessionOptions::default()
        .with_prompt_slots(persona_slots)               // 人设 → system prompt
        .with_file_memory(focal.memory_path)            // episodic 记忆(a3s-memory)
        .with_llm_client(power_client));                // 指向 a3s-power(OpenAI 兼容)
```

`FocalReactionCommand` 的 `execute()`(③ 里 submit 的就是它):

```rust
const REACTION_SCHEMA: &str = r#"{
  "type": "object",
  "additionalProperties": false,
  "required": ["opinion_delta","sentiment","action","rationale"],
  "properties": {
    "opinion_delta": { "type":"array", "items":{"type":"number","minimum":-1,"maximum":1}, "minItems":1, "description":"长度 d 的观点变化向量;P0 d=1 即单元素数组" },
    "sentiment":     { "type":"number", "minimum":-1, "maximum":1 },
    "action":        { "type":"string", "enum":["share","protest","ignore"] },
    "rationale":     { "type":"string", "maxLength": 400 }
  }
}"#;
// 焦点结构化输出恰 4 字段,不含 susceptibility_delta;易感性调整由 sentiment 量级 / opinion_delta 派生。
// action 为 P0 默认枚举 {share, protest, ignore},按场景可扩展。

#[async_trait]
impl Command for FocalReactionCommand {
    fn command_type(&self) -> &str { "focal.reaction" }

    async fn execute(&self) -> anyhow::Result<serde_json::Value> {
        // generate_object 内置工具:schema 强约束 JSON;记忆自动 top-5 召回注入
        let out = self.session.tool("generate_object", json!({
            "schema": serde_json::from_str::<Value>(REACTION_SCHEMA)?,
            "schema_name": "reaction",
            "prompt": format!(
                "事件:{}\n强度:{}\n这件事如何影响你?给出你的观点变化与打算。",
                self.event.summary, self.event.payload["magnitude"]),
        })).await?;

        // 反应回写记忆,供后续事件复利("这次政策我强烈反对")
        // self.session.remember_failure(...) / remember_success(...)
        // ToolCallResult.output 是 String,须先解析再取 object(不能对 out 直接下标)
        let parsed: serde_json::Value = serde_json::from_str(&out.output)?;
        Ok(parsed["object"].clone())   // {opinion_delta, sentiment, action, rationale}
    }
}
```

结构化输出示例:

```json
{ "opinion_delta": [-0.32], "sentiment": -0.6, "action": "protest",
  "rationale": "我是低收入带,VAT 上调直接压缩可支配收入,且看不到补偿措施。" }
```

> **诚实标注(a3s-code 4.1.0 真实行为):**
> - `generate_object` 的 `Auto/Strict/Json` 模式**全部回退到 Tool 模式**(合成 `emit_<schema>` 工具调用),**不是** provider 原生 `json_schema`。即便 a3s-power 0.4.2 支持 `response_format=json_schema`(JSON Schema→GBNF),a3s-code 路径当前不走该原生通道。内置 schema 校验器只覆盖子集(`type/enum/required/properties/additionalProperties/items/min-max…`),`$ref` 直接跳过。
> - 记忆自动召回**固定 top-5、固定按 relevance**,循环路径不可调召回条数;底层 `search` 是**子串匹配**(非语义),所以"按议题/观点相似度"召回记忆做不到精准语义匹配。这是已知局限,校准时要把它当噪声来源考虑(见 [校准](./validation.md))。
> - a3s-code 能拿到的记忆后端只有 `FileMemoryStore`/`InMemoryStore`(未启用 sqlite/sqlite-vec)。

---

## 7. ⑤ 校准:焦点反应 → 各分层扩散参数

把一个分层下所有焦点代表的反应,按抽样权重聚合成该分层的**驱动量 `delta`**(落 `stratum_drive` 临时表)与**扩散增益等系数**(写进 `diffusion_params`;其列定义、`stratum_drive` 与基线表 `stratum_baseline` 见 [数据模型](./data-model.md))。这是"几千次 LLM 反应外推到百万人口"的关键一跳。

对分层 `s`,由其焦点样本 `{opinion_delta_j}`(权重 `w_j`)得到:

```
delta_s      = Σ_j w_j · opinion_delta_j / Σ_j w_j   // 分层驱动量:焦点 opinion_delta 的抽样加权均值 → stratum_drive(不进 diffusion_params)
drive_gain_s = clip( f(sentiment 分布, action 分布), 0, 1 )  // 驱动增益(即 kappa 语义):反应越激烈,吸收越强
误差棒_s:由样本内方差 + 抽样权重给出区间,不报点估计
```

```sql
-- ⑤ 焦点反应聚合:分层驱动量 delta 落 stratum_drive(不进 diffusion_params),扩散系数写 diffusion_params(供 ⑥ 使用)
CREATE TEMP TABLE stratum_drive AS         -- 与 data-model §10 一致:每事件一次,承载分层驱动量 delta
SELECT
  f.stratum_key,
  sum(f.sample_weight * r.opinion_delta) / nullif(sum(f.sample_weight),0) AS delta,  -- 示意:按 sample_weight 加权的焦点 opinion_delta 均值(向量;P0 d=1)
  avg(r.sentiment)                                                        AS sentiment
FROM event_reaction r
JOIN focal_agent f ON f.id = r.focal_agent_id
WHERE r.event_id = $1
GROUP BY f.stratum_key;

INSERT INTO diffusion_params (event_id, stratum_key, decay_to_baseline, homophily_weight, confidence_bound, drive_gain, n_focal, ci95_halfwidth)
SELECT
  r.event_id,
  f.stratum_key,
  :decay_to_baseline,                                              -- 场景常数:向 stratum_baseline 衰减速率
  :homophily_weight,                                               -- 场景常数:同群接触权重
  :confidence_bound,                                               -- 场景常数:观点更新的有界约束
  least(1, greatest(0, avg(abs(r.sentiment))))                     AS drive_gain,  -- 驱动增益(kappa 语义):|sentiment| 越大,吸收越强
  count(*)                                                         AS n_focal,
  1.96 * stddev_pop(r.opinion_delta[k]) / sqrt(count(*))           AS ci95_halfwidth  -- k=本事件议题轴索引(P0 d=1 → k=1)
FROM event_reaction r
JOIN focal_agent f ON f.id = r.focal_agent_id
WHERE r.event_id = $1
GROUP BY r.event_id, f.stratum_key;
```

`ci95_halfwidth` 一路带到 ⑦ 的报告里——风洞**报误差棒,不报假装精确的点估计**。校准方法论(历史事件回测调参、分层权重可审计)在 [校准与验证](./validation.md)。

---

## 8. ⑥ 传播:向量化 SQL 观点动力学(百万行一次,零 LLM)

这是**唯一的百万级步骤**,纯集合运算,无 LLM、无逐公民循环、无逐条社会边。社会网络用**群体间混合矩阵 `cohort_mixing`**(同质性/随机块模型)卷出邻居影响,而不是 1M×1M 边(见 [数据模型](./data-model.md))。

### 8.1 示意更新式(单议题 k)

对公民 `i`(所属分层 `s=s(i)`),一步更新:

```
Δ_drive  =  drive_gain_s · delta_s             # ⑤ 焦点校准:吸收分层驱动量 delta_s(stratum_drive)
Δ_social =  homophily_weight · (m̄_i − o_i)     # 社会影响:邻居均值 m̄_i 由混合矩阵卷出
Δ_decay  = −decay_to_baseline · (o_i − b_s)    # ambient:向 stratum_baseline 基线 b_s 缓慢衰减

o_i(t+1) = clip( o_i(t) + s_i · τ_i · (Δ_drive + Δ_social) + Δ_decay ,  −1, +1 )

其中  m̄_i = Σ_s' M[s, s'] · ō_{s'}  /  Σ_s' M[s, s']     # ō_{s'} 是分层 s' 当前均值
      s_i = susceptibility_i,  τ_i = trust_i,  M = cohort_mixing 矩阵
      delta_s / drive_gain_s 来自 ⑤(stratum_drive / diffusion_params),b_s = stratum_baseline.baseline_vec
```

- `Δ_drive` 是事件主推力,强度由 ⑤ 校准的 `delta_s`(驱动量)与 `drive_gain_s`(增益)决定。
- `Δ_social` 把"邻居"折叠成**每分层一个标量** `ō_{s'}`,通过混合矩阵 `M` 加权——这就是不存 1M×1M 边的代价节省点。
- `Δ_decay` 是 ambient 项,事件间歇期也常驻跑(低速),让观点回归基线;事件爆发时被 `Δ_drive` 压过。

### 8.2 SQL 草图(P0:单议题用 `opinion_vec[1]`)

> P0 落地顺序是"1 个人口维度",所以观点就用 `opinion_vec[1]` 这一维,SQL 干净到底。d 维推广见 §8.3。

```sql
-- ⑥ 一次 UPDATE 刷新爆炸半径内所有公民的观点;百万行集合运算,零 LLM
WITH params AS (                       -- ⑤ 校准产物(canonical 列)
  SELECT stratum_key, decay_to_baseline, homophily_weight, drive_gain
  FROM diffusion_params WHERE event_id = $1
),
stratum_mean AS (                      -- 各分层当前观点均值 ō_{s'}
  SELECT stratum_key, avg(opinion_vec[1]) AS mean_k FROM citizen GROUP BY stratum_key
),
neighbor AS (                          -- 混合矩阵把邻居卷成"每分层一个标量" m̄;cohort_mixing.src/dst 经 cohort_group 映射 stratum_key
  SELECT g_src.stratum_key AS stratum_key,
         sum(m.weight * sm.mean_k) / nullif(sum(m.weight), 0) AS mix_k
  FROM cohort_mixing m
  JOIN cohort_group g_src ON g_src.id = m.src
  JOIN cohort_group g_dst ON g_dst.id = m.dst
  JOIN stratum_mean  sm   ON sm.stratum_key = g_dst.stratum_key
  GROUP BY g_src.stratum_key
)
UPDATE citizen c
SET opinion_vec = opinion_vec                                       -- 整向量更新(P0 d=1 即 opinion_vec[1])
      + (c.susceptibility * c.trust) * (p.drive_gain * d.delta)     -- Δ_drive:吸收分层驱动量 delta(stratum_drive,向量)
      + (c.susceptibility * c.trust) * p.homophily_weight
          * (n.mix_k - c.opinion_vec[1])                            -- Δ_social:邻居均值 m̄(示意,作用于当前维)
      - p.decay_to_baseline * (c.opinion_vec - b.baseline_vec),     -- Δ_decay:把 opinion_vec 拉向 stratum_baseline.baseline_vec
    updated_at = now()
FROM params p
JOIN stratum_drive    d ON d.stratum_key = p.stratum_key
JOIN stratum_baseline b ON b.stratum_key = p.stratum_key
JOIN neighbor         n ON n.stratum_key = p.stratum_key
WHERE c.stratum_key = p.stratum_key
  AND c.stratum_key = ANY(:hit_strata);   -- 只刷爆炸半径命中的分层
```

`homophily_weight`(社会影响)、`decay_to_baseline`(衰减率)、`confidence_bound`(有界约束)是场景级扩散常数,写在 `.hcl`,⑤ 校准时连同算得的 `drive_gain` 一起落 `diffusion_params`;各分层基线 `baseline_vec` 在 `stratum_baseline` 表(a3s-acl 0.2.1 解析为 AST,**仅语法层、不求值**,语义校验由 nestify 做):

```hcl
diffusion "tax" {
  homophily_weight  = 0.15   # 社会影响 / 同群接触权重
  decay_to_baseline = 0.02   # 向 stratum_baseline 衰减速率
  confidence_bound  = 0.6    # 观点更新的有界约束
  hit_threshold     = 0.15   # ② 的 τ
}
```

### 8.3 d 维推广(P1+)

`opinion_vec vector(d)`(pgvector)保留给**定向相似度**(② 的 `cos(e_event, axis)`)。动力学本身既可对"本事件激活的若干议题维度"逐维跑上面的标量 SQL(`opinion_vec[k]`),也可在受影响维度上做向量减法批量更新。把 d 控制在事件实际触及的议题子集上,避免全维空转。多维公式与混合矩阵的张量化细节放 [数据模型](./data-model.md)。

> 一次 UPDATE 跑百万行的成本量级 = 一次全表扫 + 几个分层级聚合,毫秒~秒级,**与焦点样本量无关**。这正是"成本 ∝ 样本量,不 ∝ 人口"在传播步的体现。

---

## 9. ⑦ 聚合分析与一次 LLM 报告

### 9.1 SQL 卷出"按人口维度的迁移 + 误差棒"

把百万行的前后差,卷成几十行"人口维度 × 迁移量"的表(对照**上一 tick** 的逐公民快照 `snapshot_full`):

```sql
-- ⑦ 迁移卷积:百万行 → 按人口维度的迁移摘要(喂给一次 LLM)
SELECT
  c.region,
  c.income_band                                   AS income_band,
  count(*)                                         AS n,
  avg(c.opinion_vec[k] - s.opinion_vec[k])        AS mean_shift,   -- k=本事件议题轴索引(P0 d=1 → k=1)
  stddev_pop(c.opinion_vec[k] - s.opinion_vec[k]) AS shift_sd,
  avg((c.opinion_vec[k] < -0.3)::int)::float8     AS oppose_share,
  d.ci95_halfwidth                                AS focal_ci95   -- ⑤ 带过来的误差棒
FROM citizen c
JOIN snapshot_full s   ON s.citizen_id = c.id AND s.tick = :prev_tick  -- 事件前=上一 tick 的逐公民快照;当前 tick 的快照⑧才写,JOIN $1 会得空集
JOIN focal_agent  f    ON f.id = c.representative_id
JOIN diffusion_params d ON d.stratum_key = f.stratum_key AND d.event_id = $1
GROUP BY c.region, income_band, d.ci95_halfwidth
ORDER BY abs(avg(c.opinion_vec[k] - s.opinion_vec[k])) DESC;
```

### 9.2 一次 LLM 写影响报告

把上面的摘要表 + 误差棒丢给 a3s-power 0.4.2 `/v1/chat/completions`(OpenAI 兼容,真 token 级 SSE 流),**一次调用**写叙事:

```jsonc
// POST {a3s-power}/v1/chat/completions   (stream:true → 真 SSE token 流)
{
  "model": "windhole/analyst",
  "stream": true,
  "stream_options": { "include_usage": true },
  "messages": [
    { "role": "system",
      "content": "你是社会影响分析师。只依据给定的聚合迁移与误差棒写报告;凡数字必带区间,严禁臆造精确点估计。" },
    { "role": "user",
      "content": "事件:增值税 7%→10%。\n按人口维度的迁移摘要(含 95% CI):<上面 SQL 的 JSON>" }
  ]
}
```

整个事件全程 LLM 调用量 = ④ 的几百~几千次 + ⑦ 的一次,**几千次量级**,不是几百万。

### 9.3 SSE 推看板(诚实标注 · 推迟 P2)

```
a3s-power(真 SSE token 流)
  └─▶ nestify 分析服务(把 token 流 + ③ 的 queue.* 进度事件合成 text/event-stream)
        └─▶ a3s-gateway 1.0.11 forward_streaming 字节级透传(零缓冲,首 token 立刻到)
              └─▶ 浏览器看板
```

> ⚠️ **a3s-gateway 本身不产生/不内置看板推流端点。** 它的管理 API(`/api/gateway/*`)全是请求/响应 JSON,无 SSE。"gateway SSE 推看板"= **上游(a3s-power 或 nestify)发 SSE,网关反代透传**。`min_replicas=0` 缩容到零依赖外部执行器(`executor="box"` 走 a3s-box Scale API、`executor="k8s"` 走 Kubernetes),脱离这两者缩放决策无落地执行器。整个 gateway/SSE/缩容到零是 **P2** 才上,P0/P1 直接由 nestify 暴露 SSE 即可。

---

## 10. ⑧ 落快照:历史复利

把本次扩散后的状态落两张快照:**每 tick 写聚合 `snapshot`(K 行,`stratum_key` × `opinion_mean` 等)**,并**对命中分层 `hit_strata` 写逐公民 `snapshot_full`**(供下一个事件的 ⑦ 按 `prev_tick` 逐公民对比),作为下一个事件的起点——历史在这里复利。

```sql
-- ⑧a 聚合快照:每 tick 落 K 行(每分层一行),时间序列/误差棒/回测主载体
INSERT INTO snapshot (event_id, stratum_key, tick, n, opinion_mean, opinion_var, trust_mean, emotion_mean)
SELECT $1, stratum_key, :tick, count(*), avg(opinion_vec),          -- 示意:逐维聚合
       array[var_pop(opinion_vec[1])], avg(trust), avg(emotion)
FROM citizen GROUP BY stratum_key;

-- ⑧b 逐公民快照:对命中分层每 tick 也写(下个事件的 ⑦ 把它当"上一 tick 事件前"基线 JOIN)
INSERT INTO snapshot_full (tick, citizen_id, opinion_vec, taken_at)
SELECT :tick, id, opinion_vec, now() FROM citizen WHERE stratum_key = ANY(:hit_strata);
```

发一条完成事件,关闭这一圈:

```rust
bus.publish("sim", "snapshot.committed",
    format!("{} 扩散完成,已落快照", evt.id), "windhole.engine",
    json!({ "eventId": evt.id, "rows": affected_rows })).await?;
// subject = events.sim.snapshot.committed
```

> 长期历史的真相源是 Postgres `snapshot` 表(可全量回放、可审计),**不是** a3s-event 总线(JetStream 默认 7 天 / 10 万条,是近期扇出层)。下一个事件从新状态出发,焦点的 episodic 记忆(a3s-memory)也已记下本次反应,双重复利。

---

## 11. 7×24 与 ambient(衔接,详见 runtime-operations.md)

- 事件间歇期,`ambient` 车道(P=5)低速跑 `Δ_decay`(观点向基线衰减)、随机人生事件、偶尔抽样焦点"最近过得怎样"。事件一来,`event`(P=1)抢占——但记住 §5 的诚实标注:抢占只影响"下一条派发顺序",不杀正在跑的 ambient 任务。
- a3s-ahp 2.4.0 用 `idle` 事件 → `IdleDecision::Allow/Defer` 监督 ambient 何时跑后台整合。**AHP 只回决策、不替你执行、不自带 cron/调度守护**;7×24 常驻靠仿真引擎自己常驻并响应 idle/heartbeat。(推迟 · P2)
- 缩容到零见 §9.3。(推迟 · P2)

---

## 12. LLM 调用预算(一次事件)

| 步骤 | LLM? | 次数量级 | 后端 |
|---|---|---|---|
| ② 定向(可选 embedding) | 半 | 0~1(P0 用显式 issue_axes 则为 0) | a3s-power `/v1/embeddings` |
| ④ 焦点反应 | ✅ 生成式 | 命中分层 × 每分层焦点数,**几百~几千** | a3s-power `/v1/chat/completions`(经 a3s-code) |
| ⑥ 传播 | ❌ | 0(百万行 SQL) | Postgres |
| ⑦ 影响报告 | ✅ 生成式 | **1** | a3s-power `/v1/chat/completions` |
| 合计 | | **几千次量级,与人口规模无关** | |

---

## 13. 推迟项一览(YAGNI / 分阶段)

| 项 | 阶段 | 说明 |
|---|---|---|
| NATS 版 a3s-event(durable 扇出) | P1 | P0 用 `MemoryProvider`(无回放),代码不变可切 `NatsProvider` |
| a3s-lane 优先级车道 + 抢占 | P1 | P0 可直接顺序 `submit` 几个焦点,不必先上车道 |
| d 维向量动力学 | P1 | P0 = 1 议题标量列 |
| a3s-gateway 入口 + SSE 透传 + 缩容到零 | P2 | P0/P1 由 nestify 直接暴露 SSE |
| a3s-ahp ambient 监督 | P2 | 7×24 日常仿真上线时 |
| a3s-observer 审计 / a3s-sentry 护栏 | P3 | 生产硬化;抓失控循环、封顶花费需自写消费侧逻辑(非现成功能) |
| a3s-power TEE(SEV-SNP/TDX) | P3 / 暂不做 | 无真实 PII 时不需要;真实存在但推迟启用 |
| generate_object provider 原生 json_schema | 未接线 | 当前实为 Tool 模式合成调用,非阶段问题,是 a3s-code 现状 |

---

## 14. 交叉引用

- [根 README](../../README.md) — 风洞总览与一句话架构
- [三层智能体模型](./agent-model.md) — Cohort / Focal / Spotlight 与抽样外推
- [数据模型](./data-model.md) — citizen / focal_agent / event / snapshot / cohort_mixing schema
- [车道调度](./runtime-operations.md) — a3s-lane 车道、抢占、并发上限、背压的完整说明
- [校准与验证](./validation.md) — 历史回测、分层权重审计、误差棒方法论
- [7×24 运行](./runtime-operations.md) — ambient 车道、a3s-ahp 监督、缩容到零
