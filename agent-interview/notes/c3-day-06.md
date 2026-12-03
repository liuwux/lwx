# Day 6 · ReAct（第三轮：循环怎么停——stop_reason 分支、预算上限与优雅收尾）（2026-12-03）

## 今日 AI 动态（2026-12-03）

### 趋势观察

AWS re:Invent 期间，Anthropic 和 OpenAI 都把「托管 Agent」搬进了企业现有的云和权限体系，重点不再是模型本身，而是 Agent 在哪里运行、谁来运维、凭证和审计怎么管。Google 则在实时语音 Agent 上提速，首个音频的响应时间压到 0.4 秒左右。推测：2027 年企业 Agent 选型时，「托管运行时 + 现有 IAM」会和模型能力一样重要。

### 今日要点

- Claude Managed Agents for Amazon Bedrock 公测：由 AWS 运营，工具在客户自己账号的沙箱里执行。
- Claude 可通过 AWS AI Factories 部署到客户自己的数据中心，推理默认留在本地。
- Anthropic 研究：用 Claude Mythos 5 找逻辑 bug，最简单的「Agent 式代码审查」效果最好，并发现多个 0-day。
- OpenAI 与 Salesforce 扩大合作，主动型 Agent「dots」可读取 Salesforce 数据跟进工作。
- Google 发布 Gemini 4 Live：首个音频约 0.39 秒，支持主动视频，开发者可在 Live API 预览。

### 分公司动态

#### 1. Anthropic / Claude

**[Claude Managed Agents for Amazon Bedrock](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock)**（2026-12-02）

- 公测。AWS 运营服务，提示词、输出、Agent 记忆和会话历史都留在 AWS 内。
- 工具和代码在客户账号里的 AgentCore Runtime 沙箱中执行，每个会话一个容器；通过 AgentCore Gateway 接 MCP 工具，凭证按客户定义的 IAM 角色管理。
- Managed Agents 本身不额外收费，按 Bedrock 上的 Claude 用量计费。
- **为什么重要**：「长时运行 Agent + 每会话沙箱 + IAM 管凭证」是企业 Agent 部署的标准形态，面试系统设计题可以直接参考。

**[New ways to build with Claude on AWS](https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws)**（2026-12-02）

- 除上面的 Managed Agents 外，Claude（Opus、Sonnet、Haiku）可通过 AWS AI Factories 运行在客户自己的数据中心，推理默认留在本地。
- 滥用检测系统 Enterprise Frontier Safeguards 进入公测，但暂不覆盖 Managed Agents 会话。
- **为什么重要**：对数据不能出厂的车企、金融客户，「私有化部署前沿模型」从不可能变成了可选项。

**[Finding logic bugs without general-purpose bug oracles](https://anthropic.com/research/finding-logic-bugs)**（2026-12-02）

- 用 21 个历史逻辑 bug（SQLite、zstd 等）比较四种方法：在不告诉模型「哪条规则被违反」的盲测下，Agent 式代码审查找到 11 个，非正式正确性证明找到 8 个，LLM 引导的模糊测试和符号执行几乎没找到。
- 研究还报告了多个新发现的漏洞，包括 eBPF 验证器和 macOS 系统守护进程的提权问题。
- **为什么重要**：简单的「读代码 → 提假设 → 验证」循环胜过复杂工具链，这正是 ReAct 思路在安全领域的体现。

#### 2. OpenAI

**[OpenAI and Salesforce expand partnership](https://openai.com/index/expanding-our-salesforce-partnership/)**（2026-12-02）

- 增强版 Salesforce 插件（Beta）把销售、营销、收入运营流程带进 ChatGPT，并支持语音。
- 主动型 Agent dots 可在对话之外持续工作，拉取 Salesforce 数据更新简报、提示变化。
- 管理员可控制插件是否允许写操作，记录更新需用户批准；Salesforce 原有权限规则继续生效。
- **为什么重要**：「写操作默认需人批准 + 沿用业务系统权限」是企业 Agent 落地的通用做法，和第 5 天讲的安全外壳一致。

#### 3. Google

**[Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)**（2026-12-02）

- Gemini 4 Live 首个音频约 0.39 秒，比 Gemini 3.8 Live 快 3 倍以上；可设置思考级别，Tau Voice v2 得分从 65.1% 升到 79.6%。
- 新增主动视频：摄像头或屏幕画面变化时可主动开口，在 Live API 预览。
- Live Translate 支持 70 多种语言，首次翻译等待降到 2 秒内。
- **为什么重要**：车载语音 Agent 最怕「说完要等」，亚秒级响应加上可调思考级别，让「边聊边调工具」的车机体验变得现实。

### 动态来源

- https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock
- https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws
- https://anthropic.com/research/finding-logic-bugs
- https://openai.com/index/expanding-our-salesforce-partnership/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/

---

## 读前三问

1. ReAct 循环里，「模型没再调用工具」就一定代表任务完成了吗？`max_tokens`、`pause_turn` 各该怎么处理？
2. LangGraph 的 `recursion_limit` 和 `ModelCallLimitMiddleware` 都能让循环停下，区别在哪？线上该用哪个？
3. 车机 Agent 预算用完时还没完成任务，应该给司机什么？

## 从一个场景开始

司机说：「A 站有空桩就帮我约 18:30。」

前两轮我们教会了 Agent「想一步、做一步、看结果」，也教会它别原样重复。可上线一周，日志里出现了三种怪事：

- 有一次模型输出到一半被 `max_tokens` 截断，`book` 工具的参数只有 `{"station": "A"}`，代码照样执行了——预约到了一个叫「A」的站。
- 有一次模型用了服务端的网页搜索，返回 `pause_turn`，代码以为「没有 tool_use 就是结束」，把一段空文本念给了司机。
- 还有一次 A 站一直没空位，模型每查一次都说「再查一次」，直到 LangGraph 抛出 `GraphRecursionError`，车机弹出「出错了」。

这三件事都不是「模型想错了」，而是**循环的出口没设计好**。这一轮只讲一件事：ReAct 循环怎么停、停下时给用户什么。

## 一句话总结

ReAct 循环要按停止原因分别处理：只有确认要调用工具才执行，被截断就重试，暂停就续跑；再加调用预算，到点时给用户部分结果，而不是抛异常。

## 先跑起来

**文件 1：手写循环，按 `stop_reason` 分支**（模拟 Claude 的返回结构，不调用 API）

```python
# react_stop.py —— 手写 ReAct 循环：按 stop_reason 分支处理 + 调用预算（假 Claude 响应，无需 API Key）
from types import SimpleNamespace as NS

def blk(type, **kw): return NS(type=type, **kw)
def resp(stop, *content): return NS(stop_reason=stop, content=list(content))
SCRIPT = iter([  # 按顺序模拟 Claude 的 5 次返回
    resp("tool_use", blk("text", text="先查 A 站。"),
         blk("tool_use", id="t1", name="charger_status", input={"station": "A站"})),
    resp("max_tokens", blk("tool_use", id="t2", name="book", input={"station": "A"})),  # 参数被截断
    resp("pause_turn", blk("server_tool_use", id="s1", name="web_search", input={})),  # 服务端工具暂停
    resp("tool_use", blk("tool_use", id="t3", name="book", input={"station": "A站", "time": "18:30"})),
    resp("end_turn", blk("text", text="已为你预约 A 站 18:30。")),
])
def call_claude(messages, max_tokens): return next(SCRIPT)
TOOLS = {"charger_status": lambda a: "空闲 2", "book": lambda a: f"已预约 {a['station']} {a['time']}"}

def run(question, max_calls=6):
    messages, max_tokens = [{"role": "user", "content": question}], 1024
    for n in range(1, max_calls + 1):                     # 预算：最多调用模型 max_calls 次
        r = call_claude(messages, max_tokens)
        print(f"#{n} stop_reason={r.stop_reason}")
        if r.stop_reason == "max_tokens" and r.content[-1].type == "tool_use":
            max_tokens *= 2; continue                     # 参数不完整：丢弃这次输出，加大上限重来
        messages.append({"role": "assistant", "content": r.content})  # 其余情况都原样回传
        if r.stop_reason == "pause_turn": continue        # 不加 user 消息，直接再请求一次
        if r.stop_reason != "tool_use":                   # end_turn / refusal / 其他：循环结束
            return "".join(b.text for b in r.content if b.type == "text")
        results = [{"type": "tool_result", "tool_use_id": b.id, "content": TOOLS[b.name](b.input)}
                   for b in r.content if b.type == "tool_use"]
        print("   obs:", [x["content"] for x in results])
        messages.append({"role": "user", "content": results})  # 只放 tool_result，不夹带文字
    return "抱歉，这次没能完成，已为你保留查询进度。"            # 预算用完：优雅收尾，不抛异常

print("答:", run("A 站有空桩就帮我约 18:30"))
```

**文件 2：LangChain 里的两种「刹车」**

```python
# limit_agent.py —— 给 ReAct Agent 装「刹车」：模型调用上限 vs 图步数上限（脚本化假模型，无需 API Key）
from itertools import count
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langchain.messages import AIMessage
from langchain.tools import tool
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langgraph.errors import GraphRecursionError

@tool
def charger_status(station: str) -> str:
    """查询充电站当前空闲桩数量。"""
    return f"{station}：空闲 0，排队 3 辆"

class StuckModel(GenericFakeChatModel):          # 模拟卡住的模型：永远想「再查一次」
    def bind_tools(self, tools, **kw): return self
def stuck():
    return StuckModel(messages=(AIMessage("还没空位，再查一次。", tool_calls=[
        {"name": "charger_status", "args": {"station": "A站"}, "id": f"c{i}"}]) for i in count()))
ask = {"messages": [{"role": "user", "content": "A 站有空桩了叫我"}]}

# ① 只靠 LangGraph 的步数上限：撞线就抛异常，用户什么也拿不到
try:
    create_agent(stuck(), tools=[charger_status]).invoke(ask, {"recursion_limit": 8})
except GraphRecursionError as e:
    print("①", type(e).__name__)

# ② 模型调用上限 + exit_behavior="end"：到点优雅停下，保留已有轨迹
agent = create_agent(stuck(), tools=[charger_status],
                     middleware=[ModelCallLimitMiddleware(run_limit=3, exit_behavior="end")])
out = agent.invoke(ask)
print("② 消息数:", len(out["messages"]))
for m in out["messages"][1:]:
    print(f"   {m.type:4}| {m.content}")
```

运行：`python react_stop.py`；`pip install -U langchain langgraph && python limit_agent.py`

真实输出（2026-12-03，Python 3.13，langchain 1.5.2）：

```text
#1 stop_reason=tool_use
   obs: ['空闲 2']
#2 stop_reason=max_tokens
#3 stop_reason=pause_turn
#4 stop_reason=tool_use
   obs: ['已预约 A站 18:30']
#5 stop_reason=end_turn
答: 已为你预约 A 站 18:30。
```

```text
① GraphRecursionError
② 消息数: 8
   ai  | 还没空位，再查一次。
   tool| A站：空闲 0，排队 3 辆
   ai  | 还没空位，再查一次。
   tool| A站：空闲 0，排队 3 辆
   ai  | 还没空位，再查一次。
   tool| A站：空闲 0，排队 3 辆
   ai  | Model call limits exceeded: run limit (3/3)
```

该看的地方：

- 文件 1 的 #2：被截断的 `book` 参数只有 `{"station": "A"}`，代码**没有执行**它，而是加大 `max_tokens` 重来；#3 的 `pause_turn` 也没被当成结束。
- 文件 2 的 ①：步数上限撞线直接抛异常，前面查过的结果全丢了；② 停得很体面，轨迹都在。
- 但 ② 的最后一句是英文报错文本 `Model call limits exceeded`，直接念给司机并不合适——「优雅停下」之后，还要你自己把它翻译成用户能懂的话（见动手练习）。

## 核心概念

### 1. 循环的出口看 `stop_reason`，不看「有没有工具调用」

- **是什么**：Claude 每次返回都带一个 `stop_reason`，说明这次为什么停。共 7 种，只有 `tool_use` 表示「请执行工具」；其余各有处理方式。
- **没有它会怎样**：很多教程写的是「有 tool_use 块就执行，没有就结束」。这会把截断的参数当真执行，或者把暂停当结束。
- **对应你熟悉的**：处理网络请求不能只看「有没有 body」，要先看状态码——200、206、304 的处理完全不同。

### 2. `max_tokens` 截断：半截参数绝不能执行

- **是什么**：输出写到一半撞上 `max_tokens`。如果最后一个块是 `tool_use`，说明参数被截断了。官方建议：加大 `max_tokens` 重新请求。
- **没有它会怎样**：参数 `{"station": "A"}` 看起来合法，校验也可能放行，结果对错误对象执行了有副作用的操作。
- **对应你熟悉的**：下载文件要校验长度和校验和，不完整的 APK 不能安装。

截断的这次输出不要放进历史，否则下一次请求里会带着一个没有对应 `tool_result` 的 `tool_use`。

### 3. `pause_turn` 和空 `end_turn`：不是结束，是协议细节

- **是什么**：`pause_turn` 出现在服务端工具（如网页搜索）的循环达到上限时（默认每次请求 10 轮）。做法是把返回内容原样作为 assistant 消息回传，**后面不加 user 消息**，再请求一次。
- **空 `end_turn`**：模型在拿到工具结果后直接结束、什么也没说。官方说常见原因是你在 `tool_result` 后面又加了文字，模型学会了「工具结果后就该用户说话」。修法是 user 消息里只放 `tool_result`。
- **对应你熟悉的**：分页接口返回 `nextPageToken` 不代表出错，带上 token 再请求一次即可。

### 4. 三层刹车，作用不同

| 刹车 | 停在哪 | 停下时 |
|---|---|---|
| 工具调用上限 `ToolCallLimitMiddleware` | 某个工具或全部工具调用次数 | 默认给模型回错误，让它自己收尾 |
| 模型调用上限 `ModelCallLimitMiddleware` | 模型调用次数 | 默认 `end`，体面结束，保留轨迹 |
| 图步数上限 `recursion_limit` | LangGraph 总步数 | 抛 `GraphRecursionError` |

- **没有它会怎样**：只靠 `recursion_limit`，一卡住就是异常，用户拿不到任何东西；而且它数的是图的步数，不直接等于「模型想了几次」。
- **对应你熟悉的**：ANR 是系统兜底，但你自己的代码应该先设超时，而不是等系统杀进程。

建议：业务预算用中间件（细、可控），`recursion_limit` 留作最后一道保险，设得比业务预算宽。

### 5. 优雅收尾：预算用完时给什么

- **是什么**：到上限时返回三样东西：已完成的部分、没完成的原因、下一步建议。例如「A 站目前没有空位，排队 3 辆。要不要 10 分钟后再帮你查？」
- **没有它会怎样**：用户看到「出错了」或一段英文报错，前面花掉的 token 和时间全部白费。
- **对应你熟悉的**：网络失败时显示缓存数据加「点击重试」，而不是白屏。

「A 站有空位就叫我」这种需求本来就不该靠循环轮询，应改成定时任务或事件通知；预算触发往往说明任务形态选错了。

## 高频面试题

**Q1：你的 ReAct 循环怎么判断该结束了？**

- 看 `stop_reason`，不只看有没有工具调用块。
- `tool_use` 执行工具继续；`end_turn` 正常结束；`max_tokens` 视情况续写或重试。
- `pause_turn` 原样回传续跑；`refusal` 换模型重试或告知用户。
- 外面再套调用预算，保证一定会停。

**Q2（追问）：`max_tokens` 截断时最后一块是 `tool_use`，能用默认值补齐参数再执行吗？**

- 不能。参数是被截断的，补出来的是猜测，有副作用的工具尤其危险。
- 官方做法是加大 `max_tokens` 重新请求。
- 截断的输出不进历史，否则会出现没有配对结果的 `tool_use`。

**Q3（场景题）：车机 Agent 线上偶发 `GraphRecursionError`，司机看到「出错了」。你怎么改？**

- 先看 trace：是真卡住（重复调用、空结果）还是任务本身步数多。
- 加 `ModelCallLimitMiddleware` / `ToolCallLimitMiddleware`，设比 `recursion_limit` 更紧的业务预算。
- 触发预算后生成友好收尾：已知结果 + 原因 + 下一步建议。
- 轮询类需求改成定时任务或事件回调，不要放在一次循环里。

**Q4（追问）：工具调用上限的 `exit_behavior` 选 `continue` 还是 `end`？**

- `continue`（默认）：超限调用收到错误，模型还能用其他工具或直接回答，适合有替代路径的场景。
- `end`：立即停止，只支持限制单个工具，其他工具有待执行调用时会报错。
- `error`：抛异常，适合离线批处理，由外层统一处理。

## 常见误区

1. **「没有 tool_use 就是任务完成」**：`pause_turn`、`max_tokens`、`refusal`、空 `end_turn` 都没有工具调用，但都不是正常完成。
2. **「把 `recursion_limit` 调大就解决了」**：调大只是让它晚点抛异常，卡住的根因（观察质量、任务形态）没变，成本和等待时间反而更高。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：按 `stop_reason` 分支的 ReAct 循环**（取自 `react_stop.py` 的 `run`）

```python
# 定义循环函数：用户问题，加上最多调用模型的次数
def run(question, max_calls=6):
    # 历史从用户问题开始，输出上限先设 1024
    messages, max_tokens = [{"role": "user", "content": question}], 1024
    # 预算循环：最多请求模型 max_calls 次
    for n in range(1, max_calls + 1):
        # 带着完整历史请求一次模型
        r = call_claude(messages, max_tokens)
        # 被截断且最后一块是工具调用：参数不完整
        if r.stop_reason == "max_tokens" and r.content[-1].type == "tool_use":
            # 丢弃这次输出，把上限翻倍后重来
            max_tokens *= 2; continue
        # 其他情况都把模型输出原样追加到历史
        messages.append({"role": "assistant", "content": r.content})
        # 服务端工具暂停：不加用户消息，直接再请求
        if r.stop_reason == "pause_turn": continue
        # 不是工具调用：循环结束，拼出文本返回
        if r.stop_reason != "tool_use":
            return "".join(b.text for b in r.content if b.type == "text")
        # 执行每个工具调用，结果按 id 配对
        results = [{"type": "tool_result", "tool_use_id": b.id, "content": TOOLS[b.name](b.input)}
                   for b in r.content if b.type == "tool_use"]
        # 工具结果作为用户消息回传，不夹带别的文字
        messages.append({"role": "user", "content": results})
    # 预算用完：给用户一个体面的结果，而不是抛异常
    return "抱歉，这次没能完成，已为你保留查询进度。"
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- 截断判断必须放在 `messages.append` **之前**，否则半截的 `tool_use` 已经进了历史。
- 判断结束用 `!= "tool_use"`，不要写成 `== "end_turn"`——否则 `refusal` 等情况会被当成要执行工具。
- `tool_use_id` 用的是 `b.id`，不是 `b.name`。

**昨日复习**：「带风险分级和幂等键的工具网关」（Day 5 的 `call`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在两个文件的基础上：

1. 把 `react_stop.py` 的 `run` 调用改成 `max_calls=3`，确认走到了「优雅收尾」那一行。
2. 给 `limit_agent.py` 的 ② 加一个 `@after_agent` 中间件（从 `langchain.agents.middleware` 导入）：如果最后一条消息以 `Model call limits exceeded` 开头，就把它替换成中文的友好说明，内容包含最近一次查询结果（「A 站空闲 0，排队 3 辆」）和下一步建议。
3. 再加一个 `ToolCallLimitMiddleware(tool_name="charger_status", run_limit=2)`，分别试 `exit_behavior` 为 `"continue"` 和 `"end"`，比较输出的消息数。

## 读后自测

1. ReAct 循环里，「模型没再调用工具」就一定代表任务完成了吗？`max_tokens`、`pause_turn` 各该怎么处理？——见「核心概念 1、2、3」
2. LangGraph 的 `recursion_limit` 和 `ModelCallLimitMiddleware` 都能让循环停下，区别在哪？线上该用哪个？——见「核心概念 4」
3. 车机 Agent 预算用完时还没完成任务，应该给司机什么？——见「核心概念 5」

## AI 历史知识点：AgentTuning（2023，清华大学 THUDM 团队）

**是什么**：一种「把 Agent 能力训练进模型」的方法。作者构建了 AgentInstruct 数据集：6 类真实任务场景下的 1866 条高质量交互轨迹，每条平均 5 到 35 轮，格式采用 ReAct（每步带思考过程），并用轨迹奖励机制严格筛选。再把它和通用对话数据（ShareGPT）混合，微调 Llama 2，得到 AgentLM。

**何时由谁提出**：曾奥涵（Aohan Zeng）、刘明道、唐杰等人，代码在 THUDM 组织下开源，论文 2023 年 10 月 19 日发布于 arXiv。

**为什么重要**：在此之前，开源模型做 Agent 任务明显落后于 GPT-3.5。AgentTuning 开源了 7B、13B、70B 三个尺寸，论文称 AgentLM-70B 在没见过的 Agent 任务上与 GPT-3.5-turbo 相当，同时保留了通用能力。它说明：「会在循环里想、做、看」不只是提示词技巧，也可以通过训练数据教给模型。

**和今天的趋势有什么联系**：今天模型原生支持工具调用和交错思考，背后正是这类「用 ReAct 轨迹做训练数据」的思路。但训练只能让模型更会走循环，**循环什么时候停、停下时给用户什么，仍然是应用层的责任**——这就是今天这节课的内容。

来源：[AgentTuning - arXiv:2310.12823](https://arxiv.org/abs/2310.12823)；[THUDM/AgentTuning 中文 README](https://github.com/THUDM/AgentTuning/blob/main/README-zh.md)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| `stop_reason` 全集（Claude） | `end_turn`、`max_tokens`、`stop_sequence`、`tool_use`、`pause_turn`、`refusal`、`model_context_window_exceeded` |
| `max_tokens` | 最后一块是 `tool_use` → 参数不完整，加大上限重试；纯文本可把已输出部分作为 assistant 消息让模型续写 |
| `pause_turn` | 服务端工具循环达上限（默认每次请求 10 轮）；原样回传 content，后面不加 user 消息；有 `container` 要回传其 ID；客户端工具永远不会产生它 |
| 服务端工具未完成的 `tool_use` | 响应含没有结果的 `server_tool_use` / `mcp_tool_use`：assistant 原样回传，user 只放客户端工具的 `tool_result`，`tools` 数组保持一致 |
| `refusal` | HTTP 200，看 `stop_details`（其他情况为 `null`）；多数可换模型重试，Haiku 5.5 没有服务端回退；`reasoning_extraction` 类拒绝应改提示词 |
| `model_context_window_exceeded` | 输出撞上上下文窗口而非 `max_tokens`；内容有效但被截断；Claude 4.5 及以后直接支持 |
| 空 `end_turn` | 不要在 `tool_result` 后加文字；仍为空时不要原样重发，作为最后手段追加一条新 user 消息「Please continue」 |
| 流式 | `stop_reason` 只在 `message_delta` 事件里出现，`message_start` 中为 `null` |
| 400 错误 | `tool_result` 后夹带其他内容，或漏回某个 `tool_result` |
| Tool runner（Python SDK） | `client.beta.messages.tool_runner(..., max_iterations=10)`；`runner.until_done()` 直接拿最终消息；也可在迭代中 `break` |
| `ModelCallLimitMiddleware` | `thread_limit`（需 checkpointer）、`run_limit`、`exit_behavior`：`"end"`（默认）/ `"error"` |
| `ToolCallLimitMiddleware` | `tool_name`（不填则全局）、`thread_limit`、`run_limit`（至少设一个）、`exit_behavior`：`"continue"`（默认）/ `"error"`（抛 `ToolCallLimitExceededError`）/ `"end"`（仅限单个工具，否则 `NotImplementedError`） |
| `recursion_limit` | 写在 invoke 的 config：`graph.invoke(inputs, {"recursion_limit": 50})`；撞线抛 `GraphRecursionError`（`langgraph.errors`） |

### 来源说明

- 演示代码使用假模型（运行环境没有 API Key），只验证循环分支和中间件行为，不代表真实模型的选择；文件 1 的 `pause_turn` 分支为简化写法，真实场景还要回传 `container` ID。
- AgentTuning 为非 LangChain/Claude 来源（原始论文与官方仓库）。

### 延伸学习

- Claude Academy《Building with the Claude API》的工具调用部分（academy.claude.com），配套代码见 github.com/anthropics/courses。
- LangChain 文档 Prebuilt middleware 一节，可与第 5 天的 HITL 中间件组合使用。

### 参考资料

- [Stop reasons and fallback - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Tool runner (SDK) - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner)
- [Prebuilt middleware - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
- [GRAPH_RECURSION_LIMIT - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/errors/GRAPH_RECURSION_LIMIT)
