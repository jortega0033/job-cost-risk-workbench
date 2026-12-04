# Job Cost Risk Workbench

Small service business job estimate scenario planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8858/ in Chrome.

    python -m job_cost_risk_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline cost-distribution engine with exact probabilities, quantiles and traceable scenarios. Extend it to shared risks, revised estimates and reproducible budget comparisons.

**Score.** Count wrong probability masses, quantiles and budget threshold results against exact scenario enumeration. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Explain exact cost and budget probabilities for a job estimate. Match the complete distribution, expected cost and quantiles of 280 exhaustive cases. The worked 80th percentile is 250 cents and overrun chance is one eighth. | 81 | [#1](https://github.com/jortega0033/job-cost-risk-workbench/issues/1) |
| 2 | Shared cost drivers. Sixty dependent scenario trees match exact enumerated masses. | 91 | [#9](https://github.com/jortega0033/job-cost-risk-workbench/issues/9) |
| 3 | Budget and scope variants. Seventy variants reproduce the independent cost deltas. | 86 | [#10](https://github.com/jortega0033/job-cost-risk-workbench/issues/10) |
| 4 | Incremental distribution updates. One hundred edits agree with a fresh convolution. | 88 | [#11](https://github.com/jortega0033/job-cost-risk-workbench/issues/11) |
| 5 | Large exact distributions. Fifty expanded cases preserve exact mass and ordered guarantees. | 91 | [#12](https://github.com/jortega0033/job-cost-risk-workbench/issues/12) |
| 6 | Estimate scenario bundles. Thirty bundles replay every view and exported threshold. | 87 | [#13](https://github.com/jortega0033/job-cost-risk-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 524 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/job-cost-risk-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
