# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:33855, http://127.0.0.1:34765, http://127.0.0.1:39177, http://127.0.0.1:37661`)
- **Total Requests (Zero-Retry)**: `19781` | **Total 503**: `323` (`1.633%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1323`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 1/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 162 | 50.15% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 129 | 39.94% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_read_quorum` | 24 | 7.43% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_unattributed` | 5 | 1.55% | `>12.5s (30s_rpc_or_stall)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `service_unavailable_5s_timeout_cliff` | 2 | 0.62% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `storage_timeout` | 1 | 0.31% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 785 | 145.6 | 0 | 0.00% | 463.62 | 882.68 | 0.00 | - |
| `small-put-storm` | 128 | 887 | 153.8 | 0 | 0.00% | 702.31 | 1812.13 | 0.00 | - |
| `small-put-storm` | 256 | 990 | 152.3 | 0 | 0.00% | 1083.85 | 3569.57 | 0.00 | - |
| `small-put-storm` | 512 | 1239 | 167.3 | 0 | 0.00% | 1607.62 | 7066.67 | 0.00 | - |
| `hot-key-contention` | 32 | 368 | 65.6 | 0 | 0.00% | 303.33 | 3380.24 | 0.00 | - |
| `hot-key-contention` | 64 | 529 | 65.8 | 11 | 2.08% | 282.00 | 4803.66 | 5019.52 | namespace_lock_timeout:11 |
| `hot-key-contention` | 128 | 667 | 78.0 | 26 | 3.90% | 329.37 | 5472.42 | 5531.95 | namespace_lock_timeout:26 |
| `hot-key-contention` | 256 | 839 | 95.4 | 78 | 9.30% | 604.67 | 6417.23 | 6369.13 | namespace_lock_timeout:78 |
| `multipart-blitz` | 32 | 122 | 10.4 | 0 | 0.00% | 1503.25 | 8287.53 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 11.0 | 0 | 0.00% | 2688.62 | 13006.46 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 1 | 0.22% | 4990.10 | 27657.22 | 18856.45 | namespace_lock_timeout:1 |
| `multipart-blitz` | 192 | 628 | 10.5 | 3 | 0.48% | 6659.11 | 34872.25 | 30053.94 | namespace_lock_timeout:3 |
| `read-list-saturation` | 64 | 1504 | 285.3 | 0 | 0.00% | 177.91 | 813.12 | 0.00 | - |
| `read-list-saturation` | 128 | 1842 | 329.1 | 0 | 0.00% | 257.35 | 1809.50 | 0.00 | - |
| `read-list-saturation` | 256 | 2307 | 377.1 | 0 | 0.00% | 398.86 | 3477.76 | 0.00 | - |
| `read-list-saturation` | 512 | 2646 | 380.7 | 0 | 0.00% | 718.54 | 5992.57 | 0.00 | - |
| `mixed-release-gate` | 64 | 564 | 74.7 | 0 | 0.00% | 440.83 | 3266.99 | 0.00 | - |
| `mixed-release-gate` | 128 | 653 | 76.8 | 0 | 0.00% | 641.15 | 7360.51 | 0.00 | - |
| `mixed-release-gate` | 256 | 509 | 40.4 | 2 | 0.39% | 2637.03 | 12517.24 | 7387.03 | service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:1 |
| `mixed-release-gate` | 512 | 658 | 24.0 | 39 | 5.93% | 6121.44 | 26177.45 | 7006.02 | namespace_lock_timeout:10, service_unavailable_unattributed:4, storage_read_quorum:24, storage_timeout:1 |
| `readiness-recovery` | 64 | 1358 | 91.1 | 163 | 12.00% | 293.20 | 3941.27 | 3.13 | readiness_pending:162, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 330 | 330 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 455 | 455 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 445 | 445 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 442 | 442 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 520 | 520 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 470 | 470 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 708 | 708 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 531 | 531 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 30 | 30 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 175 | 92 | 83 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 71 | 39 | 32 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 92 | 92 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 41 | 40 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 64 | measured | GetObject | 269 | 165 | 104 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 114 | 68 | 46 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 105 | 95 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | DeleteObject | 42 | 40 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | GetObject | 353 | 151 | 202 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 159 | 89 | 70 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 113 | 89 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | DeleteObject | 47 | 33 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | GetObject | 453 | 216 | 237 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 209 | 103 | 106 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 130 | 66 | 0 | 0 | 0 | namespace_lock_timeout: 64 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 17 | 17 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 45 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 104 | 104 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 6 | 0 | 59 | 0 | namespace_lock_timeout: 3 |
| multipart-blitz | 192 | measured | UploadPart | 293 | 284 | 0 | 9 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 28 | 0 | 11 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1146 | 1146 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 358 | 358 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1546 | 1546 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 296 | 296 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2057 | 2057 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 250 | 250 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2364 | 2364 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 282 | 282 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 16 | 16 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 369 | 369 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 138 | 138 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 472 | 472 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 43 | 43 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 124 | 124 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 12 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 336 | 336 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 37 | 37 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 122 | 122 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 21 | 0 | 0 | 0 | service_unavailable_unattributed: 4 |
| mixed-release-gate | 512 | measured | GetObject | 375 | 350 | 0 | 0 | 0 | storage_read_quorum: 24, storage_timeout: 1 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 206 | 196 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| readiness-recovery | 64 | measured | DeleteObjects | 36 | 35 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 653 | 653 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 290 | 290 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 14 | 6 | 0 | 1 | 0 | readiness_pending: 7 |
| readiness-recovery | 64 | restart target | GetObject | 210 | 40 | 0 | 47 | 0 | readiness_pending: 123 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 16 | 8 | 0 | 6 | 0 | readiness_pending: 2 |
| readiness-recovery | 64 | restart target | PutObject | 99 | 58 | 0 | 11 | 0 | readiness_pending: 30 |

Recovery c=64: 9 cluster-only observations, 1 successful writes in 1 post-readiness probes, verified=true.
