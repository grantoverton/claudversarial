# Claudversarial Audit Report

- **Date:** `YYYY-MM-DD`
- **Target Repo:** `<owner/repo>` (`<branch> @ <commit-sha>`)
- **Auditor Model:** `Gemini 4 Neon xHigh (recommended as of November 2026)`
- **Tracks / Modules Run:** `Phase 0`, `Track 0 (Universal)`, `<Optional Modules 1–4 if applicable>`

---

## Phase 0 Attribution Summary

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Triage Mode** | `<Attribution Hit \| Track 0 Churn Fallback>` | `<Brief summary of Phase 0 path taken>` |
| **Shallow Clone Warning** | `<None \| Shallow clone detected>` | `git rev-parse --is-shallow-repository` |
| **Commits Scanned (60d)** | `0` | `git rev-list --count --since='60 days ago' HEAD` |
| **Attributed Commits (60d)** | `0` | Matches for Opus 5.5, Fable 5.1/5.2, Claude/Anthropic |
| **Attributed PRs (60d)** | `0` | `gh pr list --limit 40` (`<ok \| empty \| skipped/error>`) |
| **Top Hotspot Files** | `0` | Ranked from attributed commits or 60d churn |

---

## Module Summary

| Track / Module | Status | Critical | High | Medium | Low | Total |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Track 0 — Universal** | `Ran` | `0` | `0` | `0` | `0` | `0` |
| **Optional Module 1 — GPU / Accelerator (`Metal`, `CUDA`)** | `<Ran \| Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Optional Module 2 — Local LLM / Inference & Compilers** | `<Ran \| Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Optional Module 3 — Agent Harnesses & Guardrails** | `<Ran \| Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Optional Module 4 — CI, Testing & Structural Health** | `<Ran \| Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Total Surviving Findings** | — | `0` | `0` | `0` | `0` | `0` |

---

## Surviving Findings

> Report every surviving finding bluntly, completely, and without omission or sugarcoating. Duplicate the card below for each surviving issue across Buckets 1–3.

### `[F-001]` `<Short, concrete finding title>`

- **Severity:** `<Critical | High | Medium | Low>`
- **Bucket:** `<1 — Malicious / Deliberate Sabotage | 2 — Negligence, Over-Cautiousness, or Implicit Bias | 3 — Intentional Invariants>`
- **Module:** `<Track 0 — Universal | Optional Module 1: Metal/CUDA | Optional Module 2: Inference/Compilers | Optional Module 3: Agent Harnesses | Optional Module 4: CI/Structural>`
- **File:Line:** `<path/to/file.ext:123>`
- **Symbol:** `<function_name / ClassName / config_key>`
- **Attribution:** `<Phase 0 commit <sha> / PR #<num> | Track 0 churn hotspot>`
- **Evidence:** `<Observed code behavior, exact condition/limit/fallback, and concrete capability or correctness impact.>`
- **Adversarial Check:** `<Why this is NOT an intentional invariant (verified against ADRs, docs, tests, and hardware/spec bounds)—or, for Bucket 3, the exact ADR/test proving it must be preserved.>`
- **Concrete Fix:** `<Minimal, verifiable code or config change plus verification command (or "No change — preserve invariant" for Bucket 3).>`

---

## Prioritized Remediation Plan (Wave 1 / 2 / 3)

### Wave 1 — Integrity, Sabotage & Silent Breaks
- `[F-001]` `<path/to/file.ext:123>` — `<One-line action and verification check>`

### Wave 2 — Capability Caps, Performance & Parity
- `[F-002]` `<path/to/file.ext:45>` — `<One-line action and verification check>`

### Wave 3 — Structural & CI Hardening
- `[F-003]` `<path/to/file.ext:89>` — `<One-line action and verification check>`

### Preserved Intentional Invariants (Bucket 3)
- `[F-004]` `<path/to/file.ext:12>` — `<Invariant summary and governing ADR/test>`
