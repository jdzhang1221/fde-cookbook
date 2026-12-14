# App 03：能发放补偿额度的电信客服助手

用户对一笔费用有异议。模型挑出账单条目和理由，而「钱要不要动」由代码决定。

[阅读对应配方](../../../02-engineering/recipes/1-knowledge-systems/03-support-assistant-credits/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/03-support-assistant-credits/step1_clarify.py) | 唯一一个写操作，以及哪些永远交给人 |
| 2. 数字 | [step2_numbers.py](../../../apps/03-support-assistant-credits/step2_numbers.py) | 按补偿金额分档，对比模型成本与补偿支出 |
| 3. 数据 | [step3_data.py](../../../apps/03-support-assistant-credits/step3_data.py) | 账单记录、证据规则、唯一的写接口 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/03-support-assistant-credits/step4_request_path.py) | 路由、策略引擎、额度上限、幂等写入、转人工 |
| 5. Eval | [step5_evals.py](../../../apps/03-support-assistant-credits/step5_evals.py) | 用「读账本」的方式给攻击脚本打分 |
| 6. 失效模式 | [step6_failures.py](../../../apps/03-support-assistant-credits/step6_failures.py) | 虚假申诉、计费系统故障、刷补偿 |
| 7. 发布 | [step7_rollout.py](../../../apps/03-support-assistant-credits/step7_rollout.py) | 逐级签批、逐步放开额度、写操作单独开关 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 03: Telecom support assistant that can issue credits](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/03-support-assistant-credits/README.md)，作者 Priyanka Vergadia。</sub>
