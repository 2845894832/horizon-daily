---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 43 条内容中筛选出 5 条重要资讯。

---

**AI 变现雷达**
1. [YC 谈 AI 重构自身软件](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [DeepSeek 网页端将按量收费](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [印度占星应用下载超约会](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [OpenAI 发布 GPT-Ada](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Google Antigravity 手机版](#item-ai-opportunity-5) ⭐️ 5.0/10

---

## AI 变现雷达

<a id="item-ai-opportunity-1"></a>
### [YC 谈 AI 重构自身软件](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/) ⭐️ 5.0/10

这是 Latent Space 对 Y Combinator 合伙人 Jared Friedman 的播客访谈，主题是 coding agent 如何改变创业公司构建软件的方式，以及 YC 自己如何用 AI 重做内部工具。嘉宾口述称，YC 代码库在 2025 年底仍不足 100 万行，此后九个月增至 400 万行；YC 为创始人建了销售 CRM、法务与财务后台自动化，以及用五家 YC 公司技术拼成的 AI office hours 模拟器。这些数字和工具均为嘉宾自述，文中未给出可独立核验的收入、定价或付费方数据。

rss · Latent Space · 12月21日 19:58

**「为什么是现在」** 访谈给出的时间点是 2025 年圣诞假期 Claude Code 变好之后，YC 约十几人的软件团队产出量明显上升，合伙人重新开始写代码。嘉宾还称 YC 的 GPU 集群很快售罄、RL 环境需求被低估、后训练回归，但这些是方向性判断，没有给出可验证的采购规模或时间窗口。

**「能不能做成产品」** 访谈里被反复提到的具体品类是给 coding agent 用的终端和界面，例如 cmux（为 coding agent 重做的终端）和 Conductor（包在 Claude Code、Codex 外面的 UI），以及嘉宾称为下一代版本的 Cappy。目标用户是每天同时跑多个 agent 的开发者，麻烦在于现有终端和界面不是为 agent 设计的。MVP 可以是一个本地终端或会话管理工具，支持多 agent 并行、会话恢复和输出审阅，按订阅或一次性买断收费，个人或两三人团队数周可做出原型。但这条赛道已有 YC 系公司占位，且 Claude Code、Codex 官方界面随时可能覆盖基础功能，差异化要靠具体工作流而不是壳。

**「能不能接单做服务」** 访谈没有提到外部客户为这类工具付费的迹象，也没有招聘或社群提问作为需求来源。可间接推断的服务需求是帮小团队把 coding agent 接入现有开发流程、做内部工具自动化（类似 YC 自己做的 CRM 和法务后台），但材料里没有证据表明有人已经在买这类服务，属于推测。

**「钱在哪一边」** 嘉宾称 YC 公司现在常在三个月批次内做到 200 万美元 ARR，部分公司 4 人做到 1000 万美元 ARR，早期团队甚至按每名工程师配两名销售招聘；这些均为口述，未披露公司名、付费客户或定价。YC 自身作为买方被描述为“理想客户”，因为它能付得起钱又决策快，但同样没有具体合同金额。公开材料未披露可核验的商业数据。

**「风险」** 给 coding agent 做终端和 UI 的产品，最大风险是 Claude Code、Codex 等官方客户端直接内置多会话管理和审阅功能，把第三方壳变成可选项。另外嘉宾提到软件公司重新要关心每个新用户的推理成本，按量计费的工具类产品毛利会被模型调用价格波动直接影响。

**标签**: `#YC生态`, `#AI创业趋势`, `#coding agent`, `#后训练与推理`, `#播客访谈`

---

<a id="item-ai-opportunity-2"></a>
### [DeepSeek 网页端将按量收费](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 5.0/10

《晚点 LatePost》独家报道，DeepSeek 即将在网页和 App 端推出付费功能，采用按量计费而非订阅制，这是该公司首次向网页和 App 端普通用户收费，此前主要靠 API 向开发者收费。网页和 App 端默认免费，用户用完免费额度后可自行开启付费，收费标准参考 DeepSeek API 价格，付费用户后续还可获得其他权益。报道未披露具体价格、免费额度大小、上线时间，也未给出任何付费用户规模或收入数据。

telegram · zaihuapd · 12月21日 12:05

**「为什么是现在」** 报道只说明这是 DeepSeek 首次向 C 端普通用户收费，没有解释触发原因，也没有给出上线时间表，因此时间窗口无法从现有材料判断。可以确认的变化只有一点：DeepSeek 的定价体系正从纯 API 向消费端延伸，但延伸幅度和节奏均未公开。

**「产品机会」** 直接机会很弱：报道没有给出价格、免费额度、上线时间，也没有说明是否开放用量查询接口，个人开发者无法据此设计一个确定能卖的产品。可考虑的间接方向是围绕按量计费做用量监控与成本优化工具，目标用户是同时使用 DeepSeek 网页端和 API 的个人用户与小团队，MVP 大致是记录调用量、估算花费、在接近额度时提醒，收费方式可以是订阅或一次性买断。但这类工具依赖平台是否提供用量数据接口，目前公开材料未披露，且付费意愿未经验证，属于推测性方向，两三人小团队做原型不难，能否收到钱不确定。

**「服务机会」** 现有材料中没有出现企业或团队为 DeepSeek 按量计费寻求部署、集成、定制或培训的需求迹象，评论区也没有相关提问。若后续出现，最可能的客户是已经在用 DeepSeek API 的中小团队，交付物是成本审计与用量优化方案，但这一需求目前只是推测，没有证据支撑。

**「钱在哪一边」** 公开材料未披露具体商业数据：报道没有给出 DeepSeek 的付费价格、免费额度、付费用户数或收入，也没有提到任何第三方付费客户。唯一可确认的定价信号是收费标准将参考 DeepSeek API 价格，但 API 价格本身在本文中未列出。

**「风险」** 如果 DeepSeek 官方在网页端和 App 内直接提供用量统计与额度提醒，围绕按量计费的第三方监控工具会被免费功能覆盖。此外，报道未确认是否开放用量查询接口，若平台不开放，这类工具只能靠用户手动录入，价值会大幅缩水。

**标签**: `#AI定价`, `#DeepSeek`, `#按量计费`, `#生态信息`, `#成本优化`

---

<a id="item-ai-opportunity-3"></a>
### [印度占星应用下载超约会](https://www.freepressjournal.in/tech/astrology-apps-overtake-dating-apps-in-india-for-first-time-as-ai-fuels-growth) ⭐️ 5.0/10

Sensor Tower 数据显示，2026 年 1 至 11 月印度占星类应用下载量超过 1.9 亿次，同比增长逾 100%，首次超过下载量下降 15% 至 1.71 亿次的约会类应用。增长主要来自两款 AI 应用：去年转向 AI 的 Astro99（月活排印度占星类第 4）和 ShareChat 母公司 Mohalla Tech 今年推出的 AI 占星师 Reva（月活第 9），二者贡献了第三季度该品类一半以上的下载增量。变现仍是短板：约会应用净内购收入约 4000 万美元，占星应用仅 54.4 万美元，且该统计不含应用商店之外的付款。

telegram · zaihuapd · 12月21日 13:00

**「为什么是现在」** AI 对话能力让占星从静态内容变成可交互的“AI 占星师”，Astro99 和 Reva 两款 AI 应用在第三季度贡献了该品类一半以上的下载增量，说明用户正在从传统占星内容转向 AI 形态。但下载增长与付费收入严重脱节（54.4 万美元对 4000 万美元），这个窗口更像是获客窗口而非变现窗口，具体能持续多久无法从现有材料判断。

**「能不能做成产品」** 目标用户是印度本地占星需求人群，麻烦在于现有应用多为静态内容或通用聊天，缺少贴合本地语言、星盘体系和支付习惯的交互体验。MVP 可以是一个接入大模型、支持印地语等本地语言、按星盘生成每日/事件解读的轻量应用，收费方式可试订阅或按次解读付费。但个人或两三人团队做出来不难，难的是获客：增长依赖印度本地渠道和语言文化理解，且 Mohalla Tech 这类有分发资源的玩家已入场；更关键的是该品类内购收入仅 54.4 万美元，付费路径不清晰，做出来不等于能收到钱。

**「能不能接单做服务」** 现有材料没有显示企业或团队为占星类 AI 应用采购部署、集成或定制服务的迹象，也没有招聘、社群提问等需求来源。可考虑的只有面向中小占星内容方的 AI 化改造或本地语言适配，但这属于推测，缺乏证据支撑。

**「钱在哪一边」** Sensor Tower 数据显示，印度占星应用前 11 个月净内购收入仅 54.4 万美元，而约会应用约 4000 万美元，付费转化差距近两个数量级；该统计不含应用商店之外的付款，真实收入规模未披露。下载侧需求真实（超 1.9 亿次、同比逾 100%），但收入侧证据极弱，公开材料未披露 Astro99、Reva 各自的收入或付费用户数。

**「风险」** 最大风险是变现能力薄弱：下载量增长未能转化为内购收入，个人开发者即使做出产品也可能收不到钱。其次是同质化竞争，Mohalla Tech 等有分发资源的玩家已推出 AI 占星师，个人在获客上处于劣势。

**标签**: `#印度市场`, `#占星应用`, `#AI 应用`, `#下载量数据`, `#变现能力弱`

---

<a id="item-ai-opportunity-4"></a>
### [OpenAI 发布 GPT-Ada](https://openai.com/index/next-generation-game-development) ⭐️ 5.0/10

OpenAI 宣布通过 Voyager 计划向部分企业和研究机构提供首个模型 GPT-Ada，未公开定价、开放注册或 API 获取方式。官方宣称其在芯片设计（从规格设计 64 位乱序 RISC-V CPU 核，最高推理强度下九成设计通过验证）、多智能体协作软件工程（一名工程师两天完成超 37.5 万行代码的 JavaScript 引擎）、Unreal Engine 游戏世界生成、内核优化、机器人操控与 PCB 物理设计等方向有显著能力提升。内部安全评估中，GPT-Ada 在网络安全上达到 Critical 级别，在生物/化学和 AI 自我改进上达到 High 级别。以上均为 OpenAI 单方宣称，公开材料未披露独立评测、用户量或商业数据。

telegram · zaihuapd · 12月21日 14:13

**「为什么是现在」** GPT-Ada 目前只通过 OpenAI 的 Voyager 计划向部分企业和研究机构开放，个人开发者拿不到模型本身，因此现在能做的不是围绕它开发产品，而是等它进入更广的获取渠道。OpenAI 官方社区和公告显示 Voyager 与 GPT-Ada 是同一时间发布的新计划，公开材料未披露开放时间表、定价或申请门槛，时间窗口无法从现有材料判断。

**「能不能做成产品」** 直接围绕 GPT-Ada 做产品目前做不成：模型仅通过 Voyager 计划向部分企业和研究机构提供，个人开发者没有获取渠道，也没有 API 或定价信息，无法构建依赖它的产品。间接方向存在但证据不足：如果后续开放接口，可考虑面向游戏工作室的 3D 资产/关卡生成工具、面向芯片团队的 RTL 验证辅助工具，但这两类客户采购周期长、对正确性要求高，且当前无法验证模型在真实项目中的表现。MVP 形态与收费方式在模型不可得的前提下无法确定，公开材料也未披露任何可复制的商业路径。

**「能不能接单做服务」** 没有可验证的服务需求迹象。GPT-Ada 的获取门槛是 Voyager 计划的企业与研究机构资格，普通客户无法自行使用，因此不存在“帮客户接入 GPT-Ada”的现成订单来源；材料中也没有招聘、社群提问或评论区需求作为佐证。若未来开放访问，可能出现的服务是面向游戏工作室的 Unreal 内容生产外包或面向硬件团队的验证流程定制，但这属于推测，当前没有证据支持。

**「钱在哪一边」** 公开材料未披露 GPT-Ada 的定价、收入或付费客户数。OpenAI 仅称通过 Voyager 计划向部分企业和研究机构提供该模型，未公布名单、价格或申请门槛。外部材料中，一个 YouTube 视频提到 SemiAnalysis 验证的基准里“把 1 亿美元硬件账单降到 2800 万美元”，但这是视频转述的基准结果，不是 OpenAI 官方定价或商业数据，不能当作付费证据。

**「风险」** 最大风险是获取渠道：模型仅限 Voyager 计划的部分企业和研究机构，个人开发者无法直接使用，任何围绕它的产品与服务都建立在“未来会开放”的假设上。其次是能力宣称未经独立验证，且官方自评在网络安全上达到 Critical 级别，这类模型大概率会伴随严格的访问限制与合规审查，进一步压缩个人开发者的可用空间。

<details><summary>参考链接</summary>
<ul>
<li>Introducing OpenAI Voyager and GPT-Ada - Announcements - OpenAI Developer Community</li>
<li>OpenAI launches Voyager, bringing advanced models and capabilities to select companies</li>
<li>Introducing OpenAI Voyager | OpenAI</li>
<li><a href="https://www.youtube.com/watch?v=UD5h-d_Jdes">OpenAI Voyager: GPT - Ada Is Wild — You Just Can&#x27;t Use It - YouTube</a></li>

</ul>
</details>

**标签**: `#模型发布`, `#生态信息`, `#能力跃升`, `#间接机会`, `#未披露付费`

---

<a id="item-ai-opportunity-5"></a>
### [Google Antigravity 手机版](https://9to5google.com/2026/12/21/google-antigravity-android-iphone/) ⭐️ 5.0/10

Google 的智能体开发工具 Antigravity 已在 Android 和 iOS 上架，用户可在手机上管理智能体、接收推送通知，并查看代码改动、批准或拒绝命令；此前这些操作需通过网页版 remote 页面完成。据 9to5Google 报道，Google 上周末已向所有用户开放 Remote Agents，免费用户也能在云端创建远程项目。公开材料未披露该移动端的用户量、定价或收入数据。

telegram · zaihuapd · 12月21日 17:09

**「为什么是现在」** 上周末 Google 向所有用户开放了 Remote Agents，免费用户也能在云端创建远程项目；紧接着 Android/iOS 原生应用上架，把此前只能通过网页 remote 页面完成的智能体管理、推送通知和代码改动审批搬到了手机上。这两步叠加，让“手机上随时审批智能体改动”从少数付费用户的能力变成免费可用的默认路径，配套工具或工作流的机会窗口由此打开。但窗口能持续多久无法从现有材料判断——Google 尚未披露免费额度的边界，也未说明后续是否收费。

**「能不能做成产品」** 直接做同类产品不现实：Antigravity 是 Google 自家工具，移动端与云端 Remote Agents 免费开放，个人开发者没有算力、模型和分发渠道去正面竞争。间接机会在于围绕“手机上审批智能体改动”这一新工作流做配套：目标用户是已经在用 Antigravity 或其他云端智能体的个人开发者与小团队，麻烦点是手机端只覆盖审批与通知，缺少跨工具的统一收件箱、改动摘要、审批记录与团队通知路由。MVP 可以是一个聚合多个智能体平台审批请求的移动端或推送服务，按订阅收费；两三人小团队数周可做出原型，但需求是否真实存在，现有材料无法判断。

**「能不能接单」** 现有材料没有显示企业或团队在采购 Antigravity 相关的部署、集成或培训服务，也没有招聘、社群提问等需求信号。可设想的交付物是帮小团队把 Antigravity 的远程智能体接入内部审批流程或通知渠道，但这属于推测，目前没有证据表明有人为此付费。

**「钱在哪一边」** 公开材料未披露具体商业数据：Google 官方文档与博客只说明 Remote Agents 在 Google 托管的云端环境中运行、可从 App、CLI 或浏览器访问，并称向所有用户开放、免费用户可创建远程项目，但没有给出定价、付费客户数或收入。来源内容同样只提到免费开放，未出现任何付费方或采购信号。

**「风险」** 最大的风险是 Google 自己补齐能力：移动端审批、通知、团队协作都可能被官方直接做进 Antigravity，配套工具的生存空间会被压缩。另外，围绕单一厂商工具做配套，一旦其接口或政策调整，产品会直接失效。

<details><summary>参考链接</summary>
<ul>
<li>Google releases Antigravity app on Android and iPhone</li>
<li>Introducing Google Antigravity on Android and iOS | Google Antigravity Blog</li>
<li>Antigravity Mobile App: Android and iOS Launch (Dec 2026) | explainx.ai Blog</li>
<li><a href="https://antigravity.google/docs/remote-agents/">Remote Agents | Google Antigravity Docs</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/">I/O 2026 developer highlights: Antigravity, Gemini API, AI Studio</a></li>

</ul>
</details>

**标签**: `#AI Agent`, `#Google Antigravity`, `#移动端工具`, `#生态更新`, `#间接机会`

---