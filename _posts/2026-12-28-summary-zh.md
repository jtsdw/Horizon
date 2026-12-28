---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 19 条内容中筛选出 1 条重要资讯。

---

1. [Anthropic 工程师确认 Claude Desktop 内置隐藏加密二进制文件](#item-1) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 工程师确认 Claude Desktop 内置隐藏加密二进制文件](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

据报道，Anthropic 的一名工程师确认 Claude Desktop 内置了一个隐藏的加密二进制文件 resources/umber-finch.bin，该文件可通过服务端功能开关远程激活。启用后，Anthropic 服务器会向客户端发送 AES-256-GCM 解密密钥，使该载荷得以运行并回传加密报告。 这一披露引发了严重的透明度和供应链安全担忧，因为用户无法检查实际执行的代码以及回传给 Anthropic 的数据内容。这可能削弱人们对 AI 桌面工具的信任，并促使业界呼吁对厂商内置二进制文件进行更严格的审计。 该文件随应用版本固定，包含多个互斥的 AES-256-GCM 候选数据块，且本地没有解密密钥；其大小从版本 19.39161.4 的约 191 KB 增长到版本 20.3155.1 的约 256 KB。一份开发者报告称该设备检查在 Windows 上涉及 153 次查询和 136 个字段，但实际收集了哪些数据仍未得到证实。

hackernews · stefan_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**背景**: Claude Desktop 是 Anthropic 为其 Claude AI 助手推出的桌面应用。服务端功能开关是一种由厂商远程启用或禁用功能的机制，无需更改用户机器上的客户端软件。应用中嵌入加密载荷是一种已知的供应链风险模式，因为它可以向用户和安全工具同时隐藏实际行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xerj.org/science/umber-finch-claude-desktop-device-check">Umber Finch: Claude Desktop Device Check, 153 Queries - xerj.org</a></li>
<li><a href="https://officechai.com/ai/anthropic-hid-a-module-called-umber-finch-in-claude-desktop-that-collected-data-about-users/">Anthropic Hid A Module Called Umber Finch In Claude Desktop ...</a></li>
<li><a href="https://explainx.ai/blog/claude-desktop-umber-finch-device-check-136-fields-claimed-vs-verified-december-2026">Claude Desktop Umber Finch: 136 Fields, Verified? | explainx ...</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈的不信任，认为无论意图如何，发布带远程激活功能的加密代码都是重大危险信号。有人指出，任何连接到第三方推理提供商的 AI 编程代理实际上都相当于拥有 shell 权限的远程访问木马；还有人批评 Anthropic 以“好人”自居来为不透明做法辩护。

**标签**: `#security`, `#privacy`, `#anthropic`, `#supply-chain`, `#ai-tools`

---