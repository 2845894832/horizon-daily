---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 28 items, 2 important content pieces were selected

---

**AI Opportunity Radar**
1. [谷歌 Workspace 转向 MCP 接入](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [Ming-Image-0.2-Design 开源](#item-ai-opportunity-2) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [谷歌 Workspace 转向 MCP 接入](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 5.0/10

据 The Information 报道，谷歌要求开发者从明年 2 月起让 AI 代理通过 MCP 服务器接入 Gmail 等 Workspace 应用，不再直接调用 REST API。新规覆盖整个 Workspace 系列，AI 代理读取用户邮件、文档的入口改到谷歌的 MCP 服务器上。报道称消息传出后开发者中出现明显反对声音。目前处于规则公布、尚未生效的阶段，MCP 服务器的具体能力边界与限制在现有材料中未披露。

telegram · zaihuapd · Nov 29, 03:00

**「Why now」** Google made its Workspace MCP servers and Workspace CLI generally available on November 24, 2026, and set February 1, 2027 as the date AI agents must stop calling Workspace REST APIs directly \(tool-1-2, tool-1-1\). That leaves roughly ten weeks for admins and engineers to migrate, which is the concrete window for any adaptation or migration work \(tool-1-1\). The Information reports the change has already drawn backlash from business customers and developers who say it complicates building agents on Workspace data \(tool-1-3\).

**「产品机会」** 目标用户是已用 REST API 接入 Workspace 的 AI 代理开发者和小团队。他们面临的麻烦是：现有集成需要在明年 2 月前迁移到 MCP，而迁移涉及鉴权、工具定义和调用路径的改写。MVP 可以是一个迁移检查与代码转换工具：扫描现有 REST 调用、映射到对应的 MCP 工具、生成适配层代码，再配一份迁移清单。收费可按订阅或一次性脚本买断。两三人小团队在规则细节公开后数周内可做出可用版本。风险在于谷歌 MCP 服务器的接口规范尚未在材料中给出，产品形态只能等规范落地后确定；如果谷歌自己提供官方迁移工具，这个空间会被压缩。

**「服务机会」** 可能买单的是已经在生产环境用 Workspace REST API 做 AI 代理集成的中小团队和企业 IT 部门，交付物是迁移评估、MCP 适配改造和上线后的联调支持。需求来源目前只能从报道提到的开发者反对声音推断，现有材料没有招聘信息、社群提问或采购迹象，因此服务需求的真实规模无法判断。

**「Money side」** No pricing, revenue, paid-customer counts, or procurement signals tied to this MCP migration appear in the source or tool results. The only concrete commercial-adjacent facts are platform-side: Google made its eight Workspace MCP servers generally available on 24 November and added a new clause to its API terms \(tool-2-2\), and from 11 November 2026 the MCP servers will reject requests from OAuth clients not marked as agentic \(tool-2-1\). Whether developers or businesses will pay third parties for migration help is not disclosed; the source only notes developer pushback, not willingness to pay.

**「风险」** 最直接的风险是谷歌可能自行提供官方迁移工具或兼容层，使第三方适配工具失去价值；其次是 MCP 服务器在能力或权限上比 REST API 更受限，导致部分现有集成根本无法平移到新入口。

<details><summary>References</summary>
<ul>
<li><a href="https://www.beri.net/article/google-workspace-mcp-servers-ga-agents-must-use-mcp-february-1-2027-rest-api-standard-tier-quotas-scaled-tier-billing-april-2027-admin-api-controls">Workspace Agents on REST Get Standard Quotas, Google Says</a></li>
<li><a href="https://www.unite.ai/google-requires-workspace-ai-agents-to-use-managed-interfaces/">Google Requires Workspace AI Agents to Use Managed ...</a></li>
<li><a href="https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps">Google Tightens Its Grip on Gmail Data — The Information</a></li>
<li><a href="https://developers.google.com/workspace/release-notes">Google Workspace developer release notes | Google for Developers</a></li>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>

</ul>
</details>

**Tags**: `#MCP`, `#Google Workspace`, `#平台规则变更`, `#AI 代理集成`, `#生态信息`

---

<a id="item-ai-opportunity-2"></a>
### [Ming-Image-0.2-Design 开源](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 5.0/10

Ant Group&\#x27;s inclusionAI released Ming-Image-0.2-Design, a 6B-parameter visual design model, under the MIT license. The update claims improvements in complex composition, lighting, and text rendering, targeting e-commerce hero images, UI mockups, and interior renderings. The source says it ranked first among open-weight models on Artificial Analysis&\#x27;s text-to-image leaderboard with 1095 Elo, but that is a preliminary evaluation and a vendor-side claim, not independent commercial evidence. A companion layer-separation model that splits people into separate layers is said to be open-sourced next week.

telegram · zaihuapd · Nov 29, 13:08

**「Why now」** The window here is set by the model&\#x27;s release and its stated roadmap, not by a proven demand shift. Ming-Image-0.2-Design was published on Hugging Face by inclusionAI on 2026-11-25 under MIT, and the source says a companion layer-decomposition model is planned for open-sourcing the following week — that second release is the concrete near-term trigger, since editable layers are what turn raw image generation into a usable design workflow. The model ranks first among open-weight models on Artificial Analysis but only 24th overall \(per ChooseAI\), so the &quot;leading open model&quot; framing is a leaderboard position, not evidence that buyers are switching. No material in the source or tool results shows a cost drop, platform opening, or customer purchasing change, so the length of this window cannot be judged from available evidence.

**「能不能做成产品」** The technical barrier is low: MIT license, 6B parameters, runnable locally or on rented GPUs, no special qualifications needed. A plausible MVP is a batch e-commerce image generator for small merchants or a UI-mockup drafting tool, charging a subscription or per-image fee. But the source contains no evidence of who pays, at what price, or whether demand exists, so the real work is validating willingness to pay, not building the model wrapper. A solo developer or two-to-three-person team could ship a thin tool in weeks; whether it earns anything is unverified.

**「能不能接单」** No service demand is visible in the supplied material: no comments, job posts, or community questions indicate buyers. In theory, e-commerce teams or design studios might pay for deployment, integration, or batch-generation workflows, but that is speculation, not evidence. Treat this as unproven until actual inquiries appear.

**「Money side」** The source discloses no pricing, revenue, paying customers, or commercial terms for Ming-Image-0.2-Design; it is an MIT-licensed open-weights release, so the model itself generates no direct revenue for Ant Group. The only quantitative claim is the 1095 Elo on Artificial Analysis&\#x27;s text-to-image leaderboard, which the source describes as a preliminary evaluation and a vendor-side &quot;top open-weights&quot; claim rather than independent commercial evidence. External leaderboard pages confirm Elo is derived from blind pairwise human preference votes and note that Elo does not capture willingness to pay, so it cannot be read as demand. Where money actually sits — buyers of e-commerce image generation, UI mockup tooling, or layer-separation workflows — is not evidenced in the supplied material.

**「风险」** The main risk is commoditization: a free MIT-licensed model with strong benchmark claims invites many identical wrappers, and larger platforms could bundle similar generation for free. The 1095 Elo figure is a preliminary leaderboard result and may not hold up, so product positioning built on &\#x27;best open model&\#x27; is fragile.

<details><summary>References</summary>
<ul>
<li><a href="https://lumeta.ai/zh/news/ming-image-0-2-%E8%9A%82%E8%9A%81%E9%9B%86%E5%9B%A2-%E5%BC%80%E6%BA%90-%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%9E%8B">Ming-Image 0.2：蚂蚁集团免费设计模型领跑开源权重 | Lumeta</a></li>
<li><a href="https://github.com/inclusionAI/Ming-Image/tree/main">GitHub - inclusionAI/Ming-Image</a></li>
<li><a href="https://www.chooseai.io/news/8326/">蚂蚁开源 Ming-Image-0.2-Design-ChooseAI工具导航</a></li>
<li><a href="https://artificialanalysis.ai/image/leaderboard/text-to-image">AA- Image -T2I v2.1 Leaderboard - Top AI Image ... | Artificial Analysis</a></li>
<li><a href="https://flami.pro/en/blog/lmarena-text-to-image-leaderboard">LMArena text - to - image leaderboard : 80 models ranked | Flami</a></li>

</ul>
</details>

**Tags**: `#开源模型`, `#视觉设计生成`, `#电商素材`, `#MIT许可`, `#能力更新`

---