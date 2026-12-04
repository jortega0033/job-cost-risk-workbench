# Job Cost Risk Workbench

Phase 1 of [the program](https://github.com/jortega0033/job-cost-risk-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| See what a job could cost | Show the whole exact distribution | There are four stated totals in the example |
| Check a budget threshold | Report exact overrun chance and quantiles | Chance above 250 cents is 1/8 |
| Reproduce a comparison | Pin the costs and chances used | A saved run and its export agree |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses up to 20 independent cost groups, six outcomes per group, integer cents and exact probability ratios. The user supplies all outcomes. Runs are bounded by a declared number of distinct totals.

### Core method

1. One group has mutually exclusive cost outcomes with rational probabilities summing to one. Groups are independent. Normalize duplicate amounts by adding their mass, validate probabilities and retain source outcome keys.
2. Start with total zero and mass one. Convolve one group at a time using sorted sparse totals, multiplying exact fractions and adding masses at equal cents. Track group boundaries and verify a mass total of one. If the support cap is reached, mark the result incomplete before returning any final quantile.
3. Find the smallest total whose cumulative mass reaches the requested quantile. Calculate the probability of strictly exceeding the budget. Recompute the table by enumerating complete outcome tuples on small cases. Keep group and outcome keys in the explanation for selected totals.

### Data contracts

- Estimate revision holds cost groups, outcome keys, integer cents, exact probabilities and budget. Distribution includes ordered cent and mass pairs, exact expectation and source revision.
- Report has exact quantile values, budget overrun mass and completed or incomplete status.

### Local workflow and failure boundaries

Open the two-group case, inspect the chance of going over budget and compare a revised estimate. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Group A is 100 or 200 with equal chance. B is 50 with chance 3/4 or 100 with chance 1/4. The totals 150, 200, 250 and 300 have masses 3/8, 1/8, 3/8 and 1/8.
2. The mean is 425/2 cents. The 80th percentile is 250, the 90th is 300 and the chance above 250 is 1/8.
3. A group with probabilities totalling 3/4 is invalid. Equal total values from different combinations merge into one row.

Match the complete distribution, expected cost and quantiles of 280 exhaustive cases. The worked 80th percentile is 250 cents and overrun chance is one eighth.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/job-cost-risk-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match the complete distribution, expected cost and quantiles of 280 exhaustive cases. The worked 80th percentile is 250 cents and overrun chance is one eighth.
2. Verify probability mass after each group and the incomplete status under a cap. Distinct outcomes with the same total contribute once to its combined mass.
3. In offline Chrome, compare two estimate revisions, inspect the source outcomes for a total and reopen and export the exact result.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 JR-01 Define costs and exact chances | The current scaffold | 13 |
| 2 | #3 JR-02 Build exact sparse convolution | #2 JR-01 | 13 |
| 3 | #4 JR-03 Compute and explain budget results | #3 JR-02 | 16 |
| 4 | #5 JR-04 Compare an independent scenario enumeration | #2 JR-01 | 13 |
| 5 | #6 JR-05 Build estimate and budget comparison views | #4 JR-03 | 13 |
| 6 | #7 JR-06 Connect offline estimate replay and export | #5 JR-04, #6 JR-05 | 13 |

Freeze inputs in JR-01. The engine follows JR-02 and JR-03. Reference work in JR-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
