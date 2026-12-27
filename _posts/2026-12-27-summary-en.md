---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 39 items, 3 important content pieces were selected

---

**AI Opportunity Radar**
1. [小红书小工具开放 Agent 开发](#item-ai-opportunity-1) ⭐️ 6.0/10
2. [Antigravity 开放云端部署](#item-ai-opportunity-2) ⭐️ 5.0/10
3. [Claude 主屏小组件测试版](#item-ai-opportunity-3) ⭐️ 5.0/10

---

## AI Opportunity Radar

<a id="item-ai-opportunity-1"></a>
### [小红书小工具开放 Agent 开发](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 6.0/10

小红书发布了小工具官方 CLI（redminitool v0.2.2），配套开源 Skill 和 MCP Server，支持扫码登录、本地模拟器、真机预览和传包提审，面向 AI Agent 开放小工具的开发与上架流程。个人实名账号可申请开通付费与赞赏功能。工具容器内置 DeepSeek 等大模型接口，调用无需 API Key 且免收开发者 Token 费用，但该接口目前仍处于内测加白阶段。实测显示该 CLI 只覆盖开发、预览和上架管理，不支持站内搜索或笔记文案抓取。

telegram · zaihuapd · Dec 27, 02:23

**「为什么是现在」** 平台把开发入口做成了 CLI + MCP Server，意味着 Agent 可以直接参与小工具的生成、预览和提审，个人开发者的接入成本被压低；同时个人实名号已能申请付费与赞赏，出现了明确的收款入口。但付费规模、分成比例和审核通过率均未披露，内置模型接口还在加白，时间窗口无法从现有材料判断。

**「能不能做成产品」** 可以做，但方向应是“帮别人更快上架”而不是“自己做一个爆款小工具”。目标用户是想在小红书做小工具但不懂前端和提审流程的个人创作者与小团队；MVP 可以是一个基于该 CLI 和 MCP Server 的模板库加一键脚手架，覆盖常见小工具形态（计算器、测试类、生成类），内置提审清单和真机预览脚本。收费方式可选一次性买断模板包或按月订阅更新。两三人小团队估计数周可出可用版本，但前提是内置模型接口加白放开，否则生成类小工具的能力边界受限。

**「能不能接单做服务」** 有服务需求的迹象但很弱：材料只说明个人实名号可申请付费与赞赏，没有出现企业客户、招聘岗位或社群提问等需求来源。可设想的交付物是代开发小工具、提审代办和付费/赞赏开通指导，客户是个人创作者；但这类需求目前只能从平台开放动作推测，公开材料未披露实际成交或询单情况。

**「钱在哪一边」** 官方给出的变现入口是个人实名号可申请付费与赞赏，以及内置大模型接口免收开发者 Token 费用；这两项都是平台侧宣称，公开材料未披露付费规模、分成比例、审核通过率或任何开发者收入数据。

**「风险」** 首次发布选定免费或付费模式后上线不可切换，选错模式等于锁死变现路径；内置模型接口仍在内测加白，若长期不放开或后续改为收费，依赖它的生成类小工具会直接受影响。

**Tags**: `#小红书小工具`, `#AI Agent 开发`, `#MCP/CLI 工具链`, `#平台生态机会`, `#付费变现入口`

---

<a id="item-ai-opportunity-2"></a>
### [Antigravity 开放云端部署](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 5.0/10

Google DeepMind 的 Varun Mohan 宣布，所有 Antigravity 用户可直接从 Google Cloud 远程代理部署应用，无需本地配置云工具。符合条件的 Google AI Pro 或 Ultra 个人账号免绑信用卡，最多免费部署 10 个线上应用；用户在对话中描述应用后，系统会自动配置 Cloud Run、Firestore、Google 登录，并生成可分享的 HTTPS 链接。这是已发布的平台能力更新，不是新产品或融资事件。

telegram · zaihuapd · Dec 27, 03:00

**「Why now」** The change is that Antigravity&\#x27;s Remote Agents can now provision Cloud Run, Firestore, and Google Sign-In from a prompt and publish a shareable HTTPS app, with up to 10 no-cost live apps on the Google Cloud Starter Tier for eligible Google AI Pro/Ultra personal accounts \(per the Antigravity docs, tool-1-1\). This removes the local cloud-tooling setup that previously gated individual developers from shipping. The window is tied to Google&\#x27;s own rollout and free-tier terms, which can change; the source gives no independent evidence of demand or a monetization path, so the timing is a platform-capability window rather than a proven market opening.

**「能不能做成产品」** 这条本身是 Google 的平台能力，个人开发者无法把它包装成独立产品去卖，因为部署、托管和登录都绑定 Google Cloud，核心能力由大厂提供。可做的只是围绕它的轻量工具：例如面向非技术用户的“描述即上线”模板库、部署前的配置检查清单、或把 Antigravity 生成的应用接到自定义域名和监控上的小脚本。目标用户是会用 AI 写代码但不想碰云控制台的独立开发者和小团队；MVP 可以是一个模板加一份部署指南，收费方式只能是买断或小额订阅，个人一两天能做出雏形，但付费意愿在现有材料里没有证据。

**「能不能接单」** 有潜在服务需求但未被验证：最可能买单的是不会配置云资源的小团队或个人，交付物是帮他们把 Antigravity 生成的应用部署上线、配好域名、登录和 Firestore 权限。现有材料没有评论区、招聘或社群提问作为需求来源，因此只能判断为“可能有人需要”，不能当作已存在的接单市场。

**「Money side」** The source discloses no pricing, revenue, customer counts, or paid demand for this deployment feature; the only concrete commercial detail is that eligible Google AI Pro or Ultra personal accounts can deploy up to 10 apps free without a credit card, which is a Google-side giveaway rather than evidence of a paying market. External material found only describes Antigravity 2.0&\#x27;s product surfaces \(desktop, CLI, SDK, enterprise deployment path\) and does not disclose commercial data.

**「风险」** 最大风险是平台依赖：部署能力绑定 Google Cloud，免费额度（10 个应用）和账号资格（AI Pro/Ultra）由 Google 单方面调整，规则一变，围绕它做的工具或服务就可能失效。

<details><summary>References</summary>
<ul>
<li><a href="https://antigravity.google/docs/apps/">Deploy and host apps | Google Antigravity Docs</a></li>
<li><a href="https://www.totalum.app/blog/google-antigravity-2-0-totalum">Google Antigravity 2.0 + Totalum: How Google &#x27;s Agentic IDE Pairs...</a></li>
<li><a href="https://www.networkershome.com/blog/google-antigravity-guide/">Google Antigravity 2.0 Guide 2026 · Desktop, CLI &amp; SDK</a></li>

</ul>
</details>

**Tags**: `#AI应用部署`, `#Google Cloud`, `#平台更新`, `#个人开发者`, `#低门槛上线`

---

<a id="item-ai-opportunity-3"></a>
### [Claude 主屏小组件测试版](https://www.wired.com/story/its-official-im-a-widget-guy-now-anthropic-claude/) ⭐️ 5.0/10

Anthropic 在 12 月早些时候为 Claude 推出基于 Artifacts 的自定义小组件功能，用户可让 Claude 生成能添加到手机主屏的组件。该功能在 iOS 和 Android 上处于测试阶段，仅向月费 20 美元起的付费用户开放。WIRED 作者试用一周后报告：移动端生成一个组件需 30 分钟，每个组件只能连接一款应用，会消耗使用额度，部分敏感应用被屏蔽。

telegram · zaihuapd · Dec 27, 11:42

**「为什么是现在」** 这是 Anthropic 把 Artifacts 从网页端产物延伸到手机主屏的生态动作，目前仍处测试阶段，且只对 20 美元起的付费订阅开放。时间窗口无法从现有材料判断：材料未披露该功能的正式发布时间、开放范围或后续计划。

**「能不能做成产品」** 直接做成独立产品不成立：组件由 Claude 生成、收入归 Anthropic 订阅，个人开发者没有分成或上架渠道。间接机会存在但变现路径不清晰，例如面向 Claude 付费用户的组件模板库、提示词/教程、或帮人把常用数据源（如 YouTube 频道、日历）接成可用组件的轻量工具；MVP 可以是一个模板集合加使用说明，收费方式只能是买断或订阅的小额内容付费，个人一两天可做出雏形，但需求是否成立缺乏证据。

**「能不能接单」** 没有服务需求迹象：材料未显示企业或团队在采购此类组件定制，也没有招聘、社群提问或评论区需求。若后续出现，交付物可能是帮个人用户配置组件或写提示词，但当前证据不足，不建议作为接单方向。

**「钱在哪一边」** 付费方明确是 Claude 的付费订阅用户（月费 20 美元起），收入归平台；公开材料未披露任何第三方变现数据、组件数量或使用量。

**「风险」** 功能处于测试阶段，Anthropic 随时可能调整能力边界、额度规则或屏蔽范围；生成耗时 30 分钟、单组件只能连一款应用、消耗使用额度等限制会直接压缩围绕它做工具或教程的空间。

**Tags**: `#AI产品更新`, `#Claude`, `#小组件`, `#生态信息`, `#间接机会`

---