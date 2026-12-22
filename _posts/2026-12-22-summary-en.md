---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 49 items, 6 important content pieces were selected

---

**AI Opportunity Radar**
1. [自训练决策模型 vs 通用 API](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [Claude Code 用户外迁讨论](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [Claude Opus 5.6 与 Sonnet 5.6 发布](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [Paraph：自托管 Markdown 协作](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [Kimi K3.2 Flash 低价长上下文](#item-ai-opportunity-5) ⭐️ 5.0/10
6. [小红书众筹功能征集项目](#item-ai-opportunity-6) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [自训练决策模型 vs 通用 API](https://www.gradiated.com/library/train-your-own-decision-model/) ⭐️ 5.0/10

这是一篇技术讨论文章，作者 joshsny 主张自训练分类器（决策模型）在效果上可以优于通用决策模型 API，前提是有足够多且干净的高质量标注数据。文章没有披露付费方、定价、用户量或任何可验证的商业数据，也没有给出开源协议或版本信息；从现有材料看，它更接近一篇经验分享，而不是一个已发布的产品。

hackernews · joshsny · Dec 22, 16:53 · [Discussion](https://news.ycombinator.com/item?id=51009503)

**「Why now」** The timing argument rests on one external data point: OpenRouter reported that decision-model requests reached 21% of all requests in the week of 26 October, and a separate OpenRouter summary puts agent-like API keys at 21% of requests in November 2026. That suggests decision-model APIs are now a meaningful share of real traffic, which is the condition under which a &quot;train your own instead&quot; pitch becomes relevant. The article itself gives no dates, pricing, or adoption figures, so the window length cannot be judged from the source material.

**「能不能做成产品」** 可以做成一个面向中小团队的数据标注与分类器微调工具：目标用户是已经在用决策模型 API、但发现生产效果不稳定的团队，他们真正的麻烦是缺少高质量标注数据和一套可复现的评估流程。MVP 可以是一个“上传样本—标注—微调 BERT/TF-IDF—与 API 基线对比”的轻量流水线，收费方式可以是按项目买断或按月订阅。个人或两三人团队做出可用版本的时间无法从现有材料判断，但核心工作量在标注工具和评估，而不在模型本身。

**「能不能接单」** 有服务需求的迹象：评论区有人正在自建基于 NLI 的替代模型，也有人讨论用 Jev、Haiku、Gemma、Qwen、微调 BERT 和 TF-IDF/LR 做对比测试，说明存在“帮我把决策模型 API 换成自训练分类器”的定制需求。交付物可以是数据标注规范、微调脚本、与现有 API 的对比评估报告，客户可能是已有生产流量的中小团队。需求来源目前只看到技术社区讨论，没有看到招聘或付费采购的公开证据。

**「Market Signal」** The only concrete pricing found is TypeSafe AI&\#x27;s Jev 1.14, listed at $0.042 per million input tokens with output free \(tool-2-1\); a third-party price list also references a HeyGen Decision 1 API \(tool-2-3\). A commenter claims decision-model requests now make up 21% of all OpenRouter requests, but this is an unverified comment, not an official figure. The source article and comments disclose no revenue, paying-customer counts, or pricing for self-trained classifiers, so the commercial side of the article&\#x27;s own recommendation is not evidenced.

**「风险」** 最大的风险是通用决策模型 API 持续降价或效果提升，直接覆盖掉自训练分类器的性价比优势；其次是标注数据获取成本被低估，评论区已指出数据不足或噪声大时微调效果并不好。

**「评论区实战信息」** 有评论者报告自己实测了 Jev、Haiku、Luna Decision 等 API 以及本地 Gemma、D3、Qwen 和微调 BERT、TF-IDF/LR，结论是数据充足且干净时微调最好，否则优势不明显；作者本人也表示在生产中使用 Jev 效果不佳才转向自训练。另有评论引用“决策模型请求已占 OpenRouter 全部请求的 21%”这一说法，但该数字在材料中未给出出处，应视为未经独立验证的转述。

<details><summary>References</summary>
<ul>
<li><a href="https://modelsystem.one/news/openrouter-october-decision-models-share/">OpenRouter October recap: decision models hit 21 %</a></li>
<li><a href="https://www.digitalapplied.com/blog/openrouter-ai-agent-usage-statistics">OpenRouter AI Agent Usage Statistics: 12 Months, 4 Measures</a></li>
<li><a href="https://pydantic.dev/models/list/jev-1.14/">Jev 1.14 pricing , benchmarks and API · Pydantic AI Model Registry</a></li>
<li><a href="https://aimlapi.com/models/heygen-decision-1">HeyGen Decision 1 API : Pricing and Benchmarks</a></li>

</ul>
</details>

**Tags**: `#决策模型`, `#分类器微调`, `#LLM API 替代`, `#标注数据`, `#生态信息`

---

<a id="item-ai-opportunity-2"></a>
### [Claude Code 用户外迁讨论](https://news.ycombinator.com/item?id=51002896) ⭐️ 5.0/10

这是一条 Hacker News 上的 Ask HN 提问帖（1102 分、457 条评论），发帖人表示自己付费使用 Anthropic Max 订阅一年，因近期 guardrails 变化不再信任模型写安全代码，询问其他开发者把 agentic coding 迁到了哪里、按订阅还是按 token 付费、用什么 harness。帖子本身没有发布任何产品、价格或收入数据，只是开发者迁移意愿的讨论。

hackernews · fnoef · Dec 22, 07:21

**「为什么是现在」** 触发点是发帖人所说的 Anthropic guardrails 收紧，让部分付费用户开始评估替代方案；评论区同时出现开源权重模型（Kimi、GLM、DeepSeek、Qwen）和自建 harness 的具体做法。但材料没有给出 guardrails 变化的具体时间、范围或官方说明，窗口长度无法从现有材料判断。

**「产品机会」** 目标用户是已经付费使用 Claude Code 或类似 agent、但对厂商 guardrails 或数据流向不满的个人开发者和中小团队。可做的 MVP 是一个轻量 harness 或迁移工具包：统一接入 OpenRouter 上的开源权重模型，保留本地历史与审批策略，并提供从 Claude Code 配置迁移的脚本。评论区有人称 harness 约 50 行即可写出、69 行 bash 就能做通用 agent，说明技术门槛低，个人或两三人团队数周内可做出原型。收费方式可考虑一次性买断或低价订阅，但付费意愿在材料中完全没有验证。

**「服务机会」** 有间接需求迹象：一位评论者称自己转向全开源权重模型、自建 harness，并为此成立了一家面向企业的本地私有 AI 咨询公司。可交付的是本地/私有部署、模型选型、harness 集成与团队培训，客户可能是对数据合规敏感的企业团队。但材料只显示这一条自述，没有客户名单、报价或需求来源，无法判断这类服务现在是否有稳定买家。

**「钱在哪一边」** 公开材料未披露具体商业数据：帖子没有价格、收入、付费客户数或融资信息。唯一可确认的付费事实是发帖人此前为 Anthropic Max 订阅付费，以及一位评论者提到按 token 用 Snowflake credits 付费；这些是个人支出，不是市场规模证据。

**「风险」** 如果 Anthropic 或其他厂商放宽 guardrails 或推出更便宜的替代方案，迁移需求可能迅速消失；自建 harness 门槛低（评论区称几十行代码即可），同质化竞争会很激烈。

**「评论区实战信息」** 多位评论者分享了具体组合：有人用 OpenRouter 接 Kimi K3、GLM-5.3-Flash、DeepSeek-V4.x-Flash 和本地 Qwen4-35B-A3B，配合 Goose、OpenCode 或 Zed 的 agent 面板；有人称用约 50 行代码自建 harness 并花约一小时做成带历史的 Web UI；还有人提到 Snowflake Cortex CLI 可切换多种底层模型，但 safeguards 导致审批过多，实际使用中往往只能关掉。这些是个人经验陈述，不是共识或付费证据。

**Tags**: `#AI coding agents`, `#开源权重模型`, `#自建 harness`, `#开发者迁移`, `#本地私有 AI 咨询`

---

<a id="item-ai-opportunity-3"></a>
### [Claude Opus 5.6 与 Sonnet 5.6 发布](https://latent.space/p/ainews-claude-opus-sonnet-5-6/) ⭐️ 5.0/10

Anthropic 于 12 月 21 日发布 Claude Opus 5.6 和 Sonnet 5.6，两者保持前代价格（Opus $4/$20、Sonnet $2/$10 每百万输入/输出 token），支持 1M 上下文。Opus 5.6 在 Artificial Analysis Intelligence Index 上以 65 分（max 档）排名第一；据系统卡，Opus 5.6 对应内部 Model 6，Model 7 仍保留内部。两款模型同时附带严格防护，阻止外部 LLM 预训练及相关 AI 研究任务，引发 \#DeClaude 争议。

rss · Latent Space · Dec 22, 03:18

**「为什么是现在」** 价格未变但单位任务成本大幅下降：Opus 5.6 低档 59 分、$1.42/task，对比 Opus 5.5 max 档 55 分、$12.22/task；Opus 5.6 高档以 $2.20/task 匹配 GPT-6.3 Astra max 档的 61 分（后者 $8.06/task）。对个人开发者而言，这意味着此前因成本过高而搁置的 agent、编码和自动化任务现在可以更低成本运行。时间窗口无法从现有材料判断。

**「产品机会」** 目标用户是独立开发者和小团队，他们需要把重复性编码、文档处理或浏览器操作自动化，但此前被每任务成本挡住。MVP 可以是一个按任务计费的轻量 agent 工具：用 Opus 5.6 低档或 Sonnet 5.6 处理高价值任务，用更便宜的模型处理常规步骤，并在界面中展示每任务成本。收费方式可以是订阅或按量计费。个人或两三人团队可在数周内做出原型，但需注意 Anthropic 对预训练相关任务的拒绝策略，产品应避开模型训练、嵌入训练等场景。

**「服务机会」** 现有材料未显示明确的付费服务需求。可观察到的潜在需求来自开发者对成本优化的讨论，以及 Anthropic 防护策略导致部分 ML 工程师任务被拒（如 n-gram embeddings、OCR trainer），但这是否转化为付费咨询或迁移服务，公开材料未披露。

**「市场信号」** 公开材料未披露具体商业数据（收入、付费客户数、融资）。可确认的定价信息是官方公布的每百万 token 价格：Opus $4/$20、Sonnet $2/$10，与前代相同；Artificial Analysis 的每任务成本数据来自第三方评测。Anthropic 同时推出 Claude 3D Builds（beta）、带摄像头的 Artifacts，以及截至 1 月 3 日的假日 2 倍用量促销。

**「风险」** 两款模型内置的防护会拒绝外部 LLM 预训练及相关研究任务，Vals AI 的 RSI Index 上 Opus 5.6 拒绝核心任务，独立 ML 工程师报告 n-gram embeddings 和 OCR trainer 被立即拒绝。依赖这些模型做模型训练或嵌入训练的产品会直接失效；此外 Anthropic 取消了结构化输出的严格 JSON schema 保证，依赖该特性的集成需要重新验证。

**Tags**: `#LLM模型发布`, `#推理成本下降`, `#AI应用开发`, `#平台政策风险`, `#生态动态`

---

<a id="item-ai-opportunity-4"></a>
### [Paraph：自托管 Markdown 协作](https://github.com/mr-karan/paraph) ⭐️ 5.0/10

Paraph 是开发者 mr-karan 在 Hacker News 上以 Show HN 形式发布的一个自托管 Markdown 实时协作编辑器，定位是“Google Docs 风格的 Markdown 协作”。目前公开材料只有 GitHub 仓库链接和 HN 元数据（42 分、5 条评论），未披露开源协议、版本号、技术栈、部署方式或任何定价与用户规模信息。

rss · Hacker News Show HN · Dec 22, 17:33

**「Why now」** The only timing signal in the supplied material is the Show HN post itself \(42 points, 5 comments, published 2026-12-22\), which indicates the project is newly public and getting modest attention. The project&\#x27;s own pages describe a single-binary, self-hosted deployment with SQLite or PostgreSQL storage and a container image, plus a stated focus on people and AI agents co-writing and signing off on GitHub Flavored Markdown — but no release date, version history, or adoption data is given, so whether this is a fresh launch or a long-running project cannot be determined. No evidence in the materials shows a recent change in model capability, cost, or platform policy that would open a window now; the time window cannot be judged from existing material.

**「能否做成产品」** 目标用户是希望把文档留在自己服务器上的小团队和开发者团队，麻烦点在于现有 Markdown 协作要么依赖 SaaS（数据不在自己手里），要么需要自己拼 Git 工作流。MVP 可以是在 Paraph 之上加一层托管部署、账号与权限管理、以及面向非技术成员的编辑界面，按团队席位或自托管授权收费。个人或两三人团队做部署封装和权限层大概需要数周，但前提是仓库本身可商用且协作功能足够稳定——这两点公开材料都未说明，需要先读仓库确认。

**「能否接单做服务」** 可能的客户是需要内网文档协作、又不能把内容放到外部 SaaS 的团队，交付物是部署、内网集成、权限与备份配置，以及给团队的简单培训。但现有材料里没有任何服务需求迹象：HN 帖只有 5 条评论且未提供评论内容，没有招聘、社群提问或询价记录，因此这条路径目前只能算推测，不能当作已验证的需求。

**「Market Signal」** The source item discloses no commercial data: no pricing, revenue, paid customers, or user counts, only a GitHub link and HN metadata \(42 points, 5 comments\). External context shows the self-hosted collaborative Markdown space is crowded with established open-source options — HedgeDoc \(AGPL-3.0, stable 1.x in maintenance, 2.0 alpha\), Docmost \(AGPL-3.0 Community edition\), Outline, Etherpad, and Baalda \(Apache-2.0\) — so Paraph would compete against free alternatives rather than fill an unserved gap. No independent evidence of paid demand for Paraph specifically was found.

**「风险」** 公开材料未披露开源协议，若协议限制商用或要求衍生作品同样开源，封装成付费产品会直接受阻；此外自托管协作工具的同质化竞争明显，且大厂文档产品已覆盖 Markdown 导入与协作，免费替代品会压缩付费空间。

<details><summary>References</summary>
<ul>
<li><a href="https://paraph.page/">Paraph: review Markdown documents together</a></li>
<li><a href="https://github.com/mr-karan/paraph">GitHub - mr-karan/paraph: Paraph: self-hosted collaborative ...</a></li>
<li><a href="https://github.com/mr-karan/paraph/blob/main/docs/self-hosting.md">paraph/docs/self-hosting.md at main · mr-karan/paraph · GitHub</a></li>
<li><a href="https://baalda.com/blog/hackmd-alternatives">HackMD alternatives in 2026: HedgeDoc, Outline, Relay</a></li>
<li><a href="https://baalda.com/blog/collaborative-markdown-editor">Collaborative markdown editors: 10 open source, compared</a></li>
<li><a href="https://www.xda-developers.com/self-hosted-markdown-editors-that-sync-without-the-cloud/">5 self-hosted markdown editors that sync without the cloud</a></li>

</ul>
</details>

**Tags**: `#self-hosted`, `#markdown`, `#collaboration`, `#open-source`, `#dev-tools`

---

<a id="item-ai-opportunity-5"></a>
### [Kimi K3.2 Flash 低价长上下文](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 5.0/10

月之暗面于 12 月 22 日发布 Kimi K3.2 Flash，这是其首个 Flash 系列模型，支持 100 万 token 上下文以及图片、视频输入。该模型当天起陆续上线 Kimi 全系产品，预计 24 小时内覆盖全量用户；API 和模型权重将在未来几周内开放。API 定价为每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。公司称该模型适合高频任务，但在难题上仍不及 K3.1 Pro。

telegram · zaihuapd · Dec 22, 02:09

**「为什么是现在」** 低价长上下文多模态模型的 API 尚未开放，权重也尚未发布，因此个人开发者目前还无法基于它构建产品；真正的窗口要等 API 和权重在未来几周内开放后才能判断。现有材料没有给出开放的具体日期，也没有说明开放后是否会有价格或配额变化，因此时间窗口无法从现有材料判断。

**「产品机会」** 从能力看，100 万 token 上下文、图片和视频输入，加上每百万 token 输入 2 元、输出 8 元的定价，适合做长文档或长视频的批量处理工具，例如合同与财报的批量摘要、视频内容检索、客服对话质检。目标用户是中小团队和内容运营方，MVP 可以是一个上传长文档或视频、输出结构化摘要与问答的网页工具，按处理量或月订阅收费。但 API 和权重尚未开放，现在只能做原型设计，无法验证成本与效果；个人或两三人团队在 API 开放后估计数周可做出 MVP，这一判断基于模型能力描述，尚未经过实测。

**「服务机会」** 现有材料没有显示任何企业或团队在采购 Kimi K3.2 Flash 相关的部署、集成或定制服务，也没有招聘、社群提问或评论区需求迹象。在 API 开放前，没有可交付的服务需求；开放后是否出现集成与调优需求，需要观察实际使用反馈。

**「钱在哪一边」** 公开材料只披露了官方 API 定价：每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。没有付费客户数、收入、融资或第三方采用数据，公开材料未披露具体商业数据。

**「风险」** 公司自己说明该模型在难题上不及 K3.1 Pro，因此如果产品依赖复杂推理，效果可能不达预期。API 和权重尚未开放，开放时间、配额与价格都可能变化；低价长上下文模型也容易被其他厂商的同类定价覆盖，同质化竞争会压缩工具类产品的溢价空间。

**Tags**: `#模型发布`, `#API定价`, `#多模态`, `#长上下文`, `#生态信息`

---

<a id="item-ai-opportunity-6"></a>
### [小红书众筹功能征集项目](https://weibo.com/1642634100/Rx61nkJ2U) ⭐️ 5.0/10

据新浪科技报道，小红书预计于 2027 年 1 月推出众筹功能，首期面向科技硬件、文创衍生、独立游戏、家居设计四个方向征集项目，报名截止 1 月 5 日，入选结果 1 月公布。用户可从笔记直接进入众筹详情页。首期重点面向尚未量产的产品，团队需提供原型、Demo 等阶段性成果及交付计划；项目须在中国大陆独家首发，众筹价为全渠道最低，此后三个月其他渠道不得低于该价。目前处于项目征集阶段，公开材料未披露众筹金额上限、平台抽成、流量分配规则或成功案例。

telegram · zaihuapd · Dec 22, 07:23

**「为什么是现在」** 首期报名截止 1 月 5 日、1 月公布入选，意味着窗口只有几周，且首期项目数量有限、竞争相对小。但平台规则、抽成和流量分配均未公开，时间窗口的实际价值无法从现有材料判断。

**「能不能做成产品」** 直接做众筹平台做不成，这是小红书自己的渠道。可做的间接产品是面向报名团队的“众筹首发准备”工具：帮硬件、独立游戏、家居设计团队把原型/Demo 整理成符合平台要求的项目页素材（图文、视频脚本、交付计划模板），并做定价合规检查（全渠道最低价、三个月价格锁定）。目标用户是准备报名的中小团队和个人开发者，MVP 是一个模板库加人工审核清单，收费可用一次性买断或按项目收费。两三人小团队约 2-4 周可做出初版，但需求是否真实存在、平台是否提供官方模板，公开材料未披露。

**「能不能接单做服务」** 可能有服务需求：帮团队撰写众筹项目页文案、拍摄产品演示视频、设计回报档位与定价结构，以及众筹上线后的笔记内容代运营。客户是准备报名的硬件/文创/独立游戏团队。但现有材料没有评论区、招聘或社群提问等需求迹象，需求规模无法判断，建议先观察 1 月入选名单公布后是否有团队公开求助。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有众筹金额、平台抽成、流量分配或成功案例。唯一明确的商业约束是平台要求众筹价为全渠道最低且三个月内其他渠道不得低于该价，这对定价策略有直接影响，但对服务方收入没有直接证据。

**「风险」** 平台规则未公开，抽成、流量分配和审核标准可能在报名后才明确，服务方难以提前承诺效果。首期仅四个方向且名额有限，若入选项目少，围绕它做的工具和服务需求会很小。

**Tags**: `#平台生态`, `#众筹渠道`, `#硬件产品`, `#独立游戏`, `#渠道信息`

---