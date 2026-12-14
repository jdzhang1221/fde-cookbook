# App 05：在 Slack 里问销售问题，拿到对的那个数字

经理用大白话问销售情况。模型挑一个已定义的指标，SQL 由代码写、权限由代码管、数字由代码填。

[阅读对应配方](../../../02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/05-text-to-sql/step1_clarify.py) | 谁在问，以及什么不在范围内 |
| 2. 数字 | [step2_numbers.py](../../../apps/05-text-to-sql/step2_numbers.py) | 十六种可能的答案、模型成本、扫描成本 |
| 3. 数据 | [step3_data.py](../../../apps/05-text-to-sql/step3_data.py) | 语义层、数据库里的行级权限、零售日历 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/05-text-to-sql/step4_request_path.py) | 规划、解析指标、编译 SQL、校验、执行、回复 |
| 5. Eval | [step5_evals.py](../../../apps/05-text-to-sql/step5_evals.py) | 已知答案、该拒绝的问题、权限测试 |
| 6. 失效模式 | [step6_failures.py](../../../apps/05-text-to-sql/step6_failures.py) | 按权限分域的缓存、重放日志、频道回复 |
| 7. 发布 | [step7_rollout.py](../../../apps/05-text-to-sql/step7_rollout.py) | 与财务共管的门禁、每个指标一个开关 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 05: Sales questions in Slack, answered with the right number](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/05-text-to-sql/README.md)，作者 Priyanka Vergadia。</sub>
