# App 11：带引用的多 Agent 研究助手

六个读者在时间预算内分头研究一家目标公司，简报里只保留那些能在已存来源中逐字对上的句子。

[阅读对应配方](../../../02-engineering/recipes/2-agents/11-multi-agent-research/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来完成阅读、写作和校验，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/11-multi-agent-research/step1_clarify.py) | 「带引用」是什么意思，以及到点还没做完怎么办 |
| 2. 数字 | [step2_numbers.py](../../../apps/11-multi-agent-research/step2_numbers.py) | 阅读时间、token 账单、什么时候拆开才划算 |
| 3. 数据 | [step3_data.py](../../../apps/11-multi-agent-research/step3_data.py) | 存下来的来源与结论（含原文引用），按交易隔离 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/11-multi-agent-research/step4_request_path.py) | 带预算的读者、闭卷写作、引用校验器 |
| 5. Eval | [step5_evals.py](../../../apps/11-multi-agent-research/step5_evals.py) | 零虚假引用、植入错误、关键事实召回 |
| 6. 失效模式 | [step6_failures.py](../../../apps/11-multi-agent-research/step6_failures.py) | 限流叠加、搞错公司 |
| 7. 发布 | [step7_rollout.py](../../../apps/11-multi-agent-research/step7_rollout.py) | 先回测，再公开来源，最后进数据室 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 11: Multi-agent research assistant with citations](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/11-multi-agent-research/README.md)，作者 Priyanka Vergadia。</sub>
