# Day 10 · RAG 基础（第三轮：切多大、返回多大）（2026-12-08）

## 今日 AI 动态（2026-12-08）

### 趋势观察

本期三条动态都和「让 Agent 进入日常工作，但权限收紧」有关：Meta 的 Muse 在发邮件、付款前要用户确认，Claude Tag 允许只读接入 GitHub。另一条线是评测：Google 用跨越数周的模拟用户来测健康 Agent，说明单轮问答式评测已经不够测出记忆类缺陷。

### 今日要点

- Meta：个人 Agent Muse 在欧盟上线，重要操作前需用户批准。
- Anthropic：Claude Tag 支持以只读方式访问 GitHub 仓库。
- Google：开发者博客介绍用「多周模拟」评测健康教练 Agent，抓到一个隔了五天才暴露的记忆 bug。

### 分公司动态

#### 1. Anthropic / Claude

**[Claude Tag now supports read-only GitHub access](https://claude.com/changelog/claude-tag-read-only-github-access)**（2026-12-07）

Team 和 Enterprise 管理员可以让 Slack 里的成员向 Claude 询问某个 GitHub 仓库的内容，同时不允许 Claude 修改仓库。

**为什么重要**：团队共用的 Agent 默认「能看不能改」，是企业放心接入代码库的前提，也是 Day 5 讲的最小权限原则的落地。

#### 2. Google

**[Longitudinal simulations for evaluating AI health agents](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)**（2026-12-07）

Google 介绍了测试健康教练 Agent 的方法：模拟用户跑在虚拟时钟上，连续数周；角色由 LLM 扮演，但疲劳、情绪等状态由代码追踪，并安排比赛、出差、生病等生活事件。一个看不到代码的评审模型按产品说明给每次运行打分，并引用具体消息和工具调用。文中的例子是：教练在五天后忘了用户「下午 1 点后不喝咖啡」的约定。

**为什么重要**：记忆类 bug 只有在长时间跨度里才会暴露，这给 Agent 评测（Day 21）提供了一个可借鉴的做法。

#### 3. Meta

**[Meet Muse: Your Personal AI Agent, Now in the EU](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)**（2026-12-07）

Meta 的个人 Agent Muse 在欧盟向 18 岁以上用户开放，支持 iOS、Android 和网页，免费使用、另有订阅。它能跨应用和网站订行程、发邮件、建追踪表；用户自己选择开放哪些连接器，发邮件、购物等重要操作前会请求批准。Meta 称对话和虚拟机数据不会用于广告系统。

**为什么重要**：消费级 Agent 正在把「连接器授权 + 关键操作审批」做成标配，和 Day 24 的人在回路设计是同一个思路。

### 动态来源

- [Claude Changelog：Claude Tag now supports read-only GitHub access](https://claude.com/changelog/claude-tag-read-only-github-access)
- [Longitudinal simulations for evaluating AI health agents - Google Developers Blog](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)
- [Meet Muse: Your Personal AI Agent, Now in the EU - About Meta](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)

---

> 第三轮说明：第一轮讲了管线、四种切分策略和检索指标，第二轮讲了索引同步和元数据过滤。今天只讲一个更细的问题：**用来检索的块，和交给模型的块，是不是必须一样大？**

## 读前三问

1. 切块时为什么「小块检索准、大块回答全」会冲突？small-to-big（父子块）怎么同时拿到两头的好处？
2. 按标题切分后，子块里看不到标题，会出什么问题？怎么修？
3. 你改了切分参数，怎么证明它变好了？评测时「命中」该怎么算？

## 从一个场景开始

用车手册助手上线后，司机问：「满载时胎压调到多少？」

检索命中的块是：「满载或长途高速时需要上调，数值见下一行。」

模型老老实实回答：「满载时需要上调胎压，具体数值请查看手册。」——司机等于没问。

真正的数字「前轮 2.5 bar，后轮 2.7 bar」就在下一行，但被切进了另一个块。那个块里只有「上调后」和数字，没有「胎压」「满载」这些词，所以检索不到。

把块切大一点？那「胎压」一节会和「空调」一节混在一起，向量变得模糊，检索反而不准。

块大小两头为难，问题出在：我们默认「检索用的块」和「回答用的块」必须是同一个。

## 一句话总结

小块负责「找得准」，大块负责「答得全」：用小块做检索，命中后返回它所属的完整章节；按文档结构切，让每块带上标题；改参数前后用同一套评测集比较。

## 先跑起来

按 Markdown 标题切成父块（章节），每个父块再切成小的子块；只有子块进向量库。检索命中子块后，换成它的父块返回。用玩具 embedding，不需要 API Key。

```python
# small_to_big.py —— 按标题切大块，再切小块检索；命中小块后返回所属大块（无需 API Key）
from langchain_core.embeddings import Embeddings
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_text_splitters import MarkdownHeaderTextSplitter, RecursiveCharacterTextSplitter

MANUAL = """# 用车手册
## 胎压
冷车标准胎压为 2.3 bar，每月检查一次。
满载或长途高速时需要上调，数值见下一行。
上调后：前轮 2.5 bar，后轮 2.7 bar。
## 空调
空调滤芯每 2 万公里更换。开启内循环可降低噪音。"""

class KeywordEmbed(Embeddings):                        # 玩具 embedding：数关键词
    VOCAB = ["胎压", "满载", "高速", "空调", "滤芯", "bar"]
    def embed_documents(self, texts): return [self.embed_query(t) for t in texts]
    def embed_query(self, t): return [float(t.count(w)) for w in self.VOCAB]

# 1) 先按标题切成「父块」，标题进 metadata
parents = MarkdownHeaderTextSplitter([("#", "h1"), ("##", "h2")]).split_text(MANUAL)
# 2) 每个父块再切成「子块」，子块记住父块编号
child_splitter = RecursiveCharacterTextSplitter(chunk_size=30, chunk_overlap=0)
children = []
for pid, p in enumerate(parents):
    for c in child_splitter.split_documents([p]):
        c.metadata["parent_id"] = pid
        children.append(c)
store = InMemoryVectorStore(KeywordEmbed())
store.add_documents(children)                          # 只有子块进向量库
print(f"父块 {len(parents)} 个，子块 {len(children)} 个")

def retrieve(q, k=2, small_to_big=True):
    hits = store.similarity_search(q, k=k)
    if not small_to_big:
        return [h.page_content for h in hits]
    pids = list(dict.fromkeys(h.metadata["parent_id"] for h in hits))  # 去重且保序
    return [f"[{parents[i].metadata['h2']}] {parents[i].page_content}" for i in pids]

EVAL = [("满载时胎压调到多少", "2.5 bar"), ("空调滤芯多久换", "2 万公里")]
for mode in (False, True):
    ok = sum(any(ans in t for t in retrieve(q, small_to_big=mode)) for q, ans in EVAL)
    print(f"\n== small_to_big={mode}  答案命中 {ok}/{len(EVAL)}")
    for t in retrieve(EVAL[0][0], small_to_big=mode): print("  ", t.replace("\n", " / "))
```

运行：`pip install -U langchain-core langchain-text-splitters && python small_to_big.py`

真实输出（2026-12-08，Python 3.13.18，langchain-core 1.9.2，langchain-text-splitters 1.2.0）：

```text
父块 2 个，子块 4 个

== small_to_big=False  答案命中 1/2
   冷车标准胎压为 2.3 bar，每月检查一次。
   满载或长途高速时需要上调，数值见下一行。

== small_to_big=True  答案命中 2/2
   [胎压] 冷车标准胎压为 2.3 bar，每月检查一次。 / 满载或长途高速时需要上调，数值见下一行。 / 上调后：前轮 2.5 bar，后轮 2.7 bar。
```

该看的地方：

- 只返回子块时，命中的两块都在「胎压」一节，但都没有 2.5 bar。这就是场景里的问题。
- 换成父块后，两个子块属于同一章节，去重后只返回**一个**父块，答案就在里面。
- 带数字的那个子块「上调后：前轮 2.5 bar…」始终没被检索到：标题「胎压」被切进了 metadata，子块正文里没有这个词。这是核心概念 2 要修的问题。

## 核心概念

### 1. 检索单位 ≠ 返回单位（small-to-big）

- **是什么**：把文档切两层。小的子块拿去做 embedding 和检索；每个子块在 metadata 里记住父块编号；命中后，交给模型的是父块（比如整个章节）。
- **没有它会怎样**：只能在一个块大小上妥协。块小，答案被切散（输出里的「数值见下一行」）；块大，一个向量要代表好几个话题，检索变模糊，还更费 token。LangChain 的切分文档原话也是：小块匹配精确但可能缺上下文，大块上下文多但话题会混在一起。
- **对应你熟悉的**：列表页 RecyclerView 里只放摘要用于定位，点进去打开详情页看完整内容。

LangChain 有现成封装 `ParentDocumentRetriever`（在 `langchain-classic` 包里），原理和上面手写的一样。

### 2. 按结构切，子块要带上标题

- **是什么**：先按文档自己的结构（Markdown 标题、HTML 标签、代码的函数）切出章节，再在章节内按长度切。标题信息不能丢：要么保留在正文里，要么在 embedding 前拼到子块前面。
- **没有它会怎样**：`MarkdownHeaderTextSplitter` 默认 `strip_headers=True`，会把标题从正文挪到 metadata。向量库只对正文做 embedding，于是「上调后：前轮 2.5 bar」这块里没有「胎压」，问胎压时搜不到它。
- **官方做法**：Claude Cookbook 的 RAG 指南就是按标题切块，embedding 时把文本写成 `Heading: 标题 + Chunk Text: 正文`。Anthropic 的 Contextual Retrieval 走得更远，用模型给每块补一句上下文说明（第一轮 Day 11 讲过）。
- **对应你熟悉的**：日志里每行都带 TAG，单独拿出一行也知道它属于哪个模块。

### 3. 返回之前：去重，并控制父块大小

- **是什么**：多个子块可能属于同一个父块，返回前按父块编号去重（代码里的 `dict.fromkeys`，既去重又保留排名顺序）。父块也要有上限：章节太长时，用第二个 splitter 把父块切到可控大小（比如 1000–2000 字符），而不是整篇文档。
- **没有它会怎样**：不去重，同一章节重复出现，占满上下文；父块不限大小，命中一句话就塞进一整本手册，又回到「上下文太多、模型分心」的老问题。Anthropic 的实验里，给模型 20 块比 5 块、10 块效果好，但也提醒块太多会让模型分心。

### 4. 改参数，就用同一套评测集比

- **是什么**：准备一组固定的「问题 → 标准答案（或应命中的段落）」，每次改切分大小、重叠、策略后重建索引，跑同一套题对比。代码里用的是最简单的「答案字符串是否出现在返回文本中」。
- **没有它会怎样**：凭几次手动提问的感觉调参，很容易修好一个问题、弄坏另一个。
- **要注意**：开了 small-to-big 后，「命中」应该在**返回给模型的单位**上算。如果标注的是子块编号，子块一换，标注就失效；用答案文本或父块编号做标注更稳定。Anthropic 报告的指标是「1 − recall@20」，即前 20 块里漏掉相关内容的比例。

## 高频面试题

**Q1：RAG 的块应该切多大？**

- 没有通用最佳值；常见起点是几百到一千字符，重叠取块大小的 10%–20%。
- 先按文档结构切，再在章节内按长度切。
- 用评测集看症状调：缺上下文就加大或加重叠，内容太杂就减小。
- 如果两头冲突，用 small-to-big，让检索块和返回块分开。

**Q2（追问）：用了父子块，父块应该多大？整篇文档当父块行不行？**

- 一般不行：父块太大会挤占上下文、让模型分心，也更贵。
- 父块用章节，或用第二个 splitter 限制到一两千字符。
- 多个子块命中同一父块时去重；不同父块按最高子块得分排序。
- 知识库很小（Anthropic 的参考线是 20 万 token 以内）时，可以直接整库放进提示词，配合提示词缓存，不做 RAG。

**Q3（场景题）：检索命中的块写着「数值见下一行」，模型答不出具体数字，你怎么修？**

- 先确认：答案所在的块有没有被检索到？没有的话看它为什么排不上（这里是缺标题词）。
- 给子块补上标题（保留标题或拼到 embedding 文本前）。
- 改成 small-to-big，命中后返回整节。
- 把这道题加进评测集，防止以后回退。

**Q4（追问）：改了切分策略，评测标注会不会失效？怎么设计评测才稳？**

- 会：标注绑在块编号上，重新切分后编号全变。
- 标注绑在答案文本或文档位置（来源 + 起始偏移，`add_start_index=True`）上。
- 指标在返回给模型的单位上算，比如 recall@k、答案是否出现在返回文本中。
- 检索指标之外，再抽样看端到端答案是否正确。

## 常见误区

1. **「块越小检索越准，所以越小越好」**：块小只是让向量更聚焦，但交给模型的信息也变少了。检索准和回答全是两件事，要分开解决。
2. **「标题已经存在 metadata 里了，检索就能用上」**：向量库默认只对正文做 embedding，metadata 只能用来过滤和展示。想让标题参与相似度计算，必须把它放进被 embedding 的文本里。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：建父子块 + small-to-big 检索**（取自 `small_to_big.py`）

```python
# 按一级、二级标题把手册切成父块，标题存进 metadata
parents = MarkdownHeaderTextSplitter([("#", "h1"), ("##", "h2")]).split_text(MANUAL)
# 准备一个按长度切小块的 splitter
child_splitter = RecursiveCharacterTextSplitter(chunk_size=30, chunk_overlap=0)
# 用来收集所有子块
children = []
# 遍历每个父块，同时拿到它的编号
for pid, p in enumerate(parents):
    # 把这个父块切成若干子块
    for c in child_splitter.split_documents([p]):
        # 子块记住自己属于哪个父块
        c.metadata["parent_id"] = pid
        children.append(c)
# 建向量库，只把子块放进去
store = InMemoryVectorStore(KeywordEmbed())
store.add_documents(children)

# 检索：默认命中子块后换成父块返回
def retrieve(q, k=2, small_to_big=True):
    # 先在子块里找最像的 k 个
    hits = store.similarity_search(q, k=k)
    # 不开 small-to-big 时，直接返回子块正文
    if not small_to_big:
        return [h.page_content for h in hits]
    # 取出父块编号，去重并保留排名顺序
    pids = list(dict.fromkeys(h.metadata["parent_id"] for h in hits))
    # 返回父块正文，前面带上章节标题
    return [f"[{parents[i].metadata['h2']}] {parents[i].page_content}" for i in pids]
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `MarkdownHeaderTextSplitter` 用 `split_text`（输入字符串）；子块这一步要用 `split_documents([p])`（输入 Document 列表），这样父块的 metadata 才会带到子块上。
- 去重用 `list(dict.fromkeys(...))`，不要用 `set(...)`：集合会打乱顺序，排名第一的父块可能跑到后面。
- `similarity_search` 返回的是 Document，取编号要写 `h.metadata["parent_id"]`，不是 `h.parent_id`。

**昨日复习**：「综合打分检索 + 后台整合」（Day 9 的 `recall` 和 `consolidate`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `small_to_big.py` 的基础上：

1. 让带数字的子块也能被搜到：把 `MarkdownHeaderTextSplitter` 改成 `strip_headers=False`，或者在建子块时把 `c.page_content` 改成 `f"{p.metadata['h2']}：{c.page_content}"`。用 `store.similarity_search_with_score(q, k=4)` 打印分数：带数字的子块应从 0 分升到第三名（作者实测 0.0 → 0.32）。再把 `k` 改成 3，看关闭 small-to-big 时命中数能不能变成 2/2。
2. 在评测集里加一题「冷车胎压多少」（答案 2.3 bar），对比 `k=1` 和 `k=2` 两种模式的命中数。
3. 给父块加上限：用一个 `chunk_size=60` 的 splitter 再切一遍父块，观察「胎压」一节被分成几个父块，答案还在不在。

## 读后自测

1. 切块时为什么「小块检索准、大块回答全」会冲突？small-to-big（父子块）怎么同时拿到两头的好处？——见「从一个场景开始」「核心概念 1」
2. 按标题切分后，子块里看不到标题，会出什么问题？怎么修？——见「先跑起来」「核心概念 2」
3. 你改了切分参数，怎么证明它变好了？评测时「命中」该怎么算？——见「核心概念 4」

## AI 历史知识点：text-embedding-ada-002 统一嵌入模型（2022，OpenAI）

**是什么**：OpenAI 推出的第二代文本嵌入模型，把文本变成 1536 维的向量，一个模型同时用于文本搜索、文本相似度和代码搜索。

**何时由谁提出**：2022 年 12 月 15 日，OpenAI 在官方博客《New and improved embedding model》中发布。它取代了此前五个分工不同的模型（text-similarity、text-search-query、text-search-doc、code-search-text、code-search-code）。

**为什么重要**：上下文长度从 2048 提升到 8192 token；向量维度只有 davinci-001 嵌入的八分之一；新模型价格比同尺寸旧模型降低 90%，与旧 Davinci 模型效果相当或更好，价格低 99.8%。从这以后，「调一个 API 拿到通用向量」变得又便宜又简单，向量检索成为 2023 年 RAG 应用爆发的基础设施。官方也写明了局限：在 SentEval 线性探测分类上不如 text-similarity-davinci-001。

**和今天的趋势有什么联系**：embedding 变得通用，切分就成了 RAG 里最影响效果的环节之一。8192 token 的输入上限让人可以把大块直接拿去向量化，但一个向量要概括的内容越多就越模糊，这正是今天 small-to-big 要解决的问题。

来源：[New and improved embedding model - OpenAI](https://openai.com/index/new-and-improved-embedding-model/)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| `MarkdownHeaderTextSplitter` | 参数 `headers_to_split_on=[("#","Header 1"), ...]`、`strip_headers`（默认 True，标题移出正文）、`return_each_line`（默认 False）；方法 `split_text(str)` |
| 二次切分 | 标题切分后用 `RecursiveCharacterTextSplitter(...).split_documents(...)`；重叠只在章节内生效，不跨章节；标题 metadata 保留 |
| `RecursiveCharacterTextSplitter` | `chunk_size`、`chunk_overlap`；按 token 计：`.from_tiktoken_encoder(encoding_name="cl100k_base", chunk_size=256, chunk_overlap=32)`；代码：`.from_language(language=Language.PYTHON, ...)` |
| `add_start_index=True` | 在 metadata 记录子块在原文中的起始位置，用于引用和稳定的评测标注 |
| `ParentDocumentRetriever` | 位于 `langchain-classic`（`langchain_classic.retrievers.parent_document_retriever`）；继承 `MultiVectorRetriever`；要点：`vectorstore` 存子块、`docstore`/`byte_store` 存父块、子块 splitter、可选父块 splitter（不传则原始文档即父块）、要保留到子块的 metadata 字段、检索方式（similarity 或 MMR） |
| 语义切分 | 按相邻句子 embedding 差异找边界；在不再维护的 `langchain-experimental` 包里，官方建议新项目优先用递归或结构化切分 |
| 重叠起点 | 块大小的 10%–20% |
| Anthropic 检索实验 | 指标 1 − recall@20；基线 5.7% → 上下文嵌入 3.7% → 再加上下文 BM25 2.9% → 再加重排 1.9%；给模型 5/10/20 块中 20 块最好 |
| 不做 RAG 的阈值 | 知识库少于约 20 万 token（约 500 页）时，可直接整库放入提示词并配合提示词缓存 |
| Claude Cookbook RAG 指南 | 按标题切块；embedding 文本为 `Heading: ... Chunk Text: ...`；`voyage-2`，top-3，相似度阈值 0.75；指标 Precision、Recall、F1、MRR@k、端到端准确率（LLM 评审） |

### 来源说明

- 示例用玩具 embedding，只为演示父子块逻辑；真实系统换成正式的 embedding 模型即可。
- `ParentDocumentRetriever` 的参考页没有列出完整构造参数，表中参数名以文字说明为准，使用前请看源码。
- AI 历史知识点来自 OpenAI 官方博客，属于非 LangChain/Claude 来源。

### 延伸学习

- Claude Cookbook《Retrieval augmented generation》：从基础 RAG 到摘要索引、重排的三级演进和评测方法。
- LangChain 文档《Chunk documents for retrieval》：切分策略总览。

### 参考资料

- [Chunk documents for retrieval - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/chunking)
- [Split markdown - Docs by LangChain](https://docs.langchain.com/oss/python/integrations/splitters/markdown_header_metadata_splitter)
- [ParentDocumentRetriever - LangChain Reference](https://reference.langchain.com/python/langchain-classic/retrievers/parent_document_retriever/ParentDocumentRetriever)
- [Contextual retrieval in AI systems - Anthropic](https://www.anthropic.com/research/contextual-retrieval)
- [Retrieval augmented generation - Claude Cookbook](https://platform.claude.com/cookbook/capabilities-retrieval-augmented-generation-guide)
