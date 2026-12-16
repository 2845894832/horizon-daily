---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 48 items, 7 important content pieces were selected

---

**AI Opportunity Radar**
1. [Gemini Live 1 与 Duplex 1 发布](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [Allstate 遭 AI 工具持续攻击](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [Fly Sprites 沙箱接入 Datasette Agent](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [谷歌发布 Gemini Decision 2 与 Lyria 4](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Gemini Mac 免费开放后台 Computer Use](#item-ai-opportunity-5) ⭐️ 5.0/10
6. [Seedance 2.6 发布，API 未上线](#item-ai-opportunity-6) ⭐️ 5.0/10
7. [Codex 图形界面加自定义模型](#item-ai-opportunity-7) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [Gemini Live 1 与 Duplex 1 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 5.0/10

Google 发布了 Gemini Live 1 和 Gemini Live Duplex 1 两个实时语音/多模态模型，并开放了 Gemini API 与 Live Interactions API（WebSocket/WebRTC），支持异步工具调用和 Google Search grounding。Gemini Live 1 面向生产环境语音 agent，Duplex 1 可在 AI Studio 中做实时对话、屏幕共享反馈等实验。官方未在材料中披露开源协议或具体定价，社区评论估算 Duplex 实际运行成本约 $6/小时。

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Why now」** Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026, opening WebSocket/WebRTC access through the Live Interactions API with async tool calling and Search grounding. The immediate constraint is cost: Google&\#x27;s price list puts Duplex 1 at $0.09 per minute of open session, or about $5.40/hour, which a commenter estimates at roughly $6/hour in practice and says needs to fall below $1/hour for most practical use cases. The window is therefore unclear: the infrastructure is available now, but the current pricing limits low-cost individual products until usage-based costs or caching change the economics.

**「产品机会」** 目标用户是已有语音 agent 或实时交互场景的开发者/小团队，他们需要低延迟全双工对话、工具调用和搜索 grounding，但不想自建语音管线。MVP 可以是一个垂直场景的语音 agent（如面试模拟、销售话术陪练、客服质检），通过 Live Interactions API 接入 Duplex 1 做实时对话，用异步工具调用接业务系统。收费可按订阅或按分钟计费。个人或两三人团队在 API 可用后数周内可做出原型，但规模化前必须解决成本问题：评论估算 Duplex 约 $6/小时，远高于多数个人用例可承受的 &lt;$1/小时，因此早期更适合高客单价或企业场景，而非大众消费级产品。

**「服务机会」** 有语音 agent 升级或集成需求的企业和团队会买：交付物包括把现有语音客服/IVR 迁移到 Gemini Live 1、用 Duplex 1 做实时陪练或屏幕共享反馈的定制 demo、以及 WebSocket/WebRTC 接入和工具调用集成。需求来源目前主要是开发者社区对 API 的试用讨论和 AI Studio 体验，公开材料中未见明确的招聘或采购信号，因此服务需求规模尚无法判断。

**「Money side」** Google&\#x27;s own pricing page is the only primary commercial source here; the source item itself discloses no revenue, customer counts, or paid-tier details. Third-party pricing trackers report Gemini Live Duplex 1 at $1.50 per 1M input tokens and $7.50 per 1M output tokens on Google AI Studio, with cache reads at $0.075 per 1M tokens, and describe Gemini Live 1 as a production upgrade priced the same as Gemini 4 Live but with caching that should lower effective cost. A commenter estimates Duplex at roughly $6/hour in practice and argues most practical use cases need under $1/hour, which is an opinion, not a verified figure. No independent evidence of paying customers or revenue was found.

**「风险」** 最大风险是成本结构：评论估算 Duplex 约 $6/小时，若官方定价或实际用量高于个人用例承受范围，产品难以规模化。其次是同质化：OpenAI 等厂商也在推全双工音视频模型，平台能力可能被免费功能覆盖。

**「社区讨论」** 有用户表示已在 AI Studio 试用 Gemini Live 1 并觉得效果不错；关于定价，评论认为 Live 1 与 Gemini 4 Live 价格相同但带缓存，实际成本应会下降，而 Duplex 约 $6/小时，需要降到 &lt;$1/小时才能打开多数人的实用场景。这些是社区估算和观点，非官方数据。

<details><summary>References</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Gemini Live Duplex 1 Tops Voice Index, Costs $5.40 an Hour - FourWeekMBA</li>
<li>Google’s Gemini Live Duplex 1 promises to listen while it talks · Digg</li>
<li><a href="https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing">Gemini platform pricing | Google Cloud Gemini Live API Session Cost Calculator for Voice Agents Gemini Live Duplex 1 and Gemini Live 1 Guide: Full-Duplex ... Live voice API pricing: Gemini, Grok, and Nemotron — Duplex ... Gemini Live Duplex 1 API Pricing (Dec 2026): $1.50/$7.50 per ... Interactive Pricing Calculator | Gemini Live Gemini Live API Pricing 2026: Per-Minute Costs | Cekura</a></li>
<li><a href="https://agentpedia.codes/blog/gemini-live-duplex-1-guide">Gemini Live Duplex 1 and Gemini Live 1 Guide: Full-Duplex ...</a></li>

</ul>
</details>

**Tags**: `#实时语音API`, `#多模态模型`, `#语音Agent`, `#成本敏感`, `#生态更新`

---

<a id="item-ai-opportunity-2"></a>
### [Allstate 遭 AI 工具持续攻击](https://www.allstate.com/serviceupdate) ⭐️ 5.0/10

Allstate 在其服务更新页面披露公司遭到 AI 工具几乎持续不断的攻击，并称已逆转滞纳金、恢复因运营中断而过期的保单，以减轻对客户的影响。该页面未给出攻击者身份、攻击规模、损失金额或防御方案等细节。Hacker News 上该条目获得 349 分、279 条评论，讨论集中在企业级 AI 攻击面与运行时防御。

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**「为何是现在」** 评论者 ok\_major\_9889 称其接触的小型零售商与大型企业都面临同类问题：机器人更持久、更聪明，且已能在不少场景绕过 Cloudflare 企业边缘防火墙，漏洞被发现后即被动态利用。该说法为匿名社区观点，缺乏独立可查证据；Allstate 披露本身也未说明攻击的技术路径。时间窗口无法从现有材料判断。

**「产品化角度」** 直接做企业级运行时 AI 防御产品对个人或两三人团队基本做不成：付费方是大型企业安全预算，采购需要合规资质、SOC 集成与长期支持，且要与 Cloudflare 等边缘厂商及现有 WAF/EDR 厂商竞争。较现实的切入点是面向中小企业的轻量检测工具，例如基于访问日志识别自动化流量模式、异常漏洞扫描行为的告警脚本，以订阅或一次性部署收费；但现有材料未显示这类需求已被验证，MVP 形态与定价需自行验证。

**「服务接单角度」** 评论中 ok\_major\_9889 提到其公司同时服务小型零售商与大型企业，说明存在第三方安全服务商承接此类需求，但未说明具体交付物或收费。可设想的服务包括日志审计、机器人流量排查、WAF 规则调优与应急响应，客户来源可能是受攻击的中小电商或 SaaS 团队；现有材料中没有招聘、社群提问或明确采购信号，需求规模无法判断。

**「市场信号」** 公开材料未披露 Allstate 此次事件的损失金额、防御投入或相关合同规模。评论者 ok\_major\_9889 预测 2027 年各公司都会关注运行时动态 AI 防御，并提到名为 pfw 的项目，但这是个人预测与匿名提及，不构成商业数据。

**「风险」** Cloudflare 等边缘厂商可能把机器人检测与运行时防御作为免费或内置功能覆盖，压缩独立工具的付费空间。此外，评论者 jubilanti 指出公网主机长期遭受机器人攻击并非新现象，若客户认为这是既有问题，新产品的差异化说服成本会很高。

**「社区讨论」** 评论者 cmiles8 认为大公司普遍遭遇同类攻击，Allstate 只是更透明；ok\_major\_9889 提供了绕过 Cloudflare 企业边缘、漏洞被动态发现并利用的实战观察，但均为匿名说法。jubilanti 则质疑这是否只是把长期存在的机器人攻击重新包装成 AI 话题。

**Tags**: `#AI安全`, `#企业级需求`, `#运行时防御`, `#生态信息`, `#付费方不明确`

---

<a id="item-ai-opportunity-3"></a>
### [Fly Sprites 沙箱接入 Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 5.0/10

Fly.io 于 2026 年 12 月 15 日发布 Sprites 2.0，这是其沙箱产品的升级版；同日 Simon Willison 发布视频，演示新插件 datasette-agent-sandbox-sprites，为 Datasette Agent 增加沙箱代码执行能力，用于导入任意数据和执行 SQL 无法表达的数据清洗。该插件是他计划中的通用 datasette-agent-sandbox 抽象的第一个后端。作者声明过去曾受 Fly.io 赞助，但本次视频未获报酬。公开材料未披露 Sprites 2.0 的定价、开源协议或能力边界细节。

rss · Simon Willison · Dec 15, 23:54

**「Why now」** Fly.io shipped Sprites 2.0 on the same day this post went up, and the author&\#x27;s datasette-agent-sandbox-sprites plugin is the first backend for a planned general datasette-agent-sandbox abstraction. That makes this a moment when a sandbox-execution layer for Datasette Agent is newly available rather than something that had to be built from scratch. The window is hard to size from the supplied material: the post gives no adoption, pricing, or demand data, and the author notes past Fly.io sponsorship but no compensation for this video.

**「能不能做成产品」** 目标用户是使用 Datasette Agent 或类似 SQLite 数据分析 Agent 的开发者与数据团队，他们需要让 Agent 安全执行 Python 代码来导入和清洗数据，而不是只跑 SQL。MVP 可以是一个多后端沙箱抽象层加托管服务：统一接口对接 Fly Sprites、本地容器等执行环境，提供配额、日志和审计。收费方式可以是按执行时长或调用量的订阅制，或面向自托管用户的买断式插件。个人或两三人团队在现有插件基础上做抽象层和计费封装，估计数周可出可用版本；但需求是否足以支撑付费，现有材料没有证据。

**「能不能接单或做服务」** 可能的客户是已经在用 Datasette 或自建数据分析 Agent 的小团队，交付物包括沙箱后端集成、权限与配额配置、数据导入清洗流程定制。现有材料只显示作者本人的演示和插件发布，没有招聘、社群提问或付费咨询的迹象，因此目前看不到明确的服务需求来源。

**「Market signal」** The source discloses no pricing, revenue, customer counts, or paid demand for the datasette-agent-sandbox-sprites plugin; it is a demo of a personal-interest plugin, and the author states Fly.io has sponsored past work but did not compensate this video. External context shows the sandbox layer itself is a commercial market: Fly.io markets Sprites as &quot;Linux computers for agents&quot; \(tool-2-1\), and third-party comparison pages benchmark Sprites against E2B, Modal, and exe.dev on sandbox pricing \(tool-2-2, tool-2-3\). That money sits with the sandbox infrastructure vendors, not with the Datasette plugin; no independent evidence of paying users for this plugin was found.

**「风险」** 该能力高度依赖 Fly.io Sprites 的 API 与定价，若 Sprites 涨价、变更接口或收紧沙箱权限，插件和上层产品会直接受影响；同时 Datasette Agent 生态本身规模有限，通用沙箱抽象也可能被 Agent 框架内置功能覆盖。

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/">Using Fly Sprites as a sandboxed code execution environment ...</a></li>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>
<li><a href="https://docs.fly.io/sprites/sprites-2/overview">Sprites 2 overview - Fly.io</a></li>
<li><a href="https://fly.io/sprites/">Sprites by Fly . io | Linux computers for agents</a></li>
<li><a href="https://northflank.com/blog/e2b-vs-modal-vs-fly-io-sprites">E2B vs Modal vs Fly . io Sprites for AI code execution sandboxes</a></li>
<li><a href="https://cloudpylon.com/sandboxes/compare/exedev-vs-sprites">exe.dev vs Fly . io Sprites sandbox pricing · Cloudpylon</a></li>

</ul>
</details>

**Tags**: `#AI Agent 沙箱`, `#Datasette 生态`, `#工具更新`, `#插件开发`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-4"></a>
### [谷歌发布 Gemini Decision 2 与 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 5.0/10

谷歌发布决策模型 Gemini Decision 2 和音乐模型 Lyria 4。Gemini Decision 2 主打多模态长文本批量评估：Artificial Analysis 决策指数从上一代的 66 分升至 79 分，API 端到端延迟 120–170 毫秒，单次请求可对同一份材料评估数百个问题，共享输入只计费一次，输入仍为每百万 Token 0.10 美元、输出免费。Lyria 4 支持按时间轴规划速度、配器和歌词，生成 45 秒至 5 分钟的 48 kHz 歌曲，并可用对话指令改写一段歌词、替换单件乐器、保留原唱重编伴奏，或把 15 秒哼唱扩展成完整歌曲。两者均为已发布的模型能力更新，材料未披露付费客户、收入或独立评测。

telegram · zaihuapd · Dec 16, 05:08

**「为什么是现在」** Gemini Decision 2 的“共享输入只计费一次”和 120–170 毫秒延迟，让“一份长材料跑几百个判断问题”的批量评估在成本上第一次变得可承受，这是评估/审核类小工具的直接触发点。Lyria 4 的局部编辑和哼唱扩写降低了音乐修改的返工成本，但材料没有给出价格、配额或可用地区，时间窗口无法从现有材料判断。

**「能不能做成产品」** 可以做，但只适合窄场景。目标用户是内容审核团队、招投标/合同审阅的小团队、以及需要批量打分的运营人员：他们要把一份长文档或长视频对着几十上百条规则逐条判断，人工做慢且不一致。MVP 是一个网页或 CLI：上传材料、粘贴规则清单、一次请求返回每条规则的判定与理由，按评估次数或月订阅收费（例如按调用量加价，或 29–99 美元/月）。个人开发者用 API 加简单前端约 1–2 周可出可用版本。Lyria 4 方向可做“哼唱转完整 demo”或“单轨替换”的小工具，但音乐生成类产品同质化严重，且材料未给出 API 价格，成本模型无法估算，建议先做 Decision 2 方向。

**「能不能接单」** 有间接服务需求：帮企业把现有的人工审核/评估流程接到 Gemini Decision 2 上，交付物是规则清单整理、批量评估脚本、结果看板与准确率对比报告，客户是内容平台、电商运营和法务/合规小团队。需求来源目前只能从“批量评估、共享输入计费”这类能力描述推断，材料中没有招聘、社群提问或客户询价的直接证据，因此不能确认这类需求已经存在。Lyria 4 方向的服务需求（如帮音乐人做局部重编）同样没有证据。

**「钱在哪一边」** 唯一明确的商业数据是官方定价：Gemini Decision 2 输入每百万 Token 0.10 美元、输出免费，共享输入只计费一次。材料未披露任何付费客户数、收入、融资或 Lyria 4 的 API 价格，公开材料未披露具体商业数据。

**「风险」** 谷歌随时可能把批量评估能力直接做进 Gemini 应用或 Vertex AI 的现成功能里，覆盖掉薄封装工具；0.10 美元/百万 Token 的低价也意味着同类工具很难靠价格差异化。Lyria 4 方向还要面对音乐版权与训练数据合规问题，材料未说明生成内容的商用授权范围。

**Tags**: `#模型发布`, `#API定价`, `#批量评估`, `#音乐生成`, `#生态信息`

---

<a id="item-ai-opportunity-5"></a>
### [Gemini Mac 免费开放后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 5.0/10

Google 为 Mac 和 Windows 版 Gemini 应用推出四项免费更新，其中 Mac 端 Computer Use 向免费账户开放，可在后台填写网页表单、比较运费报价或编辑照片，同时屏幕和鼠标仍可使用。Gemini 还能连接 Apple Mail、Notes、Calendar 等应用，并把笔记、CSV 或文件夹转为文档、演示文稿和网页应用。Windows 端新增 Alt+G 迷你聊天和共享窗口功能；文件夹访问在部分区域受限，Computer Use 英文版仅限美、印、日、韩。

telegram · zaihuapd · Dec 16, 05:43

**「为什么是现在」** 桌面自动化能力从付费/受限功能扩散到免费账户，意味着普通 Mac 用户第一次可以在不切换窗口的情况下让 Gemini 操作网页表单和本地应用。这降低了“桌面自动化”类小工具的用户教育成本，但时间窗口无法从现有材料判断，因为材料未披露该功能的后续定价或区域扩展计划。

**「产品机会」** 目标用户是已经在用免费 Gemini Mac 应用、但需要重复处理网页表单、运费比价或把笔记/CSV 转成文档的个人和小团队。MVP 可以是一个轻量的“任务模板包 + 提示词/操作脚本”分发工具：把常见流程（如批量填表、报价对比、CSV 转演示文稿）封装成可一键触发的 Gemini 指令或本地快捷方式，按订阅或一次性买断收费。个人开发者约 1-2 周可做出原型，但核心能力依赖 Google 的免费功能，产品本身很难形成壁垒；若要做成独立 SaaS，需要自己接入模型和浏览器自动化，成本和维护量会显著上升。

**「服务机会」** 可能的企业/团队客户是希望把重复性桌面流程（表单录入、报价比较、文档生成）交给 Gemini 的小型运营或销售团队，交付物可以是流程梳理、提示词模板、Apple 应用连接配置和员工培训。现有材料没有显示这类服务需求的具体来源（评论区、招聘或社群提问均未提供），因此只能作为待验证方向，不能当作已存在的付费市场。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、收入、付费客户数或招聘岗位信息。唯一可确认的是 Google 将部分 Computer Use 能力免费开放给 Mac 免费账户，这属于厂商侧的能力投放，不等于个人开发者可直接收费的市场信号。

**「风险」** 最大风险是 Google 继续把更多桌面自动化能力免费内置到 Gemini 应用，直接覆盖个人开发者做的模板或小工具；其次是 Computer Use 的区域限制（英文版仅限美、印、日、韩）和文件夹访问受限，会让面向全球用户的产品在可用性上不一致。

**Tags**: `#生态更新`, `#桌面自动化`, `#Computer Use`, `#Google Gemini`, `#间接机会`

---

<a id="item-ai-opportunity-6"></a>
### [Seedance 2.6 发布，API 未上线](https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA) ⭐️ 5.0/10

字节跳动旗下火山引擎在 2026 火山引擎原动力大会上发布视频生成模型 Seedance 2.6，提供旗舰版和 Flash 版两个版本，官方称其为能力覆盖最全面、表现最均衡的新一代 SOTA 视频生成模型。API 将于近期上线，具体时间、定价、调用限制均未披露。同一场活动上火山引擎还透露 Seedance 3.0 即将上线。

telegram · zaihuapd · Dec 16, 06:28

**「为什么是现在」** 现有材料只说明模型已发布、API 尚未开放，没有给出定价、配额或任何可验证的能力指标，因此无法判断此刻是否构成窗口期。更关键的是官方同时预告 Seedance 3.0 即将上线，2.6 的 API 生命周期可能很短，时间窗口无法从现有材料判断。

**「能不能做成产品」** 目前做不成可验证的产品：API 未上线，个人开发者无法接入测试，能力边界、单次生成成本、并发限制全部未知，MVP 无法设计。等 API 开放后，潜在方向是面向短视频创作者或电商素材团队做批量视频生成工具（订阅或按量计费），但前提是拿到实际定价和生成质量数据；在 Seedance 3.0 已预告的情况下，基于 2.6 做深度封装有被版本迭代冲掉的风险。

**「能不能接单」** 没有服务需求迹象。材料中没有客户询价、招聘岗位或社群提问，API 也未开放，无法交付任何基于 Seedance 2.6 的部署或集成服务。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、付费客户数、收入或调用量。官方对“SOTA”的定位属于厂商宣传，不构成独立证据。

**「风险」** Seedance 3.0 已被官方预告即将上线，2.6 的 API 可能刚开放就被新版本替代，基于它做的封装产品面临版本迁移成本。此外 API 定价未公布，按量成本可能直接决定这类工具是否还有利润空间。

**Tags**: `#视频生成`, `#模型发布`, `#API生态`, `#火山引擎`, `#间接机会`

---

<a id="item-ai-opportunity-7"></a>
### [Codex 图形界面加自定义模型](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers) ⭐️ 5.0/10

OpenAI 的 Codex 在新版中提供了官方图形界面，用于添加自定义模型提供商，相关配置说明位于 learn.chatgpt.com 的 config-advanced 文档页。来源为 Telegram 频道转发，未披露版本号、发布日期、支持的自定义模型范围或是否仅限特定套餐。该更新属于工具生态能力变化，本身不是可直接售卖的产品。

telegram · zaihuapd · Dec 16, 08:11

**「Why now」** The source only reports that the new Codex release adds an official GUI for adding custom model providers, with no date, version, or rollout details beyond the December 16, 2026 post. External write-ups from October 2026 already documented manual \`config.toml\` setup for OpenRouter, Azure, Ollama, DeepSeek, GLM, and Mistral, so the GUI mainly lowers the setup friction for a workflow that was already possible. The window for a paid product around this is unclear from the available material, since no pricing, adoption, or demand data is disclosed.

**「能否做成产品」** 直接做成独立产品不成立：这是 Codex 客户端内的配置功能，个人开发者无法在其上收费。间接机会是面向使用 Codex 的团队做配置模板、多模型切换预设或内部接入规范，但这类需求规模小、替代品是官方文档本身，MVP 更像一份配置脚本或内部工具，难以支撑订阅收费。若要做多模型接入类产品，需要先确认 Codex 自定义模型的实际能力边界（是否支持工具调用、上下文长度限制），现有材料未披露这些细节。

**「能否接单做服务」** 没有明确的服务需求迹象：来源只有一条工具更新转发，无评论区提问、招聘信息或客户询价。可能的服务形态是帮团队把内部模型或第三方模型接入 Codex 并做配置培训，但当前证据不足以判断有人愿意为此付费。

**「商业信号」** 公开材料未披露具体商业数据：来源仅说明 Codex 新增官方图形界面添加自定义模型，未给出定价、付费客户数、收入或用户规模。官方文档确认 Codex 通过配置文件中的 model\_providers 表选择模型提供方，默认 openai，并内置 ollama 与 lmstudio，也支持自定义 id（tool-2-1、tool-2-2、tool-2-3）；这属于配置能力说明，不是付费需求证据。

**「风险」** 该功能由 OpenAI 官方提供并可能随版本调整或限制可用范围，围绕它做的配置类工具和服务容易被官方功能直接覆盖。

<details><summary>References</summary>
<ul>
<li>Advanced Configuration | ChatGPT Learn</li>
<li>Codex config.toml (2026): Add Any Custom Provider in 6 Lines (OpenRouter, Azure, Ollama, DeepSeek)</li>
<li>Codex Custom Model Providers: GLM-5.3, Mistral and Ollama</li>
<li><a href="https://learn.chatgpt.com/docs/config-file/config-advanced">Advanced Configuration | ChatGPT Learn</a></li>
<li><a href="https://learn.chatgpt.com/docs/config-file/config-reference">Configuration Reference | ChatGPT Learn</a></li>
<li><a href="https://codexinsider.com/config/model-provider/">model_provider — Codex config — Codex Insider</a></li>

</ul>
</details>

**Tags**: `#AI工具更新`, `#Codex`, `#自定义模型`, `#生态信息`, `#间接机会`

---