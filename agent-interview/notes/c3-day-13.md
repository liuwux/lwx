# Day 13 · 上下文工程（第三轮：子 Agent 隔离，省的是谁的上下文、丢的是什么）（2026-12-14）

## 本周 AI 动态（2026-12-07 ~ 2026-12-13）

### 趋势观察

本周三家都在补「Agent 能长时间、有身份地干活」这一层：Anthropic 推出异步工具和给 Agent 发独立凭证的 WAG 标准，OpenAI 的 GPT‑6.3 Astra 带来最长 24 小时的持久模式，Google 的团队 mini 有独立账号、默认零权限。模型打榜的分差已缩到一两个百分点，企业平台开始同时接入多家模型。推测：企业 Agent 面试的系统设计题会更多问「Agent 身份与鉴权、长任务编排、多 Agent 之间怎么分工」。

### 本周要点

- Anthropic：Messages API 异步工具 GA，慢工具先回「运行中」，Claude 不用干等。
- Anthropic：发布 Workload Authorization Grant（WAG），给每个 Agent 独立、短期、可吊销的 OAuth 凭证，已提交 IETF 草案。
- Anthropic：Claude Tag（Slack 里的 Claude）正式 GA；同时上调了失对齐风险评估，下一代模型预训练推迟到 1 月。
- OpenAI：发布 GPT‑6.3 Astra，主打编程和长任务，新增最长 24 小时的持久模式。
- OpenAI：与马自达合作，用多 Agent 做汽车 CAE 仿真优化。
- Google：Gemini agent 面向全球企业开放，团队「minis」拥有独立 Workspace 账号。
- 阿里：百炼上线 qwen-audio-3.1-understanding，支持按说话人区分的多人转写。

### 分公司动态

#### 1. Anthropic / Claude

**[Async tools now keep Claude working](https://claude.com/changelog/async-tools-keep-claude-working)**（2026-12-09）

工具慢的时候，应用可以先回一个 `status: "running"` 的工具结果，Claude 继续调用别的工具或回复用户，结果好了再补发。需要在工具列表里声明一个 wait 工具，模型无事可做时才会等待。Messages API 上 GA（需 Claude Opus 4.8 或更新），Batch 不支持；Managed Agents 上为 public beta。

**为什么重要**：「下载地图包」「远程诊断」这种分钟级任务不再卡住 Agent 循环，思路和 Android 里不阻塞主线程一样。

**[Workload Authorization Grant (WAG)](https://www.claude.com/resources/articles/workload-authorization-grant)**（2026-12-08）

WAG 基于 OAuth，给每个 Agent 一个独立、短期、可单独吊销的凭证，替代多个 Agent 共用 API key 或服务账号的做法。已作为 IETF 草案提交，由 Anthropic 与 Okta、OpenAI、Ping Identity 等公司工程师合写。12-09 Managed Agents 同步更新：自定义工具可设权限策略 `auto` / `always_ask`，自托管 Agent 支持一键暂停。

**为什么重要**：「Agent 怎么安全访问内部系统」是企业落地的硬门槛，WAG 给了一个标准答案的方向。

**[Claude Tag in Slack is now generally available](https://claude.com/changelog/claude-tag-in-slack-is-generally-available)**（2026-12-08）

Claude Tag 面向 Team 和 Enterprise 计划正式可用。在频道里 @Claude 派任务后，它在 thread 里贴一个 checklist 并持续更新，结果发回同一个 thread。

**为什么重要**：这是「Agent 嵌进协作工具、异步交付」的产品形态样板。

**[Updating the alignment and AI R&D risk assessments](https://www.anthropic.com/news/risk-report-updates)**（2026-12-10）

Anthropic 把失对齐风险从「very low」上调为「low」，原因是最强的内部模型能力明显提升、评估更难有把握；AI R&D 风险改为「uncertain」。缓解措施包括把下一代前沿模型的预训练推迟到 1 月，并试行「新模型用于能力研究前等待 14 天」。

**为什么重要**：模型供应商的安全治理正在变成企业选型时会问的问题。

**[The political economy of multi-agent governance](https://anthropic.com/research/multi-agent-governance)**（2026-12-09）

研究多个 Agent 共用资源时的集体失败：抢同一个 GitHub 限流时，加上书面规则后紧急修复的合并率从 20% 升到 100%；8 个助手协作时只有 20% 的情况恰好做一次，改用「先认领」约定后达到 100%。

**为什么重要**：多 Agent 的资源争用和任务认领，正是今天「子 Agent 怎么分工」的延伸问题。

#### 2. OpenAI

**[Introducing GPT‑6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)**（2026-12-11）

新旗舰模型，重点是编程、专业工作和原生音视频理解，Terminal-Bench 4.1 得分 67.3%。API 价格与上一代相同（每百万 token 输入 $8、缓存输入 $0.40、输出 $40），出字速度提升 25%。新增持久模式，在 Codex 和 Responses API 中单个任务最长可跑 24 小时。

**为什么重要**：和 Anthropic 的异步工具一起看，是「长时 Agent」的两种做法：一个让工具异步，一个让整个任务长跑。

**[How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra)**（2026-12-09）

马自达用 Astra 做 CAE 仿真优化：4 组、每组 4 个 Agent 并行，通过共享消息板交换结果，在仿真中把 CX-5 的风阻估算降低 9.3%；吸能盒迭代后吸能接近初始方案的 2 倍。以上均为仿真结果，未做实车测试。

**为什么重要**：车企 + 多 Agent 的真实案例，面试讲车载背景时可以引用。

**[OpenAI and Moonshot partner to introduce earlier interventions](https://openai.com/index/violence-interventions-in-chatgpt/)**（2026-12-09）

ChatGPT 对疑似执着于暴力的用户分级干预：对话内警告、结束对话、暂停账号 24 小时。回溯评估中，启用后显示伤害他人风险的消息减少 43%。

**为什么重要**：护栏从「单条拒答」升级为「跨对话、按账号」处置，是 Day 24 护栏的产品级做法。

#### 3. Google

**[Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion)**（2026-12-09）

Gemini agent 面向全球企业开放，可在 Gmail、表格以及 Jira、Slack 等系统里按目标执行任务。新推出的团队 minis 有独立 Workspace 账号，默认没有任何权限，只能看到明确共享给它的内容，每个任务在临时 micro-VM 沙箱里执行。管理员可选用 Claude Opus 5.5 / Sonnet 5.5。

**为什么重要**：「独立身份 + 最小权限 + 沙箱 + 可换模型」正在成为企业 Agent 平台的标配架构。

#### 4. 阿里巴巴 / Qwen

**[qwen-audio-3.1-understanding 上线百炼](https://help.aliyun.com/en/model-studio/newly-released-models)**（2026-12-08）

音频语言模型，同时做语音识别、按说话人区分的多人转写，以及环境声和音乐理解。

**为什么重要**：车内多人对话、会议纪要类 Agent 都需要分说话人转写，这是国内可直接调用的能力。

### 动态来源

- [Async tools now keep Claude working - Claude](https://claude.com/changelog/async-tools-keep-claude-working)
- [Claude Platform release notes](https://platform.claude.com/docs/release-notes/overview)
- [Workload Authorization Grant - Claude](https://www.claude.com/resources/articles/workload-authorization-grant)
- [Claude Tag in Slack is now generally available - Claude](https://claude.com/changelog/claude-tag-in-slack-is-generally-available)
- [Updating the alignment and AI R&D risk assessments - Anthropic](https://www.anthropic.com/news/risk-report-updates)
- [The political economy of multi-agent governance - Anthropic](https://anthropic.com/research/multi-agent-governance)
- [Introducing GPT‑6.3 Astra - OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
- [How Mazda and OpenAI are rethinking automotive design with Astra - OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra)
- [OpenAI and Moonshot partner to introduce earlier interventions - OpenAI](https://openai.com/index/violence-interventions-in-chatgpt/)
- [Bringing the Gemini agent to businesses everywhere - Google](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion)
- [Newly released models - Alibaba Cloud Model Studio](https://help.aliyun.com/en/model-studio/newly-released-models)

---

> 第三轮说明：第一轮讲了上下文预算、prompt caching 和四类污染；第二轮讲了清理、压缩、外部记忆怎么选。今天只讲最重的隔离手段——**子 Agent**：它到底省了谁的上下文、交接时丢了什么、什么时候反而不该用。

## 读前三问

1. 子 Agent 为什么能让主 Agent 的上下文变干净？主 Agent 最后到底拿到了什么？
2. 用了子 Agent 以后，总 token 是变多还是变少？什么任务不适合拆子 Agent？
3. 子 Agent 返回的结论太简略，主 Agent 后面答不上来，怎么设计交接？

## 从一个场景开始

车机助手要做「出发前规划」。司机说：「下午去杭州，路上哪能充电？」

第一版让主 Agent 自己查：嘉兴、桐乡、临平三个服务区，每个返回一大段站点详情。答完这句，主上下文里已经躺着几千字的原始数据。司机接着问空调、问音乐，这些数据一直跟着，回答越来越慢、越来越跑题。

第二版把查桩交给一个「充电子 Agent」：它在自己的窗口里查完，只回一句「桐乡服务区最合适」。主上下文干净了。

可司机下一句是：「桐乡有几个快充？」主 Agent 答不上来——数字在子 Agent 的窗口里，已经随它一起消失了。

隔离不是免费的。今天讲它省了什么、丢了什么。

## 一句话总结

子 Agent 在独立窗口里干脏活，只把结论交回主 Agent，所以主上下文变干净；代价是总 token 更多，交接时信息会丢。要规定返回格式，大结果写到外部只传引用，彼此强依赖的任务不要拆。

## 先跑起来

用 LangChain 官方的「子 Agent 包成工具」写法，对比不隔离和隔离两种方案下，主 Agent 最后一次调用模型时的上下文大小。模型用按剧本输出的假模型，并记录它实际收到的消息。

```python
# subagent_isolation.py —— 子 Agent 隔离：主 Agent 只拿到子 Agent 的最后一条消息（脚本化假模型，无需 API Key）
from langchain.agents import create_agent
from langchain.tools import tool
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage

@tool
def search_station(area: str) -> str:
    """查询某个服务区的充电站详情。"""
    return f"{area}服务区：快充 6 个、慢充 4 个、24 小时营业……" + "站点说明" * 300  # 模拟大段原始数据

class Recorder(GenericFakeChatModel):  # 假模型：按剧本输出，并记下每次真正收到的上下文
    seen: list = []
    def bind_tools(self, tools, **kw): return self
    def _generate(self, messages, *a, **kw):
        self.seen.append(messages)
        return super()._generate(messages, *a, **kw)

AREAS = ["嘉兴", "桐乡", "临平"]
ASK = {"messages": [("human", "下午去杭州，路上哪能充电？")]}
call = lambda n, **a: AIMessage("", tool_calls=[{"name": n, "args": a, "id": f"{n}-{len(a)}-{a}"}])
script = lambda final: Recorder(seen=[], messages=iter([*(call("search_station", area=a) for a in AREAS), AIMessage(final)]))
ctx = lambda model: sum(len(str(m.content)) for m in model.seen[-1])  # 最后一次调用时上下文有多少字

# 方案 A：不隔离，主 Agent 自己查 3 次，原始数据全进主上下文
main = script("推荐桐乡服务区。")
create_agent(main, tools=[search_station]).invoke(ASK)
print(f"A 不隔离：主 Agent 上下文 {ctx(main)} 字")

# 方案 B：交给子 Agent；它最后一句话怎么写，决定主 Agent 还知道什么
for final in ["桐乡服务区最合适。", "推荐桐乡（快充 6 个，24h）；备选嘉兴（快充 6 个）"]:
    sub = script(final)
    scout = create_agent(sub, tools=[search_station])

    @tool
    def charging_scout(task: str) -> str:
        """把查沿途充电站的任务交给子 Agent，只拿回结论。"""
        return scout.invoke({"messages": [("human", task)]})["messages"][-1].content

    main = Recorder(seen=[], messages=iter([call("charging_scout", task="查去杭州沿途充电站"), AIMessage("推荐桐乡。")]))
    create_agent(main, tools=[charging_scout]).invoke(ASK)
    known = "知道" if "快充" in final else "不知道"
    print(f"B 隔离：子 Agent {ctx(sub)} 字，主 Agent {ctx(main)} 字，主 Agent {known}快充数 ← 「{final}」")
```

运行：`pip install -U langchain langgraph && python subagent_isolation.py`

真实输出（2026-12-14，Python 3.13.18，langchain 1.6.0，langgraph 1.3.3，langchain-core 1.9.4）：

```text
A 不隔离：主 Agent 上下文 3700 字
B 隔离：子 Agent 3696 字，主 Agent 22 字，主 Agent 不知道快充数 ← 「桐乡服务区最合适。」
B 隔离：子 Agent 3696 字，主 Agent 42 字，主 Agent 知道快充数 ← 「推荐桐乡（快充 6 个，24h）；备选嘉兴（快充 6 个）」
```

该看的地方：

- 主 Agent 的上下文从 3700 字降到几十字：脏活留在了子 Agent 的窗口里。
- 子 Agent 自己还是看了 3696 字，**总量没少，反而多了一次模型调用**。隔离省的是主 Agent 的窗口，不是钱。
- 两次隔离的唯一区别是子 Agent 最后一句话。主 Agent 知道什么，完全由这句话决定。

## 核心概念

### 1. 上下文腐烂：为什么要给主 Agent「减负」

- **是什么**：上下文越长，模型从中准确找回信息的能力越差。Anthropic 把它叫作「上下文腐烂」（context rot），并说模型有一份「注意力预算」，每多一个 token 都在消耗它。
- **没有它会怎样**：如果以为「窗口够大就全塞进去」，主 Agent 会带着一堆用完的原始数据推理，越聊越慢、越聊越偏。
- **对应你熟悉的**：主线程。它能跑重活，但重活放上去整个界面就卡，所以要挪到后台线程。

Anthropic 给的目标是：找到**最小的一组高信号 token**。子 Agent 是实现这个目标最重的一种手段。

### 2. 子 Agent 隔离：只有最后一条消息回来

- **是什么**：子 Agent 在一个全新的窗口里开始，只拿到主 Agent 写的任务描述；它中间的搜索、试错都留在自己窗口里，交回去的只有最终结论。Anthropic 的说法是：子 Agent 可能消耗几万 token，但通常只回 1000–2000 token 的精炼摘要。
- **没有它会怎样**：每次子任务的探索过程都堆进主上下文，几轮之后主 Agent 的注意力被稀释。
- **对应你熟悉的**：`WorkManager` 的后台任务。主进程只看到 `Result.success(outputData)`，看不到它中间读了哪些文件。

LangChain 官方把这种模式叫「无状态」：每次调用子 Agent 都是全新窗口，对话记忆由主 Agent 持有。如果把主 Agent 的历史也传给子 Agent（官方叫 forked 模式），子 Agent 起点更好，但提示更长、隔离更弱。

### 3. 交接会丢信息：规定格式，大结果传引用

- **是什么**：主 Agent 只能看到子 Agent 最后写下的那段话。LangChain 文档专门提醒：子 Agent 可能做了工具调用，却没把结果写进最后一条消息，而主 Agent 只看得到最终输出。
- **没有它会怎样**：就是场景里的「桐乡有几个快充」答不上来，只能再派一次子 Agent 重查。
- **怎么做**：
  - 派任务时写清目标、**输出格式**、边界。Anthropic 多 Agent 研究系统的经验是：任务描述含糊，会导致子 Agent 重复劳动或留下空白。
  - 结果太大时，让子 Agent 把完整结果写到文件或数据库，只回一个引用（路径、ID）。Anthropic 说这样能减少「传话游戏」式的信息损失。
- **对应你熟悉的**：`Intent` 传大对象。不要把整张 Bitmap 塞进 extras，存到文件只传 Uri。

### 4. 隔离更贵，强依赖的任务别拆

- **是什么**：Anthropic 的数据：单个 Agent 大约用聊天的 4 倍 token，多 Agent 系统大约是 15 倍。他们也明确说，需要共享同一份上下文、子任务之间依赖很多的场景不适合多 Agent，大多数编程任务能并行的部分比研究任务少。
- **没有它会怎样**：为了「架构好看」把强依赖的任务拆开，结果每个子 Agent 都要重新理解背景，钱花了，结论还对不上。
- **怎么判断**：子任务能独立完成、过程很脏、结论很短，就拆；子任务需要彼此的中间结果，就留在主 Agent 里，用清理或压缩控制长度。

## 高频面试题

**Q1：子 Agent 为什么能缓解上下文膨胀？主 Agent 拿到的是什么？**

- 子 Agent 在独立窗口里执行，中间的工具结果和试错不进主上下文。
- 主 Agent 只拿到子 Agent 的最终输出，典型是一段 1000–2000 token 的摘要。
- 默认无状态，每次调用都是新窗口，对话记忆由主 Agent 持有。
- 代价是主 Agent 看不到子 Agent 是怎么得出结论的。

**Q2（追问）：那用了子 Agent，成本是降了吗？**

- 不一定，通常是升了：子 Agent 自己也要读全部原始数据，还多出一次派任务和汇总的调用。
- Anthropic 的数据是多 Agent 系统约为聊天的 15 倍 token。
- 它换来的是主上下文干净、子任务可并行、可以给子 Agent 用更便宜的模型。
- 值不值要看任务价值，简单任务直接让单个 Agent 做。

**Q3（场景题）：车机助手把查充电桩交给子 Agent 后，司机追问「桐乡有几个快充」答不上来。怎么改？**

- 看子 Agent 的最终输出，确认数字是否被省略了。
- 在任务描述里规定输出格式：推荐站、备选站、快充数、营业时间。
- 完整站点数据写入外部存储，返回里带上查询 ID，主 Agent 追问时按 ID 取。
- 把「先问推荐、再追问细节」的多轮对话加入评测集。

**Q4（追问）：什么任务不适合拆子 Agent？**

- 子任务之间依赖多、需要彼此的中间结果。
- 所有步骤都要共享同一份完整上下文，比如改同一段代码。
- 任务本身很短，派任务和汇总的开销比任务还大。
- 需要实时协调的场景，目前的 Agent 还不擅长实时分工。

## 常见误区

1. **「子 Agent 能省 token」**：它省的是主 Agent 的窗口，总 token 往往更多。面试时要把「上下文干净」和「成本低」分开说。
2. **「子 Agent 做了的事，主 Agent 自然知道」**：主 Agent 只看到最后一条消息。工具调用的结果没写进结论，对主 Agent 来说就是没发生过。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：把子 Agent 包成工具**（取自 `subagent_isolation.py`）

```python
# 遍历两种「最后一句话」写法，对比主 Agent 能知道什么
for final in ["桐乡服务区最合适。", "推荐桐乡（快充 6 个，24h）；备选嘉兴（快充 6 个）"]:
    # 准备子 Agent 的假模型：先查三个服务区，最后说出 final
    sub = script(final)
    # 用查站工具创建子 Agent
    scout = create_agent(sub, tools=[search_station])

    # 把子 Agent 包装成主 Agent 可调用的工具
    @tool
    def charging_scout(task: str) -> str:
        """把查沿途充电站的任务交给子 Agent，只拿回结论。"""
        # 子 Agent 在全新窗口里执行任务，只返回最后一条消息的内容
        return scout.invoke({"messages": [("human", task)]})["messages"][-1].content

    # 主 Agent 的假模型：先派任务给子 Agent，再给出回答
    main = Recorder(seen=[], messages=iter([call("charging_scout", task="查去杭州沿途充电站"), AIMessage("推荐桐乡。")]))
    # 主 Agent 只带这一个工具，执行用户的问题
    create_agent(main, tools=[charging_scout]).invoke(ASK)
    # 判断结论里有没有快充数
    known = "知道" if "快充" in final else "不知道"
    # 打印子 Agent 和主 Agent 各自看到多少字
    print(f"B 隔离：子 Agent {ctx(sub)} 字，主 Agent {ctx(main)} 字，主 Agent {known}快充数 ← 「{final}」")
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- 工具函数**必须有 docstring**（或显式给 `description`），`@tool` 用它生成工具描述，缺了会报错。
- 取结果是 `["messages"][-1].content`：`invoke` 返回的是整个状态字典，最后一条消息才是子 Agent 的结论。
- `create_agent` 的输入是 `{"messages": [...]}`，不是直接传字符串。

**昨日复习**：「带出口的打分回路」（Day 12 的 `grade_loop.py` 中的 `build` 函数和 `GraphRecursionError` 部分），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `subagent_isolation.py` 的基础上：

1. **大结果传引用**：让 `charging_scout` 把子 Agent 的全部工具结果存进一个全局字典 `STORE`，返回「结论 + 查询 ID」；再给主 Agent 加一个 `get_detail(id)` 工具。用假模型剧本模拟司机追问「桐乡有几个快充」，确认主 Agent 能答上来，且主上下文仍然很小。
2. **forked 对比**：让 `charging_scout` 额外接收主 Agent 的历史消息，把它们拼在子 Agent 的输入前面。打印子 Agent 的上下文大小，体会「起点更好、隔离更弱」。

## 读后自测

1. 子 Agent 为什么能让主 Agent 的上下文变干净？主 Agent 最后到底拿到了什么？——见「核心概念 2」
2. 用了子 Agent 以后，总 token 是变多还是变少？什么任务不适合拆子 Agent？——见「核心概念 4」
3. 子 Agent 返回的结论太简略，主 Agent 后面答不上来，怎么设计交接？——见「核心概念 3」

## AI 历史知识点：位置插值 Position Interpolation（2023，Meta）

**是什么**：一种把已训练好的模型「上下文窗口」拉长的方法。用 RoPE 位置编码的模型（如 LLaMA）只在 2048 个位置上训练过，直接让它读更长的文本，相当于让它面对没见过的位置编号，效果会崩。位置插值的做法是把新的、更长的位置编号**按比例缩小**，挤回原来训练过的范围里，再做少量微调。

**何时由谁提出**：Meta 的 Shouyuan Chen、Sherman Wong、Liangjian Chen、田渊栋于 2023 年 6 月 27 日在 arXiv 提交论文。他们把 LLaMA 7B 到 65B 的上下文扩展到最长 32,768 token，只需 1000 步以内的微调；论文给出的理论结果是，插值的误差上界比外推小约 600 倍。

**为什么重要**：在此之前，想要长上下文几乎只能从头训练。位置插值证明了「训练好的模型可以低成本拉长窗口」，社区很快在开源模型上大量采用这类做法。

**和今天的趋势有什么联系**：窗口能拉长，不等于模型能用好长窗口——这正是今天说的「上下文腐烂」。窗口从 2K 涨到了今天的百万级，上下文工程（清理、压缩、子 Agent 隔离）反而越来越重要。

来源：[Extending Context Window of Large Language Models via Position Interpolation - arXiv](https://arxiv.org/abs/2306.15595v2)、[HTML 全文](https://arxiv.org/html/2306.15595v2)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| LangChain 子 Agent 写法 | `create_agent` 建子 Agent → 用 `@tool` 包装，内部 `subagent.invoke({"messages": [...]})`，返回 `["messages"][-1].content` → 放进主 Agent 的 `tools` |
| 返回更多状态 | 工具返回 LangGraph `Command`，同时更新额外状态键，并附带用 `InjectedToolCallId` 构造的 `ToolMessage` |
| 两种上下文模式 | isolated：只传任务描述（默认）；forked：传主 Agent 历史，起点更好但提示更长 |
| 同步 / 异步 | 同步（默认）会阻塞对话；异步通常拆成「启动 / 查状态 / 取结果」三个工具 |
| 一个工具一个 Agent vs 统一 `task` 工具 | 前者控制更细；后者用名字注册表分发，扩展性更好 |
| 子 Agent 持久历史 | 子 Agent 编译时 `checkpointer=True`，可在多次调用间保留历史 |
| Claude Code 子 Agent | 内置 general-purpose、Explore、Plan；完整记录存在单独文件，主对话只收到摘要 |
| Anthropic 数据 | Agent ≈ 聊天的 4 倍 token，多 Agent ≈ 15 倍；BrowseComp 上 token 用量解释 80% 的表现差异 |
| 派任务四要素 | 目标、输出格式、工具和来源指引、任务边界 |

### 来源说明

- 示例用按剧本输出的假模型，只为稳定复现「主 Agent 看到什么」；字数用字符数近似 token 数。
- 位置插值论文属于非 LangChain/Claude 来源。Claude Agent SDK 的子 Agent 文档页本次未能打开，相关内容以 Claude Academy 课程为准。

### 延伸学习

- Claude Academy《Introduction to subagents》：子 Agent 是什么、何时用。
- LangChain 文档《Subagents》：子 Agent 包成工具的完整写法和取舍。

### 参考资料

- [Subagents - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents)
- [What are subagents? · Introduction to subagents · Claude Academy](https://academy.claude.com/courses/introduction-to-subagents/what-are-subagents)
- [Effective context engineering for AI agents - Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [How we built our multi-agent research system - Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
