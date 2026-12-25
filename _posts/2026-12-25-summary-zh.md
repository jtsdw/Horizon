---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 27 条内容中筛选出 2 条重要资讯。

---

1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-1) ⭐️ 8.0/10
2. [荷兰法院下令 Meta 停售智能眼镜](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google 安全研究员 Charlie Schaezlein 报告称，上游 anacron 2.3-46 至 2.3-53 版本中存在后门，能够以 root 权限执行 4 KB 的载荷。受影响的版本已随 Ubuntu 26.10 和 Kali Linux 发布，而 Debian 稳定版（如 trixie 的 2.3-43）不受影响。 这是一起已确认的、针对广泛打包的开源工具的上游供应链后门事件，凸显了单个被污染的上游版本如何扩散到滚动发行版和测试版发行版中。它引发了人们对维护者审查流程以及上游项目信任机制的紧迫质疑。 该后门从 /tmp 读取载荷，因此攻击者至少需要具备在该目录写入文件的能力，且载荷包含多个必须正确放置的组成部分。检测较为困难，因为 anacron 执行后会给文件添加邮件头，使其大小从 4096 字节变为约 4300 字节。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: Anacron 是一个 Linux 任务调度器，用于按天为周期执行命令，专为不能持续运行的机器设计，而 cron 则假设系统全天候运行。它通常默认安装在台式机和笔记本电脑上，用于执行机器关机期间可能错过的每日、每周和每月维护任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tldr.tech/story/d6e72f23-4fb0-4ae7-ac3e-7522972bb7b5">backdoor in upstream anacron since Dec 2025 | TLDR</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1322">oss-sec: Re: backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**社区讨论**: 评论者指出只有 2.3-46 至 2.3-53 版本受影响，因此 Debian 稳定版用户是安全的，而 Ubuntu 26.10 和 Kali Linux 则发布了受污染的软件包。其他人质疑为何对一个老旧稳定的软件包做出如此大的、没有实际价值的改动却被合并，并讨论了攻击目标和检测方法，其中一位评论者建议通过 grep 特定的 Message-ID 字符串来捕获载荷。

**标签**: `#supply-chain-security`, `#backdoor`, `#open-source`, `#linux`, `#vulnerability`

---

<a id="item-2"></a>
## [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰一家法院下令 Meta 停止在荷兰销售其 Ray-Ban 智能眼镜，裁定内置摄像头对隐私构成不可接受的威胁，因为旁观者无法可靠地辨认出该眼镜或同意被拍摄。Meta 表示将对该裁决提起上诉。 该裁决为可穿戴摄像头设备树立了具有法律意义的先例，可能迫使 Meta 及其他设备制造商在欧盟销售前重新设计录制指示灯或同意机制。它还表明国家法院可能以隐私为由通过紧急禁令限制消费科技产品，从而影响更广泛的可穿戴设备与 AI 眼镜市场。 该案以荷兰的 kort geding（紧急临时禁令程序）提起，此类程序通常在立案后两到四周内举行听证会，并在不久后作出判决，禁令一经发布即可立即执行。裁决针对的是 Ray-Ban Meta 眼镜，其闪烁的 LED 灯是主要的录制指示灯；法院认为，旁观者将不得不自行判断任何看似普通的眼镜是否实际上是 Meta 眼镜，以及是否能看到 LED 灯。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Ray-Ban Meta 智能眼镜将摄像头、麦克风和 AI 功能集成到外观类似普通眼镜的镜框中，并以闪烁的灯光作为主要的录制指示灯。荷兰法律已经将使用隐蔽摄像头在公共场所秘密拍摄陌生人以及未经同意录制音频定为犯罪，发布此类内容还会承担民事责任。该裁决在这些现有规则之上增加了产品层面的限制，反映出更广泛的争论：可穿戴摄像头相关法律是否充分保护了从未同意被拍摄的旁观者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dw.com/en/dutch-court-bans-sale-of-meta-smart-glasses/video-80293656">Dutch court bans sale of Meta smart glasses</a></li>
<li><a href="https://vlolawfirm.com/practice-deep-dive/practice-ip-ip-enforcement-netherlands-copyright-infringement">Copyright Infringement Claims in Netherlands | VLO Law Firm</a></li>
<li><a href="https://radar.markreadfintech.com/en/event/62bd973d-41eb-49ea-8eb8-617fd29e9f89">Meta Tightens AI Glasses Privacy Controls to Block Covert...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多赞赏法官的推理，其中一人引用了法院的观点，即旁观者将承担区分普通眼镜与 Meta 眼镜并检查 LED 灯的负担。其他人则质疑一致性，指出商店和手机已经在公共场所拍摄；还有一人指出，荷兰刑法已经禁止秘密拍摄，而 Ray-Ban 背后的眼镜巨头 Luxottica 也被起诉，但很少被提及。

**标签**: `#privacy`, `#surveillance`, `#wearables`, `#regulation`, `#Meta`

---