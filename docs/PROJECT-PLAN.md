# Job Cost Risk Workbench

Phase 1 of [the program](https://github.com/jortega0033/job-cost-risk-workbench/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| As a small service business owner, I want to model several costs affected by the same event | Enter an exact driver graph and conditional cost groups | The shared driver fixture has totals 150 and 300 with one-half mass each |
| As a small service business owner, I want to see the chance of missing a budget | Report exact mass, expectation and quantiles from the selected input | The independent example gives an 80th percentile of 250 and overrun chance 1/8 |
| As a small service business owner, I want to share a reproducible estimate | Save exact inputs and the verified distribution | Offline Chrome reopen and export retain every fraction |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable scenario revisions and exact saved results.

Phase 1 supports 40 cost groups, 12 named binary drivers, up to six outcomes per conditional row and integer cents. Enter driver probability tables and conditional costs. A support, table or time cap yields an incomplete result.

### Core method

1. Declare named binary drivers in a directed acyclic graph. Each driver has an exact conditional probability table over its parents. Each cost group has a conditional outcome table over named drivers and is conditionally independent given them. Validate missing assignments, duplicate keys, cycles and rows whose probabilities do not sum to one.
2. Build sparse maps from total cents to rational mass. The independent layer starts with mass one at zero, convolves each group, and merges equal cent totals. For dependent inference use tables keyed by live driver assignments with one sparse map per row. Multiply factors by joining assignments and convolving costs. Eliminate a driver by adding compatible rows over its values. Add each driver probability factor once. Choose a deterministic minimum-fill elimination order with stable key ties.
3. Check nonnegative masses and verify after each join and elimination against a parallel scalar factor contraction with all costs mapped to zero. A conditioned factor row can carry less than one mass, and the final distribution must sum to one. An incomplete result preserves the last verified trace and does not publish final quantiles.
4. Use direct enumeration of driver assignments and conditional outcome tuples as the independent reference. Recompute exact expected cents, the smallest total reaching each quantile, and the probability strictly above budget. Show source outcome IDs for a selected total via a bounded backward trace.

### Data contracts

- Driver table maps each parent assignment to two chances. Cost group table maps driver assignments to up to six keyed cost outcomes with rational mass.
- Run has exact ordered cent masses, final or incomplete status, conditional mass traces and source revision.

### Benchmark case

Use JR-Large with 12 binary drivers in a chain. The first is fair. Each later driver repeats its parent with probability 3/4. Define 40 cost groups attached in order to adjacent driver pairs, cycling through the 11 pairs. Each pair assignment chooses six cent outcomes of weight 1/6 and amounts 0 through 5 plus the number of high drivers in that pair. The loose support cap is 300 sums. Record CPU, Python version, peak factor rows, elapsed time and final mass. Phase 1 targets a complete exact run within 120 seconds on the recorded CPU.

### Local workflow and failure boundaries

Run both inference paths through the local CLI on the pinned cases. Phase 1 keeps the offline Chrome view small. Save exact distributions and show one budget threshold and source explanation. Reopen, export and compare the same revision.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Independent A is 100 or 200 at equal chances. Independent B is 50 with chance 3/4 or 100 with chance 1/4. Totals 150, 200, 250 and 300 have masses 3/8, 1/8, 3/8 and 1/8. The mean is 425/2 cents, the 80th percentile 250 and the chance above 250 is 1/8.
2. One binary driver is equally likely low or high. A and B cost 100 and 50 at low, and 200 and 100 at high. Totals 150 and 300 each have mass 1/2. Mean is 225 and overrun chance above 250 is 1/2.
3. A driver cycle or a conditional row with mass 3/4 fails before search.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/job-cost-risk-workbench/issues/1) lists the finish line. Estimated effort is 109 engineer hours.

1. Match the complete distribution, expected cost and quantiles on 280 independent and 60 dependent small jobs using exhaustive references. The original 80th percentile is 250 cents and overrun chance is one eighth.
2. Check exact mass after every convolution, join and elimination with the appropriate conditioned scalar mass. The final distribution has mass one.
3. Complete the 40-group, 12-driver JR-Large fixture within 120 seconds on the recorded CPU with exact mass.
4. In offline Chrome, inspect the distribution and a budget explanation, save, reopen and export the same exact result. Run the Python suite on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 JR-01 | Define cost outcomes and driver tables | Current scaffold | 18 |
| #3 JR-02 | Build sparse exact convolution | #2 | 17 |
| #4 JR-03 | Infer shared drivers by factor elimination | #3 | 22 |
| #5 JR-04 | Check independent and dependent cases | #2 | 20 |
| #6 JR-05 | Explain exact budgets and quantiles | #4, #5 | 16 |
| #7 JR-06 | Build the offline estimate view and export | #6 | 16 |

JR-01 freezes the driver and outcome formats. JR-02 verifies the independent convolution before JR-03 builds dependent inference. JR-04 can build the reference in parallel. JR-05 and JR-06 expose checked metrics and the offline workflow.
