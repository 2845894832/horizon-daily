---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 39 items, 2 important content pieces were selected

---

**AI Opportunity Radar**
1. [豆包工作台升级与对话定制](#item-ai-opportunity-1) ⭐️ 5.0/10
2. [DeepSeek 搜索 API 加图片搜索](#item-ai-opportunity-2) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [豆包工作台升级与对话定制](https://mp.weixin.qq.com/s/C8I7AblJuHYmY-_JVxUagw) ⭐️ 5.0/10

字节跳动旗下豆包工作于 12 月 24 日宣布升级营销、游戏、金融、短剧等多款垂直工作台，新增可视化操作面板，并支持用户通过对话定制专属工作台，无需手动选择技能或配置插件。具体能力包括：即梦短剧工作台可在同一窗口完成剧本、分镜和成片；营销工作台接入抖音热榜与蝉妈妈，支持分析抖音视频；金融工作台可免费查看 Wind 市场与个股数据；游戏工作台新增灵感库试玩区。目前处于已发布的功能更新状态，公开材料未披露开放 API、插件市场或分成机制。

telegram · zaihuapd · Dec 25, 09:55

**「为什么是现在」** 大厂正把垂直场景的 AI 工作流从零散功能打包成“工作台”形态，并降低定制门槛（对话即可生成专属工作台），这意味着垂直场景的产品化竞争已经开始。对个人开发者而言，窗口在于这些工作台尚未披露开放接口与分成政策，生态位仍空；但时间窗口无法从现有材料判断，因为没有任何关于开放计划或商业化节奏的信息。

**「能不能做成产品」** 直接复刻这些工作台做不成：金融数据（Wind）、抖音热榜与蝉妈妈数据、即梦视频生成能力都依赖字节或第三方授权，个人拿不到同等数据源与算力。可行的间接方向是围绕其生态做“数据接入与模板”类小工具，例如把蝉妈妈/抖音热榜数据整理成可复用的分析模板、为短剧团队做分镜脚本的结构化预处理、或做工作台使用教程与提示词库。目标用户是已经在用豆包工作的营销、短剧、游戏小团队；MVP 可以是一个浏览器插件或一份付费模板包，收费方式为一次性买断或低价订阅。两三人小团队约 2-4 周可做出模板/插件类 MVP，但前提是豆包工作开放可被外部工具调用的入口——公开材料未披露这一点，因此该路径目前无法验证。

**「能不能接单做服务」** 有间接服务需求迹象但无直接证据：垂直工作台面向营销、短剧、金融、游戏团队，这类客户通常需要有人帮他们把工作台配置到具体业务流程里（如把抖音视频分析接入日常投放复盘、把短剧剧本流程搬进即梦工作台）。交付物可能是工作台配置与培训、提示词与模板定制、数据看板搭建。需求来源目前只能推测来自社群提问与内容创作者，公开材料未披露任何客户采购或招聘信号，因此不能确认这类服务现在有人付费。

**「钱在哪一边」** 公开材料未披露具体商业数据：没有定价、收入、付费客户数或分成政策。唯一可确认的商业相关事实是金融工作台“免费查看 Wind 市场和个股数据”，属于厂商补贴式获客，而非收入来源。豆包工作是否向开发者开放插件市场或分成，材料中没有任何说明。

**「风险」** 最大风险是平台不开放：如果豆包工作不提供外部可调用的接口或插件机制，围绕它做工具和服务就没有稳定的分发与收费通道，个人开发者只能做内容型（教程、模板）生意，容易被平台官方教程覆盖。其次是数据源授权问题，蝉妈妈、Wind 等数据的使用边界由平台与数据方约定，个人二次分发存在合规风险。

**Tags**: `#AI工作台`, `#大厂生态`, `#垂直场景`, `#间接机会`, `#信息更新`

---

<a id="item-ai-opportunity-2"></a>
### [DeepSeek 搜索 API 加图片搜索](https://api-docs.deepseek.com/zh-cn/guides/search/) ⭐️ 5.0/10

DeepSeek 在其搜索 API 文档中新增了图片搜索能力，支持以文搜图和以图搜图两种调用方式。该条目来自 Telegram 频道转发，属于官方文档层面的能力更新，而非独立产品发布。公开材料未披露定价、调用配额、准确率、可用地区或上线时间，因此目前只能确认接口存在，无法确认其商业可用性。

telegram · zaihuapd · Dec 25, 12:51

**「Why now」** DeepSeek updated its Search API docs on December 25, 2026 to add image search \(text-to-image and image-to-image\), powered by its own search engine and using the same Bearer auth as the existing Search/Fetch endpoints. TechNode reports the image search is offered at the same price as text search, which lowers the cost of adding visual retrieval to an existing product. The window is unclear: the source gives no pricing tier details, rate limits, accuracy, or regional availability, and no evidence of paying demand yet.

**「能不能做成产品」** 可以做，但只能做薄层应用，不适合做搜索本身。目标用户是需要在工作流里做图片检索的小团队：电商运营找同款或相似款、内容团队给素材库做以文搜图、客服按截图定位商品。MVP 是一个封装层：把 DeepSeek 图片搜索包成带鉴权、缓存、结果去重和简单 UI 的小工具，或做成浏览器插件/内部素材库检索入口。收费方式适合按量转售或小团队月订阅，个人开发者一到两周能出原型。卡点在于定价和配额未公开，成本结构算不出来，且结果质量未经验证，需要先自测再决定是否投入。

**「能不能接单」** 有潜在服务需求但证据不足。可能买单的是已有素材库或商品库的中小团队，交付物是接入集成、检索界面定制和效果调优。目前没有看到招聘、社群提问或评论区里出现具体的付费需求，需求来源只能靠自己去电商运营群、内容团队里问。

**「商业信号」** 公开材料未披露图片搜索的独立定价、调用量或付费客户数据。腾讯新闻的报道称，Search API 图片搜索的计费标准与文本搜索一致，但这是媒体转述官方文档，并非独立收入证据。DeepSeek 官方定价页明确保留调价权利，因此按量计费的成本结构可能变化。

**「风险」** 最大风险是定价与配额不透明：如果按次计费偏高或限流严格，转售型产品的毛利会被直接吃掉。其次是图片搜索本身同质化严重，大厂和开源方案都能覆盖，薄封装层容易被替代。

<details><summary>References</summary>
<ul>
<li><a href="https://api-docs.deepseek.com/zh-cn/guides/search/">网页搜索与抓取 | DeepSeek API Docs</a></li>
<li><a href="https://news.qq.com/rain/a/20261225A0HVDC00">DeepSeek Search API现已支持图片搜索：以文搜图、以图搜图</a></li>
<li><a href="https://technode.com/2026/12/26/deepseek-opens-image-search-api-to-developers-at-the-same-price-as-text-search/">DeepSeek opens image search API to developers at the same ...</a></li>
<li><a href="https://api-docs.deepseek.com/quick_start/pricing/">Models &amp; Pricing | DeepSeek API Docs</a></li>
<li><a href="https://news.qq.com/rain/a/20261225A0HWKY00">DeepSeek Search API现已支持图片搜索，计费标准与文本搜索一致</a></li>

</ul>
</details>

**Tags**: `#API更新`, `#图片搜索`, `#生态信息`, `#间接机会`, `#需验证付费方`

---