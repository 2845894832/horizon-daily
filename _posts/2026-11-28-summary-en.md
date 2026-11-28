---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 35 items, 3 important content pieces were selected

---

**AI Opportunity Radar**
1. [编程数据市场情报](#item-ai-opportunity-1) ⭐️ 6.0/10
2. [Gmail 停用 Send as 的迁移窗口](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [代码生成图像的可编辑优势](#item-ai-opportunity-3) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [编程数据市场情报](https://latent.space/p/ainews-inside-the-exploding-coding-data-market/) ⭐️ 6.0/10

这是 Latent Space 旗下 AINews 在 2026 年 11 月 28 日发布的一期新闻汇总，主线是编程训练数据市场。文中转述称，多家成立约一年的初创公司通过为前沿实验室提供数据合同，年收入约 1 亿美元，但没有点名公司，也没有独立证据。配套内容是 swyx 对 G2i CEO Gabe Greenberg 的访谈，讲实验室如何设计任务、挑选种子数据、构建验证器，以及何时为独家数据付溢价。G2i 自称从 1500 万美元做到预计约 1 亿美元且未拿 VC，这属于受访方自述。

rss · Latent Space · Nov 28, 03:45

**「Why now」** The timing signal here is a market-structure shift rather than a new model capability: the source reports multiple roughly one-year-old startups each earning about $100M/year in data contracts for frontier labs, and the G2i interview describes labs paying a few million dollars just to pilot a data vendor. Gabe Greenberg also names the next training-data markets as CAD, mechanical engineering, and chip design, which suggests the coding-data window is already crowded and adjacent verticals are the opening. The source gives no dates, pricing, or buyer names, so how long this window stays open cannot be judged from the available material.

**「能不能做成产品」** 直接做“卖训练数据给前沿实验室”对个人开发者基本不成立：需要成规模的资深工程师池、任务设计能力和验证器工程，且买家是少数几家实验室，销售周期以百万美元级试点起步。更现实的小切口是给做数据业务的中小团队或企业 AI 团队做工具：任务模板与种子数据管理、验证器/评分脚本的搭建与回归测试、数据质量看板。MVP 可以是一个“任务+验证器”脚手架，支持定义任务、跑候选模型、自动打分并出报告，两三人约 1-2 个月可出可用版本。收费按订阅（每团队每月）或按项目一次性交付脚本。前提是能接触到已有数据业务的团队，否则获客是主要障碍。

**「能不能接单」** 有服务需求的迹象来自访谈内容本身：实验室会先花几百万美元做小规模试点来筛选数据供应商，说明“帮客户把数据业务跑起来”的中间环节存在。可交付的服务包括：为想进入该市场的团队设计任务与验证器、搭建评测流水线、培训工程师做 agentic 任务设计。客户类型更可能是已有工程团队、想接实验室订单的中小型数据公司，而不是个人。但条目没有披露这类需求的具体来源（招聘、社群提问、评论区），因此只能算方向性判断，不能当作已验证的订单来源。

**「Where the money is」** The only revenue figure in the item is the author&\#x27;s unsourced aside that multiple roughly one-year-old startups each make about $100M/year in data contracts for frontier labs; no company is named and no independent evidence is given. The episode&\#x27;s own show notes make a specific, attributable claim about the vendor side: G2i went from $15M to a projected ~$100M without VC, and a frontier lab may spend a few million dollars just to pilot a data vendor. G2i is also a sponsor and co-organizer of AI Engineer CODE, so these figures are self-reported by the vendor rather than independently verified. Public materials do not disclose per-task pricing, contract terms, or named buyers; the episode only says tasks are priced by average handling time \(AHT\) for work taking a day to two weeks.

**「风险」** 最大风险是这条信息本身证据薄弱：约 1 亿美元年收入的说法来自作者转述，未点名公司也无独立核实，市场规模的判断可能被高估。其次是买方高度集中，少数实验室的采购策略（自建团队、买共享数据压价）变化会直接压缩供应商空间；访谈里也提到实验室有时会买和对手相同的数据集，说明独家溢价并不稳定。

**「评论区」** 该条目没有附带社区评论，无法提供实战反馈。

<details><summary>References</summary>
<ul>
<li><a href="https://todayforai.com/en/story/story-fb2f0e7c-ada">Inside the Booming Coding Data Market Worth $100M a Year</a></li>
<li><a href="https://latent.space/p/ainews-inside-the-exploding-coding-data-market/">Inside the exploding Coding Data Market — Latent Space</a></li>
<li><a href="https://www.teapawt.org/gabegreenberg">Gabe Greenberg (@gabegreenberg) | teapawt</a></li>
<li><a href="https://github.com/gabegreenberg">gabegreenberg ( Gabe Greenberg ) · GitHub</a></li>
<li><a href="https://www.crunchbase.com/person/gabe-greenberg-91c3">Gabe Greenberg - CEO and Founder... - Crunchbase Person Profile</a></li>

</ul>
</details>

**Tags**: `#训练数据市场`, `#编程数据`, `#数据标注/验证器`, `#生态情报`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-2"></a>
### [Gmail 停用 Send as 的迁移窗口](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 5.0/10

Google 官方支持页面（社区评论中给出的链接）称，从 2027 年 1 月起，Gmail 网页版和移动端将不再支持从第三方邮箱地址发送邮件，即“Send as”功能终止；Gmail 到 Gmail 的别名不受影响。该消息由一篇博客文章传播，评论者指出该文由 LLM 生成，并直接引用了官方公告。目前这是已公布的平台政策变更，不是产品发布，也没有任何付费或用户规模数据。

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**「Why now」** Google&\#x27;s own support page confirms that sending from third-party addresses via Gmail&\#x27;s &quot;Send as&quot; ends in January 2027, and secondary write-ups from September and November 2026 describe the same cutoff alongside the end of Gmailify and POP fetching. That leaves roughly a two-month window before the deadline, which is when affected users are most likely to look for migration help. One commenter notes Google announced a similar shutdown about a year earlier and then delayed it after pushback, so the deadline could slip again — the window is real but not guaranteed.

**「能不能做成产品」** 目标用户是那些用 Gmail 收发自有域名邮件、依赖“Send as”的个人和小团队。他们真正要解决的是：在截止日期前把发信迁到别处，同时不丢失收件习惯。MVP 可以是一个迁移向导：检查现有 Send as 配置、生成 DNS/SPF/DKIM/DMARC 记录、对接一个 SMTP 中继或托管邮箱，并给出回滚步骤。收费可以是一次性迁移脚本（低价买断）或中继/托管月订阅。两三人小团队做向导加文档大约数周可出，但中继和托管本身是红海，且需要长期运维与信誉管理，个人开发者更适合做迁移工具而非自建邮件基础设施。

**「能不能接单」** 有服务需求的迹象，但只在评论层面：有人提到家里用自定义域名转发进 Gmail 的配置几个月前就坏了，只能另接 SMTP 服务补 DKIM；也有人询问非美国托管的替代邮箱。这类客户是小型团队和家庭域名用户，交付物是域名邮件迁移、DNS 配置、SMTP 中继接入和一次培训。需求来源目前是论坛评论和迁移截止日期前的咨询，没有招聘或采购信号，规模无法从现有材料判断。

**「Money side」** No pricing, revenue, customer counts, or paid-conversion data appear in the source item or the supplied search results; the source is a blog post that commenters say is LLM-generated, and the linked pages are migration guides from email vendors. The only commercial signal is indirect: SMTP relay and email-hosting vendors \(SMTP2GO, and the guide sites themselves\) are publishing migration content aimed at affected Gmail users, which suggests they see the change as a lead-generation moment, but no vendor disclosed how much revenue or how many customers this drives. Whether anyone pays for a dedicated migration tool remains unverified.

**「风险」** 最大风险是 Google 再次推迟或缩小范围：评论者称上一次原定今年 1 月 1 日关闭，因反弹而延期，所以 2027 年 1 月这个日期本身不确定。其次是迁移需求集中在截止日前的一小段时间，窗口过后工具价值迅速衰减；同时 Fastmail、Proton 等成熟托管商已覆盖大部分迁移场景。

**「评论区实战信息」** 有用户报告自定义域名转发进 Gmail 的链路此前已出问题，需外接 SMTP 服务补 DKIM，说明部分迁移已在自发发生；另有人指出 Google 上次在截止前几个月才公告、随后延期，对这次是否执行持怀疑。这些是个人经验与推测，不是官方确认。

<details><summary>References</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://smtpedia.com/gmail-send-as-third-party-shutdown-2027/">Gmail Ends &quot;Send As&quot; for Third-Party Addresses in January 2027</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://www.smtp2go.com/blog/gmail-send-mail-as-ending/">Gmail &quot;Send mail as&quot; Ends January 2027: How to Keep Sending ...</a></li>
<li><a href="https://smtpedia.com/gmail-send-as-third-party-shutdown-2027/">Gmail Ends &quot;Send As&quot; for Third-Party Addresses in January 2027</a></li>

</ul>
</details>

**Tags**: `#email-infrastructure`, `#gmail-migration`, `#smtp-relay`, `#ecosystem-shift`, `#indirect-opportunity`

---

<a id="item-ai-opportunity-3"></a>
### [代码生成图像的可编辑优势](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 5.0/10

Simon Willison 在 2026 年 11 月 28 日的博客文章中提出一个观察：2026 年下半年发布的前沿 LLM（他点名 Gemini 4 Neon、Claude Opus 5.5、GPT-6 Astra）在视觉推理和设计上明显强于前代，让它们写代码生成 SVG、HTML/CSS、Canvas、Blender 脚本、WebGPU shader 或 PDF，比用专用图像模型出图更实用。他用 Gemini 4 Neon 在 AI Studio 里迭代生成了一张 Kakapo 保护项目的 1970 年代风格 SVG 海报，过程中需要多轮修正文字溢出和写实度，最终成品可在 Inkscape、Illustrator 或 Boxy SVG 里直接编辑。这是个人博客的能力趋势观察，不是产品发布，没有披露任何收入、客户或定价。

rss · Simon Willison · Nov 28, 17:45

**「为什么是现在」** 文章给出的时间依据是 2026 年下半年这一批模型在视觉推理上的跃升，以及编码代理环境让模型能执行代码产出文件，而不只是吐 token。作者还提到 vibe game development 近期爆发，原因正是这些模型能靠写代码做出够用的 3D 模型、贴图和 sprite。窗口能持续多久，公开材料无法判断——如果下一代专用图像模型补上图层级编辑能力，这个差异会缩小。

**「能不能做成产品」** 可以做，但要做窄。目标用户是需要反复改稿的人：做演示文稿的职场用户、要出信息图的分析师、做游戏原型的小团队、需要品牌物料但请不起设计师的小商家。他们现在的麻烦是图像模型出的图改一个字就要重抽，细节放大有瑕疵，文字排版不可控。MVP 可以是一个“生成即源码”的编辑器：输入需求，模型产出 SVG/HTML，右侧实时渲染，用户点选元素直接改文字、颜色、位置，再让模型基于当前代码继续改。收费走订阅（按月出图/导出额度）或一次性买断的桌面脚本。两三人小团队，前端加一个会调模型 API 的后端，几周到两个月能出可用版本；难点不在生成，在渲染预览、元素选中和版本对比这些工程细节。做不成大平台，因为不掌握模型本身。

**「能不能接单」** 有服务空间但需求证据不足。可能的客户是需要批量产出可编辑物料的企业市场/运营团队，交付物是定制生成流水线（接他们的品牌规范，输出可编辑 SVG 模板）、内部工具部署或团队培训。文章本身没有提供任何客户询价、招聘或社群求购的迹象，所以这类需求现在从哪来无法从材料判断，只能靠自己去设计社群和中小企业群里验证。

**「钱在哪一边」** 公开材料未披露具体商业数据。文章唯一沾边商业的表述是作者的个人判断：企业合同里图像生成曾被视为必备功能，而 Claude Design 现在以代码驱动图像为基础提供设计系统平台——这是厂商产品描述，不是收入或付费客户证据。

**「风险」** 最大风险是专用图像模型补上结构化控制能力：文章更新里已提到 Ideogram 4.0 声称支持通过 JSON 提示做 bounding-box 布局控制，一旦图层级编辑成为图像模型标配，“可编辑”这个卖点就被抹平。其次是同质化——任何能调 API 的人都能做出类似的生成加编辑工具。

**Tags**: `#LLM能力趋势`, `#代码生成图像`, `#SVG/可编辑设计`, `#生态信息`, `#间接机会`

---