# Research records

<p><a href="../report/Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance.pdf" title="Report"><img src="../assets/readme/guide/report.svg" alt="Report" width="22%" height="42" align="top"></a><a href="../docs/research-route.md" title="Research route"><img src="../assets/readme/guide/map.svg" alt="Research route" width="22%" height="42" align="top"></a><a href="../REPRODUCE.md" title="Reproduction guide"><img src="../assets/readme/guide/reproduce.svg" alt="Reproduction guide" width="33%" height="42" align="top"></a><a href="../README.md" title="Repository"><img src="../assets/readme/guide/project.svg" alt="Repository" width="23%" height="42" align="top"></a></p>

The five stages below follow the report. Each entry leads from the original question to its decision, then to the calculations and evidence behind it.

For the central FinQA result, start with the [precision rule](t1a_law/README.md), the [attempt to falsify the count](t1b_tighten/README.md) and the [matched scoring experiment](t1c_models/README.md). The [final audit](t1g_consequence/ONE_PAGE.md) tests whether the finding matters beyond the original sample.

## Stage A · Certifiable financial language models

I tried to carry uncertainty about training data through to bounds on accuracy and macro-F1. Nine rounds produced five research paths. In the first full comparison, a structured audit improved on the strongest simple rectangle design in 9 of 20 settings, with a median gain of zero. The work produced no certificate for a real corpus.

The [proof notes](theory/notes.md), [literature review](literature/literature_review.md) and [audit computations](planning/record.md) explain the result. The implementations cover distinct parts of the argument.

- [Collective metrics](certificates/README.md) and [audit planning](planning/README.md) connect a contamination budget to fixed-test bounds and sample sizes.
- [Historical snapshots](pit/README.md), [numeric envelopes](numeric/README.md) and [restricted XBRL parsing](xbrl/README.md) examine what the input data must establish.
- [Synthetic experiments](local/), [theory checks](checks/record.md) and [metric reconstruction](evaluation/README.md) provide the calculation checks.

The [SEntFiN baseline](experiments/real_baseline/report.md) used 14,284 entity rows. Word TF-IDF achieved macro-F1 of 0.792, character TF-IDF 0.755 and the entity-only baseline 0.534. See the [protocol](real_baseline/PROTOCOL.md), [data preparation](real_baseline/PREPARE_README.md), [training code](real_baseline/train_baselines.py) and [bootstrap analysis](real_baseline/bootstrap_results.py).

This stage grew out of [my earlier financial language-model project](https://github.com/LetaoOuyang/RESEARCH-Financial-Large-Language-Model). The [FOMC audit](data/source_audit.md) and [compute budget](data/compute_budget.md) document its source and execution constraints. No SEC data were downloaded.

Run the [offline checks](REPRODUCE.md) with the [integration script](reproduce.py) from the repository root.

```sh
python research/reproduce.py
```

The recorded final integration run passed 125 unit tests and 13 subcommands, with 10 source-parsing self-tests counted separately. The default runner checks the baseline interfaces on constructed rows. Repeating the real fits requires the matching source data.

## Stage B · Proxy tail screening

How wide must a cheap model's shortlist be to retain a fixed share of a reference model's top items? At the top 1%, the lexical models required 6.3× widening on the positive side and 3.5× on the negative side, compared with 3.0× under the Gaussian model.

The [theory and lexical baseline](tail_screening/one_page.md) explain the calculation. The [literature review](tail_screening/literature.md) found precedents for the law. The [theory](tail_screening/theory.md) also gives a counterexample showing why an exponent of one need not imply bounded widening.

The reference ranking proved unstable. In the [pilot](tail_screening/agent_pilot.md), two negative lists of 12 and 14 headlines shared one item. After aggregation, one of eight checks on 128 fresh headlines still fell short, with negative-tail recall of 11/14 against an 80% threshold.

<details>
<summary>Study protocol and validation</summary>

- [Final assessment](tail_screening/SUMMARY.md)
- [Protocol](tail_screening/methods_protocol.md)
- [32-item study](tail_screening/stage1_report.md)
- [128-item confirmation](tail_screening/stage2_report.md)
- [Validation results](tail_screening/validation_stage2.json)
- [Reproduce](tail_screening/REPRODUCE_CURRENT.md)

</details>

The records call the models Luna and Sol. With the [row-level files](private/README.md) in place, this independent check compares the saved measurements with the original outputs without rewriting them.

```sh
python research/tail_screening/review_measurements.py
```

## Stage C · Absolute-score stability

One model scored 1,000 financial headlines on a 0–100 scale in eight independent rounds. The 250 calls yielded 8,000 main scores and 2,000 same-batch control scores.

Single-run reliability was 0.975. Top-decile overlap rose from 84–87% for individual runs to 91–92% for four-run averages, within 3.3 percentage points of the reliability-based prediction. The formal verdict was **inconclusive**. In two rounds, 22 items tied at the positive boundary against a pre-registered limit of 20.

<details>
<summary>Protocol and analysis files</summary>

- [Summary](absolute_scoring/ONE_PAGE.md)
- [Protocol](absolute_scoring/protocol.md)
- [Report](absolute_scoring/REPORT.md)
- [Calls](absolute_scoring/calls.jsonl)
- [Analysis](absolute_scoring/analyze_scores.py)
- [Reproduce](absolute_scoring/REPRODUCE.md)

</details>

## Stage D · Two behavioural probes

**T2.** Does sentiment respond smoothly to the magnitude of a reported number? The [prior-art decision](t2_magnitude/DECISION.md) closed the question before any scoring calls.

**T3.** How does a model combine good and bad news? Across 3,360 scores on constructed items, truncated addition had held-out RMSE of 5.235 points, against 12.144 for simple averaging and 10.564 for the negativity-weighted model. The latter model supplied the only passing parameter gate. The [original decision](t3_combination/README.md) was to continue with a specification check. The subsequent project review found insufficient evidence for a mechanism.

<details>
<summary>Protocol, scores and replication</summary>

- [Combination protocol](t3_combination/protocol.md)
- [Full report](t3_combination/report.md)
- [Scores](t3_combination/scores.csv)
- [Results](t3_combination/results.json)
- [Execution and recomputation](t3_combination/execution_notes.md)

</details>

T4 was not run.

## Stage E · Rounding precision in financial QA

The audit asks whether values consistent with printed inputs can move the reference calculation outside a 1% band. Official expression scoring is a separate measurement. T1a, T1b and T1c ran in parallel.

- **[T1 · Initial count](t1_rounding/ONE_PAGE.md).** The original rounding boxes admitted an out-of-band value on 196 of 1,147 FinQA test questions. See the [protocol](t1_rounding/protocol.md) and [interval implementation](t1_rounding/interval_core.py).
- **[T1a · Predictive rule](t1a_law/README.md).** A first-order rule agreed with all 5,337 exact classifications at 1%. The [proofs](t1a_law/PROOFS.md) and sensitivity analysis establish its scope.
- **[T1b · Falsification](t1b_tighten/README.md).** Duplicate disclosures and sum constraints resolved one case. Semantic review removed another 56, leaving 139.
- **[T1c · Model scoring](t1c_models/README.md).** The original 196 cases were matched with 196 controls. Input precision alone accounted for none of the 68 rejected expressions.
- **[T1d · Precision awareness](t1d_precision/ONE_PAGE.md).** With a reminder about rounding, 98.4% of interval widths were within a factor of two of the exact width. A second semantic review left 123 questions accepted by both reviews. See the [results](t1d_precision/results.json) and [review record](t1d_precision/review_results.json).
- **[T1f · Novelty](t1f_novelty/README.md).** The search found precedents for four of five broad claims. The [search methodology](t1f_novelty/methodology.md) records its coverage gaps.
- **[T1g · Consequences](t1g_consequence/ONE_PAGE.md).** The final study examined [filing consistency](t1g_consequence/part1_report.md), [comparisons](t1g_consequence/part2_report.md), [TAT-QA transfer](t1g_consequence/part3_report.md) and [alternative disclosures](t1g_consequence/part4_report.md). See the [figure](t1g_consequence/t1g_consequence.png) and [reproduction instructions](t1g_consequence/RUN.md).

T1e was planned and never run. Its second-dataset test moved into T1g.

## Record index

<details>
<summary>Methods</summary>

- [Theory](theory/)
- [Literature](literature/)
- [Certificates](certificates/)
- [Planning](planning/)
- [Independent checks](checks/)

</details>

<details>
<summary>Implementation</summary>

- [Snapshots](pit/)
- [Numeric bounds](numeric/)
- [XBRL](xbrl/)
- [Data](data/)
- [Evaluation](evaluation/)
- [Experiments](experiments/)

</details>

<details>
<summary>Screening</summary>

- [Baseline code](real_baseline/)
- [Baseline rows](private/real_baseline/)
- [Screening](tail_screening/)
- [Pilot](private/agent_tail_pilot/)
- [Methods](private/agent_tail_methods/)

</details>

<details>
<summary>Probes</summary>

- [Magnitude](t2_magnitude/)
- [Combination](t3_combination/)

</details>

<details>
<summary>Rounding</summary>

- [Initial audit](t1_rounding/)
- [Rule](t1a_law/)
- [Constraints](t1b_tighten/)
- [Scoring](t1c_models/)
- [Awareness](t1d_precision/)
- [Prior work](t1f_novelty/)
- [Consequences](t1g_consequence/)

</details>

<details>
<summary>Short reports</summary>

- [T1a](t1a_law/ONE_PAGE.md)
- [T1b](t1b_tighten/ONE_PAGE.md)
- [T1c](t1c_models/ONE_PAGE.md)

</details>

## Reading the records

The original briefs fixed the questions, prompts and decision thresholds. Their references to `TASK.md` identify the working briefs. The protocols preserve the thresholds, and the prompts accompany the stage materials. A formal decision records the pre-registered rule, even when the subsequent research judgement differed.

Each model call opened a fresh session with an empty context (`fork_turns=none`). The records use *agent* for a scoring session and *agent path* for its working directory. Sessions ran outside a metered API. Semantic reviews and adjudications used models from one vendor, without human annotation.

The working records were translated from Chinese into English for publication. The numerical records, code, prompts, raw outputs and link targets were retained. Branch names and commit IDs refer to separate historical working copies whose histories are not published here. Four records still contain hashes of earlier file versions. The [reproduction notes](../REPRODUCE.md#known-limits) identify them and explain how to supply local input paths.

Search logs preserve the queries as run. The term *GitHub connector* refers to GitHub's issue and code search.
