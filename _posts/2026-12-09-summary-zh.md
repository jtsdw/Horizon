---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 54 条内容中筛选出 7 条重要资讯。

---

1. [vLLM v0.35.0 新增多款模型与硬件支持](#item-1) ⭐️ 8.0/10
2. [Google 发布 Anneal：用 Lean 4 对 Rust 程序进行形式化验证](#item-2) ⭐️ 8.0/10
3. [TraCT：基于 CXL 共享内存 KV 缓存的机架级 LLM 服务系统](#item-3) ⭐️ 8.0/10
4. [QScientist：智能体驱动的 LLM 服务优化量化方案发现](#item-4) ⭐️ 8.0/10
5. [AmphionLive：开源全双工语音代理，发布数据与模型](#item-5) ⭐️ 8.0/10
6. [ARGOT 利用自然语言中间表示助力 LLM 智能体发现零日漏洞](#item-6) ⭐️ 8.0/10
7. [SimNet++将 1006 个 ScanNet++场景重建为物理交互式孪生体](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [vLLM v0.35.0 新增多款模型与硬件支持](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 是一个重大版本，包含来自 571 位贡献者的 1709 次提交，新增了对 Kimi K3.1 Pro、腾讯 HY4、Thinking Machines Inkling 2 和 NVIDIA Nemotron 等模型的支持，并将所有 Docker 镜像升级到 Python 3.14、CUDA 13.2 和 ROCm 10.1。 此版本显著扩展了 vLLM 的模型覆盖范围和硬件兼容性，在 NVIDIA Blackwell、Hopper 和 AMD MI355X 平台上实现了更快的推理，影响了所有大规模部署大语言模型的人员。 显著的性能提升包括：GLM-5.3-Flash 在 GB300 上端到端吞吐量提升高达 27%，DeepSeek-V4.1-Flash 在 MI300X 上解码速度提升 2.16 倍，以及默认启用基于 NVLink 的 copy-engine 流水线并行；该版本还新增了 DSpine 和 anchor-first DFlash 等投机解码方法。

github · khluu · 12月8日 11:07

**背景**: vLLM 是一个开源的高吞吐量大语言模型推理引擎，广泛用于生产环境中高效地服务模型。它支持 P/D 分离等优化，将推理的预填充和解码阶段分开以更好地利用硬件，以及分组查询注意力（GQA），通过让多个查询头共享键/值头来减小 KV 缓存大小。DFly 和 DSpark 等投机解码方法通过并行起草多个 token 并验证来加速生成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pytorch.org/blog/disaggregated-inference-at-scale-with-pytorch-vllm/">Disaggregated Inference at Scale with PyTorch & vLLM – PyTorch</a></li>
<li><a href="https://simondong1.github.io/gqa.html">Understanding GQA ( Grouped - Query Attention )</a></li>
<li><a href="https://docs.vllm.ai/en/latest/features/speculative_decoding/dfly/">DFly - vLLM</a></li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#model support`, `#release`, `#AI infrastructure`

---

<a id="item-2"></a>
## [Google 发布 Anneal：用 Lean 4 对 Rust 程序进行形式化验证](https://github.com/google/anneal) ⭐️ 8.0/10

Google 发布了 Anneal，这是一个 alpha 阶段框架，使用 Lean 4 证明助手对 Rust 程序进行形式化验证。该工具将 Rust 的编译期保证扩展到 unsafe 代码和开发者定义的正确性属性，目前规范以分离方式写在 Lean 模块中。 这很重要，因为它将大型科技公司的资源引入 Rust 形式化验证生态系统，可能加速基于证明的方法在安全关键 Rust 代码中的采用。它还加剧了与 Aeneas、Creusot、Kani 和 Verus 等现有工具的比较，可能推动规范语言设计的创新。 在当前 alpha 版本中，规范以分离方式存在于 Lean 模块中，并带有一个不受信任的 Rust 语法降级工具，而一流的 inline Rust 规范语法是路线图工作。这意味着程序员尚不能直接在 Rust 代码中编写规范，这是可用性的一个关键设计问题。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**背景**: 形式化验证是通过数学证明程序满足其规范的过程，超越了测试。Lean 4 是一个基于依赖类型论的证明助手和函数式编程语言，常用于形式化数学和验证软件。Rust 是一种专注于安全的系统编程语言，但其 unsafe 代码可能绕过保证，因此像 Anneal 这样的验证工具对于确保关键组件的正确性很有价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://aeneasverif.github.io/">Aeneas , a Verification Framework for Rust</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant)</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（356 分，111 条评论）非常热烈，Anneal 开发者参与其中并指出这是提前揭晓。评论者将 Anneal 与另一个用于 Lean 的 Rust 验证框架 Aeneas 进行比较，并对规范语言设计提出了技术批评，特别是缺乏 inline Rust 规范。其他人提到了 Creusot、Kani 和 Verus 等现有工具，并讨论了游戏反编译等潜在应用。

**标签**: `#formal-verification`, `#rust`, `#lean4`, `#proof-assistants`, `#program-verification`

---

<a id="item-3"></a>
## [TraCT：基于 CXL 共享内存 KV 缓存的机架级 LLM 服务系统](https://arxiv.org/abs/2612.13607v1) ⭐️ 8.0/10

TraCT 是一个机架级解耦式 LLM 服务系统，利用 CXL 共享内存统一 KV 缓存交接和前缀复用，消除了预填充与解码工作节点之间的网络传输。在 100 并发会话的 1P1D ShareGPT 工作负载上，其平均 TTFT 比 LMCache 低 2.6 倍，P99 TTFT 低 3.0 倍，有效吞吐量高 1.9 倍；在 2P2D 设置的智能体工作负载上，请求吞吐量达到 MooncakeStore 的 1.4 倍。 这项工作表明 CXL 共享内存可以作为机架级 KV 缓存共享的高效基础，有望降低当前限制解耦式 LLM 服务架构的延迟和网络开销。通用 CXL 共享内存库和 vLLM 插件的提供降低了 AI 基础设施团队的采用门槛。 TraCT 通过引入用于节点间互斥的两级锁、针对非一致性内存的软件管理可见性协议，以及用于无指针数据结构的共享对象目录，解决了当前 CXL 设备缺乏跨主机原子操作和缓存一致性的问题。它实现为一个通用 CXL 共享内存库和一个 vLLM 外部 KV 缓存插件。

rss · arXiv LLM Inference · 12月8日 18:01

**背景**: 解耦式 LLM 服务将预填充和解码阶段分离到不同的工作节点上以提高资源效率，但这需要在节点之间传输键值（KV）缓存张量，通常通过网络进行。CXL（Compute Express Link）是一种高速互连技术，允许多个主机共享内存池，有望消除基于网络的 KV 缓存传输需求。KV 缓存存储中间注意力状态以避免自回归生成过程中的重复计算，是 LLM 推理中的主要内存瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2503.23611v1">Beware, PCIe Switches! CXL Pools Are Out to Get You</a></li>
<li><a href="https://developer.nvidia.com/blog/deploying-disaggregated-llm-inference-workloads-on-kubernetes/">Deploying Disaggregated LLM Inference Workloads on Kubernetes</a></li>
<li><a href="https://aiichironakano.github.io/cs653/Kwon-PagedAttention-SOSP23.pdf">Efficient Memory Management for Large Language Model Serving with...</a></li>

</ul>
</details>

**标签**: `#LLM serving`, `#CXL`, `#KV cache`, `#disaggregated inference`, `#systems`

---

<a id="item-4"></a>
## [QScientist：智能体驱动的 LLM 服务优化量化方案发现](https://arxiv.org/abs/2612.12957v1) ⭐️ 8.0/10

QScientist 被提出作为首个全自动智能体框架，能够发现针对特定模型-硬件部署的新型量化方案，并与 GPU 内核协同设计。在 4 小时的探索中，它发现的方案在匹配下游准确率时，在 RTX PRO 6000 上比最先进的 MACaQ 快 1.26 倍，在 H200 上使用 vLLM 时比 NVIDIA 的 NVFP4 快 1.23 倍。 这项工作将量化从一刀切的方法转变为针对部署的优化，可能提高跨不同硬件的 LLM 服务效率。它展示了自主智能体如何优化关键基础设施组件，减少对昂贵的手动协同设计的依赖。 QScientist 在下游基准上超越了最先进量化方法的帕累托前沿，并在不同 GPU-模型组合上持续发现真正新颖的策略。该框架无需人工干预即可运行，使从业者能够自动获得针对部署的量化方案。

rss · arXiv LLM Inference · 12月8日 11:18

**背景**: 量化通过降低权重和激活的精度来减少 LLM 推理的内存、带宽和计算需求，但其收益在很大程度上取决于具体的模型和硬件。通常，人类专家设计单一的量化方法并试图证明它在所有组合上都有效，从而错过了针对部署优化的机会。GPU 内核是在硬件上执行量化操作的低级代码，将其与量化方案协同设计可以充分利用原生硬件原语。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inference.net/content/llm-quantization">Inference .net | Llm Quantization</a></li>
<li><a href="https://christianjmills.com/posts/cuda-mode-notes/lecture-007/">GPU MODE Lecture 7: Advanced Quantization – Christian Mills</a></li>
<li><a href="https://en.wikipedia.org/wiki/Pareto_frontier">Pareto frontier - Wikipedia</a></li>

</ul>
</details>

**标签**: `#quantization`, `#LLM inference`, `#agentic AI`, `#GPU kernels`, `#automated optimization`

---

<a id="item-5"></a>
## [AmphionLive：开源全双工语音代理，发布数据与模型](https://arxiv.org/abs/2612.13684v1) ⭐️ 8.0/10

AmphionLive 是一个开源的全双工语音交互代理，它将始终在线的语音前端与异步后端 LLM 配对，发布了 EmiliaDuplex 数据集（55.8k 小时多语言双通道对话）、模型套件（1.7B、4B、9B）以及实时代理运行框架。这些模型采用 Thinker-Talker 架构，每 80 毫秒做出一次轮次决策，并可集成到 DeepSeek Harness、Pi、Claude Code 和 Codex CLI 中。 此次发布提供了首个带有异步委托的交互模型公开语料库，以及一批在工具使用上领先于已评估的开源全双工模型的开放模型，这可能会加速自然语音 AI 助手的研究与开发。对于语音 AI 和语音社区而言，它降低了构建实时、可打断语音代理的门槛。 EmiliaDuplex 数据集包含 55.8k 小时生成的多语言双通道对话，模型通过在公开文本 LLM 上进行轻量级单节点 LoRA 训练，使说话、工具调用和倾听能够并发运行。9B 模型在 Full-Duplex-Bench v1.0、v1.5、v3、τ-Voice、VoiceBench 和 OpenAudioBench 等基准测试中实现了低延迟和自然的轮次转换。

rss · arXiv Agent Infra · 12月8日 18:56

**背景**: 全双工语音交互允许 AI 同时倾听和说话，从而实现带有打断和反馈的自然对话，这与传统的轮次制语音助手不同。Thinker-Talker 架构（用于 Qwen2.5-Omni 等模型）将全模态模型拆分为生成文本的 Thinker 和生成流式语音 token 的 Talker，允许并发处理。LoRA（低秩适应）是一种参数高效的微调方法，以最少的额外参数适配大语言模型，使得在单节点上训练成为可能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prabhavag.github.io/wiki/mm-llm-wiki/Concepts/Thinker-Talker-Architecture">Thinker-Talker Architecture</a></li>
<li><a href="https://www.emergentmind.com/topics/thinker-talker-architecture">Thinker-Talker Architecture in AI - emergentmind.com</a></li>

</ul>
</details>

**标签**: `#voice-agents`, `#full-duplex`, `#speech-ai`, `#open-source`, `#LLM-agents`

---

<a id="item-6"></a>
## [ARGOT 利用自然语言中间表示助力 LLM 智能体发现零日漏洞](https://arxiv.org/abs/2612.13651v1) ⭐️ 8.0/10

研究人员提出了 ARGOT，这是一种用于智能体漏洞发现的新范式，它引入自然语言中间表示（NLIR）来统一已知漏洞知识与代码仓库上下文。在 100 个流行的开源代码仓库上进行评估时，ARGOT 检测出数百个此前未知的漏洞（已报告给开发者），并在不同骨干模型上持续优于最先进的方法；在使用 Claude Opus 5 时，它在 30 个仓库的子集上检测到的漏洞数量甚至超过了领先的网络安全模型 Model X。 这项工作表明，通过自然语言层将具体的程序语义与通用的漏洞知识桥接起来，可以显著增强 LLM 智能体发现复杂零日漏洞的能力，有可能改变自动化安全审计的实施方式。在 100 个仓库和多个骨干模型上取得的强有力实证结果，指向了一条更自适应、知识驱动的漏洞发现可扩展路径，这可使开源维护者和安全研究人员共同受益。 ARGOT 的 NLIR 作为一个统一层指导整个发现过程，使智能体能够将推理适配到不同的漏洞场景并构建新的攻击链。评估覆盖了 100 个流行的开源代码仓库，而在 30 个仓库子集上与 Model X 的对比突显了 ARGOT 即使面对专业网络安全模型也具备的有效性。

rss · arXiv Agent Infra · 12月8日 18:35

**背景**: 大型语言模型（LLM）智能体正越来越多地用于自动化漏洞发现，因为它们能够理解代码语义并像人类专家一样进行审计。然而，现有的基于 LLM 的方法往往难以灵活地将安全知识应用于目标代码仓库，导致许多复杂的漏洞未被检测到。中间表示（IR）是编译器中的常见概念，它将代码抽象为更易于分析的形式；ARGOT 借鉴了这一思想，使用自然语言作为 IR 来统一漏洞知识和仓库上下文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityelites.com/ai-vulnerability-discovery-zero-days-2026/">AI Vulnerability Discovery – How LLMs Find Zero - Day Vulnerabilities</a></li>
<li><a href="https://shortspan.ai/auto-synthesised-agent-harnesses-find-chrome-zero-days.html">AgentFlow: LLM agent harnesses for vulns | ShortSpan.ai</a></li>
<li><a href="https://eversinc33.com/hunting-prompt-malware-with-nlir/">Hunting Prompt Malware by Lifting Natural Language - eversinc33</a></li>

</ul>
</details>

**标签**: `#vulnerability-detection`, `#LLM-agents`, `#security`, `#intermediate-representation`, `#zero-day`

---

<a id="item-7"></a>
## [SimNet++将 1006 个 ScanNet++场景重建为物理交互式孪生体](https://arxiv.org/abs/2612.13621v1) ⭐️ 8.0/10

SimNet++将全部 1006 个 ScanNet++场景重建为可编辑、基于部件的物理交互式孪生体，利用多模态 LLM 智能体生成包含部件、关节和物理属性的可复用物体程序，并引入了部件感知几何对齐和基于观测的物理细化。 这为物理交互式 3D 场景重建提供了大规模数据集和方法，对机器人学、仿真和具身智能至关重要，使智能体能够与室内环境的逼真数字孪生体进行交互。 该方法使用多模态 LLM 智能体创建基于部件的物体程序，并采用部件感知几何对齐来拟合刚性对齐、关节状态和局部非刚性校正，物理细化解决了穿透、不稳定性和关节运动问题。

rss · arXiv Agent Infra · 12月8日 18:09

**背景**: ScanNet++是一个高保真 3D 室内场景数据集，包含亚毫米级激光扫描和高分辨率单反图像，广泛用于 3D 重建研究。SimNet++在此基础上增加了部件级标注和物理属性，利用 LLM 从多视角捕获中推断物体结构和物理特性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2403.11401">[2403.11401] Scene-LLM: Extending Language Model for 3D ... Unified Scene Representation and Reconstruction for 3D Large ... Scene-LLM: Extending Language Model for 3D Visual Reasoning SceneLLM: Implicit language reasoning in LLM for dynamic ... Awesome-LLM-3D - GitHub Point-3D LLM: Studying the Impact of Token Structure for 3D ... 3UR-LLM: An End-to-End Multimodal Large Language Model for 3D ...</a></li>
<li><a href="https://arxiv.org/html/2404.13044v1">Unified Scene Representation and Reconstruction for 3D Large ...</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#physically interactive scenes`, `#dataset`, `#multimodal LLM`, `#scene understanding`

---