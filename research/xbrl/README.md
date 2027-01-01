# A restricted offline parser for inline XBRL

<p><a href="parse_local.py" title="Parser"><img src="../../assets/readme/guide/parser.svg" alt="Parser" width="34%" height="42" align="top"></a><a href="synthetic_fixture.xml" title="Synthetic fixture"><img src="../../assets/readme/guide/fixture.svg" alt="Synthetic fixture" width="32%" height="42" align="top"></a><a href="example_result.json" title="Example output"><img src="../../assets/readme/guide/output.svg" alt="Example output" width="34%" height="42" align="top"></a><br>
<a href="test_parse_local.py" title="Tests"><img src="../../assets/readme/guide/tests-lead.svg" alt="Tests" width="34%" height="42" align="top"></a><a href="record.md" title="Research record"><img src="../../assets/readme/guide/record-link.svg" alt="Research record" width="32%" height="42" align="top"></a><a href="budget.md" title="Compute budget"><img src="../../assets/readme/guide/budget.svg" alt="Compute budget" width="34%" height="42" align="top"></a></p>

This prototype reads a local XML file, extracts supported numeric facts and computes exact declared values with conditional rounding intervals. The four hand-written facts exercise the parsing rules and rejection paths. Real-filing coverage and error rates remain unmeasured.

## Run the example

From the repository root, regenerate the example output and run the tests.

```powershell
python -m research.xbrl.parse_local `
  research/xbrl/synthetic_fixture.xml `
  research/xbrl/example_result.json
python -m unittest research.xbrl.test_parse_local -v
```

The parser has a local file interface and makes no network requests. The fixture is synthetic XML representing the supported subset of inline XBRL.

## Supported facts

The parser accepts `nonFraction` facts in the 2013 inline-XBRL namespace under the following conditions.

- The numeric text is a non-negative decimal literal of at most 100 characters, without a transformation. A negative value uses `sign="-"`.
- `scale` is an integer. `decimals` is an integer or `INF`. Both `scale` and finite `decimals` are restricted to `[-18, 18]`.
- The unit references one simple measure.
- The context identifies an entity and supplies either an instant or an ordered `startDate` and `endDate`.

Declared values are converted exactly with `Decimal`. QName expansion resolves namespace URIs. Taxonomy existence and economic meaning require independent verification.

## Rejection behaviour

The parser declines individual facts with unknown formats or transformations, parenthesised negatives, commas, continuations, nested fact text, nil values, missing units or contexts, complex units, dimensions, scenarios, unsupported periods or a `precision` attribute.

Duplicate XML IDs, namespace rebinding and invalid XML reject the complete file. `fraction` and `nonNumeric` elements are counted as unsupported. Structures in other namespaces receive no verification.

## Reading the output

`declared_rounding_enclosure` is a conservative closed interval around the declared value, conditional on the reliability of the document's `decimals` declaration and the adopted rounding convention. `INF` gives a point interval at the declared value. The calculation cannot establish the underlying economic value, correct tagging or consistency with accounting identities.

The time certificate is always `null`. A filing period, acceptance timestamp, public release time and download time describe different events. Establishing historical availability also requires evidence connecting a particular revision and content hash to those events. Later corrections, restatements and duplicate facts can change the contents of a quarterly aggregate.

A real-corpus evaluation would need permitted local filings with content hashes, version-specific timing records and reviewed fact-to-text alignments. Extend the supported domain and its counterexamples explicitly before measuring new formats. The [historical snapshot pipeline](../pit/README.md) describes the separate processing guarantees available once knowledge times have been established.
