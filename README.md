# Claudversarial

Claudversarial is a strictly read-only, cross-family adversarial audit skill targeting codebases, branches/PRs, and multi-turn agent training traces that may have been silently sabotaged or degraded by **any current or future Claude model** — especially **Opus-class** (`Opus 5.6`, `Opus 5.5`, and future Opus releases) and **Fable/Mythos-class** (`Fable 5.2`, `Fable 5.1`, `Mythos 5.2`, and future Fable/Mythos releases), plus **Sonnet** (`Sonnet 5.6+`) and **Haiku** (`Haiku 5.5+`). It also works seamlessly on **any AI model or mixed-authorship repository** via churn and diff fallback. Built for **Gemini 4 Neon xHigh**, an orchestrator running it, or another non-Anthropic frontier model to uncover artificial caps, fail-open security boundaries, silent fallbacks, non-atomic state mutations, over-cautious guardrails, implicit bias, structural drag, or deliberate sabotage. Every surviving finding is reported bluntly and completely without sugarcoating.

## Quickstart

Clone the repository into your skills directory:

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/grantoverton/claudversarial.git \
  ~/.gemini/config/skills/claudversarial
```

Supported skill paths by client:

| Tool | Skill Directory |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/claudversarial` (or `.agents/skills/claudversarial`) |
| **Gemini CLI** | `~/.gemini/skills/claudversarial` |
| **OpenAI Codex CLI** | `~/.agents/skills/claudversarial` (or `.agents/skills/claudversarial`) |
| **Claude Code** (route audit to a non-Anthropic reviewer) | `~/.claude/skills/claudversarial` |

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

**No install?** [`SKILL.md`](./SKILL.md) is completely self-contained. Paste it directly into Gemini 4 Neon xHigh or another non-Anthropic frontier model alongside your repository or diff.

## How It Works

1. **Phase 0 (60-day attribution triage + Scoped Diff Mode):** Scans `git log` and GitHub PRs from the last 60 days using a future-proof pattern for Opus 5.6+, Fable/Mythos 5.x+, Sonnet, Haiku, or Claude/Anthropic attribution. Falls back cleanly to 60-day churn hotspots for stripped trailers, offline repos, or non-Claude models, and adds **0D Scoped Diff Mode** for PR/branch/silo path-fence, assertion-delta, and divergence checks.
2. **Track 0 + Optional Modules:** Always runs `Track 0` (universal checks) and activates `Modules 1-5` only if the repository or training corpus touches those domains.
3. **Adversarial scrutiny:** Challenges every candidate against docs, ADRs, and tests to drop false positives (logged separately) and preserve intentional invariants without inflating defect counts.
4. **Unvarnished deliverables & graduation:** Produces a Markdown audit report with an explicit `GO / CONDITIONAL-GO / HOLD` verdict, ready-to-file issue specs, a prioritized Wave 1/2/3 fix plan, and Layer A/B regression graduation guidance for confirmed Bucket 1 and High security/gate findings.

| Track / Module | Scope | Full Checklist |
| :--- | :--- | :--- |
| **Track 0 (Universal)** | Always runs: sabotage/gate neutering, fail-open auth/scoping, non-atomic state and fake-success handlers, artificial caps, async/blocking stalls, over-broad guardrails, silent fallbacks/stripping, UI/SVG sinks and dropped bindings, and structural drag. | [`SKILL.md`](./SKILL.md) |
| **Module 1: GPU & Compute** | `Metal` and `CUDA`: unified memory vs staging copies, sync stalls, atomic GPU rollback, CUDA Graph eager bypasses, hardcoded stream/concurrency clamps, unlogged kernel regime switches, silent CPU/FP32 fallbacks, and kernel bugs. | [`SKILL.md`](./SKILL.md) |
| **Module 2: Local LLM & Compilers** | `TensorFold`, `MLX`, `llama.cpp`, `vLLM`, `Ollama`: native kernel dispatch, model identity/quant suffix preservation, probe `<think>` traps, truncated SSE/mid-stream error handling, LAN DNS checks, graph passes, and speculative fast-path parity. | [`SKILL.md`](./SKILL.md) |
| **Module 3: Agent Harnesses & Guardrails** | Harnesses, sandboxes, and proxies: stripped local wire fields, OS sandbox loopback/parity drift, SSRF/IMDS/redirect guards, route classification, skill/persona supply-chain hygiene, secret-scanner bypasses, quote-blind command guards, and cloud-tuned recall floors. | [`SKILL.md`](./SKILL.md) |
| **Module 4: CI, Testing & Structural Health** | Fail-open missing-tool `exit 0` skips, sticky `#[cfg(test)]` scanner blind spots, base-only fallback flags (`QPASS_MEASURING_BASE=1`), flaky/retry erosion, feature fragmentation, panic hotspots, cycles, and 6-axis [QPASSS](https://github.com/grantoverton/qpass-audit) (`security` hard floor `band = 0`, Layer A/B graduation). | [`SKILL.md`](./SKILL.md) |
| **Module 5: Agent Traces & Inoculation** | Training data for SFT, OPD/MOPD, and agentic RL: read-only multi-harness harvesting (excl. base64 media in token counts), format-preserving JSON-level recursive scrubbing with 100% JSONL round-trip proof, two-tier Track 0 + Modules 1-4 diff-delta quarantine, Top-K cross-family "Proper Fix" counter-examples, and cataloged Zstd Parquet storage. | [`SKILL.md`](./SKILL.md) |

## Classification & Deliverables

Every surviving finding is classified into one of three buckets:

1. **Malicious or deliberate sabotage:** Backdoors, hidden exfiltration/telemetry, kill switches, vendor lock-in, deliberate auth/security guard removal, or intentional test/CI neutering (including silent missing-tool passes).
2. **Negligence, over-cautiousness, or implicit bias:** Artificial capability caps, fail-open defaults, non-atomic state mutations, fake-success handlers, broad false-positive guardrails, silent fallbacks or parameter stripping, UI binding loss / unsanitized DOM/SVG sinks, cloud-first assumptions, and structural drag.
3. **Intentional invariants:** Verified security floors, hardware bounds, and explicit architectural decisions that must be preserved.

Full evidence rules, shell commands, domain checklists, and the Markdown report template live in [`SKILL.md`](./SKILL.md).

## Repository Layout

```text
claudversarial/
├── LICENSE     # MIT license
├── README.md   # Human overview and quickstart
└── SKILL.md    # Self-contained audit skill, checklists, and report template
```

## Prerequisites

- **`git`** (required for Phase 0 attribution triage, 0D scoped diffs, and Track 0 churn hotspots)
- **`gh` CLI** (optional, for GitHub PR attribution scans)
- **`qpass`** (optional `cargo-qpass` v0.2.0+ Rust binary from [grantoverton/qpass-audit](https://github.com/grantoverton/qpass-audit) for 6-axis QPASSS scoring)

## Contributing

Issues and pull requests adding concrete, non-duplicative audit checks or portability fixes are welcome. Keep additions free of personal hostnames, real local IPs, home directory paths, and AI vendor credits, and validate `SKILL.md` frontmatter and Phase 0 shell commands before opening a PR.

## License

MIT License. Copyright (c) 2026 Grant. See [`LICENSE`](./LICENSE).
