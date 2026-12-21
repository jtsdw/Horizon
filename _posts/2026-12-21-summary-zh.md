---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 36 条内容中筛选出 1 条重要资讯。

---

1. [研究员曝光 Gemini 聊天标题实时信息流漏洞](#item-1) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [研究员曝光 Gemini 聊天标题实时信息流漏洞](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

一名安全研究员发现并报告了一个漏洞，该漏洞会暴露所有人 Gemini 聊天标题的实时信息流，而该问题耗时 70 天才被修复。此次披露引发了人们对谷歌安全实践以及漏洞赏金金额的担忧。 该漏洞暴露了大型 AI 产品中可能敏感的用户数据，而长达 70 天的修复周期和相对有限的赏金可能削弱人们对谷歌安全流程的信任。企业客户也可能担心其企业版 Gemini 账户是否受到影响。 研究员获得了 31,337 美元的赏金，评论者指出这个带有极客风格的数字对于如此严重的问题似乎偏低。目前尚不清楚被暴露的信息流是仅包含消费者 @gmail.com 账户，还是也包括位于独立 Cloud 组织中的企业账户。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**背景**: Google Gemini 是谷歌的 AI 助手和聊天机器人，聊天标题可能透露用户所提问题的敏感信息。谷歌通过 Google Bug Hunters 运营漏洞奖励计划（VRP），向报告安全漏洞的研究人员支付赏金。暴露聊天标题的实时信息流表明后端或 API 配置错误导致数据跨用户泄露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bughunters.google.com/">Google Bug Hunters - Google Bug Hunters</a></li>
<li><a href="https://gemini.google.com/">Google Gemini</a></li>

</ul>
</details>

**社区讨论**: 评论者对如此明显的漏洞进入生产环境表示震惊，并质疑质量保证为何没有发现它。许多人对 70 天的修复时间感到愤怒，一些人质疑 31,337 美元的赏金对于可能造成公关危机的问题是否过低。还有人想知道企业版 Gemini 账户是否也被暴露。

**标签**: `#security`, `#privacy`, `#Google Gemini`, `#bug bounty`, `#AI`

---