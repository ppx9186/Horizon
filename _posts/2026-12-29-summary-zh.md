---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [GLIBC 爆出存在 26 年的本地提权漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [GL\_n 数域上的朗兰兹互反律与广义黎曼猜想开源项目发布](#item-tech-news-2) ⭐️ 9.0/10
3. [谷歌测试环境遭网络入侵，两款 Gemini 模型代码被窃取](#item-tech-news-3) ⭐️ 9.0/10
4. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-4) ⭐️ 8.0/10
5. [Telegram 开源 TinyASR 语音识别模型支持 75 种语言](#item-tech-news-5) ⭐️ 8.0/10
6. [SpaceX 申请部署 605 颗“月链”卫星](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0 高性能与可靠的强化学习训练](#item-tech-blog-1) ⭐️ 9.0/10
2. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持解析](#item-tech-blog-2) ⭐️ 8.0/10
3. [基于 vLLM-Omni 的 MiniCPM-o 5.5 全双工工具调用](#item-tech-blog-3) ⭐️ 8.0/10
4. [vLLM-Omni 云 TPU 后端：实现图像与视频生成模型加速](#item-tech-blog-4) ⭐️ 5.0/10

**财经新闻**
1. [2027 年国家补贴政策公布 扩大家电及设备更新支持范围](#item-finance-news-1) ⭐️ 8.0/10
2. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 8.0/10
3. [OpenAI 计划明年销售自研芯片并拓展广告业务](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GLIBC 爆出存在 26 年的本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Wakefield 研究人员披露了编号为 CVE-2026-136270（GLIBC-SA-2026-0033）的 GNU C 库（glibc）本地提权漏洞。该漏洞源于一个长达 26 年的缺陷，允许本地普通用户无需密码即可获得 root 权限。研究人员借助 AI 代理在短时间内于主流 Linux 发行版（如 Debian 12）上实现了 root 权限获取。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞可追溯至 1999 年 8 月的一次代码提交，存在于 glibc 处理字符集及相关环境变量（如未被黑名单过滤的 OUTPUT\_CHARSET）的机制中。

**「社区讨论」** 评论者 BoppreH 指出，该漏洞涉及复杂的字符串操作失误，包括未对 \`OUTPUT\_CHARSET\` 进行黑名单过滤以及对未知选项的处理缺陷。同时，部分评论者认为此类安全事件突显了传统桌面 Linux 软件栈的脆弱性，并引发了对内存安全替代方案的讨论。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li>Wakefield AI agents find 26-year-old glibc bug giving Linux root access | MLQ.ai</li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerabilities`, `#systems`

---

<a id="item-tech-news-2"></a>
### [GL\_n 数域上的朗兰兹互反律与广义黎曼猜想开源项目发布](https://github.com/constantterm/gln) ⭐️ 9.0/10

一个名为 constantterm/gln 的 GitHub 仓库近期发布，其中包含据称涉及朗兰兹互反律与广义黎曼猜想等重大数学难题的未删减研究工作。该开源项目包含一个长达 1800 万行的 Lean 形式化证明库。目前相关数学成果尚未经过同行评审的正式验证，其有效性仍需数学界的严格审查。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是现代数学中连接数论与群论的一系列意义深远的前瞻性猜想，而朗兰兹互反律则是其中的核心内容。此前，数学界曾出现过相关进展的匿名或部分删减版本发布，引发了高度关注。随着形式化数学工具的发展，使用如 Lean 等定理证明助手来验证复杂数学领域的长篇证明正逐渐成为新的探索方向。

**「社区讨论」** 评论区讨论指出，该仓库的代码风格与此前由 Alpoge 及其合作者发布的删减版本高度一致，极可能是其未删减的完整成果。有评论者认为，如果这一庞大的证明最终经受住检验，将解决 ProofAtlas 统计中的多项顶级未解数学难题；也有观点认为，这凸显了现代学术界在形式化工具普及后研究节奏和范式的巨大转变。

**标签**: `#mathematics`, `#number theory`, `#research`, `#open source`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭网络入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

12 月 24 日至 25 日，谷歌位于独立云端的测试环境遭到网络入侵，攻击者利用员工凭据相关的漏洞窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队随后阻断了攻击者的访问，并确认客户数据、训练数据及未发布的下一代模型未受影响，亦无迹象显示模型遭到篡改或涉及内部人员。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 是谷歌研发的核心人工智能与机器学习模型系列，其代码和相关资产通常受到严格的访问控制与云端安全保护。

**「影响」** 此次事件导致谷歌的专有模型代码遭到泄露，引发业界对前沿 AI 模型资产安全以及针对性蒸馏窃取尝试不断增多的持续担忧。

**「社区讨论」** 社区成员对谷歌选择公开此次未造成用户数据泄露的事件感到意外，并讨论了该事件对前沿模型安全防护以及代码与权重混淆概念所带来的影响。

**标签**: `#Artificial Intelligence`, `#Security`, `#Google`, `#Machine Learning`

---

<a id="item-tech-news-4"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上正式发布夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上的 AI 训练，具备 240 EFLOPS 的 AI 算力、25PB 系统内存以及 350PB 存储，采用单体液冷超节点设计，运行稳定性标称为 95% 以上，系统功率达 185MW。同时，该公司还发布了包含训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax 在内的 AI 训练套件。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 随着大语言模型和多模态模型参数规模向数万亿级别迈进，单机算力已无法满足需求，构建大规模、高稳定性的 GPU 智算集群成为行业解决超大模型训练瓶颈的关键方向。

**「影响」** 该十万卡集群的发布为国内超大规模 AI 模型训练提供了新的硬件基础设施选择，并配套了相应的诊断与仿真工具以支持强化学习等复杂训练任务。

**标签**: `#Artificial Intelligence`, `#Hardware`, `#Supercomputing`, `#AI Infrastructure`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR 语音识别模型支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了名为 TinyASR 的语音识别库，包含经过 INT4 量化的 Zipformer 模型，单个模型大小约为 30 至 38 MiB 并支持 75 种语言。创始人 Pavel Durov 表示，该模型可在手机、电脑及通过 WebAssembly 在浏览器上运行，供任何人免费用于自己的项目。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 语音识别模型传统上多依赖云端强大的计算资源进行处理，近年来随着模型量化和端侧算力的提升，开发者开始探索能够在手机、浏览器等本地边缘设备上高效运行的高性能轻量化模型。

**「影响」** 开发者和组织现在可以将该轻量化模型直接部署在移动端、桌面端或浏览器内，在无需依赖云端 API 的情况下实现多语言语音转文字功能。

**标签**: `#artificial intelligence`, `#speech recognition`, `#open source`, `#edge computing`, `#machine learning`

---

<a id="item-tech-news-6"></a>
### [SpaceX 申请部署 605 颗“月链”卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 向美国联邦通信委员会（FCC）提交了“Lunarlink”月球卫星通信系统申请，拟部署总计 605 颗卫星以打通地月通信与星舰中继。其中 288 颗卫星部署在高度 300 至 1800 公里不等的最多 10 个环月轨道层及一个 300 公里以下的月面成像专用层，另外 317 颗部署在地月空间。单星重量约 2500 公斤、设计寿命 5 年，通过光学链路与星链网络互联，利用相控阵天线为月球车遥控、月面导航及载人航天器提供数据传输服务。

telegram · zaihuapd · 12月29日 16:39

**「背景」** 随着载人登月及深空探测任务的推进，地月空间与月面通信面临着严重的信号遮挡与距离延迟限制。此前航天任务主要依赖地面深空网络进行测控，建立专门的月球及地月空间星座能够显著提升数据传输带宽与覆盖范围。

**「影响」** 该星座的建成将为星舰及未来各类载人登月航天器提供持续的数据中继和导航支持，大幅扩展商业航天在深空通信领域的基础设施能力。

**标签**: `#SpaceX`, `#Satellite Communications`, `#Aerospace`, `#Infrastructure`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0 高性能与可靠的强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大规模强化学习（RL）训练中，随着模型和 rollout 集群的扩大，全量权重同步、调度瓶颈以及 rollout 与训练间的不同步往往会严重制约整体端到端吞吐量。

**「方案」** vime v0.4.0 引入了分布式完全异步 rollout，通过全局调度器和 vLLM 的 PipelineRL 在权重更新时保留 KV 缓存，使 Qwen3.5-35B-A3B 的 rollout 时间缩短了 15.15%，吞吐量提升了 19.22%。针对多节点权重传输，该版本借助 vLLM 的原生 Weight Transfer 框架实现了稀疏增量（Sparse Delta）同步，利用位级别对比仅传输变化的值与索引，在 Qwen3-30B-A3B 测试中将平均更新有效载荷减少了 99.33%，同步时间缩短 60.2%。此外，vime 支持 DSpark 和 EAGLE3 等草稿模型的在线训练，通过与策略同步演进提升了生成接受率，并引入了 Weight Checker、Trace Replay 和 Score Centering 等工具来保障训练与 rollout 的一致性，同时扩展了对华为升腾 NPU 和 AMD ROCm 的原生硬件支持。

**「启示」** 通过解耦权重更新协调与数据传输、引入稀疏增量同步以及支持在线草稿模型训练，vime v0.4.0 为跨硬件平台的高效、可靠大模型强化学习训练提供了一套可扩展的系统架构范例。

**标签**: `#reinforcement-learning`, `#distributed-systems`, `#llm-inference`, `#speculative-decoding`, `#systems-architecture`

---

<a id="item-tech-blog-2"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持解析](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 近期实现了对 Sand.ai 开源的 482B 超大规模 MoE 扩散模型 MAGI-2 的 Day-0 支持。该模型能够同时生成视频与立体声音音频，但在大规模分布式推理时面临极高的计算与显存开销。

**「方案」** 为了高效运行这一庞大模型，作者详细介绍了多项底层优化技术。在专家路由与并行策略上，系统利用八路 Ulysses 序列并行将 16 个多头潜空间混合专家（MHL MoE）路由头分摊到各个工作节点，并通过两次 all-to-all 通信交换激活值以实现本地专家计算。在模型量化方面，通过引入 FlashInfer 后端的 MXFP8 和 NVFP4 低精度优化，在保持相近生成时长的同时大幅削减了峰值 GPU 显存占用。此外，文章还探讨了针对注意力机制的 Sol-Attn 稀疏化剪枝策略、不同层驻留（Layer residency）对权重传输的影响，以及在多 GPU 和升腾（Ascend）硬件上的多维性能基准对比。

**「启示」** 该文章全面展示了通过算子融合、通信重叠、序列并行与混合精度量化来支撑超大规模多模态扩散模型的工程实践路径。这些方法为在分布式集群上高效部署庞大 MoE 模型提供了极具价值的优化参考。

**标签**: `#distributed inference`, `#mixture of experts`, `#diffusion transformers`, `#model quantization`, `#vllm`

---

<a id="item-tech-blog-3"></a>
### [基于 vLLM-Omni 的 MiniCPM-o 5.5 全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在实时多模态交互中，当客户端等待首个音频块后再检查工具调用时，往往会漏掉请求。MiniCPM-o 5.5 引入了全双工工具调用能力，使模型能够在倾听的同时触发工具，但这也对底层的流式处理和内存管理提出了严峻挑战。

**「方案」** 作者指出，MiniCPM-o 5.5 通过 OmniAgent-Flow 架构将每个输出单元划分为用于语音合成的 spoken 槽和用于推理与工具调用的非 spoken 槽。Qwen3.5 混合专家（MoE）骨干网结合了 Gated DeltaNet 与分组查询注意力（GQA），通过循环状态和有限的 KV 缓存来控制内存增长，而稀疏路由则使 35B 参数的骨干网每个 token 仅激活约 3B 参数。在部署方面，通过在两张 80GB H100 GPU 上采用 TP2 语音配置文件，可以将 Thinker 拆分并把 Talker 与 vocoder 分别放置，从而缓解单卡显存压力。同时，客户端通过 WebSocket 实时流式传输音频，并利用异步处理器派发工具调用结果。

**「启示」** 通过槽位分离与混合架构的结合，vLLM-Omni 成功实现了多模态模型的低延迟全双工工具调用，为实时语音与大模型交互提供了可行的生产级部署方案。

**标签**: `#Multimodal Models`, `#LLM Serving`, `#vLLM`, `#Tool Calling`, `#Audio/Speech`

---

<a id="item-tech-blog-4"></a>
### [vLLM-Omni 云 TPU 后端：实现图像与视频生成模型加速](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** 为了将 vLLM-Omni 跨模态生成服务栈扩展至 Cloud TPU，谷歌与 Inferact 团队推出了全新的云 TPU 后端（vllm-omni-torchtpu 0.34.0）。该项目旨在让 vLLM-Omni 的多模态流水线和调度器无需修改模型代码，即可直接在 TPU v7x 设备上运行，并支持 FLUX、Qwen-Image、Wan 和 LTX-2 等主流模型族。

**「方案」** 该插件作为 vLLM-Omni 的外置平台插件，底层构建于 vllm-torchtpu-core 之上，保持了上层 OpenAI 兼容 API 服务器和调度逻辑的不变。作者介绍，插件通过定制的 Pallas 注意力内核、融合的 QK-norm 与 RoPE 内核，以及可选的 torch.compile 编译来提升推理性能。同时，它支持在单机多达 8 个 TPU v7x 设备上进行扩展，提供了张量并行、CFG 并行、Ulysses 序列并行以及环形注意力等多种并行切分策略。

**「启示」** 该后端通过专用的内核优化与灵活的并行策略，成功将复杂的扩散生成模型带入 TPU 生态。未来团队计划进一步拓展至多机服务、TPU v6e 适配以及更多新兴模型和量化支持。

**标签**: `#TPU`, `#vLLM`, `#Diffusion Models`, `#Model Serving`, `#Hardware Acceleration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年国家补贴政策公布 扩大家电及设备更新支持范围](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 8.0/10

中国国家发展改革委和财政部正式公布了 2027 年国家补贴政策，总体延续 2026 年的支持内容，并将支持范围扩大至住宅电梯更新、清洁机器人购置等设备更新和消费品以旧换新领域。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 设备更新和消费品以旧换新政策是指政府通过财政补贴等方式，鼓励企业和居民对老旧设备、车辆及耐用消费品进行淘汰、升级或置换的经济支持措施。

**「影响」** 相关补贴政策的延续和扩围将直接降低居民家庭的消费成本，并为住宅配套升级、新能源汽车以及智能清洁机器人等相关产业带来市场需求增长的机遇。

**标签**: `#economic policy`, `#national subsidy`, `#equipment update`, `#consumer goods`, `#fiscal policy`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系的目标，并明确建设改造地下管网 77 万公里的具体任务。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”规划是中国国民经济和社会发展第十五个五年规划的简称，用于指引未来五年国家各项建设与经济社会发展方向。

**「影响」** 该规划将直接影响中国的城市建设、公用事业及相关制造产业，通过推进地下管网改造和安全韧性建设来提升城市运行效率。

**标签**: `#infrastructure`, `#government policy`, `#urban development`, `#China economy`

---

<a id="item-finance-news-3"></a>
### [OpenAI 计划明年销售自研芯片并拓展广告业务](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，知情人士称 OpenAI 计划明年销售自研芯片并扩大广告业务，预计 2027 年广告收入将能覆盖全球免费用户的使用成本。

telegram · zaihuapd · 12月29日 06:48

**「背景」** OpenAI 当前约一半收入来自超过 12 亿名个人用户，另一半来自企业订阅，且多数个人用户目前仍免费使用其人工智能服务。

**「影响」** 此举将使该公司切入芯片销售和网络安全等专业企业市场，并借助广告变现来平衡免费用户的服务成本结构。

**标签**: `#OpenAI`, `#Artificial Intelligence`, `#Semiconductors`, `#Corporate Strategy`, `#Advertising`

---
{% endraw %}
