# App 10：销售 Copilot 的记忆

Copilot 记住每个客户的「事实」和每个销售的「习惯」，新值覆盖旧值，并且永远不会把一个客户的笔记带进另一个客户的邮件里。

[阅读对应配方](../../../02-engineering/recipes/2-agents/10-agent-memory/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来起草和抽取，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/10-agent-memory/step1_clarify.py) | 每条记忆归谁所有，以及什么绝对不能越界 |
| 2. 数字 | [step2_numbers.py](../../../apps/10-agent-memory/step2_numbers.py) | 每个客户的笔记数、还有多少仍然成立、成本 |
| 3. 数据 | [step3_data.py](../../../apps/10-agent-memory/step3_data.py) | 带作用域和键的记录，含过期与删除 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/10-agent-memory/step4_request_path.py) | 客户身份由代码解析、权限校验、加载、带作用域校验的写入 |
| 5. Eval | [step5_evals.py](../../../apps/10-agent-memory/step5_evals.py) | 跨客户探针、删除探针、投毒 |
| 6. 失效模式 | [step6_failures.py](../../../apps/10-agent-memory/step6_failures.py) | 存储不可用、联系人离职 |
| 7. 发布 | [step7_rollout.py](../../../apps/10-agent-memory/step7_rollout.py) | 先影子写入，再开读 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 10: Memory for a sales copilot](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/10-agent-memory/README.md)，作者 Priyanka Vergadia。</sub>
