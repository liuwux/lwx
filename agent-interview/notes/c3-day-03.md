# Day 3 · 什么是 Agent（第三轮：自主度怎么选——workflow 外壳 + agent 内核）（2026-11-30）

## 今日 AI 动态（2026-11-30）

过去 24 小时关注的厂商没有新的官方发布。

---

## 读前三问

1. 「用 workflow 还是用 agent」为什么不是二选一？同一个产品里两者怎么组合？
2. 每一步 95% 正确的 agent，跑 10 步之后整体成功率大约是多少？这个数字对设计有什么影响？
3. 给 agent 节点加了调用上限，到了上限之后，上游拿到的「答案」是什么？为什么这会出事？

## 从一个场景开始

车机出行助手第一版是一个纯 agent：用户说什么都丢进同一个循环，让模型自己决定调哪个工具。

上线后数据很难看。七成请求是「有点冷」「打开座椅加热」这种一句话指令，本来查表就能做，现在每条都要走一次模型调用，平均延迟 1.5 秒，偶尔模型还会多此一举先去「查一下天气」。剩下三成是「电量不多了，帮我找个顺路能充电的地方」这种开放式请求，要查续航、查充电站、改路线，这类请求 agent 确实做得比规则好。

问题不在 agent 本身，而在**所有请求都给了同样多的自主权**。前两轮讲了 agent 的定义和循环边界，这一轮讲架构决策：**哪里给自主权、给多少、怎么把它关在笼子里。**

## 一句话总结

自主度是按需逐级加的：能写死的走固定流程，只有路径无法预先确定的部分才交给 agent，并给它限定工具和步数。这样既省钱省延迟，出错的范围也更小。

## 先跑起来

```python
# hybrid_agent.py —— workflow 外壳 + agent 内核：高频意图走固定路径，长尾才交给 agent（离线可跑）
from typing import TypedDict
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langchain_core.language_models.fake_chat_models import FakeMessagesListChatModel
from langchain_core.messages import AIMessage
from langgraph.graph import StateGraph, START, END

class FakeModel(FakeMessagesListChatModel):  # 按剧本返回的假模型；真实代码换成 "anthropic:claude-sonnet-5-5"
    def bind_tools(self, tools, **kw): return self

def find_charger(km_left: int) -> str:
    """查续航范围内的充电站"""
    return f"{km_left}km 内：A 站（空闲 2 桩）"

script = [AIMessage("", tool_calls=[{"name": "find_charger", "args": {"km_left": 40}, "id": "c1"}]),
          AIMessage("前方 12km 的 A 站有空桩，已加入途经点。")]
agent = create_agent(FakeModel(responses=script), tools=[find_charger],
                     system_prompt="你是车机出行助手，只能用给定工具。",
                     middleware=[ModelCallLimitMiddleware(run_limit=4, exit_behavior="end")])  # 给 agent 套上步数笼子

class S(TypedDict):
    text: str; route: str; answer: str

def router(s: S):  # 确定性路由：规则能判断的，不花一次模型调用
    return {"route": "climate" if "冷" in s["text"] or "空调" in s["text"] else "agent"}

def climate(s: S):  # 固定路径：可预测、可单测、零 token
    return {"answer": "空调已调到 24℃"}

def run_agent(s: S):  # 只有开放式请求才进 agent 循环
    out = agent.invoke({"messages": [{"role": "user", "content": s["text"]}]})
    print("  agent 消息轨迹：", [type(m).__name__ for m in out["messages"]])
    return {"answer": out["messages"][-1].content}

g = StateGraph(S)
g.add_node("router", router); g.add_node("climate", climate); g.add_node("agent", run_agent)
g.add_edge(START, "router")
g.add_conditional_edges("router", lambda s: s["route"], {"climate": "climate", "agent": "agent"})
g.add_edge("climate", END); g.add_edge("agent", END)
app = g.compile()

for text in ["有点冷", "电量不多了，帮我找个顺路能充电的地方"]:
    r = app.invoke({"text": text})
    print(f"{text} -> [{r['route']}] {r['answer']}")
```

运行：`pip install -U langchain langgraph && python hybrid_agent.py`

真实输出（2026-11-30，langchain 1.5.2 / langgraph 1.2.24；模型是按剧本回复的假模型，不调用真实 API）：

```text
有点冷 -> [climate] 空调已调到 24℃
  agent 消息轨迹： ['HumanMessage', 'AIMessage', 'ToolMessage', 'AIMessage']
电量不多了，帮我找个顺路能充电的地方 -> [agent] 前方 12km 的 A 站有空桩，已加入途经点。
```

该看的地方：

- 「有点冷」没有打印 agent 轨迹，说明它一次模型调用都没花，直接走了固定路径。
- 开放式请求的轨迹是「用户 → 模型发起工具调用 → 工具结果 → 模型最终回答」，这就是 agent 循环，`create_agent` 替你写好了。
- 外层的 `StateGraph` 是 workflow，`agent` 只是其中一个节点。把 `run_limit=4` 改成 `1` 再跑，第二行的答案会变成 `Model call limits exceeded: run limit (1/1)`，这句英文会被当成答案念给司机，见核心概念 4。

## 核心概念

### 1. 自主度是一条光谱，不是开关

- **是什么**：从「一次模型调用」到「固定流程（workflow）」，再到「流程中嵌一个 agent 节点」，最后是「整个系统都是 agent」，模型自己决定的东西越来越多。Anthropic 的定义：workflow 是用预先写好的代码路径编排模型和工具，agent 是由模型动态决定自己的流程和工具使用。
- **没有它会怎样**：只会二选一，就容易像场景里那样，为了三成的难请求，让七成的简单请求也付出 agent 的代价。
- **对应你熟悉的**：Android 里能用 `when` 分发的事件就不交给规则引擎，规则引擎搞不定的才交给脚本。

### 2. 复合错误：步数本身就是风险

- **是什么**：如果每一步独立地有 95% 的概率做对，10 步全对的概率是 0.95¹⁰ ≈ 60%。步骤越多，整体可靠性下降得越快。Anthropic 也提到，agent 的自主性意味着更高的成本和复合错误的可能。
- **没有它会怎样**：只看单步效果很好就上线，没意识到长链路的成功率会被乘法拉低。
- **对应你熟悉的**：串联系统的可用性，五个 99.9% 的服务串起来，整体不到 99.5%。

这个数字是简化模型（假设每步独立、错了不能恢复），真实 agent 能看到工具结果后自我纠正，所以会好一些。但它给了两个方向：能确定的步骤从 agent 里拿出去，让剩下的每一步都能拿到真实反馈（工具返回值、测试结果），而不是靠模型自己猜。

### 3. workflow 外壳 + agent 内核

- **是什么**：外层用确定性的图（路由、校验、收尾），只在路径无法预先写死的节点里放 agent。代码里 `router` 是外壳，`agent` 节点是内核。
- **没有它会怎样**：纯 workflow 处理不了长尾请求；纯 agent 在高频请求上又贵又慢，行为也不好测。
- **对应你熟悉的**：车机里的状态机管主流程，只在「智能推荐」这一个状态里调用不确定的推荐服务。

组合的好处是：外壳部分可以写单元测试，可以做到零 token；agent 节点的工具集可以按路由收窄，比如出行分支只给导航和充电工具，不给车控工具，出错的范围也就被限定住了。

### 4. 给 agent 套笼子：上限之后要分清「完成」还是「被迫停止」

- **是什么**：`create_agent` 通过 `middleware` 参数挂中间件，`ModelCallLimitMiddleware` 限制模型调用次数。`exit_behavior="end"` 时，到达上限会平稳结束，并在最后补一条说明超限的 AI 消息。
- **没有它会怎样**：模型陷入「查一下、再查一下」的循环，一直消耗 token，司机一直在等。
- **对应你熟悉的**：`withTimeout` 包住协程，超时之后抛出可以识别的异常，而不是返回一个默认值。

注意今天代码里的坑：`run_agent` 直接取最后一条消息的内容当答案。超限时这条消息是一句英文说明，外壳照样会把它当成正常答案。外壳要识别这种情况，换成「没查完，要不要我继续」，或者降级到固定路径（第二轮 Day 3 讲过「完成 ≠ 被迫停止」）。

## 高频面试题

**Q1：什么时候用 workflow，什么时候用 agent？**

- 步骤能预先写清楚、要求可预测和一致：用 workflow。
- 步骤数量和顺序无法预知、需要根据中间结果决定下一步：用 agent。
- 官方建议先找最简单的方案，只在确实需要时才增加复杂度；很多场景一次调用加检索和示例就够了。
- 实际系统大多是混合的：外层 workflow，局部 agent。

**Q2（追问）：你说 agent 会有复合错误，那你怎么降低它？**

- 减少步数：能确定的步骤（路由、参数校验、格式化）从 agent 里拿出来。
- 每一步要有真实反馈：工具返回明确的结果和错误信息，让模型能纠正。
- 收窄工具集：按分支只给需要的工具，减少选错的机会。
- 设上限并评测整条链路的成功率，而不是只看单步。

**Q3（场景题）：车机助手七成是简单指令，三成是开放式出行请求，你怎么设计？**

- 前面放一个确定性路由（规则或一个轻量分类调用），高频指令直接走固定路径。
- 开放式请求进 agent 节点，只给导航、充电、续航类工具，设模型调用上限。
- agent 节点的输出由外壳检查：是不是超限、有没有需要司机确认的操作。
- 线上统计各分支的比例和延迟，路由规则随数据调整。

**Q4（追问）：路由分错了怎么办？比如「有点冷，顺便找个能喝热饮的服务区」被规则分到了空调。**

- 规则只处理高置信度的情况，含多个意图或拿不准的一律交给 agent 分支。
- 固定路径执行完可以检查剩余意图，发现还有没处理的部分就转交 agent。
- 把路由错误样本收集进评测集，持续调整规则或换成分类模型。

## 常见误区

1. **「用了 agent 才算智能」**：面试官更看重你能说清楚哪部分不该用 agent。能用固定流程解决的，用 agent 只会更贵、更慢、更难测。
2. **「加了调用上限就安全了」**：上限只是让循环停下来，停下来之后返回什么同样重要。超限消息被当成正常答案，就是今天代码里的坑。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：workflow 外壳里的路由和 agent 节点**（取自 `hybrid_agent.py`）

```python
# 路由节点：用关键词规则判断，能判断的不调用模型
def router(s: S):
    # 句子里有「冷」或「空调」就走空调分支，否则交给 agent
    return {"route": "climate" if "冷" in s["text"] or "空调" in s["text"] else "agent"}

# 固定路径节点：直接给出结果
def climate(s: S):
    # 返回要写回状态的答案字段
    return {"answer": "空调已调到 24℃"}

# agent 节点：只有开放式请求才会走到这里
def run_agent(s: S):
    # 把用户原话作为一条 user 消息交给 agent 执行
    out = agent.invoke({"messages": [{"role": "user", "content": s["text"]}]})
    # 取最后一条消息的内容作为答案
    return {"answer": out["messages"][-1].content}

# 用状态类型创建图
g = StateGraph(S)
# 注册三个节点
g.add_node("router", router); g.add_node("climate", climate); g.add_node("agent", run_agent)
# 入口连到路由节点
g.add_edge(START, "router")
# 按 route 字段的值分支到对应节点
g.add_conditional_edges("router", lambda s: s["route"], {"climate": "climate", "agent": "agent"})
# 两个分支执行完都结束
g.add_edge("climate", END); g.add_edge("agent", END)
# 编译成可调用的应用
app = g.compile()
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- 节点函数返回的是**要更新的字段**组成的字典（如 `{"route": ...}`），不是整个状态，也不是字符串。
- `add_conditional_edges` 的第二个参数是函数，返回分支名；第三个参数把分支名映射到节点名。
- `agent.invoke` 的输入是 `{"messages": [...]}`，结果也从 `out["messages"]` 里取，最后一条才是最终回答。

**昨日复习（只做第③步）**：第三轮 Day 2 的「构造带 few-shot 和强制工具的分类请求 `build_request`」。只看你自己写的注释重写，重点核对：`tool_choice` 是 `{"type": "tool", "name": ...}`；`enum` 写在 `properties.intent` 里；顺序是示例 → 数据 → 指令。

## 动手练习（30 分钟）

在 `hybrid_agent.py` 的基础上：

1. 把 `run_limit` 改成 `1`，确认答案变成了超限说明。然后修改 `run_agent`：最后一条消息以 `Model call limits exceeded` 开头时，返回「这次没查完，要我继续找吗？」，并在状态里加一个 `status` 字段，取值 `completed` 或 `stopped`。
2. 给路由加一条规则：句子里同时出现两类关键词（比如「冷」和「服务区」）时，一律走 agent 分支。用 Q4 的例句测试。
3. 加一个计数：分别统计走固定路径和走 agent 的请求数，跑 10 条自编的句子，打印两个分支的比例。

## 读后自测

1. 「用 workflow 还是用 agent」为什么不是二选一？两者怎么组合？——见「核心概念 1、3」
2. 每步 95% 正确，10 步之后整体成功率大约多少？对设计有什么影响？——见「核心概念 2」
3. 到了调用上限之后，上游拿到的「答案」是什么？为什么会出事？——见「核心概念 4」

## AI 历史知识点：Claude Agent SDK（2025，Anthropic）

**是什么**：Anthropic 把驱动 Claude Code 的那套 agent harness 开放出来，做成开发者可以直接用的库，提供 Python 和 TypeScript 两个版本。它内置了 agent 循环、工具执行、上下文管理、权限控制等能力，开发者不用自己写循环。

**何时由谁提出**：2025 年 9 月 29 日，Anthropic 在发布 Claude Sonnet 4.5 时，把原来的 Claude Code SDK 更名为 Claude Agent SDK。改名的原因是大家不只用它写代码，还拿它做研究、客服、财务等各种 agent。

**为什么重要**：Anthropic 在配套的工程博客里把 agent 的工作方式概括成一个循环：收集上下文 → 采取行动 → 验证结果 → 重复。核心设计思路是「给 agent 一台电脑」：让它能读写文件、执行命令，像人一样工作。这说明一个能用的 agent，关键不只在模型，还在模型外面那层 harness。

**和今天的联系**：今天代码里的 `create_agent` 和 Agent SDK 解决的是同一个问题：把 agent 循环做成现成的组件。区别在于你要不要外面那层 workflow 外壳。Agent SDK 适合「整个任务都交给 agent」的场景；车机这种大部分请求能写死的产品，更适合把现成的 agent 循环放进自己的流程里当一个节点。

来源：[Building agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)（本次运行未能打开原文，链接来自搜索结果，内容需核实，见参考区来源说明）。

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| `create_agent` 参数（langchain 1.5.2 源码） | `model`（字符串或模型对象）、`tools`、`system_prompt`、`middleware`、`response_format`、`state_schema`、`context_schema`、`checkpointer`、`store`、`interrupt_before` / `interrupt_after`、`debug`、`name`、`cache` |
| `create_agent` 返回值 | 编译好的 LangGraph 图（`CompiledStateGraph`），可以直接作为外层图的一个节点调用 |
| `ModelCallLimitMiddleware` | `thread_limit`（跨多次调用，需要 checkpointer）、`run_limit`（单次调用）；`exit_behavior`：`"end"`（默认，补一条超限说明的 AI 消息后结束）/ `"error"`（抛异常） |
| 超限消息格式（源码） | `Model call limits exceeded: run limit (1/1)`，同时超两种限制时用逗号连接 |
| `StateGraph` 常用方法 | `add_node`、`add_edge`、`add_conditional_edges(源节点, 路由函数, 映射)`、`compile()`；`START` / `END` 来自 `langgraph.graph` |
| 测试用假模型 | `FakeMessagesListChatModel(responses=[...])` 按顺序返回消息；它不支持 `bind_tools`，用在 `create_agent` 里时要像代码那样子类化 |
| 复合错误速算 | 0.95⁵ ≈ 77%，0.95¹⁰ ≈ 60%，0.99¹⁰ ≈ 90%（假设每步独立、不可恢复） |

### 来源说明

- 本次运行中网页抓取工具对所有官方页面都因权限确认超时而失败，没能打开任何官方文档。面试部分的 API 用法以本机安装的 langchain 1.5.2 / langgraph 1.2.24 源码和实际运行结果为准；Anthropic 对 workflow / agent 的定义和「先用最简单方案」的建议沿用第一轮 Day 3 当时核对过的《Building effective agents》。
- 今日 AI 动态：只能打开 DeepMind 博客（仅显示月份）、千问平台模型更新页（最新 11-25）和两个聚合页（最新 11-28），都没有 11-29/11-30 的条目；Anthropic、OpenAI、Google、Meta、DeepSeek、智谱的官方页面本次没能打开，所以「无新发布」的结论没有经过官方页面逐一核实。
- 历史知识点的日期和内容来自已有知识，原文本次未能打开。

### 延伸学习

- Claude Academy《Building with the Claude API》中「Workflows vs agents」相关章节（academy.claude.com）。
- LangChain 文档「Workflows and agents」页（docs.langchain.com，本次未能打开）。

### 参考资料

- 本次没有成功打开的官方页面。可对照第一轮 Day 3、第二轮 Day 3 笔记中列出的参考链接（《Building effective agents》、Tool runner、Prebuilt middleware）。
