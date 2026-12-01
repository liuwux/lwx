# Day 4 · Function Calling / Tool Use（第三轮：并行调用的回填协议、读写分治与强制调用的边界）（2026-12-01）

## 今日 AI 动态（2026-12-01）

### 趋势观察

两家头部实验室在同一天公开主张给前沿能力「限速」：Anthropic 推迟下一代模型预训练，OpenAI 提出按能力阈值逐级放行。安全议题正在从「发布前评测」前移到「训练和研发节奏」本身。推测：后续立法讨论会更多围绕「递归自我改进」和能力阈值展开，而不只是内容安全。

### 今日要点

- Anthropic CEO Dario Amodei 发表《We Must Pace the Frontier, Part 2》，宣布下一代模型预训练推迟至少六周（11 月推到 1 月），并提出五条立法原则。
- OpenAI 发布《People must remain in control of the future》，提出对超级智能设置「随安全进展逐步放宽的能力上限」等两条原则。

### 分公司动态

#### 1. Anthropic

**[We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)**（Dario Amodei 个人站，页面标注 2026 年 11 月，媒体于 11-30 报道）

- Anthropic 把下一代模型的预训练推迟至少六周，从 11 月推到明年 1 月；如果到 1 月对安全进展仍不满意，会继续推迟。
- 提出五条 AI 立法原则：风险评估（含内部训练和部署）、政府或持牌第三方强制测试并可阻止发布、嵌入式评估员、给递归自我改进设「限速」、能力超阈值但安全没跟上的模型应被阻止。
- 自愿试行的「限速」：每个推进前沿的模型训练完后有 14 天等待期，期间不用它做下一代模型的能力研究；建议立法版本为 60–90 天。
- **为什么重要**：这是头部厂商第一次公开用「推迟自家训练」来配合安全主张，会直接影响下一代 Claude 的发布节奏。

#### 2. OpenAI

**[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/)**（Sam Altman、Greg Brockman 与 OpenAI 署名；页面未显示日期，多家媒体于 11-30 报道）

- 原则一：对超级智能相对人类的能力设置上限，上限随安全、对齐的把握和人类能力提升而逐步放宽。
- 原则二：每越过一个能力阈值，都要先证明有足够的安全措施，并建立共享的安全标准；文中建议用困惑度（perplexity）划定阈值，用可监控性作为越过第一个阈值后的标准。
- 文中还提到 OpenAI 在 9 月暂停过最强模型的训练和评估，用于安全与安保工作。
- **为什么重要**：与 Anthropic 同日表态，说明「分级放行前沿能力」正在成为头部实验室的共同立场。

### 动态来源

- https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- https://openai.com/index/people-must-remain-in-control-of-the-future/

---

## 读前三问

1. 模型一次返回了 4 个 `tool_use`，你的 `tool_result` 应该怎么回填？漏掉一个、或者在结果前面加一句话，会发生什么？
2. 并行调用里既有「查询」又有「写操作」，你会全部并发执行吗？写操作失败了，后面的写操作怎么处理？
3. 想让模型「必须调用某个工具」，用 `tool_choice` 强制有哪些坑？在新模型和 extended thinking 下还能用吗？

## 从一个场景开始

司机说：「电量不多了，找个顺路的充电站，加进导航，顺便预热电池。」

模型一次性返回了四个工具调用：查续航、查充电站、设途经点、预热电池。第一版代码是一个 `for` 循环，每执行完一个工具就单独发一条 user 消息回去。

问题接连出现：

- 四个工具串行执行，司机多等了一秒多；
- 设途经点因为导航服务没就绪抛了异常，代码直接跳过没回结果，下一次请求被 API 拒绝（缺 `tool_result`）；
- 更糟的是，途经点失败了，预热照样执行了，电池为一个不存在的目的地白白耗电。

前两轮讲了调用流程、按需加载工具、隐藏参数。这一轮讲**一次响应里有多个工具调用时，怎么执行、怎么回填、怎么约束**。

## 一句话总结

模型一次返回多个工具调用时，只读的并发跑、有副作用的按顺序跑并在失败时停下；每个调用都要回一个结果，全部放进同一条消息，结果在前、不夹文字。

## 先跑起来

```python
# parallel_results.py —— 执行一轮并行 tool_use 并按协议回填 tool_result（离线可跑，不调用 API）
import time
from concurrent.futures import ThreadPoolExecutor

def get_range(a): time.sleep(0.5); return "剩余续航 38km"
def find_charger(a): time.sleep(0.5); return f"{a['km']}km 内：A 站 12km，空闲 2 桩"
def set_waypoint(a): raise RuntimeError("导航服务未就绪，请 5 秒后重试")
def start_preheat(a): return "电池已开始预热"
TOOLS = {"get_range": (get_range, "read"), "find_charger": (find_charger, "read"),
         "set_waypoint": (set_waypoint, "write"), "start_preheat": (start_preheat, "write")}

def run_turn(resp):
    if resp["stop_reason"] == "max_tokens" and resp["content"][-1]["type"] == "tool_use":
        raise ValueError("最后一个 tool_use 被截断：不执行，调大 max_tokens 重发")
    calls = [b for b in resp["content"] if b["type"] == "tool_use"]
    reads = [c for c in calls if TOOLS[c["name"]][1] == "read"]
    writes = [c for c in calls if TOOLS[c["name"]][1] == "write"]
    results = {}
    with ThreadPoolExecutor() as pool:  # 只读工具：互不影响，并行跑
        for c, out in zip(reads, pool.map(lambda c: TOOLS[c["name"]][0](c["input"]), reads)):
            results[c["id"]] = {"content": out}
    failed = False
    for c in writes:  # 有副作用的工具：按顺序跑，前一个失败后面就不执行
        if failed:
            results[c["id"]] = {"content": "未执行：前一个写操作失败", "is_error": True}; continue
        try: results[c["id"]] = {"content": TOOLS[c["name"]][0](c["input"])}
        except Exception as e:
            results[c["id"]] = {"content": f"错误：{e}", "is_error": True}; failed = True
    blocks = [{"type": "tool_result", "tool_use_id": c["id"], **results[c["id"]]} for c in calls]
    return {"role": "user", "content": blocks}  # 所有结果放进同一条 user 消息，且不夹文字

resp = {"stop_reason": "tool_use", "content": [
    {"type": "text", "text": "我先查续航和充电站，再设途经点并预热电池。"},
    {"type": "tool_use", "id": "t1", "name": "get_range", "input": {}},
    {"type": "tool_use", "id": "t2", "name": "find_charger", "input": {"km": 38}},
    {"type": "tool_use", "id": "t3", "name": "set_waypoint", "input": {"poi": "A站"}},
    {"type": "tool_use", "id": "t4", "name": "start_preheat", "input": {}}]}
t0 = time.time(); msg = run_turn(resp)
for b in msg["content"]: print(b["tool_use_id"], b.get("is_error", False), b["content"])
print(f"耗时 {time.time() - t0:.1f}s（两个只读工具各 0.5s）")
try: run_turn({"stop_reason": "max_tokens", "content": resp["content"][:2]})
except ValueError as e: print("截断检查：", e)
```

运行：`python parallel_results.py`（只用标准库）

真实输出（2026-12-01，Python 3.13；`resp` 是按 Claude API 响应格式手写的假响应，不调用真实 API）：

```text
t1 False 剩余续航 38km
t2 False 38km 内：A 站 12km，空闲 2 桩
t3 True 错误：导航服务未就绪，请 5 秒后重试
t4 True 未执行：前一个写操作失败
耗时 0.5s（两个只读工具各 0.5s）
截断检查： 最后一个 tool_use 被截断：不执行，调大 max_tokens 重发
```

该看的地方：

- 四个调用都有结果，**包括没执行的 t4**，顺序和原调用一致，全部在一条 user 消息里。
- 耗时 0.5s 而不是 1s：两个只读工具是并发跑的。
- t3 失败后 t4 没有执行，而是回了 `is_error: true` 和原因，模型下一轮能据此决定重试还是告诉司机。

## 核心概念

### 1. 并行回填协议：一个不漏、一条消息、结果在前

- **是什么**：模型一次返回多个 `tool_use` 时，下一条 user 消息里要给**每一个**调用回一个 `tool_result`（用 `tool_use_id` 对应），所有结果放在同一条消息里，并且排在任何文字之前。
- **没有它会怎样**：漏掉结果或在结果前插文字，API 会报 `tool_use ids were found without tool_result blocks immediately after`；把结果拆成多条 user 消息，官方明确说这会让模型后续**减少并行调用**；在结果后面紧跟着加文字，可能导致模型直接以空回复结束。
- **对应你熟悉的**：Binder 调用的回包必须带上请求的 transaction id，一个请求一个回包，不能丢。

### 2. 读并行、写串行：执行顺序由你决定

- **是什么**：模型只负责「提出」调用，执行顺序完全由你的代码决定。官方建议：互不依赖的只读操作并行执行，有副作用的操作按顺序执行。
- **没有它会怎样**：全部并发，写操作之间可能有隐含依赖（先设途经点再预热）；全部串行，又白白浪费延迟。
- **对应你熟悉的**：查询走 `async` 并发，写数据库放进同一个串行的 `Dispatcher` 或事务里。

前一个写操作失败后，后面的写操作**也要回结果**，内容写明「未执行：前一个失败」并标 `is_error: true`。错误信息要写成模型能看懂、能据此行动的话（比如「5 秒后重试」），而不是一串堆栈。

### 3. 强制调用的边界：`tool_choice` 不是万能开关

- **是什么**：`tool_choice` 有四种：`auto`（默认，模型自己决定）、`any`（必须调一个工具）、`tool`（必须调指定工具）、`none`（不许调工具）。
- **没有它会怎样**：不了解边界就会踩坑：
  - 手动开启 extended thinking 时，`any` 和 `tool` 会直接报错；
  - 当前文档列出的 Opus 5.5、Sonnet 5.5 等新模型，对 `any` / `tool` 直接返回 400；
  - 强制某个工具并不阻止模型**同时**调其他工具，要「只调这一个」得再加 `disable_parallel_tool_use: true`（写在 `tool_choice` 里面）。
- **对应你熟悉的**：类似 Android 新版本收紧某个 API，老代码在新系统上直接抛异常，要改用推荐写法。

替代办法：`tool_choice` 用 `auto`，在提示词里明确要求调用；需要保证参数格式时，用核心概念 4 的 `strict`。

### 4. 参数可信度：`strict` 管格式，截断的调用不能执行

- **是什么**：工具定义上加 `strict: true`，API 会在采样时约束输出，保证 `input` 严格符合 `input_schema`、工具名一定有效。另外，如果 `stop_reason` 是 `max_tokens` 且最后一个块是 `tool_use`，说明这个调用被截断了，参数不完整。
- **没有它会怎样**：模型偶尔漏填必填字段或类型不对，你只能事后校验、回 `is_error` 让它重来；截断的调用如果照样执行，等于拿着半截参数去控车。
- **对应你熟悉的**：`strict` 像 Kotlin 的非空类型，在编译期（采样期）就排除了非法值；截断检查像校验网络包长度，不完整的包直接丢弃。

注意 `strict` 只保证**格式**对，不保证**业务**对：温度 35℃ 格式合法，但车上不该这么设，业务校验仍然要做。

## 高频面试题

**Q1：模型一次返回多个工具调用，你的代码怎么处理？**

- 按 `tool_use_id` 逐个执行，只读的并发、有副作用的串行。
- 每个调用都回一个 `tool_result`，失败或跳过的也要回，标 `is_error`。
- 所有结果放进同一条 user 消息，结果在前，不夹文字。
- 原 assistant 内容原样保留在历史里，`tools` 参数保持不变。

**Q2（追问）：如果某个写操作失败了，后续的写操作和已经成功的写操作怎么办？**

- 后续依赖它的写操作不执行，回「未执行」和原因。
- 已成功的写操作看是否可逆：可逆的考虑回滚，不可逆的要在结果里说清楚当前状态。
- 错误信息写成可行动的话，让模型决定重试还是告知用户，并给重试设上限。

**Q3（场景题）：车机上你希望模型「只调一个工具、而且参数一定合法」，怎么做？**

- 新模型不支持强制调用时：`tool_choice` 用 `auto`，提示词要求调用，并设 `disable_parallel_tool_use: true` 限制每次最多一个。
- 工具定义加 `strict: true` 保证参数符合 schema。
- 执行前再做业务校验（温度范围、驾驶中禁止的操作）。
- 检查 `stop_reason`：`max_tokens` 截断的调用不执行，调大 `max_tokens` 重发。

**Q4（追问）：为什么不把每个工具结果单独发一条消息？反正模型都能看到。**

- 官方文档明确：拆成多条消息会让模型后续减少并行调用，相当于在「教」它串行。
- 结果和调用之间不能有其他内容，否则 API 报错。
- 一条消息回齐也让历史更短、更容易命中缓存。

## 常见误区

1. **「失败的工具不回结果就行，模型会自己明白」**：协议要求每个 `tool_use` 都有对应结果，漏一个下一次请求就会失败。失败要明确回 `is_error: true` 加原因。
2. **「开了 strict 就不用校验了」**：`strict` 只保证参数格式符合 schema，不保证值在业务上合理，也不管截断的调用。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：读并行、写串行的执行与回填**（取自 `parallel_results.py` 的 `run_turn`）

```python
# 定义执行一轮工具调用的函数，输入是模型的一次响应
def run_turn(resp):
    # 因 max_tokens 停下且最后一块是工具调用，说明参数被截断，拒绝执行
    if resp["stop_reason"] == "max_tokens" and resp["content"][-1]["type"] == "tool_use":
        raise ValueError("最后一个 tool_use 被截断：不执行，调大 max_tokens 重发")
    # 从响应内容里挑出所有工具调用块
    calls = [b for b in resp["content"] if b["type"] == "tool_use"]
    # 按工具登记的类型，分出只读调用
    reads = [c for c in calls if TOOLS[c["name"]][1] == "read"]
    # 分出有副作用的写调用
    writes = [c for c in calls if TOOLS[c["name"]][1] == "write"]
    # 用调用 id 记录每个调用的结果
    results = {}
    # 开一个线程池，并发执行只读调用
    with ThreadPoolExecutor() as pool:
        # 把每个调用和它的输出一一配对，存进结果表
        for c, out in zip(reads, pool.map(lambda c: TOOLS[c["name"]][0](c["input"]), reads)):
            results[c["id"]] = {"content": out}
    # 标记是否已有写操作失败
    failed = False
    # 按顺序逐个执行写调用
    for c in writes:
        # 前面失败过：不执行，回一个带错误标记的说明
        if failed:
            results[c["id"]] = {"content": "未执行：前一个写操作失败", "is_error": True}; continue
        # 尝试执行并记录成功结果
        try: results[c["id"]] = {"content": TOOLS[c["name"]][0](c["input"])}
        # 出错时记录错误信息并打上失败标记
        except Exception as e:
            results[c["id"]] = {"content": f"错误：{e}", "is_error": True}; failed = True
    # 按原调用顺序拼出 tool_result 块，每个都带上对应 id
    blocks = [{"type": "tool_result", "tool_use_id": c["id"], **results[c["id"]]} for c in calls]
    # 全部结果放进同一条 user 消息返回
    return {"role": "user", "content": blocks}
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- 结果块的键是 `tool_use_id`，不是 `id`，也不是 `tool_call_id`（后者是 LangChain `ToolMessage` 的字段）。
- `pool.map` 返回的结果顺序和输入顺序一致，所以能用 `zip` 配对；最后拼 `blocks` 时要按原始 `calls` 顺序，而不是先读后写。
- `is_error` 是布尔值 `True`，写在结果块顶层，和 `content` 并列。

**昨日复习（只做第③步）**：第三轮 Day 3 的「workflow 外壳里的路由和 agent 节点」。只看你自己写的注释重写，重点核对：节点函数返回要更新的字段字典；`add_conditional_edges` 的三个参数；`agent.invoke` 的输入输出都在 `messages` 里。

## 动手练习（30 分钟）

在 `parallel_results.py` 的基础上：

1. 把 `set_waypoint` 改成正常返回，确认 t3、t4 都成功；再改回抛异常。
2. 给 `TOOLS` 加一个只读工具 `get_weather`（sleep 0.5 秒），在 `resp` 里加一个调用，确认总耗时仍约 0.5 秒。
3. 写一个函数 `check_message(resp, msg)`，校验回填消息：每个 `tool_use` 都有且只有一个对应结果、`content` 里没有 `text` 块。故意删掉一个结果，确认它能报出来。

## 读后自测

1. 模型一次返回 4 个 `tool_use`，`tool_result` 应该怎么回填？漏掉或加文字会怎样？——见「核心概念 1」
2. 查询和写操作混在一起时怎么执行？写操作失败后怎么处理？——见「核心概念 2」
3. 用 `tool_choice` 强制调用有哪些坑？——见「核心概念 3」

## AI 历史知识点：ChatGPT 插件（2023，OpenAI）

**是什么**：让 ChatGPT 调用第三方服务的机制。开发者提供一个 API、一份描述它的 OpenAPI 规范，以及一个清单文件（写明插件能做什么、怎么调用）。启用插件后，这些说明被放进对话上下文，由模型自己决定什么时候调用哪个接口。

**何时由谁提出**：OpenAI 于 2023 年 3 月 23 日发布。首批第三方插件包括 Expedia、Instacart、KAYAK、Klarna、OpenTable、Shopify、Slack、Wolfram、Zapier 等；OpenAI 自己托管了网页浏览和代码解释器两个插件，并开源了一个可自托管的检索插件。

**为什么重要**：这是第一次让大量普通用户看到「模型读工具说明、自己决定调用外部 API」的产品形态。发布文中已经指出风险：红队测试发现插件可能被用于提示注入、发送垃圾或欺诈邮件、绕过安全限制；浏览插件只允许 GET 请求，代码解释器在不联网的沙箱里运行。

**和今天的联系**：插件的「用 schema 描述工具、模型选择调用」正是今天 Tool Use 的雏形，三个月后 OpenAI 就把这种能力以 Function Calling 的形式开放给开发者。当年提出的「只读操作限制」「沙箱执行」，和今天讲的「读写分治」是同一种思路：先区分哪些调用有副作用，再决定怎么约束它。这篇发布文现在已被官方标记为过时，插件也被后来的 GPTs 和 Apps 取代。

来源：[ChatGPT plugins（OpenAI，2023-03-23）](https://openai.com/index/chatgpt-plugins/?continueFlag=69128407fd804bd05c365b9696d99cab)、[ChatGPT plugins are here!（OpenAI 开发者社区公告）](https://community.openai.com/t/chatgpt-plugins-are-here/115731)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| 并行回填规则 | 每个 `tool_use` 一个 `tool_result`，用 `tool_use_id` 对应；全部放在下一条 user 消息；`tool_result` 块排在任何文字之前；结果后不要紧跟文字块（可能导致空回复） |
| 典型报错 | `tool_use ids were found without tool_result blocks immediately after`：缺结果或结果前有其他内容 |
| `tool_choice` | `{"type": "auto"}`（有工具时默认）/ `any` / `{"type": "tool", "name": ...}` / `none`（无工具时默认） |
| `disable_parallel_tool_use` | 写在 `tool_choice` 里；配 `auto` 时最多调一个，配 `any`/`tool` 时恰好调一个 |
| 强制调用的限制 | 手动 `thinking: {type: "enabled"}` + `any`/`tool` 报错；adaptive thinking 下强制调用会跳过思考；当前文档表格中 Claude Fable 5.2、Mythos 5.2、Opus 5.5、Sonnet 5.5、Fable 5.1、Mythos 5.1 对 `any`/`tool` 返回 400；Haiku 5.5 支持，但可能在 `tool_use` 前返回 `thinking` 块 |
| 强制调用其他行为 | 强制时响应直接以工具调用开始，前面没有文字；修改 `tool_choice` 会让缓存的消息块失效 |
| `strict: true` | 写在工具定义顶层，与 `name`/`description`/`input_schema` 并列；示例都设 `"additionalProperties": false`；属于 Structured outputs 功能；computer/browser 工具集不支持 |
| `stop_reason` | `tool_use`：执行并回填；`max_tokens` 且末块是 `tool_use`：参数被截断，调大 `max_tokens` 重发；`pause_turn`：只出现在服务端工具循环达到迭代上限时，原样追加 assistant 内容后继续请求 |
| `is_error` | 布尔，可选；工具失败或调用非法时设 `true`；模型可能重试，需设上限 |
| `input_examples` | 工具定义里的示例输入数组，每个必须符合 `input_schema`，否则通常返回 400；每个示例约 100–200 token |
| 提升并行的提示词 | 系统提示里加 `<use_parallel_tool_calls>` 段落，要求同时调用所有相关工具 |
| 工具名规则 | `^[a-zA-Z0-9_-]{1,128}$`；官方建议每个工具描述至少 3–4 句 |
| LangChain 对应 | `model.bind_tools([...], parallel_tool_calls=False)` 关闭并行（OpenAI、Anthropic 支持）；`tool_choice="any"` 或工具名；`ToolMessage(content=..., tool_call_id=...)`；工具出错用 `@wrap_tool_call` 中间件处理；`create_agent` 中同一步的多个工具调用会先全部执行 |

### 来源说明

- 官方页面经网页抓取子任务阅读后转述，文中没有逐字核对所有原句。`implement-tool-use` 页面与 `define-tools` 内容相同（后者为规范地址）。
- 文档示例中的 Opus 模型 ID 同时出现 `claude-opus-5-5` 和 `claude-opus-5`，写代码前以模型列表页为准。
- 今日 AI 动态中，OpenAI 文章页面未显示日期，Dario Amodei 文章页面只显示月份；两者日期按当日多家媒体报道确定。

### 延伸学习

- Claude Academy《Building with the Claude API》的「Tool use with Claude」一节，重点看 Sending tool results、Using multiple tools、Fine grained tool calling（academy.claude.com）。

### 参考资料

- [Parallel tool use - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use)
- [Define tools - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
- [Handle tool calls - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- [Strict tool use - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [Handling stop reasons - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
- [Tool choice - Claude Cookbook](https://platform.claude.com/cookbook/tool-use-tool-choice)
- [Sending tool results - Claude Academy](https://academy.claude.com/courses/building-with-the-claude-api/sending-tool-results)
- [Using multiple tools - Claude Academy](https://academy.claude.com/courses/building-with-the-claude-api/using-multiple-tools)
- [Models - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/models)
- [Tools - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/tools)
- [Messages - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/messages)
