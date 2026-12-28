---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 41 items, 3 important content pieces were selected

---

**AI Opportunity Radar**
1. [FastAPI 官方集成 MCP](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [AI 媒体 2026 趋势综述](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [三大行网络安全预算拟增](#item-ai-opportunity-3) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [FastAPI 官方集成 MCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 5.0/10

FastAPI 官方文档新增了 MCP 教程，由 FastMCP 驱动，让现有 FastAPI 应用可以把接口暴露为 MCP 工具供 agent 调用。这是生态能力更新，不是新产品发布；评论指出它本质上只是把 FastMCP 依赖打包进 FastAPI，已经同时使用 FastAPI 和 FastMCP 的开发者无需改动，除非想让 FastAPI 管理版本。公开材料未披露价格、收入或用户量。

hackernews · tiangolo · Dec 28, 12:43 · [Discussion](https://news.ycombinator.com/item?id=51086720)

**「Why now」** FastAPI&\#x27;s official MCP tutorial went live around December 27, 2026, and the integration is powered by FastMCP, so existing FastAPI apps can be exposed as MCP servers without a separate framework. The timing matters because the integration is new enough that its security boundary is still being worked out: commenters note that FastAPI dependencies, including global auth dependencies, do not apply to MCP tools, and that MCP itself lacks a built-in security model. That gap is the near-term opening, but the source provides no evidence of paid demand or a defined window, so the opportunity&\#x27;s duration cannot be judged from the available material.

**「能不能做成产品」** 直接围绕“FastAPI 支持 MCP”本身做产品空间很小，因为这是官方免费能力。更现实的方向是补它暴露出的缺口：评论指出 FastAPI 的依赖（包括全局依赖）不会作用于 MCP 工具，用 Depends\(\) 声明的参数可能被 FastMCP 暴露成 MCP 客户端可传入的参数，导致鉴权被绕过。可以做一个面向 FastAPI + FastMCP 项目的鉴权/权限检查工具或中间件，MVP 是扫描路由与 MCP 工具映射、标出未受保护的 tool、生成修复配置，按项目订阅或一次性买断收费。个人或两三人团队估计数周可做出 MVP，但需求是否有人付费尚未验证。

**「能不能接单」** 有潜在服务需求迹象但未验证：评论里有人明确担心“很多人会搬起石头砸自己的脚”，也有人提出 agent 不应持有长生命周期 token、应做用户鉴权到短期窄权限凭证的 token exchange。对应的服务是给已用 FastAPI 暴露 MCP 工具的团队做安全审计、鉴权改造和 token 交换方案落地。目前这些需求只出现在 HN 评论区，没有招聘、社群提问或付费客户证据，不能当作已成立的市场。

**「Market Signal」** The source item and comments contain no pricing, revenue, customer counts, or paid-demand evidence for FastAPI&\#x27;s MCP support itself. External context shows vendors already shipping MCP authentication products: SSOJet&\#x27;s MCP Authentication \(MCP Beta, September 2026\) is described as a B2B SSO bridge letting SaaS vendors protect MCP servers via existing identity providers such as Okta, Microsoft Entra ID, Google Workspace, and OneLogin, and a separate roundup lists MCP gateways and AI agent security tools as a 2026 category. These are vendor/product descriptions rather than independent revenue or adoption data, so the money side is indicated by product launches, not verified by disclosed commercial figures.

**「风险」** FastAPI 或 FastMCP 后续版本可能自行补上依赖与鉴权对 MCP 工具的覆盖，使第三方鉴权工具失去价值；同时 MCP 安全模型本身仍在演进，评论提到的 WebMCP 等替代方案若被采用，会改变需求方向。

**「评论区实战信息」** 最有用的信息是具体的安全坑：FastAPI 依赖不作用于 MCP 工具，Depends\(\) 参数可能被暴露给 MCP 客户端；另有评论者称自己打开代码移除 FastMCP 依赖后发现官方集成只是打包了该依赖。也有人质疑这与普通 REST 端点加 API 文档给 agent 有何区别，说明“为什么需要 MCP”本身仍有争议。

<details><summary>References</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/docs/integrations/fastapi">FastAPI FastMCP - FastMCP</a></li>
<li><a href="https://cryptorank.io/news/feed/50775-five-mcp-authentication-mechanisms-shipped-in-two-weeks-the-pattern">Five MCP Authentication Mechanisms Shipped in... | CryptoRank.io</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/five-mcp-authentication-mechanisms-shipped-102826736.html">Five MCP Authentication Mechanisms Shipped in Two Weeks – the...</a></li>
<li><a href="https://obot.ai/resources/learning-center/mcp-authentication/">How MCP Authentication Works: Authorization, OAuth &amp; Security</a></li>

</ul>
</details>

**Tags**: `#MCP`, `#FastAPI`, `#生态更新`, `#API安全`, `#间接机会`

---

<a id="item-ai-opportunity-2"></a>
### [AI 媒体 2026 趋势综述](https://latent.space/p/ai-media-2026/) ⭐️ 5.0/10

这是 Latent Space 于 2026 年 12 月 28 日发布的一篇行业趋势综述，作者 Meg Tanaka，盘点 2026 年 AI 生成媒体在娱乐与互动世界领域的进展。文章引用的具体事实包括：付费微短剧应用中 18/20 个最受观看标题为 AI 生成，Netflix 以报道的 5.87 亿美元收购 Ben Affleck 的 InterPositive，AMD 以 82 亿美元收购 World Labs，以及 Suno、Seedance、Nano Banana、Kling 等工具的能力演进。文章本身是综述，不是产品发布，也未披露个人创作者或小团队的收入、获客成本或可复制的变现路径。

rss · Latent Space · Dec 28, 15:00

**「为什么是现在」** 文章给出的时间信号是：2026 年 Q3 付费微短剧应用中 AI 生成内容已占新上线的 67%（中国为 91%），且 18/20 个最受观看标题为 AI 生成；同时 Suno 推出 Visuals、Nano Banana 3 与 Kling 4.5 等模型在可编辑性、时长和叙事控制上明显提升。这些变化让“短篇、连载、可快速迭代”的娱乐格式在成本上变得可行。但文章没有给出个人开发者切入的窗口长度，时间窗口无法从现有材料判断。

**「能不能做成产品」** 文章没有提供个人开发者可复制的变现证据，因此只能给出推测性方向：目标用户可能是做微短剧或 AI 音乐短视频的小型内容团队，他们的问题是批量生成、角色一致性、多语言字幕和快速改稿。MVP 可以是一个“剧本→分镜→批量出片→多平台适配”的轻量工作流工具，按订阅或按生成量收费。但文章显示头部平台（Netflix、AMD/World Labs、字节 Seedance）已占据模型与分发两端，个人团队更可能做工作流层而非模型层；能否在两三人规模内做出差异化，现有材料不足以判断。

**「能不能拿去接单」** 文章没有提到具体的服务采购方或招聘需求，只描述了平台层面的动作（Deezer 每天收到约 9 万首全 AI 曲目、Spotify 移除超 5000 万首低质 AI 曲目、Bandcamp 禁止大量 AI 生成音乐）。这些是平台治理信号，不是服务需求信号。是否有团队愿意为“AI 内容合规标注、检测、元数据填报”付费，公开材料未披露，不能据此判断存在接单市场。

**「钱在哪一边」** 文章披露的资金主要在大公司一侧：Netflix 报道以 5.87 亿美元收购 InterPositive（16 人团队），AMD 以 82 亿美元收购 World Labs，Black Forest Labs 以九位数收购 mimic robotics。创作者侧只有个案：AI 歌曲“GG EZ”登上 Billboard Japan 年终 Heatseekers 第六，IngaRose 的“Celebrate Me”在五国 iTunes 登顶。这些是榜单与收购事实，不是个人创作者收入数据；付费微短剧应用的具体定价、分成和创作者收入，公开材料未披露。

**「风险」** 平台治理正在收紧：Spotify 默认不推荐 AI 身份艺人并移除超 5000 万首低质 AI 曲目，Deezer 将检测到的 AI 音乐排除出算法推荐，Bandcamp 直接禁止大量 AI 生成音乐。依赖单一平台分发的 AI 内容产品，可能因检测规则或推荐政策变化而失去流量。

**Tags**: `#AI生成媒体`, `#娱乐内容`, `#行业趋势`, `#微短剧`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-3"></a>
### [三大行网络安全预算拟增](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 5.0/10

路透社 12 月 28 日援引三名知情人士称，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10% 至 15%，投向系统升级、安全管控和抗量子加密试点；其中一家银行计划增加约 15%，而今年增幅不到 5%。报道还称，一家国有大行改用抗量子密码每年可能花费逾 5000 万元，自 10 月以来至少四家银行发布相关采购信息，包括民生银行和苏州银行。这是预算与采购意向层面的报道，具体中标金额与供应商名单未披露。

telegram · zaihuapd · Dec 28, 12:09

**「为什么是现在」** 报道把预算增长归因于 AI 辅助黑客攻击的担忧和加密系统改造需求，且 10 月以来已出现至少四家银行的抗量子密码采购信息，说明采购动作已经启动而非停留在讨论。预算针对的是 2027 财年，从采购发布到落地交付的窗口大致在 2027 年内，但报道未给出具体招标时间表，窗口长度无法从现有材料判断。

**「产品化可能」** 直接做成面向银行的产品基本做不成：单家国有大行抗量子改造年成本可达 5000 万元以上，涉及资质、合规审查和长期驻场交付，个人或两三人团队无法承接。可考虑的间接方向是给安全厂商或集成商做工具链，例如抗量子算法迁移的资产盘点与密码算法清点脚本、合规差距自查工具、PQC 试点环境的测试与验证工具，目标用户是承接银行项目的安全厂商和咨询团队，按年订阅或按项目授权收费。这类工具 MVP 个人可在数周内做出原型，但能否卖出去取决于是否进入供应商生态，现有材料未显示这类工具的需求已被验证。

**「服务与接单」** 有付费方但门槛高：客户是国有大行和股份行的信息安全部门，交付物是系统改造、集成、测评和培训，需求信号来自公开采购信息（民生银行、苏州银行等自 10 月起的抗量子密码采购）。个人能接的只有分包环节，例如密码算法清点、PQC 试点测试、合规材料准备或内部培训，且通常需要挂靠有资质的厂商或测评机构。现有材料未显示个人可直接投标或接单的路径。

**「钱在哪一边」** 付费方明确是国有大行与股份行：报道称三大行 2027 年网络安全预算拟增 10% 至 15%，一家国有大行抗量子密码改造年成本可能超过 5000 万元，10 月以来至少四家银行发布相关采购信息。以上均为路透社援引知情人士的说法，具体中标金额、供应商名单和实际执行情况公开材料未披露。

**「风险」** 预算增长是知情人士口径，最终执行可能低于计划；采购集中在有资质的大厂和测评机构，个人与小团队很难进入供应商名单，机会可能只停留在间接生态层面。

**Tags**: `#网络安全`, `#抗量子密码`, `#政企采购`, `#金融科技`, `#间接机会`

---