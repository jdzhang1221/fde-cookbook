# App 01：给暖通（HVAC）现场工程师的助手

工程师问一个故障码，拿到带编号的步骤，每一步都标注它出自手册的哪一页。

[阅读对应配方](../../02-engineering/recipes/1-knowledge-systems/01-answer-framework/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/01-answer-framework/step1_clarify.py) | 需求范围，以及什么明确不做 |
| 2. 数字 | [step2_numbers.py](../../../apps/01-answer-framework/step2_numbers.py) | 请求量、单次成本、盈亏平衡点 |
| 3. 数据 | [step3_data.py](../../../apps/01-answer-framework/step3_data.py) | 按品牌划分的访问权限、会替代旧页面的技术通告、去除个人信息 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/01-answer-framework/step4_request_path.py) | 带过滤的检索、生成、引用与警示校验 |
| 5. Eval | [step5_evals.py](../../../apps/01-answer-framework/step5_evals.py) | 带「零漏检」安全门禁的黄金集 |
| 6. 失效模式 | [step6_failures.py](../../../apps/01-answer-framework/step6_failures.py) | 检索无命中、无信号、模型挂掉 |
| 7. 发布 | [step7_rollout.py](../../../apps/01-answer-framework/step7_rollout.py) | 影子、试点、放量与回滚 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 01: Assistant for HVAC field technicians](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/01-answer-framework/README.md)，作者 Priyanka Vergadia。</sub>
