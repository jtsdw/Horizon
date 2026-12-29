---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 27 条内容中筛选出 2 条重要资讯。

---

1. [Anthropic 从 Claude Desktop 移除隐蔽设备指纹测试](#item-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭零日供应链攻击](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 从 Claude Desktop 移除隐蔽设备指纹测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 发布了一篇支持文章，称其在 12 月 15 日至 27 日期间对不到 10% 的 Claude Desktop 账户（Free、Pro、Max 和 Ultra）进行了一项隐蔽的设备识别测试，目前正在删除测试期间收集的数据。该披露是在社区发现这一隐藏检查之后作出的，Anthropic 随后已从应用中移除了该测试。 这一事件对一款主流 AI 产品而言是严重的信任与隐私问题，因为用户在机器标识符和硬件信息被收集之前既未被告知，也未表示同意。它还开创了此类测试可以被静默部署并再次发生的先例，引发了人们对 AI 厂商如何处理遥测数据和透明度的质疑。 根据该支持文章，收集的数据因设备而异，但包括机器 ID、硬件序列号以及来自计算机安全芯片（TPM）的公钥，这些数据在发送前已在用户计算机上进行了哈希处理。文章的常见问题部分提出了“我的账户是否被包含在内？”这一问题，但只给出了“不到 10%”的数字和删除声明，并未告知个别用户是否受到影响。

hackernews · matthieu_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**背景**: 设备指纹是一种常见的欺诈预防技术，它结合设备、浏览器和网络信号来识别和追踪设备，被广泛用于检测虚假账户和滥用行为。然而，当此类收集在隐蔽且未经用户同意的情况下进行时，就会引发与操作系统遥测争论中类似的透明度和隐私担忧。TPM（可信平台模块）是一种存储加密密钥的硬件安全芯片，可以提供稳定的设备标识符。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.prembly.com/device-fingerprinting-fraud-prevention/">Device Fingerprinting for Fraud Prevention</a></li>
<li><a href="https://www.ipqualityscore.com/device-fingerprinting">Device Fingerprinting for Fraud Detection & Identity Verification | IPQS</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致持批评态度，指出常见问题部分提出了“我的账户是否被包含在内？”这一问题却并未真正回答，而且“包括”这一措辞使收集的完整范围变得不明确。一些人指出，Anthropic 随时可以再次进行此类测试，移除测试只是在被发现之后才发生，而且既没有道歉也没有承认不当行为；相关讨论帖分别获得了 245 条和 768 条评论。

**标签**: `#privacy`, `#anthropic`, `#claude`, `#telemetry`, `#security`

---

<a id="item-2"></a>
## [Ansible Galaxy 官方仓库遭零日供应链攻击](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

2026 年 12 月 26 日，Lava Research 发现攻击者利用一个零日漏洞入侵了 Ansible Galaxy 的生产基础设施，攻击时间可追溯至 12 月 7 日。攻击者上传了旨在在 Galaxy 服务器上运行并窃取凭据的恶意集合（collections），该仓库于 12 月 26 日下线，Ansible 社区团队于 12 月 28 日确认了此次安全事件。 Ansible Galaxy 是组织下载共享 Ansible 自动化代码的官方公共仓库，因此该仓库被攻破构成了严重的软件供应链风险，影响所有自 12 月 7 日以来拉取过集合的团队。目前各组织被敦促核查直接下载或经由镜像与缓存获取的集合的完整性。 Lava 在发现漏洞当天即向 Red Hat 产品安全团队报告，StepSecurity 根据公开证据统计出共有 14 次恶意上传。此次攻击利用了 Galaxy 生产基础设施中的零日漏洞，恶意集合被设计为在 Galaxy 自身服务器上执行，而不仅仅是在用户机器上运行。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**背景**: Ansible 是一款开源 IT 自动化工具，集合（collections）是其用于打包 playbook、角色、模块和插件的分发格式。团队通常从官方公共仓库 Ansible Galaxy 或自建的 Pulp 3 Galaxy 服务器安装集合。由于自动化代码往往以高权限运行并持有凭据，仓库被攻破属于高影响的供应链威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>
<li><a href="https://csoh.org/breaches/ansible-galaxy.html">Ansible Galaxy 2026 Breach Kill Chain - CSOH</a></li>

</ul>
</details>

**社区讨论**: 评论者认为此次事件表明，AI 辅助攻击能够绕过为前 AI 时代威胁环境构建的防护，有人将其比作飞机的发明使二维边界防御失效。其他人表示该事件促使他们转向通过 VPN 自托管以最小化暴露面，还有多人指出包管理器仓库目前是风险最高的目标。

**标签**: `#security`, `#supply-chain`, `#ansible`, `#devops`, `#vulnerability`

---