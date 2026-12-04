# Job Cost Risk Workbench

Small service business job estimate scenario planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8858/ in Chrome.

    python -m job_cost_risk_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline exact cost engine for dependent outcomes, shared-driver factors, sparse cent distributions and budget checks. Extend it to cross-job drivers and larger saved comparisons.

**Score.** Count wrong probability masses, exact costs and quantiles against exhaustive independent and dependent references. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Solve exact job cost distributions with shared drivers. Match the complete distribution, expected cost and quantiles on 280 independent and 60 dependent small jobs using exhaustive references. The original 80th percentile is 250 cents and overrun chance is one eighth. | 109 | [#1](https://github.com/jortega0033/job-cost-risk-workbench/issues/1) |
| 2 | Drivers shared across jobs. Sixty linked-job cases match exact enumerated portfolio mass. | 91 | [#9](https://github.com/jortega0033/job-cost-risk-workbench/issues/9) |
| 3 | Budget and scope variants. Seventy variants reproduce the independent cost deltas. | 86 | [#10](https://github.com/jortega0033/job-cost-risk-workbench/issues/10) |
| 4 | Incremental distribution updates. One hundred edits agree with a fresh elimination. | 88 | [#11](https://github.com/jortega0033/job-cost-risk-workbench/issues/11) |
| 5 | Large exact distributions. Fifty expanded cases preserve exact mass and bounded statuses. | 91 | [#12](https://github.com/jortega0033/job-cost-risk-workbench/issues/12) |
| 6 | Estimate scenario bundles. Thirty bundles replay every view and exported threshold. | 87 | [#13](https://github.com/jortega0033/job-cost-risk-workbench/issues/13) |

Phase 1 is estimated at 109 engineer hours. The full program is estimated at 552 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/job-cost-risk-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
