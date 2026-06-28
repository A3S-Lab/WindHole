# 校验与验证 Validation

> 这是风洞**真正的科研风险所在**。前面所有文档讲的是"怎么把仿真跑得又快又便宜";本章讲"凭什么相信跑出来的数"。工程架构只能让结论**可被验证**,不能替你证明它对。本章诚实地标注哪些能验、哪些验不了。

相关文档:[三层智能体与抽样](./agent-model.md) · [数据模型](./data-model.md) · [事件生命周期](./event-lifecycle.md) · [观点扩散动力学](./event-lifecycle.md) · [可观测性与护栏](./runtime-operations.md) · [落地顺序](./roadmap.md) · [总览](../../README.md)

---

## 1. 核心断言与它的可证伪形式

整个风洞押在一句话上:

> **少量分层抽样的焦点智能体(1k–5k),其 LLM 反应可以外推到百万级人口。**

这不是工程命题,是统计 + 社会建模命题。它可以拆成两个**独立**的可证伪子命题,二者验证难度天差地别:

| 子命题 | 内容 | 能否证伪 | 谁来验 |
|---|---|---|---|
| **A. 扩散保真** | 给定焦点反应作为边界条件,廉价 SQL 传播(见 [diffusion](./event-lifecycle.md))能复现历史民调的**聚合**迁移 | **能**(用历史事件回测,§3) | 工程 + 数据 |
| **B. 焦点保真** | 焦点 LLM 智能体的反应,真的像它所代表的那类真人 | **大部分不能**(缺 per-persona ground truth) | 科研,部分不可解 |

诚实地说:**A 可拟合,B 是深坑。** 聚合民调能标定扩散参数,但无法证明某个"三线城市 45 岁工人"焦点体的内心独白是对的——我们没有那个人的真实逐条反应做标签。所以风洞**永远不宣称单体保真**,只宣称"在聚合层、带误差棒、经回测校准的人口迁移估计"。把这条写死在每份报告里。

---

## 2. 验证为什么必须先于规模

naive 直觉是"先做大再校准"。错。规模放大的是**未经验证的偏差**,不是信号。落地顺序([roadmap](./roadmap.md))因此把验证门嵌进每个阶段:

| 阶段 | 验证门(过不了不进下一阶段) |
|---|---|
| **P0** | 冒烟:1 事件 → 人口观点分布**非退化**(不是全 0、不是全同、方差不塌)。这是 sanity,不是 validation。 |
| **P1** | 首次回测:≥1 个历史事件,留出法报**样本外** RMSE 与误差棒(§3、§5)。 |
| **P2** | 滚动回测 + 校准曲线(§5);ambient 漂移监控(§7、回声室防线 §8.1)。 |
| **P3** | [a3s-observer](./runtime-operations.md) ground truth 退化告警(§7);成本封顶(§7.3)。 |

---

## 3. 历史事件回测:怎么调扩散参数

### 3.1 回测闭环

```
历史事件 E(已知民调结果 truth)
  → 焦点反应(LLM,跑一次,落库)         ← 昂贵层,固定
  → 扩散参数 θ 扫描 + 向量化 SQL 传播     ← 廉价层,可反复扫
  → 预测聚合迁移 pred
  → 损失 L(pred, truth) → 拟合 θ
  → 留出事件上报样本外误差(过拟合唯一防线)
```

关键设计:**把昂贵的 LLM 反应层和廉价的扩散参数层解耦。** 焦点反应对每个 `(event, focal)` 只跑一次,结果落 `event_reaction` 表;之后所有参数扫描只重放这条廉价 SQL,**零新增 LLM 调用**。这既是成本必需(成本 ∝ 样本量,见 [agent-model](./agent-model.md)),也让参数拟合可复现。

### 3.2 让焦点反应层本身可复现(record/replay)

落库只保证"同一批反应被复用"。要让回测在**重跑时逐字节确定**(回归测试、CI),把推理后端对象化注入:`a3s-code-core 4.1.0` 的 `SessionOptions::with_llm_client(Arc<dyn LlmClient>)` **覆盖** provider 工厂(可注入 record/replay 客户端做确定性回测)——第一遍用 record 客户端打 [a3s-power](./runtime-operations.md)(`a3s-power 0.4.2`,OpenAI 兼容)真推理并录制,回放遍用 replay 客户端读缓存,确定性地消除 LLM 随机性。

> 诚实约束:回放的**权威来源必须是风洞自己的 Postgres**(`event` / `event_reaction` / `snapshot` 表),不是事件总线、不是队列。原因见 §6——`a3s-event 0.3.0` 的 `history()` 是 best-effort 近期取数(`DeliverPolicy::Last`),`a3s-lane 0.4.0` 的持久化只是元数据记账、重启不可重放。二者都**不能**作回测的事实源。

### 3.3 扩散参数扫描(廉价 SQL)

参数扫描只动这条向量化 SQL,焦点反应当常量读入([diffusion](./event-lifecycle.md) 有完整动力学):

```sql
-- 给定缓存的焦点反应 r 与一组扩散参数 θ,单步传播。
-- 参数扫描只重跑这条 SQL,不再调任何 LLM。
update citizen c set opinion_vec[:topic] =
    c.opinion_vec[:topic]
  + :homophily_weight * c.susceptibility
                     * (r.opinion_delta[:topic] - c.opinion_vec[:topic])   -- 朝代表反应靠拢
  - :decay_to_baseline * (c.opinion_vec[:topic] - b.baseline_vec[:topic]) -- 向基线回落(抗回声室)
from focal_agent f
join event_reaction r on r.focal_agent_id = f.id and r.event_id = :event
join stratum_baseline b on b.stratum_key = f.stratum_key
where c.representative_id = f.id;
```

### 3.4 损失与拟合(参数要少)

```ts
// 回测 harness:焦点反应已固定,只扫扩散参数 θ
type Theta = { homophilyWeight: number; decayToBaseline: number };

async function backtest(eventId: string, θ: Theta): Promise<number> {
  await sqlPropagate(eventId, θ);            // 廉价向量化 SQL,零 LLM
  const pred  = await aggregateShift(eventId);   // 按人口维度卷出迁移
  const truth = await knownPolling(eventId);     // 历史民调 ground truth
  return weightedRMSE(pred, truth);              // 标量损失,按分层权重加权
}

// 留出法:train 事件拟合,test 事件报"样本外"误差 —— 这是过拟合的唯一硬防线
const θ   = await fitOnTrainEvents(trainIds);    // 粗网格 / 坐标下降即可
const oos = await meanOver(testIds, id => backtest(id, θ));
```

**参数数量是政治问题。** 历史上"已知民调结果"的政策/新闻事件极稀缺(一国十年也就几十个量级)。参数多于事件 = 过拟合(§8.2)。风洞刻意让扩散模型只有 3–4 个有社会学含义的参数(同质性、基线衰减等),给**先验区间**而非定值,在 `a3s-acl 0.2.1` 场景文件里声明:

```hcl
diffusion {
  # 待回测标定;给区间表达"我们也不确定",不是假装知道精确值
  homophily_weight  = 0.65   # 先验 [0.40, 0.90]
  decay_to_baseline = 0.02   # 先验 [0.00, 0.05]
  # 易感性复用 citizen.susceptibility 列(per-citizen 数据,非待标定的扩散参数)
}
```

> a3s-acl 限制:`a3s-acl 0.2.1` 是**纯语法层**,`parse()` 只产 AST,不求值、无 schema/类型校验(README 写的 `env()`/`concat()` 仅被解析成 `Value::Call`,不执行)。上面的"先验区间"和"参数合法性"必须由 nestify 读 AST 后自己校验,acl 不替你做。

---

## 4. 分层权重审计

聚合靠加权求和:每个公民被一个焦点体代表,焦点体带分层权重 `weight = 分层人口 / 分层焦点样本数`。审计就是**证明这个加权和没撒谎**。

### 4.1 三条红线(SQL 直接查)

```sql
-- 红线审计:任何一行返回都是缺陷
select
  s.stratum_key,
  s.member_est,
  count(distinct f.id)                              as focal_n,
  s.member_est::float / nullif(count(distinct f.id),0) as weight_per_focal,
  count(c.id)                                        as cohort_n
from cohort_group s
left join focal_agent f on f.stratum_key       = s.stratum_key
left join citizen     c on c.representative_id  = f.id
group by s.stratum_key, s.member_est
having count(distinct f.id) = 0           -- ① 有分层没代表(外推黑洞)
    or count(c.id) <> s.member_est;        -- ② 人口覆盖不齐(权重和≠总人口)
```

### 4.2 有效样本量:误差棒的真实分母

权重不均时,名义样本数会骗人。权重由 `cohort_group.member_est` 除以各分层焦点计数派生(见 [data-model](./data-model.md)),报误差棒前先算 Kish 有效样本量:

```sql
-- n_eff = (Σw)^2 / Σ(w^2);n_eff 远小于焦点总数 → 误差棒必须相应放大
with focal_weight as (   -- 由 cohort_group.member_est 与各分层焦点计数派生(见 data-model)
  select f.id,
         g.member_est::float
           / nullif(count(*) over (partition by f.stratum_key), 0) as weight
  from focal_agent f
  join cohort_group g on g.stratum_key = f.stratum_key
)
select sum(weight) as w_sum,
       power(sum(weight),2) / sum(weight*weight) as n_eff
from focal_weight;
```

若某分层 1 个焦点体代表 20 万人,它的 `n_eff` 贡献极低,该分层的结论只能给宽区间或直接标"不可外推"。

### 4.3 后分层校正(post-stratification / raking)

焦点抽样难免偏离人口真实边际(§8.3)。用普查边际对加权后的焦点分布做 raking,把每个边际拉回已知真值;校正前后的权重都要**留痕、可回放**。

### 4.4 可审计快照(ahp verification 事件)

每轮验证产出一个结构化、可回放的快照,用 `a3s-ahp 2.4.0` 的 `VerificationEvent`(含 `VerificationCheck` + `VerificationStatus` 的 `pending/running/passed/failed/skipped/needs_review` + `residual_risks`):

```json
{
  "event_type": "verification",
  "payload": {
    "checks": [
      {"name": "weights_sum_to_population", "status": "passed"},
      {"name": "all_strata_represented",    "status": "passed"},
      {"name": "min_n_eff_per_stratum",     "status": "needs_review",
       "detail": "stratum=rural_low_income_45plus n_eff=3.1 < 阈值 8"},
      {"name": "oos_backtest_rmse",         "status": "needs_review",
       "detail": "0.11 > 阈值 0.08"}
    ],
    "residual_risks": ["焦点保真度无 per-persona ground truth,§1.B 不可证伪"]
  }
}
```

> ahp 限制:`a3s-ahp 2.4.0` **不计算**这些 check,也不强制执行决策(README:"agent owns enforcement")。它只是协议层——校验逻辑在 nestify/harness 里跑,ahp 负责把结果作为结构化、可回放事件传输与留痕。`verification` 是 fire-and-forget 但 server 仍校验 payload 结构。

---

## 5. 为何报误差棒,不报点估计

一个点估计("增税后支持率 -6.3%")是**对系统不确定性的谎报**。误差不是装饰,是结论的一部分。不确定性有四个来源,前三个可量化、第四个不可:

| 来源 | 含义 | 量化方法 |
|---|---|---|
| 抽样不确定性 | 有限焦点样本代表整个分层 | 分层内对焦点反应 bootstrap → 分层均值 CI |
| LLM 随机性 | 同一人设、同一事件,温度导致 run 间方差 | 焦点反应重复 N 次,测方差(§3.2 的 replay 可固定它做回归) |
| 参数不确定性 | 扩散 θ 由有限历史拟合 | 回测残差 → θ 后验/区间 → 蒙特卡洛传播到聚合 |
| **结构不确定性** | 混合矩阵近似、模型本身是错的 | **不可量化** —— 只能在报告里声明,绝不藏 |

报告输出长这样,把每个数字的"分母"和"覆盖范围"都摊开:

```json
{
  "topic": "vat_raise",
  "predicted_support_shift": -0.063,
  "ci80": [-0.092, -0.031],
  "n_eff": 41,
  "calibration": { "nominal": 0.80, "empirical_coverage": 0.74 },
  "caveat": "区间覆盖抽样+LLM+参数不确定性;不含结构误差(混合矩阵/模型偏差)"
}
```

**校准是误差棒的诚实性检验。** 报 80% 区间,就要在留出回测上验证这些区间**真的**覆盖了约 80% 的真值(reliability diagram)。`empirical_coverage=0.74 < 0.80` 说明区间偏窄、系统性过自信,必须加宽或在报告里标注。一个永远不被校准检验的误差棒,和点估计一样是骗人的。

> 焦点结构化输出本身的校验:`{opinion_delta, sentiment, action, rationale}` 由 `a3s-code-core 4.1.0` 的 `generate_object` 产出——它经合成工具调用产出结构化对象、返回 `ToolCallResult`,须解析 `out.output` 取结果;其内置校验器只覆盖 JSON-Schema **子集**(`type/enum/const/minimum/maximum/minLength/maxLength/required/additionalProperties/items/...`)。所以反应 schema 必须**只用子集内的约束**(用 `minimum/maximum` 卡 `opinion_delta∈[-1,1]` 与 `sentiment∈[-1,1]`、用 `enum` 卡 `action`),并在 nestify 侧**二次校验**越界值,别指望 LLM 层兜底。

---

## 6. 为什么 Postgres 是回测事实源,而非总线/队列

回测要求"同一历史事件 + 同一焦点反应能精确重放"。两个直觉上该用的 a3s 组件**都不能**承担这个角色,必须诚实标注:

- **a3s-event 0.3.0**:`history()` 底层用 `DeliverPolicy::Last` 拉近期消息,是 best-effort 取数,**不是从头全量扫描**;`list_events/counts` 同受此限。`MemoryProvider` 更是只收订阅后发布的事件、不回放历史。→ 总线适合 7×24 持久扇出([event-lifecycle](./event-lifecycle.md)),**不适合**作回测的完整事件账本。
- **a3s-lane 0.4.0**:持久化是"元数据记账"——enqueue 时 `StoredCommand.payload` 写成空 `{}`(`queue.rs:268`),重启后 `load_commands` 只返回元数据、**没有任何代码重新入队执行**;DLQ 是内存有界环形且不落盘。→ 队列状态**不可重放**。

结论:回测/审计的权威事实源是风洞**自己的** `event` / `event_reaction` / `snapshot` 表(见 [data-model](./data-model.md))。总线与队列是运行时传输,不是历史账本。这是 ponytail 的取舍:用已有的 Postgres 当事实源,不为"可重放"再造一套 event-sourcing。

---

## 7. a3s-observer 作为 ground truth:发现仿真退化

校验信号有两种:**仿真说它做了什么**(应用日志,可能撒谎/有 bug)和**内核看见它实际做了什么**(`a3s-observer 0.11.0`,eBPF,零侵入)。后者是 ground truth,用来抓"仿真悄悄退化"。

### 7.1 observer 给的对账信号

`A3S_OBSERVER_JSON=1` 输出 NDJSON,每行一个 `EnrichedEvent`。对验证最有用的几维:

- **`LlmCall`**(always-on,内核层):`{pid, sni, peer, req_bytes, resp_bytes, latency, ttft}`——**实际** LLM 调用次数 + 字节数 + 延迟/TTFT,按 `(pid,fd)` 累计、socket close 时 flush。
- **`ToolExec`**:`{pid, ppid, uid, argv, cwd}`——焦点会话**实际**执行了什么进程。
- **`LlmApi`**(opt-in,需 `A3S_OBSERVER_SSL=1`,仅 OpenSSL):`{model, prompt_tokens, completion_tokens}`——精确 token 与模型名。

### 7.2 怎么用它抓退化

核心思路:**对账"应该调几次"和"实际调了几次"**。一个事件命中 K 个分层,理论上约 K 次焦点 `generate_object` 调用。observer 数到的真实次数若偏离过大,就是扇出 bug / 失控循环 / 模型被悄悄换掉。

```ts
// a3s-observer 0.11.0:消费 NDJSON ground truth,对账 LLM 调用与工具执行
// 期望:命中 K 个分层 ≈ K 次焦点 LLM 调用
for await (const line of ndjson("/var/run/a3s/observer.ndjson")) {
  const ev = JSON.parse(line);

  if (ev.event?.LlmCall) {                       // always-on:次数 + 字节(成本代理)
    g.llmCalls++;
    g.reqBytes += ev.event.LlmCall.req_bytes;
  }
  if (ev.event?.ToolExec) {                       // 焦点应只走 generate_object
    const bin = ev.event.ToolExec.argv?.[0] ?? "";
    if (!ALLOWED.has(bin)) raise("tool_drift", bin); // 冒出 bash/curl = 配置漂移
  }
  // token 精确值需 ev.event.LlmApi,仅在 A3S_OBSERVER_SSL=1 下出现
}
if (g.llmCalls > expectedCalls * RUNAWAY_FACTOR) raise("llm_fanout"); // 失控循环
```

可抓到的退化类型:**LLM 扇出失控**(调用数 10x 于命中分层数)、**成本蠕变**(req/resp 字节随版本上涨)、**模型静默替换**(`provider`/`sni` 与配置不符)、**工具漂移**(焦点会话本应纯推理,却 exec 了进程)。

### 7.3 observer 不给什么(诚实边界)

- **没有内置"失控循环检测"/速率限制**:observer 只发 ground truth 事件,§7.2 那个对账 comparator 是**风洞自己写**的消费侧逻辑,不是 observer 现成功能。
- **always-on 核心不含 prompt/响应内容**:`LlmCall` 只有字节/延迟,**没有** prompt 文本、模型名、精确 token。要内容必须 opt-in `A3S_OBSERVER_SSL=1`,且**仅 OpenSSL**(覆盖 Python requests/httpx、Node、curl,**不覆盖** Go crypto/tls、BoringSSL)。所以"焦点反应语义在退化"(措辞变烂、立场坍缩)observer **看不见**——那要靠 `event_reaction` 内容的统计漂移检测(§8.1),不是 observer。
- `ToolExec` 的 argv **每槽截断 64 字节、最多 12 槽**;仅 **Linux + root**(`CAP_BPF + CAP_PERFMON`),在 Linux 6.8 + Aya 0.13 验证。这意味着 observer 审计是 **P3 生产硬化**项([roadmap](./roadmap.md)),早期本机开发跑不了它,验证不能把它当唯一依赖。
- **成本封顶不是 turnkey**:`a3s-sentry 0.6.0` 内置规则全是安全向(privesc/RCE/exfil/injection),**无**花费追踪、**无**正反馈环检测——"封顶花费/掐死病态正反馈"在风洞里是**自写**的 ACL 规则或外部控制器(消费 observer 的 `LlmCall` 字节 + `a3s-code-core 4.1.0` 的 `BudgetGuard` 软上限),不是 sentry 拿来就有。文档不得宣称 sentry 自带成本闸。

---

## 8. 失效模式与缓解

诚实地列出"这套方法会怎么悄悄给出可信但错误的结果",以及现实的缓解(不是消除)。

### 8.1 回声室 Echo chamber

**机制**:焦点反应 → 校准扩散参数 → 改变群体观点 → 下个事件焦点又读到自己造成的状态,正反馈把观点人为推向极化/坍缩;或扩散动力学本身把方差越传越小,最终全人口同质。

**缓解**:
- 基线衰减项(§3.3 SQL 里的 `decay_to_baseline`):ambient 车道([runtime/event-lifecycle](./event-lifecycle.md))持续把观点拉回基线,是抗坍缩的物理阻尼。
- 有界信心(bounded-confidence)扩散:差异过大的观点不互相影响,防人为收敛([diffusion](./event-lifecycle.md))。
- **方差监控**:每个快照算各议题 opinion 方差,方差单调坍缩 → 报警。
- **反应同质监控**:统计 `event_reaction` 里 sentiment/action 的分布熵,焦点反应趋同(所有体说一样的话)是 LLM 层坍缩的信号——这正是 observer 看不见、必须靠内容统计抓的退化(§7.3)。
- 留出回测里专门挑"极化型"历史事件,看模型是否过度极化。

### 8.2 参数过拟合 Parameter overfitting

**机制**:扩散参数比"已知民调结果的历史事件"还多,模型记住了训练事件、对新事件外推垃圾。

**缓解**:
- **参数极少**(3–4 个,§3.4),且每个有社会学含义,不堆自由度。
- **留出法是硬门**:train/test 切分历史事件,验证门只认**样本外** RMSE(§2 的 P1 门),训练误差不作数。
- 事件太少时做留一交叉验证;参数给区间先验(§3.4)而非点值,等价于正则化。
- 在 [data-model](./data-model.md) 的 `snapshot` 表里版本化每次拟合的 θ + 对应训练集,使"这个数是用哪些事件拟出来的"可审计、可推翻。

### 8.3 样本偏倚 Sample bias

**机制**:三种叠加——(a) 抽样设计漏掉稀有分层;(b) 焦点边际分布偏离人口真实边际;(c) **LLM 基座模型自带人口/政治先验**(它对"45 岁工人会怎么想"有自己的刻板印象),这层偏倚是**最深、部分不可消除**的。

**缓解**:
- (a)(b):分层抽样保证每层有代表(§4.1 红线①)、稀有层过采样、后分层 raking 拉回普查边际(§4.3)。
- (c):人设 prompt 锚定具体经历(`with_prompt_slots` 进 system prompt)、用历史民调**校准**而非盲信模型直觉;在多个基座模型上跑同一回测看结论是否稳健(模型间分歧本身是误差棒的一部分)。
- **绝不宣称"无偏"**:报告固定声明"估计受抽样设计与基座模型先验影响,已用历史民调校准但不能消除"。这是 §1 把保真度拆成 A/B 的直接后果——B 不可证伪,就不假装它被解决了。

### 8.4 其它退化(简列)

- **结构化输出越界**:`generate_object` 非 provider 原生(§5),schema 子集校验可能放过 `$ref` 等——nestify 二次校验 `opinion_delta` 范围。
- **回放漂移**:不用 record/replay(§3.2)时,LLM 随机性让"同一回测两次不同结果",误判成参数效应——回归测试必须固定 replay 客户端。
- **快照腐烂**:历史复利([event-lifecycle](./event-lifecycle.md) 步骤⑧)意味着早期偏差会沿快照链累积;定期用历史事件重新对账整条快照链,而非只看最近一步。

---

## 9. 本章不解决的(诚实清单)

- **焦点单体保真度无法证伪**(§1.B):没有 per-persona 真实标签,我们只能验聚合、不能验个体。任何"看某个具体人怎么想"([Spotlight 层](./agent-model.md))都是**示意性**的,不带统计保证。
- **结构不确定性不可量化**(§5):混合矩阵替代真实社会图、基座模型偏差,这些误差进不了误差棒,只能声明。
- **历史事件稀缺是硬天花板**:回测能用的"已知结果"事件就那么几十个,参数与置信度上限被它锁死,加再多算力也不增加可验证性。
- **observer 是 P3 且仅 Linux+root**(§7.3):早期开发阶段没有内核 ground truth,验证依赖应用层自报,可信度更低——这一点要在早期报告里明说。

工程把这些做成**可被看见、可被推翻**的;证明社会预测对不对,是科研工作,风洞不替你完成它。
