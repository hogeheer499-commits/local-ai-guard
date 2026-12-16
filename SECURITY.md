# Security policy

## Reviewing the measured code

Grant reviewers can request private access to the measured `0.1.0` defense modules by emailing `jesse@kleinekoe.nl`. This lets reviewers inspect the safeguards while the [runnable release](RELEASE-PLAN.md) is pending. Separate [disclosure rules](DISCLOSURE-POLICY.md) apply to test material.

## Reporting a vulnerability

Please report vulnerabilities privately to `jesse@kleinekoe.nl`. Do not open a public issue or share exploit details in public places.

## Response

I aim to acknowledge reports within 7 days and publish a fix or advisory within 90 days.

## Scope

- **In scope:** the `guard/` package, its HTTP API and the project’s evaluation scripts.
- **Out of scope:** third-party models, Ollama and the external tools listed in [THIRD-PARTY.md](THIRD-PARTY.md) (report those to their respective maintainers).
