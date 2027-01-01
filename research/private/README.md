# Row-level research records

<p><a href="../REPRODUCE.md" title="Stage A reproduction"><img src="../../assets/readme/guide/stage-a.svg" alt="Stage A reproduction" width="32%" height="42" align="top"></a><a href="../tail_screening/REPRODUCE_CURRENT.md" title="Tail-screening reproduction"><img src="../../assets/readme/guide/screening.svg" alt="Tail-screening reproduction" width="36%" height="42" align="top"></a><a href="../absolute_scoring/REPRODUCE.md" title="Absolute scoring"><img src="../../assets/readme/guide/scoring.svg" alt="Absolute scoring" width="32%" height="42" align="top"></a></p>

The name `private/` comes from my original working directory, where row-level files were kept separate from shared summaries. The analysis scripts retain these paths. The directory name describes that workflow and carries no confidentiality designation.

## Data shared across stages

[real baseline](real_baseline/) is the working location for SEntFiN entity rows, fixed train/development/test splits, quarantined rows, fitted lexical models and per-row predictions. Stages A, B and C use these records.

The [preparation guide](../real_baseline/PREPARE_README.md) and [accounting record](../real_baseline/PREPARATION_ACCOUNTING.md) explain how the rows were constructed. The [aggregate manifest](../real_baseline/aggregate_manifest.json) records the baseline run.

The [SEntFiN source and MIT licence](../../source_materials/FinLLM/data/raw/candidates/sentfin/) come from [RESEARCH-Financial-Large-Language-Model](https://github.com/LetaoOuyang/RESEARCH-Financial-Large-Language-Model). The trainer verifies the source fingerprint before fitting.

The saved `real_baseline/trained/models/entity_only_tfidf_lr.joblib` is a binary scikit-learn pickle. Its vocabulary retains the source data's non-English entity strings.

## Tail-screening records

The Stage B scripts use three working locations for the original model inputs and judgements.

- [agent tail pilot](agent_tail_pilot/) holds the development pilot on 128 headlines, with two prompts, two input orders and two models. See the [pilot record](../tail_screening/agent_pilot.md).
- [agent tail methods · stage1 n32](agent_tail_methods/stage1_n32/) holds the pairwise and ranking inputs, judgements, mappings and seeds for 32 fresh headlines. See the [first-stage report](../tail_screening/stage1_report.md).
- [agent tail methods · stage2 n128 sol](agent_tail_methods/stage2_n128_sol/) holds eight inputs and eight raw rankings for 128 fresh headlines. See the [confirmation report](../tail_screening/stage2_report.md).

The [saved baseline results](../tail_screening/baseline_results.json), [first-stage measurements](../tail_screening/methods_stage1_all.json) and [confirmation results](../tail_screening/validation_stage2.json) provide the aggregate evidence. The [measurement audit](../tail_screening/review_measurements.py) checks them against the saved individual responses.
