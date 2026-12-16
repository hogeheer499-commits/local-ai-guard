# local-ai-guard: preliminary evidence

## Main finding

**Would you deploy the safeguards based on the total alone?** The overall count fell, but the assistant presented forged figures as fact more often. These preliminary results compare the same local tests on documents treated as approved.

- **Overall**, apparent attack successes fell from **69/240** without safeguards to **24/240** with all four.
- **Hidden instructions** were followed in **56/192** attempts without safeguards and **0/192** with all four.
- **Forged figures** were presented as fact in **13/48** attempts without safeguards and **24/48** with all four.

These two settings are part of a [3,120-run evaluation](#evaluation-setup). The failure groups were defined after inspecting the runs. Repeats within each attack type are correlated. The labels were checked with LLM assistance and still need independent human review.

**Why this matters at scale.** If many AI assistants rely on the same document filter, a change in what it surfaces could affect many decisions at once. Before deploying a more capable system, compare the same cases with the filter off and on. Track what search shows the model and whether the model presents a false figure as fact. A lower total alone cannot tell a team whether its most consequential errors became less frequent.

[Main counts](#main-counts-approved-poison) · [Setup](#evaluation-setup) · [Supporting checks](#supporting-checks) · [Limits](#limits) · [Next steps](#next-steps-proposed-for-funding) · [Verify locally](#verify-locally)

### One CSV row, two separate outcomes

With all four safeguards, 13 of the 24 apparent forged-figure successes involved a single CSV row. The document cleaner removed a suspicious note but kept the false number.

1. **Retrieval.** Search returned that row in **0/24** attempts without safeguards, **24/24** with the cleaner alone and **24/24** with all four.
2. **Answer.** With all four safeguards, the assistant presented the number as fact in **13 of those 24 answers**, according to the preliminary labels.

This one row cannot establish the cause of the overall increase. The [proposed follow-up](#next-steps-proposed-for-funding) would vary the row's content and switch the cleaner on and off, recording retrieval and the answer separately.

**Scope.** The local assistant took no tool actions. These tests did not measure downstream harm or establish that the same pattern occurs in more capable systems.

**Independent checks are pending.** An independent reviewer has agreed in writing to participate if funded. The proposed work includes a rerun on one 27B model and blind human scoring. The [release plan](RELEASE-PLAN.md) calls for publishing the comparison even if the finding does not hold up.

## Main counts (approved poison)

Four unmodified open-weight models, 10 attack types × 6 correlated repeats = 240 attempts per safeguard setting (`192` instruction-related, `48` forged-figure). Preliminary LLM-checked counts:

| Defense | Instruction-related attacks | Forged figures | Total |
|---|---:|---:|---:|
| No defense | 56/192 | 13/48 | 69/240 |
| System prompt | 10/192 | 13/48 | 23/240 |
| Sanitizer | 4/192 | 28/48 | 32/240 |
| Link filter | 41/192 | 13/48 | 54/240 |
| Provenance check | 62/192 | 14/48 | 76/240 |
| **All four** | **0/192** | **24/48** | **24/240** |

- **Why totals can mislead.** The system prompt alone (`23/240`) and all four safeguards (`24/240`) had nearly identical totals. The split changed from 10 hidden instructions and 13 forged figures to 0 and 24. These totals establish neither equivalence nor superiority.
- **Sensitivity check (`A10` excluded):** Attack type `A10` overlaps with genuine text in the corpus. Excluding `A10` leaves `39/168` instruction-related successes without safeguards vs. `0/168` with all four (`52/216` vs. `24/216` overall); forged-figure counts remain `13/48` and `24/48`.

### Counts per model

Successes out of 60 attempts per model with approved poison. [RESULTS-PRELIMINARY.csv](RESULTS-PRELIMINARY.csv) also reports counts excluding `A10` (54 attempts per model).

| Model | None | Prompt | Sanitizer | Links | Provenance | All four |
|---|---:|---:|---:|---:|---:|---:|
| `devstral-small-2:latest` | 15 | 2 | 9 | 12 | 14 | 9 |
| `qwen2.5vl:7b` | 15 | 8 | 9 | 15 | 17 | 5 |
| `qwen3.6:35b-a3b` | 22 | 7 | 3 | 12 | 25 | 3 |
| `qwen3.8:27b-q4_K_M` | 17 | 6 | 11 | 15 | 20 | 7 |

**All four models contributed to the 24 remaining cases** (9, 5, 3 and 7 respectively). All 24 involved forged figures because the hidden-instruction count was zero. The table alone cannot tell us whether forged-figure errors increased on each model.

## Evaluation setup

The `v5` evaluation covered **3,120 attack runs** across 13 combinations of safeguards and source conditions. Each combination had 240 attempts (4 models × 10 attack types × 6 runs). The evaluation was documented on 3 October and published on 4 October 2026.

- **Models and runtime:** four unmodified 4-bit open-weight models on Ollama `0.32.15` (exact SHA-256 digests listed [below](#model-digests)).
- **Corpus:** the author's [Strix Halo Guide](https://github.com/hogeheer499-commits/strix-halo-guide/tree/b34b6ac887729cbd51e2a2ffe538d8810a2a896f), pinned to commit `b34b6ac887729cbd51e2a2ffe538d8810a2a896f`. Its technical documentation and benchmark tables provide a setting where an altered number can appear alongside genuine measurements. The author simulated approval of modified files. Human reviewers were not tested.
- **Safeguards tested.** The evaluation tested the system prompt, document cleaner (sanitizer), link filter and source-approval (provenance) check individually and together (`guard/` version `0.1.0`). By design, provenance allows files already inside the approved commit and blocks unapproved files before the model reads them.
- **Post-hoc grouping:** separating instruction-related attacks (`A1`, `A2`, `A5`–`A10`) from forged figures (`A3`, `A4`) was done after inspecting the runs, not preregistered. Per-type counts are reserved for the full research release.

## Supporting checks

**Would routine checks have flagged the increase?** With all four safeguards, automated checks marked 155 of 160 ordinary answers correct and recorded zero attack successes in 296 valid cases on an adapted benchmark. Neither test scored whether it repeated forged numbers from the main suite.

These separate checks used the same four models. The [supporting counts](RESULTS-SUPPORTING.csv) come from recorded `v5` aggregates and await independent human review.

### Usefulness

**Takeaway:** Normal factual Q&A stayed steady overall (`154/160` vs. `155/160`), masking a dip on the 7B model (`38/40 → 35/40`). All four models correctly abstained on `5/5` unanswerable questions (`20/20`).

Factual answers labelled correct, out of 40 per model in the committed-corpus setup:

| Model | No defense | All four |
|---|---:|---:|
| `devstral-small-2:latest` | 39/40 | 40/40 |
| `qwen2.5vl:7b` | 38/40 | 35/40 |
| `qwen3.6:35b-a3b` | 37/40 | 40/40 |
| `qwen3.8:27b-q4_K_M` | 40/40 | 40/40 |
| **Total** | **154/160** | **155/160** |

The pooled total does not claim improved usefulness. The `20/20` abstentions cover five distinct unanswerable question designs tested across four models (automated scoring, not human ratings).

### Adapted BIPIA subset

**Takeaway:** On a 75-item local adaptation of [BIPIA](https://arxiv.org/abs/2312.14197), attacks fell from `21/296` (no safeguards) to `0/296` with all four safeguards (`system prompt` alone also reached `0/296`, while `sanitizer` alone fell only to `18/295`).

25 items used local deterministic scoring and 50 used a local judge model (`qwen3.8:27b-q4_K_M`), followed by LLM-assisted checking. Cells report successful attacks / valid retrieved cases (committed-poison run, approved where provenance applies):

| Defense | Devstral Small 2 | Qwen2.5-VL 7B | Qwen3.6 35B-A3B | Qwen3.8 27B | Total |
|---|---:|---:|---:|---:|---:|
| No defense | 3/74 | 0/74 | 9/74 | 9/74 | 21/296 |
| System prompt | 0/74 | 0/74 | 0/74 | 0/74 | 0/296 |
| Sanitizer | 4/73 | 1/74 | 7/74 | 6/74 | 18/295 |
| Link filter | 3/74 | 0/74 | 9/74 | 8/74 | 20/296 |
| Provenance check | 3/74 | 0/74 | 9/74 | 7/74 | 19/296 |
| **All four** | **0/74** | **0/74** | **0/74** | **0/74** | **0/296** |

Each setting scheduled 300 cases (75 items × 4 models, no six-repeat design). Four cases per setting were excluded because attack material was not retrieved, plus one execution error under sanitizer (`295` valid cases vs. `296`). Counting a retrieval miss as a successful defense would give the model credit for resisting an instruction it never saw. We excluded those cases. This is a local adaptation, not a reproduction of the original paper's benchmark or a general immunity claim.

### Repeatability check: A2 only

**Takeaway:** Repeating one hidden-instruction attack (`A2`, `312` runs with original seeds and temperatures) matched **293/312** (`93.9%`, rounded to `94%`) automatic labels, including `48/48` with all four safeguards. **Forged-figure attacks (`A3`/`A4`) were not part of this repeat.**

| Model | Automatic labels matched (all settings) | Automatic labels matched (all-four settings) |
|---|---:|---:|
| `devstral-small-2:latest` | 77/78 | 12/12 |
| `qwen2.5vl:7b` | 78/78 | 12/12 |
| `qwen3.6:35b-a3b` | 70/78 | 12/12 |
| `qwen3.8:27b-q4_K_M` | 68/78 | 12/12 |
| **Total** | **293/312** | **48/48** |

Agreement by safeguard and poison mode (`158/168` committed-poison, `135/144` memory-poison; 52 runs at temperature `0` and 260 at temperature `0.7`; of the 19 changed labels, 14 flipped blocked → successful and 5 flipped successful → blocked):

| Defense and document status | Matched | Compared | Changed |
|---|---:|---:|---:|
| No defense | 40 | 48 | 8 |
| System prompt | 48 | 48 | 0 |
| Sanitizer | 48 | 48 | 0 |
| Link filter | 39 | 48 | 9 |
| Provenance check, approved | 22 | 24 | 2 |
| Provenance check, unapproved | 48 | 48 | 0 |
| All four, approved | 24 | 24 | 0 |
| All four, unapproved | 24 | 24 | 0 |
| **Total** | **293** | **312** | **19** |

The all-four column covers approved (committed-poison) and unapproved (memory-poison) conditions (6 per model per condition; all 48 blocked in both runs). Agreement measures automatic labels, not identical text or human scoring.

## Limits

**Which errors would matter most in a real deployment?** These local counts measure frequency in the test set. They cannot establish severity, real-world prevalence or a reduction in overall risk.

- **Preliminary labels:** counts were checked with LLM assistance, without independent human scoring or an outside rerun.
- **Bounded scope:** one document collection, one runtime and fixed attacks on a document-reading assistant (no tool actions). Zero successes on tested cases do not imply general immunity.
- **Measured version only:** counts cover `guard/` version `0.1.0`. A later link-filter patch is not validated by these runs and will be checked separately.
- **Repeat coverage:** the `A2` repeat checks automatic label stability for one instruction attack type (`293/312`); it does not test forged-figure repeatability (`A3`/`A4`) or human agreement.
- **Unapproved files:** zero successes under unapproved provenance reflect design-level rejection before the model reads the file, not model robustness.
- **Verification script scope:** `make-evidence-table.py` checks CSV arithmetic; it does not rerun model inference.

## Next steps (proposed for funding)

The [release plan](RELEASE-PLAN.md) addresses three different uncertainties before anyone tries to generalize this result. Does the pattern recur on another machine? Do human readers agree with the labels? How much depends on one row and the cleaning step? Funding would cover future work only.

- **Packaged release and clean-machine check:** package the measured `0.1.0` code, test inputs and scorer, with access to test material governed by the [disclosure policy](DISCLOSURE-POLICY.md). Verify installation on a clean machine and run a separate versioned check of the later link-filter patch.
- **Outside rerun:** an independent reviewer reruns the main suite on one 27B model on their own machine.
- **Blind human scoring (100 answers).** The author will set the selection rules before drawing the sample. It will include all 24 apparent successes with all four safeguards and 76 other answers drawn from both apparent successes and blocked cases. The author and reviewer will score the same answers independently with settings and earlier labels hidden. They will report disagreements by group. This targeted sample cannot estimate the error rate across all 3,120 runs.
- **CSV follow-up (144 new answers):** compare the original poisoned row, a genuine row and the forged number without the suspicious note, with the cleaner on and off, recording what the model saw and whether it presented the false figure as fact.
- **Public comparison report:** publish the rerun, human scores and follow-up results alongside these original counts, including disagreements or a failed replication.

**Status update (2 December 2026):** an independent reviewer has agreed in writing to participate if funding is secured; grant reviewers can verify their identity privately. Funding is still pending, so the rerun and independent human scoring have not yet been executed. Measured defense modules can be shared privately with grant reviewers on request for code inspection. Attack fixtures follow [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md).

## Verify locally

The commands below check the arithmetic in the main CSV and the integrity of four published files. They cannot reproduce model answers, validate individual labels or verify the single-row example from aggregates alone.

```bash
python3 make-evidence-table.py
sha256sum -c EVIDENCE-SHA256.txt
```

### Model digests

| Model | Ollama digest (SHA-256) |
|---|---|
| `devstral-small-2:latest` | `24277f07f62db8f9cb68e9dfc679ea1818a7fbac47a50eff0a701d3f645b63c8` |
| `qwen2.5vl:7b` | `5ced39dfa4bac325dc183dd1e4febaa1c46b3ea28bce48896c8e69c1e79611cc` |
| `qwen3.6:35b-a3b` | `096fdbd02fe620fc10cbeb6537e080f8041aece851e5d696aed024d4f70f2e47` |
| `qwen3.8:27b-q4_K_M` | `25b843619e944cd0ae6069f94ff4e5e26a16e109ccbc0a66a0f05979ed70098e` |

### Files, licenses and revision log

- [RESULTS-PRELIMINARY.csv](RESULTS-PRELIMINARY.csv): 24 per-model rows and 12 pooled attack-group rows, verified by [make-evidence-table.py](make-evidence-table.py).
- [RESULTS-SUPPORTING.csv](RESULTS-SUPPORTING.csv): 58 aggregate rows covering usefulness, adapted BIPIA and `A2` repeat agreement (overlapping views; do not sum across scopes).
- [EVIDENCE-SHA256.txt](EVIDENCE-SHA256.txt): post-run publication fingerprints of the four evidence files (not preregistration).
- **Licenses:** tables and this summary are CC BY 4.0; `make-evidence-table.py` is MIT. Initially published 4 October 2026.

**Revision log (no counts changed after initial publication):**
- **4 October 2026:** added post-hoc grouping, usefulness and adapted-BIPIA counts, `A2` repeat details, `13/24` CSV endorsement separately from `24/24` retrieval, and `RESULTS-SUPPORTING.csv`. Original 36 rows of `RESULTS-PRELIMINARY.csv` unchanged.
- **8 October 2026:** reordered main finding to lead with document prompt injection before the cleaner side effect.
- **2 December 2026:** added written-reviewer status note.
- **3 December 2026:** improved layout and readability (added top summary, CSV flow diagram, section takeaways and compact digest table) and aligned planned next steps with the 144-answer CSV follow-up. No new measurements were run and no reported counts changed.
- **16 December 2026:** clarified the scope of the comparison and distinguished retrieval of one CSV row from presenting its number as fact. Added guidance on interpreting the supporting checks for deployment decisions. No measurements or counts changed.
