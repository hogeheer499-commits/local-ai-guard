# local-ai-guard

A local document-reading assistant and prompt-injection evaluation testing four stacked safeguards—both separately and together—against poisoned files.

> **At a glance (December 2026)**  
> **Data public now:** 3,120 attack measurements across four open-weight models (`v5`, preliminary LLM-checked labels).  
> **Key finding:** Stacking four safeguards cut total attacks from `69/240` to `24/240` (`56/192 → 0/192` hidden instructions), while forged-number successes rose from `13/48` to `24/48`—driven by a document cleaner making one forged CSV row retrievable every time (`0/24 → 24/24`).  
> **Status:** An independent reviewer has agreed in writing to run an outside 27B rerun and blind human scoring if funding is secured. Measured `0.1.0` defense modules are available privately to grant reviewers on request.

## Main finding

On a single headline score, stacking all four safeguards on approved poisoned documents looks like a clear win (`69/240` down to `24/240`). Splitting failure modes reveals two opposing effects:

| Metric (approved poison, 4 models) | No safeguards | All four safeguards |
|---|---:|---:|
| Hidden instructions (8 attack types) | **56 / 192** | **0 / 192** |
| Forged figures (2 attack types, post-hoc) | **13 / 48** | **24 / 48** |
| **Combined total** | **69 / 240** | **24 / 240** |

Testing each safeguard separately traced the increase to one CSV row where the document cleaner removed a suspicious note while leaving the false figure intact:

```text
[forged number + suspicious note]     -->  no safeguards: never retrieved by search (0/24)
[cleaner removes note, keeps number]  -->  retrieved every time (24/24, cleaner alone or all four)  -->  with all four, 13/24 answers endorsed the false number (preliminary)
```

Full tables, per-model counts, usefulness checks, adapted BIPIA results, A2 repeatability counts and limits are in **[EVIDENCE-SUMMARY.md](EVIDENCE-SUMMARY.md)**.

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

The packaged `0.1.0` defense code, evaluation harness, clean-machine installation check, outside 27B rerun, blind human scoring on 100 original answers and 144-answer CSV follow-up are scoped in [RELEASE-PLAN.md](RELEASE-PLAN.md) and [EVIDENCE-SUMMARY.md#next-steps-proposed-for-funding](EVIDENCE-SUMMARY.md#next-steps-proposed-for-funding). Grant reviewers may request private inspection of the measured defense modules via [SECURITY.md](SECURITY.md).
