# 七步答题法

每一篇配方、每一个应用，都走同样的七步。45 分钟的面试能用它，真实的设计评审也能用它。

| 步骤 | 分钟 | 你在回答的问题 | 对应每个应用里的文件 |
|---|---|---|---|
| 1. **澄清** | 5 | 谁用它、做什么任务、答错了代价是什么？ | `step1_clarify.py` |
| 2. **数字** | 5 | 多少请求、多少成本、要多快？哪一个数字决定了整个设计？ | `step2_numbers.py` |
| 3. **数据** | 5 | 数据在哪、谁拥有、谁能看、多久变一次？ | `step3_data.py` |
| 4. **请求路径** | 12 | 从问题到答案之间发生了什么？ | `step4_request_path.py` |
| 5. **Eval** | 7 | 上线前和上线后，你怎么知道它是对的？ | `step5_evals.py` |
| 6. **失效模式** | 5 | 哪里会坏，坏了之后用户拿到的是什么？ | `step6_failures.py` |
| 7. **发布** | 4 | 谁先用、你盯什么指标、怎么回滚？ | `step7_rollout.py` |

最后留 2 分钟给提问。

AI 工程师面试重点压在第 2、4、5 步；FDE 面试重点压在第 1、3、7 步，因为这份工作就是让系统在**某一个客户真实的约束**里跑起来。但不管哪种面试，七步你都得会。

想看完整示范：[配方 01](../../02-engineering/recipes/1-knowledge-systems/01-answer-framework/README.md)。

---

<sub>本页译自 [The seven-step answer](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/seven-step-answer.md)，作者 Priyanka Vergadia。</sub>
