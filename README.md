# 风洞 WindHole

> **一个 7×24 运行的社会模拟器**:用户发布一条事件(新闻 / 政策 / 舆情),风洞在百万级异构"公民"上模拟观点扩散,卷出**带误差棒**的社会影响报告——而 LLM 只在几千个分层抽样代表身上点火,**绝不在每个公民身上跑**。

价值一句话:**把"如果发生 X,社会会怎么想"做成可重复、可回测、成本可控的实验。** 人口可放大到百万级,传播是向量化 SQL、近乎零 LLM 边际成本,花费只随焦点样本量(统计分辨率)走、不随人口走。

---

## 核心判断:为什么不是"每公民一个 LLM"

> **绝不为每个公民跑一个常驻 LLM 智能体。** 1M agent 各跳一次 LLM ≈ 数百万美元/月,且吞吐根本撑不住——这不是优化问题,是**方案选型**问题,naive 方案直接否掉。

方案能成立靠三件事(agent-based modeling 几十年的常规做法,不是凑合):

- **分层保真 tiered fidelity** —— 绝大多数智能体绝大多数时间只是一行数学状态向量;只有抽样出的**代表**才真正推理。
- **事件驱动激活 event-driven** —— 智能体不常驻"思考",只在事件"爆炸半径"命中时被点火;空闲时算力趋零。
- **样本外推 sample extrapolation** —— 用带权重的分层抽样代表外推到整个人口。

**一句话:LLM 成本随【样本量】增长,而非随【人口】增长。** 跑 1M 次独立 LLM 不会更准,只会更贵更吵;准度靠校准与回测,不靠堆调用量。详见 [docs/architecture/agent-model.md](docs/architecture/agent-model.md) §6 与 [docs/architecture/validation.md](docs/architecture/validation.md)。

---

## 它如何工作

### 一个事件流过系统的高层循环

LLM 只在 **④** 和 **⑦** 发生(几千次量级);**⑥** 才是百万级,但它是纯数学,零 LLM。

```
① 发布      用户 → a3s-event.publish("policy","tax.vat.raise")
② 定向      爆炸半径 = 议题相关度 × 人口显著度  →  命中哪些分层
③ 入队      a3s-lane 以自建 event 车道(P=1)排队受影响分层的焦点反应,抢占 ambient(P=5)
④ 焦点反应   a3s-code 会话:人设 + 记忆 + 事件 → 结构化 {opinion_delta, sentiment, action, rationale}   ← LLM
⑤ 校准      聚合焦点反应 → 设定各分层的扩散参数
⑥ 传播      对 citizen 表跑向量化 SQL 观点动力学 → 百万行一次 UPDATE,零 LLM
⑦ 聚合      SQL 卷出按人口维度的迁移 + 误差棒;一次 LLM 写影响报告 → gateway SSE 透传推看板        ← LLM
⑧ 快照      落 snapshot 时间序列,历史复利;下个事件从新状态出发
```

三条读法:**③ 的 lane 调度的是 ④ 的几千次焦点反应,不是 ⑥ 的百万行**(百万级吞吐永远在 SQL 路径);**⑦ 的 SSE 由上游服务产出、gateway 只透传**;事件间歇期把焦点 worker 池**缩容到零**,空闲 GPU 成本趋零。逐步细节见 [docs/architecture/event-lifecycle.md](docs/architecture/event-lifecycle.md)。

### 架构一图

```
                       用户 / 看板
                          │ 发布事件            ▲ SSE(透传,非网关产生)
                          ▼                     │
              ┌───────────────────────────────────────────┐
              │  nestify 控制面 · NestJS / DDD / Kysely      │  场景·事件·人口管理·分析 API·编排
              └───────────────────────────────────────────┘
       发布事件 │              │ 向量化 SQL(⑤⑥⑧)        │ 一次 LLM 写报告(⑦)
                ▼              ▼                            ▼
   ┌──────────────────┐  ┌──────────────────────────┐
   │ a3s-event 0.3.0  │  │ Postgres + pgvector       │  群体层 Cohort 1M+(无 LLM)
   │ NATS JetStream   │  │ citizen / opinion_vec     │  事件传播 = 向量化 SQL 批处理
   │ 7×24 持久扇出     │  │ 混合矩阵 / snapshot        │  百万行一次刷新,纯数学
   └────────┬─────────┘  └──────────────────────────┘
   按议题/地域 │ 订阅 + 入队(③)
            ▼
   ┌─────────────────────────────────────────────────────┐
   │ 焦点 worker 池(K8s Deployment,事件间歇缩容到零)     │
   │   a3s-lane 0.4.0     event(P=1) ≻ ambient(P=5)        │  调度几千次焦点反应
   │   a3s-code 4.1.0     人设→system prompt,结构化输出     │  焦点层 Focal 1k–5k(用 LLM)
   │   a3s-memory 0.1.1   episodic FileMemoryStore          │  聚光层 Spotlight 几个(完整会话)
   │   a3s-ahp 2.4.0      idle/heartbeat 监督 ambient        │
   └───────────────────────────┬─────────────────────────┘
                  OpenAI 兼容    │ ④⑦ 推理
                                ▼
   ┌─────────────────────────────────────────────────────┐
   │ a3s-power 0.4.2   推理后端 · 真 token 级 SSE · 可代理 vLLM/TGI │
   └─────────────────────────────────────────────────────┘

   入口 / SSE 透传 / 缩容到零 :  a3s-gateway 1.0.11
   场景配置(.hcl)          :  a3s-acl 0.2.1
   P3 运行期兜底             :  a3s-observer 0.11.0(eBPF ground truth)→ a3s-sentry 0.6.0(分级否决)
```

---

## 三层智能体速览

| 层 | 规模 | 用 LLM | 本质 | a3s 落点 |
|---|---|:---:|---|---|
| **群体层 Cohort** | 1M+ | 否 | 每个公民 = 一行:人口画像(文化水平/家庭/职务/收入带/经历标签)+ 低维状态(`opinion_vec`、`trust`、情绪、`susceptibility`) | Postgres + pgvector,向量化 SQL |
| **焦点层 Focal** | 1k–5k | 是 | 跨人口维度的**分层抽样代表**,事件来时真正推理;其反应**校准它所代表分层**的扩散参数 | **a3s-code** 会话 + **a3s-memory** + **a3s-power** |
| **聚光层 Spotlight** | 几个,按需 | 是 | 用户想审视的具体人设,完整多轮对话 + 完整记忆 | **a3s-code** 完整可续 session |

焦点每次被点火,产出一份 schema 强约束的结构化反应——这是"LLM 推理"与"廉价数学扩散"之间的接口:

```json
{
  "opinion_delta": [-0.18],
  "sentiment": -0.62,
  "action": "share",
  "rationale": "上次增值税上调后我的小店利润被吃掉,这次更不信任承诺。"
}
```

> 诚实标注:该形状由 **a3s-code 4.1.0** 的 `generate_object` 内置工具承载,但其结构化输出当前是**合成 tool-call**(`Auto/Strict/Json` 模式回退到 Tool 模式 + 内置 JSON-Schema 子集校验器),**不是** provider 原生 `json_schema`。若需硬约束解码,可让 **a3s-power** 直连 `response_format=json_schema`(JSON Schema→GBNF)。详见 [docs/architecture/agent-model.md](docs/architecture/agent-model.md)。

---

## a3s 组件用途

均为工作区真实组件,版本以各 crate `Cargo.toml` 为准。逐组件真实 API 与边界详见 [docs/architecture/a3s-stack.md](docs/architecture/a3s-stack.md)。

| 组件(版本) | 风洞用途 | 一句边界 |
|---|---|---|
| **a3s-code** `4.1.0` | 焦点/聚光推理循环 + 结构化输出 + 记忆注入(Rust 核心 + Node/Python SDK) | 结构化输出实为合成 tool-call,非原生 `json_schema`;记忆自动召回固定 top-5、底层 search 仅子串匹配 |
| **a3s-lane** `0.4.0` | 把**几千次焦点反应**按优先级车道排队执行,并发上限 + 重试 + 超时 + DLQ | `event`/`ambient` **不是内置车道**,需 `with_lane` 自建;调度器 ≈100 派发/秒/调度器——**百万级反应不走 lane,走 ⑥ 向量化 SQL** |
| **a3s-event** `0.3.0` | provider 无关事件发布/订阅/持久化;NATS JetStream 做 7×24 持久扇出;按议题/地域订阅 | 仅 Rust crate(无 Py/Node SDK);DLQ 不自动接线,消费侧须自己 `should_dead_letter` 判定 |
| **a3s-memory** `0.1.1` | 焦点跨事件的 episodic 长期记忆落盘(`FileMemoryStore`) | 默认 `search` 仅子串匹配(无语义/向量);1M cohort **不用**此 crate,走 Postgres |
| **a3s-power** `0.4.2` | OpenAI 兼容 LLM 推理后端,承接 ④⑦;可作可验证前门代理 vLLM/TGI | **无 `/v1/batches` 批处理端点**;TEE(SEV-SNP/TDX)真实存在但 **P3 才启用**(无真实 PII) |
| **a3s-gateway** `1.0.11` | 入口 / SSE 流式透传 / 缩容到零 / 灰度 | SSE 由上游产出、**gateway 只透传**;缩容到零的伸缩动作委托 `executor="k8s"`(`"box"` 为 YAGNI) |
| **a3s-observer** `0.11.0` | 内核级 eBPF ground truth:审计实际跑了什么工具/调了哪个 LLM/碰了哪些文件 | **仅 Linux + root**;"抓失控循环"是用法不是现成功能,检测逻辑须消费侧自建 |
| **a3s-sentry** `0.6.0` | 运行时分级否决护栏:L1 规则 / L2 LLM / L3 agent,Block→写 observer deny-file 内核拦截 | 默认 **fail-OPEN**;**无内置"封顶花费"/"掐死正反馈"原语**,这两项须自写 ACL 规则或外部控制器 |
| **a3s-acl** `0.2.1` | 场景配置(人口参数 / 事件 / 扩散常数)的 HCL-like 解析/生成 | **纯语法层,不求值**:`env()`/`concat()` 只解析成 `Value::Call`;无 schema 校验,语义校验上层自做 |
| **a3s-ahp** `2.4.0` | 监督 7×24 后台 ambient 仿真 worker(JSON-RPC,`idle`→`IdleDecision`) | **无内置存储/cron/daemon**;harness 不强制执行决策,执行由 worker 自己做;无成本计量 |
| **nestify**(NestJS·DDD·Kysely) | 控制面 / API / 编排:场景、事件、人口管理、分析 API | 非 a3s crate;编排层调用 a3s-code SDK 起焦点会话,向量化 SQL 直接在 Postgres+pgvector 跑 |

---

## 文档导航

详细架构是唯一事实源,全部在 `docs/architecture/`,根目录只留本 README(原根 `README.md` 将被移除,由 docs/ 取代)。

| 文档 | 内容 |
|---|---|
| [docs/architecture/overview.md](docs/architecture/overview.md) | 架构总览:5 分钟抓全局——系统是什么、为何这样设计、三层脊柱、组件全景、事件如何流过 |
| [docs/architecture/agent-model.md](docs/architecture/agent-model.md) | 三层智能体模型:分层抽样键、人设/记忆、结构化输出 schema、为何 1M 次 LLM 不会更准 |
| [docs/architecture/data-model.md](docs/architecture/data-model.md) | 数据模型:`citizen`/`focal_agent`/`event`/`snapshot` 表,混合矩阵替代 1M×1M 边 |
| [docs/architecture/event-lifecycle.md](docs/architecture/event-lifecycle.md) | 事件生命周期 ①→⑧:定向、校准、向量化 SQL 扩散公式、一次 LLM 聚合报告 |
| [docs/architecture/a3s-stack.md](docs/architecture/a3s-stack.md) | A3S 组件栈:逐组件真实 API、版本、为何用它而非自造、能力边界、开放问题 |
| [docs/architecture/runtime-operations.md](docs/architecture/runtime-operations.md) | 运行与运维:7×24、ambient/event 车道、缩容到零、容量/成本模型、部署拓扑、runbook |
| [docs/architecture/validation.md](docs/architecture/validation.md) | 校验与验证(**项目真正的科研风险**):历史回测、分层权重审计、误差棒、失效模式 |
| [docs/architecture/roadmap.md](docs/architecture/roadmap.md) | 落地路线 P0→P3 与 YAGNI 推迟项,各自触发条件 |

---

## 落地状态 / 路线

最薄垂直切片优先:先证科研可行,再证规模、常驻、硬化。完整退出标准见 [docs/architecture/roadmap.md](docs/architecture/roadmap.md)。

| 阶段 | 范围 | 故意不做 |
|---|---|---|
| **P0** 打通一条线 | 1 万公民 / 1 维度 / 10 焦点 / 1 事件 / SQL 扩散 / 1 份报告 | gateway · observer · sentry · TEE 全不要 |
| **P1** 放大人口与维度 | 完整画像 / 分层抽样 / NATS 版 a3s-event / a3s-lane 优先级 / 快照 | 7×24 还没上 |
| **P2** 上 7×24 | 日常 ambient 仿真 / a3s-ahp 监督 / a3s-gateway 入口 + 缩容到零 + SSE 看板 | — |
| **P3** 生产硬化 | a3s-observer 审计 / a3s-sentry 护栏 / a3s-power TEE / 模型灰度 | — |

**YAGNI(需要时再加)**:a3s-box 沙箱(纯推理无代码执行)、字面 1M 社会图(混合矩阵够)、每公民一次 LLM(永不)、TEE(无真实 PII 不需要)。

---

## 技术栈

- **a3s 栈**:a3s-code `4.1.0` · a3s-lane `0.4.0` · a3s-event `0.3.0` · a3s-memory `0.1.1` · a3s-power `0.4.2` · a3s-gateway `1.0.11` · a3s-observer `0.11.0` · a3s-sentry `0.6.0` · a3s-acl `0.2.1` · a3s-ahp `2.4.0`
- **控制面 / 编排**:nestify(NestJS · DDD · Kysely),沿用工作区现成约定
- **群体层存储**:Postgres + pgvector(`citizen` 1M+、`opinion_vec`、混合矩阵、`snapshot`)
- **事件总线**:NATS JetStream(经 a3s-event,File 存储 / 默认 7 天 / durable pull consumer)
- **配置**:HCL / `.hcl`(经 a3s-acl)

---

## 许可证

TODO:许可证待定(占位)。
