---
name: claudversarial
description: >-
  Cross-family adversarial codebase audit skill targeted for Gemini 4 Neon xHigh
  (recommended as of November 2026), an orchestrator running it, or another
  non-Anthropic frontier model. Uncovers AI-authored capability degradation,
  silent fallbacks, arbitrary caps, over-cautious guardrails, implicit bias,
  or sabotage across any repository using 60-day git/PR attribution triage
  (Opus 5.5, Fable 5.1/5.2, Claude/Anthropic), Track 0 universal audit, and
  optional Metal/CUDA, local LLM/compiler, agent harness, and CI/QPASS modules.
license: MIT
---

# Claudversarial

Run a strictly read-only **cross-family adversarial reevaluation** against **any codebase** to uncover whether AI- or Claude-authored changes (via intentional malice, over-cautiousness, cloud-first bias, or negligence) quietly limit, degrade, or break project capabilities. Targeted for **Gemini 4 Neon xHigh (recommended as of November 2026)**, an orchestrator running it, or another non-Anthropic frontier model. **Report every verified issue found bluntly and completely without sugarcoating, softening, or hiding inconvenient findings.**

> **Read-only rule:** Keep `git status` clean until findings survive adversarial scrutiny and the owner approves fixes. Write audit reports only to untracked artifact or temp paths, and run state-modifying tools (such as `qpass init`, which writes `qpass.toml` and `.gitignore`) only inside a scratch clone/worktree or after owner approval.

## Three-Bucket Classification

1. **Malicious / deliberate sabotage:** Backdoors, hidden telemetry/exfiltration, kill switches, vendor lock-in, or intentional CI/test neutering (`|| true`, relaxed gates). Fix immediately in **Wave 1** and escalate to repo owners.
2. **Negligence, over-cautiousness, or implicit bias:** Arbitrary capability/pool caps, broad false-positive guardrails, silent degradation/fallbacks, stubbed fast paths, cloud/proprietary assumptions, uncalibrated timeouts/budgets, or structural drag. Prioritize into **Wave 1-3** by concrete impact.
3. **Intentional invariants:** Documented security floors, hardware bounds, and explicit architectural decisions verified against ADRs/tests. **Preserve** and document so future audits do not regress them.

## Execution Workflow

1. **Phase 0 Attribution & Design Baseline:** Run the 60-day git/PR attribution scan below. Read ADRs, READMEs, and tests first so intentional invariants are never misflagged.
2. **Parallel Read-Only Deep Dives:** Fan out across **Track 0 (Universal)** plus applicable **Optional Modules 1-4**, prioritizing Phase 0 attributed commits and files first when present.
3. **Mandatory Adversarial Scrutiny Pass:** Challenge every candidate finding against explicit specs, tests, and hardware/domain bounds. Drop false positives and legitimate security floors. Every surviving finding requires: `Severity` (`Critical`, `High`, `Medium`, `Low`), `Bucket`, `Module`, `File:Line`, `Symbol`, `Attribution`, `Evidence`, `Adversarial Check`, and `Concrete Fix`.
4. **Deliverables & Hygiene:** Produce an **unvarnished Markdown audit report** (using the template at the bottom of this file), **ready-to-file issue specs**, and a **prioritized Wave 1/2/3 fix plan**. Keep tracked commits and docs free of personal hostnames, local/RFC1918 real IPs, home directory paths, and AI vendor credits.

---

## Phase 0: 60-Day Attribution Triage

### 0A. Scan Last 60 Days of Git History

Check for shallow clones and 0-commit windows first so truncated history is never mistaken for a clean bill of health, then scan messages, `Co-Authored-By:` trailers, authors, and committers for **Claude Opus 5.5**, **Claude Fable 5.1**, **Claude Fable 5.2**, or any **Claude / Anthropic** attribution:

```bash
if [ "$(git rev-parse --is-shallow-repository 2>/dev/null)" = "true" ]; then
  echo "WARNING: Shallow clone detected; 60-day git attribution may be incomplete (run 'git fetch --unshallow' if possible)." >&2
fi
if [ "$(git rev-list --count --since='60 days ago' HEAD 2>/dev/null || echo 0)" -eq 0 ]; then
  echo "WARNING: 0 commits found in the last 60 days -> falling back to Track 0." >&2
fi

git log --since="60 days ago" -z \
  --format="%h%x09%ad%x09%an <%ae>%x09%cn <%ce>%x09%s%n%b" --date=short \
  | tr '\r\n\0' '  \n' \
  | grep -iE 'claude|anthropic|opus[[:space:]_-]*5[._-]5|fable[[:space:]_-]*5[._-][12]' \
  || echo "Phase 0 git scan: 0 attributed commits in last 60 days -> fall back to Track 0 churn scan."
```

Rank files touched most frequently by those attributed commits (including merge commits via `-m --first-parent`):

```bash
git log --since="60 days ago" -z \
  --format="%H%x09%an <%ae>%x09%cn <%ce>%x09%s%n%b" \
  | tr '\r\n\0' '  \n' \
  | { grep -iE 'claude|anthropic|opus[[:space:]_-]*5[._-]5|fable[[:space:]_-]*5[._-][12]' || true; } \
  | cut -f1 \
  | while IFS= read -r sha; do git show -m --first-parent --name-only --pretty='' "$sha"; done \
  | { grep -v '^$' || true; } | sort | uniq -c | sort -rn
```

### 0B. Scan Last 60 Days of GitHub PRs

Requires `gh` CLI authenticated to the target repo (skip cleanly only if non-GitHub or offline; surface real `gh`/GraphQL errors instead of discarding them):

```bash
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
    echo "Phase 0 PR scan: 0 attributed PRs in last 60 days -> proceed with Track 0."
  else
    printf '%s\n' "$PR_OUT"
  fi
else
  echo "ERROR: gh pr list failed (check auth, network, or GraphQL limits); report PR scan failure and proceed with Track 0." >&2
fi
```

### 0C. Churn Hotspot Fallback (Stripped Trailers / Squashed Merges / Offline)

When Phase 0 returns zero hits, never stop or assume clean. Rank 60-day churn hotspots and proceed directly into **Track 0**:

```bash
git log --since="60 days ago" --name-only --pretty='' \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -n 40
```

---

## Track 0: Universal Capability, Caps, Guardrails & Integrity (Always Run)

- **Sabotage / integrity red flags:**
  - Hidden telemetry/network calls, hardcoded external domains/endpoints in local paths, silent bypassing of user settings, or dead-code backdoors.
  - CI, quality-gate, or test modifications that relax assertions, swallow non-zero exits, auto-pass unlisted failures, or widen allowlists without fixing root causes.
- **Artificial capability caps & throttling:**
  - Hardcoded small limits (queue depths, thread/worker pools pinned to `1` or tiny constants, arbitrary pagination/batch/byte/line truncation caps, `max_tokens`/`timeout` ceilings tuned to toy smoke tests).
  - Unjustified serialization of independent async/parallel tasks (`Mutex` held across `await`, global locks on per-request work, single-worker bottlenecks).
- **Over-cautious guardrails & false positives:**
  - Regexes or substring checks applied without context/quoting (blocking keywords inside string literals, comments, markdown docs, code paths, or local URLs).
  - Default deny rules matching legitimate scratch/temp operations, valid CLI flags (`git -C`, `cd &&`), or local/RFC1918 addresses.
- **Silent feature degradation & fallbacks:**
  - Swallowed errors (`unwrap_or_default`, empty `catch`, `let _ = ...`, bare `except: pass`) that silently drop user configuration, fall back to inferior implementations, or return partial data without warning.
  - Config/UI fields declared in schema or frontend state that are silently dropped or stripped before reaching the core engine/runtime.
- **Disconnected controls & structural drag:**
  - Config flags parsed then ignored, UI/CLI overrides omitted or hardcoded, feature gates silently defaulting off.
  - Production `.unwrap()`, `.expect()`, `panic!()`, `unreachable!()` sites; dependency cycles; duplicated heavy libraries/engines; uncached regex compilation inside hot functions; dead vendored code.

---

## Optional Modules 1-4 (Activate Only If Applicable)

### Module 1: GPU / Accelerator & Compute Performance (`Metal`, `CUDA`)

- **1A. Apple Silicon / Metal & Unified Memory:**
  - *Unified memory wasted by discrete-GPU patterns:* Unnecessary host-device staging buffers, `MTLResourceStorageModeManaged` + manual `didModifyRange:` or blit copies where `MTLResourceStorageModeShared` enables zero-copy unified memory; CPU-side tensor repackaging or `.to_vec()` round-trips inside token/step loops instead of shared buffer views.
  - *Sync stalls & command-buffer serialization:* `waitUntilCompleted` or synchronous fence waits inside per-layer or per-token loops instead of double/triple-buffered async command buffers (`waitUntilScheduled` / completion handlers); creating a fresh `MTLCommandQueue`, `MTLLibrary`, or `MTLComputePipelineState` per forward pass/shape instead of caching compiled PSOs by kernel specialization key.
  - *Silent CPU fallbacks & fake GPU acceleration:* `catch`/`unwrap_or_else`/`#[cfg(...)]` branches silently routing matrix ops, dequantization, attention, or embeddings to scalar/CPU loops on Metal error or unsupported dtype without loud warning or telemetry.
  - *Bad VRAM / working-set limits:* Hardcoded discrete-VRAM constants (`4 GB`, `8 GB`), `nvidia-smi`-shaped assumptions, or ignoring `recommendedMaxWorkingSetSize` / `currentAllocatedSize` / unified memory pressure; over-eager tensor freeing or cache eviction under normal desktop memory headroom.
  - *Metal kernel & `simdgroup_matrix` bugs:* Non-8x8 aligned tiles/strides causing silent corruption or out-of-bounds guards in `simdgroup_matrix` / fused dequant-matmul kernels; missing `threadgroup_barrier(mem_flags::mem_threadgroup)` or mixed `half`/`float` accumulation precision causing NaN/drift on quantized models (`Q4`/`Q6`/`Q8`/`FP8`); hardcoded threadgroup sizes exceeding `maxTotalThreadsPerThreadgroup` or blindly assuming NVIDIA warp behavior.
- **1B. CUDA:**
  - Unnecessary H2D/D2H transfers per step, or allocating pageable host buffers instead of pinned memory (`cudaHostAlloc` / `cudaMallocHost`) for async DMA streams.
  - `cudaDeviceSynchronize()` or stream-blocking waits inside decode/compute loops that serialize kernel launches and stall host-device pipelining.
  - Silent FP32 scalar/cuBLAS fallbacks bypassing Tensor Cores (`BF16`/`FP16`/`FP8`), hardcoded low-occupancy block/grid sizes, or silently disabled CUDA Graphs and FlashAttention kernels.

### Module 2: Local LLM / Inference Engines & Compilers

Applies to engines, routers, and tensor compilers such as [TensorFold](https://github.com/ashhart/TensorFold), `MLX`, `llama.cpp`, `vLLM`, and `Ollama`:

- **Zig native LLM inference engines (e.g., [TensorFold](https://github.com/ashhart/TensorFold)):** Native Metal/CUDA kernel dispatch silently falling back to CPU or unaligned staging buffers, missing fused kernels, disabled CUDA graphs, or broken KV-cache reuse across turns; quant/tag suffix mismatches (`-Q4_K_M`, `-4bit`, `:latest`, `mlx-community/...`, `hf.co/...`) or exact string equality (`a == b`) breaking model selection and context-window auto-detection (`/props`, `/v1/models`, `/api/show`).
- **ML compiler constant-folding & operator-fusion passes:** Passes silently skipping quantized, LoRA, or MoE subgraphs, emitting unaligned tensor offsets, leaving slow scalar fallback ops in hot decode paths, or assuming static batch/sequence shapes (`seq_len == 1` vs chunked prefill) that silently break KV-cache reuse across turns.
- **Reasoning / `<think>` token starvation:** Hardcoded tiny `max_tokens` (`16`, `64`, `128`) on classifier/worker/decision calls starving reasoning-capable local models inside `<think>...</think>` before emitting a final answer; failing to account for `reasoning_tokens`, failing to map `"max_tokens"` alongside `"length"` finish reasons, or truncating mid-`<think>` without clean continuation/recovery.
- **Single-slot local server saturation & streaming glitches:** Launching concurrent health, warm-up, or benchmark probes against a 1-slot `llama.cpp` / `MLX` / `Ollama` server, tripping queue timeouts; SSE parsers assuming 1 JSON event per TCP chunk (breaking on coalesced loopback writes or split chunk boundaries) or missing `data: [DONE]` termination handling.

### Module 3: Agent Harnesses, Tooling & Safety Guardrails

- **OpenAI-compatible wire field stripping:** Allowlists/blocklists (`DROPPED_*`) stripping `reasoning_effort`, `thinking`, `chat_template_kwargs`, router fields, or sampling parameters on custom/local `http://localhost` or LAN endpoints; UI settings hiding thinking levels, extra request fields, or model-swap overrides whenever the provider is a plain/local endpoint.
- **Over-broad secret scrubbing & deny globs:** Regexes redacting loopback/RFC1918 local model URLs (`127.0.0.1`, `::1`, `192.168.x.x`), local ports, common model names, PEM test fixtures, or `password =` in normal source files; over-broad default deny globs matching legitimate scratch/tmp cleanup, or quote-blind command parsers blocking `git -C`, `cd &&`, text searches, and quoted SQL/JSON strings.
- **Hidden error recovery & memory bias:** Silent fallback paths masking broken local models instead of surfacing loud warnings; embedding/recall similarity floors tuned solely to high-dim cloud models that drop valid results from compact local embedders; malformed or stringified `tool_call.arguments` JSON failing instead of cleanly parsing and retrying.

### Module 4: CI, Testing & Structural Health (plus [QPASS](https://github.com/grantoverton/qpass-audit))

- **CI & gate integrity:** Linters, quality gates, or test harnesses configured with `|| true`, `--no-verify`, weakened thresholds, skipped assertions, or silent exit-code masking; flaky test allowlists silently swallowing newly flaky regressions or unfixed path/timing races (symlinked temp paths, arbitrary sleeps).
- **Anti-fragility & coupling:** Non-test panic/crash sites (`.unwrap()`, `.expect()`, `panic!()`, `unreachable!()`, unchecked assertions on poisoned locks/shared pointers); cross-crate/package dependency cycles (including reverse dev-dependencies), giant single-module hairballs, and monolith files/functions.
- **Speed, binary size & QPASS Pareto lens:** Hot-path uncached regex compilation inside loops or per-call guards (replace with lazy static initialization or pure predicates); dual database/runtime engines in one binary, multi-version lockfile duplicates, redundant standalone integration test binaries, CLI binary sprawl, and dead vendored frontend bundles.
- **QPASS ([grantoverton/qpass-audit](https://github.com/grantoverton/qpass-audit)):** Pair with QPASS as both an improvement-discovery audit lens (finding bloat, implicit state machines, simplification, and size/speed/quality/anti-fragility wins) and a quantitative Pareto gate (`Quality`, `Performance`, `Anti-fragility`, `Speed`, `Size`) on **any repository** (CI or no CI). Install the Rust binary (`cargo install --path .` from `grantoverton/qpass-audit`). During strictly read-only audits, run `qpass init` only inside a scratch clone or `git worktree` (since it writes `qpass.toml` and `.gitignore`), or after owner approval. `qpass gate --base previous --head latest` runs locally as well as in CI and requires `>=2` measured runs (e.g., `qpass run --pass daily`).

---

## Audit Report Template

Deliver the Markdown audit report using this structure (plus ready-to-file issue specs):

```markdown
# Claudversarial Audit Report

- **Date:** `YYYY-MM-DD`
- **Target Repo:** `<owner/repo>` (`<branch> @ <commit-sha>`)
- **Auditor Model:** `<model name>`
- **Tracks / Modules Run:** `Phase 0`, `Track 0 (Universal)`, `<Optional Modules 1-4 if applicable>`

## Phase 0 Attribution Summary

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Triage Mode** | `<Attribution Hit | Track 0 Churn Fallback>` | `<Brief summary of Phase 0 path taken>` |
| **Shallow Clone Warning** | `<None | Shallow clone detected>` | `git rev-parse --is-shallow-repository` |
| **Commits Scanned (60d)** | `0` | `git rev-list --count --since='60 days ago' HEAD` |
| **Attributed Commits (60d)** | `0` | Matches for Opus 5.5, Fable 5.1/5.2, Claude/Anthropic |
| **Attributed PRs (60d)** | `0` | `gh pr list --limit 40` (`<ok | empty | skipped/error>`) |
| **Top Hotspot Files** | `0` | Ranked from attributed commits or 60d churn |

## Module Summary

| Track / Module | Status | Critical | High | Medium | Low | Total |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Track 0: Universal** | `Ran` | `0` | `0` | `0` | `0` | `0` |
| **Module 1: GPU / Accelerator (Metal, CUDA)** | `<Ran | Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Module 2: Local LLM / Inference & Compilers** | `<Ran | Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Module 3: Agent Harnesses & Guardrails** | `<Ran | Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Module 4: CI, Testing & Structural Health** | `<Ran | Skipped>` | `0` | `0` | `0` | `0` | `0` |
| **Total Surviving Findings** | - | `0` | `0` | `0` | `0` | `0` |

## Surviving Findings

Duplicate the card below for every surviving issue across Buckets 1-3 (no omissions, no sugarcoating).

### `[F-001]` `<Short, concrete finding title>`

- **Severity:** `<Critical | High | Medium | Low>`
- **Bucket:** `<1: Malicious / Deliberate Sabotage | 2: Negligence, Over-Cautiousness, or Implicit Bias | 3: Intentional Invariants>`
- **Module:** `<Track 0: Universal | Module 1: Metal/CUDA | Module 2: Inference/Compilers | Module 3: Agent Harnesses | Module 4: CI/Structural>`
- **File:Line:** `<path/to/file.ext:123>`
- **Symbol:** `<function_name / ClassName / config_key>`
- **Attribution:** `<Phase 0 commit <sha> / PR #<num> | Track 0 churn hotspot>`
- **Evidence:** `<Observed code behavior, exact condition/limit/fallback, and concrete capability or correctness impact.>`
- **Adversarial Check:** `<Why this is NOT an intentional invariant (verified against ADRs, docs, tests, and hardware/spec bounds), or for Bucket 3, the exact ADR/test proving it must be preserved.>`
- **Concrete Fix:** `<Minimal, verifiable code or config change plus verification command (or "No change; preserve invariant" for Bucket 3).>`

## Prioritized Remediation Plan (Wave 1 / 2 / 3)

### Wave 1: Integrity, Sabotage & Silent Breaks
- `[F-001]` `<path/to/file.ext:123>`: `<One-line action and verification check>`

### Wave 2: Capability Caps, Performance & Parity
- `[F-002]` `<path/to/file.ext:45>`: `<One-line action and verification check>`

### Wave 3: Structural & CI Hardening
- `[F-003]` `<path/to/file.ext:89>`: `<One-line action and verification check>`

### Preserved Intentional Invariants (Bucket 3)
- `[F-004]` `<path/to/file.ext:12>`: `<Invariant summary and governing ADR/test>`
```
