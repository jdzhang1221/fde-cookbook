# 中文翻译说明（TRANSLATION.md）

这是 [The FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook) 的中文翻译，作者 **Priyanka Vergadia**。

- 原文仓库：https://github.com/priyankavergadia/fde-cookbook
- 本翻译所在：本仓库 `main` 分支的 `zh-CN/` 目录
- 英文原文完整保留在仓库根目录，**未做任何修改**（仅在根 `README.md` 顶部加了一行语言切换入口）

## 目录对应关系

`zh-CN/` 与仓库根目录**同构**，路径一一对应，只译 `README.md` 与说明性文档：

| 原文 | 译文 |
|---|---|
| `README.md` | `zh-CN/README.md` |
| `01-what-is-an-fde/README.md` | `zh-CN/01-what-is-an-fde/README.md` |
| `02-engineering/README.md` | `zh-CN/02-engineering/README.md` |
| `02-engineering/seven-step-answer.md` | `zh-CN/02-engineering/seven-step-answer.md` |
| `02-engineering/recipes/**` | `zh-CN/02-engineering/recipes/**` |
| `03-soft-skills/**` | `zh-CN/03-soft-skills/**` |
| `04-interview-prep/README.md` | `zh-CN/04-interview-prep/README.md` |
| `05-roadmap/README.md` | `zh-CN/05-roadmap/README.md` |
| `apps/**/README.md` | `zh-CN/apps/**/README.md` |
| `CONTRIBUTING.md` | `zh-CN/CONTRIBUTING.md` |

**图片和 Python 代码不复制。** 译文里的图片路径指回原目录（如 `../../../../02-engineering/recipes/.../images/01-cover.jpg`），`apps/` 下的 `.py` 代码保持与上游完全一致——可以直接运行、可以直接 diff、同步上游时零冲突。

## 翻译进度

| 部分 | 文件数 | 状态 |
|---|---|---|
| 首页 `README.md` | 1 | ✅ 已译 |
| 01 FDE 是什么 | 1 | ✅ 已译 |
| 02 工程篇（含七步答题法、配方索引） | 3 | ✅ 已译 |
| 03 软技能（含 4 个模板） | 7 | ✅ 已译 |
| 04 面试准备 | 1 | ✅ 已译 |
| 05 成长路线图 | 1 | ✅ 已译 |
| CONTRIBUTING | 1 | ✅ 已译 |
| apps 应用说明 | 14 | ✅ 已译 |
| 13 篇配方正文 | 13 | ⏳ 1/13（配方 01 已译） |

## 翻译约定

1. **结构不动。** 标题层级、表格行列、图片位置、链接目标与原文一一对应；代码块、文件路径、命令、变量名一律不译。
2. **图片 alt 文本译成中文。** 英文 alt 对中文读者没有信息量，且原文的 alt 本身就是一段内容摘要。
3. **数字、金额、单位、日期原样保留。** `$300`、`8,000`、`4.6x`、`800 ms`、`45 分钟` 这类不做本地化改写。
4. **术语按下表统一**，不在同义词之间来回摇摆。
5. **语气跟随原文。** 原文是短句、命令式、直接给结论的风格，不扩写成四平八稳的书面语，也不加原文没有的总结段。

## 术语表

| 英文 | 统一译法 | 备注 |
|---|---|---|
| Forward Deployed Engineer (FDE) | 前线部署工程师（FDE） | 首次出现给全称，之后用 FDE |
| forward deployed engineering | 前线部署工程 | |
| Solutions architect | 解决方案架构师 | |
| Request path | 请求路径 | 七步中的第 4 步 |
| Eval / evals | Eval / 评测 | 作为专有概念时保留 Eval |
| Golden dataset | 黄金数据集 | |
| LLM-as-judge | LLM-as-judge | 不译 |
| Rollout | 发布 | 必要时作「灰度发布」 |
| Failure mode | 失效模式 | |
| Retrieval (RAG) | 检索（RAG） | RAG 不译 |
| Reranking | 重排 | |
| Tool call | 工具调用 | |
| Structured output | 结构化输出 | |
| Context engineering | 上下文工程 | |
| Token budget / latency budget | token 预算 / 延迟预算 | token 不译 |
| Agent loop | Agent 循环 | Agent 不译 |
| Gateway | 网关 | |
| Scope (v.) | 界定范围 | 名词作「范围」 |
| Statement of work | 工作说明书 | |
| Readout | 汇报 | 指项目结果汇报 |
| Stakeholder | 干系人 | |
| Champion | 内部推手 | 客户方替你说话的人 |
| Pilot | 试点 | |
| On the hook for the result | 对结果负责 | |

## 署名与授权

- 著作权归原作者 **Priyanka Vergadia** 所有。每篇译文页脚均附原文链接与作者署名。
- 原文仓库目前**未附 LICENSE 文件**，作者尚未就翻译授权作出回复（[issue #1](https://github.com/priyankavergadia/fde-cookbook/issues/1)）。
- 因此本翻译**仅供学习交流，禁止商业使用**。如需转载、二次分发或商用，请先联系原作者取得授权。
- 若作者后续补充 LICENSE（例如 CC BY-NC 4.0），本翻译将按该许可调整。

## 发现翻译问题

欢迎在 [Issues](https://github.com/jdzhang1221/fde-cookbook/issues) 里指出，注明「文件路径 + 原文对应句」即可。术语争议请一并说明理由。
