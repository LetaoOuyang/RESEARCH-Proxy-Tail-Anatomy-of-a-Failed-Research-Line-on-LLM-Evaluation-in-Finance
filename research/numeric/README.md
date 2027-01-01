# Probability bounds for finite semantic interpretations

<p><a href="PROTOCOL.md" title="Protocol"><img src="../../assets/readme/guide/protocol.svg" alt="Protocol" width="34%" height="42" align="top"></a><a href="../theory/semantic_envelopes.md" title="Mathematical argument"><img src="../../assets/readme/guide/proof-link.svg" alt="Mathematical argument" width="32%" height="42" align="top"></a><a href="semantic_envelope.py" title="Implementation"><img src="../../assets/readme/guide/code.svg" alt="Implementation" width="34%" height="42" align="top"></a><br>
<a href="record.md" title="Check record"><img src="../../assets/readme/guide/run-log.svg" alt="Check record" width="34%" height="42" align="top"></a><a href="results.json" title="Results"><img src="../../assets/readme/guide/results.svg" alt="Results" width="32%" height="42" align="top"></a><a href="test_semantic_envelope.py" title="Tests"><img src="../../assets/readme/guide/tests.svg" alt="Tests" width="34%" height="42" align="top"></a></p>

Given a finite set of interpretations and a fixed affine ordered-logit model, this checker bounds each class probability over every permitted input. It keeps uncertainty about the input separate from numerical error in the probability calculation.

The examples use constructed intervals, thresholds and model parameters. They test the calculation under declared assumptions. Establishing which interpretations a financial statement permits requires a separate semantic review.

## Run a calculation

The implementation uses the Python standard library and `Fraction`. From the repository root, the following example computes a relative-change interval, encloses the resulting class probabilities and tests a maximum width of one tenth.

```python
from fractions import Fraction as F
from research.numeric.semantic_envelope import (
    Interval, Budget, SemanticBranch, relative_change_interval,
    semantic_envelope, width_gate,
)

g = relative_change_interval(Interval(9, 11), Interval(8, 10))
branch = SemanticBranch(
    "baseline-A", g, F(1), F(0), (F(-1), F(1)),
    target_id="declared-comparison",
    class_labels=("below", "near", "above"),
)
result = semantic_envelope([branch], Budget())
serializable = result.to_json()
decision = width_gate(result, F(1, 10)).to_json()
```

JSON output preserves rational endpoints as strings. To recompute the 25 constructed width checks and counterexamples, run:

```powershell
python -m research.numeric.run_checks
```

## Declaring the candidate set

Each `SemanticBranch` specifies a unique `semantic_id`, a closed interval for dimensionless `g`, an affine predictor `η = slope × g + offset` and at least one strictly increasing rational threshold. The slope can have either sign or be zero. Its direction belongs to the specified model.

Branches may use different input intervals and model parameters. They must share the same `target_id` and exactly the same ordered `class_labels`. The default example identifier and labels carry no financial interpretation. Matching declarations establish schema agreement only.

Use exact integers or `Fraction` values for endpoints, coefficients, thresholds, tolerances and scale factors. The checker rejects floats, booleans, unparsed strings and reversed intervals. `max_terms` also rejects booleans. Exhausting the numerical budget raises `BudgetExceeded` without returning a partial envelope.

## Ratios, units and comparison labels

`ratio_interval(x, b)` computes the four-corner extrema of `x/b`. `relative_change_interval(x, b)` computes `x/b − 1`. Both require `b.lower > 0` and allow negative numerators.

For a rectangular input domain, continuity and monotonicity give the exact range from the corners. Dependence between inputs can make this rectangle conservative. If `x = b` and both lie in `[1, 2]`, the true ratio is one. Supplying only the two separate intervals produces `[1/2, 2]`.

`rescale_interval` accepts a positive rational factor. Scaling both inputs by the same factor preserves the exact ratio, relative change and subsequent probability envelope when model parameters are fixed. This checks arithmetic on the supplied values. Currency interpretation and unit extraction remain external inputs.

`difference_interval(x, b)` computes `x − b`. `label_set` returns the possible comparison labels `below`, `equal` and `above`. Equality means zero by default or membership in a declared closed tolerance band. `robust_label` returns a label only when all candidates permit a single common answer. For a task asking solely for this comparison, the symbolic calculation already supplies the answer.

## How the numerical bounds work

For rational `x ≥ 0`, let `S_n` be the Taylor sum of `exp(x)` through degree `n`. When `x < n + 2`, the remaining terms have successive ratios bounded by `x/(n+2)`, giving the enclosure

```text
S_n ≤ exp(x) ≤ S_n + [x^(n+1)/(n+1)!] / [1 − x/(n+2)].
```

The implementation evaluates this bound with rational arithmetic until the requested tolerance is reached. The default budget permits 1,000 terms, including the constant term, and absolute arguments up to 50. Negative arguments use the reciprocal interval `[1/U, 1/L]`.

For `E = exp(|z|)`, the sigmoid is `E/(1+E)` when `z ≥ 0` and `1/(1+E)` otherwise. Both transformations have derivative magnitude at most one quarter on `E ≥ 1`. The cache reuses a bound only for the same exact argument and budget.

### Finding the extrema

The affine predictor reaches its extrema at the input endpoints. The first class probability decreases with `η` and the last increases. For a middle class,

```text
q_i(η) = σ(θ_i − η) − σ(θ_(i−1) − η).
```

Its maximum can occur at the midpoint of the adjacent thresholds. The checker evaluates both endpoints and any such midpoint inside the predictor interval. The minimum occurs at an endpoint.

Each sigmoid evaluation receives one quarter of the public tolerance. Subtracting the two sigmoid intervals and intersecting with `[0, 1]` gives numerical uncertainty of at most half the tolerance for a middle-class value. Taking minima or maxima across candidates preserves the bound on each extreme.

`branch_probability_extrema` returns a `RangeCertificate(minimum, maximum)` for each class. Each field encloses the corresponding true extreme. `branch_probability_ranges` returns the outer interval `[minimum.lower, maximum.upper]`. The tolerance bounds numerical error in the endpoints. The semantic range itself may be much wider.

### Combining interpretations

`semantic_envelope` takes the smallest minimum and largest maximum across all branches, without assigning probabilities to interpretations. `class_intervals` contains the coordinate-wise outer bounds, `extrema` retains numerical uncertainty and `branch_intervals` preserves individual branch ranges.

Different coordinates may reach their extremes under different interpretations or predictor values. Consequently, some corners of the resulting box cannot represent a probability vector. Coverage also depends on including the true interpretation in the candidate set.

## The three-state width decision

`width_gate` compares the largest true coordinate width with a threshold `w`. If a coordinate's minimum lies in `[a, b]` and its maximum in `[c, d]`, its width lies in `[max(0, c−b), d−a]`. Taking the largest lower and upper bounds across coordinates gives `[L_D, U_D]`.

- **`pass`** when `U_D ≤ w`.
- **`fail`** when `L_D > w`.
- **`undetermined`** otherwise. Refine the numerical budget or retain the unresolved decision.

An outer width greater than `w` alone cannot establish failure. The function expects an unmodified `Envelope` produced by `semantic_envelope`. It does not independently authenticate external JSON or manually assembled certificates.

## Verification

The original 14 unit tests covered arithmetic, budget exhaustion, unit invariance, negative slopes, interior peaks, common schemas, symbolic refusal, strict types and all three width decisions. Constructed grids included 100 ratio points and 39 predictor points.

An independent rational oracle used 96 Taylor partial sums and a Lagrange remainder bound based on `exp(x) ≤ 3^ceil(x)` for non-negative `x`. Its reference intervals lay inside the implementation's envelopes at the tested points. The [derivation](../theory/semantic_envelopes.md) supplies the argument beyond those finite checks.
