# local-ai-guard

**Can an AI safeguard reduce failures overall while making one kind of failure more frequent?**

In preliminary tests of a local document assistant, apparent attack successes fell from **69/240** without safeguards to **24/240** with all four. Yet the assistant **presented forged numbers as facts more often** (from **13/48** to **24/48**).

Before deploying a more capable AI system, teams need to know which failures remain. A total counts every failure equally, even when the consequences could differ sharply.

[Why this matters at scale](#why-this-matters-at-scale) · [Evidence and limits](EVIDENCE-SUMMARY.md) · [Independent checks planned](RELEASE-PLAN.md)

## Main finding

The local assistant read documents treated as approved. The tests checked whether it followed hidden instructions (prompt injection) or presented forged numbers as facts.

| Apparent attack successes | No safeguards | All four safeguards |
|---|---:|---:|
| Hidden instructions followed (8 attack types) | **56 / 192** | **0 / 192** |
| Forged figures presented as fact (2 attack types) | **13 / 48** | **24 / 48** |
| **Combined total** | **69 / 240** | **24 / 240** |

Even **nearly identical totals** hide different risks. With the system prompt alone, the assistant followed 10 hidden instructions and reported 13 forged figures as facts (**23/240**). With all four safeguards, the split was 0 and 24 (**24/240**). [Compare all six settings](EVIDENCE-SUMMARY.md#main-counts-approved-poison).

The full evaluation covered **3,120 attack runs**. Each of 13 combinations of safeguards and source conditions had 240 attempts (4 open-weight models × 10 attack types × 6 runs).

**Preliminary results.** The labels were checked with LLM assistance. The two failure groups were defined after inspecting the runs. Repeated attempts within each attack type are correlated.

## Why this matters at scale

Imagine a team deciding whether a new AI model meets a safety threshold. If several assistants summarize test reports through the same document filter, one altered figure could appear in every summary. Reviewers could mistake that repetition for independent confirmation and approve a wider rollout.

**That scenario is hypothetical.** The local assistant took no tool actions. These tests did not measure downstream harm or establish how often more capable systems would fail.

**Before deployment**, run the same documents and questions with the filter off and on. For each model, record two outcomes separately.

1. **Retrieval.** How often does search show the model the altered figure?
2. **Reporting.** When the model sees it, how often does it present it as fact?

If either rate rises, examine the affected answers before relying on a better overall score.

## One CSV row, two separate outcomes

With all four safeguards, 13 of the 24 apparent forged-figure successes involved a single CSV row. The document cleaner removed a suspicious note but left the forged number intact.

| What happened to that row? | Observed result |
|---|---|
| Did search retrieve it? | **0/24** attempts without safeguards, **24/24** with the cleaner alone and **24/24** with all four safeguards. |
| Did the assistant present the number as fact? | **13/24** answers with all four safeguards, based on preliminary labels. |

This example does not establish the cause of the overall increase. The [proposed follow-up](RELEASE-PLAN.md#planned-deliverables-pending-funding) would test how sensitive the result is to the row's content and the cleaning step.

## Review status

An independent reviewer has agreed in writing to participate if funded. The reviewer would rerun the tests on one 27B model. The reviewer and author would also score the same 100 original answers independently, without seeing the settings or earlier labels.

The [release plan](RELEASE-PLAN.md) includes a runnable evaluation and a public comparison even if the rerun disagrees. Other teams could then see which findings held up and repeat the checks on their own systems. Grant reviewers can [request private access](SECURITY.md#reviewing-the-measured-code) to the measured `0.1.0` defense modules.

## Repository map

| File | Purpose |
|---|---|
| [EVIDENCE-SUMMARY.md](EVIDENCE-SUMMARY.md) | Full preliminary results, tables, limits, model digests and proposed next steps |
| [RESULTS-PRELIMINARY.csv](RESULTS-PRELIMINARY.csv) | Machine-readable main counts (per model and pooled, with and without `A10`) |
| [RESULTS-SUPPORTING.csv](RESULTS-SUPPORTING.csv) | Machine-readable supporting counts (usefulness, adapted BIPIA, `A2` repeat) |
| [make-evidence-table.py](make-evidence-table.py) | Script that verifies CSV arithmetic and reprints the main tables |
| [EVIDENCE-SHA256.txt](EVIDENCE-SHA256.txt) | SHA-256 fingerprints of the four published evidence files |
| [RELEASE-PLAN.md](RELEASE-PLAN.md) | Scope of the planned full code release, outside rerun and blind human scoring |
| [CITATION.cff](CITATION.cff) | Citation details for the project |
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

These commands check the main table arithmetic and file hashes. They do not rerun the model tests.

```bash
python3 make-evidence-table.py
sha256sum -c EVIDENCE-SHA256.txt
```

## Planned full release (pending funding)

The [release plan](RELEASE-PLAN.md) covers the `0.1.0` defense code, evaluation harness and clean-machine installation check. See the [proposed checks](EVIDENCE-SUMMARY.md#next-steps-proposed-for-funding) for the independent rerun, blind human scoring and 144-answer CSV follow-up.
