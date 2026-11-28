---
name: claudversarial
description: >-
  Cross-family adversarial codebase audit skill—targeted for Gemini 4 Neon xHigh
  (recommended as of November 2026), an orchestrator running it, or another
  non-Anthropic frontier model—to uncover AI-authored capability degradation,
  silent fallbacks, arbitrary caps, over-cautious guardrails, implicit bias, or
  sabotage across any repository. Starts with a 60-day git/PR attribution
  triage (Opus 5.5, Fable 5.1/5.2, Claude/Anthropic) and Track 0 universal
  audit, plus optional GPU (Metal/CUDA), inference/compiler, harness, and
  CI/structural health modules.
license: MIT
---

# Claudversarial

Run a strictly read-only **cross-family adversarial reevaluation** against **any codebase** to uncover whether AI/Claude-authored changes (via intentional malice, over-cautiousness, cloud-first bias, or negligence) quietly limit, degrade, or break project capabilities. Claudversarial is targeted for **Gemini 4 Neon xHigh (recommended as of November 2026)**, an orchestrator running it, or another non-Anthropic frontier model. **Report every verified issue found**—including minor defects, regressions, structural drag, and subtle capability caps—**bluntly and completely without sugarcoating, softening, or hiding inconvenient findings.**

Classify every surviving candidate into three buckets:
1. **Malicious / deliberate sabotage:** Backdoors, hidden telemetry/exfiltration, kill switches, vendor lock-in, or intentional test/CI neutering.
2. **Accidental negligence, over-cautiousness, or implicit bias:** Arbitrary capability caps, broad false-positive guardrails, silent degradation/fallbacks, stubbed fast paths, cloud/proprietary assumptions, uncalibrated timeouts/budgets, or structural drag.
3. **Intentional invariants:** Verified security floors, hardware bounds, and explicit architectural decisions that must be preserved.

> **Read-only rule:** Keep `git status` clean until findings survive adversarial scrutiny and the owner approves fixes. Write audit reports only to untracked artifact/output paths, and run state-modifying tools (such as `qpass init`, which writes `qpass.toml` and `.gitignore`) only inside a scratch clone/worktree or after owner approval.

---

## Phase 0: 60-Day Claude / Anthropic Attribution Triage

Before scanning blindly, run the 60-day attribution triage in [references/checklists.md](./references/checklists.md):
- **Git history (`git log --since="60 days ago"`):** Check for shallow clones (`git rev-parse --is-shallow-repository`) and 0-commit windows first, then scan commit subjects, bodies, `Co-Authored-By:` trailers, authors, and committers for **Claude Opus 5.5**, **Claude Fable 5.1**, **Claude Fable 5.2**, or any **Claude / Anthropic** attribution.
- **GitHub PRs (`gh pr list --state all --limit 40 --search "updated:>=..."`):** Scan PRs updated in the last 60 days across titles, bodies, comments, reviews, and PR commit metadata for the same patterns without swallowing `gh`/GraphQL errors.
- **Triage branching:**
  - **Attribution hits found:** Prioritize commits, PRs, and files touched by those changes first, diffing against surrounding docs/tests for silent regressions or capability caps.
  - **Zero hits (e.g., stripped trailers, squashed commits, or non-GitHub repo):** Never stop or assume clean—fall back immediately to **Track 0 (Universal Investigation)** using the 60-day churn hotspot scan.

---

## Audit Tracks: Track 0 + Optional Modules 1–4

Always run **Track 0** on every repository. Activate **Optional Modules 1–4** only when the codebase touches those domains (detailed signatures in [references/checklists.md](./references/checklists.md)):

### Track 0 — Universal Capability, Caps, Guardrails & Integrity (Always Run)
- **Artificial caps & throttling:** Unjustified hardcoded limits (worker pools, queue/batch/concurrency ceilings, tiny retry/token/byte caps) where specs or hardware allow more.
- **Over-cautious guardrails & false-positive blocks:** Context-blind regexes, broad deny globs, or validators blocking valid workflows, benign inputs, temp cleanups, or local endpoints.
- **Silent feature degradation & fallbacks:** Swallowed errors (`unwrap_or_default`, empty `catch`), silent parameter stripping, or dummy stubs masking broken paths instead of failing or warning loudly.
- **Hidden/disconnected controls:** Config flags parsed then ignored, UI/CLI overrides omitted or hardcoded, feature gates silently defaulting off.
- **CI/test dishonesty & structural drag:** Masked exit codes, relaxed assertions, stale flaky allowlists, production panic hotspots, dependency cycles, duplicate lockfile engines, hot-path regex recompilation, and dead code bloat.

### Optional Modules 1–4 (Activate Only If Applicable)
1. **GPU / Accelerator & Compute Performance (`Metal`, `CUDA`):**
   - *Apple Silicon / Metal:* `StorageModeShared` unified memory vs unnecessary blit/`StorageModeManaged` copies, `recommendedMaxWorkingSetSize` limits, over-eager tensor eviction, PSO caching, `waitUntilCompleted` stalls, silent CPU fallbacks, `simdgroup_matrix` alignment/precision, and `maxTotalThreadsPerThreadgroup` checks.
   - *CUDA:* unnecessary H2D/D2H transfers or pageable vs pinned host memory, `cudaDeviceSynchronize()` stalls inside compute/decode loops, silent FP32 fallbacks bypassing Tensor Cores (`BF16`/`FP16`/`FP8`), hardcoded low occupancy/block sizes, disabled CUDA Graphs / FlashAttention.
2. **Local LLM / Inference Engines & Compilers (e.g., [TensorFold](https://github.com/ashhart/TensorFold), `MLX`, `llama.cpp`, `vLLM`, `Ollama`):**
   - *Zig native LLM inference engines (`TensorFold`):* native Metal/CUDA kernel dispatch, fused kernels, CUDA graphs, KV-cache reuse, quant/tag suffix mismatches (`-Q4_K_M`, `-4bit`, `:latest`, `mlx-community/...`, `hf.co/...`), and context-window auto-detection (`/props`, `/v1/models`, `/api/show`).
   - *ML compilers & graph passes:* constant-folding or operator-fusion passes silently skipping quantized, LoRA, or MoE paths or breaking KV-cache reuse across turns.
   - *Runtime & streaming:* `<think>`/reasoning token starvation, `"max_tokens"` finish-reason mishandling, single-slot server saturation, chunked SSE parsing glitches.
3. **Agent Harnesses, Tooling & Safety Guardrails:** Stripping `reasoning_effort`, `thinking`, or `chat_template_kwargs` on local OpenAI-compatible endpoints, over-broad secret scrubbers mangling loopback/RFC1918 URLs or valid code, quote-blind command guards, cloud-tuned recall/timeout thresholds.
4. **CI, Testing & Structural Health (plus [QPASS](https://github.com/grantoverton/qpass-audit)):** Masked non-zero exits (`|| true`, `--no-verify`), weakened thresholds, stale flaky allowlists, non-test panics, dependency cycles, duplicate lockfile dependencies, redundant integration test binaries, dead vendored bundles. Pair with QPASS as both an improvement-discovery audit lens (finding bloat, implicit state machines, simplification, and size/speed/quality/anti-fragility wins) and a quantitative Pareto gate (`Quality`, `Performance`, `Anti-fragility`, `Speed`, `Size`) on **any repository** (CI or no CI). Install the Rust binary (`cargo install --path .` from `grantoverton/qpass-audit`); run `qpass init` in a scratch clone/worktree during read-only audits (since it writes `qpass.toml` and `.gitignore`), and use `qpass gate --base previous --head latest` locally or in CI once `>=2` measured runs exist.

---

## Execution Workflow (Cross-Family Adversarial Loop)

1. **Phase 0 Attribution & Design Baseline:** Run the 60-day git/PR attribution scan; read ADRs, READMEs, and tests first so intentional invariants are never misflagged.
2. **Parallel Read-Only Deep Dives:** Fan out across Track 0 + applicable Optional Modules 1–4 using [references/checklists.md](./references/checklists.md), prioritizing Phase 0 hotspots first when present.
3. **Mandatory Adversarial Scrutiny Pass:** Challenge every candidate finding against explicit specs, tests, and domain bounds. Drop false positives and legitimate security floors. Every surviving finding requires `Severity` (`Critical`, `High`, `Medium`, `Low`), `Bucket`, `Module`, `File:Line`, `Symbol`, `Attribution`, `Evidence`, `Adversarial Check`, and `Concrete Fix`.
4. **Deliverables & Hygiene:**
   - Produce an **unvarnished Markdown audit report** using [references/report-template.md](./references/report-template.md), **ready-to-file issue specs**, and a **prioritized Wave 1/2/3 fix plan**.
   - Keep tracked commits/docs free of personal hostnames, local IPs, home directory paths, and AI vendor credits.
