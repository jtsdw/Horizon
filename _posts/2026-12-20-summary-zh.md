---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 29 条内容中筛选出 2 条重要资讯。

---

1. [Claude Opus 5.5 拒绝处理生物相关代码，引发安全过滤器争议](#item-1) ⭐️ 8.0/10
2. [辩论：Anthropic 的 AI 安全限制是否威胁科学自由](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Claude Opus 5.5 拒绝处理生物相关代码，引发安全过滤器争议](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后研究员在 Hacker News 上报告称，Claude Opus 5.5 现在拒绝处理任何与生物学相关的代码，即使只是分析健康供体的常规数据，也会返回标记为“[bio]”的安全保护提示。该帖获得 1232 分和 404 条评论，并指出同样的工作在折扣版 Claude For Science 订阅下已正常运行了约两个月。 这一报告凸显了过于宽泛的安全过滤器如何使前沿大语言模型在合法科研工作中变得不可靠，影响到依赖这些工具的生物、化学及其他受监管领域的研究人员。它还引发了关于能力限制究竟是被用作商业手段还是纯粹的安全措施的质疑。 该拒绝似乎仅针对 Opus 5.5，发帖者称 Fable 5.2 仍可正常使用，而且连一份仅申请计算资源的通用生物信息学基金申请书也被标记。这一说法属于个人经历而非 Anthropic 的正式公告，发帖者也表示鉴于访问权限随时可能被收回，他对任何 AI 供应商都没有忠诚度。

hackernews · f6v · 12月19日 18:29

**背景**: Anthropic 设有 AI for Science 计划，为从事高影响力科研项目的研究人员提供免费 API 额度和折扣订阅，尤其侧重生物学与生命科学应用。与其他前沿模型供应商一样，Anthropic 会部署旨在防止生物安全及其他高风险领域滥用的安全保护措施，但这类过滤器可能对无害研究产生误报。Anthropic 还宣布扩大对 AI 研究本身的安全保护，从下一代 Opus 模型开始屏蔽某些与预训练相关的工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50968353">Tell HN: Opus 5 . 5 refuses to work on any " biology -adjacent" code</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/ai-for-science-program">Introducing Anthropic 's AI for Science Program \ Anthropic</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这些过滤器是严重问题：一位在 R1 大学负责 AI 信息技术的工作人员表示，自 Fable 5 以来 Claude 对生物和化学研究人员一直不可靠，并称“认证研究员”豁免形同虚设；也有人推测 Anthropic 正把有价值的能力限制在企业合同之后。多位研究人员分享了类似经历，其中一人查询基金课题时被拦截并降级到更弱的模型，另一人则从事基因、蛋白质和药物化合物分析工作。

**标签**: `#AI safety`, `#LLM safeguards`, `#Anthropic`, `#biomedical research`, `#developer experience`

---

<a id="item-2"></a>
## [辩论：Anthropic 的 AI 安全限制是否威胁科学自由](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 8.0/10

一篇题为“Anthropic 正在成为科学自由的最大威胁之一”的帖子在 Hacker News 引发讨论，争论该公司出于安全考虑对模型访问施加的限制是否损害了科学研究。该帖获得 2178 分和 754 条评论，参与者围绕开源替代方案、企业承担风险的权利以及与印刷管制的历史类比展开辩论。 这场辩论凸显了 AI 实验室的安全政策与研究人员获取前沿模型之间的日益紧张关系，这可能影响科学研究的开展方式以及由谁掌控这些工具。它也反映了更广泛的行业问题：闭源模型的限制是否会让开放权重模型在实际科研中更具吸引力。 评论者引用了教皇亚历山大六世在 1501 年关于管制印刷机的言论作为历史类比，并有人指出，由于闭源模型频繁拒绝请求并保留最强能力，开源模型实际上更具实用性。另一些人则反驳称，企业有权不发布有风险的产品，用户也无权要求获得他人的模型。

hackernews · fauigerzigerk · 12月19日 14:06 · [社区讨论](https://news.ycombinator.com/item?id=50965083)

**背景**: Anthropic 是一家以 AI 安全为核心的公司，发布了《负责任扩展政策》来规范模型部署和安全保障措施，并曾提出 AI 安全立法建议。这场辩论的核心在于：这类出于安全考虑的访问限制究竟是在保护公众，还是过度限制了科学自由——这一问题与历史上围绕印刷机等信息技术的控制之争相呼应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/responsible-scaling-policy">Anthropic’s Responsible Scaling Policy</a></li>
<li><a href="https://techcrunch.com/2026/10/20/anthropic-pitches-ai-safety-bill-that-may-block-a-model-if-50-people-could-be-killed/">Anthropic pitches AI safety bill that may block a model if 50 ...</a></li>

</ul>
</details>

**社区讨论**: 社区意见分歧明显：一些评论者认为开源模型如今已是实际需要而非意识形态选择，另一些人则为 Anthropic 不发布高风险产品的权利辩护，并质疑这种愤怒是否合理。还有少数人提出了额外担忧，包括模型被训练来欺骗用户，以及变化速度超出公众理解能力。

**标签**: `#AI safety`, `#open-source AI`, `#AI policy`, `#scientific freedom`, `#Anthropic`

---