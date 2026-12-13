# App 13: LLM gateway for 40 teams and 3 model providers

Teams call one endpoint with their own key; the gateway holds the provider keys, limits each team, falls back when a provider fails and records what each team spends.

[Read the recipe](../../02-engineering/recipes/3-serving-and-cost/13-llm-gateway/README.md)

## Run it

Python 3.9 or newer. Nothing to install, and no API key.

```bash
python3 app.py
```

```bash
python3 -m unittest -v
```

To have the fake providers answer with Claude instead of the offline stand-in, see [Using a real model](../README.md#using-a-real-model).

## The seven steps in code

| Step | File | What it does |
|---|---|---|
| 1. Clarify | [step1_clarify.py](step1_clarify.py) | Users and what the gateway must never do |
| 2. Numbers | [step2_numbers.py](step2_numbers.py) | Tokens per minute, cost, downtime budget |
| 3. Data | [step3_data.py](step3_data.py) | Virtual keys, provider keys, routes, prices |
| 4. Request path | [step4_request_path.py](step4_request_path.py) | Key check, token bucket, fallback with a circuit breaker, metering |
| 5. Evals | [step5_evals.py](step5_evals.py) | Planted secrets, team isolation, provider outage drill |
| 6. Failure modes | [step6_failures.py](step6_failures.py) | Redacted logging off the request path, bad config rejected |
| 7. Rollout | [step7_rollout.py](step7_rollout.py) | Migration waves, observe-only limits, release gate |

All data is made up. This is a teaching app, not production code.
