# App 07：修复 CI 失败构建的 Agent

测试红了，Agent 在一个没有密钥的沙箱里干活，只有通过独立验证器的补丁才会变成 PR。

[阅读对应配方](../../../02-engineering/recipes/2-agents/07-coding-agent-ci/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来出答案，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/07-coding-agent-ci/step1_clarify.py) | 「修好了」的定义，以及 Agent 永远不做的事 |
| 2. 数字 | [step2_numbers.py](../../../apps/07-coding-agent-ci/step2_numbers.py) | 从 CI 失败到修复合并的比例、算力成本与人工评审时间对比 |
| 3. 数据 | [step3_data.py](../../../apps/07-coding-agent-ci/step3_data.py) | 沙箱边界、补丁策略、推送代理 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/07-coding-agent-ci/step4_request_path.py) | 分诊、带预算的 Agent 循环、干净检出上的验证器 |
| 5. Eval | [step5_evals.py](../../../apps/07-coding-agent-ci/step5_evals.py) | Prompt 注入测试集和作弊测试集，两者都必须是零分 |
| 6. 失效模式 | [step6_failures.py](../../../apps/07-coding-agent-ci/step6_failures.py) | 早已修好、评审配额、密钥擦洗、代码所有者 |
| 7. 发布 | [step7_rollout.py](../../../apps/07-coding-agent-ci/step7_rollout.py) | 影子模式、门禁、开关 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 07: Agent that fixes failing CI runs](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/07-coding-agent-ci/README.md)，作者 Priyanka Vergadia。</sub>
