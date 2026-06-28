# 三层智能体模型 · agent-model

> 风洞 WindHole 的核心建模决策:用**分层保真(tiered fidelity)**把"百万级异构自主智能体"拆成三层,
> 让 LLM 成本随**样本量**增长、而非随**人口**增长。本文是三层模型的唯一事实源;
> 数据落盘见 [./data-model.md](./data-model.md),事件如何流过三层见 [./event-lifecycle.md](./event-lifecycle.md),
> 校准/外推的科研风险见 [./validation.md](./validation.md),车道调度与 7×24 见 [./runtime-operations.md](./runtime-operations.md),
> a3s 组件总映射见 [./a3s-stack.md](./a3s-stack.md),全局背景见根 [../../README.md](../../README.md)。

---

## 0. 一个决定全局的判断

**绝不为每个公民跑一个常驻 LLM 智能体。**

1M agent × 每跳一次 LLM ≈ 每小时数十万次调用 ≈ 数百万美元/月,而且吞吐根本撑不住——这不是优化问题,是选型问题,naive 方案直接否掉。方案能成立,押在三件事上:

1. **分层保真**:绝大多数智能体绝大多数时间只是一行数学状态向量;只有事件爆炸半径内、人口分层抽样出的**代表样本**才真正调用 LLM。
2. **事件驱动激活**:没有事件时不烧 LLM;有事件时只点燃命中的分层(见 [./event-lifecycle.md](./event-lifecycle.md))。
3. **样本外推**:用带权重的分层抽样把几千个代表的反应外推到百万人口(见 §3、[./validation.md](./validation.md))。

> 一句话:**百万级 = 一张表 + 一个向量;LLM 智能体 = 几千个抽样代表。** 这条不成立,后面全不成立。

这是 agent-based modeling 几十年的常规做法,不是凑合。

---

## 1. 三层总表

| 层 | 规模 | 用 LLM? | 本质 | a3s 落点 |
|---|---|---|---|---|
| **群体层 Cohort** | 1M+ | ❌ | 每个公民 = 一行:人口画像向量 + 低维状态向量(对 N 议题的 `opinion_vec`、`trust`、`emotion`、`susceptibility`)。事件传播 = 向量化 SQL 批处理,百万行一次刷新,零 LLM | Postgres + pgvector(nestify 控制面;**不用** a3s-memory,见 §2.1 理由) |
| **焦点层 Focal** | 1k–5k | ✅ | 跨人口维度的**分层抽样代表**,每个 = 一个 a3s-code 会话(人设进 system prompt,记忆 = 人生经历)。事件来时真正推理,输出结构化 `{opinion_delta, sentiment, action, rationale}`;其反应**校准它所代表分层的扩散参数** | a3s-code 4.1.0 会话 + a3s-memory 0.1.1(FileMemoryStore)+ a3s-power 0.4.2 推理 |
| **聚光层 Spotlight** | 几个,按需 | ✅ | 用户想审视的具体人设("给我看一个三线城市 45 岁工人怎么想"),完整多轮对话 + 完整记忆 | a3s-code 4.1.0 完整可续 session(`with_session_store` + `with_session_id`) |

三层之间是**保真度梯度**,不是三个独立系统:聚光是焦点的"放大版"(同一套 a3s-code 会话,只是多轮且常驻);焦点是群体的"采样探针",它的结构化输出被压缩成几个标量参数,喂给群体层的 SQL 扩散。LLM 只在焦点/聚光发生,几千次量级;百万级永远在群体层的纯数学里。

---

## 2. 逐层展开

### 2.1 群体层 Cohort(1M+,无 LLM)

**规模**:1M+ 行,目标可放大到城市/省级人口。
**是否用 LLM**:否,永远不。
**本质**:每个公民是 `citizen` 表的一行(完整 schema 见 [./data-model.md](./data-model.md)):

```sql
-- 群体层不是"进程",就是数据。详见 ./data-model.md
citizen (
  id              bigint primary key,
  region          text,
  demo            jsonb,          -- {education, family, occupation, income_band, experience_tags[]}
  opinion_vec     vector(d),      -- 对 d 个议题的立场(pgvector)
  trust           real,           -- 对信息源的信任
  susceptibility  real,           -- 易感性:越高越容易被邻居/事件带动
  emotion         real,           -- 情绪状态(对齐 §1 与 citizen.emotion)
  representative_id bigint         -- → focal_agent.id:我被哪个焦点代表
)
```

事件到来后,群体层的"行为"是一遍**向量化 SQL 批处理**:用焦点层校准出的分层扩散参数(§5)+ 群体间混合矩阵(cohort mixing matrix,不存 1M×1M 边)对 `opinion_vec` 做一次有界观点动力学更新。百万行一次 `UPDATE`,零 LLM。

**a3s 落点**:Postgres + pgvector(nestify 控制面/编排,沿用工作区现成约定)。

> **诚实边界**:群体层**刻意不用** a3s-memory。a3s-memory 0.1.1 的 `FileMemoryStore` 是 per-item 单文件 I/O(磁盘布局 `index.json` + `items/{id}.json`,原子写),为单个智能体的 episodic 记忆设计,**不适合百万行**;且从 a3s-code 路径只能拿到 `FileMemoryStore`/`InMemoryStore`(未启用 `sqlite`/`sqlite-vec` feature),没有向量检索。百万级状态正确地放 Postgres/pgvector,而不是 a3s-memory。

### 2.2 焦点层 Focal(1k–5k,用 LLM)

**规模**:1k–5k 个会话,每个代表一个人口分层格(stratum cell)。
**是否用 LLM**:是——这是 LLM 预算花的地方。
**本质**:每个焦点智能体 = 一个 a3s-code 4.1.0 会话:

- **人设进 system prompt**:`SessionOptions::with_prompt_slots(SystemPromptSlots)`,把分层画像("45 岁,三线城市,制造业,收入带 3,经历标签:经历过下岗")写进系统提示(a3s-code 4.1.0,`session_options.rs`)。
- **记忆 = 人生经历**:`with_file_memory(dir)` 或 `with_memory(Arc<dyn MemoryStore>)`,后端是 a3s-memory 0.1.1 的 `FileMemoryStore`;`focal_agent.memory_path` 就是这个落盘目录。
- **推理后端**:`with_llm_client(Arc<dyn LlmClient>)` 指向 a3s-power 0.4.2(OpenAI 兼容),完全覆盖默认 provider 工厂(a3s-code 4.1.0)。
- **封顶花费**:`with_budget_guard(BudgetGuard)`(`check_before_llm`/`record_after_llm`)+ 编排层 `WorkflowBudget` 软上限——成本 ∝ 样本量,可封顶(a3s-code 4.1.0)。
- **事件来时真正推理**,输出结构化反应(§4、§5)。

焦点反应的价值不在"这一个人怎么想",而在**它代表的那个分层怎么想**:几千个焦点的结构化输出被聚合成各分层的扩散参数,驱动群体层的百万行 SQL(§5)。

**a3s 落点**:a3s-code 4.1.0(会话 + 结构化输出 + 记忆注入)+ a3s-memory 0.1.1(episodic 落盘)+ a3s-power 0.4.2(推理)。入队与抢占由 a3s-lane 0.4.0 的自定义 `event`(P=1)车道负责(见 [./runtime-operations.md](./runtime-operations.md))。

### 2.3 聚光层 Spotlight(几个,按需,用 LLM)

**规模**:个位数,用户点开时才起。
**是否用 LLM**:是,且是最重的——完整多轮 + 完整记忆。
**本质**:和焦点同样是 a3s-code 4.1.0 会话,差别是**保真度拉满、生命周期常驻**:

- 多轮对话用 `with_session_store(...)` + `with_session_id(...)` 做可续会话(a3s-code 4.1.0),用户可以反复追问同一个人设。
- 既能 `send({prompt})` 自由对话(返回 `result.text`),也能在需要时复用同一个 `generate_object` 结构化形状(§5)。
- 它**不参与外推**:聚光是给人看的具体个体,不是统计代表,因此不进 §3 的权重体系。

**a3s 落点**:a3s-code 4.1.0 完整 session(Node `@a3s-lab/code` / Python `a3s-code`,均 4.1.0)。

---

## 3. 分层抽样:如何代表人口、如何外推

### 3.1 分层怎么切

`stratum_key` = 人口维度的交叉格,例如 `region_bucket × education × occupation × income_band`(经历标签可作二级细分)。每个非空格分配 1 个或多个焦点智能体:

```sql
-- 每个焦点代表一个分层格;citizen.representative_id 指回它
focal_agent (
  id            bigint primary key,
  stratum_key   text,          -- 'rural_worker_45_income3'
  persona_prompt text,         -- 进 a3s-code system prompt 的人设
  memory_path   text,          -- a3s-memory FileMemoryStore 目录
  sample_weight real           -- 外推设计权重(= 分层 member_est / 分层焦点数)
)
```

**配额分配**:基线用按人口规模的比例分配;对**组内方差大**的分层(反应分歧大、政治敏感)做 Neyman 式加权超采(多放几个焦点),把 LLM 预算花在信息量高的地方。这正是"1M 次调用不会更准"的另一面:决定精度的是**每个分层的有效样本数**,不是总调用数(§7)。

### 3.2 怎么外推回人口

每个公民通过 `representative_id` 绑定到一个焦点;每个焦点带一个**设计权重** `w_s = (分层 s 的人口) / (分层 s 的焦点数)`。任一人口级量的估计是分层加权和:

```
人口估计 = Σ_s  w_s · focal_response_s
```

群体层的百万行不是"复制"焦点答案,而是把焦点答案降维成**分层扩散参数**(§5),再让每个公民按自己的 `susceptibility`/`trust` 和邻居混合做有界更新——所以同一分层内的公民不会被压成同一个值,异质性保留在状态向量里。

**外推必须报误差棒**:用分层内焦点反应的方差 + 设计权重算置信区间,给区间估计而不是假装精确的点估计。这是项目真正的科研风险,工程架构只让它**可被验证、可被审计**,不替你验证——详见 [./validation.md](./validation.md)。

---

## 4. 焦点智能体的 a3s-code 会话形状

### 4.1 会话装配(Rust 核心,API 名以 a3s-code 4.1.0 为准)

```rust
// a3s-code-core 4.1.0:Agent::create(acl) -> agent.session(workspace, SessionOptions)
let agent = Agent::create("focal.acl")?;
let session = agent.session(
    workspace,
    SessionOptions::default()
        // 人设进 system prompt(分层画像)
        .with_prompt_slots(persona_slots /* SystemPromptSlots */)
        // 记忆 = 人生经历,落盘到 focal_agent.memory_path(a3s-memory 0.1.1 FileMemoryStore)
        .with_file_memory(&focal.memory_path)
        // 推理后端指向 a3s-power 0.4.2(OpenAI 兼容);也可换 record/replay 客户端做回测
        .with_llm_client(a3s_power_client.clone())
        .with_temperature(0.7)
        // 封顶花费:成本 ∝ 样本量(BudgetGuard:check_before_llm / record_after_llm)
        .with_budget_guard(budget_guard.clone()),
)?;
```

### 4.2 记忆:跨事件复利的 episodic 长期记忆

- **写**:用 `remember_failure(...)`(落 `MemoryType::Episodic`,importance `0.9`)记下"上次裁员事件我失业了";`remember_success(...)`(`Procedural`,importance `0.8`)记下应对策略(a3s-code 4.1.0 `AgentMemory`)。
- **老化**:a3s-memory 0.1.1 的 `RelevanceConfig`(`decay_days=30`,`importance_weight=0.7`,`recency_weight=0.3`)给出 `score = importance·0.7 + exp(-age/30d)·0.3`;`PrunePolicy`(`max_age_days=90`,`min_importance_to_keep=0.5`)做容量/老化清理。
- **读(自动注入)**:配了 memory store 后,agent 每轮自动 `recall_similar(prompt, 5)` 取 top-5 按 relevance 排序的记忆,作为**预算化的 ContextResult**(`priority 0.35`/`trust 0.7`/`freshness 0.5`)注入,并发 `MemoryRecalled`+`MemoriesSearched` 事件(a3s-code 4.1.0 `turn_context.rs`)。是"可选证据",不是无脑塞满上下文。

> **诚实边界**:记忆自动召回**固定 top-5、固定按 relevance**,循环路径不可调召回条数;且底层 `search` 是**子串匹配**(a3s-memory 0.1.1 `FileMemoryStore`),无语义/向量检索(`sqlite-vec` 在 a3s-code 路径不可达)。议题/观点的"语义相似"召不出来——所以风洞给记忆打 `tags`(议题 id、事件类型)+ `MemoryType`,用 `search_by_tags` 而非指望语义检索。

### 4.3 取结构化反应(SDK,nestify 编排侧)

nestify 用 Node/Python SDK(均 4.1.0)起会话、喂事件、取结构化反应:

```ts
// Node @a3s-lab/code 4.1.0:结构化输出走内置 generate_object 工具
const agent = await Agent.create("focal.acl");
const session = await agent.session(workspace, {
  promptSlots: personaSlots,
  memoryStore: new FileMemoryStore(focal.memoryPath), // 类型化扩展对象
  // ...推理后端经 with_model('provider/model') + OpenAI 兼容 base URL 指向 a3s-power(SDK 不暴露 llmClient,那是 Rust 核心选项);budgetGuard/temperature 同上
});

const result = await session.tool("generate_object", {
  schema: REACTION_SCHEMA,          // 见 §5
  schemaName: "reaction",
  prompt: `事件:${event.summary}\n你会如何反应?`,
  mode: "auto",                     // auto|strict|json|tool|prompt,默认 auto
  maxRepairAttempts: 2,             // 0-5,默认 2
});
const reaction = JSON.parse(result.output).object; // {opinion_delta, sentiment, action, rationale}
```

> **诚实边界(关键)**:a3s-code 4.1.0 的 `generate_object` **没有 provider 原生结构化输出**——`auto`/`strict`/`json` 三种 mode 当前**全部回退到 tool 模式**,实现是合成一个 `emit_<schema>` 工具调用,再用**内置的 JSON-Schema 子集校验器** + 自动 repair 回灌(源码注释:provider-level `response_format` 尚未接线)。换言之,焦点层的 schema 约束来自 a3s-code 自己的校验器,**不是** a3s-power 的 GBNF 约束解码。a3s-power 0.4.2 确实支持 `response_format=json_schema`(JSON Schema→GBNF),但那是直连 `/v1/chat/completions` 的能力,不经 `generate_object`;若要硬约束解码,需在编排侧直接调 a3s-power,而非 a3s-code 工具。

---

## 5. 结构化输出 schema 与扩散参数校准

### 5.1 焦点反应的 JSON schema

设计成只用 a3s-code 4.1.0 内置校验器**支持的关键字子集**(`type`/`enum`/`const`/`required`/`properties`/`additionalProperties:false`/`items`/`min-maxItems`/`min-maxLength`/`pattern`/`minimum-maximum`/`exclusive*`/`anyOf`/`oneOf`;**`$ref` 会被跳过不校验**,故不用 `$ref`):

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["opinion_delta", "sentiment", "action", "rationale"],
  "properties": {
    "opinion_delta": {
      "type": "array",
      "description": "对每个议题的观点增量,顺序与 citizen.opinion_vec 的 d 维严格对齐,取值 [-1,1];P0 d=1 即单元素数组",
      "items": { "type": "number", "minimum": -1, "maximum": 1 },
      "minItems": 1,
      "maxItems": 1
    },
    "sentiment": {
      "type": "number", "minimum": -1, "maximum": 1,
      "description": "焦点对本次事件的整体情绪取向,负=负面/抵触,正=正面/支持(对齐 event_reaction.sentiment real)"
    },
    "action": {
      "type": "string",
      "enum": ["share", "protest", "ignore"],
      "description": "P0 默认动作集;按场景可扩展(如 boycott/comply/voice_support)"
    },
    "rationale": {
      "type": "string", "minLength": 1, "maxLength": 400,
      "description": "推理理由,供审计与影响报告引用,不进数值扩散"
    }
  }
}
```

返回的 `StructuredResult` 还带 `raw_text`/`usage`/`repair_rounds`/`mode_used`(a3s-code 4.1.0 `structured.rs`),`usage` 可直接喂成本核算与误差棒分母。

### 5.2 焦点反应 → 分层扩散参数

校准的本质:**把几千个焦点的高维结构化输出,压缩成每个分层、每个议题的几个标量参数**,让百万行 SQL 只需要这几个标量。

对分层 `s`、议题 `i`,聚合该分层所有焦点的反应:

```
drive[s,i]     = mean_over_focals( opinion_delta[i] )        -- 外部驱动(事件对该分层的方向与力度)
gain[s]        = f( 分布(sentiment), 分布(action) )           -- 情绪/行动越激烈,扩散增益越高
susc_adj[s]    = g( mean(|sentiment|), mean(|opinion_delta|) ) -- 易感性整体漂移:由情绪/观点变动量级派生(非 LLM 输出字段)
```

群体层一遍向量化 SQL 把这些标量套到百万行上(有界观点动力学 / bounded-confidence,保留个体异质性):

```sql
-- ⑥ 传播:百万行一次 UPDATE,零 LLM。参数来自上面的 drive/gain/susc_adj
UPDATE citizen c
SET opinion_vec = clamp_vec(
      c.opinion_vec
      + c.susceptibility * p.gain * (p.drive - c.opinion_vec)   -- 向事件驱动靠拢,按个体易感性缩放
      + p.homophily_weight * (m.neighbor_mean_opinion - c.opinion_vec), -- 混合矩阵带来的同质性拉力
      -1.0, 1.0),
    susceptibility = clamp(c.susceptibility + p.susc_adj, 0, 1)
FROM stratum_params p, cohort_mixing m
WHERE c.stratum_key = p.stratum_key
  AND c.region      = m.region;       -- 邻居用 cohort mixing matrix,不存 1M×1M 边
```

扩散常数(衰减率、confidence bound、同质性权重、各分层增益/易感性)写成 a3s-acl 0.2.1 的 HCL 场景配置:

```hcl
# a3s-acl 0.2.1 是纯语法层:解析成 Document/Block/Value,不求值、不读环境、不做插值。
# 语义校验(字段是否合法/必填)由编排层自己做。
diffusion "default" {
  decay_to_baseline = 0.02     # ambient 车道每 tick 观点向基线回归速率
  confidence_bound  = 0.35     # bounded-confidence:超出此距离两点不互相影响
  homophily_weight  = 0.70     # 混合矩阵中同质连边的拉力权重

  stratum "rural_worker_45_income3" {
    drive_gain     = 1.00      # 焦点反应 → drive 的放大系数(由历史回测调)
    susceptibility = 0.60
  }
}
```

> 校准参数的**正确性**靠历史真实事件回测(过去政策/新闻 + 已知民调/舆情),分层权重可审计,报误差棒——这是科研风险,见 [./validation.md](./validation.md)。a3s-observer 提供"焦点实际调了多少次 LLM、跑了什么"的 ground truth 用于发现仿真退化(P3,见 [./a3s-stack.md](./a3s-stack.md))。

---

## 6. 为什么 1M 次独立 LLM 调用不会更准,只会更贵更吵

这是反对"既然有 LLM,就给每个公民跑一次"的核心论证。三条独立的理由,任一条都足以否掉它:

**(1) 更贵——成本线性于调用数,且无批处理可摊薄。**
LLM 成本 ∝ 调用次数。每事件 1M 次 × 单价 ≈ 数百万美元/月;几千个代表 ∝ 样本量,差三个数量级。而且 a3s-power 0.4.2 **没有批处理 API**(不存在 `/v1/batches`;代码里的 "batch prefill" 是 picolm 内部优化,不是批量作业接口),只有单请求级并发 + `ConcurrencyLimiter`(vLLM 式信号量,超额**排队不拒**)。1M 并发请求只会把队列堆到天上,吞吐被显存/EPC 卡死。喂入侧也撑不住:a3s-lane 0.4.0 的调度器是 10ms 轮询、每 tick 只派发一条命令,稳态 ≈100 派发/秒/调度器(与车道 `max_concurrency` 无关),根本喂不出 1M/事件。**百万级只能来自向量化 SQL,不可能来自 lane 或 LLM。**

**(2) 不会更准——信息量由"分层数",不由"调用数"决定。**
人口反应的可识别结构是条件分布 `P(reaction | demo)`。同一分层格内、条件在同一画像向量上的 LLM 人设近似**可交换(exchangeable)**:抽 200 次已经把这个分层的条件均值/方差估计住了,再抽 200,000 次只是对**同一个条件分布**的重复采样,标准误 ∝ 1/√(分层内有效样本数),而分层数没变。换言之,5k → 1M 没有新增任何分层,只是在老分层里过采样。决定精度的是"每个分层采够没有"和"人设保真度"(§3.1 的 Neyman 加权正是冲着这个),不是总量。

**(3) 更吵——独立随机调用是噪声源,不是信号源。**
每次 LLM 调用带采样温度噪声,还可能产出离群/幻觉行动。把 1M 个独立带噪声抽样聚合,**消不掉系统性偏差**(人设对某立场的模型先验),只会把方差和病态生成的绝对数量放大 200 倍:更多要 a3s-observer 审计的轨迹、更多 repair 循环、更多 rate-limit 失败、更多要 a3s-sentry 兜的违规内容(护栏见 [./a3s-stack.md](./a3s-stack.md))。噪声复利,信号不复利。

**结论**:把同样的预算花在"每分层采够 + 人设校准 + 历史回测验证"上,比花在调用量上**严格更优**。样本即产品;调用量是成本,不是精度。

---

## 7. 推迟项与诚实边界(明确标注)

- **聚光层的语义记忆检索**:推迟。当前 a3s-code 路径只有子串匹配的 `FileMemoryStore`;若要"按议题语义召回人生经历",需在 a3s-memory 启 `sqlite-vec`(a3s-code 未启用),属未来项。现阶段用 tags + `MemoryType` 兜。
- **provider 原生 json_schema 硬约束解码**:推迟接入焦点主路径。a3s-code 4.1.0 `generate_object` 走 tool 模式 + 子集校验器;a3s-power 0.4.2 的 `response_format=json_schema`(GBNF)真实存在但不经 a3s-code,需要时由编排侧直连 a3s-power。
- **a3s-power TEE 隐私**:推迟到 P3 且无真实 PII 时不做(YAGNI)。SEV-SNP/TDX/attestation/加密模型真实存在(a3s-power 0.4.2),但风洞早期用 mock 数据,普通推理即可。
- **a3s-box 沙箱**:不做。焦点/聚光是纯推理智能体,不执行生成的代码/工具,无需 MicroVM 隔离。
- **字面 1M 社会图**:不做。群体间混合矩阵(cohort mixing matrix)已覆盖扩散;只有要模拟具名个体真实关系网时才上真实图(见 [./data-model.md](./data-model.md))。
- **每公民一次 LLM**:永不做(§6)。

---

## 8. 相关文档

- [./data-model.md](./data-model.md) — `citizen` / `focal_agent` / `event_reaction` / `snapshot` 完整 schema、混合矩阵
- [./event-lifecycle.md](./event-lifecycle.md) — 事件 ①–⑧ 核心循环:三层如何被一个事件依次点燃
- [./runtime-operations.md](./runtime-operations.md) — a3s-lane `event`(P=1)/`ambient`(P=5)自定义车道、7×24、缩容到零
- [./validation.md](./validation.md) — 历史回测、分层权重审计、误差棒、仿真退化检测
- [./a3s-stack.md](./a3s-stack.md) — 全部 a3s 组件在风洞中的角色与版本
- [../../README.md](../../README.md) — 风洞总览与落地顺序(P0–P3)
