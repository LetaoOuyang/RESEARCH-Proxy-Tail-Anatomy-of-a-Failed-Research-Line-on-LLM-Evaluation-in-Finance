# Evaluating fixed sentiment predictions

<p><a href="evaluate.py" title="Metric implementation"><img src="../../assets/readme/guide/metrics.svg" alt="Metric implementation" width="27%" height="42" align="top"></a><a href="reconstruct.py" title="Historical reconstruction"><img src="../../assets/readme/guide/history.svg" alt="Historical reconstruction" width="23%" height="42" align="top"></a><a href="test_evaluate.py" title="Tests"><img src="../../assets/readme/guide/tests.svg" alt="Tests" width="19%" height="42" align="top"></a><a href="../REPRODUCE.md" title="Stage A reproduction"><img src="../../assets/readme/guide/reproduce.svg" alt="Stage A reproduction" width="31%" height="42" align="top"></a></p>

This module reconstructs the earlier financial language-model project's public metrics and evaluates new sets of saved predictions. The two workflows run locally with Python 3.10 or later and NumPy. Neither requires model inference or access to old checkpoints.

## Reconstruct the historical summary

From the repository root, with the earlier project's `source_materials/FinLLM/docs/experiment-results.md` available, run:

```powershell
python -m research.evaluation.reconstruct
python -m unittest research.evaluation.test_evaluate -v
```

The first command rebuilds and overwrites `research/experiments/wp0_1/reconstruction.json`. It leaves the original experiment untouched. Randomised results depend on the NumPy version and seed. Runtime and hardware fields describe the current run.

The source project is [RESEARCH-Financial-Large-Language-Model](https://github.com/LetaoOuyang/RESEARCH-Financial-Large-Language-Model).

## Evaluate a new set of predictions

Freeze the model and test set before exporting one JSON object per row to a local working directory. This example expands a single record for readability. Save each record on one line in the JSONL file.

```json
{
  "id": "row-1",
  "family_id": "family-1",
  "event_id": "event-1",
  "target": "A",
  "available_at": "2024-01-01T12:00:00Z",
  "label": "neutral",
  "prediction": "neutral",
  "baseline_prediction": "bullish"
}
```

Every row needs `id`, `label`, `prediction` and at least one of `family_id` or `event_id`. Paired comparisons require `baseline_prediction` on every row, matched to the same observation.

The split and deduplication helpers use `available_at` and `target`. Preserve unknown dates as unknown and investigate missing event IDs before treating observations as independent.

```powershell
python -m research.evaluation.evaluate `
  runs/private/new_predictions.jsonl `
  runs/private/new_metrics.json `
  --repetitions 10000 --seed 130
```

The output contains aggregate statistics and the input SHA-256 digest. It omits source text, individual labels and predictions. Review the aggregate output before publication.

## Define the unit of analysis

Choose the unit before inspecting test labels. `chronological_split(records, train_end, development_end)` applies the preset time boundaries. Assign complete event families to partitions before selecting representatives within each partition.

`deduplicate_events(records)` keeps the earliest view of a reviewed event-target unit. Deleting late-arriving views before assigning families can make an event appear available earlier than it was. Selecting one row per event-target also changes the quantity being estimated.

The cluster bootstrap estimates **row-weighted performance**. Each replicate samples the original number of whole clusters with replacement. Unequal cluster sizes therefore produce different row counts across replicates. Equal weight per event requires a separately defined statistic.

## Comparing baselines

Fit the TF-IDF vocabulary and classifier on the training partition. For FinBERT or a small LLM, freeze the local weights, task definition, label mapping and prompt before predicting on the same independent test set.

The [SEntFiN baseline](../real_baseline/PROTOCOL.md) uses native entity-sentiment labels. Author stance is a different target. This evaluation module supplies the comparison procedure, with no measured FinBERT or LLM baseline results of its own.
