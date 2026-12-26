---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 12 条内容中筛选出 2 条重要资讯。

---

1. [vLLM v0.36.0 新增模型、多模态与 KV 缓存优化](#item-1) ⭐️ 8.0/10
2. [Freenet 1.0：去中心化匿名 P2P 平台的 Rust 重写版发布](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [vLLM v0.36.0 新增模型、多模态与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 是一个包含 1,055 次提交、427 位贡献者参与的重大版本，新增了 Qwen4 MoE（覆盖 NVIDIA、AMD ROCm 和 Intel XPU）、Molmo3 多模态以及 SigLIP2 NaFlex 嵌入等模型与多模态支持。该版本还通过 FlashAttention 4 在 Hopper SM90 上引入原生 FP8-KV 注意力，新增与滑动窗口层 FP8 配对的 NVFP4 KV 缓存，以及新的 CAKE 注意力后端。 作为使用最广泛的开源 LLM 推理引擎之一，vLLM 的发布直接影响在 NVIDIA、AMD 和 Intel 硬件上进行生产部署的团队，例如 Humming WNA16 线性层带来 1.1–3.4 倍的端到端吞吐提升，精确 Triton top-k/top-p 采样器提速约 3 倍。扩展的模型与多模态覆盖也减少了部署新架构时维护定制分支的需要。 该版本包含 AMD ROCm 10.1 升级至 PyTorch 2.14 和 AITER v0.1.31.post1、支持 Anthropic /v1/messages 与 /v1/responses/render 端点的 Rust 前端，以及 cp311-abi3 wheel 标记和 CUDA 13 nvidia-cublas 覆盖等打包变更。需要注意的是，KV 缓存组共享同一字节页大小，因此 FP8 滑动窗口页会被填充以匹配 NVFP4 全注意力页大小。

github · khluu · 12月25日 10:21

**背景**: vLLM 是一个开源的大语言模型推理与服务引擎，使用 PagedAttention 高效管理 KV 缓存。将 KV 缓存量化为 FP8 或 NVFP4 可以显著降低其内存占用，从而存储更多 token，支持更长的上下文窗口和更高的吞吐量。推测解码是 vLLM 的另一项技术，它通过较小的草稿模型提出 token 并由较大模型验证，从而在内存受限的工作负载中改善 token 间延迟。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/">Quantized KV Cache - vLLM</a></li>
<li><a href="https://docs.vllm.ai/en/latest/features/speculative_decoding/">Speculative Decoding - vLLM</a></li>
<li><a href="https://github.com/sgl-project/sglang/blob/main/docs/advanced_features/attention_backend.md">sglang/docs/advanced_features/ attention _backend.md at main...</a></li>

</ul>
</details>

**标签**: `#llm-inference`, `#vllm`, `#kv-cache`, `#multimodal`, `#release`

---

<a id="item-2"></a>
## [Freenet 1.0：去中心化匿名 P2P 平台的 Rust 重写版发布](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已发布，这是对经典去中心化匿名点对点平台的 Rust 重写版本，现已支持 WebAssembly，可用于构建无服务器的实时应用。此次发布标志着这个由 Ian Clarke 最初创建的长期项目的一个重要里程碑。 此次发布使用内存安全语言和 WebAssembly 合约，使这个拥有数十年历史的抗审查平台现代化，可能让开发者更容易构建无需服务器或中心化控制的去中心化应用。它可能影响更广泛的隐私保护和抗审查网络工具生态系统。 新的 Freenet 采用小世界网络拓扑以实现可扩展的点对点路由，并支持基于 WebAssembly 的合约，但社区成员指出安装过程可能具有侵入性，会留下难以移除的 root 所有符号链接。最初的 Java 版 Freenet 已更名为 Hyphanet，而另一个名为 Locutus 的项目采用了 Freenet 这个名称。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 是一个去中心化的点对点平台，旨在实现匿名通信和抗审查发布，最初由 Ian Clarke 于 2000 年代初创建。它使用小世界网络拓扑在没有中心服务器的情况下存储和检索数据，并提供名为 Freenet Client Protocol (FCP) 的 API 来构建留言板和文件共享等服务。最初的 Java 实现已更名为 Hyphanet，而新的 Freenet 1.0 是 Rust 重写版，旨在成为万维网的去中心化替代方案，让开发者能够构建无服务器的实时应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://freenet.org/build/manual/architecture/p2p-network/">P2P Network | Freenet</a></li>

</ul>
</details>

**社区讨论**: 评论者就匿名性的权衡展开了辩论，有人指出如果没有强大的匿名性，Freenet 相比普通互联网就没有独特卖点，同时承认匿名性既会助长有害内容也会促进言论自由。其他人澄清了项目历史（Hyphanet/Locutus），赞赏 WebAssembly 方案，但批评了侵入性的安装过程以及各平台缺乏标准化的 Wasm ABI。

**标签**: `#decentralization`, `#privacy`, `#p2p`, `#rust`, `#censorship-resistance`

---