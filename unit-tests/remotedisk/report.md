# Section 二.1 Remediation Report — `RemoteDisk` Peer & Drive Progress State Machine

- **Branch**: `feat/remotedisk` (worktree `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/worktrees/remotedisk`, based on `b71942cf2609642d1656bd5106b28037ff25fcac`)
- **Commit**: `4ab6a1c4c4ab20d54aa947662377fe6baf958849`
- **Reference Model**: `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/repos/DST/crates/rustfs-dst-sim/src/peer_health.rs` (`DST#22`)
- **Pre-fix failure log**: `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/subagent-reports/remotedisk/pre-fix-test-failure.log`
- **Post-fix pass log**: `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/subagent-reports/remotedisk/post-fix-test-pass.log`

---

## 1. Root Cause Analysis

Under mixed I/O or partial drive degradation, the previous `RemoteDisk` and `DiskHealthTracker` timeout accounting suffered from six compounding defects that escalated localized tail latency or single-drive stalls into synthetic peer-wide 503 quorum losses:

1. **Unconditional host-timeout recording on sibling-drive progress (`remote_disk.rs`)**:
   - In `execute_with_timeout_for_op_and_health_action`, when an operation timed out and `drive_stalled` was true, `record_host_disk_timeout(&self.addr, ...)` was invoked **even when `host_stalled` was `false`** (i.e. a healthy sibling drive on the same peer had completed RPCs after dispatch). Two slow drives on a 4-drive peer therefore tripped `HOST_TIMEOUT_MIN_DISTINCT_DISKS` (`2`) and fast-failed the remaining 2 healthy drives on that host for 5s (`HOST_TIMEOUT_DEGRADATION_TTL`).
2. **Global cross-peer mutex serialization & split-lock TOCTOU race (`remote_disk.rs`)**:
   - `HOST_RPC_PROGRESS` and `HOST_TIMEOUT_DEGRADATION` were two separate process-global `Mutex<HashMap<String, ...>>` maps locked on every RPC across all peers.
   - Because `host_completed_ops(&addr)` and `record_host_disk_timeout(&addr, ...)` acquired different locks sequentially, a concurrent `record_host_rpc_success(&addr)` arriving between the progress read and timeout insertion cleared degradation first and then had stale timeouts inserted right back on top of it.
   - The same split-lock TOCTOU existed at the drive level in `DiskHealthTracker::mark_failure_unless_progressed` and `record_operation_success` (`disk_store.rs`), where `completed_ops()` and `runtime_state()` were checked outside `transition_lock` (reproduced live on ARM64 in `pre-fix-test-failure.log`: `false_drive_suspects=1`).
3. **Conflated drive-success vs. host-success & passive TCP liveness (`remote_disk.rs`, `disk_store.rs`)**:
   - Only `Ok(_)` advanced drive/host progress. Definitive remote drive domain replies (`FileNotFound` on S3 HEAD / new-object PUT metadata reads, `ConditionalDeleteConflict`, etc.) and definitive remote host RPC replies (`DiskFull`, `FaultyDisk`, `UnsupportedDisk`, etc.) recorded zero progress, causing active peers/drives serving 404 metadata reads to appear completely stalled.
   - Conversely, `monitor_remote_disk_health` treated bare kernel `TcpStream::connect` handshakes (`perform_connectivity_check`) as `record_operation_success`, promoting `Suspect` drives back to `Online` and incrementing `completed_ops` even when the remote process was frozen (`SIGSTOP`) behind a non-full kernel listen backlog.
   - `execute_peer_batch_with_timeout` (`rename_data_batch` stream startup) called `self.health.record_operation_success` on the peer's representative drive as soon as gRPC response headers arrived — prematurely promoting a `Suspect` representative drive to `Online` before any per-disk batch item executed.
4. **Missing host-timeout accounting on `execute_read_with_retry` deadline expiry (`remote_disk.rs`)**:
   - `read_version` / `read_xl` / `list_dir` run attempt 0 under `FailureHealthAction::IgnoreFailure` with the full deadline budget. When a `SIGSTOP`'d peer hung for the full deadline, `execute_read_with_retry` marked the drive `Suspect` (`read_operation_deadline`) without recording the stalled endpoint in host timeout correlation, failing to engage fast-fail across sibling drives on genuinely hung hosts.
5. **Stale pre-recovery requests knocking back `Returning` drives & re-degrading recovered hosts (`remote_disk.rs`, `disk_store.rs`)**:
   - `monitor_remote_disk_recovery` called `clear_host_timeout_degradation(&addr)` without advancing host RPC progress, and `DiskHealthTracker::mark_recovery_success` only called `log_success()` (`completed_ops += 1`) when `became_online == true` (skipping `Offline -> Returning`). Pre-outage in-flight requests timing out after the first recovery probe saw unchanged drive and host progress counters, knocking `Returning` drives back to `Offline`, evicting the recovered gRPC channel, and re-degrading the recovered host.
6. **Premature host-progress snapshot for delayed metadata hedges (`metadata_read.rs`)**:
   - `read_metadata_early_stop` snapshotted `fanout_host_progress` for all slots before spawning initial quorum tasks, so bounded-fanout hedge tasks spawned 100ms later compared against stale pre-hedge host progress rather than host progress at actual hedge dispatch time.

---

## 2. Summary of Code Changes

### 2.1 `crates/ecstore/src/disk/disk_store.rs`
- **`is_drive_domain_error_progress(err: &DiskError) -> bool`**:
  - Explicitly classifies definitive drive domain replies proving the target drive executed the operation (`FileNotFound`, `FileVersionNotFound`, `PathNotFound`, `VolumeNotFound`, `VolumeExists`, `VolumeNotEmpty`, `IsNotRegular`, `FileNameTooLong`, `InvalidPath`, `MethodNotAllowed`, `ConditionalDeleteConflict`, `MaxVersionsExceeded`, `NoHealRequired`).
- **`DiskHealthTracker::mark_failure_transition_unless_progressed` & `mark_failure_unless_progressed`**:
  - Verifies `self.completed_ops() > completed_before` **inside** `self.transition_lock` in the same critical section that transitions `Online -> Suspect` or `Suspect/Returning -> Offline`, eliminating the drive-level TOCTOU window.
- **`DiskHealthTracker::mark_recovery_success_locked` & `record_operation_success`**:
  - Synchronizes `record_operation_success` under `self.transition_lock` and unconditionally calls `self.log_success()` on every successful recovery probe (including `Offline -> Returning` and `Returning -> Returning`), protecting `Returning` drives from stale pre-outage timeouts while preserving the multi-probe `Returning -> Online` readiness threshold.
- **`DiskHealthTracker::record_domain_progress` & `record_connectivity_liveness`**:
  - `record_domain_progress` increments `completed_ops` under `transition_lock` for non-faulty handles without prematurely promoting `Suspect` handles to `Online`.
  - `record_connectivity_liveness` refreshes `last_success` only when already `Online`, never advancing `completed_ops` or promoting `Suspect`/`Returning`/`Offline` handles on bare TCP handshakes.
- **`LocalDiskWrapper::track_admitted_disk_operation`**:
  - Credits `record_domain_progress()` on definitive domain error replies.

### 2.2 `crates/ecstore/src/cluster/rpc/remote_disk.rs`
- **`is_drive_operation_progress` & `is_host_rpc_progress`**:
  - Separates drive-level progress (`Ok(_)` + `is_drive_domain_error_progress`) from host-level RPC progress (`is_drive_operation_progress` + peer-answered drive-unavailable/unsupported replies: `FaultyDisk`, `DiskNotFound`, `UnformattedDisk`, `DiskFull`, `GuardedDeleteUnsupported`, `UnsupportedDisk`, `DeleteRecoveryWorkLimit`), strictly excluding `Timeout`, `FaultyRemoteDisk`, `RemoteClientUnavailable`, `DiskOngoingReq`, `Unexpected`, `FileCorrupt`, and `Io(_)`.
- **`PeerHealthState` & `PEER_HEALTH_REGISTRY` (`peer_health_for_addr`)**:
  - Replaces process-global `HOST_RPC_PROGRESS` and `HOST_TIMEOUT_DEGRADATION` hot-path locks with a per-peer `Arc<PeerHealthState>` looked up once in `RemoteDisk::new` and cached on `RemoteDisk::peer_health`.
  - Dispatch snapshots (`dispatch_progress()`) and healthy fast-fail checks (`should_fast_fail_bypass()` / `is_degraded()` via `degraded_flag: AtomicBool`) are lock-free `Acquire` loads with zero global map lookups.
  - `record_success()` and `record_timeout_if_stalled(endpoint, progress_before)` synchronize on the same per-peer `Mutex<PeerTimeoutInner>`: `record_success` atomically increments `progress` (publishing `progress_atomic` with `Release`) and clears `timed_out_endpoints`, `degraded_until`, `last_probe_allowed`, and `degraded_flag`; `record_timeout_if_stalled` checks `inner.progress > progress_before` inside the same mutex and suppresses timeout correlation when the host progressed.
- **`execute_with_timeout_for_op_and_health_action`, `record_operation_timeout_if_stalled`, `handle_network_like_error`, `mark_faulty_unless_progressed`**:
  - Uses `record_operation_outcome_progress` on completion (`peer_health.record_success()` committed before drive health update).
  - On timeout with `MarkFailure`, calls `mark_faulty_unless_progressed` first; only if the target drive itself stalled does it call `peer_health.record_timeout_if_stalled`, and only evicts the shared gRPC connection when `state_changed && host_stalled`.
- **`execute_read_with_retry`**:
  - Snapshots both `drive_completed_before` and `host_completed_before` before the retry loop and routes all deadline-expiry exits (`attempt_timeout.is_zero()`, `Instant::now() >= deadline`, and backoff timeout) through `record_operation_timeout_if_stalled(..., evict_connection = false)`.
- **`execute_peer_batch_with_timeout`**:
  - Calls `record_host_only_outcome_progress(&operation_result)` so server-streaming batch response headers record host RPC progress without touching `self.health` on the representative drive.
- **`monitor_remote_disk_health`, `monitor_remote_disk_recovery`, `probe_quorum_recovery_if_faulty`**:
  - `monitor_remote_disk_health` calls `health.record_connectivity_liveness()`.
  - `monitor_remote_disk_recovery` and `probe_quorum_recovery_if_faulty` call `peer_health.record_success()` upon authenticated `disk_info` probe success.
- **`rename_data_observed`**:
  - Returns internal `DiskError::DiskOngoingReq` when `before_rename_dispatch` expires locally before transport dispatch (mapping back to `DiskError::DiskNotFound` after `execute_with_timeout_for_op`), preventing pre-dispatch local deadline expiry from falsely counting as remote host RPC progress.

### 2.3 `crates/ecstore/src/set_disk/core/metadata_read.rs` & `io_primitives.rs`
- **`SetDisks::read_metadata_early_stop` (`metadata_read.rs`)**:
  - Replaces upfront `Vec<u64>` snapshot with `fanout_host_progress: Vec<Option<u64>>` populated inside `spawn_read_version` at the exact instant each disk (including delayed 100ms bounded-fanout hedges) is dispatched.
- **`SetDisks::finish_batch_slot` (`io_primitives.rs`)**:
  - Calls `remote.record_operation_outcome_progress(&result)` for each completed `rename_data_batch` slot on its own `RemoteDisk` handle.

---

## 3. Fault Timelines & Before/After Layer Comparison

### Timeline A — Sibling Disk Progress on 4-Drive Peer (`兄弟盘进展`)
1. `t=0ms`: `d0` and `d1` dispatch writes (`drive_before=0, host_before=0`).
2. `t=5ms`: Healthy sibling `d2` completes `read_all -> Ok(())` (`peer_health.progress: 0 -> 1`).
3. `t=25ms`: `d0` and `d1` time out.
   - **Pre-fix**: `record_host_disk_timeout` ran unconditionally for `d0` and `d1` -> `is_host_timeout_degraded = true` -> healthy `d2` and `d3` rejected with `Err(Timeout)` (`healthy_drives_rejected=2`), and `d0`'s second write was short-circuited at the host layer before drive isolation could move `d0` to `Offline`.
   - **Post-fix**: `d0` and `d1` transition to `Suspect` (and `d0` reaches `Offline` / `FaultyDisk` on sustained stall), while `peer_health.record_timeout_if_stalled` sees `progress (1) > 0` -> `host_degraded = false`, `channel_cached = true`, `healthy_drives_rejected = 0`.

### Timeline B — Stale Pre-Recovery Requests (`恢复前入场的旧请求`)
1. `t=0ms`: `stale_d0`, `stale_d2`, `stale_d3` dispatch (`host_before=0, d0_before=0`).
2. `t=2ms`: Outage puts `d0` into `Offline` and Peer into `degraded`.
3. `t=6ms`: `monitor_remote_disk_recovery` completes 1st `disk_info` RPC probe (`d0: Offline -> Returning`) and caches a fresh gRPC channel.
4. `t=250ms`: `stale_d0`, `stale_d2`, `stale_d3`, and metadata stragglers (`d0`, `d1`) time out.
   - **Pre-fix**: Recovery neither incremented `host_completed_ops` nor `d0.completed_ops` (since `Returning != Online`). `stale_d0` knocked `d0` from `Returning` back to `Offline`, evicted the recovered channel (`channel_cached=false`), re-degraded the host (`host_degraded=true`), and rejected `d1` (`Err(Timeout)`).
   - **Post-fix**: Recovery probe incremented both `peer_health.progress` and `d0.completed_ops` under their respective locks -> `d0` stays `Returning`, `host_degraded = false`, `channel_cached = true`, `d1` succeeds (`Ok(())`).

### Diagnostic Metrics Summary (`pre-fix-test-failure.log` vs `post-fix-test-pass.log`)

| Scenario | Layer / Metric | Pre-Fix (`b71942cf`) | Post-Fix (`feat/remotedisk`) |
|---|---|---|---|
| Sibling disk progress (`sibling_progress`) | `d0_state` / `d0_rejected` | `Suspect` / `Err(Timeout)` (host-blocked) | `Offline` / `Err(FaultyDisk)` (drive-isolated) |
| Sibling disk progress (`sibling_progress`) | `host_degraded` / `healthy_drives_rejected` | `true` / `2` (`d2`,`d3` rejected!) | `false` / `0` (`d2`,`d3` healthy) |
| Same-disk & domain reply (`same_disk_progress`) | `d0_state` / `channel_cached` / `host_degraded` | `Suspect` / `false` / `true` | `Online` / `true` / `false` |
| Two independent peers (`two_peers`) | `peer_a_degraded` / `a2_closure_ran` / `peer_b_degraded` | `false` / `true` (missed fast-fail) / `false` | `true` / `false` (fast-failed) / `false` |
| Passive TCP vs whole-host probe (`single_vs_whole_host`) | `state_after_tcp_only` / `completed_after_tcp` | `Online` / `2` (TCP false recovery) | `Suspect` / `0` (requires `disk_info`) |
| Passive TCP vs whole-host probe (`single_vs_whole_host`) | `probe_recovered` / `degraded_after_probe` / `d3_after_probe` | `false` / `true` / `Err(Timeout)` | `true` / `false` / `Ok(())` |
| Stale pre-recovery requests (`stale_pre_recovery`) | `d0_state` / `host_degraded` / `channel_cached` / `d1_probe` | `Offline` / `true` / `false` / `Err(Timeout)` | `Returning` / `false` / `true` / `Ok(())` |
| Peer batch stream headers (`peer_batch_headers`) | `rep_state_after_headers` / `rep_completed_after` | `Online` / `1` (premature drive recovery) | `Suspect` / `0` (`host_completed=1` only) |
| Concurrent TOCTOU (`toctou_linearizability`) | `false_host_degradations` / `false_drive_suspects` | `0` / `1` (live race hit) | `0` / `0` (linearizable) |

---

## 4. Regression & Module Test Results

All suites executed with:
`CARGO_HTTP_PROXY=http://127.0.0.1:7897 CARGO_BUILD_JOBS=4 CARGO_TARGET_DIR=/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/build-targets/remotedisk`

- `peer_drive_progress_regression_*`: **8 passed, 0 failed**
- `cluster::rpc::remote_disk::tests::*`: **198 passed, 0 failed**
- `disk::disk_store::tests::*`: **89 passed, 0 failed**
- `metadata_read`: **17 passed, 0 failed**
- `rename_batch` & `early_stop`: **59 passed, 0 failed**

---

## 5. Rollback Procedure

All changes are self-contained in a single atomic commit on `feat/remotedisk` with no wire-protocol, on-disk format, or configuration schema changes. To roll back cleanly:

```bash
git revert 4ab6a1c4c4ab20d54aa947662377fe6baf958849
```
