# 上半场：工程

工程是地板。拿到 FDE offer 的人都有这块，所以你必须把它做扎实。

## 该练到什么程度

| 技能 | 包含什么 | 用什么练 |
|---|---|---|
| **LLM 应用构建** | 检索（RAG）以及它在哪儿失效、Agent 与工具调用、结构化输出、上下文工程、MCP | [配方 01–12](../../02-engineering/recipes/README.md) |
| **面向 AI 的系统设计** | 经典系统设计，加上新的积木块：token 预算、延迟预算、Agent 循环、网关 | [配方 13–18](../../02-engineering/recipes/README.md#part-3) |
| **Eval 工程** | 黄金数据集、LLM-as-judge、回归测试集、发布门禁。光看日志和 trace，看不出一个答案是错的 | [配方 19–20](../../02-engineering/recipes/README.md#part-4) |
| **安全与合规** | Prompt 注入、人工审批、受监管数据、欧盟 AI 法案，以及客户所在行业的监管要求 | [配方 21–24](../../02-engineering/recipes/README.md#part-4) |
| **现场交付** | 把一句含糊的需求界定清楚、没有 API 的老系统、把试点推到生产 | [配方 25–30](../../02-engineering/recipes/README.md#part-5) |

## 这一部分怎么用

1. 先学[七步答题法](seven-step-answer.md)。
2. 挑一篇[配方](../../02-engineering/recipes/README.md)。设个 45 分钟计时器，在读之前先自己画一版答案。
3. 把它对应的[应用](../../apps/README.md)跑起来，然后故意弄坏点什么。看看哪个测试能抓到它。

**下一篇：** [下半场，软技能 →](../../03-soft-skills/README.md)

---

<sub>本页译自 [Half 1: Engineering](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/README.md)，作者 Priyanka Vergadia。</sub>
