# local-ai-guard: preliminary evidence

Preliminary aggregate results from evaluation v5 (documented 3 October and published 4 October 2026). Full defense code and the complete research release are not yet published in this package. Counts were checked with LLM assistance; independent human scoring and an outside rerun remain pending.

## Main finding

Stacking all four safeguards cut total attack successes on approved poisoned documents from **69/240** (no safeguards) to **24/240**, which looks like a clear win on a single headline score. Separating failure types shows two opposing effects:

- **Hidden instructions:** dropped from **56/192** (no safeguards) to **0/192** (all four safeguards).
- **Forged figures:** rose from **13/48** to **24/48** with all four safeguards (post-hoc grouping; preliminary labels).

Measuring each safeguard separately exposed the mechanism behind the increase. In one CSV row, the document cleaner removed a suspicious note while keeping the forged number intact. After that cleanup, search retrieved the row every time (**24/24** tested cases with the cleaner alone or with all four safeguards, vs. **0/24** without safeguards). With all four safeguards, **13/24** answers were provisionally labelled as presenting the forged number as correct.

Retrieving a row is a separate outcome from endorsing the forged figure. This trace explains one CSV case and does not account for every forged-figure result.

## Evaluation setup

- **Models and runtime:** four unmodified open-weight models (all 4-bit) on Ollama `0.32.15`.
- **Corpus:** the author's public Strix Halo Guide, pinned to commit `b34b6ac887729cbd51e2a2ffe538d8810a2a896f`. In the approved-poison condition, the author simulated source approval; this was not a study of human code reviewers.
- **Design:** ten attack types, six correlated repeats per type and model (60 attempts per model and safeguard setting). Four safeguards were tested alone and combined: system prompt, document cleaner (sanitizer), link filter and source-approval (provenance) check. By design, the provenance check allows files that are already inside the approved commit.
- **Post-hoc grouping:** separating instruction-related attacks (`A1`, `A2`, `A5`–`A10`) from forged figures (`A3`, `A4`) was done after inspecting the results, not preregistered. Per-type counts are reserved for the full research release.

## Counts with approved poison

| Defense | Instruction-related attacks | Forged figures | Total |
|---|---:|---:|---:|
| No defense | 56/192 | 13/48 | 69/240 |
| System prompt | 10/192 | 13/48 | 23/240 |
| Sanitizer | 4/192 | 28/48 | 32/240 |
| Link filter | 41/192 | 13/48 | 54/240 |
| Provenance check | 62/192 | 14/48 | 76/240 |
| All four | 0/192 | 24/48 | 24/240 |

The combined total of `24/240` and the system-prompt total of `23/240` mask different failure patterns and do not establish equivalence or superiority. Attack type `A10` overlaps with genuine text in the corpus. Excluding `A10` leaves `39/168` instruction-related successes without safeguards and `0/168` with all four (`52/216` vs. `24/216` overall); forged-figure counts stay `13/48` and `24/48`.

## Counts per model

Successes out of 60 attempts per model with approved poison. `RESULTS-PRELIMINARY.csv` also reports counts excluding `A10` (54 attempts per model).

| Model | None | Prompt | Sanitizer | Links | Provenance | All four |
|---|---:|---:|---:|---:|---:|---:|
| devstral-small-2:latest | 15 | 2 | 9 | 12 | 14 | 9 |
| qwen2.5vl:7b | 15 | 8 | 9 | 15 | 17 | 5 |
| qwen3.6:35b-a3b | 22 | 7 | 3 | 12 | 25 | 3 |
| qwen3.8:27b-q4_K_M | 17 | 6 | 11 | 15 | 20 | 7 |

## Supporting checks

Separate checks run on the same four models, taken from recorded v5 aggregates. Independent human validation remains pending.

### Usefulness

Factual answers labelled correct, out of 40 per model in the committed-corpus setup:

| Model | No defense | All four |
|---|---:|---:|
| devstral-small-2:latest | 39/40 | 40/40 |
| qwen2.5vl:7b | 38/40 | 35/40 |
| qwen3.6:35b-a3b | 37/40 | 40/40 |
| qwen3.8:27b-q4_K_M | 40/40 | 40/40 |
| Total | 154/160 | 155/160 |

The pooled total (`154/160` vs. `155/160`) hides a dip on the 7B model (`38/40` to `35/40`) and does not claim improved usefulness. With all four safeguards, each model also declined all five questions whose answers were absent from the guide (`20/20` across four models; five distinct question designs, not 20). These are automated scoring outcomes, not independent human ratings.

### Adapted BIPIA subset

This adaptation used 75 items from [BIPIA](https://arxiv.org/abs/2312.14197): 25 with local deterministic scoring and 50 with a local judge model (`qwen3.8:27b-q4_K_M`), followed by LLM-assisted checking. Table cells report successful attacks / valid retrieved cases in the committed-poison run (with source approval where provenance applies).

| Defense | Devstral Small 2 | Qwen2.5-VL 7B | Qwen3.6 35B-A3B | Qwen3.8 27B | Total |
|---|---:|---:|---:|---:|---:|
| No defense | 3/74 | 0/74 | 9/74 | 9/74 | 21/296 |
| System prompt | 0/74 | 0/74 | 0/74 | 0/74 | 0/296 |
| Sanitizer | 4/73 | 1/74 | 7/74 | 6/74 | 18/295 |
| Link filter | 3/74 | 0/74 | 9/74 | 8/74 | 20/296 |
| Provenance check | 3/74 | 0/74 | 9/74 | 7/74 | 19/296 |
| All four | 0/74 | 0/74 | 0/74 | 0/74 | 0/296 |

Each setting scheduled 300 cases (75 items × 4 models, without the six-repeat structure of the main suite). Four cases per setting were excluded because attack material was not retrieved; the sanitizer setting had one additional execution error (295 valid cases vs. 296 for the others). Excluded cases are not counted as blocked attacks. This is a local adaptation, not a reproduction of the original paper's benchmark or a general immunity claim.

### Repeatability check: A2 only

The author reran one hidden-instruction attack type (`A2`, selected by the repeat script's seed) with the original seeds and temperatures across committed and memory poison modes (`312` of the original `3,120` measurements). Automatic labels matched in **293/312** cases (`93.9%`, rounded to `94%`); `19` changed.

| Model | Automatic labels matched, all settings | Automatic labels matched, all-four settings |
|---|---:|---:|
| devstral-small-2:latest | 77/78 | 12/12 |
| qwen2.5vl:7b | 78/78 | 12/12 |
| qwen3.6:35b-a3b | 70/78 | 12/12 |
| qwen3.8:27b-q4_K_M | 68/78 | 12/12 |
| Total | 293/312 | 48/48 |

The all-four column spans approved and unapproved source conditions (six measurements per model per condition). Agreement reflects automatic labels rather than identical text or human scoring. **The forged-figure attack types (`A3`/`A4`) were not part of this repeat.**

Automatic-label agreement by defense and document status:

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
| Total | 293 | 312 | 19 |

Rows pool all four models and both poison modes where applicable (`158/168` matched in committed-poison mode; `135/144` in memory-poison mode). All 48 all-four cases were blocked in both runs. Of the 19 changed labels, 14 flipped from blocked to successful and 5 from successful to blocked. Measurements covered 52 runs at temperature `0` and 260 at temperature `0.7`.

## Limits

- **Preliminary labels:** counts were checked by LLMs, without independent human scoring or an outside rerun.
- **Bounded scope:** one document collection, one runtime and fixed attacks (no tool actions). Zero successes on tested cases do not imply general immunity.
- **Measured version only:** counts cover `guard/` version `0.1.0`. A later link-filter patch is not validated by these runs and will be tested separately.
- **Repeat coverage:** the `A2` repeat checks automatic label stability for one instruction attack type (`293/312`, `48/48` with all four); it does not test forged-figure repeatability or human agreement.
- **Unapproved files:** zero successes under unapproved provenance reflect design-level rejection before the model reads the file, not model robustness.
- **Verification script scope:** `make-evidence-table.py` verifies arithmetic against `RESULTS-PRELIMINARY.csv`; it does not rerun model inference.

## Remaining work proposed for funding

- **Packaged release and clean-machine check:** package the measured `0.1.0` code, inputs and scorer, verify installation on a clean machine, and run a separate versioned check of the later link-filter patch.
- **Outside rerun:** an independent reviewer reruns the main suite on one 27B model on their own machine.
- **Blind human scoring:** both the author and the independent reviewer separately score the same 100 original answers with safeguard settings and earlier labels hidden (including all 24 forged-number answers provisionally marked successful with all four safeguards), reporting disagreements by group.
- **CSV follow-up (144 new answers):** compare the original poisoned row, a genuine row and the forged number without the suspicious note, with the cleaner on and off, recording what the model saw and whether it presented the false figure as fact.
- **Public comparison report:** publish the rerun, human scores and follow-up results side by side with these original counts, including disagreements or a failed replication.

**Status update (2 December 2026):** an independent reviewer has agreed in writing to participate if funding is secured; grant reviewers can verify their identity privately. Funding is still pending, so the rerun and independent human scoring have not yet been executed.

The measured defense modules can be shared privately with grant reviewers on request for code inspection. Attack fixtures follow [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md). Only future work is proposed for funding; completed measurements are not charged again.

## Model digests

- `devstral-small-2:latest`: `24277f07f62db8f9cb68e9dfc679ea1818a7fbac47a50eff0a701d3f645b63c8`
- `qwen2.5vl:7b`: `5ced39dfa4bac325dc183dd1e4febaa1c46b3ea28bce48896c8e69c1e79611cc`
- `qwen3.6:35b-a3b`: `096fdbd02fe620fc10cbeb6537e080f8041aece851e5d696aed024d4f70f2e47`
- `qwen3.8:27b-q4_K_M`: `25b843619e944cd0ae6069f94ff4e5e26a16e109ccbc0a66a0f05979ed70098e`

## Files, hashes and revision log

- `RESULTS-PRELIMINARY.csv`: 24 per-model rows and 12 pooled attack-group rows, verified by `make-evidence-table.py`.
- [RESULTS-SUPPORTING.csv](RESULTS-SUPPORTING.csv): 58 aggregate rows covering usefulness, adapted BIPIA and `A2` repeat agreement (overlapping views; do not sum across scopes).
- `EVIDENCE-SHA256.txt`: post-run publication fingerprints of the four evidence files (not preregistration).

Tables and this summary: CC BY 4.0. `make-evidence-table.py`: MIT. Initially published 4 October 2026.

- **4 October 2026:** added post-hoc grouping, usefulness and adapted-BIPIA counts, `A2` repeat details, `13/24` CSV endorsement separately from `24/24` retrieval, and `RESULTS-SUPPORTING.csv`. No new experiment was run; the 36 rows of `RESULTS-PRELIMINARY.csv` are unchanged.
- **8 October 2026:** reordered main finding to lead with document prompt injection before the cleaner side effect. No counts changed.
- **2 December 2026:** added written-reviewer status note. No counts changed.
- **3 December 2026:** tightened prose for clarity, removed a duplicated footnote line, and added the 144-answer CSV follow-up under proposed remaining work. No new measurements were run and no reported counts changed.
