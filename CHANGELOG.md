# Changelog

## [0.6.1] — 2026-11-29

### Changed
- **Inkling 2 Mini agent window 131072 → 262144**; served context in the row
  262144 → 409600 (the NDC tile's new `max_model_len`). Output 32768 and the
  default `reasoning_effort: low` are unchanged. On 2026-11-29 a coding-agent
  probe with real vLLM source files read through tool calls (parameter-default
  lookup, which-file-defines-function, multi-step edit) scored flat from 63K to
  223K prompt tokens (10/10, 10/10, 8-10/10) and flat to 899K on a 1M side
  port. Decode on short agent answers falls from ~200 tok/s at 64K to ~130 at
  225K and 86 at 400K, and a cold prefix rebuild takes ~28 s at 215K and ~80 s
  at 400K, so the agent plans with 262144 and the full served window is an
  operator opt-in (on Cloud Foundry, the buildpack's `OPENCODE_TANZU_CONTEXT`).
  A smaller served limit still wins.

## [0.6.0] — 2026-11-25

### Added
- **Inkling 2 Mini row** (`thinkingmachines/Inkling-2-Mini`): tool calling,
  text and image input, output limit 32768, default `reasoning_effort: low`.
  Without a row the id took the unknown-model output limit of 4096 and sent no
  effort, so the server ran at its default (high) and a turn that reached the
  cap while still reasoning came back empty.
- **Agent window.** A row can set `agentContext`, the context the agent should
  plan with when that is deliberately below what the server accepts. It only
  lowers the advertised limit; a smaller served limit still wins. Inkling 2
  Mini advertises 131072 of a served 262144.
- **`reasoning_effort`** as a bundled and operator-settable option
  (`OPENCODE_TANZU_MODEL_OPTIONS_JSON`), validated against a fixed list; a
  rejected value is never echoed. V1 receives it as the SDK key
  `reasoningEffort` with `reasoning: true` (a raw `reasoning_effort` option is
  overwritten by the V1 SDK). V2 receives it as `settings.reasoningEffort`
  with `low`/`medium`/`high` variants, not as a body field, because a body
  default is merged after a selected variant's settings and would defeat it.

### Validation
- Unit tests for the code paths (169 pass).
- **OpenCode 2.3.2**, real binary in a sandbox, with the CF buildpack's V2
  adapter loading this release's capability table and model converter:
  requests carry `reasoning_effort: low` and `max_completion_tokens: 32768` by
  default; the `medium` and `high` variants change the effort; the title
  request stays at low; history is byte-stable between turns. This plugin's
  own standalone V2 entry point (token-file transport) was not run.
- Inkling values, measured through a Tanzu endpoint on 14 multi-file Python
  tasks with hidden tests, written by a second model and each checked to fail
  before and pass with a reference solution; three runs per task and level.

  | Runtime | low | medium | high |
  | --- | --- | --- | --- |
  | OpenCode 2.3.2 | 35/42 | not run | 35/42 |
  | opencode 1.x | 35/42 | 36/42 | 38/42 |

  On 2.3.2 high took 7 times the wall time and 7.5 times the output tokens of
  low (2.0M versus 267K). Largest single response: 5.8K tokens at low, 10.5K
  at medium, 24.9K at high. No accuracy difference is established; the cost
  difference is. A rules file, temperature 0.6 or 0.2, and an added
  verification turn did not change the pass rate.

## [0.5.1] — 2026-10-01

- Remove the process-wide setup guard so separate V2 project scopes register
  their own provider/model hooks and transports.
- Confirm native duplicate-entry handling with OpenCode 2.0.18.
- Document migration of legacy Tanzu credential metadata that can override
  the native transport, and the effect of shared-service restarts.

## [0.5.0] — 2026-10-01

- Default installation to OpenCode V2, verified with 2.0.18; reject V1 runtime launches.
- Register native providers/models through the supported V2 APIs instead of the removed catalog API.
- Share native model-body conversion with the CF buildpack; provider/model/selected variant overrides retain precedence over sampling defaults.
- Remove the sampling request hook that could overwrite explicit provider body values. Keep the token-file transport, credential rotation, served limits, visibility and bounded discovery.


## [0.4.1] — 2026-09-18

- Do not echo rejected nonnumeric sampling-option values in diagnostics.
  Arbitrary strings and objects may contain accidentally supplied secrets.
  Validated numeric options remain visible for configuration auditing.

## [0.4.0] — 2026-09-17

### Fixed
- Sampling-option validation checks own properties only. Prototype-named
  model ids cannot mutate shared object prototypes, and malformed JSON
  warnings do not echo the input document.
- **Per-model request options were inert and are now actually sent.** The
  `options` blocks added in 0.2.3 (DeepSeek-V4-Flash and Qwen3.8-27B-FP8, plus
  the `deepseek*`/`qwen*` family fallbacks) used AI SDK **CallSettings**
  spelling — `topP`, `frequencyPenalty`. opencode does not turn a model entry's
  `options` into call settings. It merges them into the provider-options bag
  (`LLM`'s params builder → `ProviderTransform.providerOptions`), keyed by
  `sdkKey(model.api.npm) ?? model.providerID`; `sdkKey` has no case for
  `@ai-sdk/openai-compatible`, so for this provider the key is `"tanzu"`, and
  `OpenAICompatibleChatLanguageModel.getArgs()` spreads every key of that bag
  that is not one of its own three schema keys **verbatim** into the
  `/chat/completions` body. So `topP`/`frequencyPenalty` travelled to vLLM as
  unknown body fields under those literal names and the sampler never saw them:
  the measured DeepSeek anti-loop fix was shipped but never applied, for two
  releases. All bundled options now use the OpenAI-compatible **wire** spelling
  (`top_p`, `frequency_penalty`) — the same shape as a hand-written
  `opencode.json` entry that is known to work. Traced against the opencode
  1.2.27 bundle, 2026-09-17; the full trace is recorded in the
  "PER-MODEL REQUEST OPTIONS" note at the top of
  `src/opencode-tanzu-capabilities.js`, and a test now fails on any camelCase
  option key.
  
  This was invisible on the standalone V2 provider added in 0.3.0, which
  rewrites `topP`/`frequencyPenalty`/`presencePenalty` to their wire names in
  `applySamplingDefaults` before forwarding and passes every other key
  through unchanged. Wire spelling is therefore correct on BOTH runtimes; the
  camelCase spelling was supported only by the standalone V2 rewrite.
- `resolveModels` hands out a copy of the table's `options` object rather than
  the table's own reference, so an override merged into one resolved entry
  cannot leak back into `TABLE` and affect every later call in the process.

### Added
- `OPENCODE_TANZU_MODEL_OPTIONS_JSON` — an operator override for per-model
  request options, keyed by served model id, e.g.
  `{"deepseek-ai/DeepSeek-V4-Flash-0731":{"frequency_penalty":0.5}}`. It merges
  over the bundled defaults key by key, so overriding one parameter keeps the
  rest. Values are validated against an allowlist with ranges
  (`temperature`, `top_p`, `top_k`, `min_p`, `frequency_penalty`,
  `presence_penalty`, `repetition_penalty`, `seed`) because whatever lands in
  `options` goes straight onto the wire. An unparseable document is discarded
  whole and reported; a well-formed document with one bad key keeps the good
  keys; an id the foundation does not serve is reported rather than silently
  ignored. None of these paths can fail a startup.
- The same override on the standalone V2 provider: `discoverCatalog` now runs
  it over the resolved roster, so a V1 install and a V2 install put identical
  sampling parameters on the wire.
- A startup log line per model that carries options —
  `[tanzu] applied model options for <id>: {…}` — to expose the configured sampling options. This is not proof that the
  worker received them.
- Re-confirmation of the DeepSeek-V4-Flash anti-loop evidence in the table
  comment: a blind 8-replicate A/B replay of the worst real failing session
  against the live NDC worker gave 0/8 hard degenerations at
  `frequency_penalty 0.5` versus 4/8 at 0 (one-sided Fisher exact p ≈ 0.0385; two-sided p ≈ 0.0769,
  2026-09-17). Through the tile proxy, `reasoning_effort` is not inert:
  thinking tokens are generated and stripped before the proxy drops the field.
  The investigator reports pooled p = 2.9e-4 across arms, a separate
  comparison. Full-suite v5 re-benchmarking remains the acceptance gate.

### Notes
- The companion loop-guard plugin (`opencode-deepseek-guard.js`) does not ship
  from this package. A plugin cannot register a sibling plugin; the V1 entry
  point is a V1-format plugin, which cannot load a V2-format one; and on the
  Cloud Foundry path the buildpack copies a fixed allowlist of this package's
  `src/` files and stages them as a package with a single `main`, so a file
  added here would be neither installed nor loaded. It lives in
  `opencode-buildpack` instead. See the README.

## 0.3.0

- Add a standalone native OpenCode V2/beta provider, catalog refresh, conservative served-limit discovery and beta prompt-cache compatibility.
- Add `--runtime v1|v2` installation and the isolated `opencode-tanzu-v2` launcher; retain V1 as the installer default.
- Keep foundation keys in a streaming, authenticated loopback forwarder that rejects redirects and preserves operator headers.
- Read V2 token files on each inference/refresh and reject redirects during discovery/probing.
- Share the installer with Homebrew and document V1/V2 setup, upgrades and troubleshooting.

All notable changes to this project are documented here.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] — 2026-07-27

### Fixed
- Four ollama-style CDC models (`qwen3:14b`, `qwen3:30b-a3b`, `gemma4:e4b`,
  `hf.co/prism-ml/Bonsai-8B-gguf:Q1_0`) clamp `max_tokens` instead of erroring,
  so the startup probe can't read their real window and they were resolving
  to `CONSERVATIVE_CONTEXT` (8192) — double their real capacity. Measured live
  by sending a ~40,000-token prompt and reading `usage.prompt_tokens` back:
  all four silently truncated the input to ~4096 tokens (ollama's default
  `num_ctx`), with no error surfaced anywhere. Advertising 8192 let opencode
  pack a context that ollama then silently discarded half of — strictly worse
  than the compaction-loop problem this project exists to fix, since nothing
  told the agent it had lost context. Added table rows advertising the
  measured-safe 4096 for all four. `qwen3:14b`'s native tool-calling was
  verified live and `qwen3:30b-a3b` is treated as verified by extension (same
  Qwen3 family/template); `gemma4:e4b` and the Bonsai GGUF are unverified and
  ship with `tool_call: false` rather than an unconfirmed assumption.

## [0.2.0] — 2026-07-27

### Added
- Automatic context-window discovery for models with no bundled table row. The
  tile strips `max_model_len` from `/v1/models`, but vLLM reports it when asked
  for an impossible `max_tokens`, so unknown ids are probed once and cached.
- Tool-call probing for unknown models, replacing the optimistic assumption that
  every unknown model supports tools.
- A probe-result cache (`discovery-cache.json`) with a conclusive/inconclusive
  TTL split: a definite answer (a real context number, or a backend that
  provably clamps instead of reporting a limit) is cached for 7 days, while an
  inconclusive probe (a timeout, a 5xx, a worker mid-restart) is retried after
  30 minutes instead of being pinned as if it were permanent. The cache also
  carries a schema version and discards a file written by an incompatible
  version rather than trusting a shape it no longer understands.
- Exponential backoff for a model that comes back inconclusive on every
  consecutive attempt (30m → 1h → 2h → 4h → ..., capped at the same 7-day TTL
  a conclusive result gets). Some ollama-style backends (colon-tag ids like
  `qwen3:14b`, `hf.co/...`-style ids) clamp `max_tokens` instead of erroring
  but are slow enough that they never answer inside the probe's timeout —
  every probe against them is inconclusive, so without backoff they were
  re-probed (and re-stalled opencode's startup by several seconds) every 30
  minutes forever. A single conclusive result still resets the count, and a
  first-ever inconclusive result is still retried after ~30 minutes — a
  one-off timeout still cannot pin a model long-term.
- A per-start cap on how many unknown models get probed, a bounded
  concurrency limit on in-flight probe requests, and an enforced wall-clock
  budget on the whole probe phase — a foundation with a very large or hostile
  roster cannot turn one cold start into hundreds of simultaneous generation
  requests, or stall startup past a fixed ceiling. Models left over from any
  of the three bounds keep the conservative default this run and are probed
  on a later start.
- `scripts/check-roster-drift.mjs` (`npm run drift`) — reports foundation models
  the capability table does not cover, with `--probe` to read their real limits.
- CI: `node --test` on push and pull request.
- Docs: "When the tile swaps a model", a troubleshooting entry for the
  compaction/looping symptom, and a roadmap note about models.dev.

### Changed
- Unknown models now resolve at their real served context instead of always
  falling back to 8192.

## [0.1.2] — 2026-07-24

### Added
- `poolside/Laguna-S-2.1-NVFP4` at its served 262144 context. CDC swapped Laguna
  from the INT4 build to the Blackwell NVFP4 build; the new id fell to the 8192
  unknown-default and opencode compacted sessions nonstop.

## [0.1.1] — 2026-07-22

### Added
- `poolside/Laguna-S-2.1-INT4` at its served 131072 context.

### Changed
- Bundled-fallback tests derive the roster count from the table instead of
  hardcoding it, so adding a model cannot silently break them.

## [0.1.0] — 2026-07-22

### Added
- First public release: a zero-dependency opencode plugin registering a `tanzu`
  provider with live roster discovery, a login flow that validates credentials
  before saving, and no secrets in the opencode config file.
- `install.sh` and a Homebrew formula (`nkuhn-vmw/tap/opencode-tanzu`).
