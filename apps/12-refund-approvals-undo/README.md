# App 12: Approvals and undo for an agent that refunds money

The agent proposes a refund, code decides who must sign off, and every refund can be cancelled, taken back or sent to recovery depending on how far it got.

[Read the recipe](../../02-engineering/recipes/2-agents/12-refund-approvals-undo/README.md)

## Run it

Python 3.9 or newer. Nothing to install, and no API key.

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

To read the customer's reason with Claude instead of the offline stand-in, see [Using a real model](../README.md#using-a-real-model).

## The seven steps in code

| Step | File | What it does |
|---|---|---|
| 1. Clarify | [step1_clarify.py](step1_clarify.py) | Who may approve what, and what undo means |
| 2. Numbers | [step2_numbers.py](step2_numbers.py) | Refunds per tier against reviewer capacity |
| 3. Data | [step3_data.py](step3_data.py) | Orders, limits, an append-only ledger |
| 4. Request path | [step4_request_path.py](step4_request_path.py) | Risk tiers, holds, approvals tied to a hash, release and undo |
| 5. Evals | [step5_evals.py](step5_evals.py) | Routing cases, nine undo paths, planted bad cases |
| 6. Failure modes | [step6_failures.py](step6_failures.py) | Bulk cancel after a bad rule, overdue queue |
| 7. Rollout | [step7_rollout.py](step7_rollout.py) | Staged limits with four sign-offs |

All data is made up. This is a teaching app, not production code.
