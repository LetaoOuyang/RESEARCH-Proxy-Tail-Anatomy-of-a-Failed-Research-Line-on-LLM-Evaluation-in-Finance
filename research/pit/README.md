# Point-in-time snapshots from a versioned event log

<p><a href="PROTOCOL.md" title="Protocol"><img src="../../assets/readme/guide/protocol.svg" alt="Protocol" width="34%" height="42" align="top"></a><a href="../theory/pit_noninterference.md" title="Non-interference argument"><img src="../../assets/readme/guide/proof-link.svg" alt="Non-interference argument" width="32%" height="42" align="top"></a><a href="pipeline.py" title="Pipeline"><img src="../../assets/readme/guide/pipeline.svg" alt="Pipeline" width="34%" height="42" align="top"></a><br>
<a href="record.md" title="Check record"><img src="../../assets/readme/guide/run-log.svg" alt="Check record" width="34%" height="42" align="top"></a><a href="results.json" title="Results"><img src="../../assets/readme/guide/results.svg" alt="Results" width="32%" height="42" align="top"></a><a href="test_pipeline.py" title="Tests"><img src="../../assets/readme/guide/tests.svg" alt="Tests" width="34%" height="42" align="top"></a></p>

A historical preprocessing run should give the same result after later revisions arrive. This reference implementation projects an event log at a knowledge cutoff before filtering documents, resolving duplicates, sampling, splitting and selecting a tokenizer.

The recorded checks cover 30 historical base cases, 210 full-pipeline comparisons and 2,100 byte comparisons. Three deliberately faulty implementations show how future data can otherwise change a historical result.

## Build a snapshot

The following example uses the synthetic world generator and returns a dictionary of canonical JSON byte strings.

```python
from research.pit.pipeline import (
    FrozenConfig, build_at_cutoff,
    world_adapter,
)
from research.local.world import generate

events = world_adapter(generate(
    companies=4, quarters=6, contamination=0
))
artifacts = build_at_cutoff(
    events, cutoff=0,
    config=FrozenConfig(), seed=130,
)
```

Run the standard-library checks from the repository root.

```powershell
python -m research.pit.run_checks
```

The runner writes its comparisons and operating information to `research/pit/results.json`. It reads no private corpus and trains no model.

## What counts as historical information

An event contains `event_id`, `document_id`, `knowledge_time`, `record_time`, `operation` and `payload`.

An upsert supplies the complete state, including `text`, `content_sha256`, `source`, `core`, `label` and `metadata`. A tombstone has a null payload. Labels and metadata are versioned with the document so that a later correction cannot silently rewrite an earlier state.

`knowledge_time` determines when the complete state becomes visible. `record_time` retains the time asserted by the original record. A revision can therefore keep its old record time while acquiring a later knowledge time. Visible records require integer times with `record_time ≤ knowledge_time`.

The implementation checks the consistency of these declarations. Establishing when every field actually became knowable requires external provenance evidence.

### Projection and validation

The outer input is a finite list or tuple of dictionaries. Each header needs non-empty string event and document IDs and an integer knowledge time, excluding booleans.

1. Read the headers and project to `knowledge_time ≤ cutoff`. For later events, leave the payload unread, including its fields, hash and serialisation.
2. Validate every visible event's schema, hash, label and metadata types, time ordering and unique event ID.
3. Resolve each document's latest state in ascending `(knowledge_time, event_id)` order. The event ID breaks ties independently of input order. A visible tombstone removes the active document.

A future duplicate event ID becomes a conflict only when visible. Future deletions likewise leave previous snapshots intact. The guarantee assumes well-formed headers, historically fixed IDs and an append-only log. Editing an old event or inserting a backdated event changes the historical information set.

## What stays identical

`canonical_history(events, cutoff=...)` constructs a `HistoricalSnapshot` containing both the complete visible history and the restored active documents. Two logs can end with identical active documents while preserving different revision histories.

`run_pipeline(snapshot, cutoff=..., config=..., seed=...)` reconstructs the history, verifies its agreement with the supplied documents and binds the cutoff. Each subsequent stage checks its cutoff and recorded knowledge times.

The stable outputs are `configuration.json`, `history.json`, `snapshot.json`, `filter.json`, `deduplicate.json`, `sample.json`, `split.json`, `tokenizer_candidates.json`, `selected_tokenizer.json` and `artifact_hashes.json`.

With the same historical projection, code, configuration, seed and Python/Unicode-normalisation runtime, these products should be byte-identical. Their canonical UTF-8 JSON excludes the clock, full-log hash, total corpus length and future-exclusion count. The external runner records operational information separately.

## Six stages at the cutoff

1. **`filter_documents`** applies the fixed source and core rules. It uses Unicode NFKC normalisation, case folding, whitespace handling, `\w+` tokenisation and the declared stopwords.
2. **`deduplicate`** joins exact normalised-text duplicates and non-empty token sets meeting the rational Jaccard threshold. Transitive components use the earliest knowledge time, then document and event IDs, to select a representative. Empty sets never match through `0/0`. The all-pairs implementation is budgeted for at most 1,000 events.
3. **`sample_documents`** orders historical document IDs using a fixed hash and an exogenous seed, then applies `sample_limit`. Future candidates cannot consume the random stream or change the sample size.
4. **`split_documents`** uses a separate hash namespace and seed for train and development assignments. This synthetic split makes no empirical claim about event independence.
5. **`fit_tokenizer`** counts training tokens only. For each fixed `(capacity, min_frequency)` candidate, it orders tokens by descending frequency with lexical tie-breaking and reserves unknown and padding IDs.
6. **`select_tokenizer`** minimises development unknown-token rate plus the fixed capacity penalty, using exact fractions. Candidate order breaks ties. With no development tokens it selects the first candidate. Empty training data produce an empty vocabulary.

The configuration, thresholds, rules and candidate set must have been available historically or selected independently of the future. A seed intended to carry no future information must be independent of the whole world or conditionally independent of the future given the history. Marginal independence from the future alone is insufficient. The [proof](../theory/pit_noninterference.md) separates this assumption from deterministic composition.

## Counterexamples and regression checks

`world_adapter` reads only `id`, `recorded_time` and `text` from the synthetic rows. It assigns the recorded time to the knowledge time by convention, with source `synthetic-world`, `core=false` and `label=null`. The adapter cannot recover a true availability time from an incorrect record time.

The three `naive_*` examples expose future information through whole-corpus vocabulary fitting, selection of the latest duplicate and sampling based on total corpus length. They remain outside the main pipeline.

The [tests](test_pipeline.py) also cover revisions, tombstones, malformed future payloads, duplicate event IDs, equal-time ties, input permutations, duplicate bridges, empty splits, forged snapshots and cutoff checks throughout the pipeline. The [seed checks](seed_checks.py) examine the independence assumptions separately.

### Independent review correction

The first implementation relied on Python equality in places where `False` compares equal to `0` and `True` to `1`. A reviewer showed that substituting these values in a label, core flag or cutoff could change the canonical JSON bytes while passing the old checks.

The corrected implementation checks field types strictly and compares canonical document bytes after reconstructing the history. The regression suite covers all three substitutions and boolean variants of document knowledge times. The corrected run supplies the evidence for the entry-point checks.
