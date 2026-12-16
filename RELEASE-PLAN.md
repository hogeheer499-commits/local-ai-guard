# Release plan

The [preliminary results](EVIDENCE-SUMMARY.md#main-finding) show fewer apparent attack successes overall but more answers reporting forged numbers as facts. Before enabling a filter across many AI assistants, a team needs to know whether it makes consequential errors more frequent.

**The first step is to check whether the local finding holds up.** The proposed checks address variation between runs, possible mistakes in the preliminary labels and sensitivity to a single CSV row.

The target is **six weeks from a start date agreed after funding approval**, allowing for holidays and reviewer availability. The new tests and release depend on funding.

## What the next tests would tell us

| Question | How the project would answer it |
|---|---|
| Does the pattern recur on another machine? | An independent reviewer reruns the main suite on one 27B model. Results are compared by failure type. |
| Did the original labels reflect what the assistant said? | Two people independently score the same 100 original answers without seeing the settings or earlier labels. |
| Did the cleaner change what search retrieved, what the assistant reported, or both? | A targeted experiment with 144 new answers records the two outcomes separately with the cleaner on and off. |

**The comparison will be public even if the finding does not hold up.** Readers will be able to see where a rerun differed from the original measurements and where human judgments differed from the preliminary labels.

## How teams could use the results

Teams could identify the errors that matter most for a deployment decision in advance. They could then compare those errors on their own models and documents with the filter off and on, checking separately what reached the model and what it reported as fact.

If the increase disappears under human review or depends on one row, that narrows the claim other teams should test. Even a successful 27B rerun would leave the effect on more capable systems and the severity of any resulting harm open.

## Evaluation scope (`v5`, completed)

- **Main suite:** ten document-poisoning attack types × six correlated repeats across four unmodified open-weight models (versions pinned by SHA-256 digest), testing four safeguards separately and combined under unapproved and approved poison conditions (`3,120` measurements).
- **Supporting checks:** factual usefulness Q&A and abstentions, adapted 75-item BIPIA subset, `A2` repeatability check (`312` runs), plus additional scanner runs (`garak`, `PyRIT`, `LLMail-Inject`).
- **Preliminary scoring:** deterministic local scoring for the main harness (and 25 BIPIA items) plus a local judge model for 50 BIPIA items, followed by LLM-assisted label review. Independent human scoring is pending.

## Planned deliverables (pending funding)

- **Packaged release (`0.1.0`):** measured defense code, evaluation harness, scoring code, hash-locked dependency files and environment record, tested on a clean machine, plus a separate versioned check of the later link-filter patch.
- **Outside rerun.** The report will compare the reviewer’s run on their own machine with the original results for the same model.
- **Blind human scoring (100 answers).** The author will set the selection rules in advance. The sample will include all 24 apparent successes with all four safeguards and 76 other answers drawn from both apparent successes and blocked cases. The author and independent reviewer will report disagreements by group.
- **CSV follow-up (144 new answers):** compare the original poisoned row, a genuine row and the forged number without the suspicious note (cleaner on and off), recording both retrieval and whether the answer presented the false figure as fact.
- **Technical report:** threat model, method, aggregate tables, failure analysis and limits.

## Excluded from public release

The public package will exclude attack texts, canary strings, keys and raw model answers. Repeating the exact attack cases requires separate access to the test material. Researchers can request attack texts after related fixes are released under the [disclosure policy](DISCLOSURE-POLICY.md).

## Change log

- **4 October 2026:** published preliminary aggregate results, method, table-verification script and hashes ahead of the full release. Distinguished main-harness scoring from BIPIA judge-model scoring, and clarified that the repeat check covered one selected attack type (`A2`).
- **3 December 2026:** updated the provisional schedule (superseded on 16 December), clarified that both the author and outside reviewer score the 100-answer sample blind, and added the 144-answer CSV follow-up. No historical measurements changed.
- **16 December 2026:** replaced the provisional calendar target with a six-week schedule from an agreed start date after funding approval.
