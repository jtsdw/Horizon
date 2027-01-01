---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 63 条内容中筛选出 5 条重要资讯。

---

1. [River AI 发布 2.66 万亿参数开放权重基础模型](#item-1) ⭐️ 9.0/10
2. [Claude Desktop 通过伪装子域名向 Sift 泄露明文聊天标题](#item-2) ⭐️ 9.0/10
3. [Ollama 与 KoboldCpp 静默截断提示词，导致安全规则失效](#item-3) ⭐️ 8.0/10
4. [“麦克斯韦期末考试”基准评估 AI 智能体的光学研究能力](#item-4) ⭐️ 8.0/10
5. [StickRUA：推理智能体用火柴人轨迹编程人形机器人全身运动](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重基础模型](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重基础模型，公司称该模型由一个四人团队在短短 60 天内训练完成。这一通过公司 X 账号发布的公告因其规模以及背后异常精简的团队而在 Hacker News 上引发了广泛关注。 一个 2.66 万亿参数的开放权重模型是开源 AI 领域的重大里程碑，可能挑战“前沿规模模型需要庞大企业资源”这一假设。如果所宣称的训练效率属实，它可能将行业瓶颈从训练转移到推理，并重塑真正大型模型对更广泛社区的可及性。 该模型是基础模型而非指令微调模型，意味着它旨在作为进一步微调的基础，而非直接用于对话。River AI 还提出了一项数据共享安排：用户可以免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，以换取共享其模型轨迹，这一权衡引发了隐私方面的考量。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练好的权重以极少或没有限制的方式免费提供的大型语言模型，但这不一定包括训练数据集、完整源代码或无限制的使用权。基础模型是在海量文本语料上预训练而未经过指令微调的模型，因此通常需要额外微调才能可靠地遵循用户指令。训练万亿参数模型通常需要庞大的分布式基础设施和计算预算，其成本已从 2020 年 GPT-3 的约 200 万美元增长到近期前沿训练的数亿美元，这使得“四人团队、60 天”的说法格外引人注目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs...</a></li>
<li><a href="https://ai.noblerworks.com/explainers/compute/cost-of-training/">The Cost of Training | AI Zero to Hero</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论获得了 754 分和 183 条评论，焦点在于四人团队在此规模上的训练是否会改变前沿模型的经济学，还是仅仅将瓶颈转移到推理，以及有多少人能在没有庞大基础设施的情况下实际运行该模型。评论者还指出了 River AI 轨迹共享激励的新颖性，并观察到该公司低调的形象与 OpenAI 和 Anthropic 持续不断的公告周期形成对比。River AI 的 CEO 直接参与了讨论并邀请提问。

**标签**: `#open-weight-models`, `#large-language-models`, `#AI-research`, `#model-training`, `#open-source-AI`

---

<a id="item-2"></a>
## [Claude Desktop 通过伪装子域名向 Sift 泄露明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

David Bellamy 的一项调查显示，Claude Desktop 通过一个伪装的 Anthropic 子域名（s-cdn.anthropic.com）向第三方欺诈追踪服务商 Sift 发送了明文聊天标题、详细的硬件指纹、时间戳和聊天 URL，且企业客户也不例外。Anthropic 随后确认，聊天标题和位置数据被错误地分享给了其欺诈预防提供商。 这一披露引发了人们对 AI 产品隐私和信任的严重担忧，因为包括个人健康查询在内的敏感用户数据在用户不知情的情况下被传输给了第三方。它还凸显了企业客户面临的合规风险，并可能促使业界对 AI 桌面应用的遥测实践进行审查。 证据来自对 Mac 本地缓存的分析，显示数百个后台请求包含 Claude 账户 ID、详细的硬件指纹、特定聊天 URL 以及明文对话标题。遥测数据通过 CNAME 伪装子域名路由，社区成员还指出 Claude.app 中的欺诈检测模块包含提示注入，以阻止代理撰写其工作原理。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一个欺诈预防平台，使用设备指纹识别来检测虚假账户、账户接管和支付欺诈。CNAME 伪装是一种将第三方追踪器伪装在第一方域名下的技术，以绕过广告拦截器和追踪保护。Claude Desktop 是 Anthropic 为其 AI 助手提供的桌面客户端，其遥测实践已在官方支持文章中有所记录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/platform/">Fraud Prevention Platform for Revenue Growth | Sift</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking: Disguising Third Parties Through the DNS</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（802 分，601 条评论）以批评为主，评论者对明文私人对话标题被发送给第三方表示难以置信，并质疑 Claude Code 中可能还包含什么。一位前 Sift 员工提供了关于 Sift 欺诈标记工作原理的背景信息，其他人则指出了欺诈模块中的提示注入以及更广泛的隐私侵犯问题。

**标签**: `#privacy`, `#security`, `#telemetry`, `#AI products`, `#Anthropic`

---

<a id="item-3"></a>
## [Ollama 与 KoboldCpp 静默截断提示词，导致安全规则失效](https://arxiv.org/abs/2612.50961v1) ⭐️ 8.0/10

一项实证研究发现，Ollama 0.40.26 和 KoboldCpp 1.127.1 在处理超长提示词时会静默地从开头截断，从而删除系统提示中的安全规则，而 llama.cpp、LM Studio、llama-cpp-python 和 vLLM 则会返回错误。在八个小型聊天模型（30 亿至 140 亿参数）上，Ollama 的截断使规则违反率从 45% 上升到 93%。 对于任何部署本地大语言模型的人来说，这是一个可立即采取行动的安全发现，因为安全指令通常放在系统提示的开头，可能在没有任何可见错误的情况下被静默丢失。研究表明，无害请求仍有 96% 的成功率，因此部署表面上看起来正常，但安全规则却正在被违反。 该研究采用受控方法，将缺失的规则重新加回相同的剩余文本中，使违规率降至 35%，从而将截断确定为原因；一个现有设置或一个缩短文档而非规则的小型封装即可消除这种损失。另外两个相关故障需要单独处理：Llama Guard 3 在截断后仍会标记有害请求，但几乎全部标记为列表中的第一个类别；Gemma 2 9B 在没有任何截断的情况下，一旦规则超出其 4,096 个 token 的注意力窗口就会丢失规则。

rss · arXiv LLM Inference · 12月31日 17:28

**背景**: Ollama、KoboldCpp、llama.cpp、LM Studio 和 vLLM 等本地大语言模型运行时允许开发者在自己的硬件上运行模型，它们通常会强制执行一个上下文窗口，限制模型能够关注的 token 数量。当提示词超出该窗口时，运行时必须拒绝请求或丢弃部分文本；从开头丢弃会删除系统提示，而安全规则通常就放在那里。Ollama 的截断行为已在其 GitHub 问题跟踪器中讨论过，而 llama.cpp 的服务器已知会在请求超出可用上下文大小时返回 400 错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ollama/ollama/issues/8531">Ollama Truncates Beginning of User Messages and System Prompt ...</a></li>
<li><a href="https://github.com/continuedev/continue/issues/9797">Context window not reset between prompts 400 “request exceeds...”</a></li>

</ul>
</details>

**标签**: `#llm-safety`, `#local-llm`, `#prompt-truncation`, `#ollama`, `#context-window`

---

<a id="item-4"></a>
## [“麦克斯韦期末考试”基准评估 AI 智能体的光学研究能力](https://arxiv.org/abs/2612.50918v1) ⭐️ 8.0/10

研究人员推出了名为“麦克斯韦期末考试”（Maxwell's Final Exam）的开源基准，在来自光学八大领域已发表研究的 40 个研究问题上评估了十种 AI 智能体系统，并对每份提交结果进行独立验证。表现最好的智能体解决了 60%的问题，甚至提出了一种新的拓扑光子晶体光纤设计，在不增大包层的情况下将模拟的约束损耗降低了 9.2 倍。 据作者所知，这是首次对自主 AI 智能体在真实光学研究任务上的表现进行全领域评估，为重新思考光学领域人与 AI 的分工提供了量化依据。它还为未来科学 AI 智能体的发展提供了一个共同的基准，与更广泛的“AI for Science”趋势直接相关。 所有智能体在系统配置与优化类任务上的成功率（45.0%）几乎是物理建模与预测类任务（15.7%）的三倍，且有 47.9%达到主要光学目标的提交未能通过独立验证。此外，工作条件的变化会使多达 57%的可比设计对的相对性能发生逆转，凸显了可靠性方面的隐忧。

rss · arXiv Agent Infra · 12月31日 17:09

**背景**: AI 已被广泛用于光学领域来设计器件、重建图像和控制实验，而 AI 智能体则有望更进一步，自主开展科学研究。光子晶体光纤是一种利用微结构包层导光的光纤，约束损耗衡量的是光从纤芯泄漏的程度；拓扑光子晶体光纤则利用拓扑保护实现稳健导光。近期出现了 Agents' Last Exam 和 OpticsLab 等基准，用于测试 AI 智能体在真实专业任务和实验室任务上的表现，而“麦克斯韦期末考试”将这一评估专门扩展到了光学研究领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Photonic-crystal_fiber">Photonic - crystal fiber - Wikipedia</a></li>
<li><a href="https://arxiv.org/pdf/2501.15107">Topological photonic crystal fibre</a></li>
<li><a href="https://arxiv.org/abs/2606.05405">[2606.05405] Agents' Last Exam - arXiv.org</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#scientific discovery`, `#benchmark`, `#optics`, `#autonomous research`

---

<a id="item-5"></a>
## [StickRUA：推理智能体用火柴人轨迹编程人形机器人全身运动](https://arxiv.org/abs/2612.50021v1) ⭐️ 8.0/10

StickRUA 是一个分层框架：System 2 推理智能体将语言指令和机载观测转化为头部、骨盆、手腕和脚踝的同步火柴人轨迹，再由名为 StickMimic 的统一 System 0 策略在人形机器人上执行这些轨迹。在六类任务中，该系统在仿真中报告 91.9% 的成功率，而最强基线为 56.8%；在实体人形机器人上成功率为 83.1%。 这项工作为高层语言推理与底层全身关节控制之间提供了实用的桥梁，而后者正是具身智能和人形机器人领域的关键瓶颈。通过让推理智能体在火柴人轨迹层面编程运动，而不是发出描述不足的任务指令或高频关节指令，它有望让通用人形智能体在操作、动态运动和地形穿越中更加可靠。 StickMimic 被训练为在保留全部六条火柴人轨迹的同时，根据精确交互、高动态运动和复杂地形的物理需求调整跟踪反馈；推理智能体则利用每个阶段的观测结果生成下一段运动。报告的结果涵盖仿真中的六类任务以及在实体人形机器人上的部署，项目页面为 stickrua.github.io。

rss · arXiv Agent Infra · 12月31日 07:58

**背景**: 人形机器人全身控制之所以困难，是因为任务级语言指令无法充分说明身体各部分的协调方式，而直接关节控制又要求以快于当前推理模型的速度应对平衡和接触扰动。近期的机器人使用智能体将预训练推理模型应用于具身任务，而通过强化学习训练的运动跟踪策略通常用于让机器人跟随参考运动。StickRUA 将这两类思路结合起来：由推理智能体编写火柴人运动程序，再由统一策略进行跟踪。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2612.50021">StickRUA: From Mind to Humanoid Motion with Stick Figures</a></li>
<li><a href="https://arxiv.org/html/2612.22298">Unifying Humanoid Motion Tracking and Generation via...</a></li>

</ul>
</details>

**标签**: `#humanoid robotics`, `#embodied AI`, `#robot learning`, `#motion planning`, `#hierarchical control`

---