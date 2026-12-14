# 应用

每篇[配方](../02-engineering/recipes/README.md)配一个。这是 30 天连载，所以到 12 月 30 日为止每天会随配方来一个新应用。所有应用结构一样，读懂一个就能读懂全部。

```
step1_clarify.py        需求，写成代码
step2_numbers.py        负载、成本、那个起决定作用的数字
step3_data.py           数据，以及谁能看到
step4_request_path.py   设计的核心
step5_evals.py          你怎么知道它有效
step6_failures.py       它坏掉时会发生什么
step7_rollout.py        门禁、阶段、回滚
app.py                  把七步全跑一遍
test_app.py             证明它是对的
```

## 跑一个

Python 3.9 或更高版本。什么都不用装。

```bash
cd apps/01-answer-framework
```

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

## 用真实模型

默认情况下，每个应用都用一个很小的离线替身来模拟模型，所以结果每次都一样，也不花钱。要调用 Claude（需要 Python 3.10 或更高版本，费用计入你的账户）：

```bash
pip install anthropic
```

```bash
export ANTHROPIC_API_KEY=your-key
```

```bash
FDE_LIVE=1 python3 app.py
```

设置 `FDE_MODEL` 可以换用别的模型。调用代码在 [common/llm.py](../../apps/common/llm.py)。

这些都是教学应用：数据是编的，外部系统是在内存里模拟的。

---

<sub>本页译自 [The apps](https://github.com/priyankavergadia/fde-cookbook/blob/main/apps/README.md)，作者 Priyanka Vergadia。</sub>
