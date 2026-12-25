---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 28 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [谷歌在 Debian anacron 软件包中发现可执行 root 代码的后门](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM 发布 v0.36.0 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 正式发布，基于 Rust 与 WebAssembly 重构](#item-tech-news-3) ⭐️ 8.0/10
4. [ZeroTier 遭遇未授权访问安全事件并建议用户重建网络](#item-tech-news-4) ⭐️ 8.0/10
5. [《Grug 脑开发者》：倡导软件工程简化的讽刺散文](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 笔记本被发现伪装成更新服务的后门程序](#item-tech-news-6) ⭐️ 7.0/10
7. [杭州市第一人民医院完成浙江首例植入式脑机接口手术](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [国家邮政局约谈中通快递](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌在 Debian anacron 软件包中发现可执行 root 代码的后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时，发现 anacron 的 2.3-46 至 2.3-53 版本中藏有后门，攻击者可借此以 root 权限运行特定的 4 KB 载荷。该后门自 2025 年 12 月起存在并隐藏在错误修复代码中，谷歌已于 12 月 23 日向 Debian 进行了通报。

telegram · zaihuapd · 12月25日 04:40

**「背景」** Anacron 是一种基于时间的 Linux 作业调度程序，用于确保即使系统在预定时间关机，也能执行定期任务。此次受影响的版本不仅存在于 Debian，还波及了 Kali Linux，并随 Ubuntu 26.10 桌面版发布，不过 Debian 稳定版和 Ubuntu LTS 版本未受影响。

**「影响」** 使用受影响版本 anacron 软件包的系统面临未经授权的 root 权限代码执行风险，相关用户和管理员应尽快检查并更新软件包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>

</ul>
</details>

**标签**: `#security`, `#debian`, `#vulnerability`, `#linux`

---

<a id="item-tech-news-2"></a>
### [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 项目于 2026 年 12 月发布 v0.36.0 版本，包含来自 427 位贡献者的 1,055 次提交。此版本新增了对 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 等多种模型和多模态架构的支持，引入了 Hopper SM90 上的原生 FP8-KV 注意力和 FlashAttention 4 等硬件优化，并升级了 Rust 前端与多平台打包构建。

github · khluu · 12月25日 10:21

**「背景介绍」** vLLM 是一个开源的大语言模型高速推理和服务引擎，通过 PagedAttention 等核心技术优化 KV 内存管理，广泛支持多种硬件后端并频繁推出新版本以适配前沿大模型。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#hardware`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 正式发布，基于 Rust 与 WebAssembly 重构](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已由原作者正式发布，这是对原始去中心化网络架构的全面重新设计。新版本采用 Rust 语言编写，并由 WebAssembly 驱动，标志着该项目技术栈的重要转变。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 早期的 Freenet 项目使用 Java 编写，并于 2023 年更名为 Hyphanet，而现今被称为 Freenet 的项目此前曾被称为 Locutus。

**「社区讨论」** 社区成员指出，当前的 Freenet 实际上是原项目作者开发的新项目，与早期的 Java 版本不同。同时，有开发者对 WebAssembly 平台缺乏统一的 ABI 表达了担忧，认为定制化的 ABI 会增加工具链支持的难度。

**标签**: `#december-2024`, `#rust`, `#webassembly`, `#distributed-systems`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [ZeroTier 遭遇未授权访问安全事件并建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

虚拟网络服务商 ZeroTier 宣布其系统于 2026 年 12 月 21 日遭受未授权访问，初步认定发生时间为 12 月 18 日至 22 日。此次事件涉及内部网络、数据库、有限的账单数据及可能受影响的代码仓库，且攻击者可能接触过托管控制器密钥。虽然目前尚无证据显示密钥遭实际访问或网络配置被篡改，但官方仍建议用户新建网络并迁移设备、重置多因素认证并密切留意账户异常。

telegram · zaihuapd · 12月25日 04:13

**「背景信息」** ZeroTier 是一种常用于构建虚拟局域网和实现跨地域设备安全互联的软件服务。其中的控制器（Controller）负责管理网络成员和访问控制配置，是整个虚拟网络权限管理的核心组件。

**「影响与建议」** 使用 ZeroTier 的管理员面临潜在的网络配置篡改风险，建议按照官方建议尽快重建网络、迁移设备并重置多因素认证以保障安全性。

**标签**: `#security incident`, `#virtual private network`, `#zerotier`, `#infrastructure`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [《Grug 脑开发者》：倡导软件工程简化的讽刺散文](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug 脑开发者》是一篇备受推崇的讽刺性编程散文，倡导在软件工程中追求极简主义并坚决避免不必要的复杂性。该文通过幽默的视角指出，复杂性是导致软件开发和维护困难的核心根源。文章持续在开发者群体中引发共鸣，被许多人视为新程序员入职时必读的基础指南。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 软件工程长期面临着由于过度设计、抽象层次过多以及工具链臃肿而带来的维护难题。关于如何平衡代码灵活性与可读性的讨论，一直是行业内的持久议题。

**「影响」** 开发人员和团队在编写非极端性能敏感的代码时，开始更加注重显式编程和长期的可维护性，以减少未来接手代码的维护成本。

**「社区讨论」** 社区读者普遍赞同“复杂性极坏”的核心观点，认为应当为五年后需要维护代码的后来者着想。不过，也有评论者指出，实际中的乱七八糟的代码往往源于缺乏足够的抽象和架构规划，是由无数次简单的、局部的修改堆叠而成的。

**标签**: `#software engineering`, `#developer culture`, `#simplicity`, `#programming principles`

---

<a id="item-tech-news-6"></a>
### [NixOS 笔记本被发现伪装成更新服务的后门程序](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在笔记本电脑上发现了一个伪装成系统更新服务的后门程序。该事件引发了社区对软件供应链漏洞以及直接管道执行远程安装脚本安全性的广泛关注与讨论。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 是一个基于 Nix 包管理器的 Linux 发行版，其通过声明式配置和不可变的包存储库来维护系统状态。长期以来，Linux 社区一直在探讨通过网络直接下载并执行未知脚本（如 curl \| sh）所带来的安全隐患。

**「社区讨论」** 社区讨论指出，该后门可能源于用户运行了未受信任的第三方安装脚本或代理工具，其性质与具体使用哪种 Linux 发行版关系不大，但它突显了当前软件供应链和不安全安装习惯所面临的严重风险。

**标签**: `#NixOS`, `#Security`, `#Supply Chain`, `#Linux`

---

<a id="item-tech-news-7"></a>
### [杭州市第一人民医院完成浙江首例植入式脑机接口手术](https://finance.sina.com.cn/wm/2026-12-25/doc-inkfikuw0941552.shtml) ⭐️ 7.0/10

杭州市第一人民医院近日为一名高位脊髓损伤患者成功实施了植入式脑机接口手术，这也是博睿康手部运动功能代偿系统 NEO 获批上市后在浙江省的首次临床应用。该系统主要面向 18 至 60 岁、病程一年以上且上肢保留部分功能的高位颈髓损伤四肢瘫患者，旨在帮助患者重建部分手部抓握功能。患者术后生命体征平稳，院方后续将开展解码调试、康复训练及长期随访。

telegram · zaihuapd · 12月25日 07:55

**「背景」** 植入式脑机接口技术通过在颅内植入电极采集大脑神经信号，结合解码算法将意图转化为外部设备的控制指令，近年来正逐步从实验室研究走向针对运动障碍等疾病的临床应用。

**「影响」** 高位颈髓损伤患者在浙江省内有了通过获批商业化脑机接口系统恢复手部运动功能的临床治疗选择，为相关神经康复技术的进一步普及积累了实践经验。

**标签**: `#Brain-Computer Interface`, `#Medical Technology`, `#Hardware`, `#Artificial Intelligence`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家邮政局约谈中通快递](https://www.peopleapp.com/column/30053852674-500007845725) ⭐️ 7.0/10

国家邮政局于 12 月 25 日正式约谈中通快递股份有限公司，要求其针对协议客户安全管理不严格以及虚构寄递流程信息等问题进行迅速排查整改。

telegram · zaihuapd · 12月25日 13:26

**「背景」** 监管部门对物流企业实施日常监督管理，以规范快递行业经营秩序并保护消费者合法权益。

**「影响」** 中通快递需按要求提升合规经营能力，这促使快递行业进一步加强寄递流程信息的真实性管控。

**标签**: `#regulatory action`, `#logistics industry`, `#ZTO Express`, `#State Post Bureau`

---
{% endraw %}
