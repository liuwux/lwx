# Day 7 · 规划（第三轮：计划是依赖图——执行前校验、按层并行、失败只阻断下游）（2026-12-04）

## 今日 AI 动态（2026-12-04）

### 趋势观察

本期官方发布不多，但方向一致：都在补 Agent「跑起来之后」的工程能力。Google 让 Gemini API 可以在对话中途换指令、换工具，提示缓存不会失效。OpenAI 给 API 平台加了运维告警。Meta 则把个人 Agent 做成了一个随身硬件。推测：Agent 平台的竞争重点正在从「模型多强」转向「多步运行中怎么控、怎么监控、从哪个入口用」。

### 今日要点

- Gemini API 公开预览「对话中途指令」：在多步交互中可以插入系统级指令、增删工具，提示缓存不会失效。
- OpenAI API 平台新增 Health alerts：指标越过阈值时，通过已配置的通知渠道提醒。
- Meta 发布 Muse Charm：一个专门和个人 Agent「Muse」对话的口袋设备，售价 299 美元，仅在美国销售。

### 分公司动态

#### 1. OpenAI

**[API Changelog：Health alerts](https://developers.openai.com/api/docs/changelog)**（2026-12-03）

- OpenAI 平台新增 Health alerts：指标越过阈值或发生特定事件时，通过已配置的通知渠道提醒平台用户。
- 支持哪些指标、哪些渠道，changelog 里没有写明。
- **为什么重要**：线上 Agent 服务可以直接收到模型供应商一侧的异常告警，补上可观测性里「上游出问题」这一块。

#### 2. Google

**[Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-api-mid-conversation-updates/)**（2026-12-03）

- Interactions API（v1beta）公开预览：在 `user_input` 前插入 `system_input`，效力等同顶层系统指令，高于用户消息；多条指令冲突时以最新一条为准。
- 可以用 `added_tools` / `removed_tools` 在对话中途增删工具，目前只支持 function tools，不支持 MCP 工具。
- 不额外收费；之前的轮次仍可按缓存价格计费。支持全部 Gemini 4 模型。
- **为什么重要**：多步 Agent 可以按阶段切换指令和工具权限（比如「规划阶段只读，执行阶段才给写工具」），不必付出重算整段上下文的成本。

#### 3. Meta

**[Meet Muse Charm, the First Device Made Just for Your Muse](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/)**（2026-12-03）

- 口袋大小，专门用来和个人 AI Agent「Muse」对话：2 英寸 OLED 屏、指纹解锁、前后摄像头（只在用户要求时拍照），续航最长 24 小时。
- 内置 Verizon 5G 并含 12 个月服务，也能通过蓝牙连接 AI 眼镜或耳机。售价 299 美元，仅限美国 18 岁以上用户，首批限量发售。
- **为什么重要**：个人 Agent 正在从 App 走向专用硬件入口。「按键说话 + 摄像头」的交互方式，和车载语音助手的入口设计可以互相参考。

### 动态来源

- https://developers.openai.com/api/docs/changelog
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-api-mid-conversation-updates/
- https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/

---

## 读前三问

1. 为什么说复杂任务的计划应该是「依赖图」而不是「清单」？依赖图带来了什么好处？
2. 模型给出的计划，在执行之前要校验哪些东西？
3. 并行执行的几步里有一步失败了，其他步骤怎么办？在 LangGraph 里又会发生什么？

## 从一个场景开始

司机说：「明天去杭州出差，帮我安排一下。」

第二轮里，Agent 已经学会先列计划、给司机确认、存进状态。计划是一张清单：查天气 → 查充电桩 → 查酒店 → 约充电 → 订酒店 → 生成行程卡。

上线后出了两个问题：

- **慢**。六步依次执行，每步 1–2 秒，司机等了将近 10 秒。可「查天气」「查充电桩」「查酒店」互不相干，完全可以同时查。
- **一步失败，全盘作废**。酒店接口超时后，整个任务报错。其实充电桩早查好了，「约充电」也和酒店没有关系。

问题出在：清单只写了「顺序」，没写「谁依赖谁」。这一轮讲：把计划写成**依赖图**，执行前先校验，按层并行执行，失败时只阻断依赖它的下游步骤。

## 一句话总结

复杂计划要写成依赖图：每一步写明依赖哪些步骤。执行前用代码检查有没有环、工具和依赖是否存在；执行时没有依赖关系的步骤并行跑；某步失败时，只跳过依赖它的步骤，其余照常完成。

## 先跑起来

**文件 1：依赖图计划的校验与按层执行**（纯 Python）

```python
# dag_plan.py —— 计划=依赖图：先校验、再按层并行执行、失败只阻断下游（纯 Python，无需 API Key）
import asyncio
from graphlib import TopologicalSorter, CycleError

async def call(name, args):                       # 模拟工具：耗时 0.1 秒；酒店接口故意失败
    await asyncio.sleep(0.1)
    if name == "search_hotel": raise TimeoutError("酒店接口超时")
    return f"{name} ok"
TOOLS = {"weather", "find_charger", "search_hotel", "book_charger", "book_hotel", "make_card"}
PLAN = [  # 模型产出的计划：每步声明依赖 deps
    {"id": 1, "tool": "weather", "deps": []},
    {"id": 2, "tool": "find_charger", "deps": []},
    {"id": 3, "tool": "search_hotel", "deps": []},
    {"id": 4, "tool": "book_charger", "deps": [2]},
    {"id": 5, "tool": "book_hotel", "deps": [3]},
    {"id": 6, "tool": "make_card", "deps": [1, 4, 5]},
]

def validate(plan):                               # 执行前校验：工具存在、依赖存在、无环
    ids = {s["id"] for s in plan}
    for s in plan:
        if s["tool"] not in TOOLS: return f"步骤{s['id']}：未知工具 {s['tool']}"
        if set(s["deps"]) - ids: return f"步骤{s['id']}：依赖不存在 {set(s['deps']) - ids}"
    try: TopologicalSorter({s["id"]: s["deps"] for s in plan}).prepare()
    except CycleError as e: return f"有环：{e.args[1]}"

async def run(plan):
    if err := validate(plan): return print("计划被拒：", err)
    ts = TopologicalSorter({s["id"]: s["deps"] for s in plan}); ts.prepare()
    step, status, layer = {s["id"]: s for s in plan}, {}, 0
    while ts.is_active():
        ready = ts.get_ready(); layer += 1       # 这一层：依赖都已结束的步骤
        blocked = [i for i in ready if any(status[d] != "ok" for d in step[i]["deps"])]
        todo = [i for i in ready if i not in blocked]
        for i in blocked: status[i] = "skipped"  # 上游失败：不执行，记为跳过
        res = await asyncio.gather(*(call(step[i]["tool"], {}) for i in todo), return_exceptions=True)
        for i, r in zip(todo, res): status[i] = "error" if isinstance(r, Exception) else "ok"
        print(f"第{layer}层 并行{todo} 跳过{blocked} ->", {i: status[i] for i in ready})
        ts.done(*ready)
    return status

print(asyncio.run(run(PLAN)))
asyncio.run(run(PLAN[:5] + [{"id": 6, "tool": "make_card", "deps": [1, 6]}]))
asyncio.run(run(PLAN[:5] + [{"id": 6, "tool": "send_sms", "deps": [1]}]))
```

**文件 2：LangGraph 用 `Send` 动态扇出**

```python
# send_fanout.py —— LangGraph 动态扇出：Send 一项一个 worker，reducer 合并结果（无需 API Key）
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send

class State(TypedDict):
    stations: list[str]                                  # 规划节点给出的待查充电站
    results: Annotated[list[str], operator.add]          # 并行 worker 的结果：追加而非覆盖

def check(item: dict):                                   # worker：只收到自己那一项
    if item["station"] == "C站": raise TimeoutError("C站接口超时")
    return {"results": [f"{item['station']}：空闲 2"]}

def safe_check(item: dict):                              # 同一个 worker，失败转成结果
    try: return check(item)
    except Exception as e: return {"results": [f"{item['station']}：查询失败（{e}）"]}

def fan_out(state: State):                               # 一项一个 Send，数量运行时才知道
    return [Send("check", {"station": s}) for s in state["stations"]]

def build(worker):
    g = StateGraph(State)
    g.add_node("plan", lambda s: {"stations": ["A站", "B站", "C站"]})
    g.add_node("check", worker)
    g.add_node("summary", lambda s: print("汇总：", s["results"]) or {})
    g.add_edge(START, "plan")
    g.add_conditional_edges("plan", fan_out, ["check"])
    g.add_edge("check", "summary"); g.add_edge("summary", END)
    return g.compile()

try:
    build(check).invoke({"stations": [], "results": []})       # ① 一个分支抛异常
except TimeoutError as e:
    print("① 整图失败：", e)
build(safe_check).invoke({"stations": [], "results": []})      # ② 分支内兜底
```

运行：`python dag_plan.py`；`pip install -U langgraph && python send_fanout.py`

真实输出（2026-12-04，Python 3.13，langgraph 1.2.25）：

```text
第1层 并行[1, 2, 3] 跳过[] -> {1: 'ok', 2: 'ok', 3: 'error'}
第2层 并行[4] 跳过[5] -> {4: 'ok', 5: 'skipped'}
第3层 并行[] 跳过[6] -> {6: 'skipped'}
{1: 'ok', 2: 'ok', 3: 'error', 5: 'skipped', 4: 'ok', 6: 'skipped'}
计划被拒： 有环：[6, 6]
计划被拒： 步骤6：未知工具 send_sms
```

```text
① 整图失败： C站接口超时
汇总： ['A站：空闲 2', 'B站：空闲 2', 'C站：查询失败（C站接口超时）']
```

该看的地方：

- 文件 1 第 1 层：三个查询同时执行，总共只等了一次 0.1 秒。酒店查询失败后，只有「订酒店」(5) 和依赖它的「行程卡」(6) 被跳过，「约充电」(4) 照常完成。
- 后两次运行里，有环的计划和调用了不存在工具的计划，在执行之前就被拒绝了，一个工具都没调用。
- 文件 2 的 ①：三个并行分支中只有 C 站失败，但整张图都报错了，A、B 站的结果也没有进入状态；② 在分支内部把异常转成一条结果，汇总时三条都在。

## 核心概念

### 1. 计划 = 依赖图（DAG）

- **是什么**：计划里每一步都写明 `deps`，也就是它依赖哪些步骤。步骤是节点，依赖是边，不能有环，这就是 DAG（有向无环图）。
- **没有它会怎样**：清单只能按顺序一步一步执行，互不相干的步骤也要排队；一步失败时，也分不清哪些后续步骤真正受影响。
- **对应你熟悉的**：Gradle 的 task 依赖图——`assemble` 依赖 `compile`，互不依赖的 task 可以并行执行；Jetpack WorkManager 的 `beginWith(a, b).then(c)` 也是同样的思路。

LangChain 博客介绍的 LLMCompiler 就是这种思路：规划器直接输出带依赖的任务图，再由调度器把依赖已满足的任务并行派发出去。

### 2. 执行前校验：模型写计划，代码把关

- **是什么**：拿到计划后先用代码检查三件事：工具是否存在、依赖的步骤是否存在、图里有没有环。不合格就把错误信息退回给模型，让它重新规划。
- **没有它会怎样**：有环的计划会让调度器卡死或空转；调用不存在的工具，往往要执行到一半才报错，这时前面有副作用的步骤可能已经执行完了。
- **对应你熟悉的**：编译期检查和运行时崩溃的区别——能在编译期发现的问题，不要留到运行时。

Python 标准库的 `graphlib.TopologicalSorter` 可以直接检测环，`prepare()` 发现有环时会抛 `CycleError`。

### 3. 按层并行：依赖都满足了，就一起执行

- **是什么**：每一轮取出所有依赖都已完成的步骤（`get_ready()`），把它们并行执行，完成后标记为已完成（`done()`），再取下一层。
- **没有它会怎样**：总耗时等于每一步耗时之和。按层并行后，总耗时大致只取决于依赖链最长的那条路径。
- **Claude 这边**：模型可以在一次回复里发出多个 `tool_use`，也就是并行工具调用。官方文档说，执行顺序由你决定：只读的、互相独立的调用适合并行；有副作用、共享状态或有先后要求的调用，最好按顺序执行。所有 `tool_result` 要放在同一条 user 消息里一起返回。

### 4. 失败传播：只阻断下游

- **是什么**：某步失败后，它的所有下游步骤标记为 `skipped`，和它没有依赖关系的步骤照常执行。最后告诉用户：哪些完成了，哪些没做、为什么。
- **Claude 这边**：并行工具调用里，被跳过的调用也必须返回一个 `tool_result`，设置 `is_error: true`，并写明原因（例如「未执行：前置步骤失败」）。不能漏掉，否则下一次请求会报 400。
- **LangGraph 这边**：同一超步（superstep，同一轮一起执行的那批节点）是事务性的，只要有一个分支抛异常，整个超步的状态更新都不会生效。所以要么在分支内部捕获异常（文件 2 的 ②），要么给节点配 `RetryPolicy`。官方文档说明，配置了 checkpointer 时，成功的节点在恢复运行后不会重复执行。

### 5. 动态扇出：数量运行时才知道

- **是什么**：要查几个充电站，规划之后才知道。LangGraph 的做法是：条件边返回一组 `Send("check", {...})`，一项对应一个 worker 实例，每个 worker 只拿到自己那一项输入；结果通过 reducer（如 `operator.add`）追加合并。
- **没有它会怎样**：只能事先写死固定数量的分支，或者在一个节点里用循环依次查询，失去并行的好处。
- **对应你熟悉的**：Kotlin 协程里的 `items.map { async { query(it) } }.awaitAll()`。

## 高频面试题

**Q1：ReAct、Plan-and-Execute、LLMCompiler 式的依赖图规划，怎么选？**

- 步骤少、每一步取决于上一步的观察结果：用 ReAct。
- 步骤多、结构可以提前确定：先出计划再执行，省模型调用。
- 计划里有大量互相独立的步骤、对延迟敏感：用依赖图，按层并行执行。
- 三者可以组合：用依赖图执行，失败后重新规划。

**Q2（追问）：模型生成的依赖图，执行前你怎么校验？校验失败怎么办？**

- 工具名在白名单里、依赖的步骤存在、图里没有环。
- 参数用 schema 校验；有副作用的步骤检查是否需要人工确认。
- 失败时把具体错误退回给规划器重新生成，设置重试上限；超过上限就降级为按顺序执行或请人处理。

**Q3（场景题）：出差规划里酒店接口超时了，Agent 应该给司机什么？**

- 依赖酒店的「订酒店」「行程卡」跳过，「约充电」照常完成。
- 回复写清楚三件事：已完成的（充电已约好）、没完成的及原因（酒店接口超时）、下一步建议（稍后重试或换一家酒店）。
- 只针对失败的那个分支重新规划，不重做已经成功、有副作用的步骤。

**Q4（追问）：既然能并行，所有工具调用都并行执行行不行？**

- 不行。有副作用、共享状态或有先后要求的调用要按顺序执行，比如先锁定车位再支付。
- 车机上还要考虑接口限流和弱网环境，需要控制并发数。
- 想关闭 Claude 的并行工具调用，可以在 `tool_choice` 里设置 `disable_parallel_tool_use: true`。

## 常见误区

1. **「依赖图让模型画出来就能直接跑」**：模型会写出有环的图、引用不存在的步骤，甚至编造工具。执行前必须用代码校验。
2. **「LangGraph 的并行分支各管各的，一个失败不影响别的」**：同一超步是事务性的，一个分支抛异常，其他分支的更新也一起作废。要在分支内部兜底，或者配 `RetryPolicy`。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：依赖图的按层执行与失败传播**（取自 `dag_plan.py` 的 `run`）

```python
# 定义异步执行函数，输入是一份计划
async def run(plan):
    # 先校验，不合格就拒绝执行
    if err := validate(plan): return print("计划被拒：", err)
    # 用「步骤 → 依赖列表」建拓扑排序器，并做准备
    ts = TopologicalSorter({s["id"]: s["deps"] for s in plan}); ts.prepare()
    # 建 id 到步骤的索引、状态表、层计数
    step, status, layer = {s["id"]: s for s in plan}, {}, 0
    # 只要还有没处理完的步骤就继续
    while ts.is_active():
        # 取出依赖都已结束的这一层
        ready = ts.get_ready(); layer += 1
        # 只要有一个依赖不是成功，这一步就要被阻断
        blocked = [i for i in ready if any(status[d] != "ok" for d in step[i]["deps"])]
        # 剩下的才真正执行
        todo = [i for i in ready if i not in blocked]
        # 被阻断的记为跳过
        for i in blocked: status[i] = "skipped"
        # 并行执行这一层，异常作为结果返回而不是抛出
        res = await asyncio.gather(*(call(step[i]["tool"], {}) for i in todo), return_exceptions=True)
        # 按顺序配对，异常记失败，否则记成功
        for i, r in zip(todo, res): status[i] = "error" if isinstance(r, Exception) else "ok"
        # 整层（含跳过的）都标记完成，下游才能被释放
        ts.done(*ready)
    # 返回每一步的最终状态
    return status
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `ts.done(*ready)` 要传整层，包括被跳过的步骤；只传 `todo` 的话，被跳过步骤的下游永远不会被释放，循环会卡住。
- `gather` 必须加 `return_exceptions=True`，否则一个失败会让整层抛异常，和 LangGraph 的 ① 一样。
- 判断阻断用 `status[d] != "ok"`，而不是 `== "error"`，这样「跳过」也能继续向下游传递。

**昨日复习**：「按 `stop_reason` 分支的 ReAct 循环」（Day 6 的 `run`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `dag_plan.py` 的基础上：

1. 在 `run` 末尾输出给司机的一句话：分别列出已完成、失败、跳过的步骤名称。
2. 给失败的步骤加一次重试：只重试 `error` 的步骤，`ok` 的不重新执行。
3. 加一个并发上限：用 `asyncio.Semaphore(2)` 包住 `call`，再看第 1 层的总耗时变成多少。

## 读后自测

1. 为什么说复杂任务的计划应该是「依赖图」而不是「清单」？依赖图带来了什么好处？——见「核心概念 1、3」
2. 模型给出的计划，在执行之前要校验哪些东西？——见「核心概念 2」
3. 并行执行的几步里有一步失败了，其他步骤怎么办？在 LangGraph 里又会发生什么？——见「核心概念 4」

## AI 历史知识点：Llama 2 开放商用（2023，Meta）

**是什么**：Meta 发布的一组开放权重大模型，参数规模从 70 亿到 700 亿，包括预训练模型和针对对话微调的 Llama 2-Chat。论文详细公开了微调方法和安全改进。

**何时由谁提出**：2023 年 7 月 18 日，Meta 发布论文《Llama 2: Open Foundation and Fine-Tuned Chat Models》（第一作者 Hugo Touvron 等），同日与微软联合宣布，微软是首选合作伙伴。

**为什么重要**：第一代 LLaMA 只向研究者开放；Llama 2 明确「研究和商用都免费」，并通过 Azure、AWS、Hugging Face 等渠道分发，还针对在 Windows 本地运行做了优化。企业第一次可以合法地把一个接近闭源水平的对话模型部署在自己的服务器上。论文称，Llama 2-Chat 在多数测试基准上优于当时的开源对话模型。

**和今天的趋势有什么联系**：之后大量开源 Agent 研究（比如上一课提到的 AgentTuning）都以 Llama 2 为底座。今天车企、金融机构想把 Agent 部署在本地或端侧，「开放权重 + 可商用许可」仍然是选型时首先要看的条件。

来源：[Llama 2 - arXiv:2307.09288](https://arxiv.org/abs/2307.09288v2)；[Meta and Microsoft Introduce the Next Generation of Llama](https://ai.meta.com/blog/llama-2/)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| `graphlib.TopologicalSorter` | `prepare()` 有环时抛 `CycleError`（`args[1]` 是环路径）；`is_active()` / `get_ready()` / `done(*nodes)` 配合实现按层调度 |
| Claude 并行工具调用 | Claude 4 及以后默认会并行；所有 `tool_result` 放同一条 user 消息，并且排在任何文本之前；跳过的调用也要返回 `is_error: true` |
| 关闭并行 | `tool_choice={"type": "auto", "disable_parallel_tool_use": True}`（不是顶层参数）；`auto` 时每次最多调一个工具 |
| 鼓励并行 | 系统提示词加 `<use_parallel_tool_calls>` 段落；只想并行独立调用时加「Only batch tool calls that are independent of each other.」；分条 user 消息返回结果会「教会」模型不并行 |
| 度量 | 平均每条工具调用消息的调用数 > 1.0，说明并行在起作用 |
| Computer use / browser use 批量动作 | 按顺序执行，遇到第一个失败就停止 |
| LangGraph 并行分支 | `add_edge("a","b")` + `add_edge("a","c")` 扇出，同一超步执行；并行更新的顺序不保证固定 |
| 汇合等待 | `add_edge(["b_2","c"], "d")`：两者都完成后 `d` 运行一次；`add_node(d, defer=True)`：等全图没有待执行任务再运行 |
| `Send` | `from langgraph.types import Send`；条件边返回 `[Send("node", {...})]`；`add_conditional_edges("plan", fan_out, ["check"])`；worker 只收到自己的输入 |
| reducer | `Annotated[list, operator.add]` 追加；没有 reducer 时并行写同一个 key 会冲突或覆盖 |
| 超步事务 | 任一分支抛异常，本超步所有更新都不生效；有 checkpointer 时成功节点恢复后不重跑 |
| `RetryPolicy` | `max_attempts=3`、`initial_interval=0.5`、`backoff_factor=2.0`、`max_interval=128.0`、`jitter=True`、`retry_on`；`add_node(..., retry_policy=RetryPolicy(...))` |

### 来源说明

- 演示代码不调用真实模型（运行环境没有 API Key），计划是手写的，只验证校验、调度和失败传播的逻辑。
- LangChain 博客《Plan-and-Execute Agents》（含 LLMCompiler、ReWOO）这次没能打开全文，正文对 LLMCompiler 只做了概括，没有引用细节。

### 延伸学习

- Claude Academy《Building with the Claude API》的工具调用部分（academy.claude.com），配套代码见 github.com/anthropics/courses。
- LangGraph 文档「Use Send and Command」，里面有完整的 map-reduce 示例。

### 参考资料

- [Parallel tool use - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use)
- [Build sequences, branches, and loops - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow)
- [Build checklist for the Graph API - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/use-graph-api)
- [Use Send and Command - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/graph-api-send-command)
- [Fault tolerance - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)
