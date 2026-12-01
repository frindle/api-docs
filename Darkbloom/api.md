# Darkbloom + BloomGauge Beta

Private operational reference (LAN endpoints, local paths, and our own usage). Verified 2026-10-06 on the Mac Studio (Apple M4 Max, 64 GB, 40 GPU cores, macOS 27), `darkbloom 0.9.17`, from live read-only `darkbloom status` / `models list --all` / `models catalog`, the local collector API, `provider.toml`, machine-config `docs/bloom-idle-switch.md` + `docs/darkbloom-keepwarm.md` (commit 048ee71), and the 2026-10 dispatch log. **Never write the local API key or machine ID into notes.**

Darkbloom is a provider network: the Swift-native `darkbloom` CLI turns the Mac into an MLX inference provider that connects to the coordinator (`wss://api.darkbloom.dev/ws/provider`, App Attest authorization) and serves **public network requests** for earnings. We also use the same running provider as the **local inference backend** for the dispatch queue (since 2026-10-01; Ollama/llama-server are being retired). BloomGauge Beta is a separate macOS app (collector + dashboard) that watches the provider, its earnings and demand, and can switch/pin models ("optimizer").

## Surfaces

| Surface | Address | Auth | Used by |
|---------|---------|------|---------|
| Local OpenAI-compatible endpoint (direct mode) | `http://127.0.0.1:8000/v1` (`~/.darkbloom/local.json`: base_url, port, pid, api_key, version) | local API key from `darkbloom local` | dispatch queue / workers (`~/bin/darkbloom_chat.py`) |
| Provider backend | port 8100 (internal) | none exposed | the provider |
| Coordinator | `wss://api.darkbloom.dev/ws/provider` | App Attest (macOS 27+) | the provider |
| BloomGauge collector API | `http://127.0.0.1:8765` | none, but POSTs need header `X-Bloom-Action: optimizer` | BloomGauge UI, `bloom-idle-switch.py` |

The local endpoint **requires the local API key**: even `GET /v1/models` answers 401 without it (so a health check that omitted the key was a bug in the first widen script). Get the key with `darkbloom local` (prints endpoint and key; do not paste it anywhere). Darkbloom's public docs (docs.darkbloom.dev) do not document local mode, structured output, error shapes or concurrency; what is known comes from probing (see queue notes below).

## CLI (`~/.darkbloom/bin/darkbloom`)

| Command | What it does / gotchas |
|---------|------------------------|
| `start --model A --model B [--local-endpoint]` | Starts the provider as a background (launchd) service. **Rewrites `enabled_models` in `provider.toml`** to the given set and restarts the service; this is the only way to change the filter. |
| `switch --model X` | Changes hosted models **without restart**, but **rejects any model outside the enabled filter** ("missing or unsupported local model(s)") and changes nothing, even for our own models when listed alongside others. No-restart narrowing/widening by editing `provider.toml` then `switch` is untested live. |
| `stop` / `restart` | `stop` drains accepted requests then persistently stops; `restart` keeps the current selection. |
| `status` | Config, hardware, filter, warm models, "Live load memory: N GB usable now (no eviction)", most-recently-used model, slot posture per model (kv=paged, mtp), serving concurrency caps, autopilot state, daemon pid/uptime. |
| `models list` / `models list --all` | `list` is **filtered by `enabled_models`**; `--all` shows every locally downloaded model (ID, type, quant, size, EST MEM). |
| `models catalog` | Supported-model list with a check mark for eligible+installed, RAM floor per model and "not eligible on this machine (missing: ...)". |
| `local` | Shows the local endpoint and API key (secret). |
| `idle` | Chooses what happens to loaded models when no requests arrive. Here: "always ready (models stay loaded)" (`idle_timeout_mins = 0`). |
| `beta` | Configurable beta features (here: `gemma-prefill-layer18=on`, `gemma-weighted-r1=on`, `mtp=auto`). |
| others | `doctor`, `verify`, `login`/`logout`, `enroll`/`unenroll` (App Attest, MDM), `benchmark`, `logs`, `report`, `update`, `autoupdate`. |

`autoupdate` is deliberately kept on (do not pin); updates restart the provider, and the worker/queue waits on `/health` and resumes.

## `~/.config/darkbloom/provider.toml` (keys that matter)

| Key | Current value | Notes |
|-----|---------------|-------|
| `[backend] enabled_models` | `['qwen3.6-35b-a3b-vl-mtp-mxfp8', 'Qwen3.5-9B']` | The **advertised/served filter**. Anything not listed is not served (and `switch` cannot select it). |
| `preload_models` | `['qwen3.6-35b-a3b-vl-mtp-mxfp8', 'qwen3.5-9b']` | Loaded at startup; `startup_preload = true`, `startup_preload_timeout_secs = 120`. Startup preload never evicts a resident model ("Preload skipped (no eviction)" when it would have to). Note the lowercase `qwen3.5-9b` id here vs `Qwen3.5-9B` in the filter. |
| `max_model_slots` | `2` | Max resident models. |
| `idle_timeout_mins` | `0` | Disables time-based unloading only; does **not** stop request-driven eviction. |
| `[provider] memory_reserve_gb` | `4` | Config value; the load-budget math actually applied by BloomGauge and the provider uses ~6.4-6.5 GB (below). |
| `[backend.model_autopilot]` | autopilot off | Autopilot (`pinned_models`) is the only real eviction pin; it is off, and BloomGauge refuses to manage an Autopilot-enrolled provider. |
| `[backend.engine_v2_max_concurrent_by_model]` | 9B = 2, 35B = 4 | Serving concurrency caps (default operator cap 4; wider needs an exact reviewed model/runtime/hardware profile). |

**`start` rewrites the filter, and provider restarts can reset it.** On 2026-10-06 the provider was drained/restarted at 12:40:42 and 13:03:03 PDT and `enabled_models` came back as `[gemma-4-26b-qat-4bit]` only (somebody ran a gemma-only `start`; unidentified). The 35B stopped being served, queue jobs failed instantly with "darkbloom not serving", and the weights were intact in `/Volumes/NVMe-Models/hf-cache`. Restored with `darkbloom start --model qwen3.6-35b-a3b-vl-mtp-mxfp8 --model Qwen3.5-9B --local-endpoint`. The queue now treats "provider not serving" as an infra wait (no failure, no attempt burn) and raises a DARKBLOOM-DRIFT alert (60 s check) with the fix command.

## Models: catalog and fit (`models catalog` + `models list --all`)

| Model id | Size on disk | EST MEM | Catalog RAM floor | Status on this Mac |
|----------|--------------|---------|-------------------|--------------------|
| `Qwen3.5-9B` | 5.7 GB | 6.8 GB | 24 GB | installed, **our pair** |
| `qwen3.6-35b-a3b-vl-mtp-mxfp8` | 19.8 GB | 23.8 GB | 32 GB | installed, **our pair** (queue default model) |
| `ternary-bonsai-2-27b` | 8.0 GB | 9.6 GB | 24 GB | installed |
| `gemma-4-26b-qat-4bit` | 14.5 GB | 17.4 GB | 36 GB | installed |
| `qwen3.5-35b-a3b` | 19.4 GB | 23.3 GB | 36 GB | installed |
| `nvidia-nemotron-3.5-lightning` | 17.3 GB | 20.7 GB | 48 GB | installed |
| `gemma-4-26b` / `gemma-4-26b-8bit` (rollback) | 26.0 GB each | 31.2 GB each | 36 / 64 GB | installed; excluded from the wide set |
| `gpt-oss-20b` | (~12.1 GB) | n/a | 24 GB | eligible but **not downloaded** (low pay; excluded) |
| `EigenLabs/Qwen3.8-27B-4bit-mtp` | (~16.3 GB) | n/a | 36 GB | **not eligible: needs Apple M5 + NAX runtime** (missing `apple_m5`, `mlx_nax`) |
| `mimo-v2.6-flash-mopd` (Xiaomi MiMo-V2.6-Flash) | (~172.9 GB) | n/a | 256 GB | far too big for 64 GB |

(The old `qwen3.8:27b-q4_K_M` Ollama tag is not runnable on Darkbloom; legacy tags are mapped to the Darkbloom model for display only.)

### Memory math

* A cold load needs **EST MEM + ~6.4-6.5 GB reserve** (BloomGauge `loadBudget.reserveGB` = 6.4; dispatch notes cite 6.5). Check: qwen3.6 23.8 + 6.5 = **30.3 GB**, exactly the "Insufficient memory (need 30.3GB)" 429 the provider returned when a cold 35B load was refused while idle Gemma was still resident.
* Our pair (provider ~29.5 GB resident incl. ~1.9 GB cache) leaves roughly **12 GB usable** (status showed 12.1 GB on 2026-10-06 13:5x; BloomGauge `memory.availableGB` 12.2). "Live load memory" fluctuates with file cache (it read 5.2 GB and 25.5 GB at other times), so the queue's fit routing keys off model residency, not that number (a stale `darkbloom-usable-peak.json` once caused wrong overflow to Unraid).
* `darkbloom status` prints a **60 GB nominal hardware budget** (not live free RAM). The brief for this note cited a ~51 GB Metal working set; that figure was **not found in any local source or log and is unverified**. Treat usable memory as: working set minus resident weights minus reserve.
* A third model rarely fits beside the pair: by memory alone the smallest (bonsai, 9.6 GB) might, but the binding rule is `max_model_slots = 2` plus memory, so raising slots to 3 does not help.

## Eviction behaviour (read-only analysis, 2026-10-06)

* With `max_model_slots = 2`, a request for an **enabled but non-resident model lazy-loads it and evicts the least-recently-used idle resident model** (a Gemma queue job lazy-loaded in ~12 s and evicted the idle 35B on an earlier test).
* **Only models with an in-flight request are protected**, plus an Autopilot pin, plus an enabled set that fits in the slots. `idle_timeout_mins = 0` and startup preload give no later protection. Nothing in `provider.toml` pins a model.
* So a wide `enabled_models` means **public demand can evict a queue model**. Evidence 2026-10-06: wide filter (6 models) applied 13:54:51; qwen3.6 loaded 13:55:07 and the 9B 13:55:37 (startup preload); at **13:56:35** a network-routed request for `nvidia-nemotron-3.5-lightning` started a cold load (weights hash 13:56:35, loaded 13:56:51, 16 s) and **qwen3.6 (LRU idle, 23.8 GB) was evicted at 13:56:37**. BloomGauge's history DB shows no switch/probe/warm event in that window (`opt_events`, `demand_switch_runs`, `model_switch_alerts` empty; optimizer mode `demand`, phase `waiting`, no pin), and the network table showed nemotron actively served by ~3-4 jobs across ~150 routable providers. An earlier note guessed BloomGauge's warmup (which was targeting nemotron) was the cause; the history-DB check rules that out. The set was rolled back to the pair at 21:10Z (14:10 PDT).
* Chosen design (see below): advertise only what fits (set == pair) while the queue works; let BloomGauge's optimizer roam only when idle.

## Earnings

About **$0.003 per hour** for this Mac at the time of the 2026-10-06 analysis, so every rule favours the queue over chasing earnings (BloomGauge's own earnings fetch also logged one failure on 2026-10-05). `Requests served` and tokens appear in `darkbloom status`.

## BloomGauge Beta

App `/Applications/BloomGauge Beta.app` (collector in its `Contents/Resources/collector.py`). Data and logs: `~/Library/Application Support/Bloom Dashboard Beta/` (`history.sqlite3` with `opt_events`, `demand_switch_runs`, `model_switch_alerts`; `network-view-v1.json`; **log `logs/bloom.log`**; `collector.lock`). It also reads Darkbloom's `~/.darkbloom/loaded-models.json` and `/health`.

### Collector API (`http://127.0.0.1:8765`)

| Call | Purpose |
|------|---------|
| `GET /api/optimizer` | Optimizer state: `mode` (here `demand`), `status` (`optimizing`), `detail` (**"Holding your pick Qwen3.5-9B + qwen3.6-35b-a3b-vl-mtp-mxfp8. BloomGauge will not ..."** when our pair is pinned), `currentModels`, `models[]` (per model: `available`, `downloaded`, `memoryGB`, `loadBudget{requiredGB, afterUnloadGB, reserveGB}`, `evidence`, `demand`), `demandAuto.manager{pinned, home, homeNotice}`, `resumeDemand.hasSavedPlan`, `memory{availableGB, providerGB, ...}`, `warmup`, `switchRules`, `policy` (min 6 h/2 days/20 jobs, 20% improvement), `lastSwitchResult`. |
| `GET /api/optimizer/control` | Returns `controlVersion` (an opaque hash), `providerVersion`, `currentModel` (e.g. `@combo:["Qwen3.5-9B","qwen3.6-35b-a3b-vl-mtp-mxfp8"]`), `actualMode`, `hasSavedPlan`, `selected[]`. |
| `GET /api/model-control` | Model switch state incl. `warmup.status`, per-model `canStart`/`loadBudget`. |
| `POST /api/optimizer/control` | Control actions. Header **`X-Bloom-Action: optimizer`** required. Body `{"action": ..., "requestId": "<uuid>", "expectedControl": "<controlVersion>"}`. |

Control actions used by `bloom-idle-switch.py`:

* **`release-pin`** — hand the choice back to BloomGauge (back to automatic/demand mode). The caller must **re-read `/api/optimizer` and only treat it as released when `demandAuto.manager.pinned` is false**; a still-pinned pick is a stuck pick to retry.
* **`keep-current`** with `"model": "@combo:[...]"` — cancel a planned switch and re-pin the current pair without a reload (used only when a `homeNotice` exists).
* `resume-demand` (an `/api/optimizer` action, different thing) re-applies a saved demand plan.

BloomGauge's API cannot select a *pair*: a pair started outside it with `darkbloom start --model A --model B --local-endpoint` is **adopted as an external pin**, which is what shows as "Holding your pick" (the demand-mode text is the way to verify a restore). BloomGauge's own probes/warmups are recorded as stall-probe / switch-probe events.

## Our usage

* Provider serves the pair (`Qwen3.5-9B` + `qwen3.6-35b-a3b-vl-mtp-mxfp8`, preloaded) as the dispatch queue's backend at `127.0.0.1:8000`; ~2.4 s to 37.7 s per answer from 3.5k to 56k prompt tokens (needle retrieval correct at 3.5k/7k/14k/28k/56k with `chat_template_kwargs.enable_thinking=false`; `/v1/models` exposes no context length). Stage medians after the 2026-10-01 migration: auto-author ~4.5 min, refine ~1.6 min, slice coding ~0.9 min.
* Queue behaviour: `/v1/models` lists hosted-but-cold models; a cold-load refusal (429 insufficient memory) is waited on without charging an attempt; `darkbloom_chat.py` walks a schema ladder (strict, lenient, relaxed) for structured output.
* Opt-in helpers in machine-config (`bin/`, mirrored to `~/bin`), **all default OFF and not enabled as of 2026-10-06 14:2x** (no `.enabled` kill-switch files under `~/.ollama-dispatch/`; plist drafts in `~/.ollama-dispatch/proposals/`; queue-daemon restart needed for the queue-side holds):
  * `bloom-idle-switch.py` — work/idle lifecycle: when the queue has been idle for `idle_minutes` (10) release the pin so the optimizer may chase the best-paying model; when work arrives (or a bundle is committed) restore the pair via `darkbloom start` and verify provider.toml + `/health` + `/v1/models` + `loaded-models.json` + BloomGauge warmup + the "Holding your pick" text; queue infra-waits (`bloom_idle_hold()`) while restoring. Flap protection: 10 min idle persistence, 30 min cooldown, max 3 aways/day; restore ignores cooldown and cap. Optional `~/.ollama-dispatch/bloom-idle-switch.json` (`idle_minutes`, `cooldown_minutes`, `max_away_per_day`, `pair`, `restore_wait_s`, `switch_wait_s`). Log `~/.ollama-dispatch/bloom-idle-switch.log`; state `bloom-idle-state.json`; status `bloom-idle-switch.py --status`.
  * `darkbloom-keepwarm.py` — 60 s guard: if a queue model is not resident it alerts, touches the resident queue models first (so the other is never the LRU victim) and sends a 1-token request to the missing one; stands down while idle-switch is away/restoring; never restarts Darkbloom or edits provider.toml; queue side `darkbloom_warm_hold()` infra-waits jobs for a held model.
  * `darkbloom-apply-wide-models.sh` — dry-run by default; `--apply` refuses while a job runs, snapshots provider.toml, runs `darkbloom start`, verifies filter + both queue models, rolls back on failure; `--rollback`.
  * `darkbloom-widen-now.sh` — the one-off drain-and-widen that produced the 2026-10-06 eviction evidence (wide set was qwen3.6, 9B, bonsai-2-27b, nemotron-3.5-lightning, qwen3.5-35b-a3b, gemma-4-26b-qat-4bit).
  * Enable: `touch ~/.ollama-dispatch/bloom-idle-switch.enabled` (and `darkbloom-keepwarm.enabled`), install the launchd plist(s), restart the queue daemon at idle. Limits: the away release rarely fires while pending work or a committed bundle exists, and each idle-to-work edge costs reload minutes.

## Known gaps / contradictions in the sources

* `darkbloom-keepwarm.md` opens by saying it *supersedes* the idle-away design in `bloom-idle-switch.md` ("kept, unloaded"), but its own evidence section and the newer lifecycle section of `bloom-idle-switch.md` say the work/idle lifecycle **is** the chosen design with keep-warm as insurance. Treat the lifecycle design as current; the header is stale.
* `memory_reserve_gb = 4` in `provider.toml` vs ~6.4-6.5 GB reserve in the actual load math; the config value's effect is unverified.
* The ~51 GB Metal working set is unverified (see memory math).
* `darkbloom switch` narrowing without a restart is untested live.

## Account API (console scrape, 2026-11-03)

Learned by watching the logged-in web console (`console.darkbloom.dev/providers`) in Chrome and probing with curl. Read-only; no keys were read or copied.

### Hosts

| Host | What it is | Auth |
|------|-----------|------|
| `console.darkbloom.dev/api/...` | Backend for the web console (same origin as the page) | Privy session cookie (`privy-token`). Without it: 401 `{"error":"missing privy token"}` (sandbox: `{"error":"unauthenticated","message":"missing privy token"}`). |
| `api.darkbloom.dev/v1/...` | Public API (inference + account) | Bearer. API keys: inference. `/v1/me/*`: Privy only (keys and the provider `auth_token` both get 401/403). `/v1/provider/*`: provider `auth_token`. |
| `api-sandbox.darkbloom.dev/api/...` | The Sandboxes web app (Overview, Runs, Sandboxes, Macs, GitHub, Billing, Settings) and its own API; see "Sandbox site API" below (2026-11-30) | Privy **bearer** sent by the page. The cookie alone gets `{"error":"unauthenticated"}`. |
| `sandbox.darkbloom.dev` | Marketing page | none |

The console keeps the account API key in browser localStorage (`darkbloom_api_key`) next to a `darkbloom_workspace` value; the account key is what to give tools, entered by the user.

### Console endpoints (cookie auth)

| Call | Returns |
|------|---------|
| `GET /api/me/providers` | `{providers:[...]}`, one per Mac (fields below). Polled by the Providers page. |
| `GET /api/me/summary` | account summary (balance/earnings header) |
| `GET /api/me/token-promotions` | promotions |
| `GET /api/sandbox/hosts` | `{hosts:[...]}`: `host_id, name, state` (e.g. `active`), `online, first_seen_at, last_seen_at, hardware, os_version, addon_version, enrolled_at, attested, enrollment_expires_at, app_attest, placeable, mode` (e.g. `accepting`), `profiles, images, image_fetch, current_runs, vitals` (was null) |
| `GET /api/sandbox/hosts/<id>` | one host |
| `GET /api/sandbox/runs?role=provider&state=active&limit=100` | `{runs, next_cursor}` (paged) |
| `GET /api/sandbox/stats?window=7d` | `window, since, as_of, bucket_seconds, totals, projects, hosts, runner_classes, buckets, lifetime`. `totals`: `jobs, jobs_for_others, jobs_own, running, outcomes, wall_seconds, vcpu_seconds, memory_byte_seconds, linux_seconds, macos_seconds, verified_jobs, paid_jobs, earned_micro_usd, queue_wait_seconds, duration_seconds, projects, commits`. `lifetime`: `since, jobs_for_others, wall_seconds, vcpu_seconds, macos_seconds, projects, earned_micro_usd, first_job_at`. `projects[]`: `repository_id, full_name, jobs, wall_seconds, last_run_at`. |

The Sandbox tab is `providers?tab=sandbox`. Money is in **micro-USD** (`earned_micro_usd`).

### Public endpoints (Bearer account key)

| Call | Notes |
|------|-------|
| `GET /v1/me/providers`, `GET /v1/me/summary` | **Privy session only: account API keys are rejected (401/403)** — confirmed by d-inference `docs/design/macos-electron-app.md` ("remain Privy-only") and a live 2026-11-03 test with a fresh key (also with "My Machine only"). Not usable from a server with a key. |
| `GET /v1/provider/account-earnings?limit=1000` (or `?window=7d\|30d`) | Bearer; works with the provider's `~/.darkbloom/auth_token` (bloom-earnings-archive). Whether an account API key works here is untested. |
| `GET /v1/stats` | **No auth needed.** Network-wide: `active_providers`, `active_power_watts` (network total, not per Mac), `application_evidence_models{<model>:{routable, with_evidence}}`, ... |
| `/v1/sandbox/*` | does not exist on api.darkbloom.dev (404): sandbox data is console-only. bloom-ledger tries `console.darkbloom.dev/api/sandbox/hosts` with the Bearer key; that it accepts a Bearer key instead of the Privy cookie is **unverified**. |

### Provider object (`/me/providers`)

`nickname, id, account_id, status` (`online`), `online, last_heartbeat, capacity_accepted_at, hardware{machine_model, chip_name, chip_family, chip_tier, memory_gb, memory_available_gb, cpu_cores, gpu_cores, memory_bandwidth_gbs}, models[], capacity_model_ids[], backend, version, execution_role, os_version, trust_level, attested, mda_verified, verification, app_attest_authorized, authorization_expires_at, acme_verified, se_key_bound, se_public_key, provider_key, secure_enclave, sip_enabled, secure_boot_enabled, authenticated_root_enabled, system_volume_hash, runtime_verified, last_challenge_verified, failed_challenges, system_metrics, backend_capacity, idle_unload_mins, model_autopilot, warm_models[], current_model, pending_requests, max_concurrency, routing_eligibility[], reputation, lifetime_requests_served, lifetime_tokens_generated, registered_at, last_seen`.

* `system_metrics`: only `memory_pressure` (0-1), `cpu_usage` (0-1), `thermal_state` (`nominal`...). **No power/watts per provider** (feature request: Layr-Labs/d-inference#1760), so power still has to be sampled on each Mac (macmon).
* `routing_eligibility[]`: `{model, reason` (`eligible`...), `loaded}`.
* `backend_capacity`: `whole_mac_service_used, whole_mac_service_retirement_protocol, slots[]`; each slot has `prompt_work_identity{model_artifact_hash, prompt_contract_id}` and `performance_measurements{epoch, isolated_prefill, decode, delivered_decode, end_to_end` (each `{tokens_per_second, sample_count, sample_age_ms}`), `workload_buckets[]{concurrent_requests, phase, prompt_token_bucket, context_token_bucket, ...}}`. Observed on the M4 Max 35B: prefill ~505 tok/s, decode ~102 tok/s, delivered decode ~96 tok/s, end-to-end ~13.6 tok/s.
* `max_concurrency` was 24; `idle_unload_mins` 0.

`console.darkbloom.dev/providers` answers `HEAD` with 503 (the page still loads; ignore for health checks).

## Earnings per Mac and the Sandbox site API (2026-11-30)

Learned read-only from the logged-in pages in Chrome, by reading the responses the pages themselves fetched; no token was read or copied. Amounts are micro-USD (strings in the console's earnings API, integers named `*_micros` on the Sandbox site).

### Console earnings (`console.darkbloom.dev`, cookie auth)

| Call | Returns |
|------|---------|
| `GET /api/me/earnings?window=7d\|30d` | Account totals, `days[]` (whole account) and `machines[]` keyed by the **inference provider id**, each with work earnings and base reward. |
| `GET /api/me/earnings?limit=100` | Newest entries. A Sandbox entry has `job_id` `sandbox:sbx_<attempt_id>` and no provider id or key. |
| `GET /api/sandbox/stats?window=7d\|30d` | As above, plus `hosts[]` with per-host Sandbox jobs and earnings. |
| `GET /api/payments/stripe/status`, `/api/payments/stripe/withdrawals?limit=20` | Payout state (Earnings page). |

The Machines page and the All Macs view read different data:
* **A Mac's card** = its provider's work + base from `/api/me/earnings` `machines[]`, plus the Sandbox host linked to it ("Same Mac") from `/api/sandbox/stats` `hosts[]`.
* **All Macs** = the account's `days[]`. That includes Sandbox earnings from hosts linked to no current provider (older enrollments of the same Mac).
* So the per-Mac cards add up to less than All Macs. The 7-day gap we saw was exactly the unlinked Sandbox earnings.

A Mac that reconnects as a new provider starts a new "Lifetime" count on its card.

### Sandbox site API (`api-sandbox.darkbloom.dev`, Privy bearer)

| Call | Returns |
|------|---------|
| `GET /api/account/runs?role=provider&state=all\|active` + `cursor` | `{runs, next_cursor}`. Each run: `attempt_id, state, outcome, reason, role, repository, job, runner_class, profile, resources, host{host_id, name}, created_at, started_at, finished_at` (epoch s), `duration_seconds, charge{state` (`settled`\|`released`), `amount_micros, reason}, integrity`. **History is short: paging ended after about a week of runs.** |
| `GET /api/account/hosts` (also `?state=`) | The account's Sandbox hosts, including removed ones. |
| `GET /api/account/stats?window=` | Totals for the Overview and Macs pages. |
| `GET /api/billing/earnings?window=` | Earnings totals for a window (Billing and Macs pages). |
| `GET /api/billing/charges?limit=200&role=provider\|payer` | Billing → Earnings rows: run (`attempt_id`), runner class, billable time, customer paid, fee, you earned, settled time. The table names no Mac; join to runs by `attempt_id`. Capped at 200 rows. |
| `GET /api/billing/balance` | Balance, withdrawable, held for active runs (one balance shared with inference). |
| `GET /api/billing/rates` | Per-runner-class rates (below). |
| `GET /api/account/owner-requests`, `/api/account/installations` | Repository access requests; GitHub App installations. |

Macs page:
* One row per host: chip, cores (one kept back for the owner), memory, job slots, earned in the last 30 days, last seen.
* "Removed Macs" lists earlier enrollments. Re-enrolling the add-on gives the same Mac a new host id; the old id moves to this list and keeps its earnings and last-seen time.
* A footer amount "is not tied to one of these Macs": jobs paid before per-Mac earnings were kept.

Fee: the Mac owner gets 90% of billable time and Darkbloom keeps 10%. Billing is per second, at the rate frozen when the run starts. A run holds funds when it starts and settles when it finishes; a `released` run paid nothing.

Rates seen 2026-11-30 (`/api/billing/rates`, dollars per minute the customer pays; the owner gets 90%):

| Runner class | $/min | Runner class | $/min |
|---|---|---|---|
| linux-arm64-4cpu-16gb | 0.0025 | macos-arm64-4cpu-16gb | 0.0200 |
| linux-arm64-8cpu-32gb | 0.0050 | macos-arm64-4cpu-24gb | 0.0240 |
| c4-m8 | 0.0032 | macos-arm64-8cpu-16gb | 0.0400 |
| c4-m16 | 0.0043 | macos-arm64-12cpu-32gb | 0.0800 |
| c8-m16 | 0.0064 | mac-c4-m8 | 0.0058 |
| c8-m32 | 0.0085 | mac-c4-m16 | 0.0075 |
| c12-m32 | 0.0107 | mac-c8-m16 | 0.0117 |
| c16-m32 | 0.0128 | mac-c8-m32 | 0.0150 |
| c16-m64 | 0.0171 | c30-m60 | 0.0240 |
| c24-m48 | 0.0192 | c32-m64 | 0.0256 |
| c24-m96 | 0.0256 | c32-m128 | 0.0341 |

The `cN-mM` classes work out to about $0.032 per vCPU-hour plus $0.008 per GB-hour.

### Which Mac earned a Sandbox payment

The account earnings entry carries neither a provider id nor a host, but its `job_id` holds the run's `attempt_id`. Two sources tie it to a Mac:

1. **Exact, on the Mac.** The add-on's agent (LaunchAgent `io.darkbloom.sandbox.agent`) writes `receipt_asserted attempt_id=<uuid> bytes=N` to `~/DarkbloomSandbox/agent/agent.log` for each run it served. An older add-on install wrote the same lines to `~/.darkbloom/sandbox-agent.log`.
   * The logs go back further than the site's run history.
   * Checked against about 450 runs from the Sandbox site: no run's id was in another Mac's log, and all but one paid run were in their own host's log.
   * The unpaid (`released`) runs had no receipt line.
2. **Short history, on the site.** `/api/account/runs` gives `host.host_id` for about the last week.

Timing is the fallback when neither is available: the payment lands as the job ends, so it goes to the Mac whose running-job count dropped then. It leaves a payment unplaced when two Macs finish jobs at the same moment.

## Updates since 2026-11-03 (refreshed 2026-11-19)

Sources: our offload repo (`darkbloom*` scripts and their tests), the 2026-11-09 sandbox plan, the 2026-11-13 ladder design, the 2026-11-14 plex model test, and the BloomGauge agent tool list. Where something was not re-measured it says so.

### Version and sandbox add-on (2026-11-09)

* `darkbloom` auto-updated to **0.10.11** on 11-09 (autoupdate stays on). New in that version: a **`me_first`** setting that pauses network inference while the local queue is using the local API. We keep it on. Nothing else in 0.10.11 broke our client.
* The **sandbox add-on** (paid macOS and Linux VM jobs; 1.3.7 then, 1.3.8 pending qualification) holds the whole Mac: **while a sandbox job runs, Darkbloom unloads every model**. Measured over 229 holds from 11-03 to 11-13: Darkbloom held about 19% of the time; hold length median 11.2 min, p75 15.9, p90 22.2, longest 126.8; 27% of holds exceeded 15 min.
* Over 11-01 to 11-09, sandbox macOS jobs earned far more than Linux jobs, base reward or network inference combined, so **sandbox has priority over the research queue, which has priority over network inference**. Hold policy `preempt`; never pause the sandbox for our own work.
* Host state files: `~/.darkbloom/runtime/addon-hold.json` (hold marker; the queue reads it first, with the provider log tail as fallback) and the sandbox agent's `status.json` and log. The hold surfaces to clients as a **503** whose body was still to be captured at the time of writing (unverified match).
* **Outage 2026-11-09 (resolved):** the add-on's App Attest key was rejected three times and it re-enrolled under a new host ID; every slot then sat in `slot_needs_recovery reason=recoveryRequired` (0 free, no jobs for about 66 min) and `darkbloom sandbox setup` did not clear it. Fix: at 0 running jobs, stop the agent, move the per-slot `runtime.snapshot` files aside, kickstart the agent (launchd label `io.darkbloom.sandbox.agent`). Undo by moving them back. Restart the agent only at 0 jobs. A later report to Darkbloom was dropped: the stall followed a macOS point-release install and is a known issue.
* **Boot race (11-09):** after a reboot the provider's launch agent (`io.darkbloom.provider`, RunAtLoad, no KeepAlive) started before the encrypted model drive had mounted, found no models and exited 1; nothing retried because Darkbloom's own watchdog (`io.darkbloom.watchdog`, restart after 300 s down) was disabled after the update. Our `darkbloom-boot-start.sh` (one launch agent, RunAtLoad) waits for the model cache directory, gives the provider a grace period, then kickstarts it **once**, only if the Mac booted recently, the agent is loaded and enabled (a `darkbloom stop` is respected), it is not running and its last exit was non-zero. It never runs a `darkbloom` command. `DRY_RUN=1` prints only.

### Behaviour we measured or confirmed in code

* **Sampling fields.** Darkbloom (MLX) reads `repetition_penalty`, not llama-server's `repeat_penalty`, and the 35B model's generation config sets none, so unpenalised near-zero-temperature decoding caused output loops and runaway JSON until we sent `repetition_penalty` (2026-10-04; the profile override 1.3 beats the card's 1.0). `darkbloom-field-probe.py` tests, against the live server, whether each request field is honoured (seed determinism, top_k 1 vs 40 divergence, large penalties, tool calls, MTP); it is built so an ignored field looks different from a honoured one. Results are not recorded in this file.
* **Cold-load gate.** `darkbloom status` is the only place the provider publishes its live load arithmetic ("Live load memory: N GB usable", the warm-model list, per-model "needs X GB" blocks). Our `darkbloom_coldgate.py` parses it so the worker can tell "a cold load cannot fit" (do not wait on a busy slot) from a genuinely busy slot. Observed refusals: 429 "Insufficient memory"; "capacity temporarily unavailable" (gemma-4-26b-8bit never loaded in a 7-minute wait on 11-14); "coordinator routing readiness is unconfirmed" on a model switch.
* **Memory need for large models.** `gemma-4-26b` (full) needs about 37.7 GB free to load, so it loads only when the Mac has that free (it did not at 14:00 on 11-14 with 34-36 GB).
* **Demand model.** `darkbloom_demand.py` (shadow only, never acts) reads `console.darkbloom.dev` `/api/network/models?window=24h`, `/api/pricing` and `/api/models` (public figures) to rank models by payout.
* **Keep-warm** (`darkbloom-keepwarm.py`) now exists in the repo with tests (default off, 60 s tick, never restarts Darkbloom or edits `provider.toml`); the design is as in "Our usage" above.
* **Watchdog interaction (11-14).** BloomGauge's watchdog restarts Darkbloom after about 10 minutes with no model loaded, and the restart came back on a different model (and rewrote `enabled_models`) both times it fired (13:41 and 17:48). A switch that does not finish loading in about 7 minutes should be reverted before then.
* **BloomGauge alerts and switching.** Model switches made by an agent produce BloomGauge "model switched" and "problems" notices (four on 11-14). Do not switch models casually.

### Model test for plex decisions (2026-11-14)

Plex's own decision code was run on real history through whichever model Darkbloom served (read-only, standby container). Identity: 340 cases, then 680 and 740 held-out; upgrades: 765 cases. Marks: identity 0 wrong imports, at least 95% right, 95% of answers under 20 s; upgrades at most 5% of kept upgrades turned down, no clear upgrade turned down, every Dolby Vision web grab turned down, answers under 30 s.

| Model | Identity (340) | Upgrades | Typical / slow answer | Verdict |
|---|---|---|---|---|
| qwen3.5-35b-a3b | 339 right, 1 wrong import | pass; 7 of 244 kept turned down (2.9%) | 2 s / 4 s | upgrades yes; identity relies on plex's rule checks |
| qwen3.6-35b-a3b-vl-mtp-mxfp8 | 337 right, 3 wrong imports | pass; 3 of 244 (1.2%) | 2 s / 3 s | upgrades yes; identity relies on rule checks |
| Qwen3.5-9B | 338 right, 0 wrong | **fails**: 3 clear upgrades turned down | 2 s / 3 s | no |
| gemma-4-26b | 340 right, 0 wrong | pass; 3 of 244 (1.2%) | 2 s / 2 s | best carefulness; needs about 38 GB |
| gemma-4-26b-qat-4bit | 340 right, 0 wrong | pass; 6 of 244 (2.5%) | 1 s / 2 s | both pass; fastest |
| nvidia-nemotron-3.5-lightning | 308 right (refused 32 real matches) | **fails**: 17 of 244 kept turned down (7%) | 2 s / 3 s | no |
| gemma-4-26b-8bit | never loaded (capacity unavailable) | n/a | n/a | untested |

* On its own the model says "match" to some wrong pairs (qwen3.5 26 of 380 on the held-out set, qwen3.6 51, gemma-4-26b-qat 16, gemma-4-26b 7); the deterministic checks in plex stop the rest. Treat the rules, not the model, as the safety net.
* The model does not answer identically run to run (7 wrong "match" calls on a rerun vs 5).
* Answers were fast (1-2 s typical) once loaded; loads took about a minute.
* Policy change 2026-11-19: **plex no longer uses paid Darkbloom or Claude API keys** (the keys were blanked and the container recreated; verified that no check lists a paid or Claude layer). The paid backup for plex AI is off; only free local layers decide.
* Paid Darkbloom and the Claude API are also not used for code fixes. If Darkbloom is held longer than a 15-minute wait, a queued job is designed to move to Claude on the subscription, not to the API (design only at this date; not built).

### BloomGauge agent tools (MCP, read-only unless noted)

`get_status` (serving, earning, recent pay, whether agent changes are allowed), `get_manager` (mode, current model, Recommended pick, any switch in progress, servable models), `get_network` (per-model price per token and last-day demand: requests, tokens, machines busy, turned away; public figures), `get_this_mac` (chip, memory, Darkbloom and serving health), `get_alerts`, `get_activity_log` (switches, restarts, pay confirmations, errors; `kind` and `limit` filters, max 200), `get_earnings` (per day, up to 90), `get_expected_pay` (per model, each estimate states its source; a "Rough" one is a guess).

Changing tools: `pick_model` (optional trial of 1, 2 or 4 hours; not while several models are served), `run_recommended`, `set_manager` (Manager on or off) and `restart_darkbloom`. They need "Let your agent make changes" switched on in BloomGauge settings, cost about 2 unpaid minutes per Darkbloom restart, and are limited to 2 switches or restarts per hour.

### Known gaps (still open)

* The 503 body returned during a sandbox hold, and whether `addon-hold.json` is a reliable first signal, are not yet confirmed.
* Field-probe results, `darkbloom switch` narrowing without restart, and the `memory_reserve_gb` effect remain unrecorded or untested.
* Whether an account API key works on `/v1/provider/account-earnings`, and whether `console.darkbloom.dev/api/sandbox/hosts` accepts a Bearer key, remain untested.
* Held-out identity testing covered only the models BloomGauge or we loaded; gemma-4-26b-8bit was never tested.
### 0.10.17 (auto-updated 2026-11-21 13:46 PST)
- Running clean: 20 h after the update, no new errors in provider.log (2 queue_full, same as before). Serving qwen3.5-35b-a3b only (filter), prefix_cache=ready, mtp active.
- Kill switches (set before darkbloom start; each restores 0.10.16 behavior): DARKBLOOM_CLUSTER_JOURNAL_AUTO_RECOVER=0, DARKBLOOM_CLUSTER_UPDATE_REPLAN_GUARD=0, DARKBLOOM_HARMONY_AUTO_TOOL_WIDEN=off, DARKBLOOM_HARMONY_JSON_ANSWERS=off, DARKBLOOM_QWEN_CALL_END_GUARD=0, DARKBLOOM_NEMOTRON_SUPER_CONCURRENT_VIDEO=0, DARKBLOOM_TTFT_SEGMENT_HOST_ZEROS=0, DARKBLOOM_NEMOTRON_SUPER_TOOL_GRAMMAR=off, DARKBLOOM_CONSTRAINT_SPANS=0, DARKBLOOM_PREFIX_CACHE_PARALLEL_STAGE=0, DARKBLOOM_GEMMA_PROMPT_CONTRACT_V2=off, DARKBLOOM_GEMMA_MTP_TWO_DRAFTS=0, DARKBLOOM_NEMOTRON_TOOL_GRAMMAR=off.
- Apply to us (Qwen 35B, local queue, Goose/mini-swe tool calls pass through): QWEN_CALL_END_GUARD (required/named tool choice can no longer end inside an open tool call: a fix for tool loops), TTFT_SEGMENT_HOST_ZEROS and PREFIX_CACHE_PARALLEL_STAGE (prefix-cache restore speed). Cluster, Harmony (GPT-OSS), Nemotron and Gemma switches don't apply (none served, no cluster yet). Decision: set none; flip one only if its symptom shows up.

## Cluster/pair mode (researched 2026-11-20, nothing built)

Facts about Darkbloom's two-Mac pair mode, gathered 2026-11-20.

- A pair is one provider with one base reward. Shares are 1:1. With a 64 GB M4 Max in the pair, the model is limited to Qwen 3.8 27B (about $1.50/M output) or Gemma 4 26B QAT (about $0.15/M).
- Sandbox hold on a pair is untested upstream. From source (d-inference 87d896e), `startAddonHoldService()` is guarded by host services, not pair membership. A hold drains for up to 120 s and unloads every `modelSlots` entry. The pair is one slot, so a hold on the leader most likely closes the pair.
- No by-hour Sandbox limit exists. Only `darkbloom sandbox pause` and `resume`.
- Income: Sandbox jobs were about 92% of this provider's earnings over Nov 1-9. Sandbox takes the M4 offline for 21% of minutes (median run 14 min, p90 34).
- Pair local API: `[local] mode = "both"`; key is `local_token` or `cluster_local_token`. Limit 32,768 input and 32,768 output tokens per request. A JSON-grammar `response_format` returns 400 `constrained_decoding_unsupported` on a Qwen pair. `me_first` pauses network traffic.
- `darkbloom cluster status --json` fields: schema, paired, role, this_mac, other_mac, model, mode, split, serves, state, reason, next, lines, service, exit_code. Exit codes: 0 serving, 3 loading/not_serving/unknown, 4 stopped, 5 other_mac_away, 6 not_paired, 7 pairing_unreadable. Error 503 `pair_mac_unreachable`.
- Day-one checks D1-D6. D6 gate: the pair's mean `earned_micro` over 14 days must be at least 2x the M4 solo baseline (2026-11-03 to 11-19, from ledger `/v1/earnings/series`). Within 15% is a tie. D4: pair mode may not keep `daemon-state.json` complete.
- Requirements: reboot with FileVault on leaves the pair down until login. Cluster waitlist is an account action. Sandbox on the M5 needs macOS 27+ and approval. A pair does not auto-update. M5 chip unconfirmed (M5 Ultra 96 GB per an 11-09 note). Cluster-pair UPS about 530 W peak.
