# AI usage

**Jesse van Dijk** designed, ran and verified this project, and takes full responsibility for all code, measurements and published claims.

## Author's work

- **System and threat model:** built `local-ai-guard` around a commit-pinned local document corpus and defined the unapproved vs. approved poison threat model and four separable safeguards.
- **Evaluation design:** designed the ten document-poisoning attack types, the six-repeat evaluation matrix across four open-weight models, the usefulness checks and the adapted BIPIA and `A2` repeat checks.
- **Execution and analysis:** ran all 3,120 measurements and supporting checks locally, investigated failure modes (including tracking when search returned one altered CSV row and when the assistant presented its number as fact), and built the post-hoc breakdown between hidden instructions and forged figures.
- **Verification and release:** reviewed all code, unit tests (`50` tests on the measured `0.1.0` package), aggregate CSVs (`make-evidence-table.py`), model digests and publication hashes.

## AI assistance

AI coding and writing tools were used as productivity aids on parts of the implementation, tests and documentation, and automated LLM passes were used to check preliminary attack labels against the scoring rubric. Every piece of code, table and claim was reviewed by the author, and [blind human scoring](RELEASE-PLAN.md#planned-deliverables-pending-funding) by the author and an independent reviewer is planned if funded.
