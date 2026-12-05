---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 23 条内容中筛选出 2 条重要资讯。

---

1. [SGLang v1.0.0 发布稳定 1.x 系列，引入 Rust 服务栈并大幅提升性能](#item-1) ⭐️ 8.0/10
2. [AI 可能重新发现了 NSA 已知的椭圆曲线攻击](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SGLang v1.0.0 发布稳定 1.x 系列，引入 Rust 服务栈并大幅提升性能](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 正式发布，将 0.5 系列整合为稳定的 1.x 系列，带来更严格的验证、移除已弃用选项以及锁定管理路由。该版本引入了 sgl-router 0.1.0（基于 Rust 的路由器，取代 sgl-model-gateway）、覆盖几乎全部 HTTP API 的实验性 Rust 前端服务器，并在 GB300 上为 DeepSeek-V4.1-Flash PD 带来每 GPU 最高 59% 的吞吐量提升，长共享前缀下首 token 延迟最高降低 49%。 SGLang 是一个广泛使用的高性能 LLM 服务框架，v1.0.0 是一个重要里程碑，包含破坏性兼容变更、新的 Rust 服务栈以及显著的性能提升。对于任何在生产环境中部署 LLM 的用户来说，此版本具有很高价值，因为它提供了更好的吞吐量、更低的延迟和更健壮的服务架构。 从 0.5 升级可能需要修改启动命令，因为不支持的设置现在会在启动时失败或返回 4xx 错误，已弃用的标志被移除并会报错提示替代项。Rust 前端服务器是实验性的且默认关闭（通过 SGLANG_RUST_SERVER=1 启用），FA3 和 FlashMLA 等内核包现在作为独立 wheel 发布（sgl-fa3、sgl-flash-mla）。

github · Fridge003 · 12月4日 22:25

**背景**: SGLang 是一个开源的高性能大语言模型（LLM）和视觉语言模型（VLM）服务框架，专为生产级推理设计。它提供结构化生成等高效功能，用于部署和扩展 LLM 推理服务。v1.0.0 版本整合了来自 418 位贡献者的 1835 个 PR，标志着从 0.5 系列向具有更清晰兼容性和升级规则的稳定 1.x 系列的过渡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.sglang.io/">Welcome to SGLang - SGLang Documentation</a></li>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl -project/sglang: SGLang is a high-performance serving ...</a></li>
<li><a href="https://docs.sglang.io/docs/advanced_features/dp_dpa_router_guide">DP, DPA and sgl - router - SGLang Documentation</a></li>

</ul>
</details>

**标签**: `#LLM serving`, `#inference`, `#SGLang`, `#release`, `#performance`

---

<a id="item-2"></a>
## [AI 可能重新发现了 NSA 已知的椭圆曲线攻击](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

2026 年 12 月的一篇文章探讨了大型语言模型是否独立重新发现了一种实用的椭圆曲线密码学（ECC）弱点，而据称 NSA 自 2015 年起就已知道该弱点，这引发了关于 AI 在密码学发现与披露中作用的争论。 如果 AI 能够重新发现甚至生成高级密码分析攻击，它可能大幅缩短破解广泛使用的加密技术的时间线，影响国家安全、行业标准以及向后量子密码学的过渡。 Alfred Menezes 等专家认为，NSA 可能发现了一种破解椭圆曲线的算法，其计算量与 (2^N)^(1/3) 成正比，这将使 256 位曲线对富裕国家脆弱，而 384 位曲线仍然安全；然而，关于到 2026 年 11 月 LLM 能产生所有已知数学成果的说法受到了质疑。

hackernews · cbeuw · 12月4日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50762585)

**背景**: 椭圆曲线密码学（ECC）是一种基于有限域上椭圆曲线代数结构的公钥加密方法，因其高效和小密钥尺寸而被广泛使用。2015 年，NSA 警告称有“近期发现”可能影响 ECC 安全性，引发了对秘密攻击的猜测。争论的焦点在于 AI（尤其是大型语言模型）能否从公开文献中独立推导出此类攻击，或通过 Lean 等证明助手的自我对弈等技术实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://explainx.ai/blog/ai-ecc-nsa-rediscovery-claimed-vs-verified-december-2026">AI ECC Attack Rediscovery: What Is Verified? | explainx.ai Blog</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人分享关于 NSA 历史密码学影响的轶事，而 adrian_b 等人认为 Menezes 的 (2^N)^(1/3) 假设合理，dathinab 则质疑 NSA 的所谓能力，指出其安全标准往往只是反映行业建议。Kotlopou 对 LLM 到 2026 年 11 月能产生所有已知数学成果的说法表示怀疑，认为这取决于领域的开放程度。

**标签**: `#cryptography`, `#AI`, `#NSA`, `#elliptic curves`, `#security`

---