# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `job_cost_risk_workbench/server.py` | JR-01 | Loopback entry point and static resource allowlist. |
| `job_cost_risk_workbench/scenario.py` | JR-01 | Define costs and exact chances. |
| `job_cost_risk_workbench/distribution.py` | JR-02 | Build exact sparse convolution. |
| `job_cost_risk_workbench/metrics.py` | JR-03 | Compute and explain budget results. |
| `job_cost_risk_workbench/oracle.py` | JR-04 | Compare an independent scenario enumeration. |
| `job_cost_risk_workbench/browser.py` | JR-05 | Build estimate and budget comparison views. |
| `job_cost_risk_workbench/verification.py` | JR-06 | Connect offline estimate replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
