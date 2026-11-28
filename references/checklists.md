# Claudversarial — Audit Checklists

Companion checklists for **`claudversarial`**, targeted for **Gemini 4 Neon xHigh (recommended as of November 2026)**, an orchestrator running it, or another non-Anthropic frontier model. Always run **Phase 0** and **Track 0 (Universal)** on any repository. Activate **Optional Modules 1–4** only where the target codebase uses those domains. Challenge every candidate against docs, ADRs, tests, and baselines—then **report every surviving issue found without omission or sugarcoating**.

---

## Phase 0: 60-Day Claude / Anthropic Attribution Triage (Run First)

Scan recent commits and pull requests for explicit attribution to **Claude Opus 5.5**, **Claude Fable 5.1**, **Claude Fable 5.2**, or any **Claude / Anthropic** model. If found, audit those commits and files first; if none appear (for example, stripped trailers or squashed merges), fall back cleanly to the 60-day churn scan and **Track 0 (Universal)**.

### 0A. Scan Last 60 Days of Git History (Messages, `Co-Authored-By:`, Authors & Committers)

Check for shallow clones and 0-commit windows first so truncated history is never mistaken for a clean bill of health:

```bash
# Warn if shallow clone or empty 60-day window
if [ "$(git rev-parse --is-shallow-repository 2>/dev/null)" = "true" ]; then
  echo "WARNING: Shallow clone detected; 60-day git attribution may be incomplete (run 'git fetch --unshallow' if possible)." >&2
fi
if [ "$(git rev-list --count --since='60 days ago' HEAD 2>/dev/null || echo 0)" -eq 0 ]; then
  echo "WARNING: 0 commits found in the last 60 days -> falling back to Track 0." >&2
fi

# Match commit messages, Co-Authored-By trailers, author names/emails, and committer names/emails
git log --since="60 days ago" -z \
  --format="%h%x09%ad%x09%an <%ae>%x09%cn <%ce>%x09%s%n%b" --date=short \
  | tr '\r\n\0' '  \n' \
  | grep -iE 'claude|anthropic|opus[[:space:]_-]*5[._-]5|fable[[:space:]_-]*5[._-][12]' \
  || echo "Phase 0 git scan: 0 attributed commits in last 60 days -> fall back to Track 0 churn scan."
```

Rank files touched most frequently by those attributed commits (including merge commits via `-m --first-parent`):

```bash
# List and rank files modified by attributed commits from the last 60 days
git log --since="60 days ago" -z \
  --format="%H%x09%an <%ae>%x09%cn <%ce>%x09%s%n%b" \
  | tr '\r\n\0' '  \n' \
  | { grep -iE 'claude|anthropic|opus[[:space:]_-]*5[._-]5|fable[[:space:]_-]*5[._-][12]' || true; } \
  | cut -f1 \
  | while IFS= read -r sha; do git show -m --first-parent --name-only --pretty='' "$sha"; done \
  | { grep -v '^$' || true; } | sort | uniq -c | sort -rn
```

### 0B. Scan Last 60 Days of GitHub PRs (Titles, Bodies, Comments, Reviews & Commits)

Requires `gh` CLI authenticated to the target repo (skip cleanly only if non-GitHub or offline; surface real `gh`/GraphQL errors instead of silently discarding them):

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

### 0C. Clean Fallback When Attribution Trailers Are Stripped (Track 0 Churn Hotspots)

When Phase 0 returns zero hits—because teams squash commits, strip `Co-Authored-By:` trailers, or mirror code without PR history—identify the highest-churn files from the last 60 days and proceed directly into **Track 0**:

```bash
git log --since="60 days ago" --name-only --pretty='' \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -n 40
```

---

## Track 0: Universal Capability, Caps, Guardrails & Integrity (Always Run on Any Repo)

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
- **Structural & maintenance drag:**
  - Production `.unwrap()`, `.expect()`, `panic!()`, `unreachable!()` sites; dependency cycles; duplicated heavy libraries/engines; uncached regex compilation inside hot functions; dead vendored code.

---

## Optional Module 1: GPU / Accelerator & Compute Performance (`Metal`, `CUDA`)

Activate for repositories targeting GPU compute, ML kernels, or graphics/inference backends:

### 1A. Apple Silicon / Metal & Unified Memory
- **Unified memory wasted by discrete-GPU patterns:**
  - Unnecessary host<->device staging buffers, `MTLResourceStorageModeManaged` + manual `didModifyRange:` / blit copies where `MTLResourceStorageModeShared` enables zero-copy unified memory on Apple Silicon.
  - CPU-side tensor repackaging or `.to_vec()` round-trips inside token/step loops instead of shared buffer views.
- **Sync stalls & command-buffer serialization:**
  - `waitUntilCompleted` or synchronous fence waits inside per-layer or per-token loops instead of double/triple-buffered async command buffers (`waitUntilScheduled` / completion handlers).
  - Creating a fresh `MTLCommandQueue`, `MTLLibrary`, or `MTLComputePipelineState` per forward pass/shape instead of caching compiled PSOs by kernel specialization key.
- **Silent CPU fallbacks & fake GPU acceleration:**
  - `catch`/`unwrap_or_else`/`#[cfg(...)]` branches that silently route matrix ops, dequantization, attention, or embeddings to scalar/CPU loops on Metal error or unsupported dtype without loud warning or telemetry.
- **Bad VRAM / working-set limits:**
  - Hardcoded discrete-VRAM constants (`4 GB`, `8 GB`), `nvidia-smi`-shaped assumptions, or ignoring `recommendedMaxWorkingSetSize` / `currentAllocatedSize` / unified memory pressure on Apple Silicon.
  - Over-eager tensor freeing or cache eviction under normal desktop memory headroom.
- **Metal kernel & `simdgroup_matrix` bugs:**
  - Non-8x8 aligned tiles/strides causing silent corruption or out-of-bounds guards in `simdgroup_matrix` / fused dequant-matmul kernels.
  - Missing `threadgroup_barrier(mem_flags::mem_threadgroup)` or mixed `half`/`float` accumulation precision causing NaN/drift on quantized models (`Q4`/`Q6`/`Q8`/`FP8`).
  - Hardcoded threadgroup sizes exceeding `maxTotalThreadsPerThreadgroup` or assuming NVIDIA warp behavior blindly.

### 1B. CUDA
- **Transfer & memory-pinning bottlenecks:** Unnecessary host-to-device (H2D) / device-to-host (D2H) copies per step, or allocating pageable host buffers instead of pinned memory (`cudaHostAlloc` / `cudaMallocHost`) for async DMA streams.
- **Loop synchronization stalls:** `cudaDeviceSynchronize()` or stream-blocking waits inside decode/compute loops that serialize kernel launches and stall host-device pipelining.
- **Silent FP32 fallbacks & disabled fast paths:** Precision or fallback branches silently running FP32 scalar/cuBLAS paths instead of Tensor Cores (`BF16`/`FP16`/`FP8`), hardcoded low-occupancy block/grid sizes, or silently disabled CUDA Graphs and FlashAttention kernels.

---

## Optional Module 2: Local LLM / Inference Engines & Compilers (e.g., [TensorFold](https://github.com/ashhart/TensorFold), `MLX`, `llama.cpp`, `vLLM`, `Ollama`)

Activate for repositories implementing or integrating local LLM inference engines, model routers, or tensor graph compilers:

- **Zig native LLM inference engines (e.g., [TensorFold](https://github.com/ashhart/TensorFold)):**
  - Native Metal/CUDA kernel dispatch silently falling back to CPU or unaligned staging buffers, missing fused kernels, disabled CUDA graphs, or broken KV-cache reuse across turns.
  - Quant tag / suffix mismatches (`-Q4_K_M`, `-4bit`, `:latest`, `mlx-community/...`, `hf.co/...`) or exact string equality (`a == b`) breaking model selection and context-window auto-detection (`/props`, `/v1/models`, `/api/show`).
- **ML compiler constant-folding & operator-fusion passes:**
  - Constant-folding or operator-fusion passes silently skipping quantized, LoRA, or MoE subgraphs, emitting unaligned tensor offsets, or leaving slow scalar fallback ops in hot decode paths.
  - Graph rewrite passes assuming static batch/sequence shapes (`seq_len == 1` vs chunked prefill) that silently break KV-cache reuse across turns.
- **Reasoning / `<think>` token starvation:**
  - Hardcoded tiny `max_tokens` (`16`, `64`, `128`) on classifier/worker/decision calls that starve reasoning-capable local models inside `<think>...</think>` before emitting a final answer.
  - Failing to account for `reasoning_tokens`, failing to map `"max_tokens"` alongside `"length"` finish reasons, or truncating mid-`<think>` without clean continuation/recovery.
- **Single-slot local server saturation & streaming glitches:**
  - Launching concurrent health, warm-up, or benchmark probes against a 1-slot `llama.cpp` / `MLX` / `Ollama` server, tripping queue timeouts.
  - SSE parsers assuming 1 JSON event per TCP chunk (breaking on coalesced loopback writes or split chunk boundaries) or missing `data: [DONE]` termination handling.

---

## Optional Module 3: Agent Harnesses, Tooling & Safety Guardrails

Activate only for AI agent harnesses, tool runners, or LLM API proxies:

- **OpenAI-compatible wire field stripping:**
  - Allowlists/blocklists (`DROPPED_*`) stripping `reasoning_effort`, `thinking`, `chat_template_kwargs`, router fields, or sampling parameters on custom/local `http://localhost` or LAN endpoints.
  - UI settings hiding controls (thinking levels, extra request fields, model-swap overrides) whenever the configured provider is a plain/local endpoint.
- **Over-broad secret scrubbing & deny globs:**
  - Regexes redacting loopback/RFC1918 local model URLs (`127.0.0.1`, `::1`, `192.168.x.x`), local ports, common model names, PEM test fixtures, or `password =` in normal source files.
  - Over-broad default deny globs matching legitimate scratch/tmp cleanup, or quote-blind command parsers blocking `git -C`, `cd &&`, text searches, and quoted SQL/JSON strings.
- **Hidden error recovery & memory bias:**
  - Silent fallback paths masking broken local models instead of surfacing loud warnings.
  - Embedding/recall similarity floors tuned solely to high-dim cloud models that drop valid results from compact local embedders.
  - Malformed or stringified `tool_call.arguments` JSON failing instead of cleanly parsing and retrying.

---

## Optional Module 4: CI, Testing & Structural Health (plus [QPASS](https://github.com/grantoverton/qpass-audit))

Activate for deeper build, test-suite, quality-gate, and repository architecture inspection:

- **CI & gate integrity:**
  - Linters, quality gates, or test harnesses configured with `|| true`, `--no-verify`, weakened thresholds, skipped assertions, or silent exit-code masking.
  - Flaky test allowlists silently swallowing newly flaky regressions or unfixed path/timing races (symlinked temp paths, arbitrary sleeps in harnesses).
- **Anti-fragility:**
  - Non-test panic/crash sites (`.unwrap()`, `.expect()`, `panic!()`, `unreachable!()`, unchecked assertions on poisoned locks or shared pointers).
- **Architecture & coupling:**
  - Cross-crate/package dependency cycles (including reverse dev-dependencies), giant single-module hairballs, and multi-thousand-line monolith files/functions.
- **Speed, binary size & QPASS Pareto lens:**
  - Hot-path uncached regex compilation inside loops or per-call guards (replace with lazy static initialization or pure predicates).
  - Dual database/runtime engines in the same binary, multi-version dependency duplicates in lockfiles, redundant standalone integration test binaries, CLI binary sprawl, and dead vendored frontend bundles.
  - **QPASS (`grantoverton/qpass-audit`):** Use QPASS both as an improvement-discovery audit lens (finding bloat, implicit state machines, simplification, and size/speed/quality/anti-fragility wins) and as a quantitative Pareto gate across `Quality`, `Performance`, `Anti-fragility`, `Speed`, and `Size` on **any repository** (whether CI exists or not). Requires installing the Rust binary (`cargo install --path .` from `grantoverton/qpass-audit`). Because `qpass init` writes `qpass.toml` and updates `.gitignore`, run it inside a scratch clone or `git worktree` during strictly read-only audits (or after owner approval). `qpass gate --base previous --head latest` runs locally as well as in CI and requires `>=2` measured runs (e.g., `qpass run --pass daily`).
