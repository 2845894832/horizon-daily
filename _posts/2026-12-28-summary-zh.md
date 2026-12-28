---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 41 条内容中筛选出 3 条重要资讯。

---

**AI 变现雷达**
1. [FastAPI 官方集成 MCP](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [AI 媒体 2026 趋势综述](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [三大行网络安全预算拟增](#item-ai-opportunity-3) ⭐️ 5.0/10

---

## AI 变现雷达

<a id="item-ai-opportunity-1"></a>
### [FastAPI 官方集成 MCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 5.0/10

FastAPI 官方文档新增了 MCP 教程，由 FastMCP 驱动，让现有 FastAPI 应用可以把接口暴露为 MCP 工具供 agent 调用。这是生态能力更新，不是新项目或融资事件；评论指出它本质上只是把 FastMCP 依赖打包进 FastAPI，已同时使用两者的人无需改动。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「为什么是现在」** FastAPI 官方文档已上线 MCP 教程，FastMCP 也提供了把 FastAPI 应用转成 MCP 服务器的集成说明，说明“让现有 API 被 agent 调用”正在从第三方插件变成框架自带能力。但评论区指出，FastAPI 的依赖注入（含全局依赖）不会作用于 MCP 工具，鉴权参数可能被暴露为客户端可填的入参，这意味着接入门槛降低的同时，安全缺口也被放大。时间窗口无法从现有材料判断：官方教程未给出发布日期，也没有付费方或采购信号。

**「产品机会」** 直接做产品不成立：这只是框架集成，没有独立付费点。间接方向是围绕评论暴露的鉴权缺口做工具，例如扫描 FastAPI 项目里哪些 MCP 工具绕过了 Depends 鉴权、生成短生命周期 token 交换的中间件。目标用户是已用 FastAPI 暴露 MCP 的后端团队，MVP 可以是一个 CLI 审计脚本加一个鉴权网关中间件，按项目买断或订阅。个人或两三人团队估计数周可做出原型，但需求是否真实付费尚未验证。

**「服务机会」** 可能有服务需求：给已上线 MCP 工具的团队做鉴权审计和改造，交付物是审计报告加中间件集成。需求迹象目前只来自评论区对“FastAPI 依赖不作用于 MCP 工具”的担忧，没有招聘、社群提问或客户询价等外部证据，属于待验证方向。

**「钱在哪一边」** 公开材料未披露 FastAPI 官方 MCP 支持本身的定价、收入或付费客户数据，它只是框架能力更新。可查到的商业信号集中在 MCP 鉴权这一侧：SSOJet 在 2026 年 9 月推出 MCP Beta 鉴权服务，面向 SaaS 厂商，用客户已有的 Okta、Microsoft Entra ID、Google Workspace、OneLogin 等身份提供商保护 MCP 服务器，无需重建鉴权栈（tool-2-1、tool-2-2）；另有厂商在整理 MCP 网关与 AI agent 安全工具清单（tool-2-3）。这些是厂商发布与内容营销层面的信息，未见独立披露的付费客户数或收入。

**「风险」** FastMCP 或 FastAPI 后续版本可能自行补上鉴权与安全模型，使审计工具和网关的价值被官方功能覆盖；同时 MCP 安全规范仍在演进，基于当前缺口做的产品可能很快过时。

**「评论区实战信息」** 有评论者指出 FastAPI 的全局依赖和 Depends 鉴权不会自动作用于 MCP 工具，用 Depends 声明的参数可能被 FastMCP 暴露成客户端可填的参数，存在越权风险；另一人建议 agent 不应持有长生命周期 token，应做用户鉴权到短时窄权限凭证的交换。也有人质疑这与普通 REST 接口加 API 文档的区别，以及 MCP 本身缺少安全模型。这些是观点和担忧，不是已验证的付费需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/docs/integrations/fastapi">FastAPI FastMCP - FastMCP</a></li>
<li><a href="https://cryptorank.io/news/feed/50775-five-mcp-authentication-mechanisms-shipped-in-two-weeks-the-pattern">Five MCP Authentication Mechanisms Shipped in... | CryptoRank.io</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/five-mcp-authentication-mechanisms-shipped-102826736.html">Five MCP Authentication Mechanisms Shipped in Two Weeks – the...</a></li>
<li><a href="https://obot.ai/resources/learning-center/mcp-authentication/">How MCP Authentication Works: Authorization, OAuth &amp; Security</a></li>

</ul>
</details>

**标签**: `#MCP`, `#FastAPI`, `#生态更新`, `#API安全`, `#间接机会`

---

<a id="item-ai-opportunity-2"></a>
### [AI 媒体 2026 趋势综述](https://latent.space/p/ai-media-2026/) ⭐️ 5.0/10

这是 Latent Space 于 2026 年 12 月 28 日发布的一篇年度综述，作者 Meg Tanaka，盘点 AI 生成媒体在娱乐与互动世界领域的进展。文中给出的具体事实包括：付费微短剧应用 Q3 观看量前 20 的作品中有 18 部为 AI 生成；Netflix 以报道的 5.87 亿美元收购 Ben Affleck 的 16 人公司 InterPositive；AMD 以 82 亿美元收购 World Labs；Higgsfield 发布据称制作成本 50 万美元的 95 分钟 AI 电影《Hell Grind》。文章本身是趋势盘点，不是产品发布，也没有披露个人创作者的收入、获客成本或可复制的变现路径。

rss · Latent Space · 12月28日 15:00

**「为什么是现在」** 文中给出的时间线是：ByteDance 的 Seedance 2.0 在 2 月发布后，中国工作室迅速扩大 AI 视频产能，海外 16 个头部微短剧应用的 AI 生成新片占比从 Q1 的 3% 升到 Q3 的 67%，中国 1 至 8 月为 91%；同时 Suno 在 2026 年推出基于 MiniMax 模型的 Visuals 音乐视频工具，Kling 从 2.6 的原生音频短片演进到 4.5 预览版。也就是说，短剧和音乐视频这两类格式的生成工具链在 2026 年内已经可用。窗口能持续多久，现有材料无法判断。

**「能不能做成产品」** 从文中证据看，个人或两三人团队最现实的切入点是给微短剧和音乐视频团队做生产工具，而不是自己做内容平台：目标用户是已经在批量出片的中小短剧工作室和独立音乐人，他们的问题是跨模型的一致性、批量出片和素材管理。MVP 可以是一个把 Seedance、Kling、Nano Banana 等模型串起来的批量生成与一致性管理工具，按生成量或席位订阅收费，两三人团队数月内可做出可用版本。做内容平台本身不现实：文中显示头部位置已被大厂和资本占据，且 Spotify 在 10 月已从推荐中移除超过 5000 万条低质 AI 内容、Bandcamp 直接禁止大量 AI 生成音乐，分发端在收紧。

**「能不能接单做服务」** 文中没有出现任何个人或小团队接单、外包或培训的需求信号，也没有提到招聘、社群提问或客户询价。唯一可推断的服务方向是帮短剧工作室做模型选型与流水线搭建，但这是基于文中“中国工作室迅速扩大产能”的推测，不是材料里的事实。

**「钱在哪一边」** 公开材料里能确认的钱都在大公司一侧：Netflix 报道的 5.87 亿美元收购、AMD 82 亿美元收购 World Labs、Black Forest Labs 九位数收购 mimic robotics，以及 Higgsfield 自报的 50 万美元电影成本。平台侧的动作是收紧而非分成：Deezer 11 月每天收到约 9 万首全 AI 生成曲目并已将其排除出算法推荐，Spotify 推出 AI Credits 与 AI Persona 标识，Apple Music 引入 AI 透明度标签。个人创作者的收入、定价和付费客户数，文中未披露。

**「风险」** 最直接的风险是分发端封堵：Spotify 已移除 5000 万条以上低质 AI 内容并默认不推荐 AI 身份艺人，Bandcamp 直接禁止大量 AI 生成音乐，Deezer 每天过滤约 9 万首 AI 曲目，靠平台流量变现的路径随时可能被切断。其次是模型层竞争集中在可编辑性、速度和一致性，大厂每几个月迭代一次，小工具容易被官方功能覆盖。

**标签**: `#AI生成媒体`, `#娱乐内容`, `#行业趋势`, `#微短剧`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-3"></a>
### [三大行网络安全预算拟增](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 5.0/10

路透社 12 月 28 日援引三名知情人士称，工商银行、农业银行和建设银行计划把 2027 年网络安全预算提高约 10% 至 15%，投向系统升级、安全管控和抗量子加密试点；其中一家银行计划增加约 15%，而今年增幅不到 5%。报道同时提到，一家国有大行改用抗量子密码每年可能花费逾 5000 万元，自 10 月以来至少四家银行发布相关采购信息，包括民生银行和苏州银行。目前这是预算计划与采购意向层面的信息，具体中标金额和供应商名单未披露。

telegram · zaihuapd · 12月28日 12:09

**「为什么是现在」** 报道给出的直接触发因素是 AI 辅助的黑客攻击和加密系统改造需求，预算增幅从今年不到 5% 提高到 2027 年约 10% 至 15%，且 10 月以来已出现至少四家银行的抗量子密码采购信息，说明采购动作已经开始。时间窗口无法从现有材料判断，报道未说明预算何时落地、采购周期多长。

**「产品机会」** 个人或两三人团队做不成直接面向银行的核心安全产品：单家国有大行抗量子密码改造年成本可达 5000 万元以上，且银行采购通常要求资质、合规和长期交付能力，这些是个人团队卡住的地方。可考虑的间接方向是给安全厂商或集成商做工具链，例如抗量子算法迁移的代码扫描与资产盘点脚本、密码算法使用情况清点工具、合规测评辅助工具，目标用户是承接银行项目的安全厂商和咨询方，按年订阅或按项目授权收费；MVP 可在数周内做出，但付费方是否愿意为这类小工具单独付费，公开材料没有证据。

**「服务机会」** 有服务需求的迹象来自采购信息本身：至少四家银行在 10 月以来发布抗量子密码相关采购，说明银行侧存在评估、改造和测评类工作。可能买单的是安全厂商、集成商和咨询公司，交付物是分包实施、密码资产盘点、迁移方案咨询或测评辅助，而不是直接对银行签约。现有材料未披露这些采购的具体内容和中标方，个人能接到哪一层分包、需求从哪些渠道流出，均无法确认。

**「钱在哪一边」** 付费方明确是国有大行和股份行：报道称三大行 2027 年网络安全预算拟增约 10% 至 15%，一家国有大行抗量子密码改造年成本可能超过 5000 万元，民生银行、苏州银行等至少四家银行已发布相关采购信息。以上均为路透社援引知情人士的说法，具体中标金额、供应商名单和合同条款公开材料未披露。

**「风险」** 预算计划可能调整，报道本身是知情人士说法而非银行公告；即使预算落地，采购大概率集中在有资质的大型安全厂商，个人团队能分到的分包份额和价格都不确定。抗量子密码标准与监管要求若在 2027 年前变化，围绕现有方案做的工具可能很快过时。

**标签**: `#网络安全`, `#抗量子密码`, `#政企采购`, `#金融科技`, `#间接机会`

---