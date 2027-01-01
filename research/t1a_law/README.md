# T1a · From displayed digits to answer precision

<p><a href="ONE_PAGE.md" title="One-page summary"><img src="../../assets/readme/guide/summary.svg" alt="One-page summary" width="26%" height="42" align="top"></a><a href="PROOFS.md" title="Proofs"><img src="../../assets/readme/guide/proofs.svg" alt="Proofs" width="18%" height="42" align="top"></a><a href="law_core.py" title="Rule implementation"><img src="../../assets/readme/guide/code.svg" alt="Rule implementation" width="16%" height="42" align="top"></a><a href="empirical_review.md" title="Empirical review"><img src="../../assets/readme/guide/review.svg" alt="Empirical review" width="21%" height="42" align="top"></a><a href="LITERATURE.md" title="Prior work"><img src="../../assets/readme/guide/sources.svg" alt="Prior work" width="19%" height="42" align="top"></a></p>

**At a 1% audit tolerance, a first-order rule with no fitted parameters agreed with the exact classification on all 5,337 analysable FinQA questions.** It also made errors at other tolerances. The agreement at 1% is an empirical result on this collection.

This review and extension used the 8,281 rows of the original T1 `research/t1_rounding/results/per_question.jsonl`. The 2,944 excluded rows retain unknown status. The original source bindings were kept, and the T1 results were already known before this analysis began.

The 1% band is the precision audit's convention. The [pinned FinQA evaluator](https://github.com/czyssrs/FinQA/blob/0f16e2867befa6840783e58be38c9efb9229d742/code/evaluate/evaluate.py) compares execution results at five decimal places. [T1c](../t1c_models/README.md) examines official scoring separately.

## The rule and its exact check

Let `center` be the program result at the displayed inputs, `gold` the reference answer and `halfwidth_i` the rounding half-width of input `i`. The rule flags a possible crossing when

```text
abs(center − gold) + sum(abs(gradient_i) × halfwidth_i) > tau × abs(gold)
```

For repeated references to the same variable, combine the derivative coefficients before taking absolute values. Removing the centre-to-gold offset introduces one error at 1%.

The [exact calculation](analyze.py) first checks that every denominator in the original program remains defined throughout the input box. Sign-definite derivative intervals establish corner extrema for 5,330 questions. For the remaining seven, the program is linear-fractional in each variable separately.

Exact contact with the tolerance boundary counts as inside. Strict crossing establishes an interior witness by continuity. An outer interval extending beyond the boundary alone cannot establish a crossing.

The rule matched the 5,322 previously decided labels. Exact recomputation placed all 15 previously undecided cases inside the band. The [proof audit](proof_audit.md) and [implementation notes](implementation_note.md) document these checks.

A counterexample shows the limit of the approximation. With `a=100`, `b=300`, both half-widths equal to `0.5`, `gold=2` and `tau=0.01`, the first-order radius is exactly `0.02`. The true upper endpoint is `300.5/99.5 − 1 ≈ 2.0201005`, just beyond the boundary.

## Growth-rate denominators

The growth analyses use different subsets. The distinction accounts for several apparently different counts in the original records.

| Definition | Questions | Purpose |
|---|---:|---|
| Original T1 growth label | 1,458 | Original category and confusion table |
| Growth label with two inputs | 1,434 | Includes nine originally undecided cases |
| Two inputs and a T1 decision | 1,425 | Replication of the original 97.8% result |
| Unit-harmonised growth expressions | 1,427 | Exact growth rule, digit budget and Benford analysis |
| Original strict subtraction/division structure | 1,307 | Reconciliation with the earlier growth summary |

The harmonised expressions are algebraically equal to `±1` or `±100` times `(b/a − 1)`. All 1,427 have same-sign, non-zero inputs. The original rule-of-thumb replication made 31 errors and the standardised version made 29. These counts are separate from the first-order rule's results.

The [proofs](PROOFS.md) derive the growth-rate error from cancellation between close inputs. For the canonical cases described in the report, the worst relative error is `R = (1 + g/2)/(Δ − |g|/2)`, where `Δ` measures the difference in last-digit units. The [1991 Chicago Fed study](https://www.chicagofed.org/-/media/publications/economic-perspectives/1991/ep-may-jun1991-part1-gittings-pdf.pdf) gives earlier work on rounding distortion in growth rates.

## Distributional prediction

Of the 1,427 standard growth questions, 578 crossed the 1% band, or **40.5046%**. The [Benford calculation](benford.py) predicted **41.5192%**.

The main model draws growth rates and significant-digit pairs independently from their empirical marginal distributions. It then draws `log10(M_a)` uniformly on `[0, 1)`, sets `a=M_a` and `b=(1+g)M_a`, and constructs the last-digit units from the digit counts. It integrates the exact threshold piecewise at decimal boundaries. The prediction does not use the original mantissa, gold answer or classification of the item being evaluated.

Using the joint empirical distribution gives 42.0971%. Uniform sampling within leading digits gives 41.3635%. Retaining only the leading-digit probabilities leaves a numerically identified range of 38.6904%–44.5891% under the other independence assumptions.

Using the test distribution alone gives 40.0984% predicted against 40.3587% observed. That comparison uses test-set marginals. The later [TAT-QA prediction](../t1g_consequence/part3_prediction.md) provides the separate out-of-sample test.

## Possible crossings and modelled probabilities

A worst-case count asks whether any admissible input crosses the tolerance band. The [probability calculation](probability.py) instead assigns independent uniform values to the distinct inputs within each question's original rounding box. Repeated references share the same sample.

For 4,787 questions, a closed-form CDF for linear-fractional functions of at most two variables is evaluated in double precision. The remaining 550 use 262,144 independent pseudo-random samples each, with seeds determined by a fixed prefix, split and item ID.

At 1%, 1,469 of 5,337 questions admit a crossing. Under the uniform model, the expected count is 731.4699, or 13.7056%. On the test split, the corresponding values are 196 possible crossings and 98.6177 expected crossings among 731 analysable questions.

| Tolerance | First-order errors across 5,337 | Test worst case | Test uniform expectation |
|---|---:|---:|---:|
| 0.1% | 2 | 55.68% | 38.35% |
| 0.5% | 0 | 34.88% | 19.70% |
| 1% | 0 | 26.81% | 13.49% |
| 2% | 2 | 18.88% | 8.12% |
| 5% | 1 | 9.71% | 3.10% |

Both test columns use the 731 analysable questions. The original 17.09% uses all 1,147 test questions. The 416 excluded test questions have unknown probabilities. On the full denominator, the uniform-model calculation therefore gives a coverage range of 8.60%–44.87%.

The estimated Monte Carlo standard error of the test expectation is about 0.00038 percentage points. It measures computational uncertainty within the model. Per-item Wilson intervals retain uncertainty even when no sampled crossing occurs.

Both calculations depend on the original input boxes. [T1b](../t1b_tighten/README.md) adds full-context constraints, and the [filing audit](../t1g_consequence/part1_report.md) tests the independent-rounding assumption against printed figures.

## Reproduce the analysis

Supply the original T1 per-question JSONL and run from the repository root.

```powershell
python -m pip install -r research/t1a_law/requirements.txt
python research/t1a_law/analyze.py
python research/t1a_law/benford.py
python research/t1a_law/probability.py
python research/t1a_law/plot_results.py
python -m unittest discover -s research/t1a_law -p "test_*.py"
python research/t1a_law/theory_checks.py
python research/t1a_law/test_benford.py
```

The first three analysis scripts accept `--input` and `--output-dir`. The probability script defaults to `--samples 262144`. The scripts read the saved T1 records without importing the T1 analysis code. Default output paths replace derived results and leave the source records unchanged.

The [probability review](probability_review.md) checked the analytic calculation against rational polygon-clipping areas on 240 constructed and 114 real-question acceptance bands. The independent numerical review checked 24,674 corners against the saved extrema and used symbolic derivatives on 240 questions.

## Generated evidence

The scripts write their derived files under `results/`.

- [per_question.jsonl](results/per_question.jsonl), [summary.json](results/summary.json) and [mentor_replication.csv](results/mentor_replication.csv) contain the exact ranges, classifications and original replication.
- [simple_rule_mismatches.csv](results/simple_rule_mismatches.csv), [canonical_simple_mismatches.csv](results/canonical_simple_mismatches.csv), [first_order_mismatches.csv](results/first_order_mismatches.csv) and [first_order_tau_mismatches.csv](results/first_order_tau_mismatches.csv) separate the different rules and tolerances. The 1% first-order mismatch file retains its header with zero data rows.
- [benford_summary.json](results/benford_summary.json) and [benford_inputs_and_outcomes.csv](results/benford_inputs_and_outcomes.csv) record the distributional comparison.
- [probabilities.jsonl](results/probabilities.jsonl), [probability_summary.json](results/probability_summary.json) and [tolerance_curve.csv](results/tolerance_curve.csv) contain the probability estimates, numerical uncertainty and split-level curves.
- [t1a_law.png](results/t1a_law.png) and [t1a_law.pdf](results/t1a_law.pdf) present the three-panel figure.
