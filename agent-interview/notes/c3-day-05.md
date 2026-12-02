# Day 5 · 工具设计（第三轮：副作用工具的安全外壳——超时、幂等键与风险分级）（2026-12-02）

## 今日 AI 动态（2026-12-02）

### 趋势观察

本期官方发布集中在「落地」而不是新模型：OpenAI 把安全专用模型和托管 Agent 搬上 AWS，Google 把 Gemini 放进 Android Auto 和端侧反诈，Qoder 推出云端常驻助手和分阶段流水线。Agent 正从对话框走向「长期在线、能跨设备派活」的形态。推测：车载和手机系统级 Agent 的竞争会在 2027 年明显加速。

### 今日要点

- OpenAI 与 AWS 扩大合作：GPT-6 Cyber 等安全模型上架 Amazon Bedrock，Bedrock Managed Agents for OpenAI 进入公测。
- Google 12 月 Android 更新：Gemini 登陆 Android Auto，开车时可语音总结邮件、改日程。
- Google 上线由端侧 Gemini Nano 驱动的新版 Call Screen，过滤诈骗来电。
- Google DeepMind 开放细胞响应预测模型 CellGemma（基于 Gemma 4）。
- Qoder 0.6.1 发布云端助手 QBot 和多阶段编排 Forge（Beta）。

### 分公司动态

#### 1. OpenAI

**[OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026/)**（2026-12-01）

- 符合条件的 AWS 客户可在 Amazon Bedrock 上通过 Daybreak Red 使用 GPT-6 Cyber、通过 Daybreak Blue 使用 GPT-6 Sol 和 GPT-6 Luna，GPT-6.2 Cyber 即将上线。
- OpenAI 出资最多 2500 万美元 AWS 额度，面向关键服务行业客户，每家 5 万美元。
- Bedrock Managed Agents for OpenAI 公测，用于在长任务中保持上下文；ChatGPT Enterprise 上架 AWS Marketplace。
- **为什么重要**：OpenAI 的模型和托管 Agent 进入 AWS 企业渠道，企业选型不再被单一云锁定。

#### 2. Google / Google DeepMind

**[December Android Drop](https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/)**（2026-12-01）

- Gemini 上线 Android Auto，开车时可语音总结邮件、修改日程；新增面向家长的 Ask Family Link（美国英文先行）；Gboard 可把美国手语转成文字。
- **为什么重要**：这正是车载 Agent 的真实形态——语音入口 + 调用邮件、日历等工具，和本课的场景完全对应。

**[New advanced security and scam protection features for Android](https://blog.google/security/new-android-security-features-dec-2026/)**（2026-12-01）

- Pixel 11 及更新机型在美国上线端侧 Gemini Nano 驱动的新版 Call Screen，能追问来电者、过滤诈骗并实时转写；Messages 诈骗检测扩展到印度和日本。
- **为什么重要**：端侧小模型在隐私敏感场景（通话）落地，是「端侧 Agent」的一个可参考样板。

**[CellGemma: Predicting cell responses](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma)**（页面未显示日期，媒体报道为 2026-12-01）

- 基于 Gemma 4 E4B 架构、用 5.64 亿个细胞状态训练的开放模型，预测细胞对药物、CRISPR 编辑等的反应，单张工作站 GPU 可运行，Apache 2.0 许可。
- **为什么重要**：开放小模型进入药物筛选，可在湿实验前大幅缩小候选范围。

#### 3. 阿里巴巴 / Qoder

**[Qoder 0.6.1 更新日志](https://changelog.qoder.com/app)**（2026-12-01）

- 新增 QBot：运行在云端电脑上的常驻助手，可主动跟进，也可把任务派给你授权的本地设备。
- 新增 Forge（Beta）：把开发、测试、代码评审拆成阶段，每阶段可选不同模型，逐阶段按验收标准确认。
- **为什么重要**：「云端常驻 + 授权本地设备执行」意味着工具权限边界变得更关键——正是今天的主题。

### 动态来源

- https://openai.com/index/openai-aws-reinvent-2026/
- https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/
- https://blog.google/security/new-android-security-features-dec-2026/
- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma
- https://changelog.qoder.com/app

---

## 读前三问

1. 下单工具调用超时了，模型想重试。你怎么保证不重复下单？幂等键该由谁生成？
2. MCP 的 `readOnlyHint` / `destructiveHint` 这些标注，能直接用来决定「不弹确认就执行」吗？
3. 一个车机 Agent 同时有「读短信」「打开网页」「发消息」三类工具，为什么单看每个工具都安全，组合起来却危险？

## 从一个场景开始

司机说：「帮我约 18:30 A 站的充电桩。」

Agent 调用 `book_charger`，充电平台其实已经下单成功，但回包在 4G 弱网里丢了，代码收到 `TimeoutError`。

第一版代码把它当「失败」回给模型。模型很尽责：「预约失败，我再试一次」——于是又下了一单。司机到站发现被扣了两次占位费。

还有一次，司机随口说「把记录清一下」，模型调用了 `clear_trips`，一年的行程记录没了，没有任何确认。

前两轮讲了工具描述、粒度、返回详略和错误分层。这一轮只盯一件事：**有副作用的工具，怎么包一层安全外壳**——超时怎么算、重试怎么防重、哪些操作必须人来点头。

## 一句话总结

工具调用的结果有三种：成功、失败、未知。写操作要由代码生成幂等键防重复执行；风险等级可以参考工具标注，但放行与确认必须由你的代码强制，而不是模型或工具自报。

## 先跑起来

```python
# tool_gateway.py —— 有副作用工具的安全外壳：风险分级 + 人工确认 + 幂等键防重复执行（离线可跑）
import hashlib, json

CALLS = {"order": 0}
def find_charger(a): return "A 站 12km，空闲 2 桩"
def book_charger(a):
    CALLS["order"] += 1                                  # 真实副作用：下单一次就计一次
    if CALLS["order"] == 1: raise TimeoutError("网关超时")  # 订单其实已下，只是回包丢了
    return f"已预约 {a['station']} {a['time']}"
def clear_trips(a): return "已清空全部行程记录"
def reconcile(key, a): return f"已预约 {a['station']} {a['time']}（对账确认）"  # 模拟：按 key 向下游查单
# 标注沿用 MCP 的四个 hint；没写的按最坏情况处理
TOOLS = {"find_charger": (find_charger, {"readOnlyHint": True}),
         "book_charger": (book_charger, {"destructiveHint": False, "idempotentHint": False}),
         "clear_trips":  (clear_trips,  {"destructiveHint": True})}
LEDGER = {}  # 幂等账本：key -> 结果（生产中放 Redis / 数据库）

def call(session, name, args, confirm):
    fn, hint = TOOLS[name]
    if hint.get("readOnlyHint"): return fn(args)          # 只读：直接执行
    if hint.get("destructiveHint", True) and not confirm(name, args):
        return {"is_error": True, "content": "用户拒绝执行，请告知用户并不要重试"}
    raw = json.dumps([session, name, args], sort_keys=True, ensure_ascii=False)
    key = hashlib.sha256(raw.encode()).hexdigest()[:8]  # 幂等键由代码生成，不让模型填
    if LEDGER.get(key) == "PENDING": LEDGER[key] = reconcile(key, args)  # 上次超时：先对账，不重做
    if key in LEDGER: return f"[去重 {key}] " + LEDGER[key]
    try: LEDGER[key] = fn(args); return LEDGER[key]
    except TimeoutError:                                  # 超时 ≠ 失败：结果未知
        LEDGER[key] = "PENDING"
        return {"is_error": True, "content": "结果未知（可能已下单），可原样重试，勿换时间重下"}

ask = lambda name, args: (print(f"  [车机弹窗] 确认执行 {name}? -> 否"), False)[1]
for name, args in [("find_charger", {}),
                   ("book_charger", {"station": "A站", "time": "18:30"}),
                   ("book_charger", {"time": "18:30", "station": "A站"}),  # 模型重试，参数顺序不同
                   ("clear_trips", {})]:
    print(name, "->", call("s1", name, args, ask))
print("实际下单次数:", CALLS["order"])
```

运行：`python tool_gateway.py`（只用标准库，不调用 API；工具调用序列是手写的，模拟模型的行为）

真实输出（2026-12-02，Python 3.13）：

```text
find_charger -> A 站 12km，空闲 2 桩
book_charger -> {'is_error': True, 'content': '结果未知（可能已下单），可原样重试，勿换时间重下'}
book_charger -> [去重 42d18db4] 已预约 A站 18:30（对账确认）
  [车机弹窗] 确认执行 clear_trips? -> 否
clear_trips -> {'is_error': True, 'content': '用户拒绝执行，请告知用户并不要重试'}
实际下单次数: 1
```

该看的地方：

- 第一次下单超时，回给模型的是「结果未知」，不是「失败」；模型重试时参数顺序变了，但键一样（`42d18db4`），网关去对账而不是再下一单——**实际下单次数是 1**。
- `clear_trips` 被标为破坏性操作，必须经过车机弹窗确认；用户拒绝后回 `is_error`，并告诉模型不要重试。
- 只读的 `find_charger` 直接执行，不打扰司机。

## 核心概念

### 1. 结果有三种：成功、失败、未知

- **是什么**：超时、断连、进程崩溃时，你只知道「没收到回包」，不知道对方做没做。这是第三种状态：**未知**。
- **没有它会怎样**：把未知当失败回给模型，模型会理所当然地重试，非幂等操作就会重复执行（重复下单、重复转账、重复发消息）。
- **对应你熟悉的**：OkHttp 对 POST 默认不做静默重试，原因相同——POST 不是幂等的，重发可能产生两份数据。

回给模型的文字要说清楚「可能已执行」以及下一步该做什么（原样重试会被去重 / 先查询状态），而不是笼统的「失败」。

### 2. 幂等键由代码生成，不交给模型

- **是什么**：幂等键是「同一个业务意图」的唯一标识，下游收到重复的键就返回第一次的结果，不再执行。示例用「会话 + 工具名 + 规范化后的参数」做哈希。
- **没有它会怎样**：如果让模型在参数里填 `request_id`，它每次重试可能编一个新的，等于没防；用 `tool_use_id` 也不行，模型重新发起的调用会有新 id。
- **对应你熟悉的**：WorkManager 的 `enqueueUniqueWork` 用唯一名称防重复入队——名称是你定的，不是任务自己报的。

注意参数要规范化（示例用 `sort_keys=True`），否则 `{"a":1,"b":2}` 和 `{"b":2,"a":1}` 会算出不同的键。键也要有作用域和过期时间：同一个人明天再约同一时段是新意图。

### 3. 工具标注是「风险词汇」，不是安全保证

- **是什么**：MCP 给工具定义了四个可选标注：`readOnlyHint`（只读）、`destructiveHint`（破坏性）、`idempotentHint`（可安全重复）、`openWorldHint`（会接触外部世界）。没写的按最坏情况处理：可写、破坏性、不幂等、对外开放。
- **没有它会怎样**：客户端没法统一给工具分级，只能逐个硬编码。
- **但要注意**：MCP 官方说这些标注只是提示，来自不可信 server 时**必须当作不可信**——一个 server 完全可以声称只读、实际却删文件。

所以正确用法是：标注决定 UI 和默认策略（破坏性操作弹确认），真正的放行规则写在你自己的代码或策略引擎里。示例里 `TOOLS` 是车机自己维护的表，不是读取外部 server 自报的标注。

### 4. 人工确认放在执行之前，由框架强制中断

- **是什么**：对破坏性或不可逆的操作，在执行前暂停，让人批准、修改参数或拒绝。LangChain 的 `HumanInTheLoopMiddleware` 用 `interrupt_on` 按工具名配置，需要 checkpointer 保存暂停时的状态，之后用 `Command(resume=...)` 继续。
- **没有它会怎样**：只在提示词里写「删除前先问用户」，模型可能照做，也可能被一段注入的文本说服跳过。
- **对应你熟悉的**：Android 运行时权限——危险权限必须弹系统对话框，App 自己说「我很安全」没用。

拒绝时要回一个结果给模型，说明「用户拒绝、不要重试」，否则它可能换个参数再来一次。

### 5. 风险是会话级的：致命三件套

- **是什么**：一个会话里同时具备「能读私密数据」「会接触不可信内容」「能对外发送」三种能力时，攻击者只要控制一段内容（比如一条短信、一个网页），就可能让模型把私密数据发出去。
- **没有它会怎样**：逐个工具审查都通过，组合在一起却能泄露数据。
- **对应你熟悉的**：单个权限都合理，但「读通讯录 + 联网」放在同一个不可信 SDK 里就是隐私风险。

应对：读过不可信内容之后，收紧对外发送类工具（强制确认或直接禁用）。

## 高频面试题

**Q1：工具调用超时了，Agent 应该怎么处理？**

- 区分失败和未知：超时是未知，回给模型时要写明「可能已执行」。
- 写操作带幂等键，重试时下游按键去重；或先查询状态再决定。
- 只读操作可以直接重试，写操作的重试由网关控制次数。

**Q2（追问）：幂等键为什么不能让模型生成？用 `tool_use_id` 行不行？**

- 模型每次重试可能编出新的键，防重失效。
- `tool_use_id` 每次调用都是新的，重新发起的调用 id 不同。
- 应由代码基于会话和规范化后的业务参数生成，并设作用域和过期时间。

**Q3（场景题）：车机 Agent 接入了第三方 MCP server，它的工具都标了 `readOnlyHint: true`，你会免确认放行吗？**

- 不会直接信任：规范要求来自不可信 server 的标注按不可信处理。
- 按自己的白名单分级：自研或审核过的 server 才采信标注。
- 对未审核的 server，即使标只读，也限制在沙箱内，对外发送类操作强制确认。

**Q4（追问）：用户拒绝了一个破坏性操作，接下来该怎么做？**

- 必须给该调用回一个结果（`is_error`），说明是用户拒绝。
- 结果里明确告诉模型「不要重试、告知用户」，防止它换参数再来。
- 拒绝和原因写入日志，用于评估这个工具是否该调整描述或默认策略。

## 常见误区

1. **「超时就是失败，重试一次就好」**：对非幂等写操作，超时可能已经执行成功，盲目重试会重复执行。
2. **「工具标了只读，就可以免确认」**：标注只是提示，来自不可信 server 时必须按不可信处理，安全规则要放在自己的代码里。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：带风险分级和幂等键的工具网关**（取自 `tool_gateway.py` 的 `call`）

```python
# 定义网关函数：会话、工具名、参数，外加一个确认回调
def call(session, name, args, confirm):
    # 从登记表里取出工具函数和它的风险标注
    fn, hint = TOOLS[name]
    # 只读工具不打扰用户，直接执行并返回
    if hint.get("readOnlyHint"): return fn(args)
    # 没写 destructiveHint 按破坏性处理；用户不同意就不执行
    if hint.get("destructiveHint", True) and not confirm(name, args):
        # 回一个错误结果，并明确告诉模型不要重试
        return {"is_error": True, "content": "用户拒绝执行，请告知用户并不要重试"}
    # 把会话、工具名、参数按键排序后序列化，保证参数顺序不同也一致
    raw = json.dumps([session, name, args], sort_keys=True, ensure_ascii=False)
    # 对序列化结果做哈希，取前 8 位作为幂等键
    key = hashlib.sha256(raw.encode()).hexdigest()[:8]
    # 上次这个键超时了：先向下游对账，而不是重新执行
    if LEDGER.get(key) == "PENDING": LEDGER[key] = reconcile(key, args)
    # 账本里已有结果：直接返回，标明是去重
    if key in LEDGER: return f"[去重 {key}] " + LEDGER[key]
    # 第一次执行：结果记进账本再返回
    try: LEDGER[key] = fn(args); return LEDGER[key]
    # 超时不算失败，而是结果未知
    except TimeoutError:
        # 在账本里标记为待对账
        LEDGER[key] = "PENDING"
        # 告诉模型可能已执行，只允许原样重试
        return {"is_error": True, "content": "结果未知（可能已下单），可原样重试，勿换时间重下"}
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `hint.get("destructiveHint", True)` 的默认值是 `True`（没标注按破坏性处理），写成 `False` 就把未标注的工具全放行了。
- `json.dumps` 必须带 `sort_keys=True`，否则参数顺序不同会生成不同的键，去重失效。
- 对账那一行要放在 `if key in LEDGER` **之前**，否则会直接返回字符串 `"PENDING"`。

**昨日复习**：「读并行、写串行的执行与回填」（Day 4 的 `run_turn`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `tool_gateway.py` 的基础上：

1. 把 `ask` 改成返回 `True`，确认 `clear_trips` 能执行；再改回来。
2. 给 `LEDGER` 加过期时间：存 `(结果, 时间戳)`，超过 10 分钟的键视为新请求。用 `time.time()` 手动改时间戳验证。
3. 加一个 `send_message` 工具，标注 `openWorldHint: True`；再加一个会话级标记 `tainted`：一旦调用过 `read_sms`（读不可信内容），之后所有 `openWorldHint` 工具都必须确认。

## 读后自测

1. 下单工具调用超时了，模型想重试。你怎么保证不重复下单？幂等键该由谁生成？——见「核心概念 1、2」
2. MCP 的 `readOnlyHint` / `destructiveHint` 这些标注，能直接用来决定「不弹确认就执行」吗？——见「核心概念 3」
3. 一个车机 Agent 同时有「读短信」「打开网页」「发消息」三类工具，为什么单看每个工具都安全，组合起来却危险？——见「核心概念 5」

## AI 历史知识点：BERT 双向预训练（2018，Google AI Language）

**是什么**：BERT（Bidirectional Encoder Representations from Transformers）是一种语言表示预训练方法。它把一句话里的部分词遮住，让模型同时利用左右两边的上下文去猜被遮住的词（掩码语言模型），再加上「判断下一句是否真的接在后面」的任务。预训练好的模型只需在具体任务上微调。

**何时由谁提出**：Google AI Language 团队的 Jacob Devlin、Ming-Wei Chang 等人，论文 2018 年 10 月发布在 arXiv；同年 11 月 2 日 Google 开源了 TensorFlow 代码和预训练模型。

**为什么重要**：它在 11 项 NLP 任务上刷新纪录，SQuAD v1.1 问答 F1 达到 93.2%，超过此前最好成绩（91.6%）和人类水平（91.2%）。更关键的是确立了「先大规模预训练、再按任务微调」的范式，一块 Cloud TPU 约 30 分钟就能训练出当时最好的问答系统。

**和今天的趋势有什么联系**：今天的生成式大模型走的是 GPT 式的单向路线，但 BERT 式的双向编码器并没有消失——RAG 里的 embedding 模型和重排模型大多是它的后代。本期 CellGemma 把开放基础模型用到细胞预测上，延续的也是「通用预训练 + 下游适配」这条思路。

来源：[Open Sourcing BERT（Google Research Blog，2018-11-02）](https://research.google/blog/open-sourcing-bert-state-of-the-art-pre-training-for-natural-language-processing/)；论文 [arXiv:1810.04805](https://arxiv.org/abs/1810.04805)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| MCP 工具标注 | `readOnlyHint`（默认 `false`）、`destructiveHint`（默认 `true`）、`idempotentHint`（默认 `false`）、`openWorldHint`（默认 `true`） |
| 标注的信任规则 | 全部是提示；来自不可信 server 的必须按不可信处理；不能替代沙箱、网络控制等确定性措施 |
| 官方建议的客户端行为 | `destructiveHint: true` → 执行前确认；只对可信 server 的 `readOnlyHint: true` 跳过确认；open-world 工具的输出当作不可信内容检查 |
| 给 server 作者的建议 | 只读工具设 `readOnlyHint: true`；追加型操作设 `destructiveHint: false`；封闭域工具设 `openWorldHint: false` |
| 致命三件套 | 私密数据访问 + 不可信内容 + 对外通信，三者同处一个会话即有泄露风险；风险是会话属性，不是单个 server 的属性 |
| LangChain HITL | `from langchain.agents.middleware import HumanInTheLoopMiddleware`；`interrupt_on={"工具名": True / False / {"allowed_decisions": [...]}}`；决策类型 `approve` / `edit` / `reject` / `respond` |
| HITL 运行要点 | 必须配 checkpointer（测试 `InMemorySaver`，生产用持久化的如 `AsyncPostgresSaver`）；config 里带 `thread_id`；恢复用 `Command(resume={"decisions": [{"type": "approve"}]})`，批量模式下决策顺序与中断列出的动作一致 |
| HITL 决策格式 | edit：`{"type": "edit", "edited_action": {"name": ..., "args": {...}}}`；reject：`{"type": "reject", "message": "原因"}`；`respond` 只用于「询问用户」类工具，不要用来拒绝有副作用的操作 |
| HITL 逐个中断 | `interrupt_mode="per_call"`（需 `langchain>=1.4.6`），恢复时按 interrupt id 传字典 |
| 工具定义最佳实践（Claude 文档） | 描述至少 3–4 句；相关操作合并成一个带 `action` 参数的工具；名称加服务前缀（如 `github_list_prs`）；只返回高信号字段，用稳定的语义化标识 |
| 工具设计（Anthropic 工程博客） | 按服务/资源做命名空间；参数名要无歧义（`user_id` 而非 `user`）；返回内容支持分页、过滤、截断，截断时告诉 Agent 如何缩小范围；错误信息可行动 |
| 幂等键实践 | 键 = 作用域（用户/会话）+ 工具 + 规范化参数；设过期时间；超时状态记为「待对账」，重试时先查下游再决定 |

### 来源说明

- 幂等键、超时三态、对账属于通用后端工程实践，Claude 与 LangChain 官方文档没有专门章节，本文按通用做法讲解（非 LangChain/Claude 来源，未引用具体页面）。
- MCP 规范的 schema 页过长，标注字段与默认值取自 MCP 官方博客《Tool Annotations as Risk Vocabulary》。Claude Agent SDK 权限页（code.claude.com）本次未能打开。
- 今日动态中 CellGemma 页面未显示日期，日期按媒体报道；Anthropic、Meta、智谱、DeepSeek、Qwen 在时间范围内未找到官方新发布。

### 延伸学习

- Claude Academy《Introduction to Model Context Protocol》《MCP Advanced Topics》：工具定义与 server 设计部分（academy.claude.com）。
- LangChain 文档 Human-in-the-loop 一节，可直接把本篇的 `ask` 换成 `HumanInTheLoopMiddleware`。

### 参考资料

- [Tool Annotations as Risk Vocabulary: What Hints Can and Can't Do - MCP Blog](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)
- [Human-in-the-loop - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)
- [Writing effective tools for AI agents - Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Define tools - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
