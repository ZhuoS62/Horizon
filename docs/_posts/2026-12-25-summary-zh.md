---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 19 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [AirDrop 0 点击链披露](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh 与 AMD RDNA3 Metal 驱动](#item-tech-news-2) ⭐️ 8.0/10
3. [anacron 上游后门](#item-tech-news-3) ⭐️ 8.0/10
4. [混元开源 Hy4.1 flash](#item-tech-news-4) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [AirDrop 0 点击链披露](https://calif.io/research/airdrop) ⭐️ 8.0/10

这篇研究披露了一条完整的 AirDrop 0 点击攻击链，起点是一个 TLS 缺陷，最终可一路推进到设备被控制。可用的检索结果显示，这条链包含五个阶段：TLS 漏洞让攻击者伪装成机主，AirDrop 因而接受并打开恶意 PDF。当前材料没有给出独立验证的修复状态或受影响版本范围。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备之间的近距离文件传输功能，安全研究通常会关注它在身份验证、自动接收和文件解析环节的组合风险。检索结果还提到，这次研究把 AirDrop 伪装与 PDF 攻击串联成一条完整链路，因此理解它需要同时看传输层身份冒充和文档处理漏洞这两部分。

**「影响」** 如果研究结论成立，使用 AirDrop 的 iPhone 或 iPad 用户需要把“仅限联系人”或类似限制视为不足以阻止这类链式攻击，因为攻击者仍可能伪装成可信设备并诱导自动接收文件。检索结果还显示，研究者声称这条链可达到完整设备接管，因此相关防护重点应放在修补 TLS 身份冒充和文件自动打开路径上。

**「社区讨论」** 评论区主要在讨论这类攻击为何总能借助 PDF 查看器或文档解析器扩展到更严重的后果，有人质疑 iOS 是否应把这类组件放进更严格的沙箱。也有人指出，AirDrop 链与 PDF 漏洞叠加后会变得“致命”，并追问相关 iOS 漏洞是否已向苹果披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#vulnerability research`, `#mobile systems`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh 与 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 介绍了一个在 System76 Thelio Astra Arm 工作站上运行 macOS 的 Hackintosh 项目，并称其配套的 Metal 驱动已经可用于 AMD 的离散显卡。根据报道，这个驱动不仅支持 Polaris 和 RDNA2，还支持 RDNA3 GPU。文章还提到，在该机器上，AMD RX 6700 XT 的 Metal 计算表现超过了 M4 Pro。 

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 通常指在非苹果硬件上运行 macOS；这次的特殊之处在于目标平台是 Arm 架构，而不是常见的 x86 兼容机。外部报道补充说，这个项目使用的是 System76 Thelio Astra Arm Ampere Altra Max 工作站，并且驱动作者面向的是 AMD Polaris、RDNA2 和 RDNA3 这些不同代际的离散 GPU。 

**「社区讨论」** 评论区最有价值的讨论集中在 Metal 驱动验证上。steelbrain 建议把该驱动放到其 metal2vulkan 的一致性测试套件中跑一遍，因为 Metal 规范细节复杂，驱动作者往往缺少完整文档。其他评论主要是在表达对 Hackintosh 仍能继续演进的惊讶与兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#gpu-drivers`, `#metal`, `#arm`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [anacron 上游后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据 Openwall 转载的安全讨论，这起事件指向上游 anacron 包中存在后门，受影响版本为 2.3-46 到 2.3-53。社区评论称，Debian stable 的 trixie 仍是 2.3-43，因此不受影响；Ubuntu 26.10 和 Kali Linux 则已打包了受影响版本。由于当前可用材料只有新闻帖和评论，尚不能从这里单独核实完整技术细节。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在机器并非持续开机时补跑定时任务的 cron 变体，常见于桌面和笔记本环境。该条目所附的外部检索结果只确认了这是一个安全邮件列表话题，并未提供更多可核实的技术背景，因此这里仅保留与事件理解直接相关的最小上下文。

**「影响」** 如果你使用的是 Ubuntu 26.10 或 Kali Linux，并且系统中安装了 anacron，就需要检查是否已获得修复或回滚到未受影响版本；而 Debian stable 用户按评论所述不在受影响范围内。对于依赖桌面/笔记本默认任务调度的系统，是否安装了该包会直接决定暴露面。

**「社区讨论」** 评论里最有用的分歧集中在“谁受影响”与“攻击者目标是什么”。有人指出受影响版本主要落在 Debian testing/sid、Ubuntu 26.10 和 Kali Linux；也有人质疑把一个老旧稳定包的大改动合并进来为何没有被拦下，并推测这更像一次本地提权而非更广泛的远程入侵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seclists.org/">SecLists.Org Security Mailing List Archive</a></li>
<li><a href="https://news.ycombinator.com/">Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#open-source`, `#linux-distributions`, `#supply-chain`

---

<a id="item-tech-news-4"></a>
### [混元开源 Hy4.1 flash](https://aihot.news/daily/2026-12-25) ⭐️ 8.0/10

腾讯混元团队发布了开源权重模型 Hy4.1 flash 及其 INT4 量化版，并同步上线 Hugging Face、ModelScope 和 AtomGit。该模型总参数为 220B，其中包含 63.5B 的 Engram 参数，每个 token 约激活 12B 参数，支持文本与图像输入、文本输出，上下文窗口达到 1M tokens。

rss · AIHOT 日报 · 12月25日 00:00

**「背景」** 这条消息属于一次大模型发布，重点在于“开源权重”和“长上下文”两个能力点：前者意味着模型可在公开平台获取权重，后者则说明它面向超长文档、代码或多轮对话场景。源文还明确给出了量化版 INT4，表示同一模型同时提供了更适合部署的低精度版本。

**标签**: `#large language models`, `#open source`, `#multimodal AI`, `#long context`, `#AI industry`

---
{% endraw %}
