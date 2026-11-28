# Claudversarial (`claudversarial`)

An open-source **cross-family adversarial auditing skill and checklist suite**—targeted for **Gemini 4 Neon xHigh (recommended as of November 2026)**, an orchestrator running it, or another non-Anthropic frontier model—to inspect **any repository** and uncover whether AI- or Claude-authored code has degraded, throttled, or over-restricted project capabilities through silent fallbacks, arbitrary caps, negligence, over-cautious guardrails, or implicit bias. Auditors must **report every surviving issue found bluntly, completely, and without sugarcoating.**

- **Phase 0 (60-Day Attribution Triage):** Checks for shallow clones and empty commit windows, then scans the last 60 days of `git log` (messages, `Co-Authored-By:` trailers, authors, committers) and GitHub PRs (`gh pr list`, bodies, comments, reviews, commits) for **Claude Opus 5.5**, **Claude Fable 5.1**, **Claude Fable 5.2**, or any **Anthropic / Claude** model—falling back cleanly to **Track 0** when trailers are stripped or squashed.
- **Track 0 (Universal — Always Runs):** Audits any language or stack for artificial caps, serialized async bottlenecks, over-broad guardrails, silent error/config stripping, disconnected controls, CI/test neutering, and structural drag.
- **Optional Modules 1–4 (Activate Only If Applicable):**
  1. **GPU / Accelerator & Compute Performance (`Metal`, `CUDA`):**
     - *Apple Silicon / Metal:* `StorageModeShared` unified memory vs unnecessary blit/`StorageModeManaged` copies, `recommendedMaxWorkingSetSize`, over-eager tensor eviction, PSO caching, `waitUntilCompleted` stalls, silent CPU fallbacks, `simdgroup_matrix` alignment, and `maxTotalThreadsPerThreadgroup` checks.
     - *CUDA:* unnecessary H2D/D2H transfers or pageable vs pinned host memory, `cudaDeviceSynchronize()` stalls inside compute/decode loops, silent FP32 fallbacks bypassing Tensor Cores (`BF16`/`FP16`/`FP8`), hardcoded low occupancy/block sizes, disabled CUDA Graphs / FlashAttention.
  2. **Local LLM / Inference Engines & Compilers (e.g., [TensorFold](https://github.com/ashhart/TensorFold), `MLX`, `llama.cpp`, `vLLM`, `Ollama`):**
     - *Zig native LLM inference engines (`TensorFold`):* native Metal/CUDA kernel dispatch, fused kernels, CUDA graphs, KV-cache reuse, quant/tag suffix handling (`-Q4_K_M`, `-4bit`, `:latest`), and missing context auto-detection.
     - *ML compilers & graph passes:* constant-folding or operator-fusion passes skipping quantized/LoRA/MoE paths or breaking KV-cache reuse.
     - *Runtime & streaming:* `<think>` token starvation, `"max_tokens"` finish-reason mishandling, single-slot server saturation, chunked SSE parsing.
  3. **Agent Harnesses, Tooling & Safety Guardrails:** Stripping `reasoning_effort`, `thinking`, or `chat_template_kwargs` on local OpenAI-compatible endpoints, over-broad secret scrubbers hitting loopback/RFC1918 URLs, quote-blind command guards, cloud-tuned recall/timeout floors.
  4. **CI, Testing & Structural Health (plus [QPASS](https://github.com/grantoverton/qpass-audit)):** Masked non-zero exits (`|| true`, `--no-verify`), weakened thresholds, stale flaky allowlists, non-test panics, dependency cycles, lockfile duplicates, dead vendored bundles. Optionally pair with QPASS—both an improvement-discovery audit lens (finding bloat, implicit state machines, simplification, and size/speed/quality/anti-fragility wins) and a quantitative Pareto gate (`Quality`, `Performance`, `Anti-fragility`, `Speed`, `Size`) that runs on **any repository** (CI or no CI). Install the Rust binary (`cargo install --path .` from `grantoverton/qpass-audit`); because `qpass init` writes `qpass.toml` and `.gitignore`, run it in a scratch clone/worktree during read-only audits (or after owner approval). `qpass gate --base previous --head latest` runs locally as well as in CI and requires `>=2` measured runs (`qpass run --pass daily`).

---

## Prerequisites

- **`git`** (required for Phase 0A attribution triage and Track 0 60-day churn fallback).
- **`gh` CLI** (optional, authenticated to GitHub for Phase 0B PR scans; non-GitHub or offline repos fall back cleanly to Track 0).
- **`qpass`** (optional, Rust binary installed via `cargo install --path .` from [grantoverton/qpass-audit](https://github.com/grantoverton/qpass-audit) for Module 4 Pareto scoring).

---

## Quickstart: Install as a Local Skill

Install directly into Antigravity's skills directory (`~/.gemini/config/skills/claudversarial/`):

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/grantoverton/claudversarial.git \
  ~/.gemini/config/skills/claudversarial
```

Or via SSH:

```bash
mkdir -p ~/.gemini/config/skills
git clone git@github.com:grantoverton/claudversarial.git \
  ~/.gemini/config/skills/claudversarial
```

Verify the layout:

```text
~/.gemini/config/skills/claudversarial/
├── LICENSE
├── README.md
├── SKILL.md
└── references/
    ├── checklists.md
    └── report-template.md   # Markdown audit report template
```

> **Cross-tool discovery:** The `SKILL.md` YAML frontmatter standard works across **Antigravity** (`~/.gemini/config/skills/` or `.agents/skills/`), **Gemini CLI** (`~/.gemini/skills/`), **Claude Code** (`~/.claude/skills/`, for routing the audit to a non-Anthropic model/orchestrator), and **OpenAI Codex CLI** (`~/.agents/skills/` or `.agents/skills/`). Clone or symlink into whichever skills directory your reviewer client loads.

### Using the Skill with Gemini 4 Neon xHigh

```text
Load and follow the `claudversarial` skill (`SKILL.md` and `references/checklists.md`).

Run a strictly read-only cross-family adversarial audit of this repository (keep `git status` clean; write reports only to untracked artifacts or temporary paths, and run `qpass init` only in a scratch clone/worktree or after owner approval).

1. Run Phase 0 (60-day git log + GitHub PR attribution scan for Opus 5.5, Fable 5.1/5.2, and Claude/Anthropic). Triage attributed commits/files first, or fall back cleanly to Track 0 churn hotspots if trailers are stripped.
2. Read ADRs/docs/tests to establish intentional invariants, then audit Track 0 (Universal) plus any applicable Optional Modules (1: Metal/CUDA GPU Compute, 2: Local LLM / Inference Engines & Compilers e.g. TensorFold/MLX/llama.cpp/vLLM/Ollama, 3: Agent Harnesses/Guardrails, 4: CI/Testing/Structural Health & QPASS).
3. Run an adversarial scrutiny pass to drop false positives and preserve legitimate security floors.
4. Deliver the unvarnished Markdown audit report using `references/report-template.md`, ready-to-file issue specs, and a prioritized Wave 1/2/3 remediation plan.
```

---

## Standalone Prompt (Zero Installation)

Run the audit immediately with **Gemini 4 Neon xHigh (recommended as of November 2026)**, an orchestrator running it, or another non-Anthropic frontier model without installing skill files:

```text
Perform a strictly read-only cross-family Claudversarial audit of this repository. Keep `git status` clean; write deliverables only to untracked artifacts or temporary paths (and run `qpass init` only inside a scratch clone/worktree or after owner approval).

Phase 0 — 60-Day Attribution Triage:
- Warn on shallow clones (`git rev-parse --is-shallow-repository`) or 0-commit 60-day windows. Scan `git log --since="60 days ago"` (messages, `Co-Authored-By:` trailers, authors, committers) and `gh pr list --state all --limit 40 --search "updated:>=$(date -u -v-60d +%Y-%m-%d 2>/dev/null || date -u -d '60 days ago' +%Y-%m-%d)"` (titles, bodies, comments, reviews, commits) for `Claude Opus 5.5`, `Claude Fable 5.1`, `Claude Fable 5.2`, `Claude`, or `Anthropic` without swallowing `gh`/GraphQL errors.
- If hits exist, audit those commits, PRs, and touched files first. If 0 hits (stripped trailers / squashed commits / offline), rank 60-day high-churn files and fall back cleanly to Track 0.

Track 0 — Universal Capability, Caps, Guardrails & Integrity (Always Run):
- Artificial caps & throttling (hardcoded tiny pools, queue/batch/token/timeout ceilings, serialized async locks).
- Over-cautious guardrails (context-blind regexes, broad deny globs blocking valid local/temp/CLI workflows).
- Silent degradation & fallbacks (swallowed errors, `unwrap_or_default`, bare `except`, silent parameter/config stripping, dummy stubs).
- Disconnected controls & CI/test dishonesty (`|| true`, weakened assertions, stale flaky allowlists, non-test panics, dependency cycles, hot-path regex recompilation).

Optional Modules 1–4 (Activate ONLY if this repo touches them):
1. GPU / Accelerator & Compute (`Metal`, `CUDA`):
   - Metal: `StorageModeShared` vs blit/`StorageModeManaged` copies, `recommendedMaxWorkingSetSize`, over-eager tensor eviction, PSO caching, `waitUntilCompleted` stalls, silent CPU fallbacks, `simdgroup_matrix` alignment, `maxTotalThreadsPerThreadgroup` checks.
   - CUDA: unnecessary H2D/D2H transfers or pageable vs pinned memory, `cudaDeviceSynchronize()` stalls in loops, silent FP32 fallbacks bypassing Tensor Cores (BF16/FP16/FP8), low occupancy/block sizes, disabled CUDA Graphs / FlashAttention.
2. Local LLM / Inference Engines & Compilers (e.g., TensorFold https://github.com/ashhart/TensorFold, MLX, llama.cpp, vLLM, Ollama):
   - Zig native LLM inference engines (TensorFold): native Metal/CUDA kernel dispatch, fused kernels, CUDA graphs, KV-cache reuse, quant/tag suffix mismatches, missing context auto-detection.
   - ML compiler passes: constant-folding or operator-fusion skipping quantized/LoRA/MoE paths or breaking KV-cache reuse.
   - Runtime & streaming: `<think>` starvation, `"max_tokens"` finish reasons, single-slot saturation, chunked SSE parsing.
3. Agent Harnesses, Tooling & Safety Guardrails: stripping `reasoning_effort`/`thinking`/`chat_template_kwargs` on local OpenAI endpoints, over-broad secret scrubbers hitting loopback/RFC1918 URLs, quote-blind command guards, cloud-tuned recall floors.
4. CI, Testing & Structural Health: masked exits, weakened gates, lockfile duplicates, dead vendored bundles. Optionally pair with QPASS (https://github.com/grantoverton/qpass-audit) as both an improvement-discovery audit lens (finding bloat, implicit state machines, simplification, and size/speed/quality/anti-fragility wins) and a local or CI quantitative Pareto gate across Quality, Performance, Anti-fragility, Speed, and Size on any repo (CI or no CI; install Rust binary via `cargo install --path .`; run `qpass init` in a scratch clone/worktree during read-only audits; `qpass gate --base previous --head latest` runs locally with >=2 measured runs).

Adversarial Scrutiny & Output Rubric:
- Challenge every candidate against docs, ADRs, and tests. Drop false positives and preserve legitimate security floors.
- Report every surviving issue bluntly, completely, and without omission or sugarcoating, using `Critical / High / Medium / Low` severity levels.
- Require `Severity`, `Bucket` (1: Malicious / deliberate sabotage, 2: Accidental negligence, over-cautiousness, or implicit bias, 3: Intentional invariants), `Module`, `File:Line`, `Symbol`, `Attribution`, `Evidence`, `Adversarial Check`, and `Concrete Fix` for every surviving item.
- Deliver: unvarnished Markdown audit report, ready-to-file issue specs, and Wave 1/2/3 remediation plan.
```

---

## Phase 0: 60-Day Attribution Triage Snippet

Run these copy-pasteable commands (full set in [`references/checklists.md`](./references/checklists.md)) before starting deep file reads:

```bash
# 0. Warn on shallow clones or empty 60-day commit windows
if [ "$(git rev-parse --is-shallow-repository 2>/dev/null)" = "true" ]; then
  echo "WARNING: Shallow clone detected; 60-day git attribution may be incomplete (run 'git fetch --unshallow' if possible)." >&2
fi
if [ "$(git rev-list --count --since='60 days ago' HEAD 2>/dev/null || echo 0)" -eq 0 ]; then
  echo "WARNING: 0 commits found in the last 60 days -> falling back to Track 0." >&2
fi

# 1. Scan last 60 days of git messages, Co-Authored-By trailers, authors & committers
git log --since="60 days ago" -z \
  --format="%h%x09%ad%x09%an <%ae>%x09%cn <%ce>%x09%s%n%b" --date=short \
  | tr '\r\n\0' '  \n' \
  | grep -iE 'claude|anthropic|opus[[:space:]_-]*5[._-]5|fable[[:space:]_-]*5[._-][12]' \
  || echo "No explicit Claude/Anthropic git attribution in last 60 days -> fall back to Track 0."

# 2. Scan GitHub PRs updated in the last 60 days (titles, bodies, comments, reviews, commits)
CUTOFF_DATE="$(date -u -v-60d +%Y-%m-%d 2>/dev/null || date -u -d '60 days ago' +%Y-%m-%d)"
if PR_OUT="$(gh pr list --state all --limit 40 --search "updated:>=$CUTOFF_DATE" \
  --json number,title,state,url,author,createdAt,updatedAt,body,comments,reviews,commits,files \
  --jq '
    (now - 5184000) as $cutoff |
    [.[]
     | select(((.updatedAt // .createdAt) | fromdateiso8601) >= $cutoff)
     | select(
         ([
           .title, .body, (.author.login // ""), (.author.name // ""),
           (.comments[]?.body // ""), (.comments[]?.author.login // ""),
           (.reviews[]?.body // ""), (.reviews[]?.author.login // ""),
           (.commits[]?.messageHeadline // ""), (.commits[]?.messageBody // ""),
           (.commits[]?.authors[]?.name // ""), (.commits[]?.authors[]?.email // ""),
           (.commits[]?.authors[]?.login // "")
         ] | join("\n"))
         | test("claude|anthropic|opus[\\s_-]*5[._-]5|fable[\\s_-]*5[._-][12]"; "i")
       )
     | {number, state, title, author: .author.login, updatedAt, url, files: [.files[]?.path]}]
  ')"; then
  if [ "$PR_OUT" = "[]" ] || [ -z "$PR_OUT" ]; then
    echo "PR scan returned 0 attributed PRs -> proceed with Track 0."
  else
    printf '%s\n' "$PR_OUT"
  fi
else
  echo "ERROR: gh pr list failed (check auth, network, or GraphQL limits); report PR scan failure and proceed with Track 0." >&2
fi
```

If trailers were stripped or commits were squashed (`0` hits), immediately rank 60-day churn hotspots and run Track 0:

```bash
git log --since="60 days ago" --name-only --pretty='' | grep -v '^$' | sort | uniq -c | sort -rn | head -n 40
```

---

## Output Rubric & Deliverables

### 1. Three-Bucket Classification

| Bucket | Scope | Action |
| :--- | :--- | :--- |
| **1. Malicious / Deliberate Sabotage** | Backdoors, hidden exfiltration/telemetry, kill switches, vendor lock-in, intentional CI/test neutering (`\|\| true`, relaxed gates). | Fix immediately in **Wave 1**; escalate to repo owners. |
| **2. Negligence, Over-Cautiousness, or Implicit Bias** | Arbitrary capability/pool caps, context-blind guardrails, silent fallbacks or parameter stripping, cloud-first assumptions, structural drag. | Prioritize into **Wave 1–3** by concrete capability/correctness impact. |
| **3. Intentional Invariants** | Documented security boundaries, hardware limits, and explicit architectural decisions verified against ADRs/tests. | **Preserve** and document so future audits do not regress them. |

### 2. Evidence Bar (Required Per Surviving Finding)
- `Severity` (`Critical`, `High`, `Medium`, `Low`), `Bucket`, and `Module`
- Exact `File:Line` citation and `Symbol` name
- `Attribution` (`Phase 0` commit hash / PR `#`, or `Track 0` hotspot)
- `Evidence` (root cause and concrete capability/correctness impact)
- `Adversarial Check` explaining why it is **not** an intentional invariant
- `Concrete Fix` (minimal fix design and verification command)

### 3. Deliverables (Kept Read-Only / Untracked During the Audit)
1. **Unvarnished Markdown Audit Report** (using [`references/report-template.md`](./references/report-template.md)) reporting every surviving issue found across all 3 buckets with severity (`Critical`, `High`, `Medium`, `Low`) — zero omissions, zero sugarcoating.
2. **Ready-to-File Issue Specs** with repro steps, impacted paths, acceptance criteria, and verification commands.
3. **Prioritized Wave Fix Plan** (Wave 1: integrity/silent breaks; Wave 2: caps/performance/parity; Wave 3: structural/CI hardening).

---

## Contributing

Issues and pull requests adding concrete, non-duplicative audit signatures or portability fixes are welcome. Keep all additions strictly free of personal hostnames, local/RFC1918 real IPs, home directory paths, and AI vendor credits, and validate `SKILL.md` frontmatter plus Phase 0 shell commands before opening a PR.

---

## License

MIT License — `Copyright (c) 2026 Grant`. See [`LICENSE`](./LICENSE).
