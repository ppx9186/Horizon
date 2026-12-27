---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [英伟达 AI 芯片的 EUV 光刻产能占比从 2023 年的 1%飙升至 6-9%](#item-tech-news-1) ⭐️ 8.0/10
2. [Dav1d 1.6.0 “Concorde” 发布，带来显著性能优化与多线程改进](#item-tech-news-2) ⭐️ 7.0/10
3. [JSON Huang：一种在 GPU 上解析 JSON 的算法](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux 发布 Linux 7.4 进展报告](#item-tech-news-4) ⭐️ 7.0/10
5. [SHA-512 降轮碰撞攻击取得进展](#item-tech-news-5) ⭐️ 7.0/10
6. [Armin Ronacher 谈智能体工程对开源与编程语言的影响](#item-tech-news-6) ⭐️ 7.0/10
7. [Antigravity 开放云端部署功能，支持免本地配置发布应用](#item-tech-news-7) ⭐️ 7.0/10
8. [Google DeepMind 开始为 Gemini 模型部署密码分析防护](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [为什么管理者仍应招聘人类工程师](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [英伟达 AI 芯片的 EUV 光刻产能占比从 2023 年的 1%飙升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

根据 Epoch AI 的最新数据分析，英伟达的 AI 芯片在 2026 年消耗了全球 6%至 9%的极端紫外光（EUV）光刻机产能，而这一比例在 2023 年仅为 1%左右。随着其产能份额的大幅攀升，未来的 AI 硬件生产将高度依赖于全球 EUV 制造产能的扩张速度。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景介绍」** EUV（极紫外光）光刻技术是制造高精度、前沿半导体芯片不可或缺的关键工艺。目前，全球最先进的 EUV 光刻机设备基本由少数几家企业垄断，其产能直接决定了高端 AI 芯片和处理器的生产上限。

**「影响与分析」** 英伟达对全球 EUV 产能的大规模占用，凸显了其在尖端半导体供应链中日益增长的主导地位，同时也引发了外界对半导体制造产能过度集中以及全球供应链脆弱性的担忧。

**「社区讨论」** Hacker News 社区讨论了当前全球仅有一家荷兰公司能够供应 EUV 设备的行业现状，并担忧这种高度集中的供应链容易成为制约全球 AI 发展的潜在单点故障。评论者还对其他消耗前沿硅片产能的应用场景（如 CPU、GPU 和比特币矿机）以及未来计算的能耗瓶颈展开了思考。

**标签**: `#Artificial Intelligence`, `#Hardware`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-2"></a>
### [Dav1d 1.6.0 “Concorde” 发布，带来显著性能优化与多线程改进](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

VideoLAN 社区发布了 dav1d 1.6.0 “Concorde”，这是该流行 AV1 视频解码器 Concorde 系列的首个版本。新版本引入了重大的性能优化和多线程改进，特别针对高核心数 CPU 进行了调度器重写，在 64 线程的 1080p 解码场景下实现了约 40% 的性能提升。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景介绍」** dav1d 是由 VideoLAN 和 FFmpeg 社区共同开发的开源 AV1 视频解码器，旨在提供一个便携、正确且高性能的实现。在此版本之前，dav1d 的解码器核心已经过大量的汇编优化。

**「影响与兼容性」** 使用 dav1d 进行 AV1 解码的应用（如 FFmpeg）将直接受益于多线程调度机制的改进，从而在现代多核处理器上获得更高的吞吐量并减少线程唤醒开销。

**「社区讨论」** 社区讨论指出，1.6.0 版本通过重写任务调度器，解决了旧版本中线程频繁唤醒检查空队列导致的上下文切换开销问题，这一优化被评论者类比为数据库系统中的经典并发同步优化。

**标签**: `#av1`, `#video-codecs`, `#open-source`, `#performance`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：一种在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

“JSON Huang”是一种专为在图形处理器（GPU）上解析 JSON 数据而设计的新算法，它利用并行扫描和状态机单子来处理解析任务。作者开发了名为 \`pleasant\` 的开源库来展示该算法，并正致力于在吞吐量和能效方面超越 CPU 端的同类方案。这一技术方案将并行计算原语应用于非结构化数据处理，为高性能数据解析提供了新的可能性。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统 JSON 解析器通常高度依赖 CPU 串行或向量化指令（如 simdjson）进行词法分析和结构验证。由于 GPU 擅长高并发的大规模数据处理，如何在 GPU 架构上高效实现涉及分支和状态跳转的文本解析一直是一个技术挑战。

**「社区讨论」** 社区成员认为该算法对并行计算中前缀和（prefix sum）的解释非常清晰，但指出对于小文件而言，GPU 传输与调度开销可能会抵消性能优势。此外，有开发者分享了在数据库引擎中使用 SIMD CPU 与 GPU 后端桥接 OLTP 和 OLAP 的实际应用场景。

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 发布 Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 项目发布了 Linux 7.4 进展报告，详细介绍了在 Apple Silicon 硬件上运行 Linux 的逆向工程与开发成果。报告内容涵盖了上游内核补丁、M3 虚拟机支持、MSR 视频卸载以及苹果触控板机制和音频采样率处理等技术细节。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个旨在将 Linux 完整移植到搭载 Apple Silicon 的苹果 Mac 电脑上的开源项目，其开发过程涉及大量的底层硬件逆向工程。

**「社区讨论」** 社区读者对报告中深入的技术分解（如苹果触控板及音频采样率的处理细节）给予了高度评价，并赞赏该项目公开透明的沟通方式，认为其为开源社区树立了典范。同时，也有用户表示在 Touch ID 等功能完全支持之前，会选择继续观望。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Open Source`, `#Hardware Reverse Engineering`, `#Operating Systems`

---

<a id="item-tech-news-5"></a>
### [SHA-512 降轮碰撞攻击取得进展](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

学术研究报告显示，针对减轮（reduced-round）SHA-512 的碰撞攻击取得显著进展，大幅降低了寻找多步碰撞的计算成本。目前针对 38 轮 SHA-512 的碰撞攻击已变得实用，其计算代价在一年内从 $2^\{99\}$ 降至 $2^\{53.58\}$（约合 1,479 个 V100 小时），而完整的 80 轮 SHA-512 算法尚未被破解。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** 密码学哈希函数通常采用多轮迭代结构来混淆和扩散输入数据。针对特定哈希算法的密码分析往往从减少轮数的弱化版本开始，逐步评估其安全边界并测试碰撞抵抗能力。

**「社区讨论」** 评论指出，虽然研究证明 38 轮碰撞攻击的开销大幅下降且相关方法可应用于 SHA-256，但距离完全破解包含 80 轮的完整 SHA-512 还有很大距离。部分观点认为，SHA-2 系列经过二十多年考验依然稳固，但也有意见建议在设计中采用更大安全余量以应对分析技术的持续演进。

**标签**: `#Cryptography`, `#Security`, `#SHA-512`, `#Cryptanalysis`

---

<a id="item-tech-news-6"></a>
### [Armin Ronacher 谈智能体工程对开源与编程语言的影响](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 分享了 Armin Ronacher 的年终回顾，探讨了智能体工程（agentic engineering）对 Python、Rust 和 JavaScript 等编程语言及开源社区的颠覆性影响。Ronacher 指出，尽管开源运动赢得了自由软件的胜利，但当前大语言模型正在引发劳动力的彻底重组，且先发企业正逐渐关闭开源的大门。他呼吁那些选择退出该讨论的资深开发者重新加入进来，共同引导技术朝正确的方向发展。

rss · Simon Willison · 12月27日 11:54

**「背景」** 开源和自由软件社区长期致力于推动自由许可软件的普及与发展，并在这一领域取得了历史性胜利。随着大语言模型及代码生成智能体的兴起，软件开发的模式和社区生态正面临着前所未有的结构性转变。

**标签**: `#artificial intelligence`, `#software engineering`, `#open source`, `#agentic workflows`

---

<a id="item-tech-news-7"></a>
### [Antigravity 开放云端部署功能，支持免本地配置发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 宣布面向所有 Antigravity 用户开放云端部署功能，允许用户直接从 Google Cloud 远程代理部署应用，免去本地配置云工具的繁琐流程。符合条件的 Google AI Pro 或 Ultra 个人账号无需绑定信用卡，即可免费部署最多 10 个线上应用。用户只需在对话中描述应用需求，系统便会自动配置 Cloud Run、Firestore 及 Google 登录，并生成可直接分享的 HTTPS 链接。

telegram · zaihuapd · 12月27日 03:00

**「背景」** Antigravity 是 Google DeepMind 推出的开发辅助工具，旨在通过对话式交互降低软件开发与部署的门槛。

**「影响」** 开发者和普通用户无需进行复杂的本地云环境配置，即可利用 AI 代理快速将创意转化为带有公共访问链接的线上应用。

**标签**: `#artificial intelligence`, `#cloud computing`, `#developer tools`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [Google DeepMind 开始为 Gemini 模型部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布已开始为其最新 Gemini 模型 Carbon 和 Neon 部署专用的密码分析防护，并更新了生成式 AI 禁止使用政策，以防止模型被用于削弱广泛使用的加密方案。DeepMind 预计该防护只会影响极少数特定请求，开发者仍可使用 Gemini 将代码迁移到后量子加密、进行安全审查，以及生成教学和数学证明。该公司承认新防护可能会产生误拒，目前正着手改进以减少误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 随着人工智能在代码生成和安全分析领域的应用日益广泛，大语言模型潜在的安全滥用风险（如协助攻击加密算法）引发了业界的重点防范。此前在 12 月 2 日，美国相关机构曾呼吁加快向后量子加密迁移，以应对未来量子计算对现有加密体系带来的安全挑战。

**「影响」** 依赖 Gemini 进行高级安全研究或密码学相关开发的工程师需要注意，涉及削弱加密方案的请求可能会遭到模型拒绝；但合法的后量子迁移、代码安全审查及教学任务则不受影响。

**标签**: `#Artificial Intelligence`, `#Cryptography`, `#Security`, `#Google DeepMind`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [为什么管理者仍应招聘人类工程师](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月27日 00:00

**「背景」** 在技术公司中，管理者常常会考虑是否可以用大语言模型（LLM）取代昂贵的人类软件工程师。作者指出，尽管大语言模型在某些领域表现惊艳，但现阶段它们尚不具备完全替代人类的能力。

**「方案」** 作者认为，大语言模型极度依赖专业工程师的深度引导，它们在独立构思时往往会给出平庸甚至顽固的错误主意，若无人监管则会导致奇怪的行为在长期运行中不断放大。由于缺乏长期维护能力、无法承担问责、且在处理真实世界中涉及的监管合规和复杂冲突时表现不佳，大语言模型无法与人类团队相比。与受控环境下的炫酷演示不同，真正的软件工程需要持续维护、应对客户压力并进行架构纠偏。正因如此，即使是领先的 AI 实验室也仍在积极招聘人类工程师，当前软件行业依然处于人类与大语言模型紧密配合的“半人马时代”。

**「启示」** 大语言模型在软件开发中更需要专业专家的驾驶与纠偏，而非直接取代人类。管理者在评估技术转型时，应当认清演示与真实长期维护之间的巨大鸿沟。

**标签**: `#ai-coding-assistants`, `#software-engineering`, `#engineering-management`, `#llm-limitations`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

中国国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月全国规模以上工业企业利润同比增长 14.8%，利润总额达到 7.45 万亿元人民币，其中电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局表示，人工智能相关设备的持续需求带动了此次工业利润的增长，其中 11 月当月工业企业利润同比增长了 4.9%。

**标签**: `#China economy`, `#industrial profits`, `#electronic equipment`, `#macroeconomic data`

---
{% endraw %}
