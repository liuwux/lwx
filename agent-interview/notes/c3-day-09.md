# Day 9 · 记忆机制（第三轮：怎么取、怎么忘、记错了怎么修）（2026-12-07）

## 今日 AI 动态（2026-12-07）

过去 24 小时关注的厂商没有新的官方发布。

---

## 读前三问

1. 长期记忆有「每次都注入」和「用到再检索」两种读法，各适合放什么？为什么常驻那一层必须很小？
2. 只按向量相似度取记忆，会出什么问题？还应该把哪些因素算进排序？
3. 记忆过期、记错了，分别怎么处理？为什么不能指望 Agent 在每次对话里自己发现？

## 从一个场景开始

第二轮里，车机 Agent 已经能按司机隔离、按主题覆盖写入记忆。上线半年后，新的投诉来了：

- 司机三个月前搬了家。问「去哪充电」，Agent 还是推荐公司楼下那个旧站。新旧两条记忆都在，旧那条字面上和问题更像，排在了前面。
- 上周说过一句「今天走高架」，到现在 Agent 还在每次导航时提起。
- 记忆越存越多，每次会话都把整份档案塞进提示词，首字延迟越来越高。

问题已经不在「能不能记住」，而在三件事：**怎么取**（取哪几条、放在哪一层）、**怎么忘**（临时信息要过期）、**记错了怎么修**（旧事实要被新事实取代）。

## 一句话总结

记忆分两层：少量关键事实每次注入，其余按需检索；检索排序要同时看相关度、新近度和重要度，并过滤过期条目；后台定期对照原始记录合并、纠错、清理，不靠 Agent 在对话中自己发现。

## 先跑起来

用 LangGraph 的 `InMemoryStore` 开启语义检索（这里用一个数关键词的玩具 embedding，不需要 API Key）。先只看相似度，再用综合打分重排，最后跑一次后台整合。

```python
# memory_rank.py —— 长期记忆：相似度+新近度+重要度一起排序，过期的不取，后台按主题合并（无需 API Key）
from langgraph.store.memory import InMemoryStore

VOCAB = ["充电", "空调", "家", "公司", "高架"]
def embed(texts):                                   # 玩具 embedding：数关键词出现次数
    return [[float(t.count(w)) for w in VOCAB] for t in texts]

store = InMemoryStore(index={"embed": embed, "dims": len(VOCAB), "fields": ["text"]})
ns, TODAY = ("drivers", "A", "memories"), 400       # 用「第几天」代替真实时间，便于复现
for key, topic, text, day, imp, until in [          # 主题、内容、写入日、重要度 1-10、有效期至
    ("m1", "charge_spot", "常去公司楼下的充电站充电", 300, 4, None),
    ("m2", "charge_spot", "搬家后常去小区充电站，离家近", 398, 4, None),
    ("m3", "ac_temp", "空调习惯 22 度", 390, 2, None),
    ("m4", "route_tmp", "今天去公司充电顺便走高架", 395, 3, 396),
]:
    store.put(ns, key, {"topic": topic, "text": text, "day": day, "imp": imp, "until": until})

def alive(v): return v["until"] is None or v["until"] >= TODAY
def recall(query, k=2, min_sim=0.3):
    hits = store.search(ns, query=query, limit=10)
    print("  只看相似度:", [(h.key, round(h.score, 2)) for h in hits[:k]])
    cands = [h for h in hits if h.score >= min_sim and alive(h.value)]   # 先过滤：不相关、已过期
    def score(h):
        recency = 0.99 ** (TODAY - h.value["day"])  # 每过一天打 0.99 折
        return h.score + recency + h.value["imp"] / 10
    top = sorted(cands, key=score, reverse=True)[:k]
    print("  综合打分:", [(h.key, round(score(h), 2), h.value["text"]) for h in top])

def consolidate():                                  # 后台整合：删过期；同主题只留最新一条
    latest = {}
    for it in sorted(store.search(ns, limit=100), key=lambda it: it.value["day"]):
        if not alive(it.value):
            store.delete(ns, it.key); print("  删除过期:", it.key); continue
        old = latest.get(it.value["topic"])
        if old: store.delete(ns, old); print(f"  {it.key} 取代 {old}")
        latest[it.value["topic"]] = it.key

print("== 整合前，问：去哪充电"); recall("去哪充电")
print("== 后台整合"); consolidate()
print("== 整合后，问：去哪充电"); recall("去哪充电")
```

运行：`pip install -U langgraph && python memory_rank.py`

真实输出（2026-12-07，Python 3.13.18，langgraph 1.2.25）：

```text
== 整合前，问：去哪充电
  只看相似度: [('m1', 0.89), ('m4', 0.58)]
  综合打分: [('m2', 1.83, '搬家后常去小区充电站，离家近'), ('m1', 1.66, '常去公司楼下的充电站充电')]
== 后台整合
  删除过期: m4
  m2 取代 m1
== 整合后，问：去哪充电
  只看相似度: [('m2', 0.45), ('m3', 0.0)]
  综合打分: [('m2', 1.83, '搬家后常去小区充电站，离家近')]
```

该看的地方：

- 只看相似度时，旧地址 m1 排第一，已经过期的「走高架」m4 排第二，新地址 m2 根本没进前两名。这就是场景里的投诉。
- 综合打分把新近度和重要度算进来，并过滤了过期条目，m2 升到第一。但 m1 还在第二，矛盾的两条会一起交给模型。
- 后台整合之后，m1 被 m2 取代，m4 被删除，检索结果只剩正确的那条。重排只能缓解，整合才能根治。

## 核心概念

### 1. 注入层要小，检索层兜底

- **是什么**：把记忆分层。最上层是每次会话都注入提示词的少量关键事实（比如「对香氛过敏」）；下面是要用时才去检索的大量笔记和历史记录。
- **没有它会怎样**：全部注入，token 和延迟随记忆量线性增长；而且 Anthropic 的文章提醒，注入层里一条错误笔记会被「带进每一次会话」。全部靠检索，又可能在需要时没搜到关键约束。
- **对应你熟悉的**：常驻内存的 `LruCache` 和按需查询的 Room 数据库。

Claude Code 的做法就是这样：记忆索引文件只加载前 200 行或 25 KB，其余靠 Agent 自己读文件。Claude 的 memory tool 也是「先看目录，再按需打开文件」。

### 2. 检索排序：相关度 + 新近度 + 重要度

- **是什么**：每条记忆的分数 = 和问题有多像 + 有多新 + 有多重要。新近度通常按时间指数衰减；重要度在写入时由模型打 1–10 分。这个公式来自 2023 年的 Generative Agents 论文（三项归一化后等权相加）。
- **没有它会怎样**：只看相似度，字面更像的旧事实会压过新事实（输出里的 m1）。
- **要注意**：新近度和重要度只能用来**在相关的候选里**排序。先用相似度阈值筛一遍，否则一条「很新但无关」的记忆会被顶上来（输出里 m3 相似度为 0，靠阈值挡在了外面）。

### 3. 遗忘：给临时信息设有效期

- **是什么**：写入时就标明有效期。「今天走高架」只在今天有效；「常去充电站」长期有效但会被新值取代。到期的条目读取时过滤，后台再真正删除。
- **没有它会怎样**：临时信息一直留着，Agent 反复提起过时的内容。
- **LangGraph 这边**：生产用的 Store（如 Postgres、LangSmith 部署）支持 TTL：`put` 时传 `ttl`（分钟），读取默认会刷新计时，后台定时清扫。`InMemoryStore` 不支持 TTL，传了会报 `NotImplementedError`，所以示例里用 `until` 字段自己实现。
- **对应你熟悉的**：OkHttp 缓存的 `max-age`。

### 4. 记错了：后台整合，对照原始记录纠错

- **是什么**：定期跑一个离线任务，把记忆笔记和原始对话记录对照：合并重复、用新事实取代旧事实、修正写错的条目、清理过期的。Anthropic 把这个过程叫做「做梦」（dreaming）。
- **没有它会怎样**：错误笔记会被一再信任和复用。Anthropic 的实验里还有两个坑：模型记得太多（Sonnet 3.7 写了 413 个文件，把步数花在整理文件上）；多个 Agent 共写一页，事实被互相覆盖（合同事实从 57 条掉到 41 条，改成每个 Agent 写自己的页后才恢复）。
- **为什么不在对话中做**：在每次对话里核对全部记忆不现实，又慢又贵。离线做，不影响响应速度。
- **对应你熟悉的**：WorkManager 在充电和空闲时跑的数据库清理任务。

## 高频面试题

**Q1：长期记忆应该每次注入，还是做成检索工具让 Agent 自己查？**

- 两层都要：少量高频、不能漏的事实（安全约束、身份信息）注入；其余按需检索。
- 注入层设硬上限，定期由后台挑选「值得常驻」的条目。
- 检索做成工具，Agent 能判断何时查、查几次；代价是多一轮调用，可能漏查。

**Q2（追问）：综合打分的权重怎么定？**

- 起点用等权，三项先归一化到 0–1，避免量纲不同导致某一项压倒其他。
- 用评测集调：准备「问题 → 应取到的记忆」对，看 recall@k 随权重怎么变。
- 按业务调衰减速度：偏好类衰减慢，行程类衰减快，甚至直接用有效期。

**Q3（场景题）：司机搬家后，Agent 还推荐旧充电站，你怎么排查和修？**

- 先查检索日志：新地址有没有写进去？写了的话，排序时为什么输给了旧的？
- 短期：排序加入新近度，并用相似度阈值筛候选。
- 根治：写入时按主题更新（同主题覆盖），后台整合把同主题的旧条目标记为已取代。
- 补评测：把「搬家」这类事实变更做成回归用例。

**Q4（追问）：后台整合多久跑一次？会不会改错？**

- 频率跟着记忆的变化速度和访问频率走；Anthropic 建议把整合重点放在容易变化的信息上。
- 改动要对照原始记录（引用原话），不能凭模型印象改写。
- 保留变更日志和旧版本，可回滚；高风险的记忆（比如健康相关）修改前走人工确认。

## 常见误区

1. **「向量检索取 Top-K 就是记忆系统」**：相似度只回答「像不像」，不回答「还对不对」。新旧冲突、临时信息过期，都要靠新近度、有效期和后台整合来解决。
2. **「记得越多越好」**：记太多会让检索变噪、注入变贵，Agent 还会把精力花在整理记忆上。Anthropic 的建议是告诉 Agent 记忆用来做什么，让能力强的模型自己判断什么值得记。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：综合打分检索 + 后台整合**（取自 `memory_rank.py` 的 `recall` 和 `consolidate`）

```python
# 召回：给一个问题，返回最该用的 k 条记忆
def recall(query, k=2, min_sim=0.3):
    # 先按语义相似度取一批候选
    hits = store.search(ns, query=query, limit=10)
    # 打印只看相似度时的前 k 名，用来对比
    print("  只看相似度:", [(h.key, round(h.score, 2)) for h in hits[:k]])
    # 过滤掉不够相关的和已经过期的
    cands = [h for h in hits if h.score >= min_sim and alive(h.value)]
    # 定义综合分数
    def score(h):
        # 新近度：离今天每多一天打 0.99 折
        recency = 0.99 ** (TODAY - h.value["day"])
        # 相似度 + 新近度 + 重要度（缩放到 0~1）
        return h.score + recency + h.value["imp"] / 10
    # 按综合分数从高到低取前 k 条
    top = sorted(cands, key=score, reverse=True)[:k]
    # 打印结果
    print("  综合打分:", [(h.key, round(score(h), 2), h.value["text"]) for h in top])

# 后台整合：删过期的，同主题只留最新一条
def consolidate():
    # 记录每个主题当前最新那条的 key
    latest = {}
    # 不带 query 取出全部记忆，按写入日从旧到新遍历
    for it in sorted(store.search(ns, limit=100), key=lambda it: it.value["day"]):
        # 过期的直接删，跳过后面的逻辑
        if not alive(it.value):
            store.delete(ns, it.key); print("  删除过期:", it.key); continue
        # 同主题已有旧条目：删掉旧的
        old = latest.get(it.value["topic"])
        if old: store.delete(ns, old); print(f"  {it.key} 取代 {old}")
        # 当前这条成为该主题的最新一条
        latest[it.value["topic"]] = it.key
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `store.search(ns, query=...)` 的 `query` 和 `limit` 都是关键字参数；命名空间是元组 `("drivers", "A", "memories")`，不是字符串。
- `consolidate` 必须先按 `day` **从旧到新**排序，后来的才能取代先来的；顺序反了，会把新地址删掉。
- 过滤要写在排序**之前**：先用 `min_sim` 和 `alive` 筛，再按综合分排；反过来会让无关或过期的条目占掉名额。

**昨日复习**：「独立评审 + 教训累积 + 三种停止条件」（Day 8 的 `build`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `memory_rank.py` 的基础上：

1. 加一条 `("m5", "allergy", "对车内香氛过敏", 100, 9, None)`，问「打开香氛」。观察：这条很旧，但重要度高，排序能不能保住它？如果不能，改成「重要度 ≥ 8 的条目放进注入层，每次都带上」。
2. 把三项先做 min-max 归一化再相加（论文做法），比较和现在的排序有没有变化。
3. 写一个小评测：准备 3 个「问题 → 应取到的 key」，打印 recall@1，用它来调衰减系数 0.99。

## 读后自测

1. 长期记忆有「每次都注入」和「用到再检索」两种读法，各适合放什么？为什么常驻那一层必须很小？——见「核心概念 1」
2. 只按向量相似度取记忆，会出什么问题？还应该把哪些因素算进排序？——见「先跑起来」「核心概念 2」
3. 记忆过期、记错了，分别怎么处理？为什么不能指望 Agent 在每次对话里自己发现？——见「核心概念 3」「核心概念 4」

## AI 历史知识点：100K 上下文窗口（2023，Anthropic）

**是什么**：Anthropic 把 Claude 的上下文窗口从 9K token 扩大到 100K token，约 7.5 万个英文单词，可以一次放进几百页文档。

**何时由谁提出**：2023 年 5 月 11 日，Anthropic 在官方博客宣布，当天即在 API 开放。演示中，把整本《了不起的盖茨比》（72K token）交给 Claude Instant，只改了一句话，模型 22 秒就找出了改动。人读完 100K token 要 5 小时以上，Claude 不到一分钟。

**为什么重要**：在此之前，主流模型只有几千 token 的窗口，「记忆」几乎只能靠向量检索拼接片段。Anthropic 在文中直言：对需要综合全文的复杂问题，大上下文「很可能比基于向量搜索的方法好得多」。这开启了上下文窗口的军备竞赛，后来扩展到百万 token 级别。

**和今天的趋势有什么联系**：窗口变大并没有让记忆系统消失。今天的思路是两者结合：常驻的少量事实直接放进上下文，大量历史按需检索，后台再整合纠错，也就是今天讲的分层记忆。窗口越大，越要考虑「放什么进去」，这正是上下文工程的核心问题。

来源：[Introducing 100K context windows - Anthropic](https://www.anthropic.com/news/100k-context-windows)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| Store 语义检索配置 | `InMemoryStore(index={"embed": 函数或 Embeddings, "dims": 维度, "fields": ["text"]})`；`fields` 写 `"$"` 表示整条 value |
| `put` 签名 | `put(namespace, key, value, index=None, *, ttl=...)`；`index=False` 不做向量化，`index=["字段"]` 只向量化指定字段 |
| `search` 签名 | `search(namespace_prefix, *, query=None, filter=None, limit=10, offset=0, refresh_ttl=None)`；带 `query` 时结果项有 `score` |
| Item 字段 | `value`、`key`、`namespace`、`created_at`、`updated_at` |
| TTLConfig | `default_ttl`（分钟，从最后一次访问算起）、`refresh_on_read`（默认 True，读取刷新计时）、`sweep_interval_minutes`（清扫间隔）、`omit_expired`（清扫前读取时隐藏过期项，默认 False） |
| langgraph.json TTL | `store.ttl` 下配置；`default_ttl` 只作用于配置生效后新建的条目，旧条目要手动删；`sweep_interval_minutes` 默认 5 |
| InMemoryStore 与 TTL | `supports_ttl=False`；`put(..., ttl=5)` 抛 `NotImplementedError` |
| Claude memory tool | `{"type": "memory_20250818", "name": "memory"}`；命令 `view`、`create`、`str_replace`、`insert`、`delete`、`rename`；客户端执行；API 自动加系统提示要求先查看记忆目录 |
| memory tool 安全 | 每个路径都要校验，必须以 `/memories` 开头，拒绝 `../` 和 `%2e%2e%2f` 等编码；限制文件大小和 `view` 返回长度；定期删除长期未访问的文件 |
| Generative Agents 打分 | 新近度按「上次被检索以来的游戏小时数」指数衰减，系数 0.995；重要度由模型打 1–10 分；相关度为余弦相似度；三项 min-max 归一化后等权相加 |
| LangChain 记忆类型 | 语义（事实，Profile 或 Collection）、情景（经历，常做 few-shot 示例）、程序（指令，常通过反思更新提示词） |
| 写入时机 | 热路径：即时、可告知用户，但增加延迟；后台：不影响延迟，但其他会话可能拿不到最新记忆 |
| Anthropic 记忆分层 | 可搜索的对话记录 → Agent 写的笔记 → wiki 等整理后的表示 → 每次注入的上下文；「做梦」在层间移动和校正信息 |
| Anthropic 实验数据 | 25 题内部文档：搜索 + wiki 61%，仅搜索 53%，仅 wiki 48%；wiki 体积可达原文 1.77 倍 |

### 来源说明

- 示例用玩具 embedding，只验证排序和整合逻辑；真实系统换成 `init_embeddings(...)` 即可。
- Generative Agents 论文为非 LangChain/Claude 来源。
- LangChain 博客《Semantic Search for LangGraph Memory》已迁移到 langchain.com，这次没有打开新地址，正文未引用。

### 延伸学习

- LangChain 文档「Memory overview」：记忆类型和写入时机的官方说法。

### 参考资料

- [The components of agent memory - Anthropic](https://www.anthropic.com/research/components-of-agent-memory)
- [Effective context engineering for AI agents - Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Memory tool - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Stores - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/stores)
- [Memory - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/add-memory)
- [Memory overview - Docs by LangChain](https://docs.langchain.com/oss/python/concepts/memory)
- [How to add TTLs to your application - Docs by LangChain](https://docs.langchain.com/langsmith/configure-ttl)
- [TTLConfig - LangChain Reference](https://reference.langchain.com/python/langgraph.store/base/TTLConfig)
- [Generative Agents: Interactive Simulacra of Human Behavior - arXiv:2304.03442](https://ar5iv.labs.arxiv.org/html/2304.03442)（非 LangChain/Claude 来源）
