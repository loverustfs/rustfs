# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:34581, http://127.0.0.1:45077, http://127.0.0.1:37443, http://127.0.0.1:34163`)
- **Total Requests (Zero-Retry)**: `18837` | **Total 503**: `503` (`2.670%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1319`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 209 | 41.55% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 125 | 24.85% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_read_quorum` | 104 | 20.68% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `storage_timeout` | 60 | 11.93% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `service_unavailable_5s_timeout_cliff` | 4 | 0.80% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_unattributed` | 1 | 0.20% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 745 | 138.2 | 0 | 0.00% | 446.95 | 1051.70 | 0.00 | - |
| `small-put-storm` | 128 | 846 | 143.6 | 0 | 0.00% | 750.97 | 1935.10 | 0.00 | - |
| `small-put-storm` | 256 | 956 | 152.7 | 0 | 0.00% | 1198.93 | 3312.99 | 0.00 | - |
| `small-put-storm` | 512 | 1127 | 149.1 | 0 | 0.00% | 1932.58 | 7281.55 | 0.00 | - |
| `hot-key-contention` | 32 | 344 | 57.2 | 0 | 0.00% | 229.13 | 2831.39 | 0.00 | - |
| `hot-key-contention` | 64 | 566 | 79.1 | 2 | 0.35% | 163.41 | 4861.27 | 5138.35 | namespace_lock_timeout:2 |
| `hot-key-contention` | 128 | 695 | 80.4 | 20 | 2.88% | 267.80 | 5606.04 | 5637.72 | namespace_lock_timeout:20 |
| `hot-key-contention` | 256 | 801 | 84.0 | 98 | 12.23% | 532.86 | 6551.06 | 6525.53 | namespace_lock_timeout:98 |
| `multipart-blitz` | 32 | 123 | 9.9 | 0 | 0.00% | 1446.93 | 8572.09 | 0.00 | - |
| `multipart-blitz` | 64 | 231 | 11.0 | 0 | 0.00% | 2459.11 | 14085.07 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.8 | 0 | 0.00% | 5452.92 | 30531.66 | 0.00 | - |
| `multipart-blitz` | 192 | 616 | 10.1 | 1 | 0.16% | 6798.21 | 34096.18 | 30597.98 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1455 | 278.1 | 0 | 0.00% | 190.00 | 681.58 | 0.00 | - |
| `read-list-saturation` | 128 | 1673 | 291.4 | 0 | 0.00% | 284.46 | 1620.61 | 0.00 | - |
| `read-list-saturation` | 256 | 2132 | 350.2 | 0 | 0.00% | 430.20 | 3659.99 | 0.00 | - |
| `read-list-saturation` | 512 | 2533 | 357.5 | 0 | 0.00% | 763.91 | 6037.06 | 0.00 | - |
| `mixed-release-gate` | 64 | 525 | 78.7 | 0 | 0.00% | 455.41 | 3045.65 | 0.00 | - |
| `mixed-release-gate` | 128 | 584 | 67.7 | 1 | 0.17% | 799.34 | 7832.18 | 4369.51 | service_unavailable_5s_timeout_cliff:1 |
| `mixed-release-gate` | 256 | 513 | 43.7 | 2 | 0.39% | 2349.34 | 11692.81 | 6296.57 | service_unavailable_5s_timeout_cliff:2 |
| `mixed-release-gate` | 512 | 548 | 20.9 | 169 | 30.84% | 10374.19 | 26198.60 | 7308.67 | namespace_lock_timeout:4, service_unavailable_unattributed:1, storage_read_quorum:104, storage_timeout:60 |
| `readiness-recovery` | 64 | 1368 | 91.8 | 210 | 15.35% | 324.47 | 3688.58 | 4.86 | readiness_pending:209, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 318 | 318 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 427 | 427 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 418 | 418 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 428 | 428 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 495 | 495 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 461 | 461 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 621 | 621 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 506 | 506 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 33 | 33 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 152 | 68 | 84 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 64 | 36 | 28 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 95 | 95 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 39 | 38 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 64 | measured | GetObject | 310 | 203 | 107 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 117 | 64 | 53 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 100 | 99 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | DeleteObject | 43 | 38 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 128 | measured | GetObject | 359 | 127 | 232 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 185 | 91 | 94 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 108 | 93 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 256 | measured | DeleteObject | 44 | 34 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 256 | measured | GetObject | 449 | 207 | 242 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 170 | 75 | 95 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 138 | 50 | 0 | 0 | 0 | namespace_lock_timeout: 88 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 18 | 18 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 26 | 26 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 100 | 100 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 6 | 0 | 61 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 285 | 273 | 0 | 12 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 27 | 0 | 12 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1100 | 1100 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 355 | 355 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1395 | 1395 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 278 | 278 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1894 | 1894 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 238 | 238 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2245 | 2245 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 288 | 288 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 15 | 15 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 347 | 347 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 122 | 122 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 12 | 11 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 128 | measured | GetObject | 408 | 408 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 43 | 43 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 121 | 121 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 11 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2 |
| mixed-release-gate | 256 | measured | GetObject | 366 | 366 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 26 | 26 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 108 | 108 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 24 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 512 | measured | GetObject | 264 | 122 | 0 | 0 | 0 | storage_read_quorum: 103, storage_timeout: 39 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 53 | 52 | 0 | 0 | 0 | storage_read_quorum: 1 |
| mixed-release-gate | 512 | measured | PutObject | 206 | 181 | 0 | 0 | 0 | namespace_lock_timeout: 4, storage_timeout: 21 |
| readiness-recovery | 64 | measured | DeleteObjects | 33 | 32 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 631 | 631 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 48 | 48 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 314 | 314 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 19 | 0 | 0 | 8 | 0 | readiness_pending: 11 |
| readiness-recovery | 64 | restart target | GetObject | 208 | 37 | 0 | 60 | 0 | readiness_pending: 111 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 13 | 2 | 0 | 7 | 0 | readiness_pending: 4 |
| readiness-recovery | 64 | restart target | PutObject | 102 | 7 | 0 | 12 | 0 | readiness_pending: 83 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
