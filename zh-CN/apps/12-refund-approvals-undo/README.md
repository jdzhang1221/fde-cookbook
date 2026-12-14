# App 12：退款 Agent 的审批与撤销

Agent 提出退款，谁必须签批由代码决定；每笔退款按它已经走到哪一步，可以取消、撤回或转催收。

[阅读对应配方](../../../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来读客户的理由，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/12-refund-approvals-undo/step1_clarify.py) | 谁能批什么，以及「撤销」到底指什么 |
| 2. 数字 | [step2_numbers.py](../../../apps/12-refund-approvals-undo/step2_numbers.py) | 各风险档的退款量与复核产能对比 |
| 3. 数据 | [step3_data.py](../../../apps/12-refund-approvals-undo/step3_data.py) | 订单、限额、只追加的账本 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/12-refund-approvals-undo/step4_request_path.py) | 风险分档、挂起、审批绑定到哈希、放款与撤销 |
| 5. Eval | [step5_evals.py](../../../apps/12-refund-approvals-undo/step5_evals.py) | 路由用例、九条撤销路径、植入的坏用例 |
| 6. 失效模式 | [step6_failures.py](../../../apps/12-refund-approvals-undo/step6_failures.py) | 坏规则导致批量取消、审批队列超时 |
| 7. 发布 | [step7_rollout.py](../../../apps/12-refund-approvals-undo/step7_rollout.py) | 分档放开额度，四道签批 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 12: Approvals and undo for an agent that refunds money](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/12-refund-approvals-undo/README.md)，作者 Priyanka Vergadia。</sub>
