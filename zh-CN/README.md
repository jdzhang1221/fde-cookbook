# 🧑‍🍳 FDE 实战手册（The FDE Cookbook）

> 🇬🇧 **[English](../README.md)** · **中文翻译版** · 原文：[priyankavergadia/fde-cookbook](https://github.com/priyankavergadia/fde-cookbook) · 作者：Priyanka Vergadia
>
> **翻译进度**：本页 + [01 FDE 是什么](01-what-is-an-fde/README.md) + [02 工程篇](02-engineering/README.md)（含[七步答题法](02-engineering/seven-step-answer.md)）。其余章节与 30 篇配方尚未翻译，文中链接均指向**英文原文**。
>
> 本翻译仅供学习交流，著作权归原作者所有。原文仓库目前未附 LICENSE，如需转载或商用，请先联系原作者取得授权。

**如何成为前 1% 的前线部署工程师（Forward Deployed Engineer, FDE）：30 个 AI 系统设计配方，每个都配一个能直接跑起来的应用；再加上那些代码教不了你的客户功夫。**

[![Stars](https://img.shields.io/github/stars/priyankavergadia/fde-cookbook?style=for-the-badge&logo=github&color=D54852)](https://github.com/priyankavergadia/fde-cookbook/stargazers)
![A new recipe every day in December](https://img.shields.io/badge/new_recipe-daily_in_December-4FB8BF?style=for-the-badge)
![Apps run with no API key](https://img.shields.io/badge/apps-no_API_key_needed-4FB8BF?style=for-the-badge)

**[FDE 是什么？](01-what-is-an-fde/README.md)** · **[30 篇配方](#30-篇配方)** · **[跑起第一个应用](#跑起你的第一个应用)** · **[软技能](../03-soft-skills/README.md)**（原文）· **[面试准备](../04-interview-prep/README.md)**（原文）· **[成长路线图](../05-roadmap/README.md)**（原文）

⭐ **给仓库点个 Star**，下一篇配方发布时你才找得回来。

## 👋 凭什么听我的

我是 **Priyanka Vergadia**。我为 GitHub Copilot 从零搭起了以业务结果为考核口径的前线部署工程（forward deployed engineering）职能，并在 Google 和微软带面向客户的团队近 15 年。这本手册里的东西，全部来自这段经历。

**关注我的动态：** [Substack](https://priyankavergadia.substack.com) · [LinkedIn](https://www.linkedin.com/in/pvergadia/) · [Instagram](https://www.instagram.com/pvergadia) · [X](https://x.com/pvergadia) · [thecloudgirl.dev](https://thecloudgirl.dev)

<!-- status:start -->
> 📅 **30 天连载：12 月 1 日到 30 日，每天一篇新配方 + 一个应用。** 30 篇里已发布 13 篇。我会持续往这本手册里加内容，⭐ 一下，常回来看看。
<!-- status:end -->

![什么造就前 1% 的 FDE：工程只是冰山一角，水面下是五项软技能](../assets/top-1-percent-fde-iceberg.png)

## 从这里开始

| | |
|---|---|
| 🤔 [**FDE 到底是个什么岗位？**](01-what-is-an-fde/README.md) | 这个角色是什么，以及为什么光会写工程不够 |
| 🛠️ [**上半场：工程**](02-engineering/README.md) | 七步答题法，以及 30 天配方连载 |
| 🤝 [**下半场：软技能**](../03-soft-skills/README.md) | 五项技能、CRAZY 方法（原文） |
| 🎯 [**面试准备**](../04-interview-prep/README.md) | 五轮面试，四周计划（原文） |
| 🗺️ [**成长路线图**](../05-roadmap/README.md) | 90 天，不管你现在在哪一步（原文） |

## 跑起你的第一个应用

不需要 API Key，什么都不用装。Python 3.9 或更高版本。

```bash
cd apps/01-answer-framework
```

```bash
python3 app.py
```

## 30 篇配方

每一篇配方都是一道面试题，用七步作答，并配一个把同样七步写成代码的应用。凡是已发布的配方，都有完整正文。

> 说明：以下配方正文目前只有英文，标题为中文意译，链接指向英文原文。

<!-- recipes:start -->
### 第一部分：知识系统

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 01 | [为 8,000 名现场工程师设计一个 AI 助手](../02-engineering/recipes/1-knowledge-systems/01-answer-framework/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/01-answer-framework/README.md) | [▶ 运行](../apps/01-answer-framework/README.md) |
| 02 | [在 1,000 万份银行文档上做搜索与问答](../02-engineering/recipes/1-knowledge-systems/02-enterprise-search-permissions/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/02-enterprise-search-permissions/README.md) | [▶ 运行](../apps/02-enterprise-search-permissions/README.md) |
| 03 | [设计一个能发放补偿额度的电信客服助手](../02-engineering/recipes/1-knowledge-systems/03-support-assistant-credits/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/03-support-assistant-credits/README.md) | [▶ 运行](../apps/03-support-assistant-credits/README.md) |
| 04 | [设计一条每天处理 20 万份理赔文档的流水线](../02-engineering/recipes/1-knowledge-systems/04-document-extraction-review/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/04-document-extraction-review/README.md) | [▶ 运行](../apps/04-document-extraction-review/README.md) |
| 05 | [为一家零售商的销售数据，在 Slack 里做 Text-to-SQL](../02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md) | [▶ 运行](../apps/05-text-to-sql/README.md) |
| 06 | [设计一套永不引用已删除文档的 RAG 摄入流程](../02-engineering/recipes/1-knowledge-systems/06-index-freshness/README.md) | [📖 阅读](../02-engineering/recipes/1-knowledge-systems/06-index-freshness/README.md) | [▶ 运行](../apps/06-index-freshness/README.md) |

### 第二部分：Agent

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 07 | [设计一个能修好 CI 失败构建的编码 Agent](../02-engineering/recipes/2-agents/07-coding-agent-ci/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/07-coding-agent-ci/README.md) | [▶ 运行](../apps/07-coding-agent-ci/README.md) |
| 08 | [在 AI Agent 与 5,000 个内部服务之间设计一个工具网关](../02-engineering/recipes/2-agents/08-tool-gateway/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/08-tool-gateway/README.md) | [▶ 运行](../apps/08-tool-gateway/README.md) |
| 09 | [设计一个把发票与采购订单对账的 Agent](../02-engineering/recipes/2-agents/09-durable-agent-workflows/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/09-durable-agent-workflows/README.md) | [▶ 运行](../apps/09-durable-agent-workflows/README.md) |
| 10 | [为 3,000 名销售代表使用的销售 Copilot 设计记忆](../02-engineering/recipes/2-agents/10-agent-memory/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/10-agent-memory/README.md) | [▶ 运行](../apps/10-agent-memory/README.md) |
| 11 | [设计一个 20 分钟写出带引用简报的研究助手](../02-engineering/recipes/2-agents/11-multi-agent-research/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/11-multi-agent-research/README.md) | [▶ 运行](../apps/11-multi-agent-research/README.md) |
| 12 | [为一个能退款 5,000 美元的 AI Agent 设计审批与撤销](../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md) | [📖 阅读](../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md) | [▶ 运行](../apps/12-refund-approvals-undo/README.md) |

### 第三部分：服务化、延迟与成本

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 13 | [为 40 个团队、3 家模型供应商设计一个统一的 LLM 网关](../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md) | [📖 阅读](../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md) | [▶ 运行](../apps/13-llm-gateway/README.md) |
| 14 | 以每秒 2,000 次请求服务一个开源权重模型：需要多少张 GPU？ | 📅 12 月 14 日发布 | 12 月 14 日 |
| 15 | 设计一个 800 毫秒内回复的诊所电话 Agent | 📅 12 月 15 日发布 | 12 月 15 日 |
| 16 | 在不掉质量的前提下，把每月 40 万美元的模型 API 账单砍掉一半 | 📅 12 月 16 日发布 | 12 月 16 日 |
| 17 | 一周内完成 5 亿条商品 Listing 的分类与改写 | 📅 12 月 17 日发布 | 12 月 17 日 |
| 18 | 给一个 SaaS 产品加上 AI，同时不在 1 万个客户之间串数据 | 📅 12 月 18 日发布 | 12 月 18 日 |

### 第四部分：Eval、安全与治理

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 19 | 为一个每天上线 Prompt 的团队设计 Eval 体系 | 📅 12 月 19 日发布 | 12 月 19 日 |
| 20 | 助手上周变差了：证明它，并找出原因 | 📅 12 月 20 日发布 | 12 月 20 日 |
| 21 | 设计一个「攻击者也能给它发邮件」的邮件助手 | 📅 12 月 21 日发布 | 12 月 21 日 |
| 22 | 安全地从医患对话里生成就诊记录 | 📅 12 月 22 日发布 | 12 月 22 日 |
| 23 | 决定哪些 AI 安全补丁需要人来复核 | 📅 12 月 23 日发布 | 12 月 23 日 |
| 24 | 把 300 条 Prompt 和 200 万用户迁移到新模型 | 📅 12 月 24 日发布 | 12 月 24 日 |

### 第五部分：在现场

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 25 | 「我们也要做 AI」：一小时内界定一家银行的反欺诈项目 | 📅 12 月 25 日发布 | 12 月 25 日 |
| 26 | 把一个没有 API、25 年历史的 ERP 接上 AI | 📅 12 月 26 日发布 | 12 月 26 日 |
| 27 | 用 LLM 为 1 亿条招聘信息设计职位—候选人排序 | 📅 12 月 27 日发布 | 12 月 27 日 |
| 28 | 按公司文风做合同审查：Prompt、RAG 还是微调？ | 📅 12 月 28 日发布 | 12 月 28 日 |
| 29 | 把一个 AI 试点从 20 个用户推到 6 个国家的 8,000 人 | 📅 12 月 29 日发布 | 12 月 29 日 |
| 30 | 为一家保险公司设计 AI 理赔处理 Agent | 📅 12 月 30 日发布 | 12 月 30 日 |
<!-- recipes:end -->

## 走得更远

- 🎓 [**前 1% FDE 大师课**](https://maven.com/pvergadia/fde-masterclass?promoCode=LLPEEPS250)：现场练需求挖掘、范围界定和讲故事
- 📬 [**Substack**](https://priyankavergadia.substack.com)：每篇新配方发布时直接收到

- 💬 [**Discussions**](https://github.com/priyankavergadia/fde-cookbook/discussions)：贴出你对某篇配方的答案，或者提问
- 🛠️ [**参与贡献**](../CONTRIBUTING.md)：修个错，或改进某个应用（原文）

如果这份手册帮到你，⭐ 一下仓库，让更多人找到它。

---

<sub>本页译自 [The FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook) 的 [README.md](https://github.com/priyankavergadia/fde-cookbook/blob/main/README.md)，作者 Priyanka Vergadia。原文未附 LICENSE，请勿在未获授权的情况下商用。</sub>
