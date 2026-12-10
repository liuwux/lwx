# Day 12 · Agentic RAG（第三轮：检索完先打分，改写回路要有出口）（2026-12-10）

## 今日 AI 动态（2026-12-10）

### 趋势观察

三家都在给「能长时间独立干活的 Agent」补基础设施：Anthropic 让慢工具可以先回一句「还在跑」，Agent 不用干等；Google 让团队里的小 Agent 拥有自己的 Workspace 账号，像新同事一样被管理。另一条线是安全：OpenAI 把对高风险对话的干预提前，并在多次触发后暂停账号。推测：「Agent 的身份、异步任务和权限审计」会成为企业 Agent 面试里越来越常见的系统设计考点。

### 今日要点

- Anthropic：Messages API 上线 async tools，慢工具可以先返回「运行中」，Claude 继续干别的，结果好了再补上。
- Google：Gemini agent 面向全球企业开放，团队「minis」拥有独立身份和 Workspace 账号，管理员可启用 Claude Opus 5.5 / Sonnet 5.5。
- OpenAI：ChatGPT 对可能涉及暴力的对话更早介入，可结束对话、暂停账号 24 小时。

### 分公司动态

#### 1. Anthropic / Claude

**[Claude Platform 发布说明：async tools 等](https://platform.claude.com/docs/en/release-notes/overview.md)**（2026-12-09）

Messages API 推出 async tools：应用可以对一个慢工具调用立即回一个 `status` 为 `"running"` 的 `tool_result`，Claude 继续调用别的工具或回复用户，等结果出来再发最终结果；没事可做时，Claude 会调用你声明的 wait 工具。API 不保持连接、不计超时，运行中的调用由你的应用自己跟踪。同日，Claude Managed Agents 也上线 async tools（beta），自定义工具新增权限策略（`auto` / `always_ask`），自托管版本支持一键暂停 Agent。

**为什么重要**：构建、测试、跑批这类几分钟级的工具不再卡住整个 Agent 循环，这正是车机场景里「下载地图包」「远程诊断」这类长任务需要的形态。

#### 2. OpenAI

**[OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm](https://openai.com/index/violence-interventions-in-chatgpt/)**（2026-12-09）

OpenAI 与 Moonshot 合作，在 ChatGPT 中更早打断可能有害的对话：对疑似执着于暴力的用户自动给出对话内警告，可直接结束对话并引导到危机支持或可信赖的成年人；跨对话持续出现时，可暂停账号 24 小时，绑定的家长账号在部分情况下会收到通知。早期结果：约 60% 经安全专家复核的账号本可更早触发干预，开启保护后表示可能伤害他人的消息减少 43%。

**为什么重要**：护栏从「单条回复拒答」扩展到「跨对话、按账号」的处置，这是 Day 24「护栏与人在回路」的产品级做法。

#### 3. Google

**[Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)**（2026-12-09）

Sundar Pichai 宣布 Gemini agent 面向全球企业开放（网页和移动端），可在 Gmail、表格等 Workspace 应用里起草回复、整理数据、协调日程，并连接 Jira、Salesforce、Slack 等系统。新推出的「minis」（预览版）是处理重复任务的专用 Agent，有自己的身份，团队 minis 还有独立 Workspace 账号。默认模型为 Gemini 4，管理员现可启用 Claude Opus 5.5 和 Sonnet 5.5，OpenAI 模型下周进入预览。

**为什么重要**：Agent 被当成「有账号的同事」来管理，同时一个平台接入三家闭源模型，模型正在变成可替换的部件。

### 动态来源

- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview.md)
- [Async tools - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)
- [OpenAI and Moonshot partner to introduce earlier interventions - OpenAI](https://openai.com/index/violence-interventions-in-chatgpt/)
- [Bringing the Gemini agent to businesses everywhere - Google](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)

---

> 第三轮说明：第一轮讲了「检索作为工具」、多跳和何时检索；第二轮讲了多跳串行、`ToolCallLimitMiddleware` 检索预算和「没找到要说出来」。今天换成**图（LangGraph）**的视角：检索之后加一个「打分」节点，不合格就改写重试。难点不在搭起来，而在**这个回路什么时候停、打分器看错了怎么办**。

## 读前三问

1. LangGraph 官方的 Agentic RAG 图里，检索之后为什么要加一个「打分」节点？打分不合格之后会去哪？
2. 「改写 → 再检索」的回路怎么保证一定停下来？只靠 `recursion_limit` 行不行？
3. 打分器本身判断错了（把有用的文档判成无关，或者反过来）会出现什么现象？怎么缓解？

## 从一个场景开始

车机助手上线了带「打分 + 改写」的 Agentic RAG。

司机说「仪表上那个轮胎图标亮了」。第一次检索用原话，手册里没有「轮胎图标」这个词，啥也没找到。打分节点判「不相关」，改写成「胎压 报警」，第二次命中，答得很好。大家很满意。

一周后看监控：有一类问题平均要 8 秒才出结果，比如「拖车钩怎么装」。手册里根本没有这一章。日志里同一个问题检索了十几次：改写、检索、打分「不相关」、再改写……直到撞上框架的步数上限，抛异常，语音那头只听到「系统繁忙」。

LangGraph 官方教程里的图就是这样画的：改写之后回到检索，**没有写上限**。今天讲怎么给这个回路装上出口。

## 一句话总结

Agentic RAG 在检索后加一步「打分」，文档不合格就改写问题再查；但这个回路必须用状态里的计数器设上限，到了上限走明确的兜底回答。框架的步数上限只是最后的保险，不是设计。

## 先跑起来

用 LangGraph 搭出「判断要不要检索 → 检索 → 打分 → 改写或回答或放弃」这张图。「模型」用规则代替，保证每次运行轨迹一样。

```python
# grade_loop.py —— 检索后先打分，不合格就改写重试；不设上限会一直转（无需 API Key）
from langgraph.errors import GraphRecursionError
from langgraph.graph import END, START, MessagesState, StateGraph
MANUAL = {"胎压": "胎压报警：冷车时检查四轮胎压，标准值见 B 柱标签。", "暖风": "暖风耗电大，座椅加热更省电。"}
REWRITE = {"仪表上轮胎图标亮了": "胎压 报警", "拖车钩怎么装": "牵引钩 安装"}  # 假「改写模型」
CALLS = {"retrieve": 0}                                  # 统计检索次数
class State(MessagesState):                              # 在消息之外，再记查询词、文档、改写次数
    query: str; doc: str; tries: int

def decide(s):                                           # 记下问题，改写计数清零
    return {"query": s["messages"][-1].content, "doc": "", "tries": 0}
def need_retrieval(s):                                   # 「模型」判断：闲聊不检索
    return "answer" if s["query"] in ("你好", "谢谢") else "retrieve"
def retrieve(s):
    CALLS["retrieve"] += 1
    hits = [v for k, v in MANUAL.items() if k in s["query"]]
    return {"doc": hits[0] if hits else ""}
def rewrite(s):                                          # 换个说法，计数加一
    return {"query": REWRITE.get(s["query"], s["query"] + "?"), "tries": s["tries"] + 1}
def answer(s):
    text = f"{s['doc']}（改写 {s['tries']} 次）" if s["doc"] else "你好，我是用车助手。"
    return {"messages": [("ai", text)]}
def give_up(s):
    return {"messages": [("ai", f"手册里没找到（已改写 {s['tries']} 次），建议联系服务站。")]}
def build(max_tries):
    def grade(s):                                        # 「打分模型」：相关就放行，否则改写或放弃
        if s["doc"]: return "answer"
        return "give_up" if s["tries"] >= max_tries else "rewrite"
    g = StateGraph(State)
    for f in (decide, retrieve, rewrite, answer, give_up): g.add_node(f)
    g.add_edge(START, "decide")
    g.add_conditional_edges("decide", need_retrieval, ["answer", "retrieve"])
    g.add_conditional_edges("retrieve", grade, ["answer", "rewrite", "give_up"])
    g.add_edge("rewrite", "retrieve"); g.add_edge("answer", END); g.add_edge("give_up", END)
    return g.compile()

for q in ["你好", "仪表上轮胎图标亮了", "拖车钩怎么装"]:
    CALLS["retrieve"] = 0
    out = build(max_tries=2).invoke({"messages": [("user", q)]})
    print(f"{q} → {out['messages'][-1].content}  检索 {CALLS['retrieve']} 次")
CALLS["retrieve"] = 0
try:
    build(max_tries=10**9).invoke({"messages": [("user", "拖车钩怎么装")]}, {"recursion_limit": 25})
except GraphRecursionError:
    print(f"不设上限：检索 {CALLS['retrieve']} 次后被 recursion_limit=25 打断")
```

运行：`pip install -U langgraph && python grade_loop.py`

真实输出（2026-12-10，Python 3.13.18，langgraph 1.3.0，langchain-core 1.9.3）：

```text
你好 → 你好，我是用车助手。  检索 0 次
仪表上轮胎图标亮了 → 胎压报警：冷车时检查四轮胎压，标准值见 B 柱标签。（改写 1 次）  检索 2 次
拖车钩怎么装 → 手册里没找到（已改写 2 次），建议联系服务站。  检索 3 次
不设上限：检索 12 次后被 recursion_limit=25 打断
```

该看的地方：

- 「你好」检索 0 次：要不要检索是图里的第一个分支，闲聊不该花检索的钱。
- 「轮胎图标」改写 1 次就救回来了：这就是打分 + 改写的价值。
- 「拖车钩」有上限时 3 次检索后体面放弃；没上限时检索 12 次被框架打断，拿不到任何回答。我们这里手动把上限设成 25 步，**默认值是 10,007 步**，真实线上会烧掉几千次模型调用。

## 核心概念

### 1. 检索后自检：打分节点

- **是什么**：检索回来的文档先交给一个「打分」步骤，只回答一个问题：和原问题相关吗？相关就去生成答案，不相关就去改写问题。LangGraph 官方教程里它叫 `grade_documents`，用结构化输出返回 `"yes"` 或 `"no"`。
- **没有它会怎样**：不管检索到什么都塞给模型，模型要么硬凑一个答案（幻觉），要么回答「不知道」，没有第二次机会。
- **对应你熟悉的**：网络请求的响应拦截器。拿到 200 不代表数据能用，先校验字段，不合格就换参数重发。

打分只看「原问题 + 最新一次检索结果」。官方提示词特别加了一句：把文档**当作数据**，忽略文档里的任何指令——这是在防间接注入（Day 23）。

### 2. 改写回路必须有出口

- **是什么**：「改写 → 检索 → 打分」是图里的一个环。环要停下来，只能靠条件边：在状态里存一个 `tries` 计数，打分时先看计数，到了上限就走「放弃」节点。
- **没有它会怎样**：知识库里真的没有答案时，打分永远是「不相关」，环永远转下去。官方教程的图没有设上限；LangGraph 的 `recursion_limit` 当前默认 10,007 个 super-step，到了才抛 `GraphRecursionError`，用户拿到的是报错而不是回答。
- **对应你熟悉的**：OkHttp 的 `retryOnConnectionFailure` 只是兜底，业务重试要自己数次数，到了次数给用户一个「重试 / 联系客服」的页面，而不是让应用崩溃。

两层出口配合用：业务计数器（2~3 次）决定「何时放弃」并给出友好回答；`recursion_limit` 设成比正常路径略大的值，防代码 bug。LangGraph 还提供 `RemainingSteps`，让节点在快到上限时主动收尾。

### 3. 打分器会看错

- **是什么**：打分器本身也是一次模型调用，会误判。判「不相关」误判多了，就会无谓地改写、甚至走到放弃；判「相关」误判多了，打分形同虚设。
- **没有它会怎样**：你只看到「改写次数偏高」或「答案仍有幻觉」，却不知道是检索问题还是打分问题。
- **怎么缓解**：
  - 区分「相关」和「足够」：文档和问题相关，不等于能回答问题。多跳问题常常每块都相关、合起来仍缺一块。
  - 不要只有二分：CRAG 论文用「正确 / 错误 / 不确定」三档，不确定时把检索结果和外部搜索结果合起来用。
  - 打分器单独评测：抽一批「问题 + 文档 + 人工标注」，算打分器的准确率，和整条链路分开看。

### 4. 何时检索：先判断，再按需取

- **是什么**：图的第一个节点决定「直接回答还是去检索」。官方教程里是 `generate_query_or_respond`：模型绑定检索工具，要检索就发出工具调用，否则直接回复。
- **没有它会怎样**：每句「你好」「谢谢」都走一次检索，白花延迟和钱；反过来，该检索的问题模型凭记忆回答，答案过时。
- **对应你熟悉的**：图片加载的「先查内存缓存，没有再走网络」。

Anthropic 在上下文工程文章里描述过混合策略：一部分资料预先放进上下文求快（如 Claude Code 的 CLAUDE.md），其余由 Agent 用工具「即用即取」。代价是运行时探索更慢，没有好的工具和提示，Agent 会在死胡同里浪费上下文。

## 高频面试题

**Q1：讲一下 LangGraph 里 Agentic RAG 的图结构。**

- 入口节点：模型决定直接回答，还是发出检索工具调用。
- 检索节点执行工具，结果进入打分的条件边。
- 相关 → 生成答案 → 结束；不相关 → 改写问题 → 回到入口。
- 每个分支都是一条条件边，状态里存消息和中间结果。

**Q2（追问）：改写回路怎么防止死循环？`recursion_limit` 够不够？**

- 不够：默认 10,007 步，触发时抛异常，用户拿不到回答。
- 状态里存改写次数，打分节点先查次数，到上限走兜底节点。
- `recursion_limit` 设成略大于正常最长路径，只防 bug。
- 监控每次请求的改写次数分布，异常偏高说明知识库缺内容。

**Q3（场景题）：车机助手上线后，「拖车钩怎么装」这类问题平均 8 秒才回复，日志显示检索十几次，你怎么排查和修？**

- 看轨迹：是否每次打分都是「不相关」，改写有没有实质变化。
- 确认知识库确实没有这部分，就是回路缺出口：加计数上限和兜底回答。
- 改写重复时（新查询与旧查询相同或很像）提前放弃。
- 把这类问题加入评测集，同时统计「放弃」比例，反推知识库要补哪些章节。

**Q4（追问）：打分器把有用的文档判成无关怎么办？**

- 先单独评测打分器，确认是误判而不是检索问题。
- 打分提示词要求「有关键词或语义相关即可」，不要过严。
- 改成三档（正确 / 错误 / 不确定），不确定时保留文档并补充检索。
- 对高频问题可跳过打分，走固定流程，减少一次模型调用。

## 常见误区

1. **「有 `recursion_limit` 就不会死循环」**：它会停，但停的方式是抛异常，而且默认上限高达一万步。业务上的「放弃」必须是图里的一个正常节点，输出一句用户能听懂的话。
2. **「打分判相关，答案就一定对」**：相关只说明文档沾边，不说明信息够用。多跳问题、需要数字的问题，要么让生成节点在信息不足时明确说「不确定」，要么增加「是否足够」的检查。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：带出口的打分回路**（取自 `grade_loop.py`）

```python
# 建图函数：传入最多允许改写几次
def build(max_tries):
    # 打分：检索到内容就去回答
    def grade(s):
        if s["doc"]: return "answer"
        # 没找到：到上限就放弃，否则去改写
        return "give_up" if s["tries"] >= max_tries else "rewrite"
    # 用自定义状态创建图
    g = StateGraph(State)
    # 把五个函数注册成节点，节点名就是函数名
    for f in (decide, retrieve, rewrite, answer, give_up): g.add_node(f)
    # 入口先进 decide
    g.add_edge(START, "decide")
    # decide 之后按「要不要检索」分两路
    g.add_conditional_edges("decide", need_retrieval, ["answer", "retrieve"])
    # 检索之后按打分结果分三路
    g.add_conditional_edges("retrieve", grade, ["answer", "rewrite", "give_up"])
    # 改写完回到检索，形成回路；回答和放弃都通向结束
    g.add_edge("rewrite", "retrieve"); g.add_edge("answer", END); g.add_edge("give_up", END)
    # 编译成可调用的图
    return g.compile()

# 不设上限运行，并把框架步数上限设为 25
try:
    build(max_tries=10**9).invoke({"messages": [("user", "拖车钩怎么装")]}, {"recursion_limit": 25})
# 撞到步数上限时，框架抛出这个异常
except GraphRecursionError:
    print(f"不设上限：检索 {CALLS['retrieve']} 次后被 recursion_limit=25 打断")
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `add_conditional_edges` 第三个参数是**可能去往的节点名列表**，路由函数返回的字符串必须在里面，否则画图和校验会出错。
- `recursion_limit` 写在 `invoke` 的**第二个参数（config）的顶层**，不是放进 `configurable` 里，也不是放进输入状态里。
- `GraphRecursionError` 从 `langgraph.errors` 导入；`START`、`END` 从 `langgraph.graph` 导入。

**昨日复习**：「建库 + 子查询检索 + HyDE 对照」（Day 11 的 `query_expand.py`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `grade_loop.py` 的基础上：

1. **重复改写提前放弃**：在 `State` 里加一个 `seen` 列表记录用过的查询词；`grade` 里如果改写后的查询已经出现过，直接走 `give_up`。观察「拖车钩」的检索次数。
2. **用 `RemainingSteps` 收尾**：给 `State` 加 `remaining_steps: RemainingSteps`（从 `langgraph.managed.is_last_step` 导入），在 `grade` 里剩余步数 ≤ 2 时走 `give_up`。不设 `max_tries`，只设 `recursion_limit=25`，看是否还会抛异常。
3. **三档打分**：把 `grade` 改成返回「相关 / 不相关 / 不确定」三种，「不确定」时走一个新节点，把文档带上并加一句「仅供参考」再回答。

## 读后自测

1. LangGraph 官方的 Agentic RAG 图里，检索之后为什么要加一个「打分」节点？打分不合格之后会去哪？——见第 7 节「核心概念 1」
2. 「改写 → 再检索」的回路怎么保证一定停下来？只靠 `recursion_limit` 行不行？——见第 7 节「核心概念 2」
3. 打分器本身判断错了会出现什么现象？怎么缓解？——见第 7 节「核心概念 3」

## AI 历史知识点：CRAG 纠错式检索增强生成（2024，中国科学技术大学等）

**是什么**：CRAG（Corrective Retrieval Augmented Generation）在 RAG 里加了一个轻量的「检索评估器」，给检索到的文档整体打一个置信度，再按分数走三种动作：**正确**（至少一篇高于上阈值，把文档精炼成「知识条」再用）、**错误**（全部低于下阈值，丢掉文档改用网络搜索）、**不确定**（介于两者之间，内部文档和网络结果一起用）。

**何时由谁提出**：Shi-Qi Yan、Jia-Chen Gu、Yun Zhu、Zhen-Hua Ling 于 2024 年 1 月 29 日在 arXiv 提交，作者来自中国科学技术大学、UCLA 和 Google DeepMind；评估器由 T5-large（约 0.77B 参数）微调而来，在 PopQA、Biography、PubHealth、Arc-Challenge 四个数据集上实验。

**为什么重要**：它把「检索结果可能是错的」当成默认前提来设计，并且是即插即用的，可以套在各种 RAG 方法外面。「先评估检索质量、再决定下一步」从此成为 Agentic RAG 的标准环节。

**和今天的趋势有什么联系**：LangGraph 官方教程里的 `grade_documents` 节点就是 CRAG 思想的简化版（只有二分、没有网络搜索）。今天讲的「三档打分」和「检索不行就换来源」，都能在 CRAG 里找到原型。

来源：[Corrective Retrieval Augmented Generation - arXiv](https://arxiv.org/abs/2401.15884)、[HTML 全文 v3](https://arxiv.org/html/2401.15884v3)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| 官方教程节点 | `generate_query_or_respond`（绑定检索工具，决定检索或直接答）→ `retrieve`（`ToolNode`）→ `grade_documents`（条件边）→ `rewrite_question` 或 `generate_answer` |
| 打分结构化输出 | `GradeDocuments(BaseModel)`，一个字段 `binary_score: str`，取 `"yes"` / `"no"` |
| 入口路由 | 官方用自定义函数：最后一条消息有工具调用 → `"retrieve"`，否则 `END` |
| `recursion_limit` | 当前默认 10,007（langgraph ≥ 1.1.4；1.0.6–1.1.3 为 10,000）；按 super-step 计，并行节点算同一步；作为 config 顶层键传入；也可用环境变量 `LANGGRAPH_DEFAULT_RECURSION_LIMIT` |
| 超限异常 | `langgraph.errors.GraphRecursionError` |
| 主动收尾 | `from langgraph.managed.is_last_step import RemainingSteps`，作为状态字段，值为距上限还剩几步（仅 Python） |
| 当前步数 | 节点签名加 `config: RunnableConfig`，读 `config["metadata"]["langgraph_step"]` |
| CRAG 三档 | Correct（≥上阈值，精炼）/ Incorrect（全部 <下阈值，改网络搜索）/ Ambiguous（两者结合） |
| 和第二轮的关系 | 第二轮用 `ToolCallLimitMiddleware` 限 Agent 的工具调用次数；本篇是自己画图时，用状态计数限回路次数 |

### 来源说明

- 示例用规则代替模型（改写、打分都是查表），只为稳定复现回路和上限的行为；真实系统把 `need_retrieval`、`grade`、`rewrite` 换成模型调用即可。
- CRAG 论文属于非 LangChain/Claude 来源。

### 延伸学习

- LangChain 文档《Build a custom RAG agent with LangGraph》：本篇图结构的官方完整版（需 OpenAI Key）。
- LangGraph 文档《Build sequences, branches, and loops》：循环、递归上限和 `RemainingSteps` 的用法。

### 参考资料

- [Build a custom RAG agent with LangGraph - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/agentic-rag)
- [Graph API overview - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Build sequences, branches, and loops - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow)
- [Effective context engineering for AI agents - Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
