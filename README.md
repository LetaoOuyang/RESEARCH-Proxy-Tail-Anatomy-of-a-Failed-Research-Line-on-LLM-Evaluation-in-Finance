<p align="center"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance/main/assets/cover-mobile.webp"><img src="assets/cover.webp" alt="Cover: Proxy Tail: Anatomy of a Failed Research Line on LLM Evaluation in Finance" width="100%"></picture></p>

# Proxy Tail

*Anatomy of a Failed Research Line on LLM Evaluation in Finance*<br>
**Letao (Theodore) Ouyang** · Independent research · November 2026

<p><a href="report/Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance.pdf" title="Report"><img src="assets/readme/report.svg" alt="Report" width="23%" height="48" align="top"></a><a href="research/README.md" title="Research record"><img src="assets/readme/record.svg" alt="Research record" width="32%" height="48" align="top"></a><a href="REPRODUCE.md" title="Reproduce"><img src="assets/readme/reproduce.svg" alt="Reproduce" width="27%" height="48" align="top"></a><a href="research/tail_screening/review_measurements.py" title="Code"><img src="assets/readme/code.svg" alt="Code" width="18%" height="48" align="top"></a></p>

I found **123 of 1,147 FinQA test questions (10.7%)** where an answer can move more than 1% from the reference while every input still rounds to the figure on the page. In a [matched study of 392 model responses](research/t1c_models/README.md), input rounding alone explained none of the 68 official rejections.

<p><a name="research-map"></a><a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proxy-tail" title="Explore this study in the Research Atlas"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance/main/assets/readme/research-map-mobile.svg"><img src="assets/readme/research-map.svg" alt="Does rounding actually change the score? 123 of 1,147 test questions could move beyond my 1% tolerance. Separate the audit threshold from the scoring rule. Both programs start from the same printed numbers. Check the rejected answers against that rule. Input rounding alone explained 0 of 68 rejections in 392 responses. Trace changes to the digits in the output. I kept the precision rule and dropped the claim that uncertain inputs explained the rejections." width="100%" align="top"></picture></a><br>
<a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proxy-tail&amp;step=E10#path" title="Trace the decision in the interactive atlas"><img src="assets/readme/atlas.svg" alt="Explore the interactive atlas · Testing the scorer" width="54%" height="66" align="top"></a><a href="#argument-network" title="Full research map · 48 steps and 52 connections"><img src="assets/readme/outline.svg" alt="Full research map · 48 steps and 52 connections" width="46%" height="66" align="top"></a></p>

<details>
<summary>Could input rounding explain the rejected answers?</summary>

My 1% precision test flagged **123 of 1,147** FinQA questions after review. The official scorer compares answers computed from the same printed inputs. Across 392 model responses, rounding alone explained **none of the 68 rejections**. I then tested whether the models could judge the precision of their own answers.

</details>

The distinction was visible in the scorer. I chose the 1% band for the precision audit. The [FinQA evaluator](https://github.com/czyssrs/FinQA/blob/0f16e2867befa6840783e58be38c9efb9229d742/code/evaluate/evaluate.py) compares program results at five decimal places. The reference program and the model both start from the printed figures. Neither needs the values the company rounded away.

I followed five lines of inquiry to find out when measurement errors change an evaluation. For each one, I reconstructed the earliest test that could have settled the question and estimated its cost.

## The research route

I began with certified financial language models, then studied cheap screening, the stability of LLM scores, two behavioural questions and finally rounding in financial QA. The [route](docs/research-route.md) explains all 48 steps and 52 links. The [diagram](assets/route.webp) traces each change of direction.

<p><a name="argument-network"></a><a href="assets/route.webp"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/RESEARCH-Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance/main/assets/readme/network.svg"><img src="assets/route.webp" alt="Does rounding actually change the score? The full network links 48 steps of the argument. The accompanying research notes explain each connection." width="100%"></picture></a></p>

[Read the reasoning behind each connection](docs/research-route.md) · [Explore the interactive map](https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=proxy-tail&view=map#path)

The rounding study alone took more than 1,500 question-level model sessions. Reading the scorer first would have exposed the mismatch between uncertainty in the printed inputs and what the benchmark actually grades.

## Results that survive

**A rule for displayed precision.** A [first-order rule](research/t1a_law/README.md) with no fitted parameters matched the exact classification on all 5,337 analysable FinQA questions at 1%. Of [196 initial test cases](research/t1_rounding/ONE_PAGE.md), 123 survived [accounting constraints](research/t1b_tighten/README.md) and [two model-based semantic reviews](research/t1d_precision/ONE_PAGE.md). On 5,261 TAT-QA questions, I [predicted 24.5%](research/t1g_consequence/part3_prediction.md) before measurement and [observed 20.5%](research/t1g_consequence/part3_report.md).

**What reached the score.** Output digits explained all the affected scores in the [follow-up audit](research/t1g_consequence/ONE_PAGE.md), 5 of 3,265 on FinQA and 16 of 4,524 on TAT-QA. Independent rounding predicted discrepancies in about a quarter of printed differences. I found none in 982.

<p align="center"><img src="assets/consequence-chain.png" alt="The consequence chain for the rounding line: each link from the phenomenon to a consequence was tested and found broken" width="100%"></p>

**Repeatability of financial text scores.** On [1,000 headlines](research/absolute_scoring/ONE_PAGE.md), one model had single-run reliability of 0.975. Independent top-decile lists overlapped by 84–87%, rising to 91–92% after averaging four runs. The formal verdict remained inconclusive because ties exceeded the pre-registered limit.

## Five questions to answer before the first experiment

1. Who would act on the answer, and which score, decision or price would change?
2. What did an independent search of recent papers and code turn up?
3. Which inexpensive test could end the project, and will it run first?
4. Can the sample size and scoring scale resolve the decision threshold?
5. Does the question need my particular expertise?

## Evidence and replication

<details>
<summary>Report files and underlying research</summary>

- [Report and figures](report/)
- [LaTeX source](report/src/)
- [Stage files](research/)
- [Source materials](source_materials/)

</details>

The [offline runner](research/reproduce.py) checks the first stage. The [measurement audit](research/tail_screening/review_measurements.py) recomputes the screening results from saved responses. The [rounding study](research/t1g_consequence/RUN.md) documents the prediction and the independent dataset check.

## Data and licences

The [FinQA](research/t1_rounding/sources.md) and [TAT-QA](research/t1g_consequence/RUN.md) workflows download their datasets separately. Excerpts retain their source licences, [MIT for FinQA](research/t1c_models/inputs/) and CC BY 4.0 for TAT-QA. [SEntFiN (MIT)](source_materials/FinLLM/data/raw/candidates/sentfin/) comes from [my earlier financial language-model project](https://github.com/LetaoOuyang/RESEARCH-Financial-Large-Language-Model). See the [data paths](research/private/README.md) and [FOMC source audit](research/data/source_audit.md). FOMC minutes are public records of the Federal Reserve Board.

## Citation

Letao (Theodore) Ouyang. 2026. [*Proxy Tail: Anatomy of a Failed Research Line on LLM Evaluation in Finance*](https://github.com/LetaoOuyang/RESEARCH-Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance/blob/main/report/Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance.pdf).

<details>
<summary>Citation and report sources</summary>

- [CITATION.cff](CITATION.cff)
- [Report and build instructions](report/README.md)
- [Research record](research/README.md)

</details>

<p align="center"><sub><a href="mailto:theodore.oy2025@gmail.com">theodore.oy2025@gmail.com</a> · <a href="mailto:10@alumni.duke.edu">10@alumni.duke.edu</a></sub></p>

© Letao (Theodore) Ouyang. All rights reserved.
