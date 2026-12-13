---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 4 条内容中筛选出 2 条重要资讯。

---

1. [OpenAI 发布 abc 猜想和扩展黎曼假设的 Lean 形式化证明](#item-1) ⭐️ 10.0/10
2. [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图像](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想和扩展黎曼假设的 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 于 2026 年 12 月 11 日在 GitHub 仓库中宣布，已发布 abc 猜想的 Lean 形式化证明，其中还包含扩展黎曼假设的证明。该证明约 10 万行 Lean 代码，其中约 2.7 万行用于 abc 猜想，7 万行用于超越性结果。 这标志着 AI 驱动数学的重大里程碑，因为它为两个深刻猜想提供了形式化验证，并展示了 AI 实验室解决前沿数学问题的能力日益增强。扩展黎曼假设的独立证明在 Levent Alpöge 的另一证明几周后出现，突显了该领域的快速进展和竞争态势。 Lean 证明总计约 10 万行（不包括 mathlib），其中 2.7 万行用于 abc 猜想，7 万行用于超越性，并且还证明了经典黎曼假设和关于素数的广义黎曼假设。形式化揭示了数论与张量欧几里得几何之间的显著联系。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想是一个著名的数论猜想，指出对于满足 a + b = c 的互素三元组，a、b、c 的不同素因子乘积不能经常远小于 c。黎曼假设是关于黎曼ζ函数零点的核心未解问题，其扩展如扩展黎曼假设将其推广到数域的 Dedekind zeta 函数。Lean 是一个交互式定理证明器，用于数学证明的形式化验证，通过检查每个逻辑步骤来确保正确性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://leanprover.github.io/theorem_proving_in_lean/introduction.html">1. Introduction — Theorem Proving in Lean 3 (outdated)...</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了在三周内出现两个独立的黎曼假设证明的重要性，其中一位指出 OpenAI 的证明可能与 Alpöge 的证明无关。一些人质疑为什么 Alpöge 预先宣布结果却没有发布，猜测竞争压力，而其他人分享了约 10 万行代码规模等技术细节，并引用了费曼关于理解的名言。

**标签**: `#abc conjecture`, `#Riemann Hypothesis`, `#Lean`, `#formal verification`, `#AI for math`

---

<a id="item-2"></a>
## [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 应用基于 GPU 的图像匹配技术，比较同一研究人员在不同论文中的每个图像区域，在阿尔茨海默病研究中检测到重复图像。调查发现，所检查文献中约 0.1%存在欺诈行为，最突出的案例涉及淀粉样蛋白实验。 这项工作凸显了计算工具在规模化研究诚信检查方面的潜力，揭露了可能被忽视的欺诈性图像重复使用。它引发了关于科学不端行为普遍性以及生物医学研究需要更广泛筛查的辩论。 该 GPU 算法匹配图像区域时允许裁剪、缩放、旋转、镜像、重新着色和对比度反转，使其对常见操纵具有鲁棒性。然而，检测率可能被低估，因为并非所有欺诈都涉及图像重复，且只调查了知名研究人员。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 阿尔茨海默病研究有充分记录的不靠谱工作历史，曾有多起高调撤稿和调查涉及重复或操纵图像。图像取证工具越来越多地用于通过识别复制移动伪造和其他编辑操作（如旋转、缩放和 JPEG 压缩）来检测此类操纵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer ' s papers</a></li>
<li><a href="https://news.ycombinator.com/item?id=50870018">I found re-used images in Alzheimer ' s papers | Hacker News</a></li>
<li><a href="https://www.kwglobal.com/image-forensics/">Image Forensics | KnowledgeWorks Global Ltd</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，由于范围有限，0.1%的欺诈率可能被低估，但并非灾难性；一些人建议将图像匹配扩展到所有图像而不论作者。其他人批评作者使用 AI 写作，并对关于照顾老人的陈述提出伦理担忧，同时引用了之前 HN 上关于类似话题的讨论。

**标签**: `#research-integrity`, `#alzheimers`, `#image-forensics`, `#scientific-fraud`, `#GPU-computing`

---