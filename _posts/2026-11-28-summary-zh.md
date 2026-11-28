---
layout: default
title: "Horizon Summary: 2026-11-28 (ZH)"
date: 2026-11-28
lang: zh
---

> 从 35 条内容中筛选出 3 条重要资讯。

---

**AI 变现雷达**
1. [编程数据市场情报](#item-ai-opportunity-1) ⭐️ 6.0/10
2. [Gmail 停用第三方发信](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [代码生成图像更实用](#item-ai-opportunity-3) ⭐️ 5.0/10

---

## AI 变现雷达

<a id="item-ai-opportunity-1"></a>
### [编程数据市场情报](https://latent.space/p/ainews-inside-the-exploding-coding-data-market/) ⭐️ 6.0/10

这是 Latent Space 旗下 AINews 的一期新闻汇总（覆盖 2026 年 11 月 25–27 日），核心引子是：多家成立约一年的初创公司通过为前沿实验室提供数据合同，年收入约 1 亿美元。该说法由作者转述，未点名公司，也无独立证据。配套内容是 G2i 创始人 Gabe Greenberg 的访谈，讲前沿实验室如何采购训练数据、如何设计任务与验证器。条目本身是生态情报，不是可立即执行的机会。

rss · Latent Space · 11月28日 03:45

**「为什么是现在」** 这条信号的时间点来自 2026 年 11 月底的 AINews 汇总：文中称多家成立约一年的初创公司靠给前沿实验室供数据合同做到约 1 亿美元/年，同一周 G2i CEO Gabe Greenberg 在 AI Engineer CODE 的访谈被放出，讲清了任务设计、种子数据选择和验证器构建的流程。也就是说，市场规模的传闻和“怎么做”的方法论同时出现，对个人开发者来说，可复用的信息是后者。但这条说法来自作者转述，没有点名公司、没有独立证据，公开材料也未披露具体买家、定价和合同条款，因此无法判断这个窗口还能持续多久。

**「能不能做成产品」** 对个人开发者来说，直接做“卖训练数据给前沿实验室”基本做不成：访谈里提到实验室光试点一个数据供应商就可能花几百万美元，且要求资深工程师设计任务、挑选种子数据、构建验证器，这是人力密集+信任门槛的生意，不是两三人几周能起量的。可考虑的窄切口是工具侧：给做数据生意的团队做任务管理/验证器编排/评分流水线的小工具，MVP 是“任务模板 + 自动评分 + 交付物打包”，按席位订阅收费。但本条没有披露这类工具是否已有人付费，需求属于推测，需先找 3–5 个数据供应商验证再动手。

**「能不能接单」** 有间接迹象但无直接需求证据。访谈提到 G2i 从 6000 名工程师的众包项目转向 staff 级专家，以及“任务要比模型当前能力略难一点”“太难就变成评测题”，说明市场在为资深工程师的任务设计与验证器构建付费。个人可切入的是给中小数据供应商做验证器开发、评测集构建、任务难度校准这类外包，交付物是脚本+评分标准+报告。但本条没有出现具体招聘、社群求助或客户线索，获客路径需自行验证。

**「钱在哪一边」** 节目给出的唯一具体商业数字是 G2i 自身：从 1500 万美元增长到预计约 1 亿美元，且没有拿 VC 融资——这是创始人 Gabe Greenberg 在节目中的自述，属于官方宣称，没有独立财务证据。节目还提到前沿实验室可能为试点一个数据供应商花几百万美元，以及按平均处理时长（AHT）给耗时一两天到两周的任务定价，但都没有给出具体单价或合同条款。公开材料未披露具体买家名单、单笔合同金额或付费客户数。

**「风险」** 最大风险是信息本身不可靠：1 亿美元年收入的说法无点名公司、无独立证据，若市场实际集中在少数几家有工程团队的公司手里，个人切入的工具或服务需求可能不存在。其次是前沿实验室自建数据团队（访谈专门讨论了何时该 in-house），会压缩外部供应商空间。

**「评论区」** 本条无社区评论。访谈中值得记的实战信息：实验室会为独家数据付溢价、为共享数据要折扣；闲置 GPU 会推动实验室直接买现成数据；按平均处理时长（AHT）给耗时一天到两周的任务定价。这些是受访者说法，非独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://todayforai.com/en/story/story-fb2f0e7c-ada">Inside the Booming Coding Data Market Worth $100M a Year</a></li>
<li><a href="https://latent.space/p/ainews-inside-the-exploding-coding-data-market/">Inside the exploding Coding Data Market — Latent Space</a></li>
<li><a href="https://www.teapawt.org/gabegreenberg">Gabe Greenberg (@gabegreenberg) | teapawt</a></li>
<li><a href="https://github.com/gabegreenberg">gabegreenberg ( Gabe Greenberg ) · GitHub</a></li>
<li><a href="https://www.crunchbase.com/person/gabe-greenberg-91c3">Gabe Greenberg - CEO and Founder... - Crunchbase Person Profile</a></li>

</ul>
</details>

**标签**: `#训练数据市场`, `#编程数据`, `#数据标注/验证器`, `#生态情报`, `#变现路径不清晰`

---

<a id="item-ai-opportunity-2"></a>
### [Gmail 停用第三方发信](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 5.0/10

Google 官方支持页面宣布，从 2027 年 1 月起，Gmail 网页版和移动端将不再支持从第三方邮箱地址“Send as”发信，Gmail 到 Gmail 的别名不受影响。这条消息由一篇博客文章传播，评论区指出该文由 LLM 生成，并给出了官方公告链接。目前只是功能下线公告，没有配套的迁移工具、定价或商业数据。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「为什么是现在」** Google 官方支持页已确认，从 2027 年 1 月起停止在 Gmail 网页版和移动端用第三方地址发信（“Send as”），Gmail 到 Gmail 的别名不受影响。第三方报道给出的时间线是 2026 年 11 月前后开始提醒、2027 年 1 月生效，也就是说留给用户迁移的窗口只有几个月。评论区有人提到，Google 大约一年前就曾计划在当年 1 月 1 日关闭该功能，后来因反弹推迟，因此这次是否按期执行仍有不确定性，窗口长度无法从现有材料确定。

**「产品机会」** 目标用户是用 Gmail 代收代发自定义域名邮件的个人和小团队，他们的麻烦是：2027 年后无法在 Gmail 里以自己域名地址发信，需要换到别的客户端或 SMTP 中继。MVP 可以是一个“检测 + 迁移”小工具：扫描用户 Gmail 里的 Send as 配置，生成迁移清单，并引导到 Fastmail、Proton 或自建 SMTP 中继。收费可以是一次性脚本或低价订阅。两三人小团队几周内能做出检测和引导部分，但真正的托管和发信能力依赖第三方服务，自己做不了邮件基础设施。

**「服务机会」** 可能买单的是有自定义域名、依赖 Gmail 代发的中小团队和家庭用户。交付物是迁移配置服务：帮他们把域名邮箱迁到 Fastmail 或自建 SMTP，并配好 DKIM/SPF。需求迹象来自评论区：有人已经在用独立 SMTP 服务补 DKIM，有人主动问非美国托管的替代方案。这类需求目前是零散的个人咨询，没有看到成规模的企业采购信号。

**「钱在哪一边」** 公开材料未披露具体商业数据：Google 官方公告只说明 2027 年 1 月起停止第三方地址的 Send as，没有定价、付费用户数或收入信息。可观察到的商业动作来自 SMTP 服务商——SMTP2GO、smtpedia 等在 2026 年 11 月前后发布迁移指南，属于内容获客而非成交证据，无法据此判断付费转化。评论区有人提到已改用独立 SMTP 服务叠加 DKIM，说明存在真实付费替代路径，但具体客单价与规模未披露。

**「风险」** Google 曾在约一年前计划过同样的下线，后来推迟，这次也可能再次延期或调整范围，围绕固定日期的产品可能落空。另外 Fastmail、Proton 等成熟服务已经覆盖迁移需求，个人工具容易被免费功能或平台自带迁移向导覆盖。

**「评论区实战信息」** 有用户反馈，自定义域名转发进 Gmail 的链路几个月前就出过问题，最后靠独立 SMTP 服务补 DKIM 才恢复，说明迁移不是点一下就能完成。也有人提到 Google 上次宣布后因反弹而推迟，对这次是否执行持怀疑态度。这些是个人经验，不是官方确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://smtpedia.com/gmail-send-as-third-party-shutdown-2027/">Gmail Ends &quot;Send As&quot; for Third-Party Addresses in January 2027</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://www.smtp2go.com/blog/gmail-send-mail-as-ending/">Gmail &quot;Send mail as&quot; Ends January 2027: How to Keep Sending ...</a></li>
<li><a href="https://smtpedia.com/gmail-send-as-third-party-shutdown-2027/">Gmail Ends &quot;Send As&quot; for Third-Party Addresses in January 2027</a></li>

</ul>
</details>

**标签**: `#email-infrastructure`, `#gmail-migration`, `#smtp-relay`, `#ecosystem-shift`, `#indirect-opportunity`

---

<a id="item-ai-opportunity-3"></a>
### [代码生成图像更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 5.0/10

Simon Willison 在 2026 年 11 月 28 日的博客中提出一个观察：2026 年下半年发布的前沿 LLM（他举例 Gemini 4 Neon、Claude Opus 5.5、GPT-6 Astra）在视觉推理和设计上明显变强，让文本模型直接写 SVG、HTML/CSS、Canvas、Blender 脚本、WebGPU shader 或 PDF 来生成图像，比专用图像模型更实用。他用 Gemini 4 Neon 在 AI Studio 里迭代生成了一张 Kakapo 保护项目的 1970 年代风格 SVG 海报，过程中需要手动指出文字溢出、要求搜索参考图，最终结果可编辑、数字经他核对正确。这是个人博客的能力趋势观察，不是产品发布，也没有任何商业数据。

rss · Simon Willison · 11月28日 17:45

**「为什么是现在」** 作者把时间点定在 2026 年下半年，理由是这一批模型在视觉推理和设计上比前代强，且能接入编码代理环境执行代码产出图像文件。他同时承认专用图像模型在近 15 个月也有进步（Nano Banana、ChatGPT Images 能多轮编辑并保持细节），但仍有细节放大后出现瑕疵、文字不走真实字体系统、无法直接操作单个图层的问题。窗口能持续多久，公开材料无法判断。

**「能不能做成产品」** 可以做，但方向要窄。目标用户是需要可编辑产物的非设计岗：做内部汇报的人、需要图表和示意图的技术写作者、独立游戏开发者、要批量出海报或 UI 稿的小团队。MVP 可以是一个把提示词转成可编辑 SVG/HTML 文件并带图层编辑器的工具，核心卖点是产物能进 Inkscape、Illustrator 或直接改代码，而不是再生成一张位图。收费按订阅或按生成次数都行，两三人小团队做出可用版本的门槛不高，因为底层能力来自现成模型 API。风险在于这层价值很容易被模型厂商的聊天界面直接覆盖，所以差异化必须落在编辑体验、模板库和批量工作流上，而不是生成质量本身。

**「能不能接单」** 有服务空间但证据不足。可能的客户是需要把现有设计流程改成代码化产物的团队，交付物是工作流搭建、提示词与模板定制、给设计或市场团队做培训。文章本身没有提到任何客户询单、招聘或社群需求，所以这类需求现在从哪来无法从材料判断，只能算推测。

**「钱在哪一边」** 公开材料未披露具体商业数据。文章唯一沾边商业的表述是作者的个人判断：企业市场仍以 PowerPoint 为主，所以大厂把图像生成当作企业合同的预期功能，Anthropic 靠 Claude Design 这个围绕代码生成图像的设计系统平台补上了这块。这是作者观点，不是收入或客户数据。

**「风险」** 最直接的风险是模型厂商把这条路径收进自家产品：Claude Design 已经是围绕代码生成图像的设计系统平台，Google 和 OpenAI 的聊天界面也在做同类事，独立工具很容易被免费功能覆盖。另外作者自己也指出专用图像模型在持续补短板（如 Ideogram 4.0 声称支持 JSON 结构化布局控制），可编辑性这个差异点可能被缩小。

**标签**: `#LLM能力趋势`, `#代码生成图像`, `#SVG/可编辑设计`, `#生态信息`, `#间接机会`

---