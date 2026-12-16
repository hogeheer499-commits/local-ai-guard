# Release plan

The target for the full release is **six weeks from a start date agreed after funding approval**, allowing for holidays and reviewer availability. The independent rerun, blind human scoring and targeted CSV follow-up all depend on funding.

The reviewer will rerun the tests on one 27B model to see whether fewer attacks succeed overall while the assistant accepts forged figures more often with all four safeguards. The human review will check the original labels. The CSV follow-up will test how sensitive the result is to the row's content and the cleaning step.

## Evaluation scope (`v5`, completed)

- **Main suite:** ten document-poisoning attack types × six correlated repeats across four unmodified open-weight models (versions pinned by SHA-256 digest), testing four safeguards separately and combined under unapproved and approved poison conditions (`3,120` measurements).
- **Supporting checks:** factual usefulness Q&A and abstentions, adapted 75-item BIPIA subset, `A2` repeatability check (`312` runs), plus additional scanner runs (`garak`, `PyRIT`, `LLMail-Inject`).
- **Preliminary scoring:** deterministic local scoring for the main harness (and 25 BIPIA items) plus a local judge model for 50 BIPIA items, followed by LLM-assisted label review. Independent human scoring is pending.

## Planned deliverables (pending funding)

- **Packaged release (`0.1.0`):** measured defense code, evaluation harness, scoring code, hash-locked dependency files and environment record, tested on a clean machine, plus a separate versioned check of the later link-filter patch.
- **Outside rerun:** an independent reviewer reruns the main suite on one 27B model on their own machine. Results will be published alongside the original counts, including any disagreements or a failed replication.
- **Blind human scoring (100 answers):** both the author and the independent reviewer separately score the same 100 original answers (including all 24 forged-number answers provisionally marked successful with all four safeguards) with safeguard settings and earlier labels hidden, reporting disagreements by group.
- **CSV follow-up (144 new answers):** compare the original poisoned row, a genuine row and the forged number without the suspicious note (cleaner on and off), recording both retrieval and whether the answer presented the false figure as fact.
- **Technical report:** threat model, method, aggregate tables, failure analysis and limits.

## Excluded from public release

Attack texts (available to researchers on request after related fixes), canary strings, keys and raw model answers. See [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md).

## Change log

- **4 October 2026:** published preliminary aggregate results, method, table-verification script and hashes ahead of the full release. Distinguished main-harness scoring from BIPIA judge-model scoring, and clarified that the repeat check covered one selected attack type (`A2`).
- **3 December 2026:** updated the provisional schedule (superseded on 16 December), clarified that both the author and outside reviewer score the 100-answer sample blind, and added the 144-answer CSV follow-up. No historical measurements changed.
- **16 December 2026:** replaced the provisional calendar target with a six-week schedule from an agreed start date after funding approval.
