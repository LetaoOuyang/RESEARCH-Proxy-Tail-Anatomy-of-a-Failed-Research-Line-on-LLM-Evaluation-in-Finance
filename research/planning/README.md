# Planning a fixed-size contamination audit

<p><a href="audit_frontier.py" title="Frontier calculation"><img src="../../assets/readme/guide/frontier.svg" alt="Frontier calculation" width="26%" height="42" align="top"></a><a href="record.md" title="Research record"><img src="../../assets/readme/guide/record-link.svg" alt="Research record" width="21%" height="42" align="top"></a><a href="frontier_results.json" title="Computed frontier"><img src="../../assets/readme/guide/results-link.svg" alt="Computed frontier" width="20%" height="42" align="top"></a><a href="test_audit_frontier.py" title="Tests"><img src="../../assets/readme/guide/tests.svg" alt="Tests" width="15%" height="42" align="top"></a><a href="../certificates/README.md" title="Metric bounds"><img src="../../assets/readme/guide/limits.svg" alt="Metric bounds" width="18%" height="42" align="top"></a></p>

Given a finite population, fixed test predictions and a target fraction of stable labels, the planner finds the smallest audit size that would establish the target **if the audit found zero contaminated documents**.

This distinction matters when budgeting an audit. The calculation gives the sample size needed for a particular outcome. The chance of observing that outcome depends on the unknown contamination count.

## Compute the frontier

Run from the repository root with the Python standard library.

```powershell
python -m research.planning.audit_frontier
python -m unittest research.planning.test_audit_frontier -v
```

The first command writes `frontier_results.json` using hypothetical population sizes, shard counts and vote patterns. Elapsed time changes on rerun. The [source hashes](source_hashes.json) identify the original calculation inputs.

```python
from research.planning.audit_frontier import (
    minimum_zero_audit, coverage_plan,
)

n = minimum_zero_audit(N=1000, B=3, alpha="1/20")
votes = [[11, 0, 0], [8, 2, 1], [6, 5, 0]]
plan = coverage_plan(
    1000, votes, q="2/3", alpha="1/20"
)
```

`minimum_zero_audit` targets the document budget `B`. `coverage_plan` uses the votes to find the budget compatible with a target stable fraction `q` and then computes the audit size.

`votes[j][c]` counts votes for class `c` at test point `j`. All rows must have the same number of classes and the same total number of shards. Ties go to the smallest class index. Supply `alpha` and `q` as integers, fractions or exact decimal or fraction strings. Floats are rejected to preserve strict decision boundaries.

The [collective-metric checker](../certificates/README.md) needs individual head predictions because it tracks the same affected heads across test points.

## Conditions for using the result

Before sampling, fix the population version, shared core, model, shard mapping, test points, vote margins, audit size and sampling mechanism.

The calculation assumes uniform sampling without replacement, correct audit judgements and an unchanged shared core. Each contaminated document can affect at most one shard when removed. An edit that changes document IDs can affect two shards and requires a revised budget.

If the actual audit has `x > 0` findings, use `research.local.audit.audit_upper(N, n, x, alpha)` and recompute coverage with that upper bound. Retain a failed decision if the target is missed. Repeatedly extending the sample until a fixed-time interval passes invalidates its original coverage guarantee.

The reported fraction measures label stability under the declared vote changes. Accuracy and the width of a metric interval are separate quantities.

## Comparing audit designs

The later calculations ask when knowing the location of contamination improves on a total-count bound. The [impact analysis](impact_report.md) and [threshold results](threshold_results.json) establish the comparison cases.

**Localisation.** The [protocol](LOCALIZATION_PROTOCOL.md) covers 20 original threshold comparisons, eight conjunctive constructions, 16 star constructions and four cases with analytic bounds only. The strong simple control is `min(Box, TotalK)`. The four bounds-only cases do not establish globally optimal numerical solutions.

<details>
<summary>Comparison data and implementation</summary>

- [Comparison table](localization_table.md)
- [Results](localization_results.json)
- [Implementation](run_localization.py)

</details>

**Randomisation.** The [protocol](RANDOMIZATION_PROTOCOL.md) evaluates 32 homogeneous threshold constructions. It computes the exact risk at the proposed audit size, the risk with one fewer document and the minimum sample size. The calculation consumes the completed localisation results.

<details>
<summary>Comparison data and proof</summary>

- [Comparison table](randomization_table.md)
- [Results](randomization_results.json)
- [Proof](../theory/randomized_audit.md)

</details>

With the preceding threshold inputs in place, run the two calculations in order.

```powershell
python -m research.planning.run_localization
python -m research.planning.run_randomization
```

The [Stage A runner](../REPRODUCE.md) rebuilds the dependencies in sequence. The [original I/O failure record](localization_io_failure.json) preserves the interrupted Windows run. The subsequent regression checks cover replacement of the result file.
