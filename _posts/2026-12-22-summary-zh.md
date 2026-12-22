---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 46 条内容中筛选出 2 条重要资讯。

---

1. [Anthropic 拒绝提供分词器，引发 AI 安全政策辩论](#item-1) ⭐️ 8.0/10
2. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 拒绝提供分词器，引发 AI 安全政策辩论](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

Anthropic 已开始拒绝提供其分词器的请求，并在一项相关政策公告中表示，从下一代 Opus 模型开始，将阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展性的工作，且适用于所有模型规模。Hacker News 上关于此次拒绝的讨论获得了 1576 分和 474 条评论。 该政策影响了依赖分词器访问进行可解释性研究、安全分析和应用开发的科研人员与工程师，并引发疑问：限制此类基础组件究竟是合理的安全措施，还是反竞争壁垒。这也凸显了 AI 实验室的安全护栏与开发者对其平台可靠性期望之间日益加剧的紧张关系。 公告明确将阻止涉及预训练数据、分词器、模型架构、优化器和扩展性的工作，覆盖所有模型规模，并从下一代 Opus 模型开始生效。评论者指出，Anthropic 的分词器并非标准实现且未开源，与广泛使用的 BPE 分词器不同，而大多数分词研究并未在 BPE 基础上取得实质性改进。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**背景**: 分词器将原始文本转换为大语言模型处理的子词单元，是模型理解和生成语言的基础。大多数开源模型使用字节对编码（BPE），但 Anthropic 的分词器是专有且非标准的，使外部分析变得困难。Anthropic 已发表关于用蜜标（honeytokens）约束 AI 智能体以及处理拒绝字符串的研究，反映出其更广泛地控制模型使用和研究方式的努力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/honeytokens">Containing AI agents with honeytokens \ Anthropic</a></li>
<li><a href="https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals">Handle streaming refusals - Claude Platform Docs</a></li>
<li><a href="https://aisecuritywire.com/research/tokenizer-inconsistency-attacks-safety-classifiers-llm-2026/">Tokenizer Inconsistency Attacks: Safety… | AI Security Wire</a></li>

</ul>
</details>

**社区讨论**: 评论者大多持批评态度，一位软件工程师认为 Anthropic 的限制使其工具变得不可靠，并称 AI 安全对人类构成的危险甚于 AI 本身。一位分词研究者指出，大多数分词研究并未比 BPE 改进多少，而 Anthropic 的非标准分词器是个例外；另一位开发者则将这种拒绝比作在 RAG 应用中被告诉能写什么代码、不能写什么代码。

**标签**: `#AI safety`, `#tokenization`, `#LLM`, `#Anthropic`, `#policy`

---

<a id="item-2"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 宣布推出 Claude Opus 5.6 和 Claude Sonnet 5.6，并同步发布了一份系统卡，记录了模型能力、安全评估和部署决策。此次发布因过于严格的安全过滤器而引发社区强烈关注，这些过滤器会拒绝无害的请求。 这是 Anthropic 的一次重要前沿模型发布，社区反应凸显了 AI 安全护栏与数学、机器学习等合法研究用例之间日益加剧的紧张关系。关于误报拒绝的争论可能会影响开发者和研究人员在竞争性模型提供商之间的选择。 系统卡以 PDF 形式发布在 Anthropic 的资产域名上，社区报告指出安全过滤器现在会针对密码分析、数学和生物学等主题触发，一些用户注意到 Sonnet 5.6 现在也受到了此前仅影响 Opus 5.5 的保障措施覆盖。Anthropic 表示，它宁愿一开始过于严格，然后随着时间推移缩小保障范围，也不愿冒被滥用的风险。

hackernews · _hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**背景**: 系统卡是一份描述模型或产品能力、安全评估和负责任部署决策的文件，它超越了简单的模型卡，涵盖了安全过滤器和人工审核层。Anthropic 是一家 AI 安全与研究公司，每次发布 Claude 时都会发布这些卡片。误报拒绝是指模型的安全过滤器因高灵敏度阈值或关键词组合而拒绝无害请求，这是 LLM 护栏中一个已知的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>
<li><a href="https://aicompliancevendors.com/tools/ai-model-card-generator">AI Model Card Generator (2026) | AI Compliance Vendors</a></li>
<li><a href="https://cogitodaily.com/articles/avoiding-safety-traps-6-llm-prompting-hacks">Avoiding Safety Traps: 6 LLM Prompting Hacks | CogitoDaily</a></li>

</ul>
</details>

**社区讨论**: 评论者报告称，Opus 5.6 立即以密码分析标记拒绝了合法的数学问题——包括一个 Busy Beaver 停机问题和一个香农熵/柯尔莫哥洛夫复杂度问题——有人称其对数学毫无用处。其他人指出，生物学保障措施已经加强了数周，Sonnet 现在也被覆盖，暗示认证生命科学组织计划可能成为唯一的专业途径；一些人支持 Anthropic 严格优先的做法，而另一些人则表示已切换到竞争模型。

**标签**: `#AI/ML`, `#LLM`, `#Anthropic`, `#AI Safety`, `#Model Release`

---