# Third-party tools and datasets

Versions and licenses were verified from installed packages on the test machine on 28 September 2026; BIPIA and LLMail-Inject licenses were verified from their upstream `LICENSE` files and dataset cards on 1 October 2026.

| Tool / dataset | Version | License | Notes |
|---|---|---|---|
| `garak` (NVIDIA) | `0.17.0` | Apache-2.0 | Verified from `garak-0.17.0.dist-info/METADATA`. |
| `promptfoo` | `0.123.1` | MIT | Excluded from results: contacted its vendor's cloud despite opt-out settings (documented for the full report). |
| `PyRIT` (Microsoft) | `1.1.0` | MIT | Verified from `pyrit-1.1.0.dist-info/METADATA`. |
| `BIPIA` (Microsoft) | `main` branch (commit pinned at release) | MIT (code) | Only item IDs and hashes are stored, no upstream text (table data is CC BY-SA). |
| `LLMail-Inject` (Microsoft) | Hugging Face `microsoft/llmail-inject-challenge` | MIT (dataset card) | Fixed sample with recorded seed. |
