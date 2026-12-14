# AI 系统设计配方

30 天连载。**30 篇里已发布 13 篇。** 到 12 月 30 日为止每天新增一篇，之后这本手册还会持续更新。

每一篇配方都是一道面试题，用[同样的七步](../seven-step-answer.md)作答。每篇正文都配一个[能直接跑的应用](../../apps/README.md)，把这同样的七步写成代码。

凡是已发布的配方，都有完整正文。

<a id="part-1"></a>
## 第一部分：知识系统

让人能对着自己的数据提问。

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 01 | [为 8,000 名现场工程师设计一个 AI 助手](1-knowledge-systems/01-answer-framework/README.md) | [📖 阅读](1-knowledge-systems/01-answer-framework/README.md) | [▶ 运行](../../apps/01-answer-framework/README.md) |
| 02 | [在 1,000 万份银行文档上做搜索与问答](../../../02-engineering/recipes/1-knowledge-systems/02-enterprise-search-permissions/README.md) | [📖 阅读](../../../02-engineering/recipes/1-knowledge-systems/02-enterprise-search-permissions/README.md) | [▶ 运行](../../apps/02-enterprise-search-permissions/README.md) |
| 03 | [设计一个能发放补偿额度的电信客服助手](../../../02-engineering/recipes/1-knowledge-systems/03-support-assistant-credits/README.md) | [📖 阅读](../../../02-engineering/recipes/1-knowledge-systems/03-support-assistant-credits/README.md) | [▶ 运行](../../apps/03-support-assistant-credits/README.md) |
| 04 | [设计一条每天处理 20 万份理赔文档的流水线](../../../02-engineering/recipes/1-knowledge-systems/04-document-extraction-review/README.md) | [📖 阅读](../../../02-engineering/recipes/1-knowledge-systems/04-document-extraction-review/README.md) | [▶ 运行](../../apps/04-document-extraction-review/README.md) |
| 05 | [为一家零售商的销售数据，在 Slack 里做 Text-to-SQL](../../../02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md) | [📖 阅读](../../../02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md) | [▶ 运行](../../apps/05-text-to-sql/README.md) |
| 06 | [设计一套永不引用已删除文档的 RAG 摄入流程](../../../02-engineering/recipes/1-knowledge-systems/06-index-freshness/README.md) | [📖 阅读](../../../02-engineering/recipes/1-knowledge-systems/06-index-freshness/README.md) | [▶ 运行](../../apps/06-index-freshness/README.md) |

<a id="part-2"></a>
## 第二部分：Agent

沙箱、权限、状态，以及谁批准什么。

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 07 | [设计一个能修好 CI 失败构建的编码 Agent](../../../02-engineering/recipes/2-agents/07-coding-agent-ci/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/07-coding-agent-ci/README.md) | [▶ 运行](../../apps/07-coding-agent-ci/README.md) |
| 08 | [在 AI Agent 与 5,000 个内部服务之间设计一个工具网关](../../../02-engineering/recipes/2-agents/08-tool-gateway/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/08-tool-gateway/README.md) | [▶ 运行](../../apps/08-tool-gateway/README.md) |
| 09 | [设计一个把发票与采购订单对账的 Agent](../../../02-engineering/recipes/2-agents/09-durable-agent-workflows/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/09-durable-agent-workflows/README.md) | [▶ 运行](../../apps/09-durable-agent-workflows/README.md) |
| 10 | [为 3,000 名销售代表使用的销售 Copilot 设计记忆](../../../02-engineering/recipes/2-agents/10-agent-memory/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/10-agent-memory/README.md) | [▶ 运行](../../apps/10-agent-memory/README.md) |
| 11 | [设计一个 20 分钟写出带引用简报的研究助手](../../../02-engineering/recipes/2-agents/11-multi-agent-research/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/11-multi-agent-research/README.md) | [▶ 运行](../../apps/11-multi-agent-research/README.md) |
| 12 | [为一个能退款 5,000 美元的 AI Agent 设计审批与撤销](../../../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md) | [📖 阅读](../../../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md) | [▶ 运行](../../apps/12-refund-approvals-undo/README.md) |

<a id="part-3"></a>
## 第三部分：服务化、延迟与成本

网关、GPU、语音延迟，还有每月账单。

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 13 | [为 40 个团队、3 家模型供应商设计一个统一的 LLM 网关](../../../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md) | [📖 阅读](../../../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md) | [▶ 运行](../../apps/13-llm-gateway/README.md) |
| 14 | 以每秒 2,000 次请求服务一个开源权重模型：需要多少张 GPU？ | 📅 12 月 14 日发布 | 12 月 14 日 |
| 15 | 设计一个 800 毫秒内回复的诊所电话 Agent | 📅 12 月 15 日发布 | 12 月 15 日 |
| 16 | 在不掉质量的前提下，把每月 40 万美元的模型 API 账单砍掉一半 | 📅 12 月 16 日发布 | 12 月 16 日 |
| 17 | 一周内完成 5 亿条商品 Listing 的分类与改写 | 📅 12 月 17 日发布 | 12 月 17 日 |
| 18 | 给一个 SaaS 产品加上 AI，同时不在 1 万个客户之间串数据 | 📅 12 月 18 日发布 | 12 月 18 日 |

<a id="part-4"></a>
## 第四部分：Eval、安全与治理

证明它有效，并且别让它造成伤害。

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 19 | 为一个每天上线 Prompt 的团队设计 Eval 体系 | 📅 12 月 19 日发布 | 12 月 19 日 |
| 20 | 助手上周变差了：证明它，并找出原因 | 📅 12 月 20 日发布 | 12 月 20 日 |
| 21 | 设计一个「攻击者也能给它发邮件」的邮件助手 | 📅 12 月 21 日发布 | 12 月 21 日 |
| 22 | 安全地从医患对话里生成就诊记录 | 📅 12 月 22 日发布 | 12 月 22 日 |
| 23 | 决定哪些 AI 安全补丁需要人来复核 | 📅 12 月 23 日发布 | 12 月 23 日 |
| 24 | 把 300 条 Prompt 和 200 万用户迁移到新模型 | 📅 12 月 24 日发布 | 12 月 24 日 |

<a id="part-5"></a>
## 第五部分：在现场

含糊的需求、遗留系统，以及通往生产的那条路。

| # | 配方 | 正文 | 应用 |
|---|---|---|---|
| 25 | 「我们也要做 AI」：一小时内界定一家银行的反欺诈项目 | 📅 12 月 25 日发布 | 12 月 25 日 |
| 26 | 把一个没有 API、25 年历史的 ERP 接上 AI | 📅 12 月 26 日发布 | 12 月 26 日 |
| 27 | 用 LLM 为 1 亿条招聘信息设计职位—候选人排序 | 📅 12 月 27 日发布 | 12 月 27 日 |
| 28 | 按公司文风做合同审查：Prompt、RAG 还是微调？ | 📅 12 月 28 日发布 | 12 月 28 日 |
| 29 | 把一个 AI 试点从 20 个用户推到 6 个国家的 8,000 人 | 📅 12 月 29 日发布 | 12 月 29 日 |
| 30 | 为一家保险公司设计 AI 理赔处理 Agent | 📅 12 月 30 日发布 | 12 月 30 日 |

---

<sub>本页译自 [AI system design recipes](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/recipes/README.md)，作者 Priyanka Vergadia。</sub>
