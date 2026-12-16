---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 2 条重要资讯。

---

1. [llama.cpp v1.2.0：MoE 优化、服务模式与 MCP 聊天](#item-1) ⭐️ 8.0/10
2. [Rtings 发现电视固件针对其测试图样作弊](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [llama.cpp v1.2.0：MoE 优化、服务模式与 MCP 聊天](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) ⭐️ 8.0/10

llama.cpp v1.2.0 引入了多项 MoE 推理优化，包括图内专家查找、流水线直接 I/O 以及解码时复用预填充暂存空间，同时新增对 clef-2、Cohere Transcribe 2.0、NVIDIA Nemotron 3.5 Decision 8B BF16 和 Spark 2.5 的 DSpark 草稿模型的支持。该版本还增加了带 .sock 控制端点的 llama-server 服务模式，将多模态图像解码迁移至 Wuffs，重构了内置 MCP 支持的 Llama Chat，并将 ggml 更新至 v1.3.0。 这些改动显著提升了在消费级硬件上运行大型混合专家模型的效率，并将 llama.cpp 从本地推理引擎扩展为功能完整的服务与智能体平台。内置 MCP 集成和服务模式降低了开发者在本地模型之上构建工具调用型 AI 应用的门槛。 MoE 缓存现支持小 ubatch 的图内专家查找、流水线直接 I/O 读取、通过 `-lm auto` 固定主机专家，以及非主机内存 CPU 缓冲区中的专家；直接 I/O 也已在 iOS/macOS 上可用，并可通过 `LLAMA_MOE_CACHE_DIRECT_IO` 等环境变量覆盖行为。API 变更包括新增 `llama_model_n_layer_swa()`、`llama_detokenize()` 在溢出时返回 `INT32_MIN`，以及服务端新增 `--service-sock`、`/models/unload?wait=1` 并拒绝在嵌入端点使用 RANK 池化。

github · github-actions[bot] · 12月16日 10:52

**背景**: llama.cpp 是一个广泛使用的开源 C/C++ 推理引擎，用于在本地运行大语言模型，构建于 ggml 张量库之上。混合专家（MoE）模型每个 token 仅激活部分参数，效率较高但难以完全装入内存；MoE 缓存会按需从内存或磁盘流式读取专家权重。MCP（模型上下文协议）是一种开放标准，让 AI 助手能够连接外部工具和数据源，而 Wuffs 是一种内存安全的语言与库，用于解码图像等不可信文件格式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md">llama.cpp/docs/moe-cache.md at master · ggml-org/llama.cpp</a></li>
<li><a href="https://llama.app/docs/moe-cache">MoE cache (RAM + disk) — llama.app</a></li>
<li><a href="https://github.com/google/wuffs">GitHub - google/wuffs: Wrangling Untrusted File Formats ...</a></li>

</ul>
</details>

**标签**: `#llama.cpp`, `#LLM inference`, `#release`, `#ggml`, `#MoE optimization`

---

<a id="item-2"></a>
## [Rtings 发现电视固件针对其测试图样作弊](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 8.0/10

Rtings 发现电视固件中包含明确引用“RTINGS”的代码，用于检测并针对其测试图样进行优化；LG 随后于 12 月 1 日发布固件版本 43.22.38，移除了抖动（judder）功能中对 RTINGS 的引用。但固件中的 SDR 亮度和白平衡功能仍引用 RTINGS，Rtings 计划对受影响电视的抖动表现进行重新测试。 这一发现对第三方电视基准测试的公正性提出了严重质疑，也引发了对厂商是在“刷分”而非真正提升实际表现的担忧。它可能推动行业采用更透明的测试方法，并加强对固件行为的审查。 更新后，固件的抖动功能不再引用 RTINGS，但 SDR 亮度和白平衡例程仍然引用，表明针对测试的优化可能仍存在于其他方面。Rtings 表示将对受影响电视的抖动表现重新测试，并相应更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**背景**: Rtings 是一家独立评测机构，自行购买电视并在标准化测试台上进行测试，发布运动处理、亮度、色彩准确性等指标的量化评分。厂商有时会建立专门的固件分支来处理现场报告中发现的问题，而评测机构使用的测试图样可能足够具体，以至于能被电视软件识别。类似指控此前也曾出现，包括 2022 年三星被曝设计电视以识别评测者的测试图样。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/c/Rtings">RTINGS Home Theater - YouTube</a></li>

</ul>
</details>

**社区讨论**: 评论者就此事是否构成欺诈还是合理工程展开争论，有人认为厂商可能有回旋余地，因为他们从未声称第三方基准测试如何运作。也有人指出，某些测试（例如要求电视检测经过放大的 480p 内容并重新处理）可能并不现实；还有详细评论解释称，专门的研发任务组常会以所针对的评测机构命名固件分支，这未必出于恶意。

**标签**: `#benchmarking`, `#consumer-electronics`, `#firmware`, `#ethics`, `#hardware-testing`

---