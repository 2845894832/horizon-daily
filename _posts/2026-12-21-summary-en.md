---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 43 items, 5 important content pieces were selected

---

**AI Opportunity Radar**
1. [YC 谈 AI 重构自身软件](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [DeepSeek 网页端将按量收费](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [印度占星应用下载超约会](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [GPT-Ada 发布：能力跃升但无获取渠道](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Google Antigravity 手机版](#item-ai-opportunity-5) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [YC 谈 AI 重构自身软件](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/) ⭐️ 5.0/10

这是 Latent Space 对 Y Combinator 合伙人 Jared Friedman 的播客访谈，主题是 coding agent 如何改变 YC 自身和其投资公司的软件开发方式。Jared 称 YC 代码库在 2025 年底仍不足 100 万行，之后九个月增至 400 万行，并提到 YC 为创始人内部构建了销售 CRM、法务与财务后台自动化，以及一个由五家 YC 公司技术拼成的 AI office hours 模拟器。这些数字和工具均为嘉宾口述，访谈未披露具体付费方、定价或可独立核验的收入数据。

rss · Latent Space · Dec 21, 19:58

**「为什么是现在」** 访谈给出的时间点是 2025 年底圣诞假期后 Claude Code 变得好用，YC 约十几人的软件团队在 2026 年 1 月后产出明显增加；Jared 还称 YC 的 GPU 集群很快售罄，并认为强化学习环境的需求被低估、后训练正在回归。这些是嘉宾对自身观察的陈述，不是独立验证的市场数据，窗口长度无法从现有材料判断。

**「能不能做成产品」** 访谈里被点名的可做方向是给 coding agent 用的工具层：Conductor 是包裹 Claude Code 和 Codex 的界面，cmux 是专为 coding agent 做的终端，Cappy 被描述为同类的新一代产品。目标用户是每天用 coding agent 写代码的开发者和小团队，麻烦在于现有终端和界面不是为 agent 设计的。MVP 可以是一个终端或会话管理工具，支持多 agent 并行、会话恢复和 diff 审阅；收费可用订阅或一次性买断。个人或两三人团队做出可用版本的时间无法从材料判断，但这类工具已有多个 YC 公司同时在做，同质化是主要问题。

**「能不能接单或做服务」** 访谈没有给出外部客户为这类服务付费的证据。可间接推断的需求来自 YC 自身：每批约 250 家公司需要注册、发创始人股、开银行账户和签投资文件，YC 用内部工具自动化了这部分后台；Jared 还提到 YC 在自建开源 harness、做后训练和自建推理。对个人开发者而言，更现实的服务形态是帮小团队把 coding agent 接入现有代码库、搭建内部自动化后台或做后训练/推理部署，但材料中没有招聘、社群提问或客户询价等需求来源，付费意愿需要自行验证。

**「钱在哪一边」** 访谈中的商业数字全部来自 Jared 口述：YC 公司现在常在三个月批次内做到 200 万美元 ARR，部分公司 4 人做到 1000 万美元 ARR，早期团队出现每招一名工程师配两名销售的情况。这些没有披露具体公司、付费方或定价，属于嘉宾宣称而非独立证据。可核验的只有 YC 自身作为买方：它称自己是批次内公司的理想早期客户，并实际使用了 Conductor、cmux、LemonSlice、Wafer、Deepgram 等 YC 公司的产品。

**「风险」** 给 coding agent 做终端和界面的方向已有 Conductor、cmux、Cappy 等多个 YC 公司在做，且 Claude Code、Codex 等底层工具可能自己补齐界面和终端能力，个人开发者的差异化空间会被压缩。后训练和自建推理方向依赖 GPU 与模型能力，个人团队难以独立承担。

**Tags**: `#YC生态`, `#AI创业趋势`, `#coding agent`, `#后训练与推理`, `#播客访谈`

---

<a id="item-ai-opportunity-2"></a>
### [DeepSeek 网页端将按量收费](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 5.0/10

据《晚点 LatePost》独家报道，DeepSeek 即将在网页和 App 端推出付费功能，采用按量计费而非订阅制，这是该公司首次向网页和 App 端普通用户收费，此前主要靠 API 向开发者收费。报道称网页和 App 端默认免费，用户用完免费额度后可自行开启付费，收费标准参考 DeepSeek API 价格，付费用户后续还可获得其他权益。报道未披露具体价格、免费额度大小、上线时间，也未给出任何付费用户规模或收入数据。

telegram · zaihuapd · Dec 21, 12:05

**「为什么是现在」** 报道只说明“即将”推出，没有给出时间表，也没有解释为何此时从 API 收费延伸到 C 端；从现有材料无法判断这一窗口有多长，也无法确认免费额度会收紧到什么程度。

**「能不能做成产品」** 直接机会有限：报道没有公布价格和额度，围绕“按量计费”做用量监控、成本优化、多模型比价这类工具，付费方和获客路径都未验证，属于间接机会。若要做，目标用户是同时用 DeepSeek 网页/App 和 API 的个人开发者与小团队，麻烦是不知道一次对话或一个任务花掉多少额度、何时该切到更便宜的模型；MVP 可以是一个浏览器插件或轻量脚本，记录用量、按 API 价格估算花费、在接近额度时提醒，收费方式为一次性买断或低价订阅。个人开发者一两周可做出原型，但前提是 DeepSeek 提供可读取的用量数据或账单接口，这一点报道未提及，若没有接口则只能靠用户手动录入，价值会大打折扣。

**「能不能接单做服务」** 现有材料没有显示任何服务需求迹象：没有评论区提问、招聘信息或社群讨论表明有人愿意为 DeepSeek 用量管理付费。若后续出现企业或团队客户需要把 DeepSeek 用量纳入内部成本核算，可能的交付物是账单对账脚本或成本看板，但目前这只是推测，没有证据支持。

**「钱在哪一边」** 公开材料未披露具体商业数据：报道没有给出定价数字、免费额度、付费用户数或收入，只说明收费标准将参考 DeepSeek API 价格，且付费用户后续可获得其他权益。这是媒体独家报道，不是 DeepSeek 官方公告，具体条款仍可能变化。

**「风险」** 如果 DeepSeek 自己在网页和 App 内提供用量明细和额度提醒，第三方用量监控工具会被直接覆盖；此外报道未确认是否开放用量数据接口，缺少接口时这类工具只能靠手动录入，难以形成付费理由。

**Tags**: `#AI定价`, `#DeepSeek`, `#按量计费`, `#生态信息`, `#成本优化`

---

<a id="item-ai-opportunity-3"></a>
### [印度占星应用下载超约会](https://www.freepressjournal.in/tech/astrology-apps-overtake-dating-apps-in-india-for-first-time-as-ai-fuels-growth) ⭐️ 5.0/10

Sensor Tower 数据显示，2026 年 1 至 11 月印度占星应用下载量超过 1.9 亿次，同比增长逾 100%，首次超过下载量下降 15% 至 1.71 亿次的约会应用。增长主要来自两款 AI 新应用：去年转向 AI 的 Astro99（月活排印度占星类第 4）和 ShareChat 母公司 Mohalla Tech 今年推出的 AI 占星师 Reva（月活第 9），二者贡献了第三季度该品类一半以上的下载增量。变现仍是短板：约会应用净内购收入约 4000 万美元，占星应用仅 54.4 万美元，且统计不含应用商店之外的付款。

telegram · zaihuapd · Dec 21, 13:00

**「为什么是现在」** AI 对话式占星把原本依赖人工占星师的服务变成可规模化的应用，Astro99 和 Reva 两款 AI 应用在第三季度贡献了该品类一半以上的下载增量，说明这一形态正在被印度用户接受。但材料没有给出这一窗口能持续多久的证据，时间窗口无法从现有材料判断。

**「能不能做成产品」** 需求侧有信号，但付费路径不清晰。目标用户是印度本地占星用户，麻烦在于找占星师贵且慢，AI 对话可以即时给出解读。MVP 大致是印地语等本地语言的 AI 占星对话应用，按次或订阅收费。但下载量 1.9 亿次对应的净内购收入只有 54.4 万美元，说明单用户付费极低；获客依赖印度本地渠道和语言文化理解，头部已有 ShareChat 母公司这类资源方入场。个人或两三人团队技术上能做出来，但能否收回获客成本没有证据支持，不建议作为首选方向。

**「能不能接单或做服务」** 材料中没有出现企业采购、招聘或社群提问等需求迹象，无法判断是否存在可接的服务单。若要做，可能的客户是印度本地占星内容方或中小应用团队，交付物是 AI 占星对话功能的集成或本地语言适配，但这属于推测，没有证据支撑。

**「钱在哪一边」** Sensor Tower 数据（经媒体报道）显示，印度占星应用前 11 个月净内购收入仅 54.4 万美元，而约会应用约 4000 万美元，差距接近两个数量级；该统计不含应用商店之外的付款，真实收入规模未披露。公开材料未披露 Astro99、Reva 各自的收入、定价或付费用户数。

**「风险」** 最大的风险是变现：下载量增长逾 100% 而内购收入只有 54.4 万美元，说明用户规模未必转化为收入，且商店外付款未被统计，真实付费情况不明。其次是同质化，AI 占星对话门槛低，Mohalla Tech 这类有分发资源的玩家已经入场。

**Tags**: `#印度市场`, `#占星应用`, `#AI 应用`, `#下载量数据`, `#变现能力弱`

---

<a id="item-ai-opportunity-4"></a>
### [GPT-Ada 发布：能力跃升但无获取渠道](https://openai.com/index/next-generation-game-development) ⭐️ 5.0/10

OpenAI 宣布通过 Voyager 计划向部分企业和研究机构提供首个模型 GPT-Ada，未公布公开定价、API 或开放获取方式。官方宣称其在芯片设计（从书面规格设计 64 位乱序 RISC-V CPU 核，最高推理强度下九成设计通过验证）、多智能体协作软件工程（一名工程师两天完成超 37.5 万行 JavaScript 引擎）、Unreal Engine 游戏世界生成、内核优化、机器人操控与 PCB 物理设计等方向有显著能力提升。内部安全评估中，网络安全达到 Critical 级别，生物/化学与 AI 自我改进达到 High 级别。以上均为 OpenAI 单方宣称，公开材料未披露独立评测、用户量或商业数据。

telegram · zaihuapd · Dec 21, 14:13

**「Why Now」** GPT-Ada is not generally available: OpenAI says it is the first model offered through Voyager, a program giving access only to select companies and researchers, so there is no public API, pricing, or self-serve path for an individual developer today. The timing signal is that OpenAI is now pushing frontier capability into restricted enterprise/research access rather than a public release, which may create indirect demand for people who can help selected organizations evaluate or integrate it, but the source gives no evidence of a paid market or a window length. The time window cannot be judged from the available material.

**「能否做成产品」** 直接做产品不成立：GPT-Ada 仅通过 Voyager 计划向部分企业和研究机构提供，个人开发者没有获取渠道，无法围绕它构建可交付的产品。间接路径存在但证据不足——例如面向游戏工作室的 Unreal 资产到可玩场景的自动化工具、面向硬件团队的 RISC-V/PCB 设计辅助流程，但这些方向目前只有 OpenAI 的能力宣称，没有可调用的接口、价格或配额信息，无法判断成本与可行性。若未来开放 API，个人或两三人团队可考虑做垂直工作流封装（如游戏关卡生成、芯片验证脚本生成），但当前时间窗口无法从现有材料判断。

**「能否接单做服务」** 没有可验证的服务需求迹象。材料中未出现招聘、社群提问、评论区求助或客户采购信息；Voyager 计划面向企业和研究机构，但未披露参与方名单或他们需要的外部服务。在模型未开放获取前，围绕 GPT-Ada 本身接单（部署、集成、定制、培训）缺乏交付基础。

**「商业信号」** 公开材料未披露 GPT-Ada 的定价、收入或付费客户数；OpenAI 仅表示通过 Voyager 计划向部分企业和研究机构提供该模型，未公布名额、费用或申请条件。第三方视频称其在 SemiAnalysis 验证的基准中把一项 1 亿美元硬件账单降到 2800 万美元（tool-2-2），但这是视频转述，OpenAI 官方页面未给出该数字，不能当作已确认的商业数据。对个人开发者而言，目前没有可购买的 API 或分成渠道，钱在 OpenAI 与其少数合作方一侧，不在可复制的第三方市场。

**「风险」** 该机会的主要风险是获取渠道缺失：模型仅限 Voyager 计划内部分机构，个人开发者无法直接使用，任何围绕它的产品与服务都依赖 OpenAI 后续是否开放 API 及定价。此外，官方宣称的芯片设计、软件工程等能力未经独立验证，若实际能力或可用性低于宣称，基于此设计的工具会失去价值。

<details><summary>References</summary>
<ul>
<li>Introducing OpenAI Voyager and GPT-Ada - Announcements - OpenAI Developer Community</li>
<li>OpenAI launches Voyager, bringing advanced models and capabilities to select companies</li>
<li>Introducing OpenAI Voyager | OpenAI</li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://www.youtube.com/watch?v=UD5h-d_Jdes">OpenAI Voyager: GPT - Ada Is Wild — You Just Can&#x27;t Use It - YouTube</a></li>

</ul>
</details>

**Tags**: `#模型发布`, `#生态信息`, `#能力跃升`, `#间接机会`, `#未披露付费`

---

<a id="item-ai-opportunity-5"></a>
### [Google Antigravity 手机版](https://9to5google.com/2026/12/21/google-antigravity-android-iphone/) ⭐️ 5.0/10

Google Antigravity 已在 Android 和 iOS 上架，用户可在手机上管理智能体、接收推送通知，并查看代码改动、批准或拒绝命令；此前这些操作需通过网页版 remote 页面完成。上周末 Google 已向所有用户开放 Remote Agents，免费用户可在云端创建远程项目。公开材料未披露该移动端的定价、用户规模或收入数据。

telegram · zaihuapd · Dec 21, 17:09

**「Why now」** The trigger is a two-step change: Google opened Remote Agents to all users, including the free tier, over the weekend, and then shipped native Android/iOS apps on December 21, 2026, replacing the earlier web-based remote page. That combination means free-tier users can now create cloud projects and approve or reject agent commands from a phone, which is the first point where a mobile approval workflow exists without a paid plan. The window is unclear: the free-tier Remote Agents access is a Google policy that could be narrowed or gated later, and no pricing or usage data was disclosed, so how long this free surface stays open cannot be judged from the available material.

**「能不能做成产品」** 直接复刻 Antigravity 手机端做不成：它依赖 Google 的云端智能体运行时和账号体系，个人开发者拿不到同等算力与分发入口。可考虑的间接方向是围绕“手机端审批与通知”做配套工具，例如把 Antigravity 的远程任务状态、待审批命令转发到 Slack/飞书/企业微信并支持一键批准，目标用户是已经在用 Remote Agents 的团队；MVP 是一个 webhook 转发加审批回调的小服务，按团队月订阅收费，个人一到两周可做出原型。但该方向成立的前提是 Antigravity 提供可用的通知或 API 出口，公开材料未说明这一点，需先验证。

**「能不能接单」** 现有材料没有显示企业或团队在采购 Antigravity 移动端的部署、集成或培训服务，也没有招聘、社群提问等需求信号。若后续出现“把远程智能体接入公司审批流/通知渠道”的咨询，可做一次性集成交付，但目前没有证据支持把它当作现成接单方向。

**「商业信号」** 公开材料未披露具体商业数据：来源内容只说明 Antigravity 手机版已上架、Remote Agents 向所有用户免费开放，没有给出定价、付费客户数、收入或用户规模。Google 官方文档确认 Remote Agents 运行在 Google 管理的隔离云环境中，可从 App、CLI 或浏览器访问（tool-2-1），但同样未提及收费方案。目前能确认的只有“免费开放”这一事实，钱在哪一边无法从现有材料判断。

**「风险」** Remote Agents 目前对免费用户开放，Google 随时可能调整免费额度、接口或移动端功能范围，依赖其通知/审批出口的配套工具会随之失效；同时 Google 自己补齐通知与审批体验的成本很低，第三方薄封装容易被覆盖。

<details><summary>References</summary>
<ul>
<li>Google releases Antigravity app on Android and iPhone</li>
<li>Introducing Google Antigravity on Android and iOS | Google Antigravity Blog</li>
<li>Antigravity Mobile App: Android and iOS Launch (Dec 2026) | explainx.ai Blog</li>
<li><a href="https://antigravity.google/docs/remote-agents/">Remote Agents | Google Antigravity Docs</a></li>

</ul>
</details>

**Tags**: `#AI Agent`, `#Google Antigravity`, `#移动端工具`, `#生态更新`, `#间接机会`

---