# T1b · Can other disclosures resolve rounding uncertainty?

<p><a href="ONE_PAGE.md" title="One-page summary"><img src="../../assets/readme/guide/summary.svg" alt="One-page summary" width="25%" height="42" align="top"></a><a href="REPORT.md" title="Full report and replication"><img src="../../assets/readme/guide/report-link.svg" alt="Full report and replication" width="21%" height="42" align="top"></a><a href="protocol.md" title="Protocol"><img src="../../assets/readme/guide/protocol-link.svg" alt="Protocol" width="22%" height="42" align="top"></a><a href="solver_notes.md" title="Solver notes"><img src="../../assets/readme/guide/notes.svg" alt="Solver notes" width="16%" height="42" align="top"></a><a href="exact_solver.py" title="Exact solver"><img src="../../assets/readme/guide/solver.svg" alt="Exact solver" width="16%" height="42" align="top"></a></p>

**139 of 1,147 FinQA test questions (12.12%) remained undetermined at the 1% audit tolerance after this stage.** The test used the full FinQA question context specified in advance.

The [initial audit](../t1_rounding/ONE_PAGE.md) found 196 questions where an admissible change to rounded inputs could move the reference calculation outside the band. T1b tried to eliminate those cases using information elsewhere in the supplied context.

## How the count changed

The audit examined 511 sum relations and 21 duplicate disclosures. Adding the confirmed constraints resolved one of the original 196 questions. Semantic review removed another 56, leaving 139.

The later [T1d review](../t1d_precision/ONE_PAGE.md) retained 123 questions accepted by both reviews, or 10.7% of the full test set. The two counts describe successive review stages.

[Review A](review_a.md) and [Review B](review_b.md) preserve the original worksheets. Model sessions performed the semantic reviews. The numerical result is conditional on the declared rounding model, source bindings and confirmed constraints.

## Reproduce and inspect the audit

The [report](REPORT.md) gives the execution sequence and required inputs. The [manifest](manifest.json) identifies the audit materials.

1. [Prepare the candidates](prepare.py) and inspect the duplicate and sum relations against the fixed context.
2. Follow the [mathematical method](solver_notes.md) and [audit implementation](run_audit.py) to see how the additional constraints restrict each feasible range.
3. Compare the [original T1 replay](replay_t1.py) with the constrained results, then use the [saved-result verifier](verify_saved.py) to check the certificates.

The [solver tests](test_exact_solver.py) and [pipeline tests](test_pipeline.py) cover the calculation and its integration. The [40-question sample](sample40.json) identifies the cases selected for closer inspection.

## Generated evidence

The audit writes its derived outputs under `results/`.

- [waterfall.png](results/waterfall.png), [waterfall.pdf](results/waterfall.pdf) and [waterfall.svg](results/waterfall.svg) show the changes in the retained count.
- [question_summary.csv](results/question_summary.csv) and [sample40_review.csv](results/sample40_review.csv) provide the per-question summary and sampled review.
- [per_question.jsonl](results/per_question.jsonl) and [constraint_inventory.jsonl](results/constraint_inventory.jsonl) preserve the ranges, certificates and constraints needed to inspect individual decisions.
- [verification.json](results/verification.json) and [t1_replay_summary.json](results/t1_replay_summary.json) record the independent replay and the original full-test-set calculation.

The historical execution environment is among the records identified in the [repository's hash notes](../../REPRODUCE.md#known-limits).
