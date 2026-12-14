# App 13：服务 40 个团队、3 家模型供应商的 LLM 网关

各团队用自己的 key 调同一个端点；网关持有各家的供应商 key、按团队限流、供应商故障时自动降级，并记录每个团队花了多少。

[阅读对应配方](../../../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md)

## 运行

Python 3.9 或更高版本。不用安装任何东西，也不需要 API key。

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

想用 Claude 代替离线替身来让模拟供应商作答，见[用真实模型](../README.md#用真实模型)。

## 七步，对应到代码

| 步骤 | 文件 | 它做什么 |
|---|---|---|
| 1. 澄清 | [step1_clarify.py](../../../apps/13-llm-gateway/step1_clarify.py) | 用户是谁，以及网关绝对不能做什么 |
| 2. 数字 | [step2_numbers.py](../../../apps/13-llm-gateway/step2_numbers.py) | 每分钟 token 数、成本、可接受的不可用时间 |
| 3. 数据 | [step3_data.py](../../../apps/13-llm-gateway/step3_data.py) | 虚拟 key、供应商 key、路由、价格 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/13-llm-gateway/step4_request_path.py) | 校验 key、令牌桶限流、带熔断的降级、计量 |
| 5. Eval | [step5_evals.py](../../../apps/13-llm-gateway/step5_evals.py) | 植入密钥、团队隔离、供应商故障演练 |
| 6. 失效模式 | [step6_failures.py](../../../apps/13-llm-gateway/step6_failures.py) | 脱敏日志不阻塞请求路径、坏配置直接拒绝 |
| 7. 发布 | [step7_rollout.py](../../../apps/13-llm-gateway/step7_rollout.py) | 迁移分批、限额先只观察、发布门禁 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 13: LLM gateway for 40 teams and 3 model providers](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/13-llm-gateway/README.md)，作者 Priyanka Vergadia。</sub>
