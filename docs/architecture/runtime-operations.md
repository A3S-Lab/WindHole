# 运行与运维 · Runtime & Operations

> 风洞 WindHole 如何 7×24 撑住、部署成什么样、花多少钱、运行期靠什么观测和兜底。
> 本文是 [`./overview.md`](./overview.md) 的运行期展开,数据与循环细节见 [`./data-model.md`](./data-model.md)、[`./event-lifecycle.md`](./event-lifecycle.md),分层抽样语义见 [`./agent-model.md`](./agent-model.md),校验风险见 [`./validation.md`](./validation.md),阶段顺序见 [`./roadmap.md`](./roadmap.md)。

本文档所有 a3s 能力断言均落在各组件真实 API 上,并注明组件与版本。凡 a3s 不提供、需风洞自建的,显式标注「自建」;凡按落地顺序推迟启用的,标注「推迟(P3)/(YAGNI)」。

---

## 0. 一句话

> 7×24 不是"一直烧 GPU",而是 **绝大多数时间在跑零 LLM 的群体层 SQL**;`ambient` 低优先级车道维持日常,`event` 高优先级车道在用户发事件时点火并抢占,事件间歇 **缩容到零** 让 GPU 成本趋零。成本随 **焦点样本量 × 事件频次** 走,与 1M 人口解耦。

---

## 1. 7×24 如何撑住

### 1.1 两条车道:`ambient` vs `event`

风洞用 **a3s-lane 0.4.0**(`a3s_lane`,`crates/lane`)做优先级车道调度。

关键事实:**`event` 与 `ambient` 不是 lane 的内置车道**。a3s-lane 的内置默认 6 车道是 `system(P=0)/control(P=1)/query(P=2)/session(P=3)/skill(P=4)/prompt(P=5)`(`manager.rs::with_default_lanes` / `queue.rs`)。风洞要的两条车道 **必须用 `with_lane(id, LaneConfig, priority)` 自建**(数字越小优先级越高):

```rust
// a3s-lane 0.4.0 · 以下为 Rust 核心 API 示意;Node SDK @a3s-lab/lane 不暴露 QueueManagerBuilder,其表面为 Lane.with_lanes([LaneConfig])/submit/subscribe/drain
use a3s_lane::{QueueManagerBuilder, LaneConfig, RetryPolicy, EventEmitter};
use std::time::Duration;

let qm = QueueManagerBuilder::new(EventEmitter::new(1024))
    // 高优先级:用户刚发布的事件 → 受影响分层的焦点反应
    .with_lane("event", LaneConfig::new(/*min*/ 1, /*max*/ 32)
        .with_timeout(Duration::from_secs(120))
        .with_retry_policy(RetryPolicy::exponential(3))   // 100ms 起,2x,封顶 30s
        .with_pressure_threshold(64),
        /*priority*/ 1)
    // 低优先级:后台日常仿真(观点衰减触发、随机人生事件、偶尔抽样焦点)
    .with_lane("ambient", LaneConfig::new(0, 4)
        .with_timeout(Duration::from_secs(60))
        .with_retry_policy(RetryPolicy::fixed(2, Duration::from_secs(5))),
        /*priority*/ 5)
    .with_dlq(1024)        // 内存有界环形 DLQ
    .with_metrics()        // p50/p90/p95/p99 延迟直方图
    .with_alerts()
    .build().await?;
qm.start().await?;
```

- `submit(lane_id, Box<dyn Command>) -> oneshot::Receiver<Result<Value>>`:把一次焦点反应作为一条命令投到 `event` 车道。
- 焦点反应命令的 `execute()` 内部去调 **a3s-code 会话**(见 [`./agent-model.md`](./agent-model.md)),产出结构化 `{opinion_delta, sentiment, action, rationale}`。
- `ambient` 车道承载步骤里没有"用户事件"的日常维护:大部分是触发群体层 SQL(零 LLM),少量是抽样焦点会话。

### 1.2 抢占的真相(必须诚实)

文档里说 "`event` 抢占 `ambient`",在 a3s-lane 里的 **精确含义是**:调度器在 **挑下一条要派发的命令** 时,按车道优先级排序、先派发高优先级车道(`event` P=1)的队首。

它 **不是** 运行中抢占:

- 已经 `spawn` 出去在跑的 `ambient` 命令 **不会被取消或暂停**,`execute()` 一旦开始就跑到完成或 `with_timeout` 超时(`queue.rs`)。lane **没有真正的运行中抢占**。
- 因此 "`event` 抢占" 的实际效果是:新到的高优先级反应 **插队到派发顺序最前**,而不是腾出正在被 `ambient` 占用的并发槽。要让 `event` 能立刻拿到 a3s-power 并发,靠的是 **给 `ambient` 配小的 `max_concurrency`**(上例 `ambient` max=4,`event` max=32),而非靠杀掉在跑的后台任务。

> 设计含义:`ambient` 车道的 `max_concurrency` 要克制,给 `event` 留出 a3s-power 并发余量。这是一条 **配置纪律**,不是 lane 自动保证的。

### 1.3 派发节流与背压

- **派发上限 ≈ 100 条/秒/调度器**:调度器是 10ms 轮询,每个 tick 只派发一条命令(`schedule_next()` 派完第一条即 `break`,再 `sleep(10ms)`,`queue.rs:513-520,688`)。这是 lane 的真实节流,**与车道 `max_concurrency` 无关**。
  - 含义:若一个事件命中 600 个焦点,把这 600 条反应 **全部入队派发** 需 ≈6 秒(单调度器)。这只是"点火铺开"的节流;反应一旦派发,就在 `max_concurrency` 内并发跑,不互相等。
  - **严禁** 宣称 lane 提供百万级派发。README 的 "33k–50k ops/sec" 与该实现不一致。**百万级只来自群体层向量化 SQL,不来自 lane**(见 [`./event-lifecycle.md`](./event-lifecycle.md) 步骤⑥)。
- **背压可观测**:`with_pressure_threshold(n)` + 事件 `queue.lane.pressure` / `queue.lane.idle`;`QueueMonitor::with_config(MonitorConfig{interval, pending_warning_threshold, active_warning_threshold})` 周期巡检;`metrics()` 出 p50/p90/p95/p99 延迟直方图(`monitoring`/`metrics` feature,默认开)。
- **临近期限提优(可选)**:`distributed` feature 的 `PriorityBoostConfig::standard/aggressive`,临近 deadline 把优先级数字 `saturating_sub`(过期置 0);`RateLimitConfig::per_second/...` 配 `RateLimiter` 做车道限速。

### 1.4 并发上限"保护 a3s-power":两道闸,没有单一总闸

- **lane 侧**:只有 **per-lane `max_concurrency`**,**没有全局并发上限**。"保护 a3s-power" 实际等于 **各车道 max 之和**(上例 32+4=36),没有单一总闸。要收紧总量,得自己算各车道 max 之和。
- **power 侧**:**a3s-power 0.4.2** 自带 `max_concurrent_requests`(`server/limiter.rs`,vLLM 式信号量,**超额排队不拒**,`power_requests_waiting` gauge),以及 `rate_limit_rps`(令牌桶,超限 429)。这是 power 自己的总并发闸,排队保护 GPU 显存/EPC 不 OOM。
- 推荐配置:**lane 各车道 max 之和 ≤ a3s-power `max_concurrent_requests`**,让背压在 lane 侧以"队列变深 + pressure 事件"暴露,而不是堆在 power 的等待信号量里。可选再加 **a3s-gateway 1.0.11 的 `ConcurrencyLimiter`**(`scaling/concurrency.rs`,`container_concurrency`,按后端连接数选最闲后端)作网关侧补充。

### 1.5 持久性:诚实交代,7×24 的"真持久"在 NATS 不在 lane

- **lane 的持久化是"元数据记账",不可重放**:`enqueue` 时 `StoredCommand.payload` 写成空 `{}`(`queue.rs:268`),重启后 `load_commands` 只返回元数据、**没有任何代码重新入队执行**。**进程挂掉时,未完成的焦点反应实际丢失**。
- **lane 的 DLQ 是内存有界环形**(淘汰最旧),且调度器走 DLQ 时只 push 内存 `DeadLetterQueue` + emit 事件,**不会落盘** `storage.save_dead_letter`。
- 结论:**焦点反应的至少一次交付与 7×24 持久,押在 a3s-event/NATS,不押在 lane**。lane 进程视为 **可随时重启的无状态 worker**:它崩了,事件还在 NATS JetStream 里,durable consumer 重连后重投未 ack 的事件(见 §1.6)。lane 只负责"把当下这批反应按优先级派出去"。

### 1.6 事件层:7×24 持久扇出(a3s-event)

风洞用 **a3s-event 0.3.0**(`a3s_event`)做 provider 无关的事件总线,生产后端是 **NATS JetStream**(`NatsProvider::connect`,底层 async-nats 0.38,pull consumer + `AckPolicy::Explicit`)。

```rust
// a3s-event 0.3.0 · NATS JetStream 持久扇出配置
NatsConfig {
    url: "nats://nats:4222".into(),
    stream_name: "A3S_EVENTS".into(),   // 默认
    subject_prefix: "events".into(),    // subject = events.<category>.<topic>
    storage: StorageType::File,         // 7×24 持久;Memory 仅单进程/测试
    max_events: 100_000,                // 默认 10 万条
    max_age_secs: 7 * 24 * 3600,        // 默认保留 7 天
    ..Default::default()
}
```

- **按议题/地域订阅**:subject 形如 `events.policy.tax_vat_raise`;通配 `events.policy.>`(某议题全部)、`events.*.tax_vat_raise`。焦点 worker 按它所代表分层关心的 subject 建 **durable pull consumer**(`subscribe_durable`),断线重连后从未 ack 处续投。
- **at-least-once + 手动 ack/nak**:`next_manual_ack() -> PendingEvent` 暴露 `.ack()/.nak()`;`SubscribeOptions{ max_deliver, backoff_secs, max_ack_pending, ack_wait_secs }` 直通 NATS 原生重试与背压。这正是"lane 进程崩了不丢事件"的来源:反应没成功就别 ack,NATS 会重投。
- **诚实标注(需风洞自建的兜底)**:
  - **DLQ 不会自动接到消费链路**:`EventBus` 存了 `dlq_handler` 但投递路径从不自动调 `handle()`。风洞消费侧必须 **自己** 用 `should_dead_letter(received, max_deliver)` 判定 `num_delivered` 超限,再手动 `dlq.handle()`。「自建」
  - **鉴权只支持 token**:`NatsConfig.credentials_path` 字段存在但 **未接线**(`client.rs:453-463` 只应用 `token`),NKey/JWT 凭证文件被忽略。生产网络隔离上,当前只能用 token 或无鉴权。
  - `MemoryProvider` 不回放历史、`subscribe_durable==subscribe`、`unsubscribe` 是 no-op——**P0 可用 Memory 跑通,P1 换 NATS 才有真持久**(应用代码不变,见 [`./roadmap.md`](./roadmap.md))。

---

## 2. a3s-gateway:入口 / SSE 透传 / 缩容到零

风洞入口与流量层是 **a3s-gateway 1.0.11**(MSRV 1.88)。它在运行期承担三件事。

### 2.1 缩容到零(7×24 可负担的关键)

- `ScalingConfig`(`config/scaling.rs`):`min_replicas=0`(缩容到零)、`max_replicas=10`、`container_concurrency`、`target_utilization=0.7`、`scale_down_delay_secs=300`、`executor`(`"box"|"k8s"`)。
- `Autoscaler::compute_desired_replicas = ceil((in_flight + queue_depth) / (cc × util))`,clamp 到 `[min, max]`(Knative 式公式,`scaling/autoscaler.rs`)。事件间歇 `in_flight=0 && queue_depth=0` → desired→0,过 `scale_down_delay_secs`(默认 5 分钟)后 worker 池缩到零,**空闲 GPU 成本趋零**。
- **诚实标注:autoscaler 的度量来源缺口**。公式里的 `in_flight`/`queue_depth` 是 **经网关 HTTP 请求路径** 统计的在途/排队数;而焦点 worker 池由 **NATS 扇出驱动、不在网关请求路径上**,网关默认 **看不到焦点负载**。因此上面"`in_flight=0 && queue_depth=0` → 缩零"只严格成立于网关侧 HTTP 流量归零的场景。要 **据焦点负载缩容到零**,须接 **自定义指标(KEDA 式,按 NATS 队列深度/lane 在途数驱动)**,或 **令焦点触发经网关入口** 让其落在 HTTP 请求路径上——否则缩放只反映网关侧流量,与焦点池真实忙闲脱节。「自建/待接线」
- **诚实标注:网关自己不起停 GPU 进程**。缩放动作委托外部执行器:
  - `executor="box"` → `BoxScaleExecutor` 调 a3s-box 的 Scale API(`HTTP POST {base_url}/v1/scale/{service}`)。但 **风洞 YAGNI 明确不上 a3s-box**,故此路 **推迟(YAGNI)**。
  - `executor="k8s"` → `K8sScaleExecutor` patch Deployment replicas,**需 `feature=kube`**。这是风洞缩容到零的 **落地执行器**:焦点 worker 池作为 K8s Deployment,网关按公式 patch 副本数。
  - 脱离 box 与 k8s,缩放决策 **没有落地执行器**(只剩 `MockScaleExecutor`)。
- **冷启动缓冲(谨慎使用)**:`buffer_enabled=true` 时 `RequestBuffer` 在无健康后端时挂起请求等扩容,`wait_for_backend()` 返回 `Ready/Timeout(504)/Overflow(503)/Shutdown(503)`。但 `signal_ready()`(唤醒等待者)在源码里标 `#[allow(dead_code)]`,**生产路径是否有调用者未确认**——若风洞依赖"冷启动缓冲后自动放行",**须先验证此接线**,否则可能多走 Timeout 路径。「待验证」

### 2.2 SSE:透传,不是网关产生

- 看板实时流(步骤⑦:影响报告)走 SSE。gateway 的 `proxy/streaming.rs::forward_streaming()` 是 **字节流透传**(`response.bytes_stream()`,**零响应缓冲**,首 token 立即到客户端),`is_streaming_request()` 检测 `Accept: text/event-stream`,`STREAM_IDLE_TIMEOUT_SECS=300` 是 **空闲(per-read)超时,非总时限**。
- **诚实标注**:gateway **自身没有产生/推送 SSE 的 dashboard 端点**;其管理 API(`dashboard.rs`)全是请求/响应 JSON。"gateway SSE 推看板" 的正确理解是:**上游服务(a3s-power 真 token 流,或 nestify 分析服务)发出 `text/event-stream`,网关透传**——不是网关内置看板推流。
- a3s-power 0.4.2 的 `/v1/chat/completions` 是 **真 token 级 SSE**(`axum::response::sse`,role→content chunk(TTFT)→usage→`[DONE]`),适合直接当 SSE 源透传给看板。

### 2.3 灰度(P3,模型升级用)

`RevisionRouter`(`traffic_percent` 必须和=100)+ `RolloutController::advance(error_rate, latency_p99_ms)`,`error_rate_threshold=0.05` / `latency_threshold_ms=5000` 超阈自动 rollback;另有 `mirror{service, percentage}` fire-and-forget 影子测试新模型。**诚实标注**:`RolloutController` 的 **按时自动推进 driver loop 在所读代码未见**,单步逻辑真实存在但"自动按时迁移"调度接线未确认;rollout/autoscaler/buffer 等模块为 `pub(crate)`,**稳定公开面只有** `Gateway/GatewayConfig/GatewayState/HealthStatus + ACL + 管理 API + CLI`。模型灰度属 **P3**。

---

## 3. a3s-ahp:监督 7×24 后台仿真 worker

`ambient` 车道的后台日常仿真由 **a3s-ahp 2.4.0**(协议版本 2.4)监督。

- **核心原语是 `idle` 事件**:ambient worker 在控制点发 `IdleEvent{idle_duration_ms, idle_reason, suggested_action}`,harness 回 `IdleDecision::Allow/Defer`——由 harness 决定 **现在是否该跑一轮后台整合**(观点衰减、随机人生事件、抽样焦点)。`examples/test_ahp_idle_detection.py` 即此模式。配合 `heartbeat` 事件做存活上报。
- **递归/失控防护**:`AhpEvent.depth` + `HarnessConfig.max_depth`(默认 10)防后台任务无限自我触发递归。
- **背压钩子(机制非策略)**:`rate_limit` 事件 → `RateLimitDecision::Retry/Queue/Skip`(`RateLimitType::LlmTokenLimit/LlmRequestLimit/...`)可作 ambient 的封顶/背压协议钩子。
- **诚实标注**:
  - **AHP 不是 daemon、不带 cron/存储/审计落库**。它只是 JSON-RPC 协议 + client/server 派发。"7×24 常驻" 是 **harness server 自己常驻并响应 `idle`/`heartbeat`**;真正的扩散计算、成本核算、定时,都在 harness/上层 **自建**。「自建」
  - **AHP 不强制执行决策**:README 明言 "agent owns enforcement of returned decisions"。AHP 只回 `Decision`,执行(真去跑/真去 Defer)由 worker 自己做。
  - **AHP 不计量 token/不限额**:`SessionStats.total_tokens` 只是 context 透传数字,`RateLimitDecision` 是机制,**限额策略是风洞代码**。封顶花费见 §5.4。
  - 专用决策事件(`idle`/`rate_limit` 等)**不可批处理**,必须 `send_typed_event` 单发;通用 `Decision` 事件可 `send_batch` 摊薄传输开销(批响应决策数必须等于事件数,handler 失败转 `Block` fail-closed)。
  - 可选用 `run_lifecycle`/`task_list`/`verification` 事件给出 **可审计、可回放的状态快照**,契合 [`./validation.md`](./validation.md) 的"分层权重可审计/发现仿真退化"。

---

## 4. 部署拓扑

```mermaid
graph TB
  subgraph 客户端
    UI[看板 / API 客户端<br/>Accept: text/event-stream]
  end

  subgraph 入口层
    GW[a3s-gateway 1.0.11<br/>路由 / SSE 透传 / 缩容到零<br/>min_replicas=0, executor=k8s]
  end

  subgraph 控制面
    NEST[nestify · NestJS DDD<br/>场景/事件/人口管理 + 分析 API<br/>Kysely 编排]
  end

  subgraph 群体层 数据
    PG[(Postgres + pgvector<br/>citizen 1M+ / opinion_vec<br/>mixing matrix / snapshot)]
  end

  subgraph 事件层
    NATS[(NATS JetStream<br/>a3s-event 0.3.0<br/>File 存储 / 7天 / durable)]
  end

  subgraph 焦点 worker 池  ·  K8s Deployment 可缩到零
    LANE[a3s-lane 0.4.0<br/>event P=1 / ambient P=5]
    CODE[a3s-code 4.1.0 会话<br/>persona+memory→结构化输出]
    MEM[(a3s-memory 0.1.1<br/>FileMemoryStore episodic)]
    AHP[a3s-ahp 2.4.0 harness<br/>监督 ambient idle/heartbeat]
  end

  subgraph 推理层
    POWER[a3s-power 0.4.2<br/>OpenAI 兼容 / 真 SSE<br/>max_concurrent_requests 信号量]
    GPU[GPU]
  end

  subgraph 运行期护栏 观测  ·  P3
    OBS[a3s-observer 0.11.0<br/>eBPF DaemonSet · NDJSON]
    SENT[a3s-sentry 0.6.0<br/>L1/L2/L3 → deny-file]
    OTEL[OTel Collector → 看板]
  end

  UI -->|HTTPS / SSE| GW
  GW -->|REST| NEST
  GW -->|SSE 透传| POWER
  NEST -->|发布事件| NATS
  NEST -->|向量化 SQL 批处理| PG
  NATS -->|durable 扇出| LANE
  LANE --> CODE
  CODE --> MEM
  CODE -->|OpenAI 兼容 + 结构化输出| POWER
  POWER --- GPU
  AHP -.->|idle/heartbeat 监督| LANE
  CODE -->|焦点反应回写| PG
  NEST -->|聚合/影响报告 一次 LLM| POWER

  OBS -.->|审计每节点| LANE
  OBS -.->|审计| POWER
  OBS -->|NDJSON| SENT
  OBS -->|NDJSON| OTEL
  SENT -.->|Block 追加 deny| OBS
```

各面职责(对应唯一事实源的组件映射):

| 面 | 组件 | 运行期职责 | 伸缩特性 |
|---|---|---|---|
| **入口** | a3s-gateway 1.0.11 | 路由 / SSE 透传 / 触发缩容到零 | 自身轻量,常驻 |
| **控制面** | nestify(NestJS DDD,Kysely)| 场景/事件/人口管理、定向(爆炸半径)、聚合分析、发布事件、跑群体层 SQL | 常驻,无 GPU |
| **群体层** | Postgres + pgvector | `citizen` 1M+ / `opinion_vec` / 混合矩阵 / `snapshot`;百万行向量化 SQL 一次刷新 | 垂直扩,有状态 |
| **事件层** | NATS JetStream(a3s-event)| 持久扇出、durable consumer、at-least-once | 常驻,持久 |
| **焦点 worker 池** | a3s-lane + a3s-code + a3s-memory(+ a3s-ahp 监督)| 调度并执行焦点/ambient 反应,结构化输出 | **K8s Deployment,事件间歇缩到零** |
| **推理层** | a3s-power 0.4.2 + GPU | OpenAI 兼容推理、真 SSE、并发信号量 | 跟随 worker 池伸缩,缩零省 GPU |
| **护栏/观测(P3)** | a3s-observer + a3s-sentry + OTel | eBPF ground truth、运行时否决、指标聚合 | observer 每节点 DaemonSet |

> 数据持久三处:**群体状态在 Postgres、事件在 NATS、焦点 episodic 记忆在 a3s-memory `FileMemoryStore`(原子写、可恢复索引)**。焦点 worker 进程本身 **无状态可随时重启**(lane 不可重放,§1.5)。

---

## 5. 容量与成本模型

### 5.1 核心命题:成本 ∝ 样本量,不 ∝ 人口

LLM 调用只发生在事件生命周期的 **④(焦点反应)** 与 **⑦(聚合写影响报告)**(见 [`./event-lifecycle.md`](./event-lifecycle.md)),几千次量级。步骤 **⑥(百万行观点动力学)是纯向量化 SQL,零 LLM**。所以:

- 把人口从 1M 加到 10M:`citizen` 表行数 ×10,**Postgres 计算线性小幅增长**(且是 CPU/IO,不是 token),**LLM 成本完全不变**(焦点样本数不变)。
- 真正驱动 LLM 成本的是 **焦点样本量 S** 与 **事件频次 E**,不是人口 N。

### 5.2 推导

记:

- `N` = 人口(1M+),`S` = 焦点样本总数(1k–5k),`E` = 每日事件数。
- `h` = 单事件平均命中率(爆炸半径覆盖的焦点比例),命中焦点数 `S_hit = h × S`。
- `T_focal` = 单次焦点反应平均 token(persona system prompt + 召回 top-5 记忆 + 事件 + 结构化输出)。
- `T_report` = 单事件聚合报告 token。
- `C` = 单 token 价格(输入/输出加权;本地 a3s-power 则折算为 GPU 时间/能耗的代理价)。

**单事件 LLM 成本**:

```
Cost_event ≈ (S_hit × T_focal  +  T_report) × C
           = (h × S × T_focal  +  T_report) × C        // 与 N 无关
```

**每日 LLM 成本**(含 ambient 抽样,`A` = 每日 ambient 抽样焦点数,`T_amb` 其单次 token):

```
Cost_day ≈ E × (h × S × T_focal + T_report) × C   +   A × T_amb × C
```

人口 N **不出现在公式里**。这就是"成本 ∝ 样本量"的字面意义。

**对照 naive 方案**(每公民每事件一次 LLM,直接否掉):

```
Cost_event_naive ≈ N × T_focal × C                    // ∝ N
比值 = Cost_event_naive / Cost_event ≈ N / (h × S)     // 人口/命中样本
```

### 5.3 量级估算(示例,数字均为说明用假设)

取:`N=1,000,000`、`S=2,000`、`h=0.30 → S_hit=600`、`T_focal≈1,800 tok`、`T_report≈4,000 tok`、`E=10/日`。

| 项 | 风洞 | naive(每公民一次 LLM) |
|---|---|---|
| 单事件 token | `600×1800 + 4000 ≈ 1.08M` | `1,000,000×1800 ≈ 1.8B` |
| 比值 | 1 | **≈ 1,667×** |
| 每月 token(300 事件)| `≈ 3.24 亿` + ambient | `≈ 5,400 亿` |
| 量级 | 几十~几百美元/月(本地 power 更低)| **数百万美元/月**(与唯一事实源吻合)|

ambient 旁支:若每日抽 5% 焦点做"最近怎样"——`A=0.05×2000=100`,`T_amb≈1,500` → `≈15 万 token/日 ≈ 450 万/月`,**远小于 event 主路**;ambient 里的群体层衰减是 SQL,零 LLM。

> 结论:风洞 LLM 成本曲线 **平坦于人口**、**线性于(焦点样本量 × 事件频次)**。要更准不靠堆样本量,靠校准(见 [`./validation.md`](./validation.md))。要更省先压 `h`(定向更准,缩小爆炸半径)与 `E`,而不是动 N。

### 5.4 GPU 容量与吞吐(三个闸)

稳态吞吐由三件事卡:

1. **派发节流**:lane 单调度器 ≈100 条/秒(§1.3)。`S_hit=600` 全量入队 ≈6 秒铺开——**点火延迟**,非吞吐瓶颈。需要更快铺开可多调度器实例(每实例独立 ≈100/s)。
2. **并发槽**:同时打 a3s-power 的焦点会话数 = `event` 车道 `max_concurrency`(§1.4);应 ≤ a3s-power `max_concurrent_requests`(超额在 power 侧排队,`power_requests_waiting` gauge 可见)。
3. **单会话延迟** `L`:稳态反应吞吐 ≈ `max_concurrency / L`。例:max=32、`L≈4s` → ≈8 反应/秒,清空 600 命中焦点 ≈75 秒墙钟。

**缩容到零的成本曲线**:末个反应完成后,`in_flight→0`(注:此处 `in_flight` 受 §2.1 的度量来源缺口约束——`in_flight` 须经自定义指标/令焦点经网关入口才反映焦点负载,否则网关默认看不到焦点池忙闲),过 `scale_down_delay_secs=300`(5 分钟)worker 池(及其 GPU)缩到 0。GPU 计费窗口 ≈ `事件处理时长 + 5 分钟`。事件稀疏时,日均 GPU 占用 ≈ `E × (处理时长 + 300s)`,远小于常驻。

**封顶花费(须自建)**:
- a3s-power **无 OpenAI 批处理 API**(无 `/v1/batches`);"批处理"语义要在 lane/nestify **上层自建编排**,power 只提供单请求级并发。「自建」
- 软上限可用 **a3s-code 4.1.0** 的 `BudgetGuard`(`check_before_llm`/`record_after_llm`)+ `WorkflowBudget`,契合"成本 ∝ 样本量、封顶花费"。
- **a3s-sentry 无内置花费追踪/封顶原语**(其内置规则全是安全向);"封顶花费、掐死病态正反馈" 须 **自写 ACL 规则或外部控制器**(§6.2)。「自建」

---

## 6. 运行期的 observer 与 sentry(P3)

> 这两件都属落地顺序 **P3 生产硬化**(见 [`./roadmap.md`](./roadmap.md)),P0–P2 不启用。下文是它们 **在运行期处于什么位置**。

### 6.1 a3s-observer 0.11.0:内核级 ground truth

- **位置**:每个跑焦点 worker / a3s-power 的节点上的 **eBPF DaemonSet**(`ghcr.io/a3s-lab/observer:<tag>`),零侵入审计 **实际发生了什么**:`ToolExec{argv,cwd,uid}`、`ProcessExit{exit_code,signal}`、`LlmCall{sni,peer,req_bytes,resp_bytes,latency,ttft}`、`LlmApi{model,prompt_tokens,completion_tokens}`、`Egress`、`Dns`、`SecurityAction(setuid/ptrace/bind)`。
- **对风洞的用处**:`LlmCall` 在内核按 `(pid,fd)` 累计字节/延迟/TTFT,socket close 时 flush——给出"焦点 agent 真实 LLM 调用次数/字节"的 **ground truth 成本代理**,与 §5 的账面估算 **互校**,也用于 [`./validation.md`](./validation.md) 发现仿真退化。
- **导出**:NDJSON(`A3S_OBSERVER_JSON`)→ OTel Collector(filelog→OTLP)→ 看板。
- **诚实标注**:
  - **仅 Linux,需 root**(CAP_BPF+CAP_PERFMON);Linux 6.8 + Aya 0.13 验证。
  - always-on 核心 **不含 prompt/model 精确内容**;内容需 opt-in OpenSSL uprobe(`A3S_OBSERVER_SSL=1`,且仅 OpenSSL,覆盖 Python requests/httpx、Node、curl,**不覆盖 Go crypto/tls、BoringSSL**)。
  - **"抓失控循环" 不是 observer 现成功能**:observer 只提供 ground truth 事件,**失控循环检测须风洞自建消费侧逻辑**(配合 §3 AHP `depth`/`max_depth`)。「自建」

### 6.2 a3s-sentry 0.6.0:运行时分级否决

- **位置**:**消费 observer 的 NDJSON**,把每个事件经 **L1 规则(µs 正则)/ L2 LLM(~数百 ms)/ L3 a3s-code agent(秒~分)** 三级升级判决;`Block` 时把 deny 追加到 observer 的 **deny-file**,由内核 guard 拦截(`EPERM`)。sentry 自身 **从不执行,纯策略大脑**,落地靠 observer 的 `a3s-observer-enforce`(egress)/`a3s-observer-fileguard`(file/exec)。
- **运行期监控**:sentry `GET /metrics`(`sentry_events_total`/`sentry_blocked_total`/`sentry_overload_degraded_total`/`sentry_enforce_failed_total`)、`GET /healthz`;worker pool 离 ingest 线程,慢 L2/L3 不阻塞 L1 流。
- **诚实标注**:
  - **反应式**:observer 事件路径拦截的是"下一个"危险动作/未来连接,**被标记的动作本身已执行**;真正的 **预执行门** 只在 inline `inspect_wire`(经 a3s-gateway `wire` feature 代理,`feature=wire` 依赖 a3s-sentry,默认构建不含)。
  - **默认 fail-OPEN**:升级无下一级时 allow;rules-only + fail-open 等于不执行任何 escalate 规则(启动告警)。安全优先须 `A3S_SENTRY_FAIL_CLOSED=1` 或配 L2/L3。
  - **无内置"封顶花费"/"掐死病态正反馈"原语**:内置规则全是安全向(privesc/RCE/exfil/injection)。风洞要的成本封顶与反馈环熔断 **须自写 ACL 规则或外部控制器**——把 §5.4 的预算信号(BudgetGuard / observer `LlmApi` token 计数)接到一个自建控制器,超阈时暂停 `event` 车道或 patch worker 副本为 0。「自建」
  - L3 需外部 a3s-code(`@a3s-lab/code` + bridge);SAE/TEE 端到端尚未打通,**风洞不宣称 SAE/TEE 已可用**。

### 6.3 运行期指标聚合(各组件 → 看板)

| 来源 | 端点/信号 | 用途 |
|---|---|---|
| a3s-lane | `metrics()` p50/p90/p95/p99、`queue.lane.pressure/idle` 事件、DLQ 计数 | 调度延迟、背压、失败兜底 |
| a3s-power | Prometheus `/metrics`(16 组,含 TTFT)、`/health`、`power_requests_waiting` gauge | 推理用量、排队深度、GPU 健康 |
| a3s-event | `EventMetrics`(publish/dlq/subscribe + 发布延迟)| 扇出健康、重投/DLQ |
| a3s-gateway | 管理 API `GET /api/gateway/{health,metrics,...}`、状态机 `GatewayState` | 入口流量、缩放状态 |
| a3s-observer | NDJSON → OTel | ground truth、LLM 真实计量 |
| a3s-sentry | `/metrics`、`/healthz` | 否决/降级/拦截失败计数 |

> lane 的 `subscribe()`/`subscribe_filtered(fn)` 事件流可直接喂给上游分析服务,再由 a3s-gateway **透传** 成 SSE 给看板(§2.2 的语义:网关透传,不是网关产生)。

---

## 7. 故障与降级(运维 runbook 雏形)

| 场景 | 现象 | 处置(基于真实能力) |
|---|---|---|
| 焦点 worker 进程崩溃 | 在跑的反应丢失(lane 不可重放,§1.5) | 无害:对应 NATS 事件未 ack,durable consumer 重连重投;worker 视为无状态重启 |
| a3s-power 过载 | `power_requests_waiting` 上升、TTFT 变长 | power 排队不拒(信号量);收紧 lane `event` `max_concurrency`;必要时网关扩副本(`max_replicas`)|
| 反应反复失败 | `queue.command.failed`→重试→`dead_lettered` | lane `RetryPolicy::exponential` 重排;超次进内存 DLQ(注意 **不落盘**,需自建落盘消费 DLQ 事件)「自建」 |
| NATS 投递超限 | `num_delivered` 超 `max_deliver` | **自建** `should_dead_letter` 判定 + `dlq.handle()`(§1.6);否则消息只在 NATS 内反复重投 |
| 事件洪峰 | `queue.lane.pressure` 触发、队列变深 | `QueueMonitor` 告警;`ambient` 让路(其 max 已克制);上层节流入队速率 |
| GPU 成本失控 | token 计数飙升 | BudgetGuard/WorkflowBudget 软上限 + 自建控制器(§5.4/§6.2)暂停 `event` 车道或副本归零 |
| 冷启动慢 | 首请求等扩容 | 评估 `buffer_enabled`(注意 `signal_ready` 接线待验证,§2.1);或保 `min_replicas=1` 换更快首响 |

---

## 8. 推迟项(明确标注)

| 项 | 状态 | 原因 |
|---|---|---|
| a3s-power TEE(SEV-SNP/TDX、attestation、RA-TLS、加密模型)| **推迟(P3)** | 真实能力存在,但无真实 PII 时不需要(YAGNI);需真实 `/dev/sev-guest`/`/dev/tdx-guest` 硬件 |
| a3s-gateway 模型灰度(revision/rollout/mirror)| **推迟(P3)** | 模型升级期才用;且自动推进 driver loop 接线未确认 |
| a3s-observer 审计 + a3s-sentry 护栏 | **推迟(P3)** | 生产硬化阶段启用;Linux+root 前置 |
| a3s-box 沙箱 / `executor="box"` 缩放 | **不做(YAGNI)** | 纯推理无代码执行;缩容到零用 `executor="k8s"` |
| 字面 1M 社会图 | **不做(YAGNI)** | 混合矩阵足够,见 [`./data-model.md`](./data-model.md) |
| 每公民一次 LLM | **永不** | 成本 ∝ 样本量,§5 |
| lane `distributed` 跨机 / `DistributedQueue` 网络后端 | **不依赖** | `LocalDistributedQueue` 仅本机多核(进程内 tokio mpsc),跨机要自实现 trait,无内置网络后端;风洞跨机扩缩用 K8s 多副本 + NATS 扇出,不靠 lane 分布式 |

---

### 一句话总览

> `ambient`(自建 P=5)维持零 LLM 的群体层日常,`event`(自建 P=1)在用户发事件时按派发顺序插队点火;抢占是"优先派发"而非"杀在跑的任务",并发靠 per-lane `max_concurrency` 与 a3s-power 信号量两道闸卡住,7×24 持久押在 NATS 而非 lane。事件间歇 a3s-gateway 按 Knative 公式经 K8s executor 把焦点 worker 池缩到零,GPU 成本趋零。成本只随焦点样本量 × 事件频次走,与 1M 人口解耦(≈1600× 优于 naive)。observer(eBPF ground truth)与 sentry(分级否决,反应式)是 P3 的运行期兜底;封顶花费与失控熔断 a3s 不现成提供,须自建。
