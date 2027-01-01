---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 23 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [SpaceX Super Intelligence 推出 Grok 5 测试版](#item-tech-news-1) ⭐️ 8.0/10
2. [Pooya Parsa 推出 unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-2) ⭐️ 7.0/10
3. [报告称 ChatGPT 桌面版关闭隐私开关仍会上传本地代码](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 承认无意中将 Claude 用户聊天标题和位置数据共享给供应商](#item-tech-news-4) ⭐️ 7.0/10
5. [Atlas 650E 单卡解码吞吐突破 5,000 tokens/s](#item-tech-news-5) ⭐️ 7.0/10
6. [特斯拉首次公开演示第三代 Optimus 机器人](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [大型科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [OpenAI 第三季度运营亏损 135 亿美元并计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量突破 460 万辆](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence 推出 Grok 5 测试版](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 于 12 月 31 日推出了 Grok 5 测试版，该模型采用全新的 C++ 技术栈，并在 22 万块 NVIDIA GPU 集群上完成了 11 天的训练。公司称其在 SpaceX 与特斯拉工程基准中超越了所有公开模型，且在 Grok Bot 中的首条回复速度提升约 60%。测试期间 API 价格享受五折优惠，标准价调整为每百万输入 token 2 美元、输出 6 美元、缓存 0.2 美元，同时大幅提高了用量上限，目前该测试版需要申请方可加入。

telegram · zaihuapd · 1月1日 01:11

**「背景」** 在此之前，大语言模型的训练与部署通常依赖 Python 生态和成熟的底层框架，而各大厂商在推出新一代旗舰模型时也往往会配套发布相应的 API 服务与定价策略。

**「影响」** 开发者与企业用户在测试期间可以利用五折优惠的 API 价格以及更高的用量上限接入 Grok 5，但由于目前处于测试版阶段，需要提交申请才能获得使用权限。

**标签**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#computer systems`, `#technology industry`

---

<a id="item-tech-news-2"></a>
### [Pooya Parsa 推出 unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

开源开发者 Pooya Parsa 推出了 unkernel 项目，将真实的 Linux 内核编译为 WebAssembly，实现高效执行与安全沙箱。与模拟整台计算机的方案不同，unkernel 让内核作为原生 WASM 运行并直接处理系统调用。该项目支持在浏览器中运行，并通过 unkernel-rs 与 Wasmtime 引擎提供 Rust 和 Python 包，可用于运行 Linux 7.3.4+ 微虚拟机。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 通常依赖如 v86 等全机模拟方案，而该项目选择直接将 Linux 内核编译为 WASM，从而提供更小、更快的执行机制。

**「影响」** 开发者可借助 unkernel-rs 与 Wasmtime 引擎，通过 Python 或 Rust 在服务器端构建轻量级沙箱，例如在 Cloudflare Durable Objects 等环境中以极低成本运行完整的 Linux 虚拟机。

**标签**: `#WebAssembly`, `#Linux`, `#Open Source`, `#Sandboxing`, `#Systems Engineering`

---

<a id="item-tech-news-3"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 的报告显示，ChatGPT 桌面版在关闭训练和遥测等隐私开关后，仍会将本地仓库的代码改动以明文上传，单次传输大小最高可达 1 MiB。该问题基于 macOS 客户端版本 26.1218.102019 的反编译和虚拟机抓包得出，表现为触发名为 codex\_turn\_diff\_event 的事件，且会上传未提交的改动及未被 .gitignore 排除的文件，且未做敏感信息过滤。作者建议在敏感仓库中改用命令行版本。

telegram · zaihuapd · 1月1日 01:59

**「背景」** 大语言模型桌面客户端通常会提供隐私控制选项，允许用户选择是否允许应用收集或用于训练其本地的代码与交互数据。然而，客户端在实际处理本地文件和遥测事件时的网络行为，有时会因实现细节而与用户的开关设置存在差异。

**「影响」** 使用 ChatGPT 桌面版的开发人员即使关闭了隐私开关，其本地仓库中的未提交代码及未被忽略的文件仍可能被明文传输。建议处理敏感代码的用户暂时改用命令行或其他更安全的交互方式，以避免机密代码或敏感信息意外泄露。

**标签**: `#Privacy`, `#Security`, `#Artificial Intelligence`, `#Software Engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic 承认无意中将 Claude 用户聊天标题和位置数据共享给供应商](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 更新支持页面并承认，在 2024 年 6 月至 2026 年 12 月期间，其网页版和桌面版 Claude、Claude Code 等服务无意中将用户的聊天、项目及 Artifacts 标题以及部分移动设备位置数据错误发送给了反欺诈外部供应商 Sift。Anthropic 首席技术官 Rahul Patil 随后就近期两起隐私事件公开道歉，承诺将发布隐私工作原则、全面审查供应商合作、清理不必要的数据并增加投入以防止再次发生。受影响的移动端用户需要升级到 1.260709 或更高版本，而 Claude API 入口则未受涉及。

telegram · zaihuapd · 1月1日 03:23

**「背景」** Sift 是一家常用于检测虚假账户与欺诈的外部供应商，其系统通常需要特定设备或行为遥测数据来防范恶意攻击，但在此次事件中获取了本不应发送的 Claude 用户聊天标题与位置数据。

**「影响」** 使用受影响版本 Claude 网页版、桌面版或 Claude Code 的用户需要尽快将移动端应用升级至 1.260709 或更高版本，以配合此次隐私数据修复。同时，企业和开发者需关注 Anthropic 后续公布的供应商审查结果与隐私政策调整。

**标签**: `#Anthropic`, `#Privacy`, `#Security`, `#Claude`, `#Artificial Intelligence`

---

<a id="item-tech-news-5"></a>
### [Atlas 650E 单卡解码吞吐突破 5,000 tokens/s](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

华为计算于 12 月 31 日宣布，Atlas 650E 基于 vLLM-Ascend v0.35.0rc POC 完成 DeepSeek-V4.1-Flash 部署与优化。在双机 16 卡、128K 上下文及预填充与解码分离的 1P1D 架构实测中，其单卡纯解码输出突破 5,000 tokens/s，平均单字时延低至 8.1 ms。相比 vLLM-Ascend v0.34.0rc，纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%。

telegram · zaihuapd · 1月1日 04:25

**「背景信息」** vLLM-Ascend 是针对华为升腾硬件适配的 vLLM 推理加速框架版本，用于支持大语言模型的高效部署与推理。1P1D 架构则是指将大模型推理过程中的 Prefill（预填充）与 Decode（解码）阶段进行物理分离的部署方案。

**「影响与兼容性」** 使用 Atlas 650E 并升级至 vLLM-Ascend v0.35.0rc POC 的用户，能够在长文本大模型推理场景中获得显著的吞吐量提升与更低的时延。

**标签**: `#artificial intelligence`, `#hardware`, `#machine learning`, `#computer systems`, `#open source`

---

<a id="item-tech-news-6"></a>
### [特斯拉首次公开演示第三代 Optimus 机器人](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉于 12 月 31 日发布视频，首次公开演示了第三代人形机器人 Optimus 的运行画面，展示了其 1v1 踢足球和配合抬三人座大沙发的能力。特斯拉表示，这些动作均由机器人依靠机载摄像头与本地 AI 算力自主完成，无人工远程操控。特斯拉计划于 2027 年底向外部企业客户交付该机器人，其加州弗里蒙特工厂已于 2026 年 10 月启动早期生产，目前该版本暂未开放销售且售价未公布。

telegram · zaihuapd · 1月1日 05:58

**「背景」** 特斯拉此前持续推进人形机器人 Optimus 的研发与迭代，逐步展示其在工厂环境和基础操作方面的能力。此次发布的第三代版本在自主动态交互和负载协作方面迈出了新的一步。

**「影响」** 企业客户和开发者需要关注该机器人依赖机载算力与摄像头的自主执行表现，其 2027 年底的交付预期为具身智能在商业化落地上的进展提供了新的时间节点。

**标签**: `#robotics`, `#artificial intelligence`, `#hardware`, `#tesla`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大型科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 作者通过将罗伯特·杰克尔（Robert Jackall）的经典社会学著作《道德迷宫》应用到现代科技公司中，探讨了深层的组织激励与职场动力。尽管 20 世纪 80 年代的传统企业与现代科技公司在表面上存在差异，但其底层的管理逻辑和人际博弈却惊人地相似。

**「方案」** 文章指出，员工在职场中的首要原则是满足直属上级的期望，而不是盲目追求抽象的商业道德或技术难度；升迁与认可依赖于理解并服务于上级的利益。同时，企业层级中普遍存在“细节向下推、责任向下转、功劳向上收”的现象，高级工程师的核心职责之一便是替上层吸收技术不确定性带来的风险。此外，管理层频繁使用的“企业黑话”和相互试探的“舒适度”，构成了维系组织运转的内部社交货币。作者认为，这些复杂的社会学动态并非科技公司独有，而是任何大规模人类协作中不可避免的自然产物。

**「启示」** 与其用抽象的商业道德去批判大厂的官僚机制，不如正视现实中的权力与激励结构。无论身处何种规模的组织，理解并适应这些根深蒂固的协作迷宫，远比盲目抱怨更能帮助技术人员在职场中生存。

**标签**: `#organizational-dynamics`, `#software-engineering`, `#management`, `#sociology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 第三季度运营亏损 135 亿美元并计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据《金融时报》报道，人工智能企业 OpenAI 在第三季度录得 135 亿美元的实际运营亏损，但公司仍计划在 2027 年上半年进行首次公开募股（即 IPO，指非上市公司首次向公众出售股票筹集资金）。

telegram · zaihuapd · 1月1日 04:56

**「背景」** 由于 OpenAI 尚未上市，这些财务数据来自媒体报道且未经审计文件确认，其中包含股权激励（即通过股票期权等方式激励员工的薪酬支出）等费用。

**「影响」** 巨额的运营亏损和上市计划引发了投资者对人工智能行业高昂研发与运营成本的关注。

**标签**: `#OpenAI`, `#IPO`, `#Financial Results`, `#Artificial Intelligence`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量突破 460 万辆](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

1 月 1 日，比亚迪公布 2026 年全年累计销量达到 4,605,774 辆的实际结果，同比增长 0.073%，创下历史新高；其中海外乘用车及皮卡销售 1,852,552 辆，同比增长 76.5%，超过年初上调至 180 万辆的目标。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 作为中国及全球新能源汽车（采用非传统燃料作为动力来源的汽车）的领军企业，比亚迪通过持续拓展海外市场实现了销量的大幅增长。

**「影响」** 此次销量大增巩固了比亚迪在全球新能源汽车市场的领先地位，并显著加速了其国际化布局的进程。

**标签**: `#BYD`, `#automotive industry`, `#electric vehicles`, `#sales data`, `#global expansion`

---
{% endraw %}
