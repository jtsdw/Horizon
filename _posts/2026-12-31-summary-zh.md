---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 63 条内容中筛选出 3 条重要资讯。

---

1. [NIST 公布后量子密码迁移时间表](#item-1) ⭐️ 8.0/10
2. [Ladybird 独立浏览器引擎发布 Windows Alpha 版](#item-2) ⭐️ 8.0/10
3. [InvariKV：面向长推理链的位级可复现 LLM 推理系统](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [NIST 公布后量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的密码算法迁移项目页面列出了 RSA 和椭圆曲线密码向后量子算法迁移的弃用与过渡时间表，其中一个值得注意的节点是 2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用。该页面还提供机器可读的 JSON 数据源，可作为跟踪未来变化的预警信号。 NIST 的指导具有权威性，直接影响联邦机构和技术提供商制定量子就绪路线图，因此其激进的时间表会影响整个生态系统的安全工程实践。该时间表迫使各组织不再仅仅采用更大的曲线，而是规划向后量子算法的全面迁移。 根据 NIST IR 8547，112 位强度的量子脆弱算法拟于 2030 年后弃用，所有 RSA、Diffie-Hellman 和椭圆曲线算法将于 2035 年后被禁止使用，而高风险系统需要更早完成迁移。替代标准包括 ML-KEM、ML-DSA 和 SLH-DSA，项目页面的 JSON 链接为监控更新提供了便利。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**背景**: 后量子密码是指旨在抵御未来量子计算机攻击的公钥算法，而量子计算机预计将能破解 RSA 和椭圆曲线密码。NIST 自 2017 年起开展标准化进程，于 2022 年选出首批四个算法，并于 2025 年选出第五个，同时发布 NIST IR 8547 以指导摆脱量子脆弱算法的迁移。密码算法迁移项目页面汇总了这些面向联邦机构和技术提供商的弃用与迁移时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://quantumnetwork.ch/knowledge-base/regulation-and-deadlines/nist-ir-8547-rsa-and-ecc-deprecation-in-2030-and-2035/">NIST IR 8547: RSA and ECC deprecation in 2030 and 2035</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者就时间表的现实性展开辩论，一些人认为在当今快速变化的时代设定两年后的期限过于缓慢，另一些人则推测更具体的公告将在 1 月中旬发布。多位用户询问目前生成 SSH 密钥和 JWT 应使用哪些算法的实用建议，还有人称赞页面的 JSON 链接是跟踪变化的有用预警工具。

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-2"></a>
## [Ladybird 独立浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

由 501(c)(3) 非营利组织支持的从零构建浏览器引擎 Ladybird 发布了首个 Windows Alpha 版本，此前已提供 macOS 和 Linux 的 Alpha 版本。这一发布标志着该项目在实现完全独立的渲染引擎、JavaScript 引擎和 Web 平台实现方面迈出了重要一步。 Windows 是最大的桌面平台，因此在该平台推出 Alpha 版本显著扩大了 Ladybird 的覆盖范围，并使其成为应用程序嵌入的更可行选择。此次发布还增强了浏览器引擎的多样性，为 Chromium 主导的生态系统提供了替代方案，并可能影响未来类似 Electron 或 Tauri 的框架。 Ladybird 完全用 C++ 编写，不依赖 Chromium、WebKit 或 Gecko，并且免费开源。早期用户报告称其性能快速且内存能立即回收，但部分重度 Canvas 网站和 WebAssembly 工作负载相比 Chrome 略有变慢。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**背景**: 大多数现代浏览器都基于三大引擎之一：Chromium 的 Blink、苹果的 WebKit 或 Mozilla 的 Gecko，其中 Chromium 占据主导份额。Ladybird 是一个独立项目，从零实现自己的渲染引擎、JavaScript 引擎和 Web 平台，旨在提供一个由非营利组织支持的真正独立的浏览器。将浏览器引擎嵌入其他应用程序（例如通过 Chromium Embedded Framework）是为桌面软件添加网页浏览或基于 HTML 的用户界面的常见方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chromium_Embedded_Framework">Chromium Embedded Framework - Wikipedia</a></li>
<li><a href="https://arora-browser.org/browser-engine-consolidation-web-standards-developer-freedom/">The Engine Beneath the Web: Why Browser Market Consolidation Is...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多持热情态度，有人指出 Ladybird 是第一个非常适合嵌入的非 Chromium 引擎，因其性能好、运行时小、API 良好且许可证合适，并预测会出现基于 Ladybird 的 Electron 或 Tauri 变体。其他人分享了显示内存快速回收的基准测试，赞扬其没有默认搜索交易或用户变现，并提到支持 uBlock Origin；同时有一位评论者反对进一步分裂非企业控制的浏览器市场，并呼吁支持 Firefox。

**标签**: `#browser-engine`, `#ladybird`, `#open-source`, `#windows`, `#web-standards`

---

<a id="item-3"></a>
## [InvariKV：面向长推理链的位级可复现 LLM 推理系统](https://arxiv.org/abs/2612.48839v1) ⭐️ 8.0/10

InvariKV 提出了一种调度不变（schedule-invariant）的推理系统，协同设计 4 位驱逐式 KV 缓存、多位置内核和五条调度规则，使输出在不同负载、步长和抢占情况下保持位级一致。它避免了现有可复现模式 8–10 倍的减速，比采用 FP8 缓存的可复现引擎快 1.59–1.68 倍，在内存压力下的长链场景中甚至比 vLLM 最快的非可复现模式快 1.08–1.32 倍。 可复现性对长推理链至关重要——在 vLLM 中，仅负载变化就能让 4B 模型的 AIME 得分在 60 分中的 38 到 47 之间波动，而现有可复现模式又慢得难以接受。InvariKV 证明压缩 KV 缓存、投机解码和动态调度可以做到调度不变，从而使确定性服务在生产推理引擎中变得切实可行。 缓存状态仅依赖于已提交的 token，作者证明这使投机解码变得精确；消融实验表明五条调度规则缺一不可，其中三条与缓存相关的规则仅带来 3% 的吞吐开销。在六个模型、最长 64k token 的测试中输出均位级一致，种子平均准确率与完整缓存相差不超过 1.1 个百分点。

rss · arXiv LLM Inference · 12月30日 16:48

**背景**: LLM 服务引擎会动态批处理请求，而浮点运算的非结合性意味着 GPU 内核的归约顺序会随批大小和位置变化，因此相同提示在不同运行中可能产生不同输出。批不变数值（如 vLLM 提供的功能）解决了部分问题，但压缩 KV 缓存、投机解码和抢占会引入依赖调度的状态，从而破坏可复现性。InvariKV 是一篇 arXiv 预印本，将可复现性作为一等设计约束而非事后补充。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/batch_invariance/">Batch Invariance - vLLM</a></li>
<li><a href="https://arxiv.org/html/2508.06297v1">KV Cache Compression for Inference Efficiency in LLMs: A Review</a></li>
<li><a href="https://arxiv.org/abs/2612.41668">[2612.41668] Batch-Invariant LLM Serving by Fixing the ...</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#reproducibility`, `#KV cache compression`, `#speculative decoding`, `#systems research`

---