# Day 11 · RAG 进阶（第三轮：一个问题问了两件事，怎么改写才能检索全）（2026-12-09）

## 今日 AI 动态（2026-12-09）

### 趋势观察

本期三条动态里有两条和「Agent 的身份与安全」有关：Anthropic 让托管 Agent 以自己的身份调用受 OAuth 保护的 MCP 服务器，OpenAI 公开了用 Codex 发现并临时防护高危漏洞的完整过程。Agent 正从「借用户的密钥干活」转向「有自己的身份、权限可审计」。另一条是图像编辑模型继续进入办公套件。

### 今日要点

- Anthropic：Claude Managed Agents 的「工作负载授权」进入 beta，Agent 调用 MCP 服务器不再需要你保管密钥。
- OpenAI：披露安全团队用 Codex 和 Daybreak 模型发现 Exchange / SharePoint 共用组件里的漏洞链，并协同微软修复。
- Google：Workspace 里的 Google Pics 升级到 Nano Banana 3，支持把物体拆成图层编辑。

### 分公司动态

#### 1. Anthropic / Claude

**[Claude Platform 发布说明：workload authorization grants（beta）](https://platform.claude.com/docs/en/release-notes/overview.md)**（2026-12-08）

Claude Managed Agents 新增「工作负载授权」（属于 agent identity 的一部分）：Agent 可以以自己的身份调用受 OAuth 保护的 MCP 服务器，开发者不用再存一份密钥。目前需申请开通。同日，集中管理（Centralized Management）结束 beta，企业可在 admin.claude.com 创建跨组织的 Admin API Key。

**为什么重要**：Agent 有了独立身份，权限可以单独授予、单独吊销，这是 Day 23「安全」里最小权限和可审计的基础设施。

#### 2. OpenAI

**[Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai/)**（2026-12-08）

Searchlight Cyber 的研究员借助 Codex 和 OpenAI 的 Daybreak 模型，在 Windows 上 .NET 的共享组件里发现了一条逻辑漏洞链（NemesIIS），影响 Exchange Server 和 SharePoint Server。OpenAI 与对方联合报告给微软并通知了 CISA；在补丁出来前，又用 Codex 在实验室里设计和测试了临时防护。Daybreak 的使用范围已扩大到可信研究人员、安全公司和开源维护者。

**为什么重要**：这是「编程 Agent 进入漏洞发现 + 缓解全流程」的公开案例，也说明强能力模型正在按「可信用户分级开放」。

#### 3. Google

**[Google Pics upgrades to Nano Banana 3 with layer editing](https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html)**（2026-12-08）

Workspace 的图像工具 Google Pics 换用 Nano Banana 3：多轮编辑、文字渲染和光照一致性更好；可一键移除或替换物体，可把物体拆成独立图层再移动、缩放后融回画面。Rapid Release 域 12 月 8 日起推送，Scheduled Release 域 12 月 15 日起。

**为什么重要**：图像模型从「生成一张图」走向「可分层的编辑工具」，交互方式越来越像传统设计软件。

### 动态来源

- [Claude Platform Release Notes](https://platform.claude.com/docs/en/release-notes/overview.md)
- [Scaling a coordinated response to critical vulnerabilities - OpenAI](https://openai.com/index/vulnerability-response-with-ai/)
- [Google Pics upgrades to Nano Banana 3 - Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html)

---

> 第三轮说明：第一轮讲了混合检索、重排、查询改写和 GraphRAG 的全景，第二轮讲了「重排救不回漏召回」和多轮追问改写。今天只讲一个更细的问题：**一句话里包含两件事时，为什么单次检索总漏一半？改写成几个查询之后，结果怎么合并、哪种改写会帮倒忙？**

## 读前三问

1. 用户一句话问了两件事，单次检索为什么容易只找回其中一件？「多查询」和「子问题分解」有什么区别？
2. 多个查询各检索一次，结果怎么合并？简单去重并集有什么问题？
3. HyDE 是什么？什么样的问题用了 HyDE 反而更差？

## 从一个场景开始

冬天，司机问车机助手：「冬天开暖风，续航掉得厉害正常吗？」

这句话其实问了两件事：低温本身让续航下降多少？暖风到底多耗电？

检索返回了两块：一块讲「冬季续航会减少 20%–30%」，另一块讲「仪表显示的续航是估算值」。两块都和「续航」高度相关，于是把位置占满了。讲「暖风是主要耗电来源，座椅加热更省电」的那一块排在第三，没进 top-2。

模型只能回答「低温影响续航，正常」，最有用的那句「开座椅加热代替暖风」完全没提。

问题不在 embedding 不准，而在**一个向量要同时代表两件事**：它会被其中词更多、文档更多的那件事拉走。

## 一句话总结

一个问题含多个信息需求时，先让模型把它拆成几个独立的子查询分别检索，再合并去重；合并要控制总量和排序。HyDE 适合短而抽象的问题，遇到编号、数字这类精确信息会编错，不能用。

## 先跑起来

用 `MultiQueryRetriever` 把问题交给「模型」改写成两个子查询，各检索一次再合并；另外演示 HyDE 把故障码编错的情况。用玩具 embedding 和固定输出的假模型，不需要 API Key。

```python
# query_expand.py —— 一个问题两件事：单查询漏召回，分解成子查询后补齐；HyDE 编错故障码（无需 API Key）
from langchain_core.documents import Document
from langchain_core.embeddings import Embeddings
from langchain_core.language_models import FakeListLLM
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_classic.retrievers.multi_query import MultiQueryRetriever

class KeywordEmbed(Embeddings):                       # 玩具 embedding：数关键词
    VOCAB = ["冬", "续航", "电池", "暖风", "耗电", "P0A80", "P0A08", "故障", "显示"]
    def embed_documents(self, texts): return [self.embed_query(t) for t in texts]
    def embed_query(self, t): return [float(t.count(w)) for w in self.VOCAB]

DOCS = {"A": "冬季低温时电池活性下降，续航通常减少 20%-30%。",
        "B": "暖风用 PTC 加热，是主要耗电来源；座椅加热比暖风省电。",
        "C": "冬季仪表显示的续航是估算值，续航会随近期能耗变化。",
        "D": "故障码 P0A80：动力电池组需检测，请尽快到店。",
        "E": "故障码 P0A08：DC/DC 变换器故障，12V 电池可能亏电。"}
store = InMemoryVectorStore(KeywordEmbed())
store.add_documents([Document(t, metadata={"id": k}) for k, t in DOCS.items()])
base = store.as_retriever(search_kwargs={"k": 2})
ids = lambda docs: [d.metadata["id"] for d in docs]

Q1 = "冬天开暖风，续航掉得厉害正常吗？"               # 一个问题里有两件事
print("单查询    :", ids(base.invoke(Q1)))
# 「LLM」把问题分解成两个子查询（假模型，固定返回，每行一个）
fake = FakeListLLM(responses=["冬季低温对续航的影响\n开暖风耗电多不多"])
mq = MultiQueryRetriever.from_llm(retriever=base, llm=fake, include_original=True)
print("子查询合并:", ids(mq.invoke(Q1)))

Q2 = "P0A80 是什么故障"
# HyDE：先让「LLM」写一段假想答案，再拿假想答案去检索；模型把编号记错成了 P0A08
hypo = "故障码 P0A08 一般表示电池相关故障，影响电池充电，需要检测。"
print("原问题检索:", ids(base.invoke(Q2)))
print("HyDE 检索 :", ids(base.invoke(hypo)))
```

运行：`pip install -U langchain-core langchain-classic && python query_expand.py`

真实输出（2026-12-09，Python 3.13.18，langchain-core 1.9.2，langchain-classic 1.1.0）：

```text
单查询    : ['C', 'A']
子查询合并: ['C', 'A', 'B', 'E']
原问题检索: ['D', 'E']
HyDE 检索 : ['E', 'D']
```

该看的地方：

- 单查询的两个位置都被「续航」类文档（C、A）占了，讲暖风的 B 没进来。这就是场景里的问题。
- 拆成子查询后 B 回来了，但也多出了 **E（故障码）**：第二个子查询只有一篇相关文档，`k=2` 硬凑了一个零相关的结果。合并后结果从 2 条变成 4 条，这是核心概念 2 要处理的问题。
- HyDE 把排名第一的换成了错误的 P0A08。假想答案里编号写错了，检索就跟着错。

## 核心概念

### 1. 三种改写，治三种不同的病

| 方法 | 做什么 | 治什么病 |
|---|---|---|
| 多查询（multi-query） | 同一个问题换 3 种说法各搜一次 | 用户的说法和文档用词不一样 |
| 子问题分解（decomposition） | 拆成几个各管一件事的子查询 | 一句话里有多个信息需求 |
| HyDE | 先编一段「假想答案」，用它去搜 | 问题太短、和文档写法差别太大 |

- **是什么**：都是在检索之前改问题，区别在于「改成什么」。
- **没有它会怎样**：混合问题的向量会被其中一件事拉走（输出里的单查询）。
- **对应你熟悉的**：一个页面要两个接口的数据，你会并发发两个请求，而不是指望一个接口顺便把另一份也带回来。

`MultiQueryRetriever` 默认提示词是「生成 3 个不同版本的问题」，偏多查询；想做分解，换成自己的提示词即可，机制一样。

### 2. 合并：并集去重只是起点

- **是什么**：`MultiQueryRetriever` 的合并方式是「按查询顺序把结果拼起来，去掉重复」，不做重新排序。`include_original=True` 时原问题排在最后。
- **没有它会怎样**：如果不控制，结果数是「查询数 × k」，上下文变长、费用变高；每路固定取 k 条，还会把零相关的文档凑进来（输出里的 E）。
- **怎么改进**：① 合并后用 RRF 或重排模型统一排序，再截断到固定条数；② 给每路结果加相似度阈值，把凑数的去掉；③ 生成答案时要求模型引用块编号，方便核对。

### 3. HyDE 的边界：会编错的地方不能用

- **是什么**：HyDE（2022 年 Gao 等人提出）让模型先写一段「看起来像答案的文档」，再拿它的向量去检索。思路是「答案和答案更像」，假想文档里编错的细节，靠向量编码器的「模糊化」过滤掉。
- **没有它会怎样**：短问题（如「为什么冬天掉电快」）和长篇手册的向量差别大，召回差。
- **什么时候帮倒忙**：故障码、VIN、零件号、具体数值这类**精确信息**，模型一编错，向量就指向错误的文档（输出里的 P0A08）。
- **用法建议**：只对概念性问题触发；和原问题、BM25 一起检索后融合，不单独用；假想文档只用来检索，**绝不**交给生成环节。

### 4. 改写是有成本的，要按需触发

- **是什么**：每次改写多一次模型调用，加上 N 次检索。车机语音场景对延迟敏感。
- **触发条件**：句子里有并列结构（「和」「还有」「顺便」）、问题很短、或者第一次检索的重排分数偏低时，才走改写。
- **Agent 场景**：LangChain 文档提醒，Agent 本身就会根据对话决定搜什么，已经在做某种改写；单独的改写步骤更适合「每轮只检索一次」的两步 RAG 链。

## 高频面试题

**Q1：多查询、子问题分解、HyDE 三者有什么区别？分别什么时候用？**

- 多查询：换说法，治用词不匹配。
- 分解：拆需求，治一句话多件事。
- HyDE：编答案再搜，治短问题和长文档不像。
- 都会增加模型调用，按问题特征选择性触发。

**Q2（追问）：多路检索的结果，你怎么合并？**

- 先去重；`MultiQueryRetriever` 只做到这一步，顺序就是查询顺序。
- 再统一排序：RRF（只看排名）或重排模型（给绝对相关度）。
- 截断到固定条数，并对每路加相似度阈值，去掉凑数结果。
- 在评测集上对比合并前后的 recall 和上下文长度。

**Q3（场景题）：车机助手里，用户问「P0A80 是什么故障」，你接了 HyDE 之后准确率反而下降，为什么？怎么修？**

- 假想答案把故障码编错，检索被带偏到错误文档。
- 含编号、数值的问题跳过 HyDE，走 BM25 精确匹配。
- 或者 HyDE 和原问题两路一起检索再融合，原问题保底。
- 把这类问题加进评测集，作为回归用例。

**Q4（追问）：你在 Agent 里用了工具式检索，还需要单独做查询改写吗？**

- 不一定：Agent 会根据对话自己决定检索词，可以多次检索。
- 需要的情况：每轮只检索一次的两步 RAG 链，或者 Agent 多次检索仍漏文档。
- 可以把「分解」写进检索工具的描述，引导 Agent 拆开搜。
- 用日志统计 Agent 实际发出的检索词，再决定是否加改写。

## 常见误区

1. **「查询改写越多越好」**：每多一个查询，就多一次检索和更多结果。不排序、不截断，上下文会被无关内容塞满，回答反而变差。
2. **「HyDE 是通用增强，打开就行」**：HyDE 依赖模型先写出大致正确的内容。遇到模型不知道或容易编错的精确信息，它会把检索带向错误方向。

## 手写练习（禁用 AI，约 20 分钟）

**今日片段：建库 + 子查询检索 + HyDE 对照**（取自 `query_expand.py`）

```python
# 建内存向量库，embedding 用玩具关键词计数
store = InMemoryVectorStore(KeywordEmbed())
# 把每段文本包成 Document，编号放进 metadata，存入向量库
store.add_documents([Document(t, metadata={"id": k}) for k, t in DOCS.items()])
# 转成检索器，每次取 2 条
base = store.as_retriever(search_kwargs={"k": 2})
# 小工具：只取出结果的编号
ids = lambda docs: [d.metadata["id"] for d in docs]

# 一个问题里包含两件事
Q1 = "冬天开暖风，续航掉得厉害正常吗？"
# 直接用原问题检索一次
print("单查询    :", ids(base.invoke(Q1)))
# 假模型：固定返回两个子查询，用换行分隔
fake = FakeListLLM(responses=["冬季低温对续航的影响\n开暖风耗电多不多"])
# 多查询检索器：用模型生成子查询，并把原问题也加进去
mq = MultiQueryRetriever.from_llm(retriever=base, llm=fake, include_original=True)
# 每个查询各检索一次，合并去重后输出
print("子查询合并:", ids(mq.invoke(Q1)))

# 问一个故障码
Q2 = "P0A80 是什么故障"
# 假想答案：模型把编号记错了
hypo = "故障码 P0A08 一般表示电池相关故障，影响电池充电，需要检测。"
# 对照：原问题检索 vs 用假想答案检索
print("原问题检索:", ids(base.invoke(Q2)))
print("HyDE 检索 :", ids(base.invoke(hypo)))
```

**三步走**

1. 看着注释和代码，先手敲一遍全部注释，再手敲一遍代码（禁止复制粘贴）。
2. 不看任何东西，凭记忆手敲注释，再与原文核对。
3. 只看自己写的注释，手敲代码，再与原文核对。

**容易写错的地方**

- `Document(t, metadata={...})`：第一个位置参数是正文 `page_content`，编号要放进 `metadata`，不是直接写 `id=k`。
- `FakeListLLM(responses=[...])` 里是**一个**字符串，子查询用 `\n` 分隔；写成列表里放两个字符串，第二个会被当成下一次调用的输出。
- `MultiQueryRetriever` 用 `from_llm(retriever=..., llm=...)` 创建，导入路径是 `langchain_classic.retrievers.multi_query`，不在 `langchain_core` 里。

**昨日复习**：「建父子块 + small-to-big 检索」（Day 10 的 `small_to_big.py`），只做第③步：只看自己写的注释，手敲代码，再与原文核对。

## 动手练习（30 分钟）

在 `query_expand.py` 的基础上：

1. **去掉凑数结果**：不用 `MultiQueryRetriever`，自己对两个子查询分别调用 `store.similarity_search_with_score(q, k=2)`，只保留分数大于 0 的结果，再去重。看 E 是否消失。
2. **用 RRF 排序**：对每路结果按排名给分 `1 / (60 + rank)`，同一文档累加，按总分排序后取前 3。观察 B 排第几。
3. **HyDE 保底**：把「原问题检索」和「HyDE 检索」两路结果用第 2 步的 RRF 合并，看 D（正确答案）能否回到第一。

## 读后自测

1. 用户一句话问了两件事，单次检索为什么容易只找回其中一件？「多查询」和「子问题分解」有什么区别？——见「从一个场景开始」「核心概念 1」
2. 多个查询各检索一次，结果怎么合并？简单去重并集有什么问题？——见「核心概念 2」
3. HyDE 是什么？什么样的问题用了 HyDE 反而更差？——见「核心概念 3」

## AI 历史知识点：REALM 检索增强预训练（2020，Google Research）

**是什么**：REALM（Retrieval-Augmented Language Model Pre-Training）在语言模型旁边加了一个「知识检索器」：处理输入时先从外部语料（实验中是维基百科）检索相关段落，再和输入一起交给模型，而不是把所有知识都存在参数里。

**何时由谁提出**：Kelvin Guu、Ming-Wei Chang 等 Google Research 研究员于 2020 年提出，论文发表于 ICML 2020；Google Research 博客在 2020 年 8 月 12 日做了介绍，并开源了代码。

**为什么重要**：检索器不需要人工标注，靠「完形填空」式的掩码语言建模来训练：检索到的段落如果帮助模型猜对被遮住的词，就得到奖励。检索用最大内积搜索（MIPS，借助 Google 的 ScaNN），文档向量每 500 步异步更新一次仍然效果良好。在开放域 Natural Questions 上，约 3 亿参数的 REALM 比 110 亿参数的 T5 高出近 4 个点。博客作者认为它推动了后来端到端检索增强模型（包括 RAG）的研究。

**和今天的趋势有什么联系**：REALM 证明了「检索什么」可以直接影响模型效果，检索器值得被优化。今天讲的查询改写，是在不训练检索器的前提下，从「问什么」这一侧去改进检索。

来源：[REALM: Integrating Retrieval into Language Representation Models - Google Research Blog](https://research.google/blog/realm-integrating-retrieval-into-language-representation-models/)

## 参考区（用时查，不必通读）

### 细节速查

| 项 | 内容 |
|---|---|
| `MultiQueryRetriever` | `langchain_classic.retrievers.multi_query`；`from_llm(retriever, llm, prompt=默认模板, include_original=False)`；`parser_key` 已弃用 |
| 默认提示词 | 要求生成 3 个不同版本的问题，用换行分隔；解析器按行拆分 |
| 执行流程 | `generate_queries` → （`include_original` 时把原问题追加到**末尾**）→ 每个查询检索 → `unique_union` 去重，保留先出现的顺序，不重新排序 |
| LangChain 新写法 | 文档《Improve retrieval quality》：`init_chat_model(...).with_structured_output(SearchQueries)` 生成 1–3 个查询，检索工具里对每个查询 `similarity_search(q, k=4)`，按 `page_content` 去重 |
| HyDE 论文 | Gao, Ma, Lin, Callan，arXiv 2212.10496（2022-12-20）；ACL 2023；原文用 InstructGPT 生成假想文档，Contriever 编码 |
| RRF 常数 | `1 / (k + rank)`，k 常取 60（第二轮 Day 11 讲过） |
| 其他改写 | step-back（先问更泛的问题）、追问改写成独立问题（第二轮 Day 11）、按元数据构造过滤条件（query construction） |

### 来源说明

- 示例用玩具 embedding 和固定输出的假模型，只为演示检索与合并的逻辑；真实系统换成正式 embedding 和聊天模型即可。
- HyDE 的介绍来自原始论文，属于非 LangChain/Claude 来源；AI 历史知识点来自 Google Research 博客，也属于非 LangChain/Claude 来源。
- LangChain 博客《Query Transformations》本次跳转后未能打开，未引用。

### 延伸学习

- LangChain 文档《Improve retrieval quality》：多查询扩展、混合检索、重排的当前写法。

### 参考资料

- [Improve retrieval quality - Docs by LangChain](https://docs.langchain.com/oss/python/langchain/retrieval-optimization)
- [MultiQueryRetriever - LangChain Reference](https://reference.langchain.com/python/langchain-classic/retrievers/multi_query/MultiQueryRetriever)
- [Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE) - arXiv](https://arxiv.org/abs/2212.10496v1)
