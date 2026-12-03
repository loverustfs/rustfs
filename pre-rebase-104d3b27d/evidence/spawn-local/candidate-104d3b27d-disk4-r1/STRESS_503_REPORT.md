# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:37081, http://127.0.0.1:42743, http://127.0.0.1:34695, http://127.0.0.1:39039`)
- **Total Requests (Zero-Retry)**: `19957` | **Total 503**: `447` (`2.240%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1294`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 2/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 252 | 56.38% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 95 | 21.25% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_timeout` | 69 | 15.44% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `storage_read_quorum` | 27 | 6.04% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `service_unavailable_unattributed` | 3 | 0.67% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 1 | 0.22% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 792 | 144.0 | 0 | 0.00% | 451.47 | 844.56 | 0.00 | - |
| `small-put-storm` | 128 | 908 | 159.1 | 0 | 0.00% | 622.45 | 1783.20 | 0.00 | - |
| `small-put-storm` | 256 | 1018 | 156.4 | 0 | 0.00% | 973.83 | 3780.32 | 0.00 | - |
| `small-put-storm` | 512 | 1187 | 156.0 | 0 | 0.00% | 1842.33 | 7594.63 | 0.00 | - |
| `hot-key-contention` | 32 | 418 | 65.0 | 0 | 0.00% | 174.08 | 2685.72 | 0.00 | - |
| `hot-key-contention` | 64 | 572 | 78.0 | 1 | 0.17% | 175.88 | 4046.90 | 5075.58 | namespace_lock_timeout:1 |
| `hot-key-contention` | 128 | 660 | 75.1 | 15 | 2.27% | 293.78 | 5217.82 | 5505.71 | namespace_lock_timeout:15 |
| `hot-key-contention` | 256 | 799 | 83.3 | 73 | 9.14% | 554.62 | 6383.25 | 6361.56 | namespace_lock_timeout:73 |
| `multipart-blitz` | 32 | 120 | 10.7 | 0 | 0.00% | 1502.08 | 7978.39 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 11.4 | 0 | 0.00% | 2524.29 | 13346.15 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.6 | 2 | 0.44% | 5235.27 | 27458.63 | 19622.25 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 580 | 10.1 | 4 | 0.69% | 5623.85 | 34610.70 | 32184.62 | namespace_lock_timeout:4 |
| `read-list-saturation` | 64 | 1446 | 274.8 | 0 | 0.00% | 196.08 | 635.67 | 0.00 | - |
| `read-list-saturation` | 128 | 1794 | 323.4 | 0 | 0.00% | 263.66 | 1443.69 | 0.00 | - |
| `read-list-saturation` | 256 | 2406 | 399.6 | 0 | 0.00% | 379.96 | 3372.62 | 0.00 | - |
| `read-list-saturation` | 512 | 2757 | 382.7 | 0 | 0.00% | 709.86 | 5912.20 | 0.00 | - |
| `mixed-release-gate` | 64 | 547 | 77.5 | 0 | 0.00% | 418.00 | 2964.26 | 0.00 | - |
| `mixed-release-gate` | 128 | 729 | 83.3 | 0 | 0.00% | 417.87 | 8739.85 | 0.00 | - |
| `mixed-release-gate` | 256 | 425 | 35.9 | 2 | 0.47% | 3524.64 | 11794.17 | 6797.36 | service_unavailable_unattributed:2 |
| `mixed-release-gate` | 512 | 576 | 21.9 | 97 | 16.84% | 9302.00 | 25831.32 | 6758.30 | service_unavailable_unattributed:1, storage_read_quorum:27, storage_timeout:69 |
| `readiness-recovery` | 64 | 1539 | 109.0 | 253 | 16.44% | 258.45 | 3666.87 | 4.08 | readiness_pending:252, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 323 | 323 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 469 | 469 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 456 | 456 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 452 | 452 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 554 | 554 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 464 | 464 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 662 | 662 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 525 | 525 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 42 | 42 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 184 | 118 | 66 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 88 | 56 | 32 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 104 | 104 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 45 | 45 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 312 | 188 | 124 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 121 | 57 | 64 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 94 | 93 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | DeleteObject | 43 | 41 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | GetObject | 342 | 186 | 156 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 164 | 95 | 69 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 111 | 98 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 256 | measured | DeleteObject | 49 | 35 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | GetObject | 446 | 378 | 68 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 166 | 140 | 26 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 138 | 79 | 0 | 0 | 0 | namespace_lock_timeout: 59 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 15 | 15 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 44 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 88 | 88 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 10 | 0 | 54 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 192 | measured | UploadPart | 261 | 244 | 0 | 17 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 20 | 0 | 19 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1084 | 1084 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 362 | 362 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1509 | 1509 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 285 | 285 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2145 | 2145 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 261 | 261 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2467 | 2467 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 290 | 290 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 16 | 16 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 360 | 360 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 11 | 11 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 562 | 562 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 59 | 59 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 97 | 97 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 11 | 0 | 0 | 0 | service_unavailable_unattributed: 2 |
| mixed-release-gate | 256 | measured | GetObject | 281 | 281 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 26 | 26 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 105 | 105 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 24 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 512 | measured | GetObject | 294 | 221 | 0 | 0 | 0 | storage_read_quorum: 27, storage_timeout: 46 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 205 | 182 | 0 | 0 | 0 | storage_timeout: 23 |
| readiness-recovery | 64 | measured | DeleteObjects | 37 | 36 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 773 | 773 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 303 | 303 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 12 | 0 | 0 | 4 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | GetObject | 250 | 39 | 0 | 51 | 0 | readiness_pending: 160 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 13 | 4 | 0 | 6 | 0 | readiness_pending: 3 |
| readiness-recovery | 64 | restart target | PutObject | 110 | 14 | 0 | 15 | 0 | readiness_pending: 81 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
