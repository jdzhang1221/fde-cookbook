# App 08：AI Agent 与内部服务之间的工具网关

Agent 搜一个工具，网关以用户本人的身份去调它：先校验、写操作要确认、返回裁剪、全程留痕。

[阅读对应配方](../../../02-engineering/recipes/2-agents/08-tool-gateway/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来挑工具，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/08-tool-gateway/step1_clarify.py) | 什么情况下允许调用，以及什么永远不会发生 |
| 2. 数字 | [step2_numbers.py](../../../apps/08-tool-gateway/step2_numbers.py) | 工具目录的 token 体积、调用负载、裁剪带来的节省 |
| 3. 数据 | [step3_data.py](../../../apps/08-tool-gateway/step3_data.py) | 工具注册表、字段标签、用户与 Agent |
| 4. 请求路径 | [step4_request_path.py](../../../apps/08-tool-gateway/step4_request_path.py) | 带过滤的检索、策略校验、二次确认、短期 token、裁剪后的返回、审计 |
| 5. Eval | [step5_evals.py](../../../apps/08-tool-gateway/step5_evals.py) | 零越权调用、零探针泄露、检索命中率 |
| 6. 失效模式 | [step6_failures.py](../../../apps/08-tool-gateway/step6_failures.py) | 身份服务不可用、循环失控、工具本身坏了 |
| 7. 发布 | [step7_rollout.py](../../../apps/08-tool-gateway/step7_rollout.py) | 分批圈层、发布门禁、一键关闭 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 08: Tool gateway between AI agents and internal services](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/08-tool-gateway/README.md)，作者 Priyanka Vergadia。</sub>
