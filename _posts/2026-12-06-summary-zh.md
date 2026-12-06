---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 13 条内容中筛选出 1 条重要资讯。

---

1. [Anthropic 与 OpenAI 披露密码学弱点但拒绝公开细节](#item-1) ⭐️ 10.0/10

---

<a id="item-1"></a>
## [Anthropic 与 OpenAI 披露密码学弱点但拒绝公开细节](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 10.0/10

Anthropic 与 OpenAI 于 2026 年 12 月 2 日发布联合声明，称近期由 AI 辅助的研究发现了一些在线使用的密码学存在弱点，但同时表示这些发现并非迫在眉睫的威胁，且 NIST 的后量子标准不受影响。两家实验室表示已限制对研究结果的访问、加强了最强大模型的安全防护，并且不会公开其方法或确切的发现时间线。 两家领先 AI 实验室联合披露密码学突破是重大行业事件，具有广泛的安全影响，并推动了包括 Amazon、Apple、Cloudflare、Google、Microsoft 和 Oracle 在内的全行业加速采用后量子密码学的呼吁。拒绝公开技术细节的决定也引发了关于研究伦理、保密性以及防御方如何做出知情风险管理选择的激烈辩论。 声明并未描述攻击本身，社区推测一种新算法可能将 N 位椭圆曲线密钥的安全强度从 N/2 位降至 N/3 位，但据称 RSA 方面没有变化。两家实验室引用图灵奖得主 Shafi Goldwasser 的观点，认为放缓合法研究无法阻止对手做出类似发现；而批评者指出，djb 等密码学家已说明某些椭圆曲线破解可以在不公开攻击方法的情况下公开证明。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**背景**: 椭圆曲线密码学（ECC）和 RSA 是广泛用于保护网络流量的公钥密码方案，其安全性以位数衡量，大致代表破解密钥所需的计算量。后量子密码学是指 NIST 标准化的、旨在抵御经典计算机和量子计算机攻击的算法。这份联合声明发布之前，网上出现了一系列声称“加密已被破解”的模糊帖子，此次公告似乎部分证实了这些说法，同时淡化了眼前的威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in...</a></li>
<li><a href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/">OpenAI and Anthropic say newfound cryptography ... | TechCrunch</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI , Anthropic and Microsoft... | The Guardian</a></li>

</ul>
</details>

**社区讨论**: 评论者意见严重分歧：一些人认为保密缺乏正当理由，因为防御方需要细节来进行风险管理，而且两家公司是各自独立发现该问题的；另一些人则认为声明的逻辑自相矛盾——一边引用 Goldwasser 反对保密，一边又拒绝公开方法。还有人强调 djb 的观点，即某些椭圆曲线破解可以在不公开攻击方法的情况下公开认证，并推测该弱点将 N 位 ECC 的安全性从 N/2 位降至 N/3 位。

**标签**: `#cryptography`, `#AI safety`, `#security`, `#research ethics`, `#industry announcement`

---