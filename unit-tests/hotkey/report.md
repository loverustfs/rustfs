# Section 二.2 Engineering Report — Hot-Key Write Contention & Commit Path Remediation

- **Branch**: `feat/hotkey` (commit `833cccde2269b187dd02445ae1cc05ab655be4f0`, isolated worktree `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/worktrees/hotkey`, based on `b71942cf2609642d1656bd5106b28037ff25fcac`)
- **Scope**: Section 二.2 — Quantitative hot-key write instrumentation (with ordinary non-hot control), retry-round distributed vote fan-out & wakeup remediation (Lever 1), bounded & cancellable initiator per-object commit wait queue (Lever 2), commit critical-section trace audit, and end-to-end safety verification.

---

## 1. Executive Summary & Evidence for Chosen Levers

On baseline `b71942cf`, a 4-node multi-voter (`N=4`, write quorum `3`) cluster running the mixed hot-key workload (`45%` Exclusive PUT, `8%` Exclusive DELETE, `47%` Shared GET/HEAD across `K=4` hot keys, `5s` lock acquire timeout, `1ms` internode RTT, `2–4ms` durable rename hold, alongside `16` concurrent non-hot cold-key control workers) exhibited severe 503 `SlowDown` / lock-timeout collapse:

- **At `c=128`**: **`47.59%` write timeout rate**, **`24.03%` GET timeout rate**, `14.5 commits/s`, PUT lock wait `P50 = 1,322.41ms / P99 = 4,624.03ms`, and **`~31.0` cluster vote RPCs dispatched per successful hot commit** (`7.47` RPCs per surviving PUT, plus massive wasted RPCs from timed-out/rolled-back split votes).
- **At `c=256`**: **`67.87%` write timeout rate**, **`50.97%` GET timeout rate**, `16.3 commits/s`, PUT lock wait `P50 = 1,433.60ms / P99 = 4,480.20ms`, and **`~60.2` cluster vote RPCs dispatched per successful hot commit**.

Following Section 二.2's strict two-step evaluation discipline:

1. **Step A — Evaluate Retry-Round Vote Diffusion & Lock Contention First (Lever 1)**:
   - Fixing the 4-way 1,000ms split-vote probe deadlock (`15ms` bounded round-1 Exclusive probe), uncapped `250ms * attempt` inter-round backoff (`5–25ms` jittered backoff), `FastLock::OptimizedNotify` reader/writer `Notify` wakeup theft, premature `hedge_timer` serialization breakage, and sequential canonical anchor cascade when `clients[0]` is offline raised `c=128` throughput `10.5x` (`14.5 -> 152.8 commits/s`) and eliminated `c=128` timeouts (`0.00%`).
   - **Why Lever 1 alone was insufficient at `c=256` (Quantitative Evidence for Lever 2)**:
     At `c=256` (~16 concurrent same-key writers per initiator node), **Lever 1 alone still suffered `11.40%` write timeouts (`84/742` PUTs + `13/109` DELETEs), `2.08%` GET timeouts, `P99 = 4,718.85ms` wait, and `7.13` PUT vote RPCs/commit (`8.97` cluster RPCs/ok_commit)**. Every newly arriving request on an initiator node entered `attempt == 1` unserialized (`serialize_on_anchor = false`), blasting `4` vote RPCs in parallel (`4` wasted first-round RPCs on every hot arrival) and causing non-FIFO overtaking where fresh round-1 arrivals jumped ahead of older retrying writers (`P50 = 282ms` vs `P95 = 4,323ms`).

2. **Step B — Add Bounded, Cancellable Initiator Per-Object Commit Wait Queue + `contended_hint` (Lever 1 + Lever 2)**:
   - Adding the 64-shard `CommitLockWaitQueue` on `SetDisks` (active only when `ns_lock.is_multi_voter_distributed()`) and passing `contended_hint = local_contended` into `DistributedLock` eliminated the same-node first-round stampede and enforced local FIFO fairness while preserving `0`-overhead 1-RTT parallel fan-out on uncontended cold keys:
     - **`c=128`**: **`179.2 commits/s` (`12.4x` vs baseline)**, **`0.00%` write & GET timeouts**, PUT lock wait `P50 = 274.26ms / P99 = 2,465.38ms / max = 2,583.78ms`, PUT **`vote_rpcs/commit = 4.21` (`P50 = 4`, theoretical minimum = `4`)**, GET **`152.7 ops/s` (`P50 = 10.44ms`)**.
     - **`c=256`**: **`299.2 commits/s` (`18.4x` vs baseline, `2.38x` vs Lever 1 alone)**, **`0.00%` write & GET timeouts (`0 / 1,795` writes, `0 / 1,607` GETs)**, PUT lock wait `P50 = 833.91ms / P99 = 2,060.70ms / max = 2,364.67ms` (`-56%` P99 vs Lever 1 alone), PUT **`vote_rpcs/commit = 4.09` (`P50 = 4`, `4.67` cluster RPCs/ok_commit incl. 2-lock DELETE — `12.9x` reduction)**, GET **`267.8 ops/s` (`P50 = 11.94ms`)**.
     - **Ordinary Non-Hot Cold Control (`contended="false"`)**: `10,163` (`c=128`) and `10,154` (`c=256`) cold commits with `0` timeouts, `wait P50 = 2.66–2.68ms` (vs `3.52ms` baseline), `vote_rpcs/commit = 4.00`, and `contended = 0 / 10,154`.

3. **Step C — Commit Critical-Section Stage-Timer Audit (Honest Trace Reporting)**:
   - End-to-end `SetDisks::put_object` stage timers (`rustfs_s3_put_object_stage_duration_ms`) show **no non-rename bottleneck inside `object_lock_guard`**:
     - `namespace_lock_acquired_to_commit_ready`: **`P50 = 0.058ms` (`58µs`)** (including `precondition_and_timestamp` at `0.004ms`)
     - `namespace_lock_held_pre_rename_prepare`: **`P50 = 0.033ms` (`33µs`)**
     - `namespace_lock_held_rename` (durable quorum `rename_data` + `xl.meta` persistence): **`94.2%–95.3%` of total lock hold time** (`28.641ms` P50 rename out of `30.045ms` P50 hold on hot PUTs)
     - `namespace_lock_held_post_rename`: **`P50 = 0.033ms` (`33µs`)**
   - Because RustFS already stages data shards to `.rustfs.sys/tmp` and pre-captures bucket lifecycle/metadata snapshots *before* acquiring `object_lock_guard`, uses `commit_allows_early_ack` (`bound_rename_dispatch`) to return at write quorum, and defers `.rustfs.sys/tmp` / old `data_dir` deletion until *after* lock release, non-rename critical-section overhead is `< 0.13ms` (`< 0.4%`). Per Section 二.2 ("指标显示此处没有收益时如实记录"), we left the critical-section structure intact rather than adding complexity for zero measurable gain.

---

## 2. Quantitative Metrics Added (Bounded Labels, Hot vs Non-Hot Control)

All metrics are defined in `crates/io-metrics/src/lock_metrics.rs` and re-exported in `crates/io-metrics/src/lib.rs`. Labels are strictly bounded (`op` ∈ static operation literals `"put_object_commit" | "delete_object" | "complete_multipart_upload_commit"`, `contended` ∈ `"true" | "false"`) — **never** object keys or bucket names.

| Metric Name | Type | Bounded Labels | Description |
| :--- | :--- | :--- | :--- |
| `rustfs_commit_lock_wait_seconds` | Histogram | `op`, `contended` | Total commit write-lock wait time (`提交锁等待时间`: local initiator queue wait + distributed quorum acquire wait). `contended="false"` isolates ordinary non-hot control traffic. |
| `rustfs_commit_lock_local_queue_wait_seconds` | Histogram | `op`, `contended` | Subset of commit lock wait spent in the per-object local initiator `CommitLockWaitQueue`. |
| `rustfs_commit_lock_hold_seconds` | Histogram | `op`, `contended` | Commit write-lock hold duration (`持锁时间`) from distributed quorum grant until `ObjectLockDiagGuard` release. |
| `rustfs_commit_lock_held_rename_seconds` | Histogram | `contended` | Authoritative under-lock `rename_data` duration (`持锁 rename 时间`). |
| `rustfs_commit_vote_rpcs_per_commit` | Histogram | `op`, `contended` | Actual voting RPCs dispatched across all attempts per successful commit (`每次成功提交实际发出的投票 RPC 次数`). |
| `rustfs_commit_vote_rpcs_dispatched_total` | Counter | `op`, `contended` | Cumulative voting RPCs dispatched by successful commits (`put_object`, `delete_object` object + transaction locks, `complete_multipart_upload`). |
| `rustfs_commits_succeeded_total` | Counter | `op`, `contended` | Successful commits recorded alongside `rustfs_commit_vote_rpcs_dispatched_total`. |
| `rustfs_commit_lock_local_queue_rejected_total` | Counter | `op` | Arrivals rejected immediately because per-object local queue reached `RUSTFS_COMMIT_LOCK_LOCAL_QUEUE_MAX_WAITERS`. |
| `rustfs_commit_lock_local_queue_canceled_total` | Counter | `op` | Queued local writers cancelled/dropped mid-wait before acquiring the local turn. |

**Contention Classification (`contended`)**:
`contended = true` iff `local_contended` (at least 1 in-flight writer already held or queued on the same normalized `ObjectKey` in `CommitLockWaitQueue`) OR `DistributedLock` required `attempt > 1` / observed definitive voter contention (`had_voter_contention`) OR `FastLock` entered `acquire_lock_slow_path`. Notably, a single offline voter (`clients[0]` unreachable) on an uncontended cold object does **not** falsely set `contended = true` (`cold` control commits remain `contended = "false"`).

---

## 3. Root-Cause Diagnosis on `b71942cf`

1. **1,000ms 4-Way Local-First Split-Vote Deadlock (`attempt == 1`)**:
   In a 4-voter set `[V0, V1, V2, V3]`, `V_i` is in-process (`0µs`) on `Node i` and remote (`~1ms` RTT) on `Node j != i`. On `attempt == 1` (`serialize_on_anchor = false`, `LOCK_PEER_ACQUIRE_TIMEOUT = 1s`), concurrent writers on Nodes `0..3` each immediately won their local voter (`1` grant < `3` quorum) and blocked inside the other 3 voters' `LockShard::acquire_lock_slow_path` for the full **1,000ms** peer timeout, freezing both writes and `Shared` GETs.
2. **Uncapped `250ms * attempt` Inter-Round Backoff**:
   In `crates/lock/src/distributed_lock.rs`, `LOCK_ACQUIRE_RETRY_INITIAL_BACKOFF = 250ms` was used for inter-round sleep (`250ms, 500ms, 750ms, 1000ms...`). While a commit holds the lock for only `~4–6ms`, losing writers slept hundreds of milliseconds between rounds, burning the `5s` budget and allowing continuous `Shared` GET/HEAD readers to starve writers during the gap.
3. **Reader/Writer Shared `Notify` Wakeup Theft & Fast-Path Race in `FastLock`**:
   In `crates/lock/src/fast_lock/optimized_notify.rs`, `wait_for_read()` and `wait_for_write()` shared a single `NOTIFY_POOL`. Calling `notify_writer()` (`notify_one()`) under mixed PUT+GET contention frequently woke a waiting `Shared` GET reader, which saw `writers_waiting > 0` in `try_acquire_shared_fast`, failed to acquire, and went back to sleep—swallowing the single-permit wakeup and stranding waiting writers until the `50–100ms` fallback timeout! Additionally, `acquire_lock_slow_path` checked `try_acquire_*_fast` *before* registering its `Notified` listener, leaving a race window if an unlock fired in between.
4. **Premature `hedge_timer` Breaking `anchor_serialized` & Offline `clients[0]` Bugs**:
   - In `acquire_lock_quorum_once_inner`, `hedge_interval = request.acquire_timeout / 4 = 500ms` fired while `clients[0]` (`V0`) was healthy and waiting in its `2,000ms` writer queue, fanning out to `V1` and re-creating cross-node split votes on contended retries.
   - When `clients[0]` was offline (`hard_failures = 1`) and `V1..V3` experienced transient contention, `hard_failures > 0` falsely classified the round as `UnrecoverableQuorum` (`QuorumNotReached` 503), and unserialized fallback to `V1..V3` caused 3-way split votes across the remaining 3 voters.
5. **Same-Node First-Round Stampede (`c=256`)**:
   Without initiator-local serialization, `16` concurrent writers for the same key on the same node all launched unserialized `4`-voter `attempt == 1` probes simultaneously (`64` RPCs per node per wave) and competed non-FIFO against older retrying writers.

---

## 4. Quantitative Before / After Benchmark Results

Benchmark harness: `crates/lock/tests/hot_key_contention_bench.rs` (`benchmark_four_node_hot_key_contention_matrix`, 4 nodes, 4 voters `V0..V3`, `0ms` local / `1ms` remote RTT, `K=4` hot keys with `45%` PUT [`2–4ms` rename], `8%` DELETE [2 locks], `47%` GET, `5,000ms` acquire timeout, `6s` steady window + `16` cold-key control workers). Raw logs are saved in:
- `subagent-reports/hotkey/baseline_lock_bench.log`
- `subagent-reports/hotkey/lever1_lock_bench.log`
- `subagent-reports/hotkey/lever1_plus_lever2_lock_bench.log`

### Table 4.1 — `c=128` Across 4 Nodes (`K=4` Hot Keys + Cold Control)

| Metric | Baseline (`b71942cf`) | Lever 1 Only (Vote/Backoff/Wakeup) | Lever 1 + Lever 2 (+ Local Queue) | Improvement (Baseline -> L1+L2) |
| :--- | ---: | ---: | ---: | ---: |
| **Hot Write Throughput** | `14.5 commits/s` | `152.8 commits/s` | **`179.2 commits/s`** | **`12.36x` higher** |
| **Hot Write Timeout Rate** | `47.59%` (`79/166`) | `0.00%` (`0/917`) | **`0.00%` (`0/1,075`)** | **`47.59% -> 0.00%`** |
| **Hot GET Timeout Rate** | `24.03%` (`31/129`) | `0.00%` (`0/762`) | **`0.00%` (`0/916`)** | **`24.03% -> 0.00%`** |
| **Hot GET Throughput / Wait P50** | `16.3 ops/s` / `1,012.19ms` | `127.0 ops/s` / `36.96ms` | **`152.7 ops/s` / `10.44ms`** | **`9.37x` QPS / `-99.0%` P50** |
| **PUT Commit Lock Wait P50 / P99** | `1,322.41ms` / `4,624.03ms` | `193.32ms` / `3,525.56ms` | **`274.26ms` / `2,465.38ms`** | **`-79.3%` P50 / `-46.7%` P99** |
| **PUT Commit Lock Hold P50 / P99** | `4.93ms` / `6.84ms` | `5.25ms` / `6.66ms` | **`5.23ms` / `6.60ms`** | Unchanged (`~5.2ms`) |
| **PUT Held Rename P50 / P99** | `3.66ms` / `5.66ms` | `3.94ms` / `5.34ms` | **`3.92ms` / `5.29ms`** | Unchanged (`~3.9ms`) |
| **PUT Vote RPCs / Commit (mean / P50)** | `7.47` (`P50=8`) | `6.86` (`P50=8`) | **`4.21` (`P50=4`)** | **`-43.6%` (`P50: 8 -> 4`)** |
| **Cluster Hot Write RPCs / OK Commit** | `~28.8` (`2,503 / 87`) | `7.45` (`6,828 / 917`) | **`4.80` (`5,157 / 1,075`)** | **`6.0x` fewer RPCs/commit** |
| **Cold Non-Hot Control (`contended=false`)** | `ok=10,228`, `wait P50=3.53ms`, `4.00 RPCs` | `ok=10,125`, `wait P50=2.67ms`, `4.00 RPCs` | **`ok=10,163`, `wait P50=2.66ms`, `4.00 RPCs`** | **`0` contended, `-24.6%` wait** |

### Table 4.2 — `c=256` Across 4 Nodes (`K=4` Hot Keys + Cold Control)

| Metric | Baseline (`b71942cf`) | Lever 1 Only (Vote/Backoff/Wakeup) | Lever 1 + Lever 2 (+ Local Queue) | Improvement (Baseline -> L1+L2) |
| :--- | ---: | ---: | ---: | ---: |
| **Hot Write Throughput** | `16.3 commits/s` | `125.7 commits/s` | **`299.2 commits/s`** | **`18.36x` higher (`2.38x` vs L1)** |
| **Hot Write Timeout Rate** | `67.87%` (`207/305`) | `11.40%` (`97/851`) | **`0.00%` (`0/1,795`)** | **`67.87% -> 0.00%`** |
| **Hot GET Timeout Rate** | `50.97%` (`132/259`) | `2.08%` (`16/771`) | **`0.00%` (`0/1,607`)** | **`50.97% -> 0.00%`** |
| **Hot GET Throughput / Wait P50** | `21.2 ops/s` / `1,010.81ms` | `125.8 ops/s` / `61.10ms` | **`267.8 ops/s` / `11.94ms`** | **`12.63x` QPS / `-98.8%` P50** |
| **PUT Commit Lock Wait P50 / P99 / Max** | `1,433.60ms` / `4,480.20ms` / `4,927.12ms` | `282.36ms` / `4,718.85ms` / `4,821.54ms` | **`833.91ms` / `2,060.70ms` / `2,364.67ms`** | **`-54.0%` P99 (`-56.3%` vs L1)** |
| **PUT Commit Lock Hold P50 / P99** | `4.95ms` / `6.88ms` | `5.26ms` / `6.67ms` | **`5.27ms` / `6.71ms`** | Unchanged (`~5.3ms`) |
| **PUT Held Rename P50 / P99** | `3.67ms` / `5.71ms` | `3.95ms` / `5.36ms` | **`3.95ms` / `5.38ms`** | Unchanged (`~3.95ms`) |
| **PUT Vote RPCs / Commit (mean / P50)** | `7.34` (`P50=8`) | `7.13` (`P50=8`) | **`4.09` (`P50=4`)** | **`-44.3%` (`P50: 8 -> 4`)** |
| **Cluster Hot Write RPCs / OK Commit** | `~57.6` (`5,647 / 98`) | `8.97` (`6,766 / 754`) | **`4.67` (`8,388 / 1,795`)** | **`12.3x` fewer RPCs/commit** |
| **Cold Non-Hot Control (`contended=false`)** | `ok=10,228`, `wait P50=3.52ms`, `4.00 RPCs` | `ok=10,100`, `wait P50=2.68ms`, `4.00 RPCs` | **`ok=10,154`, `wait P50=2.68ms`, `4.00 RPCs`** | **`0/10,154` contended, `0` timeouts** |

---

## 5. `SetDisks::put_object` Critical-Section Stage-Timer Trace (`ecstore`)

Captured from real 4-voter `DistErasure` `SetDisks::put_object` + `delete_object` + `get_object_info` execution with `clients[0]` (`V0`) offline (`subagent-reports/hotkey/ecstore_hot_key_commit_tests.log`):

| Stage / Metric (`SetDisks::put_object`) | Samples | Mean | P50 | P99 | Share of Critical Section |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `commit_lock_wait_ms[hot, contended=true]` | `16` | `679.023ms` | `778.755ms` | `1,114.783ms` | Outside hold (queue + quorum wait) |
| `commit_lock_wait_ms[cold, contended=false]` | `13` | `7.826ms` | `8.287ms` | `11.577ms` | Outside hold (1-RTT cold path w/ V0 offline) |
| `vote_rpcs_per_commit[hot, contended=true]` | `16` | `5.000` | `4.000` | `8.000` | `4` RPCs (`V0` fail -> `V1` anchor -> `V2,V3`) |
| `vote_rpcs_per_commit[cold, contended=false]` | `13` | `4.000` | `4.000` | `4.000` | Exact `4` parallel RPCs (`3/4` quorum) |
| `stage[namespace_lock_acquired_to_commit_ready]` | `29` | `0.056ms` | `0.058ms` | `0.259ms` | `0.18%` of P50 hold |
| `  └─ stage[ready_precondition_and_timestamp]` | `29` | `0.004ms` | `0.004ms` | `0.011ms` | `0.01%` of P50 hold |
| `stage[namespace_lock_held_pre_rename_prepare]` | `29` | `0.031ms` | `0.033ms` | `0.109ms` | `0.10%` of P50 hold |
| `stage[namespace_lock_held_rename]` | `29` | `107.622ms` | `30.535ms` | `280.088ms` | **`92.8%–95.3%` of lock hold** |
| `stage[namespace_lock_held_post_rename]` | `29` | `0.035ms` | `0.033ms` | `0.102ms` | `0.10%` of P50 hold |
| `stage[namespace_lock_held]` (total hold) | `29` | `126.209ms` | `32.889ms` | `283.139ms` | `100%` |

---

## 6. Code Changes & File Locations

1. **Bounded Hot-Key Commit Telemetry (`crates/io-metrics`)**:
   - `crates/io-metrics/src/lock_metrics.rs` & `crates/io-metrics/src/lib.rs`: Added `record_commit_lock_wait`, `record_commit_lock_hold`, `record_commit_lock_held_rename`, `record_commit_vote_rpcs`, `record_commit_lock_local_queue_rejected`, and `record_commit_lock_local_queue_canceled` + unit tests.
2. **Distributed Quorum Contention, Sequential Anchor Cascade & `FastLock` Wakeup Fixes (`crates/lock`)**:
   - `crates/lock/src/types.rs`, `crates/lock/src/lib.rs`, `crates/lock/src/namespace/mod.rs`: Added `LockAcquireStats`, `NamespaceLockWrapper::is_multi_voter_distributed()`, and `get_write_lock_with_contended_hint`.
   - `crates/lock/src/distributed_lock.rs`:
     - Bounded jittered inter-round contention backoff (`5ms * attempt`, capped at `25ms`, `±25%` jitter).
     - Bounded `15ms` round-1 optimistic Exclusive probe timeout on non-publication object keys (`DEFAULT_LOCK_PEER_EXCLUSIVE_PROBE_TIMEOUT_MS = 15`, preserving `1s` for `TABLE_BUCKET_PUBLICATION_LOCK_PATH`).
     - Fixed `anchor_serialized` `hedge_timer` (`quorum_timeout` for local anchor; `request.acquire_timeout + 50ms` for remote anchor) and added `LOCK_ANCHOR_POST_GRANT_HEDGE_INTERVAL = 50ms` post-anchor fan-out.
     - Added Sequential Anchor Cascade + `peer_unavailable_failures` quorum accounting when `clients[0]` is offline/unreachable so healthy majority voters (`3/4`, `2/3`) form quorum cleanly in sub-second latency without 3-way split voting.
   - `crates/lock/src/fast_lock/{optimized_notify.rs,shard.rs,guard.rs,manager.rs,publication.rs,mod.rs}`:
     - Split `NOTIFY_POOL` into dedicated `READER_NOTIFY_POOL` and `WRITER_NOTIFY_POOL` so waiting `Shared` readers never steal `notify_writer()` single-waiter wakeups.
     - Added `wait_for_read_unless` / `wait_for_write_unless` to close the fast-check-to-listener-registration race in `LockShard::acquire_lock_slow_path`.
3. **Bounded, Cancellable Per-Object Initiator `CommitLockWaitQueue` & Commit Metrics Wiring (`crates/ecstore`)**:
   - `crates/ecstore/src/set_disk/mod.rs`:
     - Added 64-shard `CommitLockWaitQueue`, `CommitWaitSlotGuard` (cancellation-safe cleanup + metric emission + zero-leak pruning when `in_flight == 0`), and `LocalCommitQueueGuard` stored after `NamespaceLockGuard` in `ObjectLockDiagGuard` so distributed unlock initiates before waking the next local queued writer.
     - Wired `acquire_write_lock_with_local_queue` into both `acquire_write_lock_diag` and `acquire_write_lock_diag_with_pending_hook`, preserving `deadline = Instant::now() + acquire_timeout` across local queue wait and distributed quorum acquisition.
   - `crates/ecstore/src/set_disk/ops/object.rs` & `crates/ecstore/src/set_disk/ops/multipart.rs`:
     - Wired `record_commit_lock_held_rename` and `record_commit_vote_rpcs` on `put_object_commit`, `delete_object` (summing object lock + delete-transaction lock vote RPCs), and `complete_multipart_upload_commit`.

---

## 7. Safety Invariant Verification & Test Logs

| Safety Invariant / Requirement | Verification Test | Status |
| :--- | :--- | :---: |
| Bounded metric labels & emission | `crates/io-metrics/src/lock_metrics.rs`: `record_helpers_emit_their_metrics` (`11 passed`) | PASS |
| Preferred voter (`clients[0]`) offline sub-second quorum (`rustfs-lock`) | `crates/lock/tests/hot_key_contention_bench.rs`: `preferred_anchor_voter_offline_forms_quorum_sub_second` | PASS |
| 4-Node `c=128` & `c=256` hot-key + cold control benchmark | `crates/lock/tests/hot_key_contention_bench.rs`: `benchmark_four_node_hot_key_contention_matrix` | PASS |
| Version ordering, `mod_time` monotonicity & independent quorum auth | `crates/ecstore/src/set_disk/hot_key_commit_tests.rs`: `queued_hot_key_puts_preserve_version_ordering_mod_time_monotonicity_and_independent_quorum_auth` | PASS |
| Concurrent queued `If-None-Match: *` and `If-Match: <etag>` CAS accuracy | `crates/ecstore/src/set_disk/hot_key_commit_tests.rs`: `concurrent_queued_if_none_match_and_if_match_writes_enforce_exact_single_winner` | PASS |
| Mid-wait cancellation, next-writer wakeup, late voter grant cleanup & zero map leak | `crates/ecstore/src/set_disk/hot_key_commit_tests.rs`: `mid_wait_cancellation_wakes_next_writer_cleans_late_grants_and_leaks_zero_entries` | PASS |
| Original request deadline preservation & `MAX_WAITERS` overflow cap | `crates/ecstore/src/set_disk/hot_key_commit_tests.rs`: `bounded_local_commit_queue_enforces_original_deadline_and_max_waiters_cap` | PASS |
| `SetDisks` `clients[0]` offline hot PUT/DELETE/GET + cold control + stage trace | `crates/ecstore/src/set_disk/hot_key_commit_tests.rs`: `preferred_voter_offline_set_disks_hot_and_cold_control_commits_and_stage_trace` | PASS |
| Full `rustfs-lock` + `rustfs-io-metrics` + `rustfs-ecstore` lock regressions | `subagent-reports/hotkey/regression_tests.log` | PASS |

Saved log artifacts in `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/subagent-reports/hotkey/`:
- `baseline_lock_bench.log`
- `lever1_lock_bench.log`
- `lever1_plus_lever2_lock_bench.log`
- `ecstore_hot_key_commit_tests.log`
- `regression_tests.log`

---

## 8. Runtime Tuning & Rollback Environment Variables

Every optimization can be tuned or rolled back to legacy behavior via environment variables without code changes:

| Environment Variable | Default | Rollback / Legacy Value | Purpose |
| :--- | :--- | :--- | :--- |
| `RUSTFS_COMMIT_LOCK_LOCAL_QUEUE_ENABLE` | `true` | `false` | Enables/disables the `SetDisks` per-object local commit wait queue (Lever 2). |
| `RUSTFS_COMMIT_LOCK_LOCAL_QUEUE_MAX_WAITERS` | `512` | e.g. `128`..`2048` | Caps max pending local waiters per object key before fast-failing with timeout (`SlowDown`). |
| `RUSTFS_LOCK_EXCLUSIVE_PROBE_TIMEOUT_MS` | `15` | `0` (restores `1000ms`) | Bounds round-1 optimistic parallel `Exclusive` voter wait before rolling back split votes. |
| `RUSTFS_LOCK_ACQUIRE_RETRY_INITIAL_BACKOFF_MS` | `5` | `250` | Initial inter-round contention retry backoff in `DistributedLock`. |
| `RUSTFS_LOCK_ACQUIRE_RETRY_MAX_BACKOFF_MS` | `25` | `5000` | Maximum cap on inter-round contention retry backoff in `DistributedLock`. |
