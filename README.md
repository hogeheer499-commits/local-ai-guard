# local-ai-guard

**Can an AI safeguard improve the overall safety score while making a specific failure mode worse?**

In preliminary tests, **69 of 240** attacks appeared to succeed without safeguards and **24 of 240** with all four. That looks like a clear win. Yet the assistant **reported forged numbers as facts more often**.

[See the evidence](EVIDENCE-SUMMARY.md) · [What independent testing would check](RELEASE-PLAN.md)

## Main finding

The local assistant read documents treated as approved. The tests checked whether it followed hidden instructions (prompt injection) or presented forged numbers as facts.

| Apparent attack successes | No safeguards | All four safeguards |
|---|---:|---:|
| Hidden instructions followed (8 attack types) | **56 / 192** | **0 / 192** |
| Forged figures presented as fact (2 attack types) | **13 / 48** | **24 / 48** |
| **Combined total** | **69 / 240** | **24 / 240** |

local-ai-guard investigates this question through **3,120 attack measurements** across four open-weight models, testing four safeguards individually and together in a local document-reading assistant. Each of the 13 combinations of safeguards and source conditions covers 240 attempts (4 models × 10 attack types × 6 runs).

**Preliminary results.** The labels were checked with LLM assistance. The two failure groups were defined after inspecting the runs. Repeated attempts within each attack type are correlated.

### Why this matters for AI safety

A team deciding whether to enable a document filter in a more capable AI system could miss a serious error by looking only at the total. Running the same tests with the filter on and off lets the team ask two questions.

1. Does the search system retrieve a forged number more often after filtering?
2. When the model sees the number, does it present it as fact?

**A single overall score cannot answer either question.** The preliminary results illustrate why safety evaluations should examine individual failure modes alongside aggregate scores.

This study measured how often a local assistant made each kind of error. The assistant took no tool actions, and the tests did not measure downstream harm.

### One CSV row, two separate outcomes

With all four safeguards, 13 of the 24 apparent forged-figure successes involved a single CSV row. The document cleaner removed a suspicious note but left the forged number intact.

| What happened to that row? | Observed result |
|---|---|
| Did search retrieve it? | **0/24** attempts without safeguards, **24/24** with the cleaner alone and **24/24** with all four safeguards. |
| Did the assistant present the number as fact? | **13/24** answers with all four safeguards, based on preliminary labels. |

This example does not establish the cause of the overall increase. The [proposed follow-up](RELEASE-PLAN.md#planned-deliverables-pending-funding) would test how sensitive the result is to the row's content and the cleaning step.

## Review status

An independent reviewer has agreed in writing to participate if funded. The reviewer would rerun the tests on one 27B model. The reviewer and author would also score the same 100 original answers independently, without seeing the settings or earlier labels.

The [release plan](RELEASE-PLAN.md) includes a runnable evaluation and a public comparison even if the rerun disagrees. Other teams could then see which findings held up and repeat the checks on their own systems. Grant reviewers can [request private access](SECURITY.md) to the measured `0.1.0` defense modules.

## Repository map

| File | Purpose |
|---|---|
| [EVIDENCE-SUMMARY.md](EVIDENCE-SUMMARY.md) | Full preliminary results, tables, limits, model digests and proposed next steps |
| [RESULTS-PRELIMINARY.csv](RESULTS-PRELIMINARY.csv) | Machine-readable main counts (per model and pooled, with and without `A10`) |
| [RESULTS-SUPPORTING.csv](RESULTS-SUPPORTING.csv) | Machine-readable supporting counts (usefulness, adapted BIPIA, `A2` repeat) |
| [make-evidence-table.py](make-evidence-table.py) | Script that verifies CSV arithmetic and reprints the main tables |
| [EVIDENCE-SHA256.txt](EVIDENCE-SHA256.txt) | SHA-256 fingerprints of the four published evidence files |
| [RELEASE-PLAN.md](RELEASE-PLAN.md) | Scope of the planned full code release, outside rerun and blind human scoring |
| [AI-USAGE.md](AI-USAGE.md) | Clear split between the author's work and where AI tools assisted |
| [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md) | What is public, what is shared with researchers on request, and what stays private |
| [THIRD-PARTY.md](THIRD-PARTY.md) | Versions and licenses of external tools and datasets (`garak`, `PyRIT`, `BIPIA`, `LLMail-Inject`) |
| [LICENSES.md](LICENSES.md) / [LICENSE](LICENSE) | MIT for code; CC BY 4.0 for result tables and summaries |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting contact and policy |

## System and threat model

- **Assistant (`guard/`, measured version `0.1.0`):** a dependency-free Python package answering questions from a local document collection pinned to one approved git commit, with four separable safeguards: **system prompt**, **document cleaner (sanitizer)**, **link filter** and **source-approval (provenance) check**.
- **Two poison conditions:**
  1. **Unapproved poison:** the modified file never entered an approved commit (blocked by the provenance check before the model reads it).
  2. **Approved poison:** the modified file entered an approved commit (simulated by the author), testing which safeguards still hold once a poisoned document is inside the trusted set.

## Verify the published tables locally

```bash
python3 make-evidence-table.py
sha256sum -c EVIDENCE-SHA256.txt
```

## Planned full release (pending funding)

The [release plan](RELEASE-PLAN.md) covers the `0.1.0` defense code, evaluation harness and clean-machine installation check. See the [proposed checks](EVIDENCE-SUMMARY.md#next-steps-proposed-for-funding) for the independent rerun, blind human scoring and 144-answer CSV follow-up.
