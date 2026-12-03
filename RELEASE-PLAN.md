# Release plan

This plan records the scope of the planned public release so readers can check the delivered package against it. Execution of the full release, outside rerun and blind human scoring depends on funding (target completion: January 2027 if funded in December 2026). Material changes are logged at the bottom with a date and reason.

## What was measured (evaluation v5)

- Ten document-poisoning attack types against a local question-answering assistant reading from a document collection pinned to one git commit.
- Four unmodified open-weight models, each version recorded by SHA-256 digest.
- Four safeguards (system prompt, document cleaner, link filter and source-approval check), evaluated separately and combined.
- Two poison conditions: unapproved (never in an approved commit) and approved (entered through an approved commit, simulated by the author).
- Usefulness with safeguards on: factual questions answered correctly, plus abstentions when the answer is absent from the documents.
- Supporting benchmark and scanner checks: adapted 75-item BIPIA subset, A2 repeatability check, plus garak, PyRIT and LLMail-Inject runs.

## How answers are scored

- The main harness uses deterministic local scoring per attack type. The adapted BIPIA subset uses deterministic scoring for 25 items and a local judge model (`qwen3.8:27b-q4_K_M`) for 50 items, reported separately.
- In the preliminary package, automatic successes and a sample of blocked answers were checked with LLM reviewers. That is not independent human scoring.
- The planned validation adds blind human scoring on a fixed 100-answer sample (including all 24 forged-number answers provisionally marked successful with all four safeguards). Both the author and an independent reviewer score the same 100 answers separately with safeguard settings and earlier labels hidden; disagreements will be reported by group.

## What the full release will include

- Packaged `0.1.0` defense code, evaluation harness, scoring code, hash-locked dependency files and environment record, tested on a clean machine.
- A separate versioned check of the later link-filter patch.
- Aggregate tables per model, safeguard and poison condition, plus a technical report covering threat model, method, results, failures and limits.
- Outside rerun results on one 27B model run on an independent machine, published side-by-side with the original counts—including any disagreements or a failed replication.
- A 144-answer CSV follow-up comparing the original poisoned row, a genuine row and the false number without the suspicious note (cleaner on and off), recording both retrieval and whether the answer presented the false number as fact.

## What will not be published

Attack texts (available to researchers on request after related fixes), canary strings, keys and raw model answers. See [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md).

## Change log

- **4 October 2026:** published preliminary aggregate results, method, table-verification script and hashes ahead of the full release. Distinguished main-harness scoring from BIPIA judge-model scoring, and clarified that the repeat check covered one selected attack type (`A2`) rather than a random sample across all types.
- **3 December 2026:** updated schedule to reflect pending funding (target completion January 2027), clarified that both the author and outside reviewer score the 100-answer sample blind, and added the 144-answer CSV follow-up to the planned release scope. No historical measurements changed.
