---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 62 条内容中筛选出 2 条重要资讯。

---

1. [DirtyWrap Linux 内核漏洞可提权至 root，影响 v4.20 以来所有内核](#item-1) ⭐️ 9.0/10
2. [加拿大 C-22 法案引发隐私争议，Windscribe 宣布退出](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [DirtyWrap Linux 内核漏洞可提权至 root，影响 v4.20 以来所有内核](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

新披露的 Linux 内核漏洞 CVE-2026-145930（代号“DirtyWrap”）利用 kTLS 中的缺陷，使本地非特权用户能够改写只读文件的页缓存并获取 root 权限。该漏洞影响从 v4.20（2018 年）到 v7.4-rc6 的所有内核，作者还演示了在 Ubuntu 22.04 和 24.04 上从默认 Docker 容器逃逸至宿主机 root。 由于它几乎影响所有近期的 Linux 内核，且已有开箱即用的可用利用代码，大量服务器、桌面系统和容器宿主机都面临风险。所演示的容器逃逸对依赖容器作为安全边界的多租户和云环境尤其重要。 该利用通过修改用户无权写入的文件的缓存内容来工作，而不触碰磁盘上的副本，且发布时尚未有内核修复补丁。据报道 Android 不受影响，BSD 系统的情况尚不明确；致谢与披露时间线被认为有些异常。

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**背景**: kTLS 是 Linux 内核对 TLS 加密的实现，允许内核代替用户态库处理网络套接字的 TLS 记录。页缓存是内核为加速读取而在内存中保留的文件内容副本，通常受到保护，使只读文件无法在内存中被修改。本地提权（LPE）漏洞让机器上的普通用户变成 root，而容器逃逸则让容器内的代码突破隔离、控制宿主机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec: CVE-2026-145930 "Dirty Wrap": Linux privilege ...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Kernel Patching and Hunting</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，这类漏洞大多来自网络栈，并主张将更多网络栈移出内核空间，质疑为何像 kTLS 这样的模块能够更改只读页缓存的写权限。一些人对该利用如何在无法访问宿主机 SUID 二进制文件的情况下逃逸默认 Docker 容器感到困惑，另一些人则认为致谢时间线异常，并强调 PoC 开箱即用而尚无内核发布。还有评论者认为，拥有机器上的账户本身就应该被视为一种需要信任的特权。

**标签**: `#linux-kernel`, `#security`, `#privilege-escalation`, `#vulnerability`, `#containers`

---

<a id="item-2"></a>
## [加拿大 C-22 法案引发隐私争议，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

加拿大《2026 年合法访问法案》（C-22 法案）据称允许政府发布秘密且无需司法授权的命令，强制数字服务提供商在产品中内置监控功能，并保留用户的位置、联系人及应用使用等数据长达六个月。作为回应，加拿大 VPN 服务商 Windscribe 宣布拒绝遵守并撤出加拿大，而 Meta、苹果和 Signal 等公司已推动重写该法案。 该法案开创了无需司法授权且秘密执行的监控强制令先例，可能迫使即时通讯应用、智能家居设备和手机追踪用户，进而促使注重隐私的公司撤离加拿大并抑制数字服务发展。它还引发系统性安全担忧，因为强制监控访问会制造攻击面，而这一攻击面已在 Salt Typhoon 等事件中被利用。 该法案于 2026 年 3 月提交，6 月 18 日在众议院完成三读，并于 10 月提交参议院委员会审议；所有反对党均表示反对。加拿大公民自由协会警告这些义务可被秘密施加，批评者指出《权利与自由宪章》第 8 条保护公民免受不合理搜查或扣押，该法案很可能面临法律挑战。

hackernews · slopinthebag · 12月16日 23:44

**背景**: C-22 法案全称为《2026 年合法访问法案》，是加拿大拟议的合法访问制度，规定政府机构如何强制电信和数字服务提供商协助监控。合法访问法律通常要求提供商保留数据或构建拦截能力，其他国家也存在类似框架。该法案已引起科技巨头和 VPN 提供商的国际警觉，他们认为其削弱了加密和用户隐私。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.michaelgeist.ca/2026/04/could-bill-c-22-make-canadians-less-safe-the-systemic-vulnerability-gap-in-canadas-new-surveillance-law/">Could Bill C - 22 Make Canadians Less Safe? - Michael Geist</a></li>
<li><a href="https://qz.com/meta-apple-signal-canada-lawful-access-bill-111626">Meta, Apple and Signal push Canada to rewrite data surveillance bill</a></li>
<li><a href="https://www.theglobeandmail.com/canada/article-bill-c-22-canada-lawful-access-regime/">What to know about Bill C - 22 , Canada ’s proposed lawful - access ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍谴责该法案，Windscribe 的 Yegor 指出法案在媒体几乎无声的情况下通过议会，并呼吁公民尽早关注政府行动。其他人强调强制监控访问构成攻击面，援引 Salt Typhoon 通过 CALEA 窃听系统入侵 AT&T 和 Verizon 的事件，并预测将出现基于《宪章》第 8 条的法律挑战。多名用户表示已联系议员但收效甚微，并对可能失去 Signal 等替代方案表示担忧。

**标签**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#canada`

---