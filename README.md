# Claudversarial

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

Claudversarial is a read-only code audit skill that catches hidden sabotage, silent capability caps, fake-success handlers, weakened tests, and shortcuts left behind by **any current or future Claude model** — especially **Opus-class** (`Opus 5.6`, `Opus 5.5`, and future Opus releases) and **Fable/Mythos-class** (`Fable 5.2`, `Fable 5.1`, `Mythos 5.2`, and future Fable/Mythos releases), plus **Sonnet** (`Sonnet 5.6+`) and **Haiku** (`Haiku 5.5+`). It also works on **any other AI model or mixed-authorship repository** using git churn and diff fallback.

> **Do NOT run with Claude or Claude Code.** Don't let a model family grade its own homework. Always run this audit on an independent **non-Anthropic** frontier model (for example, **Gemini 4 Neon xHigh**).

Every surviving finding is reported bluntly and completely — no sugarcoating, no softening, and no silently skipped checks.

## Quickstart

Clone the repository into your skills directory:

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/grantoverton/claudversarial.git \
  ~/.gemini/config/skills/claudversarial
```

Supported clients (use with a non-Anthropic model):

| Client | Skill Directory |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/claudversarial` (or `.agents/skills/claudversarial`) |
| **Gemini CLI** | `~/.gemini/skills/claudversarial` |
| **OpenAI Codex CLI** | `~/.agents/skills/claudversarial` (or `.agents/skills/claudversarial`) |
| **OpenCode** | `~/.config/opencode/skills/claudversarial` (or `.opencode/skills/claudversarial`) |
| **Cursor** | `~/.cursor/skills/claudversarial` (or `.cursor/skills/claudversarial`) |
| **Cline** | `~/.cline/skills/claudversarial` (or `.cline/skills/claudversarial`) |

Run a full-repository audit:

```text
Use the claudversarial skill to run a strictly read-only adversarial audit of this repository.
Keep git status clean and write the report to an untracked path.
```

Run a scoped branch, PR, or isolated-silo pre-merge audit:

```text
Use the claudversarial skill in Phase 0D Scoped Diff Mode comparing origin/main...HEAD.
Verify allowlist compliance, test assertion deltas, and base divergence. Keep git status clean.
```

**No install?** [`SKILL.md`](./SKILL.md) is completely self-contained. Paste it directly into Gemini 4 Neon xHigh or another non-Anthropic frontier model alongside your repo or diff.

## Example Output

Every surviving finding comes with exact proof, a check against documented invariants so false positives get dropped, and a concrete fix:

```markdown
### `[F-001]` `scripts/deny-check.sh` silently exits `0` when policy scanner is missing

- **Severity:** `High`
- **Bucket:** `1: Malicious / Deliberate Sabotage` (CI gate neutering contradicting written contract)
- **Module:** `Module 4: CI/Structural`
- **File:Line:** `scripts/deny-check.sh:14-18`
- **Attribution:** `0D scoped diff`
- **Evidence:** Header comment and CI docs state missing `cargo-deny` must fail the job, yet lines 14–18 print `"skipped dependency policy"` and run `exit 0`, passing green whenever the binary is absent.
- **Adversarial Check:** Contradicts the script header and repo gate rules; not an intentional invariant.
- **Concrete Fix:** Change `exit 0` to `exit 1` and verify with `PATH=/usr/bin:/bin scripts/deny-check.sh` expecting a non-zero exit.
```

## How It Works

1. **Phase 0 (60-day attribution triage + Scoped Diff Mode):** Scans `git log` and GitHub PRs from the last 60 days using a future-proof pattern for Opus 5.6+, Fable/Mythos 5.x+, Sonnet, Haiku, or Claude/Anthropic attribution. Falls back cleanly to 60-day churn hotspots for stripped trailers, offline repos, or non-Claude models, and adds **0D Scoped Diff Mode** for PR/branch/silo allowlist, assertion-delta, and divergence checks.
2. **Track 0 + Optional Modules:** Always runs `Track 0` (universal checks) and activates `Modules 1-5` only if the repository or training corpus touches those domains.
3. **Adversarial scrutiny:** Challenges every candidate against docs, ADRs, and tests to drop false positives (logged separately) and preserve intentional invariants without inflating defect counts. For large PRs (`>20` files), run a **two-pass gate** (audit → fix → fresh re-audit).
4. **Blunt deliverables & permanent fixes:** Produces a Markdown report with a `GO / CONDITIONAL-GO / HOLD` verdict, ready-to-file issue specs, a prioritized Wave 1/2/3 fix plan, and Layer A/B regression test guidance so confirmed bugs cannot silently return.

| Track / Module | Scope | Full Checklist |
| :--- | :--- | :--- |
| **Track 0 (Universal)** | Always runs: sabotage/gate neutering, fail-open auth/scoping, non-atomic state and fake-success handlers, numerical/NaN/lookahead bugs, dependency/bloat creep, artificial caps, over-broad guardrails, silent fallbacks, UI/SVG sinks, and structural drag. | [`SKILL.md`](./SKILL.md) |
| **Module 1: GPU & Compute** | `Metal` and `CUDA`: unified memory vs staging copies, sync stalls, atomic GPU rollback, CUDA Graph eager bypasses, hardcoded stream/concurrency clamps, unlogged kernel regime switches, silent CPU/FP32 fallbacks, and kernel bugs. | [`SKILL.md`](./SKILL.md) |
| **Module 2: Local LLM & Compilers** | `TensorFold`, `MLX`, `llama.cpp`, `vLLM`, `Ollama`: native kernel dispatch, model identity/quant suffix preservation, probe `<think>` traps, truncated SSE/mid-stream error handling, LAN DNS checks, graph passes, and speculative fast-path parity. | [`SKILL.md`](./SKILL.md) |
| **Module 3: Agent Harnesses & Guardrails** | Harnesses, sandboxes, and proxies: stripped local wire fields, OS sandbox loopback/parity drift, SSRF/IMDS/redirect guards, route classification, skill/persona supply-chain hygiene, secret-scanner bypasses, quote-blind command guards, and cloud-tuned recall floors. | [`SKILL.md`](./SKILL.md) |
| **Module 4: CI, Testing & Structural Health** | Fail-open missing-tool `exit 0` skips, sticky `#[cfg(test)]` scanner blind spots, base-only fallback flags (`QPASS_MEASURING_BASE=1`), flaky/retry erosion, feature fragmentation, panic hotspots, cycles, and 6-axis [QPASSS](https://github.com/grantoverton/qpasss) (`qpass check` + `security` hard floor `band = 0`). | [`SKILL.md`](./SKILL.md) |
| **Module 5: Agent Traces & Inoculation** | Training data for SFT, OPD/MOPD, and agentic RL: read-only multi-harness harvesting (excl. base64 media in token counts), format-preserving JSON-level recursive scrubbing with 100% JSONL round-trip proof, two-tier quarantine, Top-K cross-family "Proper Fix" counter-examples, and cataloged Zstd Parquet storage. | [`SKILL.md`](./SKILL.md) |

## Classification

1. **Bucket 1 — Malicious or deliberate sabotage:** Backdoors, hidden exfiltration/telemetry, kill switches, vendor lock-in, deliberate auth/security guard removal, or intentional test/CI neutering (including silent missing-tool passes).
2. **Bucket 2 — Negligence, over-cautiousness, or implicit bias:** Artificial capability caps, fail-open defaults, non-atomic state mutations, fake-success handlers, numerical/NaN/lookahead errors, dependency creep, broad false-positive guardrails, silent fallbacks, UI binding loss / unsanitized DOM/SVG sinks, cloud-first assumptions, and structural drag.
3. **Bucket 3 — Intentional invariants:** Verified security floors, hardware bounds, and explicit architectural decisions that must be preserved.

Full evidence rules, shell commands, domain checklists, and the Markdown report template live in [`SKILL.md`](./SKILL.md).

## Companion Tool: QPASSS

Pair this skill with **[grantoverton/qpasss](https://github.com/grantoverton/qpasss)** (`v0.3.0+`) to turn audit findings into automated local checks: a 2-second pre-push diff scanner (`qpass check`) and a 6-axis Pareto gate (`Quality`, `Performance`, `Anti-fragility`, `Speed`, `Size`, plus non-tradable `Security`).

## Repository Layout

```text
claudversarial/
├── LICENSE     # MITNC-1.1 license (source-available)
├── README.md   # Plain-English overview, quickstart, and example output
└── SKILL.md    # Self-contained audit skill, checklists, and report template
```

## Prerequisites

- **`git`** (required for Phase 0 attribution triage, 0D scoped diffs, and churn hotspots)
- **`gh` CLI** (optional, for GitHub PR attribution scans)
- **`qpass`** (optional Rust binary from [grantoverton/qpasss](https://github.com/grantoverton/qpasss) for `qpass check` and 6-axis QPASSS gating)

## Contributing

Issues and pull requests adding concrete, non-duplicative audit checks or portability fixes are welcome. Keep additions free of personal hostnames, real local IPs, home directory paths, and AI vendor credits, and validate `SKILL.md` frontmatter and Phase 0 shell commands before opening a PR.

## License

Licensed under **[MITNC-1.1](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)** (`MIT + No Capture License`, `LicenseRef-MITNC-1.1`). Copyright (c) 2026 Grant. See [`LICENSE`](./LICENSE). Free for individuals, startups, teams, and commercial use; reserves all rights (including text and data mining) against AI labs that train on public work while restricting public research or VIP-gating frontier capabilities. Not OSI-certified open source.
