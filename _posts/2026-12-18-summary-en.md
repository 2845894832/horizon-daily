---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 52 items, 6 important content pieces were selected

---

**AI Opportunity Radar**
1. [Gemini Helium 发布与定价](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [GPT-Live-1.2 全双工视频](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [divemakeup：轻量 Go 版 computer-use 代理](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [Databricks 开源 Unity Ontology](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Whiteboard：把 PR 变成可视化 RFC](#item-ai-opportunity-5) ⭐️ 5.0/10
6. [Kimi K3.2 Flash 内部模型曝光](#item-ai-opportunity-6) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [Gemini Helium 发布与定价](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 5.0/10

Google 发布 Gemini Helium 模型，主打高吞吐量工作负载、并行子智能体和复杂多步骤任务，支持 100 万 token 上下文窗口，定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元。Google 称在默认思考设置下 Helium 达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%，内部实时编程测试中中等思考模式成本预计降低 20% 至 30%；这些均为官方宣称，未见独立验证。模型今日起在 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini、Gemini 应用及 Google AI Pro 与 Ultra 订阅中开放。

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「为什么是现在」** Helium 的定价与能力更新让多步骤、多智能体工作负载的 token 成本有了新的比较基准，但这是模型能力与成本更新，不是新的付费需求信号。时间窗口无法从现有材料判断。

**「产品机会」** 单独把 Helium 做成产品路径不清晰，它更像可被集成的底层能力。可考虑的方向是面向需要长上下文、多步骤任务的小团队做垂直应用或成本优化工具，MVP 可以是基于 Gemini API 的批量任务编排或 token 成本对比脚本，按订阅或按量收费；但目标用户的具体付费意愿在现有材料中未披露，需要自行验证。个人或两三人小团队做原型可行，能否形成持续付费产品无法从现有材料判断。

**「服务机会」** 现有材料没有显示企业或团队对 Helium 的部署、集成、定制或培训需求，也没有招聘、社群提问等需求来源。若要做服务，只能基于开发者对模型选型和成本优化的普遍疑问自行验证，目前没有服务需求迹象。

**「钱在哪一边」** 公开材料只披露了官方定价：每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，以及官方宣称的输出 token 减少逾 40%、中等思考模式成本降低 20% 至 30%。没有独立可查的付费客户数、收入或采购证据。

**「风险」** 评论区指出 Gemini 3.1 Flash Lite 定价为每百万输入 0.25 美元、输出 1.50 美元，Helium 价格明显更高；如果高吞吐场景对成本敏感，用户可能转向更便宜的模型。Google 自身也可能用后续模型或降价覆盖这一档位。

**「社区讨论」** 有评论者称在其 Minecraft 多智能体长时程基准 KradleBench 上，Helium 是表现最好的 Google 模型，速度和智能的组合适合延迟敏感工作；这是单一评论者的自测结果，不是独立共识。另有评论者抱怨 Gemini 模型命名难以比较，并直接对比了 Helium 与 Gemini 3.1 Flash Lite 的价格。

**Tags**: `#模型发布`, `#API定价`, `#多智能体`, `#成本优化`, `#生态信息`

---

<a id="item-ai-opportunity-2"></a>
### [GPT-Live-1.2 全双工视频](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 5.0/10

OpenAI 发布语音模型 GPT-Live-1.2，ChatGPT 可同时听、说、看，支持摄像头实时视频和手机屏幕共享。Plus、Pro、Business 和 Enterprise 用户默认使用该模型，视频与屏幕共享在 iOS 和 Android 上可用。公告未披露 API 定价、付费方规模或收入数据，属于生态能力更新。

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Why now」** GPT-Live-1.2 is now available in both ChatGPT and the OpenAI API, and the API availability is what makes a developer-built integration possible at all. The timing is also crowded: Google&\#x27;s Gemini Live Duplex 1, a comparable full-duplex audio-visual model, was released on December 17, 2026, one day before this item, so any real-time video assistant built on GPT-Live-1.2 is entering a market where a competing API already exists. The source does not disclose pricing or rate limits for the video capability, so the cost side of the window cannot be judged from the available material.

**「能不能做成产品」** 目标用户是已有自建 MCP 或硬件链路的个人开发者与极客，他们想给游戏、设备排障、现场操作等场景加一个随时可召唤的实时视觉助手。MVP 可以是一个本地 MCP 服务：把屏幕或摄像头视频流接入 GPT-Live-1.2，提供“现在该往哪走”“这个报错怎么处理”这类按需问答，并可选通过树莓派等小硬件执行简单控制。收费方式可先做一次性买断的脚本/插件，或按调用量转售；个人或两三人小团队估计数周可做出原型。卡点在于依赖单一供应商 API，且公告未给出 API 价格与配额，成本模型无法从现有材料判断。

**「能不能接单」** 有迹象显示个人开发者会自己动手集成，例如评论中有人把 GPT-Live-1.2 接入自建 PS5 MCP 做游戏助手，但公开材料未显示企业或团队为这类集成付费的需求。可交付物可能是 MCP 接入、视频流适配、硬件联动调试或一次性培训，需求来源目前只能从评论区看到零散个人案例，不足以判断服务市场。

**「商业信号」** 公开材料未披露 GPT-Live-1.2 的 API 定价、付费客户数或收入数据；公告只说明 Plus、Pro、Business 和 Enterprise 用户默认使用该模型，视频与屏幕共享在 iOS 和 Android 上可用，这属于订阅套餐内的功能覆盖，而非独立收费产品。外部检索只找到 OpenAI 实时 AI 负责人 Justin Uberti 在 VapiCon 2026 的技术分享，以及 Google 的 Gemini Live Duplex 1 作为同类全双工音视频模型存在，均未提供可比的商业数据。

**「风险」** 最大风险是平台依赖：能力、价格和可用性都由 OpenAI 单方面决定，API 涨价、限流或功能调整会直接让套壳产品失效。其次是同质化，任何开发者都能接入同一模型，差异化只能来自场景与硬件集成。

**「评论区实战信息」** 有开发者报告已把 GPT-Live-1.2 接入自建 PS5 MCP，直接接收完整 h264 视频流，替代此前“录屏抽帧 + 决策模型 + 必要时调 LLM”的方案，并可通过树莓派执行控制。另有用户反馈 OpenAI 近期音频模型在自然度上不如早期版本，属于个人体验而非共识；也有人指出类似视频对话能力此前在免费 Copilot 中出现过。

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/ru-RU/index/introducing-gpt-live-1-2/">Представляем GPT - Live - 1 . 2 с поддержкой... | OpenAI</a></li>
<li><a href="https://openrouter.ai/google/gemini-live-duplex-1">Gemini Live Duplex 1 - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://www.youtube.com/watch?v=Y-HWUD-s6yE">Inside GPT - Live : OpenAI&#x27;s New Voice Architecture - YouTube</a></li>
<li><a href="https://openrouter.ai/google/gemini-live-duplex-1">Gemini Live Duplex 1 - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>

</ul>
</details>

**Tags**: `#OpenAI API`, `#实时视频/多模态`, `#MCP 集成`, `#生态更新`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-3"></a>
### [divemakeup：轻量 Go 版 computer-use 代理](https://github.com/web-casa/divemakeup) ⭐️ 5.0/10

divemakeup 是 web-casa 在 GitHub 上开源的 computer-use 代理替代品，用 Go 编写，体积约 30 MB，定位为 OpenAI Skydive 的轻量替代。该条目在 Hacker News 上获得 233 分、110 条评论，说明关注度真实；但公开材料未披露开源协议、版本号、维护者规模或任何商业数据，目前处于开源发布阶段，能力边界与稳定性无法从现有材料判断。

hackernews · bigwhite · Dec 18, 05:30 · [Discussion](https://news.ycombinator.com/item?id=50947359)

**「Why now」** OpenAI unveiled Skydive on December 14, 2026, a voice-controlled desktop agent on GPT-6.1 Terra that drives a Mac at over 300 clicks per minute and cuts benchmark task times from roughly 11 minutes to about two \(tool-1-1, tool-1-2, tool-1-3\). Four days later this ~30 MB Go alternative appeared on HN with 233 points and 110 comments, and commenters report Skydive burning through their plan allowance faster than before, which is the concrete cost complaint the project is responding to. The window is short: the alternative is only useful while Skydive&\#x27;s usage limits and pricing stay painful, and OpenAI can close that gap with a cheaper tier or a free local mode.

**「能不能做成产品」** 目标用户是已经在用 computer-use 代理、但被额度消耗速度困扰的个人开发者和中小团队。他们具体的麻烦是：同一订阅计划下 Skydive 消耗额度更快，而换成直接调 API 的成本又不确定。MVP 可以是一个自托管的轻量代理加用量/成本看板：本地跑 Go 二进制，接入用户自己的模型 API key，记录每次屏幕操作调用的 token 与费用，并支持按任务限额。收费方式适合一次性买断或低价订阅（例如按席位或按托管实例），个人或两三人团队估计数周可做出可用版本。真正的卡点不在代码，而在模型 API 成本与获客：代理本身不产生模型能力，用户最终仍要为视觉模型调用付费，且 OpenAI 等平台方随时可能用免费或内置功能覆盖这一层。

**「能不能接单做服务」** 有初步需求迹象但很弱：评论区有人明确说如果成本能优化“看起来是我会用的东西”，也有人希望桌面应用直接提供 MCP 或 API 而不是持续扫描屏幕。这类需求目前只出现在 HN 评论区，没有看到招聘岗位、企业采购或社群付费提问。可交付的服务形态是：帮团队把 divemakeup 部署到内网、接入自有模型、做成本审计与限额配置，或按客户应用定制 MCP/API 适配以减少屏幕扫描。客户大概率是已有 computer-use 使用经验的小团队，而不是企业级采购方；现在接单更多是定制集成，不是标准化服务。

**「Market Signal」** No pricing, revenue, paid-customer counts, or funding are disclosed in the source item or the tool results; the project is open source and BYOK \(Qwen, Gemini Live, OpenAI, Ollama\), so the only visible money flow is users paying model providers directly. The clearest demand signal is a commenter saying Skydive &quot;seems to use up my allowance much faster&quot; on the same plan and that an optimized alternative &quot;looks like something I could use&quot; — that is one user&\#x27;s stated willingness, not evidence of payment. A third-party listing describes divemakeup as an open-source cross-platform Skydive replacement, but no commercial data accompanies it.

**「风险」** 最大风险是平台方覆盖：OpenAI 等厂商可以直接在 Skydive 里做成本优化或提供更便宜的调用方式，让第三方轻量代理失去存在理由。其次是同质化：computer-use 代理开源项目众多，divemakeup 目前没有披露差异化能力（如准确率、速度基准），难以形成付费壁垒。

**「评论区实战信息」** 有用户（dsdungeon）报告 Skydive 在同一计划下消耗额度明显更快，并说如果成本能优化会考虑使用——这是目前唯一接近付费意愿的信号，但只是个人陈述，不是付费证据。另有用户（LinXitoW、mococa）认为让 AI 逐帧“看”屏幕找按钮本身浪费，更希望桌面应用直接实现 MCP 或 API；这是观点而非实测结论。还有人（f1ay）指出“速度”被当作与 Skydive 的差异点，但描述不够准确，说明项目宣称的差异化尚未被社区验证。

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=eXvu1HykFZc">What OpenAI &#x27;s 300-Click-a-Minute Skydive Demo Left Out - YouTube</a></li>
<li><a href="https://www.pymnts.com/news/artificial-intelligence/2026/openais-skydive-lets-users-talk-ai-through-desktop-tasks/">PYMNTS | OpenAI ’s Skydive Lets Users Talk AI Through Desktop...</a></li>
<li><a href="https://briefzio.com/briefs/openai-skydive-macos-gpt-6-1-terra">OpenAI Launches Skydive Mac Agent Running at 17x H… | Briefzio</a></li>
<li><a href="https://github.com/web-casa/divemakeup/releases">Releases · web-casa/divemakeup · GitHub</a></li>
<li><a href="https://gittiger.com/repo/web-casa/divemakeup">web-casa/divemakeup · GitTiger</a></li>

</ul>
</details>

**Tags**: `#computer-use`, `#开源替代品`, `#AI Agent`, `#成本优化`, `#HN 热议`

---

<a id="item-ai-opportunity-4"></a>
### [Databricks 开源 Unity Ontology](https://latent.space/p/databricks-unity-ontology/) ⭐️ 5.0/10

Databricks 本周宣布将 Unity Ontology（原 Genie Ontology）开源，定位为“开放、可治理的企业数据上下文层”。初始实现发布在 Unity Catalog OSS 的一个分支上，配套 Ontology Manager 控制面、Unity Ontology MCP 和若干 API，并计划支持 RDF、OWL、OKF、Apache Ossie 等格式的导入导出。它通过名为 OntoRank 的机制自动学习组织知识并按引用与组织层级排序，团队成员也可手动维护 domain 和 page。任何 agent 都能通过 MCP 接入，但 Databricks 明确表示自家 Genie 在推理企业数据上更强。

rss · Latent Space · Dec 18, 17:59

**「为什么是现在」** Databricks 同期宣布 40 亿美元战略融资、2360 亿美元估值和超过 80 亿美元的收入 run-rate（同比增长超 70%），并称新资金将用于推进 Genie 和 Unity Ontology。CTO Matei Zaharia 的说法是上下文层正成为企业 AI 的瓶颈，因此需要开放且可扩展。窗口长度无法从现有材料判断：开源目前只是 Unity Catalog OSS 上的一个分支，而非稳定发布版。

**「能不能做成产品」** 对个人开发者来说，直接做上下文层产品做不成：核心价值依赖企业数据、治理权限和 Databricks 平台本身，且 Snowflake、Palantir、Microsoft、NVIDIA 都在同一赛道。可行的窄口是围绕 MCP 的集成工具，例如把 Unity Ontology 接到非 Databricks 的 agent 或内部系统、做 ontology 导入导出格式转换（RDF/OWL/OKF）、做本地开发与调试用的 mock 环境。目标用户是已经在用 Databricks 的数据平台团队。MVP 可以是一个 MCP 客户端适配器或格式转换 CLI，两三人一到两个月可做出雏形。收费方式更可能是按项目或买断的小工具，订阅制缺乏依据。

**「能不能接单」** 潜在客户是已采购 Databricks 的企业数据团队，交付物可能是 ontology 建模咨询、MCP 接入与权限配置、内部知识导入的定制实施。但现有材料没有显示这类需求已经出现：没有招聘信息、社群提问或客户案例，且开源实现仍在分支阶段，企业侧大规模落地的前提尚不成立。

**「钱在哪一边」** 公开材料披露的付费方是 Databricks 自身：80 亿美元收入 run-rate、2360 亿美元估值、40 亿美元融资，均为公司官方宣称。没有任何第三方为上下文层付费的价格、客户数或收入数据被披露。竞争格局方面，文章列出 Snowflake、Palantir、Microsoft、NVIDIA 为最接近的对手，其中只有 NVIDIA 也开源了自己的产品。

**「风险」** 开源目前只是 Unity Catalog OSS 的一个分支，API 和格式支持（RDF/OWL/OKF/Apache Ossie）都可能变动，基于它做的小工具容易被上游改动打断。同时 Databricks 明显更希望用户使用自家 Genie，第三方 agent 通过 MCP 接入的体验和优先级没有保证。

**Tags**: `#企业AI`, `#上下文层`, `#开源生态`, `#大厂动态`, `#MCP集成`

---

<a id="item-ai-opportunity-5"></a>
### [Whiteboard：把 PR 变成可视化 RFC](https://whiteboard.build/) ⭐️ 5.0/10

Whiteboard 是 YC W26 团队做的云端代码审查工具，把 pull request 转成带视频、架构图和可点击下钻到逐行 diff 的交互式 RFC。它要求 agent 通过 CLI 或 MCP 上传 agent traces 和验证证据，并强制图表链接到代码、结论链接到证据来源。团队此前做过一个开源桌面版（github.com/devdotfast/whiteboard），因发现用户更多用它理解同事和非技术成员（FDE、PM）的改动，才重做成云端多人协作版。目前是公开可试用的进行中产品，支持 GitHub 登录与个人 token，定价和开源协议未披露。

rss · Hacker News Show HN · Dec 17, 19:35

**「为什么是现在」** 团队的说法是：即使已经在用 CodeRabbit、Greptile 这类 AI 代码审查工具，仍然过不了 Mitchell Hashimoto 的“白板测试”——能否坐下来把系统画出来并辩护设计决策。同时 PM、FDE、销售开始提交代码，工程师需要理解“改了什么、为什么改”。时间窗口无法从现有材料判断，材料里没有给出采用率或增长数据。

**「能不能做成产品」** 照搬做不成：需要同时做 CLI/MCP、代码解析、可视化渲染、多人协作和 GitHub 集成，且获客依赖开发者渠道，个人或两三人团队很难在完整形态上竞争。可行的窄切口是只做其中一环，例如“PR 变更摘要 + 架构图生成”的 CLI 或 GitHub Action，或面向非技术成员（PM/FDE）的只读变更解读页，按仓库或席位订阅收费。MVP 估计需要数周到数月，但材料未披露 Whiteboard 的定价与付费转化，无法判断这个窄切口是否有人愿意单独付钱。

**「能不能接单」** 材料里没有出现服务需求迹象：没有招聘、社群提问或客户求定制的记录。唯一可推断的潜在需求是团队想在自己的仓库里接入 Whiteboard 或类似流程，但这属于产品自助接入，不是外包服务。

**「钱在哪一边」** 官方称 Brilliant 和 Fieldguide 的开发者在使用 Whiteboard，但这是厂商自述，没有独立证据。定价、收入、付费客户数均未披露。可确认的只有 HN 帖子 59 分、24 条评论，属于小范围曝光，不构成商业信号。

**「风险」** CodeRabbit、Greptile 等已有 AI 代码审查工具若把可视化摘要做成免费功能，会直接覆盖这个切口；此外该产品依赖 GitHub 的权限与 API，平台策略变化会影响接入方式。

**Tags**: `#AI代码审查`, `#开发者工具`, `#竞品分析`, `#可视化文档`, `#YC项目`

---

<a id="item-ai-opportunity-6"></a>
### [Kimi K3.2 Flash 内部模型曝光](https://x.com/lyraxana/status/2133894221237191048) ⭐️ 5.0/10

据 X 用户 lyra 的帖子和截图，月之暗面一款名为 kimi-k3.2-flash 的内部模型已被部署，并由早期测试者试用；lyra 称这是月之暗面首个 Flash 级模型。截图显示其上下文窗口为 1,048,576（约 100 万），支持视觉、视频和推理。月之暗面尚未官方确认或发布说明，目前只有单一来源和截图，没有公开的 API、定价或开放时间。

telegram · zaihuapd · Dec 18, 15:25

**「为什么是现在」** 现有材料只说明该模型处于内部部署和早期测试阶段，没有给出官方发布时间表、API 开放计划或定价，因此时间窗口无法从现有材料判断。

**「产品机会」** 现阶段做不成独立产品：模型未官方确认，没有公开 API、价格和配额，个人开发者无法基于它构建可收费的产品。若后续官方开放 API，可能的方向是面向需要长文档或视频理解的小团队做垂直工具（如长视频摘要、合同/报告检索问答），但目标用户、付费意愿和 MVP 形态都取决于官方定价与能力边界，目前无法判断。

**「服务机会」** 没有服务需求迹象：材料中没有企业采购、招聘、社群提问或客户询价的信息，且模型尚未公开，无法交付部署或集成服务。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、收入、付费客户数或融资信息，月之暗面也未就该模型发表说明。

**「风险」** 该信息仅来自单一 X 用户和截图，模型名称、能力参数和部署状态都可能不准确或随后变更；即使属实，Flash 级模型通常由厂商以低价 API 直接提供，个人开发者做中间层的空间有限。

**Tags**: `#模型发布情报`, `#长上下文`, `#多模态`, `#未官方确认`, `#间接机会`

---