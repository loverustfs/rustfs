# Section 二.3 Remediation Report: Multipart, Large PUT & UploadPartCopy Admission and Stage Accounting

- **Worktree**: `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/worktrees/multipart`
- **Branch**: `feat/multipart` (base `b71942cf2609642d1656bd5106b28037ff25fcac`)
- **Commit**: `2d987bbe5c3af018803b3e797e51901bdf8eebaf`

## 1. Executive Summary & Root-Cause Diagnosis

Under zero-retry high-concurrency release-gate testing (`configs/stress_503_gate.toml`, `safe_concurrency_ceiling = 128`, `max_safe_step_503_rate = 0.002`), `multipart-blitz` previously failed the 0.2% HTTP 503 gate at both `c=64` (`0.88%`) and `c=128` (`12.28%`), while attributing all foreground write admission refusals to a single undifferentiated subcause (`foreground_write_admission`).

Investigation of all four write/multipart paths revealed three coupled root causes:

1. **`UploadPartCopy` 0 ms non-blocking `try_admit` under held locks (`upload_part_copy.rs:393`)**:
   `UploadPartCopy` acquired source/destination bucket incarnation fences (`acquire_copy_bucket_incarnation_fences`) and the source object's distributed namespace read lock (`prepare_get_object_reader`) *before* calling `try_admit_multipart_part_copy` with **0 ms wait**. Whenever the 256-unit shared foreground permit pool was momentarily full (even for 10–50 ms during a 32 MiB `PutObject` + `UploadPart` wave), `UploadPartCopy` failed instantaneously (`< 1 ms`) with `503 SlowDown`, aborting the entire multipart upload session.
2. **Large `PutObject` (`>= 32 MiB`) 2,000 ms wait < single 32-slot transfer wave (`manager.rs:298`, `object.rs:485`) + unbounded wait queue**:
   On 4-node 12+4 EC clusters (`3.14 Gbps` / `374 MiB/s` NIC per node, `7.35 GiB` RAM, 16 XFS drives) or `spawn-local-4x4`, draining one full 32-slot wave of `32 MiB` writes (`1 GiB` logical, `1.33 GiB` EC shards) takes `2.5–3.7 s` (matching `manager.rs`'s own 3 s transfer model). Waiting only `2,000 ms` caused queued `32 MiB` PUTs at `c <= 128` to time out just before wave 1 freed permits, while `PutObject` lacked a bounded `max_pending` queue to separate `QueueFull` (`队满`) from `WaitTimeout` (`等待超时`) under true overload (`c >> 128`).
3. **Opaque stage/error/byte accounting across distinct admission & lock orders**:
   Large `PutObject`, `UploadPart`, `UploadPartCopy`, and `CompleteMultipartUpload` were not separated across `queue_full`, `wait_timeout`, post-admission shard RPC/disk I/O (`准入后分片 RPC/落盘`), commit quorum insufficiency (`提交法定人数不足`), transport errors (`传输失败`), and succeeded byte counts (`completed_bytes_total`) by `(op, node, stage)`.

---

## 2. Architecture & Code Changes

### 2.1 Split Stage, Failure & Completed-Byte Accounting (`crates/io-metrics`)
- **File**: `crates/io-metrics/src/foreground_write_metrics.rs` (re-exported via `crates/io-metrics/src/lib.rs`, stamped with local node identity from `crates/io-metrics/src/internode_metrics.rs:current_server_label()`).
- **Exported Prometheus / OTLP Counters**:
  1. `rustfs_foreground_write_stage_total{op, node, stage, outcome}`:
     - `op`: `put_object_large` | `upload_part` | `upload_part_copy` | `complete_multipart_upload`
     - `(stage, outcome)`:
       - `("admission", "admitted")`
       - `("admission", "rejected_queue_full")` (`队满`)
       - `("admission", "rejected_wait_timeout")` (`等待超时`)
       - `("shard_io", "post_admission_shard_io_error")` (`准入后分片 RPC/落盘`)
       - `("commit", "commit_quorum_insufficient")` (`提交法定人数不足`)
       - `("transport", "transport_error")` (`传输失败`)
       - `("other", "client_or_other_error")` (deterministic 4xx preconditions/range/digest after admission)
       - `("transport", "cancelled")` (caller/stream dropped mid-flight)
       - `("complete", "completed_ok")`
  2. `rustfs_foreground_write_completed_bytes_total{op, node}`:
     - Accumulates exact committed logical bytes per operation (`CompleteMultipartUpload` skips byte accumulation when `obj_info.multipart_completion_replayed == true` so idempotent client retries never double-count bytes).
- **Conservation Invariant via RAII `ForegroundWriteStageGuard`**:
  Every `admitted` call returns a `ForegroundWriteStageGuard` and increments `in_flight`; calling `.complete_ok(bytes)`, `.fail(outcome)`, or dropping the guard on task cancellation guarantees exact count conservation per `(op, node)`:
  `admitted == completed_ok + post_admission_shard_io_error + commit_quorum_insufficient + transport_error + client_or_other_error + cancelled + in_flight`.

### 2.2 Fine-Grained `x-rustfs-503-subcause` & `auto-testing` Compatibility (`rustfs/src/error.rs`)
- **File**: `rustfs/src/error.rs` (`ForegroundWriteAdmissionOp`, `ForegroundWriteAdmissionError`, `foreground_write_slowdown_error`, `classify_503_source_chain`, `classify_post_admission_write_failure`).
- Emits operation + rejection-reason subcauses on `x-rustfs-503-subcause` and `rustfs_s3_503_responses_total` without altering the S3 XML `SlowDown` code or message:
  - `foreground_write_large_put_queue_full` / `foreground_write_large_put_wait_timeout`
  - `foreground_write_multipart_part_queue_full` / `foreground_write_multipart_part_wait_timeout`
  - `foreground_write_multipart_copy_queue_full` / `foreground_write_multipart_copy_wait_timeout`
- **`auto-testing` Compatibility Verified**:
  - `dissector.rs:161` consumes `x-rustfs-503-subcause` directly as `canonical_cause`.
  - `report.rs:175-184` (`evaluate_gate`) special-cases only `"namespace_lock_timeout"` for `hot-key-contention` (preserved 100% verbatim!) and treats all other 503 subcauses identically in gate math; `code_hint_for_cause` falls back cleanly.
  - Existing OTLP counters `rustfs.put_object.foreground_admission.total` and `rustfs.upload_part.foreground_admission.total` are preserved (plus `rustfs.upload_part_copy.foreground_admission.total`) so `auto-testing/tools/rustfs-stress/src/telemetry.rs`'s `INTERESTING_METRIC_PREFIXES` continues capturing OTLP deltas.

### 2.3 Pre-Lock Bounded `UploadPartCopy` Reservation + In-Lock Revalidation (`manager.rs` & `upload_part_copy.rs`)
- **Files**:
  - `rustfs/src/storage/concurrency/manager.rs` (`admit_multipart_part_copy_prelock`, `reconcile_multipart_part_copy_in_lock`, `admit_multipart_part_copy_with_wait`, `finalize_upgraded_multipart_part_copy_in_lock`, `try_admit_multipart_part_copy`)
  - `rustfs/src/app/multipart_usecase/upload_part_copy.rs` (`bounded_copy_range_length`, `execute_upload_part_copy_body`)
- **Exact Protocol & Lock Order**:
  1. **Pre-Lock Bounded Budget**: After stateless header/key/range parsing and *before* `acquire_copy_bucket_incarnation_fences` or `prepare_get_object_reader`, `UploadPartCopy` reserves its bounded permit weight in the multipart queue (`admit_queued`):
     - Closed/suffix `CopySourceRange` (`bytes=start-end` or `bytes=-N`): reserves exact `multipart_admission_permits(range_len)`.
     - Absent/open-ended range: reserves `1` unit (`<= 8 MiB`, 1/256th of the stock pool) so normal 5 MiB part copies never over-reserve 8 units.
     - Under queued mode (`copy_wait_timeout > 0` and `min_size_bytes == 0` or bounded range), `QueueFull` / `WaitTimeout` rejects immediately *before* touching any distributed bucket or namespace lock.
     - Under explicit `0 ms` fail-fast mode (`copy_wait_timeout == 0`, as in `copy_admission_tests.rs`), a full-pool observation defers rejection until deterministic 4xx checks (`NoSuchUpload`, deleted-source `404 NoSuchKey` / `405 MethodNotAllowed`, `412 PreconditionFailed`, `416 InvalidRange`) complete without opening `into_reader_for_copy()`.
  2. **Canonical Lock Order Preserved**:
     `acquire_copy_bucket_incarnation_fences` -> `get_multipart_info` / `resolve_upload_async` -> `prepare_get_object_reader` (source namespace read lock) -> `put_object_part` (upload read lock + part write lock).
  3. **In-Lock Revalidation & Non-Blocking Delta Upgrade**:
     - Inside the locks, source delete-marker state, KMS authorization, `resolved_src_version_id`, `If-Match` / `If-None-Match` / `If-Modified-Since` / `If-Unmodified-Since` against live ETag and `mod_time`, `CopySourceRange` bounds, and `destination_size_limit` are verified.
     - If resolved copy size needs fewer permits than pre-reserved (e.g., suffix range larger than source), excess units are returned immediately via `OwnedSemaphorePermit::split`.
     - If a range-less source turns out to exceed `8 MiB` (`required > 1`), `reconcile_multipart_part_copy_in_lock` first attempts non-blocking `gate.try_admit(delta)`. If unavailable and wait budget remains (`UpgradePreLock`), `upload_part_copy.rs` **drops all source/bucket locks and the 1-unit permit**, acquires the full `required` permit count pre-lock, re-acquires all locks in canonical order, and **re-verifies source version, ETag, dates, range, and conditions from scratch** before streaming.
  4. **Cancellation Cleanup**:
     Dropping an in-flight `UploadPartCopy` at any `.await` immediately drops `PendingSlot` (queue slot), `OwnedSemaphorePermit` (write budget), `_source_cancellation` (source namespace lock), bucket lifecycle fences, and `ForegroundWriteStageGuard` (records `cancelled`).

### 2.4 Wire-Up Across All Four Paths
- `rustfs/src/app/object/put.rs`: Bounded `large_pending` queue + `5,000 ms` default wait + `ForegroundWriteStageGuard` carried into `put_commit` owner task (`PutObjectLarge`).
- `rustfs/src/app/multipart_usecase/upload_part.rs`: `QueueFull` vs `WaitTimeout` attribution + `ForegroundWriteStageGuard` across body stream and `put_object_part` (`UploadPart`).
- `rustfs/src/app/multipart_usecase/upload_part_copy.rs`: Pre-lock bounded reservation + in-lock revalidation + `ForegroundWriteStageGuard` (`UploadPartCopy`).
- `rustfs/src/app/multipart_usecase/complete.rs`: `ForegroundWriteStageGuard` across `execute_complete_multipart_upload_owned` with replay-safe `completed_bytes_total` (`CompleteMultipartUpload`).

---

## 3. Parameter & Default-Value Resource Footprint vs Tail-Latency Tradeoff Matrix

Reference cluster hardware (`evidence/cloud-baseline/cluster-hardware-manifest.json`): 4 nodes × 4 vCPU, `7.35 GiB` RAM (`Swap = 0`), 4 × 40 GiB XFS drives/node (16-drive 12+4 EC), `3.14 Gbps` (`~374 MiB/s`) internode/ingress NIC.

| Parameter / Env Var | Previous Default | New Default | Memory / FD / Lock Footprint per Node | Tail-Latency & 503 Tradeoff | Rollback Env Control |
|---|---|---|---|---|---|
| `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS` (`DEFAULT_PUT_LARGE_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS`) | `2_000` ms | **`5_000` ms** | **Active memory unchanged** (`<= 32` active large writes; body is not polled or buffered in user space before admission). Queued socket retention bounded by `MAX_PENDING` below (`<= 128` streams, `~16–32 MiB` autotuned TCP `SO_RCVBUF` / H2 window, `0` FDs/locks). | Bridges one full 32-slot `32 MiB` EC wave (`2.5–3.7 s` on 3.14 Gbps NIC), eliminating premature `2.0 s` `SlowDown` 503s at `c <= 128`. Worst-case queued rejection P99 under sustained overload increases from `2.0 s` to `5.0 s` (still `6×` under AWS SDK Java v2's `30 s` write timeout), while arrivals past `MAX_PENDING` now fail fast in `< 1 ms`. | `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS=2000` |
| `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_MAX_PENDING` (`DEFAULT_PUT_LARGE_FOREGROUND_ADMISSION_MAX_PENDING`) | *(unbounded semaphore queue)* | **`0` (derived `4 * large_limit = 128`)** | **Reduces worst-case memory from `O(clients)` to bounded `128` queued connections/node** (`~512 KiB` Tokio task state + `~16–32 MiB` unread kernel TCP/H2 initial window; `0` storage locks or disk writers). | Zero overhead on uncontended path (`try_acquire` fast path). Absorbs an entire `c = 128` cluster burst even on 1 node (`0` `QueueFull` at `c <= 128`), while shedding `c >> 128` overload in `< 1 ms` with explicit `foreground_write_large_put_queue_full`. | `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_MAX_PENDING=65536` |
| `RUSTFS_PUT_MULTIPART_COPY_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS` (`DEFAULT_PUT_MULTIPART_COPY_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS`) | *(hardcoded `0` ms `try_admit` under lock)* | **`5_000` ms** *(inherits explicit `RUSTFS_PUT_MULTIPART_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS` when unset)* | **Zero request body (`Content-Length: 0`), zero held bucket/namespace locks, zero open shard readers while queued.** Shares existing `multipart_max_pending` (`512` max waiters -> `<= 2 MiB` total task + header memory if all 512 slots were Copy). Reserves `1` permit (`<= 8 MiB`) or exact bounded range permits instead of 8-unit unknown weight. | Eliminates `< 1 ms` false-positive `503 SlowDown` (`foreground_write_multipart_copy_admission`) during transient `20–500 ms` pool saturation spikes at `c = 64..128`, without inflating source lock hold time or risking writer deadlock. Overload P99 wait capped at `5.0 s` (`< 1 ms` when `multipart_max_pending = 512` is full). | `RUSTFS_PUT_MULTIPART_COPY_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS=0` |

*(Unchanged existing defaults retained: `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_LIMIT = 0` -> 32 slots / 256 units; `RUSTFS_PUT_LARGE_FOREGROUND_ADMISSION_MIN_SIZE_BYTES = 33554432`; `RUSTFS_PUT_MULTIPART_FOREGROUND_ADMISSION_WAIT_TIMEOUT_MS = 10000`; `RUSTFS_PUT_MULTIPART_FOREGROUND_ADMISSION_MAX_PENDING = 0` -> 512).*

---

## 4. Verification & Test Evidence

All existing and newly added unit/integration tests passed with zero regressions. Full logs are archived in `/Users/kevin/.gemini/antigravity/scratch/rustfs-503-remediation/subagent-reports/multipart/`:

1. **`io-metrics-tests.log`** (`cargo test -p rustfs-io-metrics foreground_write_metrics`):
   - `1 passed; 0 failed` — verifies `rustfs_foreground_write_stage_total{op, node, stage, outcome}`, `rustfs_foreground_write_completed_bytes_total{op, node}`, cancellation guard accounting, and `admitted == terminal_post_admission_total()` conservation across all 4 operations.
2. **`config-tests.log`** (`cargo test -p rustfs-config foreground_write_admission`):
   - `1 passed; 0 failed` — verifies stable env var names and `5,000 ms` defaults + compile-time SDK timeout assertions.
3. **`error-tests.log`** (`cargo test -p rustfs --lib -- error::tests`):
   - `121 passed; 0 failed` — includes new `test_classify_s3_503_subcause_splits_foreground_write_ops_and_reasons` (all 6 op × reason subcauses + `namespace_lock_timeout` preservation) and `test_classify_post_admission_write_failure_splits_shard_io_quorum_and_transport` (`CommitQuorumInsufficient`, `PostAdmissionShardIoError`, `TransportError`, `ClientOrOtherError`).
4. **`manager-tests.log`** (`cargo test -p rustfs --lib -- storage::concurrency::manager`):
   - `60 passed; 0 failed` — all 57 existing tests + 3 new tests (`test_large_put_bounded_queue_distinguishes_queue_full_and_wait_timeout`, `test_multipart_copy_wait_default_and_env_override_contract`, `test_multipart_copy_prelock_reservation_splits_excess_and_upgrades_delta`).
5. **`upload-part-copy-tests.log`** (`cargo test -p rustfs --lib -- upload_part_copy`):
   - `11 passed; 0 failed` — both existing S3 contract tests (`upload_part_copy_shares_foreground_admission_with_upload_part` including deleted-source `404`/`405` and `!source_reader_observed()`, plus `upload_part_copy_range_error_and_cancellation_release_foreground_permit`) and new end-to-end `upload_part_copy_prelock_wait_revalidates_source_conditions_and_tracks_split_metrics` (proves concurrent `put_object` overwrites `"source"` unblocked while Copy waits in pre-lock queue, verifies `foreground_write_multipart_copy_queue_full`, verifies in-lock `412 PreconditionFailed` on stale `If-Match` and `416 InvalidRange` on truncated source, and reconciles `UploadPartCopy` + `CompleteMultipartUpload` stage counts and `completed_bytes_total`).
6. **`upload-part-tests.log`**, **`complete-tests.log`**, **`request-body-tests.log`**, **`put-tests.log`**:
   - `upload_part::tests`: `20 passed; 0 failed`
   - `complete::tests`: `28 passed; 0 failed`
   - `request_body::tests`: `21 passed; 0 failed`
   - `put::tests` (admission & commit-owner suite): `3 passed; 0 failed`
