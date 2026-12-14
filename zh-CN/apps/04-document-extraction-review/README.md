# App 04：把保险理赔文档变成结构化记录

一份理赔单进来，代码检查模型读到了什么，凡是可疑的都转给人。

[阅读对应配方](../../../02-engineering/recipes/1-knowledge-systems/04-document-extraction-review/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/04-document-extraction-review/step1_clarify.py) | 关键字段、复核人力、时限 |
| 2. 数字 | [step2_numbers.py](../../../apps/04-document-extraction-review/step2_numbers.py) | 各通道成本、复核产能、漏出去的错 |
| 3. 数据 | [step3_data.py](../../../apps/04-document-extraction-review/step3_data.py) | 带来源行的强类型字段、校验与依据核对 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/04-document-extraction-review/step4_request_path.py) | 抽取、校准后的置信分、复核队列、幂等写入 |
| 5. Eval | [step5_evals.py](../../../apps/04-document-extraction-review/step5_evals.py) | 对自动通过的记录做随机抽检，确保没有漏项 |
| 6. 失效模式 | [step6_failures.py](../../../apps/04-document-extraction-review/step6_failures.py) | 重复投递、死信、积压、流量突增 |
| 7. 发布 | [step7_rollout.py](../../../apps/04-document-extraction-review/step7_rollout.py) | 复核率从 100% 降到 7%，且只在抽检证据支持时才降 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 04: Insurance claim documents into structured records](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/04-document-extraction-review/README.md)，作者 Priyanka Vergadia。</sub>
