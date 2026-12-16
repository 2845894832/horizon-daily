---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 48 条内容中筛选出 7 条重要资讯。

---

**AI 变现雷达**
1. [Gemini Live 1 与 Duplex 1](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [Allstate 遭 AI 工具持续攻击](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [Fly Sprites 沙箱接入 Datasette Agent](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [谷歌发布 Gemini Decision 2 与 Lyria 4](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Gemini Mac 免费开放后台 Computer Use](#item-ai-opportunity-5) ⭐️ 5.0/10
6. [字节发布 Seedance 2.6](#item-ai-opportunity-6) ⭐️ 5.0/10
7. [Codex 图形界面加自定义模型](#item-ai-opportunity-7) ⭐️ 5.0/10

---

## AI 变现雷达

<a id="item-ai-opportunity-1"></a>
### [Gemini Live 1 与 Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 5.0/10

Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 两个实时语音/多模态模型，并开放 API。据评论引用的官方说明，Duplex 1 可通过 WebRTC 和 WebSocket 的 Live Interactions API 调用，支持异步工具调用与 Google Search grounding，可在 AI Studio 中试用；Live 1 面向生产环境语音 agent，在 AI Studio 与 Gemini API 中提供。官方定价页与完整模型对比文档被提及，但本条材料未给出具体价格数字。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「为什么是现在」** Google 于 2026 年 12 月 16 日发布 Gemini Live 1 与 Gemini Live Duplex 1，Duplex 1 支持边听边说的全双工音视频对话，并通过 WebRTC/WebSocket 的 Live Interactions API 提供异步工具调用与 Google Search grounding，生产语音 agent 可直接升级到 gemini-live-1。按 Google 价目表，Duplex 1 开放会话为每分钟 $0.09，约合 $5.40/小时，评论者估算实际运行约 $6/小时，并认为多数个人用例需要低于 $1/小时才成立。因此当前窗口更偏向低成本试用与原型验证（AI Studio 可直接试），规模化个人变现仍受成本约束，窗口长度无法从现有材料判断。

**「能不能做成产品」** 可以做，但成本是主要限制。目标用户是需要在产品里加入实时语音交互的小团队，例如客服语音 agent、口语练习、实时语音助手。MVP 形态是：用 Live Interactions API 接 WebRTC，做一个浏览器内可对话的语音 agent，工具调用走异步接口，搜索 grounding 用于回答事实性问题。收费可按订阅或按分钟转售。个人或两三人团队估计数周可做出原型。但评论估算 Duplex 1 实际运行约 $6/小时，多数个人用例需要低于 $1/小时才成立，因此规模化前必须先验证单位成本能否压下来；Live 1 因带缓存，实际成本可能低于标价，但材料未给出验证数据。

**「能不能接单做服务」** 有服务需求的迹象，但证据有限。可能买家是已有语音产品、想把现有语音 agent 升级到 Live 1 的团队，交付物是 API 集成、WebRTC/WebSocket 接入、工具调用与搜索 grounding 的定制开发。需求来源目前只看到 HN 评论区有人在 AI Studio 试用并讨论成本，没有看到招聘岗位、社群提问或明确付费意向，因此不能判断这类需求现在有多大。

**「钱在哪一边」** 官方定价方面，第三方汇总的 Gemini Live Duplex 1 价格为每百万输入 token $1.50、每百万输出 token $7.50，缓存读取 $0.075/百万 token（来源为第三方指南，非 Google 官方页面原文）。社区评论估算 Duplex 实际运行约 $6/小时，并认为多数个人用例需要低于 $1/小时才成立；这是评论者的估算，不是官方数据。公开材料未披露付费客户数、收入或具体采购方，Google 也未公布该模型的商业化数据。

**「风险」** 最直接的风险是成本：评论估算 Duplex 1 约 $6/小时，若无法通过缓存或架构优化降到多数用例可承受的水平，个人开发者做出来的产品很难定价覆盖成本。其次是同质化：评论提到 OpenAI 一周前已推出类似的全双工音视频模型，语音 agent 基础设施正在快速商品化，差异化空间会被压缩。

**「评论区实战信息」** 有评论者表示已在 AI Studio 的 Live 页面实际试用，评价为“看起来不错”，但未给出具体指标。关于成本，有评论者根据定价页判断 Live 1 与 Gemini 4 Live 同价但带缓存、实际成本应下降，并估算 Duplex 1 实际运行约 $6/小时，认为需要低于 $1/小时才能打开多数人的实用场景——这是评论者的估算与判断，不是官方数据。另有评论者指出 OpenAI 一周前已发布类似的全双工音视频能力，认为同时处理多种数据类型并非独有。

<details><summary>参考链接</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Gemini Live Duplex 1 Tops Voice Index, Costs $5.40 an Hour - FourWeekMBA</li>
<li>Google’s Gemini Live Duplex 1 promises to listen while it talks · Digg</li>
<li><a href="https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing">Gemini platform pricing | Google Cloud Gemini Live API Session Cost Calculator for Voice Agents Gemini Live Duplex 1 and Gemini Live 1 Guide: Full-Duplex ... Live voice API pricing: Gemini, Grok, and Nemotron — Duplex ... Gemini Live Duplex 1 API Pricing (Dec 2026): $1.50/$7.50 per ... Interactive Pricing Calculator | Gemini Live Gemini Live API Pricing 2026: Per-Minute Costs | Cekura</a></li>

</ul>
</details>

**标签**: `#实时语音API`, `#多模态模型`, `#语音Agent`, `#成本敏感`, `#生态更新`

---

<a id="item-ai-opportunity-2"></a>
### [Allstate 遭 AI 工具持续攻击](https://www.allstate.com/serviceupdate) ⭐️ 5.0/10

Allstate 在其服务更新页面披露公司遭到 AI 工具几乎持续不断的攻击，并称已为受影响客户逆转滞纳金、恢复过期保单。该页面未给出攻击规模、持续时间、攻击者身份或损失金额，也没有第三方独立核实。Hacker News 上该帖获得 349 分、279 条评论，讨论集中在“所有公司都在遭遇同类攻击”这一判断上。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**「为什么是现在」** 评论者 ok\_major\_9889 称其所在公司同时服务小型零售商和大型企业，观察到机器人已能在不少场景绕过 Cloudflare 企业边缘防护，漏洞被发现和利用的速度在加快；这是匿名社区说法，无独立证据。Allstate 的公开披露本身说明大型企业已开始把这类攻击当作需要对外说明的运营事件，但时间窗口无法从现有材料判断。

**「产品机会」** 直接做企业级运行时 AI 防御产品做不成：付费方是大型企业的安全预算，采购需要合规资质、SOC 类认证和长期信任，个人或两三人团队无法进入。可考虑的窄切口是面向中小站点和独立开发者的轻量防护，例如基于日志的异常流量识别、针对 AI 爬虫和撞库的规则包、Cloudflare 之外的边缘拦截脚本，MVP 形态是接入现有 CDN 或反向代理的插件加告警，按月订阅收费，两三人约一到两个月可出可用版本。但评论中“绕过 Cloudflare 企业边缘”的说法未经证实，该切口的需求强度无法从现有材料确认。

**「服务机会」** 现有材料中没有出现具体的服务采购迹象：没有招聘信息、没有客户询价、没有社群里的求助帖。评论者 ok\_major\_9889 提到其公司同时服务小零售商和大企业，说明这类安全咨询与部署服务确实存在买方，但这是单一匿名说法，无法据此判断需求规模或交付物形态。

**「钱在哪一边」** 公开材料未披露具体商业数据：Allstate 未公布攻击造成的损失金额，也没有相关安全产品的定价、合同规模或付费客户数。可确认的只有社区热度指标（349 分、279 条评论），它反映关注度，不反映付费意愿。

**「风险」** Cloudflare 等边缘厂商已把机器人管理和运行时防护做成标准功能，个人开发者的轻量防护很容易被免费或低价功能覆盖。此外，评论中关于绕过企业边缘防护的说法缺乏独立证据，若实际攻击面集中在大型企业自有基础设施，面向中小站点的产品就找不到对应需求。

**「社区讨论」** 多数评论认为 Allstate 只是比同行更坦诚，cmiles8 称所有大公司都在遭遇同样的事。jubilanti 提出质疑：公网 IP 被机器人持续扫描攻击已持续数十年，这次成为新闻只是因为贴上了 AI 标签。ok\_major\_9889 给出了具体的实战观察（机器人绕过 Cloudflare 企业边缘、漏洞被动态发现并利用），并预测 2027 年企业会普遍采购运行时动态 AI 防御，但这是个人预测而非事实。

**标签**: `#AI安全`, `#企业级需求`, `#运行时防御`, `#生态信息`, `#付费方不明确`

---

<a id="item-ai-opportunity-3"></a>
### [Fly Sprites 沙箱接入 Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 5.0/10

Fly.io 于 2026 年 12 月 15 日发布 Sprites 2.0，这是其沙箱产品的升级版；同日 Simon Willison 发布视频，演示新插件 datasette-agent-sandbox-sprites，为 Datasette Agent 增加沙箱代码执行能力，用于导入任意数据、执行 SQL 无法表达的数据清洗。该插件是他计划中的通用 datasette-agent-sandbox 抽象的第一个后端。作者声明过去曾受 Fly.io 赞助，但本次视频未获报酬。公开材料未披露 Sprites 2.0 的定价、开源协议或能力边界细节。

rss · Simon Willison · 12月15日 23:54

**「为什么是现在」** Fly.io 于 12 月 15 日发布 Sprites 2.0，作者同一天放出 datasette-agent-sandbox-sprites 插件，这是其计划中的通用 datasette-agent-sandbox 抽象的第一个后端。也就是说，Agent 沙箱执行这一层刚有可用的托管后端和现成插件，个人开发者接入的门槛此刻最低。但窗口能持续多久无法从现有材料判断：Sprites 2.0 的访问方式与限额细节在官方文档中，材料未给出价格或免费额度，也没有任何付费需求出现的迹象。

**「能不能做成产品」** 目标用户是使用 Datasette Agent 或类似 SQLite 数据分析 Agent 的开发者与数据团队，麻烦在于让 Agent 安全执行任意 Python 代码而不污染宿主环境。MVP 可以是一个通用沙箱抽象层加多个后端适配器（Fly Sprites、本地容器、其他云沙箱），按后端切换；个人开发者一两周可做出插件原型，因为依赖 Fly.io 沙箱 API 和 Datasette 插件机制，无需自建算力或资质。收费方式可考虑开源插件加托管版订阅，或按沙箱调用量计费，但公开材料没有任何付费验证，是否有人愿意为此付钱目前无法判断。

**「能不能接单做服务」** 潜在客户是需要在内部数据分析流程中安全运行 Agent 生成代码的团队，交付物可能是沙箱接入部署、Datasette 插件定制或数据清洗流程搭建。但现有材料只有作者个人演示，没有评论区、招聘或社群提问等需求迹象，无法确认这类服务需求现在存在。

**「钱在哪一边」** 公开材料未披露具体商业数据：原文只是作者对 Sprites 2.0 与 datasette-agent-sandbox-sprites 插件的演示，没有付费客户、定价或收入信息，作者也声明本次未获 Fly.io 报酬。外部材料显示 Fly.io 把 Sprites 定位为面向 Agent 的 Linux 沙箱并按沙箱计费，第三方对比文章也在比较 E2B、Modal、Sprites 的沙箱价格，说明这一层已有厂商在卖算力，但 Datasette 插件本身没有可见的付费方。

**「风险」** 该机会高度依赖 Fly.io Sprites 的 API 与定价政策，若 Sprites 涨价、限制调用或大厂在 Agent 平台内免费提供沙箱执行，插件价值会被压缩；同时 Datasette Agent 本身用户规模有限，插件生态的付费意愿未经验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/">Using Fly Sprites as a sandboxed code execution environment ...</a></li>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>
<li><a href="https://docs.fly.io/sprites/sprites-2/overview">Sprites 2 overview - Fly.io</a></li>
<li><a href="https://fly.io/sprites/">Sprites by Fly . io | Linux computers for agents</a></li>
<li><a href="https://northflank.com/blog/e2b-vs-modal-vs-fly-io-sprites">E2B vs Modal vs Fly . io Sprites for AI code execution sandboxes</a></li>
<li><a href="https://cloudpylon.com/sandboxes/compare/exedev-vs-sprites">exe.dev vs Fly . io Sprites sandbox pricing · Cloudpylon</a></li>

</ul>
</details>

**标签**: `#AI Agent 沙箱`, `#Datasette 生态`, `#工具更新`, `#插件开发`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-4"></a>
### [谷歌发布 Gemini Decision 2 与 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 5.0/10

谷歌发布决策模型 Gemini Decision 2 和音乐模型 Lyria 4。Gemini Decision 2 主打多模态长文本批量评估，在 Artificial Analysis 决策指数上从 66 分升至 79 分，API 端到端延迟 120–170 毫秒，单次请求可对同一份材料评估数百个问题，共享输入只计费一次，输入仍为每百万 Token 0.10 美元、输出免费。Lyria 4 支持按时间轴规划速度、配器和歌词，生成 45 秒至 5 分钟、48 kHz 采样率的歌曲，并可用对话指令改写歌词、替换乐器、保留原唱重编伴奏，或把 15 秒哼唱扩展成完整歌曲。两者均为已发布的模型能力更新，公开材料未披露付费客户、收入或定价之外的商业数据。

telegram · zaihuapd · 12月16日 05:08

**「为什么是现在」** Gemini Decision 2 把批量评估的输入成本压到每百万 Token 0.10 美元且共享输入只计一次，同时把延迟降到 120–170 毫秒，这让过去因成本或响应速度不划算的“一份材料问几百个问题”的评估流程变得可跑。Lyria 4 的局部编辑和哼唱扩写则把音乐生成从“整首重来”变成可迭代的编辑流程。时间窗口无法从现有材料判断，因为材料未给出竞品价格对比或客户采购信号。

**「能不能做成产品」** 可以做，但需要先找到愿意付费的具体场景。目标用户是内容审核团队、招投标/合同审阅团队、客服质检团队，以及需要批量打分的评测团队；他们的问题是同一份长材料要回答几十到几百个判断问题，人工慢、按问题逐次调用模型贵。MVP 可以是一个“上传材料 + 问题清单 → 批量输出结构化判断结果”的网页工具，底层用 Gemini Decision 2 的单请求多问题与共享输入计费，按评估份数或问题数订阅收费。个人或两三人团队估计数周可做出可用版本，但准确率是否够用需要自己用真实材料验证。Lyria 4 方向可做面向短视频/播客创作者的“哼唱成歌 + 局部改词改伴奏”编辑器，按生成次数或订阅收费，但音乐生成赛道同质化严重，且材料未说明 API 价格与商用授权条款，这两点会直接决定能否收费。

**「能不能接单做服务」** 有间接的服务需求迹象，但材料本身没有给出客户来源。可接的单是帮企业把现有审核/质检/评估流程接到 Gemini Decision 2 上：交付物包括 API 集成、问题清单设计与提示词调优、批量评估脚本、成本与延迟压测报告。这类需求通常来自已有内容审核或客服质检系统的团队，但现有材料未提供招聘、社群提问或评论区线索，无法确认需求规模。Lyria 4 方向的服务需求（如帮品牌做定制配乐）在材料中没有任何证据。

**「钱在哪一边」** 公开材料只披露了 Gemini Decision 2 的 API 定价：每百万输入 Token 0.10 美元、输出免费，以及 Artificial Analysis 决策指数 66→79 的分数变化；这些是厂商与第三方评测数据，不是付费证据。Lyria 4 的价格、商用授权和付费客户均未披露。材料中没有收入、融资、客户数或招聘岗位信息，因此无法判断钱在哪一边。

**「风险」** 评估类工具的核心风险是准确率：79 分的决策指数是通用基准，落到具体审核或合同场景是否够用需要自测，误判成本由客户承担。Lyria 4 方向的风险是音乐生成赛道拥挤、平台自带生成功能可能免费覆盖，且材料未说明商用授权，直接影响能否向客户收费。

**标签**: `#模型发布`, `#API定价`, `#批量评估`, `#音乐生成`, `#生态信息`

---

<a id="item-ai-opportunity-5"></a>
### [Gemini Mac 免费开放后台 Computer Use](https://the-decoder.com/google-opens-background-computer-use-to-free-gemini-mac-users/) ⭐️ 5.0/10

Google 为 Mac 和 Windows 版 Gemini 应用推出四项免费更新，其中 Mac 端 Computer Use 向免费账户开放，可在后台填写网页表单、比较运费报价或编辑照片，同时屏幕和鼠标仍可正常使用。Gemini 还能连接 Apple Mail、Notes、Calendar 等应用，并把笔记、CSV 或文件夹转为文档、演示文稿和网页应用。Windows 端新增 Alt+G 迷你聊天和共享窗口功能；文件夹访问在部分区域受限，Computer Use 英文版仅限美国、印度、日本、韩国。

telegram · zaihuapd · 12月16日 05:43

**「为什么是现在」** 桌面自动化能力从付费/内测扩散到免费账户，意味着普通 Mac 用户第一次可以零成本让 AI 在后台操作网页表单和本地应用。但材料未披露该能力此前是否收费、免费开放的持续时长，时间窗口无法从现有材料判断。

**「产品机会」** 直接做产品不成立：核心能力由 Google 免费提供，个人开发者无法在 Gemini 之上收费。间接机会是围绕“后台填表、比价、文档生成”做垂直工作流模板或本地集成脚本，目标用户是频繁处理报价单、表单、笔记转文档的小团队或个人。MVP 可以是一套针对特定场景（如物流运费比价、报价单生成）的提示词+操作流程包，或一个把 Gemini 输出接到本地表格/文档的轻量脚本，收费方式为一次性买断或订阅。两三人小团队约 1-2 周可做出原型，但分发依赖用户主动安装，且能力边界受 Google 更新影响。

**「服务机会」** 可能有小规模服务需求：帮中小企业或个体户配置 Gemini 桌面端连接 Apple Mail/Notes/Calendar、搭建“笔记/CSV 转文档”的固定流程，交付物是部署配置和操作培训。但材料中没有出现招聘、社群提问或客户询价等需求迹象，这类需求目前只能推测，不能当作已验证的市场。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、收入、付费客户数或分成政策。唯一可确认的商业事实是 Google 将这项能力免费开放，即 Google 侧不直接向这部分用户收费，个人开发者的收费空间只能来自附加服务或垂直封装。

**「风险」** 最大风险是 Google 继续把更多场景做成免费内置功能，压缩第三方封装空间；其次是 Computer Use 的区域限制（英文版仅限美印日韩）和文件夹访问的区域限制，会让面向全球用户的产品出现可用性不一致。

**标签**: `#生态更新`, `#桌面自动化`, `#Computer Use`, `#Google Gemini`, `#间接机会`

---

<a id="item-ai-opportunity-6"></a>
### [字节发布 Seedance 2.6](https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA) ⭐️ 5.0/10

字节跳动旗下火山引擎在 2026 火山引擎原动力大会上发布视频生成模型 Seedance 2.6，提供旗舰版和 Flash 版两个版本，官方称其为“能力覆盖最全面、表现最均衡”的新一代 SOTA 视频生成模型。API 将于近期上线，目前尚未开放接入；火山引擎同时透露 Seedance 3.0 即将上线。公开材料未披露定价、开源协议、能力边界的具体参数或任何商业数据。

telegram · zaihuapd · 12月16日 06:28

**「为什么是现在」** 现有材料只说明模型已发布、API 尚未上线，没有给出成本、定价或客户采购方面的变化，因此时间窗口无法从现有材料判断。更关键的是，个人开发者此刻还无法接入验证，真正的评估起点是 API 上线之后。

**「能不能做成产品」** 现阶段做不成可验证的产品：API 未上线，定价未知，旗舰版与 Flash 版的能力差异和单条视频成本都无从测算，MVP 无法设计。等 API 上线后，可能的方向是面向中小商家或内容团队的批量短视频生成工具（按量或订阅收费），但这条路径高度依赖火山引擎的定价与配额政策，且要面对同类视频生成模型的同质化竞争。个人或两三人团队能否做出来，取决于上线后的价格与限流条件，目前无法判断。

**「能不能接单做服务」** 没有服务需求迹象。材料中没有出现客户咨询、招聘岗位或社群提问，API 也未开放，无法交付部署或集成类服务。若后续有企业想接入火山引擎视频生成能力，可能产生集成与调优需求，但这属于推测，当前无证据支持。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、付费客户数、收入或融资信息，官方“SOTA”定位属于厂商宣传，不构成商业证据。唯一可确认的商业信号是火山引擎将提供旗舰版与 Flash 版两档 API，暗示存在按能力分层的定价意图，但具体价格未知。

**「风险」** Seedance 3.0 已宣布即将上线，2.6 的窗口期可能很短，基于 2.6 做的产品面临版本快速迭代带来的迁移成本。此外 API 定价与配额政策未公布，若按量价格偏高或限流严格，个人开发者的成本结构会直接失效。

**标签**: `#视频生成`, `#模型发布`, `#API生态`, `#火山引擎`, `#间接机会`

---

<a id="item-ai-opportunity-7"></a>
### [Codex 图形界面加自定义模型](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers) ⭐️ 5.0/10

OpenAI 的 Codex 在新版中提供了官方图形界面，用于添加自定义模型，相关说明位于其配置文档的“自定义模型提供方”章节。该功能属于工具生态更新，来源为 Telegram 频道转发，未披露版本号、发布时间、支持范围或是否面向全部用户。

telegram · zaihuapd · 12月16日 08:11

**「为什么是现在」** 此前接入自定义模型需要手改 ~/.codex/config.toml 里的 model\_provider 和 \[model\_providers.\*\] 配置块，10 月已有第三方教程专门讲这套写法；现在官方把同一能力搬进图形界面，配置门槛下降，做多模型接入、代理配置类工具的人可以少写一层引导。但这条更新本身没有披露任何付费方、价格或用户规模，时间窗口无法从现有材料判断。

**「产品机会」** 目标用户是需要在 Codex 中接入自建或第三方模型的中小团队与个人开发者，他们此前的麻烦是手改配置文件、容易写错字段。MVP 可以是一个配置生成与校验工具：输入模型提供方、地址、密钥和模型名，输出可直接粘贴的 Codex 配置片段，并做连通性测试。收费方式可考虑一次性买断或低价订阅。个人开发者约一到两周可做出初版。但该功能本身由官方提供，工具价值取决于配置格式的复杂度和变更频率，目前材料不足以判断需求规模。

**「服务机会」** 可能的需求方是已在使用 Codex 且需要接入内部模型网关的企业团队，交付物为配置部署、接入调试和内部培训。现有材料中没有出现招聘、社群提问或评论区求助等需求迹象，因此无法确认这类服务需求是否真实存在。

**「钱在哪一边」** 公开材料未披露具体商业数据：来源内容只有一句功能描述，没有定价、付费客户数、收入或融资信息，也没有独立证据表明有人为“自定义模型接入”付费。可查到的官方文档只说明 Codex 支持通过配置文件的 model\_providers 表指定自定义模型提供方（含内置 ollama、lmstudio），属于免费配置能力，本身不产生收入。

**「风险」** 官方图形界面本身会覆盖大部分手动配置需求，配置生成类工具的生存空间可能被压缩；同时该功能的具体支持范围和后续变更未披露，围绕它做的工具可能随官方更新失效。

<details><summary>参考链接</summary>
<ul>
<li>Advanced Configuration | ChatGPT Learn</li>
<li>Codex config.toml (2026): Add Any Custom Provider in 6 Lines (OpenRouter, Azure, Ollama, DeepSeek)</li>
<li>Codex Custom Model Providers: GLM-5.3, Mistral and Ollama</li>
<li><a href="https://learn.chatgpt.com/docs/config-file/config-advanced">Advanced Configuration | ChatGPT Learn</a></li>
<li><a href="https://codexinsider.com/config/model-provider/">model_provider — Codex config — Codex Insider</a></li>

</ul>
</details>

**标签**: `#AI工具更新`, `#Codex`, `#自定义模型`, `#生态信息`, `#间接机会`

---