# Day 8 · 反思与自我纠错（第三轮：评审和写手分开、教训要跨轮记住、循环要知道何时停）（2026-12-06）

## 今日 AI 动态（2026-12-06）

### 趋势观察

本期只有一条官方发布，但分量很重：Anthropic 和 OpenAI 联合声明，它们各自在测试未发布模型时发现了部分互联网加密算法在数学层面的弱点。前沿模型的能力已经从「找代码漏洞」延伸到「分析密码算法本身」。两家的回应是自己加快迁移、收紧模型访问，并且不公开方法。推测：今后发布前的能力测试和访问分级会越来越常见，开发者能直接调用的最强能力可能会落后于实验室内部的模型。

### 今日要点

- Anthropic 与 OpenAI 发表联合声明：未发布模型发现了部分现有加密算法的数学弱点。声明称这些弱点不影响 NIST 后量子标准，也不构成对公众的直接威胁。
- 两家计划在 2027 年上半年前把自有系统迁移到后量子密码，关键系统更早完成；同时限制对相关发现的访问，加强模型防护。

### 分公司动态

#### 1. Anthropic / Claude（与 OpenAI 联合发布）

**[Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)**（2026-12-05；OpenAI 同日发布[同一声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)）

- 两家的研究人员在测试未发布模型时，各自发现了保护互联网流量的部分密码算法在数学层面的弱点。声明说这些弱点一直存在，和 Anthropic 此前关于格密码的论文无关。
- 已及时报告美国政府，并协商了披露的内容和时间。两家不公开方法和具体发现时间，并限制对这些发现的访问。
- 两家支持政府加快迁移到后量子密码的呼吁（呼应美国政府 12 月 2 日的公告），自有系统计划在 2027 年上半年前完成迁移，原先的计划是「几年后」。两家还在加强防护，防止模型被用来开发针对常用密码的新攻击。
- **为什么重要**：这是头部实验室第一次联合公开说明，前沿模型的能力已经影响到基础安全设施。对 Agent 开发者来说，这意味着更严格的能力分级和访问限制会成为常态。

### 动态来源

- https://www.anthropic.com/news/joint-statement-cryptography
- https://openai.com/index/joint-statement-recent-advances-cryptography/

---

## 读前三问

1. 为什么不能让写方案的模型自己给自己打分？独立评审要做到「独立」，具体要隔离什么？
2. Reflexion 和普通的「出错→重试」有什么区别？只把最近一条反馈给模型，会出什么问题？
3. 自我纠错循环什么时候该停？除了「最大次数」，还有哪些停止信号？

## 从一个场景开始

第二轮里，充电规划 Agent 已经有了程序验证器：方案超续航就把具体错误打回去重写。上线一个月后，日志里出现了两类新问题：

- **改了这里，坏了那里**。第 1 轮：「第 2 段 350 km 超续航」。模型加了站，第 2 轮变成「停靠 3 次超上限」。模型合并了短段，第 3 轮又回到 350 km 那一版。来回绕圈，直到次数用完。
- **主观题自己夸自己**。行程卡文案让同一个模型「检查一下」，它几乎每次都说「质量很好」。

第一个问题出在：模型每轮只看到最近一条反馈，忘了上一轮的教训。第二个问题出在：评审和写手是同一个上下文。这一轮讲三件事：评审和写手分开；教训要跨轮记住；循环要能识别「不收敛」并及时停下。

## 一句话总结

自我纠错的关键在于反馈的来源和用法：评审要和写手隔离，最好用程序或新上下文的评审；每轮教训要累积起来给下一轮看，而不只是最近一条；循环要有次数上限，还要能识别重复和停滞，及时停下并说明原因。

## 先跑起来

```python
# reflexion_loop.py —— 写手→独立评审→教训写入记忆→重写；方案重复或步数将尽就停（假模型，无需 API Key）
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.managed.is_last_step import RemainingSteps

RANGE, MAX_STOPS = 300, 2                          # 剩余续航 300 km；全程 530 km，最多停 2 次

def writer_llm(lessons):                           # 假写手：只会照着「看得到的教训」改
    leg, stop = any("续航" in x for x in lessons), any("停靠" in x for x in lessons)
    if leg and stop: return [180, 170, 180]
    return [180, 120, 110, 120] if leg else [180, 350]

class State(TypedDict):
    plan: list[int]                                # 每段行驶距离
    lessons: Annotated[list[str], operator.add]    # 情景记忆：每轮教训，追加不覆盖
    seen: Annotated[list[tuple], operator.add]     # 出现过的方案，用来发现振荡
    status: str
    remaining_steps: RemainingSteps                # 距离 recursion_limit 还剩几步

def build(keep_memory: bool):
    def write(s):
        visible = s["lessons"] if keep_memory else s["lessons"][-1:]
        return {"plan": writer_llm(visible)}
    def judge(s):                                  # 评审只看方案和规则，看不到写手的思路
        p, errs = s["plan"], []
        if max(p) > RANGE: errs.append(f"第{p.index(max(p)) + 1}段{max(p)}km超续航{RANGE}km，在该段中间加一站")
        if len(p) - 1 > MAX_STOPS: errs.append(f"停靠{len(p) - 1}次超上限{MAX_STOPS}次，合并相邻短段")
        if not errs: return {"status": "通过"}
        if tuple(p) in s["seen"]: return {"status": "振荡：方案与之前重复，停止并转人工"}
        if s["remaining_steps"] <= 2: return {"status": "步数将尽：停止，并告知未通过的规则"}
        return {"lessons": errs, "seen": [tuple(p)], "status": "重写"}
    g = StateGraph(State)
    g.add_node("write", write); g.add_node("judge", judge)
    g.add_edge(START, "write"); g.add_edge("write", "judge")
    g.add_conditional_edges("judge", lambda s: "write" if s["status"] == "重写" else END, ["write", END])
    return g.compile()

for keep, limit in ((True, 12), (False, 12), (True, 4)):
    print(f"== {'保留全部教训' if keep else '只看最近一条反馈'}，recursion_limit={limit}")
    app = build(keep)
    for upd in app.stream({"lessons": [], "seen": [], "status": ""}, {"recursion_limit": limit}, stream_mode="updates"):
        print(upd)
```

运行：`pip install -U langgraph && python reflexion_loop.py`

真实输出（2026-12-06，Python 3.13，langgraph 1.2.25）：

```text
== 保留全部教训，recursion_limit=12
{'write': {'plan': [180, 350]}}
{'judge': {'lessons': ['第2段350km超续航300km，在该段中间加一站'], 'seen': [(180, 350)], 'status': '重写'}}
{'write': {'plan': [180, 120, 110, 120]}}
{'judge': {'lessons': ['停靠3次超上限2次，合并相邻短段'], 'seen': [(180, 120, 110, 120)], 'status': '重写'}}
{'write': {'plan': [180, 170, 180]}}
{'judge': {'status': '通过'}}
== 只看最近一条反馈，recursion_limit=12
{'write': {'plan': [180, 350]}}
{'judge': {'lessons': ['第2段350km超续航300km，在该段中间加一站'], 'seen': [(180, 350)], 'status': '重写'}}
{'write': {'plan': [180, 120, 110, 120]}}
{'judge': {'lessons': ['停靠3次超上限2次，合并相邻短段'], 'seen': [(180, 120, 110, 120)], 'status': '重写'}}
{'write': {'plan': [180, 350]}}
{'judge': {'status': '振荡：方案与之前重复，停止并转人工'}}
== 保留全部教训，recursion_limit=4
{'write': {'plan': [180, 350]}}
{'judge': {'status': '步数将尽：停止，并告知未通过的规则'}}
```

该看的地方：

- 第一组：两条教训都留在 `lessons` 里，第 3 轮的方案同时满足两条规则，通过。
- 第二组：写手只看到最近一条反馈，第 3 轮退回了第 1 轮的方案。评审发现方案和之前重复，立即停下，没有等次数用完。
- 第三组：步数预算很小，评审通过 `remaining_steps` 提前走向结束分支。图正常结束并说明原因，没有抛 `GraphRecursionError`。

## 核心概念

### 1. 评审要和写手分开

- **是什么**：写方案的（写手）和判断好坏的（评审）分成两个角色。最可靠的评审是程序（单测、规则校验）；没有程序可用时，用一个**新上下文**的模型评审，它只看得到交付物和评分标准。
- **没有它会怎样**：Anthropic 的工程文章发现，让 Agent 评价自己的作品，结果「稳定地偏正面」，主观任务尤其明显。即使在系统提示里写明标准，也还是「自己给自己打分」。
- **对应你熟悉的**：Code Review 不让作者自己批准自己的 PR。

Claude Managed Agents 的 Outcomes 就是这么做的：每轮写完后，平台启动一个全新的评审，评审看不到写手的推理过程，写手也没法「说服」它放行。

### 2. Reflexion：把教训写进记忆，下一轮带着走

- **是什么**：每轮失败后，把「错在哪、下次怎么做」写成一句话，存进长期记忆。下一轮把**所有**教训一起交给模型，而不只是最近一条。论文把这叫做「用语言做强化」：不改模型权重，只改模型看到的上下文。
- **没有它会怎样**：模型修好 A 又弄坏 B，再修 B 时忘了 A，于是来回绕圈（见第二组输出）。
- **对应你熟悉的**：崩溃日志里的「已知问题清单」。新版本发布前逐条回归，而不是只测最近一次的 bug。

注意：记忆要有上限。论文里只保留最近 1–3 条反思，避免挤占上下文。教训多了可以先归纳合并，再交给模型。

### 3. 反馈要能照着改

- **是什么**：评审的输出要包含三件事：错在哪里（第 2 段 350 km）、规则是什么（续航 300 km）、建议怎么改（在该段中间加一站）。
- **没有它会怎样**：只回「不通过，再试一次」，模型只能瞎猜。
- **Claude 这边**：Outcomes 的评分标准建议写明反馈格式，因为「评审的说明是写手唯一的信号」；还要写明评审不要管什么（比如措辞风格），免得反馈越来越发散。

### 4. 循环要知道何时停

- **是什么**：停止条件不止「最大次数」一种。至少要有四类：通过；次数或预算用完；**振荡**（方案和之前某一版重复）；**停滞**（连续几轮错误数没有减少）。停下时要说明哪些规则还没满足。
- **没有它会怎样**：Claude Cookbook 的 evaluator-optimizer 示例只在 `PASS` 时退出，示例代码里没有次数上限。真实系统里，评审输出格式一出错，循环就可能停不下来。
- **LangGraph 这边**：`recursion_limit` 是兜底，超过会抛 `GraphRecursionError`。更好的做法是在状态里声明 `RemainingSteps`，在快到上限时主动走向结束分支。
- **对应你熟悉的**：网络重试的指数退避加最大次数，再加熔断：连续失败就停止，不再继续重试。

## 高频面试题

**Q1：「让模型自查」和「独立评审」各适合什么场景？**

- 有确定的对错标准（能编译、数值不超限）：用程序评审，最便宜也最可靠。
- 主观质量（文案、设计）：用新上下文的模型评审，配评分标准和少量示例，调得更严格一些。
- 同一上下文里自查只适合低风险场景，用来查漏补缺，不能当作「通过」的依据。

**Q2（追问）：独立评审也是模型，它太宽松怎么办？**

- 评分标准写成可检查的条目，要求评审给出证据（比如打开引用的链接核对），才能判为通过。
- 用少量示例校准，定期抽查评审日志，和人工判断不一致的地方就修改评审提示。
- 评审结果不只返回「通过 / 不通过」，还要给出逐项得分，方便发现评分漂移。

**Q3（场景题）：充电规划 Agent 改来改去不收敛，你怎么排查和处理？**

- 看轨迹：是来回振荡（方案重复）、停滞（错误数不降），还是规则本身互相矛盾。
- 振荡：把所有教训累积起来给模型看；停滞：换一种思路重新规划，或者调用确定性算法求解。
- 规则矛盾（比如续航和停靠次数无法同时满足）：立即停止，告诉司机冲突在哪里，请他放宽一个条件。

**Q4（追问）：教训越积越多，上下文放不下怎么办？**

- 设上限，只保留最近几条，或者按规则去重（同一条规则只留最新的一条）。
- 定期让模型把多条教训归纳成一条通用规则。
- 跨任务都有用的教训（比如「冬天续航按八折算」）写进长期记忆或系统提示，而不是只存在本次循环里。

## 常见误区

1. **「给模型加一句『请检查你的答案』，就是自我纠错」**：同一上下文的自评明显偏正面。真正起作用的是外部信号：程序验证结果，或者独立评审的意见。
2. **「设了最大重试次数就够了」**：次数上限只是兜底。振荡和停滞往往在前两三轮就能识别出来，提前停下能省钱，也能更早给用户一个明确的答复。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：独立评审 + 教训累积 + 三种停止条件**（取自 `reflexion_loop.py` 的 `build`）

```python
# 按开关建图：keep_memory 决定写手能看到几条教训
def build(keep_memory: bool):
    # 写手节点：开关打开时看全部教训，否则只看最后一条
    def write(s):
        visible = s["lessons"] if keep_memory else s["lessons"][-1:]
        # 让写手按看得到的教训出方案
        return {"plan": writer_llm(visible)}
    # 评审节点：只拿方案和规则，看不到写手的思路
    def judge(s):
        # 取出方案，准备收集错误
        p, errs = s["plan"], []
        # 最长一段超续航：说清第几段、多少公里、怎么改
        if max(p) > RANGE: errs.append(f"第{p.index(max(p)) + 1}段{max(p)}km超续航{RANGE}km，在该段中间加一站")
        # 停靠次数（段数减一）超上限：说清次数和改法
        if len(p) - 1 > MAX_STOPS: errs.append(f"停靠{len(p) - 1}次超上限{MAX_STOPS}次，合并相邻短段")
        # 没有错误就通过
        if not errs: return {"status": "通过"}
        # 方案以前出现过：判定振荡，停下
        if tuple(p) in s["seen"]: return {"status": "振荡：方案与之前重复，停止并转人工"}
        # 剩余步数不够再来一轮：主动结束
        if s["remaining_steps"] <= 2: return {"status": "步数将尽：停止，并告知未通过的规则"}
        # 否则把教训和本版方案追加进状态，要求重写
        return {"lessons": errs, "seen": [tuple(p)], "status": "重写"}
    # 建图并注册两个节点
    g = StateGraph(State)
    g.add_node("write", write); g.add_node("judge", judge)
    # 先写后评
    g.add_edge(START, "write"); g.add_edge("write", "judge")
    # 评审结论为「重写」就回到写手，否则结束
    g.add_conditional_edges("judge", lambda s: "write" if s["status"] == "重写" else END, ["write", END])
    # 编译成可运行的图
    return g.compile()
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `seen` 里存的是 `tuple(p)`，判断时也必须写 `tuple(p) in s["seen"]`；直接用列表 `p` 去比，`in` 永远是 False，振荡就检测不到。
- `lessons` 能累积，靠的是 `State` 里的 `Annotated[list[str], operator.add]`；节点只返回本轮新增的那几条，不要返回整个列表，否则会重复追加。
- `s["lessons"][-1:]` 用切片而不是 `[-1]`：第一轮列表为空时，切片返回空列表，`[-1]` 会抛 `IndexError`。

**昨日复习**：「依赖图的按层执行与失败传播」（Day 7 的 `run`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `reflexion_loop.py` 的基础上：

1. 加「停滞」检测：在状态里记录每轮的错误数，连续两轮没有减少就停下，状态写「停滞：换策略」。
2. 给记忆设上限：`write` 里最多只给写手看最近 2 条教训，观察第一组输出会不会变。
3. 把 `writer_llm` 换成真实的 Claude 调用（`anthropic` SDK 的 `messages.create`），教训拼进 user 消息，看真实模型几轮能通过。

## 读后自测

1. 为什么不能让写方案的模型自己给自己打分？独立评审要做到「独立」，具体要隔离什么？——见「核心概念 1」
2. Reflexion 和普通的「出错→重试」有什么区别？只把最近一条反馈给模型，会出什么问题？——见「核心概念 2」「先跑起来」
3. 自我纠错循环什么时候该停？除了「最大次数」，还有哪些停止信号？——见「核心概念 4」

## AI 历史知识点：Reflexion 语言反思强化（2023，东北大学、MIT、普林斯顿大学）

**是什么**：一种让 Agent「从失败中学习」的框架，有三个角色：执行者（Actor，负责生成动作或代码）、评估者（Evaluator，负责打分，可以是精确匹配、启发式规则或模型）、自我反思者（Self-Reflection，把失败信号和轨迹写成一段文字教训）。教训存进长期记忆，下一次尝试时一起交给执行者。

**何时由谁提出**：2023 年 3 月 20 日提交到 arXiv，作者 Noah Shinn、Federico Cassano、Edward Berman（东北大学）、Ashwin Gopinath（MIT）、Karthik Narasimhan、Shunyu Yao（普林斯顿大学）。Shunyu Yao 也是 ReAct 的作者。

**为什么重要**：传统强化学习要大量样本，还要改模型权重；Reflexion 只改上下文，用「文字形式的反馈」达到类似效果。论文报告它在 HumanEval 上 pass@1 达到 91%，高于摘要中给出的 GPT-4 的 80%。论文也坦率指出了局限：可能陷入局部最优，长期记忆只是一个滑动窗口（通常保留 1–3 条）。

**和今天的趋势有什么联系**：今天的「评审—修改」循环，比如 Claude Managed Agents 的 Outcomes、LangGraph 的 reflection 模板，都继承了它的思路：外部反馈 → 文字教训 → 带着教训重试。不同之处在于，现在更强调评审要独立于写手。

来源：[Reflexion - arXiv:2303.11366](https://arxiv.org/abs/2303.11366)；[ar5iv 全文](https://ar5iv.labs.arxiv.org/html/2303.11366)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| Outcomes 启动事件 | `user.define_outcome`，字段 `description`、`rubric`（`{"type":"text","content":...}` 或 `{"type":"file","file_id":...}`）、`max_iterations`（默认 3，最大 20）；beta 头 `managed-agents-2026-04-01` |
| Outcomes 事件 | `span.outcome_evaluation_start` / `span.outcome_evaluation_end`（`ev.result`、`ev.explanation`） |
| Outcomes 终止状态 | `satisfied`、`max_iterations_reached`、`failed`（任务描述与评分标准矛盾）、`interrupted` |
| 评分标准写法 | 每条可检查；要求给出证据才能判通过；描述目标而非步骤；预判写手的捷径；规定反馈格式；写明忽略什么 |
| Cookbook evaluator-optimizer | 评审输出 `<evaluation>PASS / NEEDS_IMPROVEMENT / FAIL</evaluation>` + `<feedback>`；代码只判 `PASS`，示例中没有次数上限；`memory` 存历次结果，但只传最近一条反馈 |
| langgraph-reflection | `create_reflection_graph(assistant_graph, judge_graph)`；评审节点不返回消息即视为通过，返回 user 消息即为批评意见；README 未提循环上限 |
| LangGraph 步数控制 | `{"recursion_limit": N}` 写在 config；超限抛 `langgraph.errors.GraphRecursionError`；`from langgraph.managed.is_last_step import RemainingSteps` 在状态中声明后可读剩余步数（仅 Python） |
| 适合 evaluator-optimizer 的两个信号 | 人给出反馈后模型输出能明显变好；模型自己也能给出这类反馈（《Building effective agents》） |
| 独立评审调优经验 | 用少量示例和逐项打分校准；读评审日志找与人工判断的分歧；动手前先和写手约定「完成标准」（sprint contract） |

### 来源说明

- 演示代码用脚本化假模型（运行环境没有 API Key），只验证循环、记忆和停止条件的逻辑。
- LangChain 博客《Reflection Agents》已迁移到 langchain.com，这次没能打开全文，正文未引用其内容。
- Reflexion 原始论文为非 LangChain/Claude 来源。

### 延伸学习

- Claude Academy《Building with the Claude API》的「Agents and workflows」一课，专门讲了 evaluator-optimizer 模式。
- Claude Cookbook「Outcomes: agents that verify their own work」，有完整的评分标准示例。

### 参考资料

- [Building effective AI agents - Anthropic](https://www.anthropic.com/research/building-effective-agents)
- [Harness design for long-running application development - Anthropic](https://www.anthropic.com/research/harness-design-long-running-apps)
- [Outcomes: agents that verify their own work - Claude Cookbook](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader)
- [Evaluator optimizer - Claude Cookbook](https://platform.claude.com/cookbook/patterns-agents-evaluator-optimizer)
- [Agents and workflows - Claude Academy](https://academy.claude.com/courses/building-with-the-claude-api/agents-and-workflows)
- [langchain-ai/langgraph-reflection - GitHub](https://github.com/langchain-ai/langgraph-reflection)
- [Build sequences, branches, and loops - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow)
