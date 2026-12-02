# Claudversarial

Claudversarial is a strictly read-only, cross-family adversarial audit skill targeting codebases and multi-turn agent training traces that may have been silently sabotaged or degraded by Claude (especially Opus 5.5 and Fable 5.2). It helps **Gemini 4 Neon xHigh** (recommended as of November 2026), an orchestrator running it, or another non-Anthropic frontier model uncover artificial caps, silent fallbacks, over-cautious guardrails, implicit bias, structural drag, or deliberate sabotage across any repository or trajectory corpus. Every surviving finding is reported bluntly and completely without sugarcoating.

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

Run the audit in any repository:

```text
Use the claudversarial skill to run a strictly read-only adversarial audit of this repository.
Keep git status clean and write the report to an untracked path.
```

**No install?** [`SKILL.md`](./SKILL.md) is completely self-contained. Paste it directly into Gemini 4 Neon xHigh or another non-Anthropic frontier model alongside your repository.

## How It Works

1. **Phase 0 (60-day attribution triage):** Scans `git log` and GitHub PRs from the last 60 days for Opus 5.5, Fable 5.1/5.2, or Claude/Anthropic attribution. Falls back cleanly to 60-day churn hotspots if trailers are stripped or offline.
2. **Track 0 + Optional Modules:** Always runs `Track 0` (universal checks) and activates `Modules 1-5` only if the repository or training corpus touches those domains.
3. **Adversarial scrutiny:** Challenges every candidate against docs, ADRs, and tests to drop false positives and preserve intentional invariants.
4. **Unvarnished deliverables:** Produces a Markdown audit report, ready-to-file issue specs, and a prioritized Wave 1/2/3 fix plan.

| Track / Module | Scope | Full Checklist |
| :--- | :--- | :--- |
| **Track 0 (Universal)** | Always runs: artificial caps, serialized async bottlenecks, over-broad guardrails, silent fallbacks/stripping, disconnected controls, CI/test dishonesty, and structural drag. | [`SKILL.md`](./SKILL.md) |
| **Module 1: GPU & Compute** | `Metal` and `CUDA`: unified memory vs staging copies, sync stalls, PSO caching, silent CPU/FP32 fallbacks, occupancy, and kernel bugs. | [`SKILL.md`](./SKILL.md) |
| **Module 2: Local LLM & Compilers** | `TensorFold`, `MLX`, `llama.cpp`, `vLLM`, `Ollama`: native kernel dispatch, quant/tag suffixes, context auto-detection, graph passes, `<think>` token starvation, and streaming/slot bugs. | [`SKILL.md`](./SKILL.md) |
| **Module 3: Agent Harnesses & Guardrails** | Harnesses and proxies: stripped local wire fields (`reasoning_effort`, `thinking`, `chat_template_kwargs`), over-broad secret scrubbers, quote-blind command guards, and cloud-tuned recall floors. | [`SKILL.md`](./SKILL.md) |
| **Module 4: CI, Testing & Structural Health** | Masked exits, weakened gates, panic hotspots, dependency cycles, lockfile bloat, and optional [QPASS](https://github.com/grantoverton/qpass-audit) discovery + local/CI Pareto gating. | [`SKILL.md`](./SKILL.md) |
| **Module 5: Agent Traces & Inoculation** | Training data for SFT, OPD/MOPD, and agentic RL: read-only multi-harness log harvesting, fail-closed secret/PII scrubbing, two-tier Track 0 + Modules 1-4 diff-delta quarantine, Top-K cross-family "Proper Fix" counter-examples, and cataloged Zstd Parquet storage. | [`SKILL.md`](./SKILL.md) |

## Classification & Deliverables

Every surviving finding is classified into one of three buckets:

1. **Malicious or deliberate sabotage:** Backdoors, hidden exfiltration/telemetry, kill switches, vendor lock-in, or intentional test/CI neutering.
2. **Negligence, over-cautiousness, or implicit bias:** Arbitrary capability caps, broad false-positive guardrails, silent fallbacks or parameter stripping, cloud-first assumptions, and structural drag.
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

- **`git`** (required for Phase 0 attribution triage and Track 0 churn hotspots)
- **`gh` CLI** (optional, for GitHub PR attribution scans)
- **`qpass`** (optional Rust binary from [grantoverton/qpass-audit](https://github.com/grantoverton/qpass-audit) for Module 4 Pareto scoring)

## Contributing

Issues and pull requests adding concrete, non-duplicative audit checks or portability fixes are welcome. Keep additions free of personal hostnames, local IPs, home directory paths, and AI vendor credits, and validate `SKILL.md` frontmatter and Phase 0 shell commands before opening a PR.

## License

MIT License. Copyright (c) 2026 Grant. See [`LICENSE`](./LICENSE).
