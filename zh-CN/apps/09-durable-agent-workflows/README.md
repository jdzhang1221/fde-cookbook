# App 09：崩溃也不会重复付款的发票 Agent

每张供应商发票跑一条自己的工作流：每一步都落盘，每笔付款都带幂等键，所以崩溃或回包丢失都不会付两次钱。

[阅读对应配方](../../../02-engineering/recipes/2-agents/09-durable-agent-workflows/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来提出对账结果，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/09-durable-agent-workflows/step1_clarify.py) | 什么算一次运行，以及什么绝对不能发生 |
| 2. 数字 | [step2_numbers.py](../../../apps/09-durable-agent-workflows/step2_numbers.py) | 每晚失败的步数、盲目重试的代价 |
| 3. 数据 | [step3_data.py](../../../apps/09-durable-agent-workflows/step3_data.py) | 模拟的财务系统、运行日志、幂等键 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/09-durable-agent-workflows/step4_request_path.py) | 可恢复的步骤、重试、模型提议由代码校验、写操作按固定顺序 |
| 5. Eval | [step5_evals.py](../../../apps/09-durable-agent-workflows/step5_evals.py) | 在每个步骤边界注入崩溃，统计重复写入 |
| 6. 失效模式 | [step6_failures.py](../../../apps/09-durable-agent-workflows/step6_failures.py) | 支付平台不可用、支付被永久拒绝 |
| 7. 发布 | [step7_rollout.py](../../../apps/09-durable-agent-workflows/step7_rollout.py) | 先影子，付款放最后 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 09: Invoice agent that survives crashes without paying twice](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/09-durable-agent-workflows/README.md)，作者 Priyanka Vergadia。</sub>
