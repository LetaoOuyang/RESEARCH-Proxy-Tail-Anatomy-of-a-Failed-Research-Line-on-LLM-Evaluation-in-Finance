# Proxy Tail: Anatomy of a Failed Research Line on LLM Evaluation in Finance

**Letao (Theodore) Ouyang** · Independent research · November 2026

<p><a href="Proxy-Tail-Anatomy-of-a-Failed-Research-Line-on-LLM-Evaluation-in-Finance.pdf" title="Read the report (PDF)"><img src="../assets/readme/guide/report-pdf.svg" alt="Read the report (PDF)" width="33%" height="42" align="top"></a><a href="src/main.tex" title="LaTeX"><img src="../assets/readme/guide/latex.svg" alt="LaTeX" width="33%" height="42" align="top"></a><a href="src/" title="Source files"><img src="../assets/readme/guide/files.svg" alt="Source files" width="34%" height="42" align="top"></a><br>
<a href="src/references.bib" title="Bibliography"><img src="../assets/readme/guide/references.svg" alt="Bibliography" width="33%" height="42" align="top"></a><a href="../research/README.md" title="Research record"><img src="../assets/readme/guide/record.svg" alt="Research record" width="33%" height="42" align="top"></a><a href="../CITATION.cff" title="Citation"><img src="../assets/readme/guide/citation.svg" alt="Citation" width="34%" height="42" align="top"></a></p>

This ten-page report reconstructs five stages of research on financial LLM evaluation. It follows the decisions behind four changes of direction and asks how early the evidence justified stopping.

The rounding study illustrates the central problem. A precision audit identified 123 of 1,147 FinQA test questions where the printed inputs leave the answer undetermined at 1%. In a separate scoring experiment, input precision alone explained none of the 68 rejected answers. The report traces that difference back to the definition of the benchmark.

## Reading the evidence

- [Figure 1](figures/route.png) follows the research route. Read it alongside the decision log for the reasoning at each fork. The [extended route](../docs/research-route.md) connects individual tests to their results and prior work.
- [Figure 2](figures/consequence_chain.png) follows the rounding finding through official scoring, model behaviour, filing consistency and comparison questions. The [underlying audit](../research/t1g_consequence/ONE_PAGE.md) gives the individual counts.
- The hindsight audit compares the work undertaken with the earliest test that could have closed each stage. Its effort estimates are retrospective. The appendix collects the main rounding results.

The author set the research constraints and made every decision to continue or stop. The report documents the use of AI assistants in implementation, literature searches, review and drafting. Semantic reviews and adjudications were model-based.

## Building the PDF

The figures are drawn with TikZ in [main.tex](src/main.tex). The [PNG files](figures/) are crops from the built PDF. The ACL style files [acl.sty](src/acl.sty) and [acl_natbib.bst](src/acl_natbib.bst) come from [acl-org/acl-style-files](https://github.com/acl-org/acl-style-files), commit `d5adc82`.

Run either sequence from the repository root. The published PDF was built with [Tectonic](https://tectonic-typesetting.github.io/) 0.15.0.

```sh
cd report/src
tectonic main.tex
```

With TeX Live or MiKTeX, use the following sequence to resolve the bibliography and cross-references.

```sh
cd report/src
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
