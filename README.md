# Model Bench results summary

Generated locally: 12/19/2026, 2:41:14 AM
Mode: real · Input: Project · Mapping the AI Industry: Pioneers, Builders & Educators · Baseline id: bench_mxti8j8l

Prompt set: 2026.12.3-guidance
## Route summary

| Route | Runs | Attempts | Retries | JSON 1st | JSON final | Semantic | Passed outcome | Median TTFT | Median total | Tokens in/out | Cost | Cost / passed outcome |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Anthropic: Claude Haiku 5.5 · OpenRouter | 1 | 2 | 1 | 0/1 (0%) | 1/1 (100%) | 1/1 (100%) | 1/1 (100%) | 11386 ms | 34703 ms | 12978/7774 | $0.0052 | $0.0052 |
| DeepSeek: DeepSeek V4.1 Flash 1214 · OpenRouter | 1 | 2 | 1 | 0/1 (0%) | 1/1 (100%) | 1/1 (100%) | 1/1 (100%) | 10543 ms | 36973 ms | 8442/9069 | $0.0057 | $0.0057 |

## Per-task breakdown

| Task | Route | Runs | JSON 1st | JSON final | Semantic | Passed outcome | Retries | Median total | Cost / passed outcome |
|---|---|---|---|---|---|---|---|---|---|
| Project research packet | Anthropic: Claude Haiku 5.5 · OpenRouter | 1 | 0/1 | 1/1 | 1/1 | 1/1 | 1 | 34703 ms | $0.0052 |
| Project research packet | DeepSeek: DeepSeek V4.1 Flash 1214 · OpenRouter | 1 | 0/1 | 1/1 | 1/1 | 1/1 | 1 | 36973 ms | $0.0057 |

## Per-run results

| Route | Task | Input | Trial | Status | JSON 1st | JSON final | Semantic | Passed | Attempts | Tokens in/out | TTFT | Total | Cost | Failure | Prompt parts | Injected |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Anthropic: Claude Haiku 5.5 · OpenRouter | Project research packet | real · Project · Mapping the AI Industry: Pioneers, Builders & Educators | 1 | passed | no | yes | yes | yes | 2 | 12978/7774 | 11386 ms | 34703 ms | $0.0052 | — | System + User | injected schema |
| DeepSeek: DeepSeek V4.1 Flash 1214 · OpenRouter | Project research packet | real · Project · Mapping the AI Industry: Pioneers, Builders & Educators | 1 | passed | no | yes | yes | yes | 2 | 8442/9069 | 10543 ms | 36973 ms | $0.0057 | — | System + User | injected schema |

## Metric definitions

- **Runs** — Completed route × task × input × trial result chains. Runs is NOT the number of API calls — see Attempts and Retries.
- **Attempts** — Total model API calls made across a route's runs. Attempts counts API calls; Runs counts result chains.
- **Retries** — Runs that needed the one repair attempt. Retries does not count normal trials or repeated benchmark runs.
- **JSON 1st** — First attempt was schema-valid, before any repair. JSON 1st does not mean the answer was correct or semantically valid.
- **JSON final** — Schema-valid after at most one repair retry. Valid JSON is not the same as a correct answer.
- **Semantic** — Final JSON also passed deterministic task rubric + known-list checks. Semantic does NOT prove factual truth, writing quality or safety.
- **Passed outcome** — Run finished as passed: final JSON valid AND semantic checks passed. A schema-valid JSON reply that fails semantic checks is not a passed outcome.
- **Median TTFT** — Median time to first streamed token across runs. TTFT is not total run time and is not available for non-streaming providers.
- **Median total** — Median end-to-end run duration across runs. Median total is descriptive for this small sample, not a guaranteed latency.
- **Cost** — Sum of local cost receipts for all attempts in the route. Cost is not guaranteed to match your provider bill.
- **Cost / passed outcome** — Total route cost ÷ number of passed outcomes. A low cost per passed outcome is not useful if the sample is tiny or the task set is too easy.
- **What Model Bench does NOT measure** — truth, factual accuracy, writing quality, style, safety or human preference. Valid JSON is not the same as a correct answer; Semantic is not a truth score.
- **Worked example** — Worked example: 4 runs → 3 JSON 1st · 4 JSON final · 3 Semantic · 3 Passed outcome; 1 retry (5 attempts) · median TTFT 420 ms · median total 1,800 ms · cost $0.012 · $0.004 per passed outcome.
