# 风洞 WindHole · 架构总览

> 入口文档。目标:5 分钟抓住全局——系统是什么、为什么这样设计、三层脊柱长什么样、用了哪些 a3s 组件、一个事件如何流过整套系统。细节都在本目录的兄弟文档里(见末尾[文档导航](#9-文档导航))。

---

## 1. 一句话定位

**风洞是一个 7×24 运行的社会模拟器:用户发布一条事件(新闻 / 政策 / 舆情),系统在百万级异构"公民"上模拟其观点扩散并卷出可审计的社会影响报告——而 LLM 只在几千个分层抽样代表身上点火,绝不在每个公民身上跑。**

---

## 2. 核心判断:为什么不能每公民跑 LLM

整个架构押在一个判断上,这条不成立,后面全不成立,先认它:

> **绝不为每个公民跑一个常驻 LLM 智能体。**

1M agent 各跳一次 LLM ≈ 每月数百万美元,且吞吐根本撑不住。这不是优化问题,是**方案选型**问题——naive 方案直接否掉,不进入设计空间。

方案能成立,靠三件事(这是 agent-based modeling 几十年的常规做法,不是凑合):

| 支柱 | 含义 | 后果 |
|---|---|---|
| **分层保真 tiered fidelity** | 绝大多数智能体绝大多数时间是廉价的数学状态向量;只有抽样出的**代表**才真正推理 | 百万级 = 一张表 + 一个向量 |
| **事件驱动激活 event-driven** | 智能体不常驻"思考",只在事件"爆炸半径"命中时才被点火 | 空闲时算力趋零 |
| **样本外推 sample extrapolation** | 用带权重的分层抽样代表去外推到整个人口,而非逐个模拟 | LLM 成本 ∝ **样本量**,不 ∝ 人口 |

**一句话**:跑 1M 次独立 LLM 调用不会更准,只会更贵更吵。准度靠**校准与验证**(见 [./validation.md](./validation.md)),不靠堆调用量。成本随你想要的统计分辨率(样本量)线性增长,而把人口放大到百万级只带来近乎零 LLM 边际成本。

---

## 3. 三层智能体脊柱

```
                       用户发布事件
                            │
              ┌─────────────┴──────────────┐
              ▼                             ▼
   ┌──────────────────────┐     用户点名要看的具体人设
   │  焦点层 Focal 1k–5k   │              │
   │  分层抽样代表 · 用 LLM │              ▼
   │  a3s-code 会话        │     ┌─────────────────────┐
   │  人设→system prompt    │     │ 聚光层 Spotlight 几个 │
   │  记忆→a3s-memory       │     │ 多轮对话 · 完整记忆    │
   │  结构化输出 {…}        │     │ a3s-code 完整 session │
   └──────────┬───────────┘     └─────────────────────┘
              │ 焦点反应校准各分层扩散参数
              ▼
   ┌─────────────────────────────────────────────┐
   │  群体层 Cohort 1M+ · 无 LLM                    │
   │  每个公民 = 一行:人口画像向量 + 低维状态向量      │
   │  Postgres + pgvector,向量化 SQL 批处理扩散       │
   │  百万行一次刷新,零 LLM                          │
   └─────────────────────────────────────────────┘
```

| 层 | 规模 | 用 LLM | 本质 | a3s 落点 |
|---|---|---|---|---|
| **群体层 Cohort** | 1M+ | 否 | 每个公民 = 一行:人口画像(文化水平 / 家庭 / 社会经历 / 职务 / 收入带 / 经历标签)+ 低维状态(对 N 议题的 `opinion_vec`、`trust`、情绪、`susceptibility`) | Postgres + pgvector,向量化 SQL |
| **焦点层 Focal** | 1k–5k | 是 | 跨人口维度的**分层抽样代表**,事件来时真正推理;其反应用于**校准它所代表群体**的扩散参数 | **a3s-code** 会话 + **a3s-memory** |
| **聚光层 Spotlight** | 几个,按需 | 是 | 用户想审视的具体人设("给我看一个三线城市 45 岁工人怎么想"),完整多轮对话 + 完整记忆 | **a3s-code** 完整 session |

焦点智能体每次被点火,产出一份 schema 强约束的结构化反应——这是连接"LLM 推理"与"廉价数学扩散"的接口:

```json
{
  "opinion_delta": [-0.18],
  "sentiment": -0.6,
  "action": "share",
  "rationale": "上次增值税上调后我的小店利润被吃掉,这次更不信任承诺。"
}
```

> 该形状由 **a3s-code 4.1.0** 的 `generate_object` 内置工具承载(以 JSON-Schema 约束输出)。一处诚实标注:a3s-code 4.1.0 的结构化输出当前是**合成 tool-call** 实现(`generate_object.rs` 注释明示 Strict/Json 模式回退到 Tool 模式),而非 provider 原生 `json_schema`;若需 provider 原生约束,可让 a3s-power 走 `response_format=json_schema`(JSON Schema→GBNF)。详见 [./agent-model.md](./agent-model.md)。

三层之间的详细字段、分层抽样键、混合矩阵(不存 1M×1M 边)见 [./data-model.md](./data-model.md) 与 [./agent-model.md](./agent-model.md)。

---

## 4. a3s 组件全景

所有组件均为工作区真实仓库,版本以各 crate `Cargo.toml` 为准。本表给"角色 + 真实能力锚点 + 边界/推迟标注";逐组件的真实 API 与边界详见 [./a3s-stack.md](./a3s-stack.md)。

| 组件(版本) | 风洞角色 | 真实能力锚点 | 边界 / 推迟标注 |
|---|---|---|---|
| **a3s-code** `4.1.0` | 焦点 / 聚光智能体的推理循环 + 结构化输出 + 记忆注入 | `Agent::create(acl)` → `agent.session(workspace)`;人设进 `with_prompt_slots`,记忆 `with_file_memory`/`with_memory`,`generate_object` 出结构化反应;Rust 核心 + Node/Python SDK | 结构化输出实为合成 tool-call,非原生 `json_schema`;记忆自动召回固定 top-5、底层 search 仅子串匹配 |
| **a3s-lane** `0.4.0` | 把**几千次焦点反应**按优先级车道排队执行,做并发上限 + 重试 + 超时 + DLQ | `QueueManagerBuilder` + `with_lane(id, LaneConfig, priority)`;`submit(lane, cmd)`;`pressure`/`idle` 事件 + p50/p99 延迟 | `event`/`ambient` **不是内置车道**,需 `with_lane` 自建(内置默认 6 车道为 system/control/query/session/skill/prompt);调度器 10ms 轮询、每 tick 仅派发一条 ≈ **100 派发/秒/调度器**——**百万级反应不走 lane,走第⑥步向量化 SQL**;"抢占"仅指选下一条时高优先级车道优先,不取消在跑任务;只有 per-lane 并发上限,无全局总闸 |
| **a3s-event** `0.3.0` | provider 无关的事件发布 / 订阅 / 持久化;智能体按议题/地域订阅 | `EventBus::publish(category, topic, …)`;subject = `events.<category>.<topic>`,`subject_matches` 支持 `events.market.>`/`events.*.forex` 通配;**NATS JetStream** File 存储 + 7 天 + durable pull consumer 做 7×24 持久扇出 | P0 可先用 `MemoryProvider`(不回放历史)再切 `NatsProvider`;DLQ 不自动接线,消费侧须自己 `should_dead_letter` 判定 num_delivered;仅 Rust crate,无 Py/Node SDK |
| **a3s-memory** `0.1.1` | 焦点智能体跨事件的 episodic 长期记忆落盘后端 | `MemoryStore` trait + `FileMemoryStore`(原子写 `index.json`+`items/`);relevance 衰减 `importance×0.7 + exp(-age/30d)×0.3` + `PrunePolicy` | 默认 `search` 仅子串匹配(无语义/向量);语义检索只在可选 `sqlite-vec` feature,且 a3s-code 路径未启用 |
| **a3s-gateway** `1.0.11` | 入口 / 流量层:SSE 流式透传 + 缩容到零 + 灰度 | SSE 纯反向代理透传上游 `text/event-stream`(零缓冲);`min_replicas=0` + Knative 式 `Autoscaler`;revision 分流 + 自动 rollback | **SSE 由上游(a3s-power / nestify 分析服务)产出,gateway 只透传,自身不生成看板推流**;缩容到零的**伸缩动作委托外部执行器**(`executor="k8s"`,或 `"box"` 调 a3s-box——后者 YAGNI 暂不做) |
| **a3s-power** `0.4.2` | OpenAI 兼容 LLM 推理后端,承接焦点/聚光的 chat/completions | `/v1/chat/completions` 真 token 级 SSE;`response_format=json_schema`→GBNF;`ProxyBackend` 可做可验证前门转发 vLLM/TGI;`rate_limit_rps` + `max_concurrent_requests` 排队 | **无 `/v1/batches` 批处理端点**(只有单请求级并发,百万样本批量要上层编排);TEE(SEV-SNP/TDX)真实存在但**风洞 P3 才启用、早期不开**(无真实 PII) |
| **a3s-observer** `0.11.0` | 内核级 eBPF ground truth:审计每个智能体实际跑了什么工具 / 调了哪个 LLM / 碰了哪些文件 | `AgentEvent`:`ToolExec`/`LlmCall`(字节/延迟/TTFT)/`Egress`/`FileAccess`/`SecurityAction`;NDJSON→OTel | **仅 Linux + root**;always-on 核心无 prompt/token 内容(需 opt-in OpenSSL uprobe);**"抓失控循环"是用法不是现成功能**——observer 只给事件,检测逻辑要消费侧自建 |
| **a3s-sentry** `0.6.0` | 运行时分级否决护栏:L1 规则 / L2 LLM / L3 agent 升级判决,Block→写 observer deny-file 内核拦截 | `Pipeline::new(l1).with_l2().with_l3()`;`default_rules()` 覆盖 privesc/RCE/exfil/prompt-injection | 默认 **fail-OPEN**(安全优先须 `fail_closed`);**无内置"封顶花费"/"掐死正反馈"原语**——风洞这两项须自写 ACL 规则或外部控制器;反应式(拦的是下一个动作) |
| **a3s-acl** `0.2.1` | 场景配置(人口参数 / 事件 / 扩散常数)的 HCL-like 解析 / 生成 | `parse(&str)->Document` / `generate(&Document)`;块 + 标签 + 嵌套 + 列表 + 对象 + `name(args)` | **纯语法层,不求值**:`env()`/`concat()` 只解析成 `Value::Call`,不读环境变量、不拼接;无 schema 校验,语义校验上层自己做 |
| **a3s-ahp** `2.4.0` | 监督 7×24 后台仿真 worker 的协议层(JSON-RPC) | `idle` 事件→`IdleDecision::Allow/Defer` 正是 ambient 车道的监督原语;`rate_limit`/`pre_action` 钩子;`depth`+`max_depth` 防失控递归 | **无内置存储/cron/daemon**——7×24 靠 harness server 常驻响应 idle/heartbeat;**harness 不强制执行决策**,执行由 agent 自己做;无内置成本计量 |
| **nestify** (NestJS·DDD·Kysely) | 控制面 / API / 编排:场景、事件、人口管理、分析 API | Postgres + pgvector,沿用工作区现成约定 | 非 a3s crate;编排层调用 a3s-code Python/Node SDK 起焦点会话 |

---

## 5. 一个事件如何流过整套系统(高层)

```
① 用户发布事件 ──▶ a3s-event            (publish "policy" / "tax.vat.raise")
② 定向:爆炸半径 = 议题相关度 × 人口显著度 ──▶ 命中哪些分层
③ a3s-lane 以 P=1(自建 event 车道)入队受影响分层的焦点反应,抢占 ambient 后台
④ 焦点 a3s-code:人设 + 记忆 + 事件 ──▶ 结构化 {opinion_delta, sentiment, action, rationale}   ← LLM
⑤ 校准:焦点反应 ──▶ 设定各分层的扩散参数
⑥ 传播:对 citizen 表跑廉价观点动力学(向量化 SQL 批处理)──▶ 百万行一次更新,零 LLM
⑦ 聚合分析:按人口维度卷出迁移;一次 LLM 写影响报告 ──▶ gateway SSE 透传推看板          ← LLM
⑧ 落快照 ──▶ 历史复利,下个事件从新状态出发
```

**关键读法**:

- **LLM 只在 ④ 和 ⑦ 发生**——几千次量级(④ 是几千个焦点,⑦ 是一份报告)。⑥ 才是百万级,但它是纯数学,零 LLM。这正是第 2 节"成本 ∝ 样本量"的落地。
- **③ 的 lane 调度的是 ④ 的几千次焦点反应**,不是 ⑥ 的百万行;百万级吞吐永远在 ⑥ 的 SQL 路径,不在 lane(见第 4 节 a3s-lane 边界标注)。
- **⑦ 的 SSE 由上游服务产出,gateway 透传**——不是 gateway 自己生成推流。
- 7×24 时,`ambient` 低优先级车道(观点向基线衰减 / 随机人生事件 / 偶尔抽样,a3s-ahp 监督)与 `event` 高优先级车道并存;事件间歇期把焦点 worker 池缩容到零,空闲 GPU 成本趋零。

逐步的字段、SQL 扩散公式、车道配置、SSE 接线见 [./event-lifecycle.md](./event-lifecycle.md)、[./runtime-operations.md](./runtime-operations.md) 与 [./runtime-operations.md](./runtime-operations.md)。

---

## 6. 几条不可动摇的纪律

- **样本即产品**:永不为每公民跑 LLM。要更准就加样本量 / 调校准,不加调用密度。
- **百万级走 SQL,千级走 lane**:任何"百万级反应实时 LLM"的说法都是设计错误。
- **单一事实源**:架构决策只在本 docs/ 目录维护;根 `README.md` 将被移除,由 docs/ 取代,根目录只留 `README.md`。
- **诚实对待校验**:报误差棒,不报假装精确的点估计;a3s-observer 提供 ground truth 用于发现仿真退化(见 [./validation.md](./validation.md))。
- **推迟项明确标注**:TEE、a3s-box 沙箱、字面 1M 社会图、observer/sentry 硬化均按落地顺序推迟,文档中凡涉及处都标注"真实存在但推迟启用"。

---

## 7. 落地顺序(总览)

| 阶段 | 范围 | 故意不做 |
|---|---|---|
| **P0 打通一条线** | 1 万公民 / 1 维度 / 10 焦点 a3s-code / 1 事件 / SQL 扩散 / 1 份报告 | gateway · observer · sentry · TEE 全不要 |
| **P1 放大人口与维度** | 完整画像 / 分层抽样 / NATS 版 a3s-event / a3s-lane 优先级 / 快照 | 7×24 还没上 |
| **P2 上 7×24** | 日常仿真 / a3s-ahp 监督 / a3s-gateway 入口 + 缩容到零 + SSE 看板 | — |
| **P3 生产硬化** | a3s-observer 审计 / a3s-sentry 护栏 / a3s-power TEE / 模型灰度 | — |

**YAGNI(需要时再加)**:a3s-box 沙箱(纯推理无代码执行不需要)、字面 1M 社会图(混合矩阵够)、每公民一次 LLM(永不)、TEE(无真实 PII 不需要)。展开见 [./roadmap.md](./roadmap.md)。

---

## 8. 一句话总览

> **a3s-event** 投事件 → **a3s-lane** 以 P=1 调度爆炸半径内的几千个 **a3s-code** 焦点智能体(带 **a3s-memory**)→ 焦点结构化反应校准廉价的群体层向量化 SQL 扩散(百万级在这里,零 LLM)→ 聚合出影响报告经 **a3s-gateway** SSE 透传推看板;**a3s-observer / sentry** 兜底审计与否决,**a3s-power** 供推理,**a3s-acl** 写场景,**a3s-ahp** 监督后台,**nestify** 做控制面。7×24 靠 ambient 后台仿真 + 缩容到零撑住,成本 ∝ 焦点样本量、不 ∝ 人口。

---

## 9. 文档导航

本目录(`docs/architecture/`)其余文档,按阅读顺序:

| 文档 | 内容 |
|---|---|
| [./agent-model.md](./agent-model.md) | 三层智能体脊柱详解:分层抽样键、人设/记忆、结构化输出 schema、聚光层 |
| [./data-model.md](./data-model.md) | 数据模型:citizen / focal_agent / event / snapshot 表,混合矩阵替代 1M×1M 边 |
| [./event-lifecycle.md](./event-lifecycle.md) | 事件生命周期八步详解:定向、校准、向量化 SQL 扩散公式、聚合报告 |
| [./a3s-stack.md](./a3s-stack.md) | a3s 组件逐个详解:真实 API、版本、边界与推迟标注 |
| [./runtime-operations.md](./runtime-operations.md) | a3s-lane 车道调度、背压、并发保护与"为何百万级不走 lane" |
| [./runtime-operations.md](./runtime-operations.md) | 7×24 运行:ambient/event 车道、缩容到零、成本/容量模型 |
| [./validation.md](./validation.md) | 校准与验证:历史回测、误差棒、可审计分层权重(项目真正的科研风险) |
| [./roadmap.md](./roadmap.md) | 落地顺序 P0–P3 与 YAGNI 展开 |
