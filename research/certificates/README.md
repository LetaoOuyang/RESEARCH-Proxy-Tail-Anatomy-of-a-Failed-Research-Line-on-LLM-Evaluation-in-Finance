# Accuracy and macro-F1 under shared shard contamination

[Mathematical argument](../theory/collective_metrics.md) · [Checker](collective.py) · [Examples](run_examples.py) · [Tests](test_collective.py) · [Audit planning](../planning/README.md)

A contaminated shard can affect many test points at once. This checker selects a common set of affected shard heads across the entire test set, then bounds accuracy and macro-F1 under the allowed changes to those heads.

The calculation is offline and uses fixed predictions. The supplied audit example is a mathematical construction. Its zero findings are an input assumption.

## Run the checks

From the repository root, run the examples and unit tests.

```powershell
python -m research.certificates.run_examples
python -m unittest research.certificates.test_collective -v
```

For the original example input at `research/experiments/collective_metrics/audit_example.json`, the exact calculation is:

```powershell
$dir = "research/experiments/collective_metrics"
python -m research.certificates.collective `
  "$dir/audit_example.json" `
  "$dir/audit_certificate.json" `
  --method exact
```

## Input contract

Set `input_kind` to `head_predictions`. Each row of `votes_by_example_and_head` represents a test point. Each column contains the class prediction of the same shard head across every row. Preserving that identity is what allows the checker to impose a shared contamination budget.

The [planner](../planning/README.md) accepts per-class vote counts instead. Those counts discard the head identities needed here.

Supply the fixed test `labels` and the number of `classes`, at least two. Ties go to the smallest class index. Choose one specification for the budget.

- `budget` gives the maximum number of heads whose outputs may change.
- `audit` supplies the finite population size, fixed sample size, number of findings and alpha. The audit calculation converts these into an upper bound on contaminated documents.

A document bound transfers to a head bound when the shared core is trustworthy, training is local to each shard and stable IDs ensure that deleting one document affects at most one shard. A shared-backbone change or a modification spanning two IDs requires a different conversion.

## Choosing the calculation

**`component`** bounds true and false positives for each class within each affected-head set. Combining the component bounds gives a conservative macro-F1 envelope. Different classes may attain their endpoints under different changes.

**`exact`** uses dynamic programming over joint true-positive and prediction counts. It finds the attainable extremes in the declared model, where selected heads may freely change every output. Actual retraining can impose additional constraints.

Both methods enumerate shared head subsets. Exceeding `--max-subsets` or `--max-states` stops the calculation. A partial search cannot establish the certificate.

Endpoints are recorded as exact fractions and outward-rounded floating-point displays. Macro-F1 averages over all declared classes. A class with zero true and predicted support contributes zero.

## Interpreting coverage

For a fixed finite corpus and a correctly conducted random audit, both metric bounds follow from the same event, `K_true <= K_upper`. This gives simultaneous coverage at the declared level without splitting alpha between the metrics.

The coverage concerns the audit's randomness. It assumes the sampling design and stopping time were fixed in advance. Future-population performance, corpus rights, timestamp accuracy, parser validity, training determinism and backbone provenance require separate evidence. The output records these premises alongside the bounds.
