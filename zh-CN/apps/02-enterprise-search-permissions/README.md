# App 02：遵守权限的银行文档搜索

员工提一个问题，拿到的带引用答案只用他能打开的那些文档构建。

[阅读对应配方](../../../02-engineering/recipes/1-knowledge-systems/02-enterprise-search-permissions/README.md)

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
| 1. 澄清 | [step1_clarify.py](../../../apps/02-enterprise-search-permissions/step1_clarify.py) | 默认拒绝（fail closed），以及「不存在」和「无权限」给同一个回复 |
| 2. 数字 | [step2_numbers.py](../../../apps/02-enterprise-search-permissions/step2_numbers.py) | 负载、成本、索引体积，以及单个用户能看到多少 |
| 3. 数据 | [step3_data.py](../../../apps/02-enterprise-search-permissions/step3_data.py) | 嵌套用户组、继承与显式拒绝、副本同步 |
| 4. 请求路径 | [step4_request_path.py](../../../apps/02-enterprise-search-permissions/step4_request_path.py) | 检索内部做权限过滤、二次复核、引用校验 |
| 5. Eval | [step5_evals.py](../../../apps/02-enterprise-search-permissions/step5_evals.py) | 泄露测试、黄金集、索引与源系统比对 |
| 6. 失效模式 | [step6_failures.py](../../../apps/02-enterprise-search-permissions/step6_failures.py) | 身份服务故障、共享缓存、过度共享的文档 |
| 7. 发布 | [step7_rollout.py](../../../apps/02-enterprise-search-permissions/step7_rollout.py) | 零泄露门禁、分阶段放量、每个数据源一个开关 |

所有数据都是编的。这是教学应用，不是生产代码。

---

<sub>本页译自 [App 02: Search over bank documents that respects permissions](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/02-enterprise-search-permissions/README.md)，作者 Priyanka Vergadia。</sub>
