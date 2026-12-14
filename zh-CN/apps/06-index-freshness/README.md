# App 06：不再引用已删除的文档

某份制度在源端被删掉了，即使它的切片还在索引里，助手也不会再引用它。

[阅读对应配方](../../../02-engineering/recipes/1-knowledge-systems/06-index-freshness/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/06-index-freshness/step1_clarify.py) | 什么算「已删除」，以及时间预算是多少 |
| 2. 数字 | [step2_numbers.py](../../../apps/06-index-freshness/step2_numbers.py) | 抓取耗时、重建带来的陈旧度、embedding 成本 |
| 3. 数据 | [step3_data.py](../../../apps/06-index-freshness/step3_data.py) | 数据源、稳定 ID、文档登记表 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/06-index-freshness/step4_request_path.py) | 变更捕获、双通道队列、墓碑标记、检索时查登记表 |
| 5. Eval | [step5_evals.py](../../../apps/06-index-freshness/step5_evals.py) | 埋一个事实、改掉文档、再问一次 |
| 6. 失效模式 | [step6_failures.py](../../../apps/06-index-freshness/step6_failures.py) | 带熔断的对账、答案缓存、备份恢复 |
| 7. 发布 | [step7_rollout.py](../../../apps/06-index-freshness/step7_rollout.py) | 门禁、一次只切一个数据源、可回滚 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 06: Stop quoting deleted documents](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/06-index-freshness/README.md)，作者 Priyanka Vergadia。</sub>
