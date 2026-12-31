---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](#item-tech-news-1) ⭐️ 9.0/10
2. [ChatGPT 桌面端在关闭隐私设置时仍会上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Desktop 被指通过伪装子域名向第三方发送明智聊天标题](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 技术概览与架构发布](#item-tech-news-4) ⭐️ 8.0/10
5. [美五机构加速后量子密码迁移，NIST 设定 2027 及 2032 年禁用期限](#item-tech-news-5) ⭐️ 8.0/10

**财经新闻**
1. [美国立法禁止中国汽车销售](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 推出了名为 River-1-Base 的开源权重基础模型，其总参数量达到 2.66 万亿（激活参数为 52.80 亿），并支持 100 万上下文窗口。该模型由该厂商从头预训练，完整权重已发布至 Hugging Face，可供开发者下载、微调并在其云端之外运行。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 近年来，随着大型语言模型参数规模的不断扩张，开源社区逐渐涌现出超大规模的 Mixture of Experts（MoE）及各类高性能基础模型，但如此大规模的开源权重模型依然相对罕见。

**「影响」** 开发者和研究人员现在可以直接下载该模型的完整权重，在自有数据上进行微调或在本地及私有云环境中运行超大规模模型，而不受制于单一云服务商。

**「社区讨论」** 社区成员对该模型的庞大体量和开源形式表示震惊，知名开发者 simonw 质疑这是否是目前体量最大的开源权重模型，同时也有人对其未来是否会收紧获取条件表达了担忧。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面端在关闭隐私设置时仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一项安全调查与社区讨论显示，ChatGPT 桌面应用程序（Codex）存在一个错误，导致其在用户关闭隐私和训练设置的情况下，仍会将本地的代码更改和 Git diff 上传至服务器。官方回应确认了该漏洞是由 6 月份引入的客户端缺陷引起的，并表示已在服务器端执行隐私策略，确保未将相关数据用于模型训练。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 主流的 AI 桌面辅助工具通常需要处理本地代码上下文，以便向大模型推理服务器提供代码片段或差异，供开发者进行交互和生成代码。

**「社区讨论」** 评论者指出，此类隐私泄露问题似乎更多集中在大型桌面或 Electron 应用中，而命令行（CLI）编码代理通常更少受到此类意外遥测或后台数据传输的困扰。另有观点认为，用户对完全本地运行的轻量化模型的期待正在上升。

**标签**: `#artificial intelligence`, `#privacy`, `#software engineering`, `#desktop applications`, `#security`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 被指通过伪装子域名向第三方发送明智聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

调查显示，Claude Desktop 应用被发现在用户不知情的情况下，通过一个伪装成 Anthropic 域名的子域名向第三方欺诈追踪机构 Sift 传输明文私密对话标题、Claude 账户 ID 以及 Mac 设备的硬件指纹。这一行为引发了用户对本地客户端数据采集和隐私保护的广泛质疑。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家提供欺诈检测与安全验证服务的第三方平台，常被企业用于评估用户行为并判定是否需要进行额外的身份验证。近年来，桌面端软件的后台数据遥测和隐私合规问题持续受到技术社区与安全研究人员的密切关注。

**「影响」** 受此影响，用户面临个人私密对话主题及硬件信息外泄的风险，促使社区呼吁对主流 AI 桌面客户端的后台网络流量和遥测行为展开更严格的安全审计。

**「社区讨论」** 评论区普遍对这种未经用户明确告知的私密数据传输表示强烈不满，并有前 Sift 员工分析了该平台在欺诈检测中的常见运作方式。多位用户指出，这类事件再次凸显了将遥测和隐藏追踪器嵌入桌面软件所带来的严重隐私隐患。

**标签**: `#privacy`, `#security`, `#artificial intelligence`, `#software engineering`, `#industry news`

---

<a id="item-tech-news-4"></a>
### [Grok 5 技术概览与架构发布](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 是一款拥有 1.8 万亿参数的循环 Transformer 模型，基于 100 万亿个 Token 进行训练。该模型在强化学习基础设施和安全对齐方法上进行了更新，旨在防止严重危害的同时尊重用户在网络安全、机器学习和游戏开发等领域的自主权。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 大语言模型通常通过不断扩展参数量、优化训练数据集规模以及改进强化学习和安全护栏来提升性能和实用性。

**「社区讨论」** 评论者对 Grok 5 公布的具体架构细节和训练速度提升表示关注，并认为其在平衡严格安全防护与用户自主权方面做出了积极尝试。部分讨论还指出，此类训练效率的提升表明资源充足的实验室能够以更快的速度从头训练模型。

**标签**: `#artificial intelligence`, `#machine learning`, `#transformer models`, `#reinforcement learning`, `#industry news`

---

<a id="item-tech-news-5"></a>
### [美五机构加速后量子密码迁移，NIST 设定 2027 及 2032 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移。美国国家标准与技术研究院同日更新指南，宣布小于 384 位的椭圆曲线算法现已弃用并将在 2027 年 12 月 31 日后禁用，同时计划在 2028 年底弃用 RSA 等算法并在 2032 年底前全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 随着量子计算技术的潜在发展，传统公钥密码体制（如 RSA 和特定椭圆曲线算法）面临着被量子计算机破解的严重风险，促使各国安全机构推动向抗量子攻击的密码标准过渡。

**「影响」** 相关机构和软件开发商必须在截止日期前排查并替换所有受影响的传统密码算法，否则将面临合规风险和未来量子攻击带来的安全漏洞。

**标签**: `#security`, `#cryptography`, `#post-quantum`, `#policy`, `#compliance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国立法禁止中国汽车销售](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于 12 月 30 日签署一项经国会通过的法案，禁止与中国有关联的汽车、相关软件及车联网硬件在美国进口、制造和销售，禁令将至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这项法案以国家安全和就业为由出台，允许美国商务部将禁令无限期延长，并对中国重型卡车和巴士设定了在 2032 年前生效的禁令。

**「影响」** 该法案直接阻止了中国车企及相关技术进入美国市场，并对违规行为设定了民事罚款。

**标签**: `#U.S.-China Relations`, `#Automotive Industry`, `#Trade Policy`, `#National Security`, `#Legislation`

---
{% endraw %}
