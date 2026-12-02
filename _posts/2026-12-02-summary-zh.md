---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 52 条内容中筛选出 6 条重要资讯。

---

**AI 变现雷达**
1. [Amazon Ergo 开放权重模型](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [Claude 缓存 5 分钟与 GPT 30 分钟](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [AT Protocol Spaces 公测](#item-ai-opportunity-3) ⭐️ 5.0/10
4. [GoModel 开源 AI 网关](#item-ai-opportunity-4) ⭐️ 5.0/10
5. [OpenAI 网络安全模型 GPT-6.2 Cyber](#item-ai-opportunity-5) ⭐️ 5.0/10
6. [GLM-5.4 API 同价上线](#item-ai-opportunity-6) ⭐️ 5.0/10

---

## AI 变现雷达

<a id="item-ai-opportunity-1"></a>
### [Amazon Ergo 开放权重模型](https://www.aboutamazon.com/amazon-ergo) ⭐️ 5.0/10

亚马逊在 2026 年 12 月 1 日 re:Invent 大会上发布首个自研开放权重模型 Ergo，总参数 1.1 万亿，MoE 架构，每 token 激活 550 亿参数，已上线 Amazon Bedrock，定价为每百万 token 输入 1 美元、输出 3 美元、缓存输入 0.03 美元。亚马逊称其跑分在开放权重模型中排第一或第二，仅次于月之暗面的 Kimi，仍落后 OpenAI 和 Anthropic 的闭源模型。权重托管在 Hugging Face 的 Amazon-FMR 组织下，但评论区指出其许可证并非通常意义上的开源：条款禁止用其权重绕过亚马逊设置的安全措施。

hackernews · mtw14 · 12月1日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=50718402)

**「为什么是现在」** 时间窗口由两个同时发生的变化撑开：一是亚马逊在 12 月 1 日 re:Invent 上把 Ergo 直接上线 Bedrock，定价每百万 token 输入 1 美元、输出 3 美元，缓存输入低至每百万 0.03 美元，并称在 Trainium3 上输出速度超过 400 token/秒（厂商宣称，未经独立验证）；二是多家媒体报道此事时把它放在“美方考虑限制中国模型”的背景下，作为美国本土开放权重替代选项。对个人开发者而言，这意味着低成本、高吞吐的推理入口已经可用，但窗口能维持多久取决于后续是否收紧对境外模型的限制、以及 Bedrock 定价是否调整，现有材料无法判断具体时长。

**「能不能做成产品」** 直接拿它做产品很难成立。模型本身由亚马逊托管在 Bedrock 上，个人开发者能做的是在其上做应用层封装，比如面向代码生成、批量文档处理、客服问答的低成本推理服务，目标用户是对 token 成本敏感、又需要比小模型更强能力的中小团队。MVP 可以是一个按任务类型路由的 API 网关：简单请求走便宜模型，复杂请求走 Ergo，按调用量收费或做订阅。两三人团队做应用层封装大约数周可出原型。但卡点在于：许可证禁止修改权重绕过安全措施，去审查、微调定制这类常见变现路径被堵死；同时模型跑在亚马逊自家芯片上，第三方自托管 1.1 万亿参数模型的成本对个人开发者不现实，只能转售 Bedrock 的推理，利润空间受制于亚马逊定价。

**「能不能接单」** 有间接的服务需求迹象，但材料未给出具体客户。可做的交付物包括：帮企业把现有调用 OpenAI/Anthropic 的工作负载迁移到 Bedrock 上的 Ergo 以降低成本、做成本对比与压测报告、做 Bedrock 接入与权限配置。需求来源可能是已经在用 AWS 的企业客户，因为模型已在 Bedrock 上线、无需新采购流程。但评论区没有人提到实际接单或付费案例，公开材料也未披露任何客户名单，因此这条只能算推测性方向。

**「钱在哪一边」** 目前唯一可查的商业数据来自亚马逊官方定价：Ergo 在 Bedrock 上每百万输入 token 1 美元、缓存输入 0.03 美元、输出 3 美元，官方称输出速度超过 400 token/秒。这是厂商自报价格，不是独立验证的收入或客户数据。公开材料未披露付费客户数、收入或第三方转售分成政策。

**「风险」** 许可证明确禁止用权重绕过亚马逊的安全措施，任何涉及去审查或深度定制的产品都会踩线。此外模型能力依赖亚马逊自家 Trainium3 芯片和 Bedrock 托管，第三方无法以同等成本自托管，变现空间被平台定价锁死；若亚马逊后续调整价格或收紧权重开放程度，上层应用直接受冲击。

**「评论区实战信息」** 有评论者实测了不同 reasoning effort 档位，发现档位与实际耗时、token 消耗并不线性对应，低档位也可能输出上万 token、耗时 43 秒，说明按档位预估成本不可靠。另有评论指出其架构相当常规（8192 隐藏维度、262k 词表、标准 MoE 与注意力），性能提升应来自预训练与后训练 RL。还有人提到 Bedrock 上输出速度超过 400 token/秒、零数据留存，但这些都是官方口径的转述，尚无独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open - weight Ergo AI model after China crackdown...</a></li>
<li><a href="https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/">Amazon Says Its Open - Weight Ergo AI Model Is the ‘Most... | WIRED</a></li>
<li><a href="https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/">Amazon releases its first open - weight model , Ergo , to... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#open-weights-model`, `#cost-reduction`, `#license-restrictions`, `#ecosystem-update`, `#indirect-opportunity`

---

<a id="item-ai-opportunity-2"></a>
### [Claude 缓存 5 分钟与 GPT 30 分钟](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) ⭐️ 5.0/10

一篇发布在 requesty.ai 博客、并在 Hacker News 上被讨论的文章，对比 Claude 与 GPT 的提示缓存（prompt cache）保留时长，并给出用 keep-alive ping 延长缓存、降低 API 账单的做法。文章称 Claude 的 API 缓存为 5 分钟、GPT 为 30 分钟；具体版本、日期与官方文档出处未在材料中给出，属于作者自述而非厂商确认。评论区补充：Claude 订阅版（非 API）的 Claude Code 主对话默认 1 小时缓存、子代理 5 分钟，可在设置文件中调整。

hackernews · danvdb · 12月1日 16:27 · [社区讨论](https://news.ycombinator.com/item?id=50717029)

**「为什么是现在」** 这条讨论的时效性来自一个具体对比：Claude API 的提示缓存默认 5 分钟，而订阅版 Claude Code 主对话默认 1 小时、子代理 5 分钟，GPT 侧缓存为 30 分钟（均来自原文与评论区，非官方文档核实）。评论区有人指出编译、跑测试等常见操作本身就超过 5 分钟，缓存频繁失效，这让“保活”技巧在当下有实际节省空间——原文称按会话深度限制的 keep-alive ping 可把 Claude 编码账单净省约 8-9%。但这是对现有 API 计费机制的利用，Anthropic 随时可能调整缓存时长或对空请求计费，窗口长短无法从现有材料判断。

**「能不能做成产品」** 单独做成产品很难。目标用户是自付 API 费用的开发者，麻烦是“思考、等编译、跑测试超过 5 分钟后缓存失效、前缀被重新计费”。MVP 只是一个定时器：每约 4.5 分钟重发一次 max\_tokens=0 的请求，技术上个人一两天可写。但门槛极低、无壁垒，且平台可随时调整缓存策略或直接内置长缓存，收费空间很小。更现实的做法是把它作为“API 成本审计/代理网关”的一个功能点，而非独立卖点；材料未披露该做法的绝对节省金额，只给出约 8–9% 的相对比例。

**「能不能接单」** 有轻度服务需求迹象，但规模有限。可能买单的是自付 API 账单的团队，交付物是“账单诊断 + 缓存策略配置 + keep-alive 脚本/网关接入”，按次或按月收咨询费。需求来源目前只见于 HN 评论区提问（如“有没有插件能重置 keepalive”），没有招聘或采购信号，材料不足以判断这是稳定需求。

**「钱在哪一边」** 公开材料未披露具体商业数据：原文只给出相对数字——keep-alive ping 在回放中把 Claude 编程账单净削减约 8-9%，节省绝对值取决于账单规模，未披露。付费方是直接按 API 计费的开发者，订阅制用户（Claude Code 主对话默认 1 小时缓存）不受此问题影响，因此可触达的付费人群比表面窄。工具检索未返回任何与提示缓存相关的定价、融资或付费客户数据。

**「风险」** 最直接的风险是平台侧变化：Anthropic 若延长默认缓存时长或把 keep-alive 判定为滥用，这套做法立刻失效；评论区也有人类比操作系统调度器对抗技巧，认为厂商会加入反制。此外该技巧本身公开、复制成本近零，同质化严重。

**「评论区实战信息」** 有评论者质疑 5 分钟缓存不合理，因为编译、跑测试常超过 5 分钟；另一人指出订阅版 Claude Code 主对话默认 1 小时、子代理 5 分钟，并可在设置文件里强制切换——这是使用经验，非官方文档引用。关于 keep-alive，评论引用文章说法：每约 4.5 分钟重发 max\_tokens=0 的请求可重置缓存计时，在其回放中把 Claude 编程账单净降约 8–9%；该数字来自文章作者自述，未见独立验证。

**标签**: `#API成本优化`, `#prompt caching`, `#Claude`, `#开发者工具`, `#HN讨论`

---

<a id="item-ai-opportunity-3"></a>
### [AT Protocol Spaces 公测](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 5.0/10

AT Protocol（Bluesky 使用的开放协议）推出 Spaces 公测，为 PDS（个人数据服务器）上的私有与选择性共享数据提供群组权限模型：数据仍存在用户自己的 PDS 上，但可挂到一个「space」下，只有加入该 space 的成员才有权读取。按 Simon Willison 的描述，这更像供他人构建应用的平台能力，而非面向终端用户的功能；目前处于公测阶段，未披露定价、付费方或收入数据。

rss · Simon Willison · 12月1日 20:48

**「为什么是现在」** AT Protocol 此前发布的内容默认全部公开、并被广泛镜像到公共网络，这是长期被诟病的结构性限制；Spaces 公测首次在协议层给出私有与选择性共享数据的群组权限模型，数据仍留在用户自己的 PDS 上。这意味着过去只能在 Bluesky 上做公开内容工具的开发者，现在有了做私密社群、日志、会员内容类应用的协议基础。但公测刚起步，生态工具、客户端支持和用户需求都未验证，时间窗口无法从现有材料判断。

**「能不能做成产品」** 有机会，但属于「在别人平台上做应用」而非独立变现。目标用户是想在 Bluesky/AT Protocol 生态里做私密社群、会员内容、私人日志或小圈子协作的团队与创作者；MVP 可以是一个基于 Spaces 权限模型的私密社群或付费会员内容应用，收费走订阅或按社群规模收费。个人或两三人小团队在协议文档和 SDK 成熟的前提下，数周到一两个月可做出原型，但真正的付费意愿尚未验证，且产品价值高度依赖 Bluesky 生态的用户规模。

**「能不能接单」** 现阶段服务需求迹象不足。可能买单的是想在 AT Protocol 上做私密数据应用的团队，交付物会是集成、定制开发或部署咨询，但公开材料里没有招聘、社群提问或客户询价等需求信号，无法判断这类单子现在是否真实存在。

**「钱在哪一边」** 公开材料未披露任何与 Spaces 相关的定价、收入、付费客户数或融资信息；来源本身只是 Simon Willison 的链接博客，把这项能力定性为“供他人构建应用的平台”，而非面向终端用户的功能。工具检索到的 BlueFacts 等第三方站点只提供 Bluesky 账号排名与统计，与 Spaces 的商业化无关，无法作为付费需求的证据。因此目前能确认的只有平台侧开放了这一权限模型，需求侧和付费侧均无独立证据。

**「风险」** 最大风险是 Bluesky 官方或生态内大玩家直接提供同类私密社群功能，把第三方应用的空间挤掉；其次是 Spaces 仍处公测，权限模型和 API 可能变动，早期投入存在返工成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50719485">ATProto&#x27;s private data protocol is now in beta | Hacker News</a></li>
<li><a href="https://bluefacts.app/">BlueFacts: Bluesky Trends and Insights</a></li>
<li><a href="https://macmyths.com/what-is-bluesky-social/">What Is Bluesky Social? | MacMyths</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#平台能力更新`, `#生态信息`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-4"></a>
### [GoModel 开源 AI 网关](https://gomodel.enterpilot.io/) ⭐️ 5.0/10

GoModel 是开发者 santiago-pl 做的开源 AI 网关，2026 年 4 月首次在 HN 发布，本次是第二次 Show HN。它把各家模型流量统一走一个 OpenAI/Anthropic 兼容接口，提供花费统计、预算、限流、guardrails、MCP 代理和插件系统。作者称目前有 14.5 万+ Docker 拉取、45+ 贡献者，并已推出早期企业版；开源协议、定价和收入均未在帖中披露。

rss · Hacker News Show HN · 12月1日 14:24

**「为什么是现在」** 窗口来自竞品接连出事：据外部报道，LiteLLM 在 2026 年 3 月和 10 月两次被植入恶意代码（10 月 21 日发布的 PyPI 1.107.0 版本被注入 infostealer 和 RAT），Portkey 被 Palo Alto Networks 收购后停止维护开源项目，TensorZero 停运并退还投资。对正在用 LiteLLM 跑生产的团队来说，供应链安全成了必须处理的现实问题，迁移评估的需求因此被推高。但这个窗口能持续多久无法从现有材料判断——LiteLLM 若修复并恢复信任，或大厂网关补上同类能力，窗口就会收窄。

**「能不能做成产品」** 直接做通用网关很难：开源免费、LiteLLM 等成熟项目在前，大厂云厂商也在送类似能力，个人开发者拼不过。更现实的是做窄场景的托管版或治理层，比如面向 5-20 人小团队的多模型成本看板+预算告警，或给特定行业（如客服、内容团队）做带审计日志的网关托管，按月订阅收费。MVP 可基于 GoModel 二次开发，两三人约 1-2 个月能出可用版本，但需要先验证有人愿意为托管和合规付费，目前没有这类付费证据。

**「能不能接单」** 有服务迹象但很弱：作者提到有公司从 LiteLLM 或 OmniRoute 迁移，并专门做了 LiteLLM 迁移命令，说明迁移和部署是真实需求。可做的交付物是帮团队从 LiteLLM 迁到 GoModel、做私有化部署和限流/预算配置、或做一次性培训。客户来源目前只能从 HN 帖和 GitHub issue 里找，没有招聘或社群采购信号，需求规模无法判断。

**「钱在哪一边」** 公开材料未披露 GoModel 的具体商业数据：作者只给出 145K+ Docker 拉取量、45+ 贡献者，以及“部分公司决定从 LiteLLM 或 OmniRoute 迁移”的单方面说法，没有付费客户数、定价或收入。唯一可查的外部商业事实是 Portkey 仍在运营其 AI 网关产品（官网与文档显示其定位为覆盖 250+ 模型的 AI 网关、可观测与护栏平台），这与作者“Portkey 被收购后停止维护开源项目”的说法并不矛盾，但说明该赛道的商业玩家并未退场。

**「风险」** 最大风险是通用网关被大厂免费功能覆盖，以及 LiteLLM 等竞品恢复维护后把窗口关掉；作者宣称的“最快”基于自建基准，未经独立验证。企业版能否形成付费也未知。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aikido.dev/blog/litellm-compromised-infostealer-rat">LiteLLM compromised : infostealer and RAT in PyPI 1.107.0</a></li>
<li><a href="https://guide.patadventures.com/ledger/litellm-security-incident-timeline-impact-and-mitigation-1dm8x6y">LiteLLM Security Incident : Timeline, Impact, and Mitigation</a></li>
<li><a href="https://rits.shanghai.nyu.edu/ai/litellm-backdoored-lm-studio-flagged-ai-tools-face-supply-chain-threats/">LiteLLM Backdoored, LM Studio Flagged: AI Tools Face Supply Chain...</a></li>
<li><a href="https://portkey.ai/">Production Stack for Gen AI Builders| Portkey</a></li>
<li><a href="https://docs.portkey.ai/docs/introduction/what-is-portkey">What is Portkey ? - Portkey (Prisma AIRS AI Gateway) Docs</a></li>

</ul>
</details>

**标签**: `#AI网关`, `#开源基础设施`, `#竞品替代窗口`, `#LLM成本治理`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-5"></a>
### [OpenAI 网络安全模型 GPT-6.2 Cyber](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 5.0/10

OpenAI 于 12 月 2 日公布网络安全专用模型 GPT-6.2 Cyber，官方称其网络安全能力更强、Token 使用效率更高。符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用。作为扩大与 AWS 合作的一部分，OpenAI 将为关键服务行业的网络安全项目提供总额最高 2500 万美元的 AWS 云服务额度。目前处于面向符合条件客户的提前开放阶段，公开材料未披露定价、具体准入条件与客户名单。

telegram · zaihuapd · 12月2日 02:10

**「为什么是现在」** OpenAI 把内部防守经验产品化，通过 API、Codex 和 Amazon Bedrock 向符合条件客户提前开放，并配套最高 2500 万美元 AWS 云额度，说明它正把安全能力往企业采购场景推。但“符合条件客户”的准入标准、定价和开放时间表在现有材料中均未披露，个人开发者能否拿到接口、窗口多长都无法判断。

**「能不能做成产品」** 对个人开发者来说，直接做安全产品难度大：网络安全工具涉及资质、合规与责任归属，且模型本身只对“符合条件的客户”开放，个人能否拿到 API 权限公开材料未披露。相对可行的方向是面向中小团队的轻量合规辅助，例如把日志、告警文本整理成可读的安全事件摘要，或做安全配置检查清单的问答助手，MVP 可以是一个接通用模型（不必是 Cyber）的脚本或小工具，按订阅或按量收费，两三人一两周可出原型。但这类工具同质化严重，且一旦涉及真实安全判断，责任风险会落到开发者身上，因此建议定位为“辅助整理”而非“安全结论”。

**「能不能接单」** 可能有服务需求的是已经采购或计划采购 OpenAI/AWS 安全能力的中小企业，交付物偏向集成与培训：帮他们把现有告警流程接上模型、写提示词模板、做内部使用规范。但本条材料没有显示具体客户在找这类服务，也没有招聘或社群提问作为需求证据，因此目前只能算推测性机会，不建议作为主要接单方向。

**「钱在哪一边」** OpenAI 官方博客称，将向符合条件的 AWS 客户提供最高 2500 万美元的 OpenAI 出资 AWS 额度，单个合格客户可在 Amazon Bedrock 上获得 5 万美元额度，用于 Daybreak 相关模型，面向关键服务行业。这是厂商补贴，不是市场需求证据：它说明 OpenAI 在花钱换采用，不说明有客户愿意为第三方安全工具付费。该模型定价、付费客户数、收入均未在公开材料中披露。搜索结果中出现的第三方“折扣购买 OpenAI/AWS 额度”站点与额度目录站，属于灰色转售与信息聚合，不能作为商业验证。

**「风险」** 最大不确定性是准入：模型仅对“符合条件的客户”提前开放，个人开发者可能根本用不上；其次是网络安全领域的合规与责任风险，出错代价高。此外大厂安全产品自带同类 AI 功能，容易覆盖掉小工具的生存空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/OpenAI">OpenAI (@ OpenAI ) / X</a></li>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>
<li><a href="https://cloudcred.store/">CloudCred - Buy OpenAI &amp; AWS AI Compute Credits</a></li>
<li><a href="https://fractalops.ai/grants">AI Startup Grants, Cloud Credits &amp; GPU Perks Finder... | FractalOps</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#网络安全`, `#模型发布`, `#生态信息`, `#间接机会`

---

<a id="item-ai-opportunity-6"></a>
### [GLM-5.4 API 同价上线](http://z.ai/) ⭐️ 5.0/10

智谱于 12 月 2 日宣布 GLM-5.4 API 上线，开发者可通过 Z.ai API 平台或合作伙伴渠道调用，官方称定价与 GLM-5.3 相同，并称新模型采用 Loop Transformer 架构、性能有所提升。这是模型版本更新加价格不变的生态信息，不是新产品发布；具体价格数字、性能对比数据和基准测试结果在现有材料中均未披露。

telegram · zaihuapd · 12月2日 06:45

**「为什么是现在」** 智谱在 12 月 2 日把 GLM-5.4 挂上 Z.ai API，并明确价格与 GLM-5.3 相同，等于在能力更新的同时没有抬高调用成本，这对正在选型或想换模型的开发者是一个可直接比价的时点。但材料只给了「采用 Loop Transformer 架构、性能有所提升」的厂商说法，没有具体价格数字、也没有与 5.3 的对比评测，因此「现在换更划算」目前只是价格未涨这一条事实，性能提升幅度无法核实。窗口能维持多久取决于 5.3 何时下线或调价，公开材料未披露。

**「能不能做成产品」** 单独把这条 API 更新做成产品不成立，它只是可替换的模型供应商选项。可行的做法是把它当作现有产品的降本或升级备选：面向已经在调用大模型 API 的小团队或个人开发者，做一个“模型切换与成本对比”的小工具或脚本，帮用户把同一批 prompt 在 GLM-5.3 与 GLM-5.4 上跑对比、算单位成本、输出迁移建议，MVP 一到两周可做，按订阅或一次性脚本收费。但前提是拿到真实价格与效果数据，而本条材料没有给出具体价格数字和性能证据，所以现在只能算选型素材，不能算独立机会。

**「能不能接单」** 没有直接的服务需求迹象。可能存在的间接需求是：已经在用 GLM 系列的中小团队需要有人做版本迁移评估、prompt 适配和成本核算，交付物是评估报告或迁移脚本。但本条材料没有评论区、招聘或社群提问作为需求来源，公开材料也未披露相关客户采购信息，因此不建议据此接单。

**「钱在哪一边」** 公开材料未披露 GLM-5.4 的具体价格数字、付费客户数或收入数据，仅称“价格与 GLM-5.3 相同”，无法据此判断商业规模。检索到的外部结果均为 Genelec GLM 音箱校准系统的论坛讨论，与智谱 GLM 模型无关，不能作为商业证据。因此本条目前只能作为选型时的成本参照，看不到可直接变现的钱。

**「风险」** 官方只称“价格与 GLM-5.3 相同”，未给出具体单价，若后续实际计费规则或限流政策调整，基于“同价”做的成本测算会失效；同时模型版本迭代快，围绕单一版本做的对比工具容易迅速过时。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.audiosciencereview.com/forum/index.php?threads/getting-to-know-rew-and-glm.31483/">Getting To Know REW and GLM - Audio Science Review (ASR) Forum</a></li>
<li><a href="https://www.audiosciencereview.com/forum/index.php?threads/genelec-glm-review-room-eq-setup.26397/">Genelec GLM Review (Room EQ &amp; Setup) - Audio Science Review ...</a></li>
<li><a href="https://www.audiosciencereview.com/forum/index.php?threads/genelec-glm-review-room-eq-setup.26397/page-20">Genelec GLM Review (Room EQ &amp; Setup) | Page 20 | Audio ...</a></li>

</ul>
</details>

**标签**: `#模型API更新`, `#生态信息`, `#降本选型`, `#间接机会`, `#证据不足`

---