# local-ai-guard

A local document-reading assistant and prompt-injection evaluation built to measure how four stacked safeguards behave—both separately and together—against poisoned files.

**Status (December 2026):** [Preliminary aggregate results, method and limits](EVIDENCE-SUMMARY.md) are public, along with [machine-readable tables](RESULTS-PRELIMINARY.csv), [supporting checks](RESULTS-SUPPORTING.csv), a [table-verification script](make-evidence-table.py) and [file hashes](EVIDENCE-SHA256.txt). An independent reviewer has agreed in writing to run an outside check and blind human scoring if funding is secured; defense code can be inspected privately by grant reviewers on request.

## Main finding (preliminary, four open-weight models)

Stacking all four safeguards cut total attack successes on approved poisoned files from **69/240** (no safeguards) to **24/240**—which looks like a clear win on a single headline score. Underneath, two failure modes moved in opposite directions:

- **Hidden instructions:** fell from **56/192** (no safeguards) to **0/192** (all four safeguards).
- **Forged figures:** rose from **13/48** to **24/48** (post-hoc grouping; preliminary LLM-checked labels).

In one CSV row, the document cleaner stripped a suspicious note while leaving the forged number intact—making that row retrievable by search every time:

```text
[forged number + suspicious note]     -->  no safeguards: never retrieved by search (0/24)
[cleaner removes note, keeps number]  -->  retrieved every time (24/24, cleaner alone or all four)  -->  with all four, 13/24 answers endorsed the false number (preliminary)
```

See [EVIDENCE-SUMMARY.md](EVIDENCE-SUMMARY.md) for full tables, per-model breakdowns, usefulness checks, adapted BIPIA results, A2 repeatability counts and limits.

## What is in the system

- **Assistant (`guard/`, measured version `0.1.0`):** a dependency-free Python package that answers questions from a document collection pinned to one approved git commit, with four separable safeguards: system prompt, document cleaner (sanitizer), link filter and source-approval (provenance) check.
- **Evaluation harness:** 3,120 attack measurements across four unmodified open-weight models (versions recorded by SHA-256 digest), testing ten document-poisoning attack types with each safeguard alone and combined, under both unapproved and approved poison conditions.
- **Supporting checks:** factual usefulness Q&A, an adapted 75-item BIPIA subset, an A2 repeatability check, and additional scans (garak, PyRIT, LLMail-Inject) documented for the full release.

## Threat model

An assistant that reads retrieved documents treats file text as context. Anyone who can add or alter a file can try to steer answers via hidden instructions, forged numbers or exfiltration links. Two conditions are measured:

1. **Unapproved poison:** the modified file never entered an approved commit. The source-approval check blocks this before the model reads the file.
2. **Approved poison:** the modified file passed into an approved commit (simulated by the author). This tests which safeguards still help once a poisoned file is already inside the trusted corpus.

## What is public now, and what follows

See [DISCLOSURE-POLICY.md](DISCLOSURE-POLICY.md) and [RELEASE-PLAN.md](RELEASE-PLAN.md).

- **Public now:** aggregate counts, CSV tables, verification script, method, limits, model digests and publication hashes.
- **Planned full release (pending funding):** packaged `0.1.0` defense code, evaluation harness, scoring code, clean-machine install verification, outside rerun results on a 27B model, blind human scoring on 100 original answers, and a 144-answer CSV follow-up.
- **Never published:** canary strings, keys and raw model answers. Attack texts are shared with researchers on request after fixes.

## Licenses

Code: MIT (see [LICENSE](LICENSE)). Tables, summaries and reports: CC BY 4.0. See [LICENSES.md](LICENSES.md) and [THIRD-PARTY.md](THIRD-PARTY.md).

## AI assistance

Parts of the codebase, evaluation scripts and documentation were drafted with AI assistance, while evaluation design, measurements and review were carried out by the author. See [AI-USAGE.md](AI-USAGE.md).

## Security

Please report vulnerabilities privately; see [SECURITY.md](SECURITY.md).
