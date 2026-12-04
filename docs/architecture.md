# Architecture

Declare named binary drivers in a directed acyclic graph. Each driver has an exact conditional probability table over its parents. Each cost group has a conditional outcome table over named drivers and is conditionally independent given them. Validate missing assignments, duplicate keys, cycles and rows whose probabilities do not sum to one. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `job_cost_risk_workbench/scenario.py` | #2 JR-01 | 1 | Define cost outcomes and driver tables. |
| `job_cost_risk_workbench/distribution.py` | #3 JR-02 | 1 | Build sparse exact convolution. |
| `job_cost_risk_workbench/inference.py` | #4 JR-03 | 1 | Infer shared drivers by factor elimination. |
| `job_cost_risk_workbench/oracle.py` | #5 JR-04 | 1 | Check independent and dependent cases. |
| `job_cost_risk_workbench/metrics.py` | #6 JR-05 | 1 | Explain exact budgets and quantiles. |
| `job_cost_risk_workbench/browser.py` | #7 JR-06 | 1 | Build the offline estimate view and export. |
| `job_cost_risk_workbench/verification.py` | #7 JR-06 | 1 | Build the offline estimate view and export. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
