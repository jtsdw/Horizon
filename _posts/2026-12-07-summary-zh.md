---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 20 条内容中筛选出 2 条重要资讯。

---

1. [匿名 Lean 证明宣称解决奇点消解问题](#item-1) ⭐️ 9.0/10
2. [腾讯 Hy4 与 HyProver 解决 65 个开放数学问题](#item-2) ⭐️ 9.0/10

---

<a id="item-1"></a>
## [匿名 Lean 证明宣称解决奇点消解问题](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

一个匿名个人或团体发布了一个 Lean 证明，声称解决了代数几何中的奇点消解问题，该问题已悬而未决 60 年，此前仅对受限情形获得过菲尔兹奖。 如果得到验证，这将是一个开创性的数学成果，而该证明以匿名方式产生并用 Lean 形式化，引发了关于 AI 加速数学发现的潜力以及形式验证作用的深刻问题。 该证明托管在 IAS 的 Bhargav Bhatt 的网页上，Lean 形式化允许机器可检查的验证；然而，匿名性以及据称使用了大量计算资源（可能价值数百万美元的推理）增加了神秘感和怀疑。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**背景**: 奇点消解问题询问是否每个代数簇都可以通过一个 proper 双有理映射转化为光滑簇，这是代数几何中的一个基本问题。Heisuke Hironaka 在 1964 年因证明特征零情形而获得菲尔兹奖，但一般情形仍然未解决。Lean 是一个交互式定理证明器，支持数学证明的形式验证，而近期 AI 在定理证明方面的进展引发了对此类工具用于重大发现的兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://leanprover.github.io/theorem_proving_in_lean/theorem_proving_in_lean.pdf">Theorem Proving in Lean</a></li>
<li><a href="https://leandojo.org/">AI-Driven Formal Theorem Proving in the Lean Ecosystem</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了该问题的重要性，指出 Hironaka 因受限版本获得菲尔兹奖以及 60 年的开放状态。一些人猜测匿名证明者的身份和 AI 推理的潜在成本，而其他人则指向 Lean Prover Zulip 上的持续讨论和一个实时 Lean 编译链接。

**标签**: `#mathematics`, `#algebraic-geometry`, `#Lean`, `#AI-for-math`, `#formal-verification`

---

<a id="item-2"></a>
## [腾讯 Hy4 与 HyProver 解决 65 个开放数学问题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 9.0/10

腾讯的 Hy4 模型（7700 亿参数的混合专家模型，每 token 激活 490 亿参数）直接解决了 52 个开放数学问题，与 HyProver 多智能体定理证明系统结合后额外解决 13 个，在 140 个基准问题中总共解决了 65 个。 这表明相对较小的开源模型可以作为数学家的有效研究助手，有可能使高级数学研究民主化，并通过让 AI 驱动的定理证明在大型闭源模型之外更易获取来加速发现。 Hy4 是一个开放权重的 MoE 模型，总参数 7700 亿（激活 490 亿），拥有 100 万 token 上下文窗口，采用 Apache 2.0 许可证；HyProver 是一个智能体工作流，结合文献搜索、猜想提出和问题重构来高效解决纯数学问题。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**背景**: 开放数学问题是尚未解决的、人类努力未能解决的问题，FrontierMath 和 UnsolvedMath 等基准被创建来测试 AI 在此类问题上的推理能力。Lean 是一个形式化证明助手，允许数学家机械地验证证明，最近的 AI 系统越来越多地使用 Lean 作为反馈循环来搜索证明。腾讯的 Hy4 是 2026 年发布的旗舰多模态 MoE 模型，而 HyProver 是专为纯数学设计的智能体工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4">tencent / Hy 4 · Hugging Face</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/hyprover">Hyra-results/AI4Science/hyprover at main · Tencent-Hunyuan ...</a></li>
<li><a href="https://epoch.ai/frontiermath">FrontierMath: LLM Benchmark for Advanced AI Math ... | Epoch AI</a></li>

</ul>
</details>

**社区讨论**: 评论者强调，Hy4 相对较小的规模（在 Artificial Analysis 智能指数上为 35）仍取得了令人印象深刻的结果，一些人认为本地 Qwen 模型在合适的工具链下也能实现类似壮举。其他人则争论模型是真正推理还是仅仅利用 Lean 作为试错反馈循环，认为 Lean 才是真正的明星，成功只是时间和 token 的问题。一些人对开源模型相比 Claude Haiku 等闭源模型的通用智能表示怀疑。

**标签**: `#AI`, `#mathematics`, `#LLM`, `#theorem-proving`, `#open-source`

---