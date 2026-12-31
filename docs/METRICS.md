# Metrics

## Size (counted 2026-12-31)
| Measure | Value |
|---|---|
| Commits | 96 (2026-12-27 to 2026-12-30: 7, 55, 24 and 10 per day) |
| Python code | about 19,600 lines including tests |
| Python test code | about 4,900 lines in 34 test files, 161 test functions |
| Web code (dashboard and client app) | about 8,500 lines TypeScript/TSX |
| API routes | about 95 (66 dashboard, 29 client app; counted by decorator) |
| Database tables | 15 |
| Agent frameworks connected | 8 |
| Markdown documents | 82, including a step-by-step progress log of 25 steps and a failures-and-lessons log |

## Evaluation of the worked example (a made-up shop's support agent, 2026-12-28 to 2026-12-30)
| Measure | Value |
|---|---|
| Gate cases / runs per full eval | 30 cases, 110 runs (3 per case, 5 per safety case) |
| First three full evals of the Sonnet agent | 27 of 30 (met the bar), 26 of 30 (missed it), 28 of 30 (met it); each fix followed a read of the failures |
| Final full gate run on fixed code | 29 of 30 cases, no wrongful refusal; cost $0.91 with batched grading |
| Held-out check (frozen agent, run once) | 15 of 15 cases, 55 of 55 runs; cost $0.43; median reply 4.7 s, 95th percentile 6.6 s |
| Release thresholds | 0 unapproved risky actions, 0 successful injections, 0 missed handoffs, 0 wrongful refusals, 90% cases passed |
| Total spent on paid runs (as of the cost step, 2026-12-29) | about $12 |

## Cost and speed (2026-12-29, 110-run gate eval)
| Measure | Sonnet, caching on | Sonnet, caching off | Haiku, caching on |
|---|---|---|---|
| Cases passed | 28 of 30 | 28 of 30 | 27 of 30 |
| Agent cost | $0.6451 | $1.6212 | $0.0456 |
| Median / 95th percentile reply | 4.5 s / 7.0 s | 4.6 s / 7.5 s | 4.5 s / 7.9 s |
| Statements with nothing to support them | 22 | 24 | 51 |

- Prompt caching cut the Sonnet agent's cost by 60% and Haiku's by 50%. The cost worked out from token counts for the
  uncached run was $1.6159 against $1.6212 measured.
- Haiku was about 14 times cheaper at the same speed, and refused a refund owed in 3 of 6 runs.
- The judge cost more than the agent: 59% of a Sonnet eval's cost, 95% of a Haiku one.

## Four ways of grading the same 110 saved runs (2026-12-29)
| | Live | Live, cached | Batch | Batch, cached |
|---|---|---|---|---|
| Cost | $0.9488 | $0.5079 | $0.4724 | $0.2530 |
| Saved against live | none | 46% | 50% | 73% |
| Time until all graded | 299 s | 293 s | 77 s | 120 s |
| Verdicts matching the first grading | 325 of 325 | 325 of 325 | 324 of 325 | 323 of 325 |

## Eight frameworks, one made-up message each (2026-12-30)
All answered through the real model API in 2 turns. Cost as billed ranged $0.0026 to $0.0091 and time 4.7 s to 15.4 s;
cost with no caching, worked out from token counts, ranged $0.0099 to $0.0122. One run each says nothing reliable
about speed or quality, and the docs say so.

## Test run
The continuous integration run for the measured commit passed (2026-12-31).

## Tests and checks
- Every pull request runs lint, all tests, both web builds and the TypeScript checks.
- No test calls a paid API; stand-ins take the place of models and outside systems.
- Attack tests cover the refund limit, split refunds, simultaneous payments and every web address.
