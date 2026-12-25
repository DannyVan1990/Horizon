---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 43 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [上游 anacron 软件被曝自 2025 年 12 月起包含后门](#item-tech-news-1) ⭐️ 9.0/10
2. [Rust 1.101.0 正式发布](#item-tech-news-2) ⭐️ 9.0/10
3. [Futhark 1.0 正式发布](#item-tech-news-3) ⭐️ 8.0/10

**AI 创作者雷达**
1. [微软发布开源多智能体框架 Agensh 1.5：16 智能体团队在长编码任务中成本更低且表现更好](#item-ai-creator-1) ⭐️ 8.0/10

**医疗健康**
1. [新立法旨在加快突破性医疗技术惠及患者的速度](#item-medical-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 软件被曝自 2025 年 12 月起包含后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

安全人员在 upstream anacron 软件包中发现了一个后门，该后门存在于 2.3-46 到 2.3-53 之间的版本中，并自 2025 年 12 月起影响多个 Linux 发行版。Ubuntu 26.10 和 Kali Linux 均分发了受此漏洞影响的软件包版本。而 Debian 稳定版等未采用这些受影响版本的系统则不受波及。

hackernews · Lobsters · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** Anacron 是一种常用的任务调度工具，类似于 cron，但特别适用于未全天候开机（如经常休眠或关机）的笔记本和桌面 Linux 系统。

**「影响」** 使用 Ubuntu 26.10 或 Kali Linux 等受影响发行版的系统管理员需要立即检查其 anacron 软件包版本并进行修复或降级。

**「社区讨论」** 社区成员指出，受影响的版本号范围为 2.3-46 至 2.3-53，并对这样一个长期稳定且改动不大的老旧软件包如何能通过合并并引入后门表示困惑与担忧。同时，有经验的用户分享了在 /tmp 目录下检测该后门 payloads 的具体排查方法。

**标签**: `#security`, `#linux`, `#open source`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [Rust 1.101.0 正式发布](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/) ⭐️ 9.0/10

Rust 编程语言 1.101.0 版本已正式发布。该版本带来了常规的稳定性更新和功能改进，适用于所有使用该语言进行系统级编程和软件开发的开发者。

rss · Lobsters · 12月24日 15:13

**「背景」** Rust 项目采用每六周发布一次新稳定版本的迭代周期，持续为开发者提供语言特性、编译器优化和标准库增强。

**标签**: `#Rust`, `#Programming Languages`, `#Software Engineering`, `#Releases`

---

<a id="item-tech-news-3"></a>
### [Futhark 1.0 正式发布](https://futhark-lang.org/blog/2026-12-24-futhark-1.0-released.html) ⭐️ 8.0/10

数据并行函数式编程语言 Futhark 现已正式发布 1.0 版本。该语言主要面向 GPU 计算，旨在通过优化编译器实现高效的数组并行处理。

rss · Lobsters · 12月24日 11:49

**「背景」** Futhark 的首个版本 0.1.0 于 2017 年 10 月发布，其初始版本的推出标志着相关博士研究工作的结束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://futhark-lang.org/blog/2017-10-04-futhark-0.1.0-released.html">Futhark 0. 1 . 0 released</a></li>
<li><a href="https://futhark-lang.org/blog/2026-08-26-towards-1.0.html">Towards Futhark 1 . 0</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#compilers`, `#gpu computing`, `#functional programming`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [微软发布开源多智能体框架 Agensh 1.5：16 智能体团队在长编码任务中成本更低且表现更好](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/) ⭐️ 8.0/10

微软研究院发布了开源多智能体编码框架 Agensh 1.5，旨在处理长编码任务。在同等总智能体小时数下（例如 1 个智能体运行 96 小时对比 16 个智能体运行 6 小时），16 个智能体组成的团队在 5 个困难软件重建基准测试的平均得分上超越了单智能体。新版本引入了智能体轮换机制和代码修改建议功能，且在搭配部分模型时实现了成本下降。

rss · MarkTechPost · 12月24日 13:59

**「为什么值得关注」** 该版本展示了通过调整多智能体团队规模（如用 16 个短周期智能体替代 1 个长周期智能体）来优化开发预算与性能的实际案例，为开发者在 AI 编码任务中的资源分配提供了可参考的复现数据。

**「内容切入角度」** 可做角度：从微软 Agensh 1.5 的多智能体协作架构出发，探讨“多智能体分工与轮换机制”如何改变长代码任务的成本与效率结构。

**标签**: `#Microsoft`, `#Multi-Agent`, `#Coding Assistant`, `#Open Source`, `#AI Agents`

---

## 医疗健康

<a id="item-medical-news-1"></a>
### [新立法旨在加快突破性医疗技术惠及患者的速度](https://medcitynews.com/2026/12/new-legislation-aims-to-get-breakthrough-medtech-to-patients-faster/) ⭐️ 7.0/10

众议院和参议院于本周早些时候批准了一项新立法，旨在加速新医疗技术的 Medicare（联邦医疗保险）覆盖审批流程。这项政策旨在让患者能够更早地从创新医疗技术中受益。

rss · MedCity News · 12月24日 21:01

**「临床背景」** 加快 Medicare 的覆盖审批代表着医疗监管政策的重要转变，有助于缩短突破性医疗技术获批后的患者准入时间。

**「影响」** 该立法有望使患者更快获得创新医疗技术，并缩短医疗技术开发商和医疗系统在产品商业化落地时的等待周期。

**标签**: `#Medtech`, `#Healthcare Policy`, `#Medicare`, `#Regulation`

---
{% endraw %}
