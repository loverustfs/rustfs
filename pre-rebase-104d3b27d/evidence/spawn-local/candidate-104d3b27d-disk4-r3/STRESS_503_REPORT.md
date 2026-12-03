# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:38579, http://127.0.0.1:45141, http://127.0.0.1:45701, http://127.0.0.1:34941`)
- **Total Requests (Zero-Retry)**: `19393` | **Total 503**: `359` (`1.851%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1310`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 3/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 212 | 59.05% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 76 | 21.17% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_read_quorum` | 64 | 17.83% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_unattributed` | 5 | 1.39% | `>12.5s (30s_rpc_or_stall)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `service_unavailable_5s_timeout_cliff` | 2 | 0.56% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 777 | 143.9 | 0 | 0.00% | 440.98 | 879.74 | 0.00 | - |
| `small-put-storm` | 128 | 878 | 152.8 | 0 | 0.00% | 716.57 | 1682.14 | 0.00 | - |
| `small-put-storm` | 256 | 1050 | 163.4 | 0 | 0.00% | 954.15 | 3897.22 | 0.00 | - |
| `small-put-storm` | 512 | 1204 | 161.3 | 0 | 0.00% | 1604.62 | 7383.57 | 0.00 | - |
| `hot-key-contention` | 32 | 378 | 60.7 | 0 | 0.00% | 215.75 | 4406.67 | 0.00 | - |
| `hot-key-contention` | 64 | 457 | 65.2 | 0 | 0.00% | 531.07 | 4204.32 | 0.00 | - |
| `hot-key-contention` | 128 | 788 | 86.7 | 17 | 2.16% | 229.91 | 4952.55 | 5492.32 | namespace_lock_timeout:17 |
| `hot-key-contention` | 256 | 697 | 77.2 | 53 | 7.60% | 3186.26 | 6546.93 | 6298.91 | namespace_lock_timeout:53 |
| `multipart-blitz` | 32 | 118 | 9.6 | 0 | 0.00% | 1427.69 | 7586.77 | 0.00 | - |
| `multipart-blitz` | 64 | 231 | 10.9 | 0 | 0.00% | 2454.92 | 17498.58 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 3 | 0.66% | 5016.12 | 28741.36 | 18037.41 | namespace_lock_timeout:3 |
| `multipart-blitz` | 192 | 568 | 9.9 | 3 | 0.53% | 5914.06 | 34815.83 | 32010.75 | namespace_lock_timeout:3 |
| `read-list-saturation` | 64 | 1464 | 277.7 | 0 | 0.00% | 183.97 | 822.69 | 0.00 | - |
| `read-list-saturation` | 128 | 1888 | 340.6 | 0 | 0.00% | 255.59 | 1800.93 | 0.00 | - |
| `read-list-saturation` | 256 | 2329 | 392.8 | 0 | 0.00% | 381.82 | 3977.11 | 0.00 | - |
| `read-list-saturation` | 512 | 2509 | 349.8 | 0 | 0.00% | 793.10 | 6061.14 | 0.00 | - |
| `mixed-release-gate` | 64 | 551 | 76.5 | 0 | 0.00% | 405.87 | 3247.45 | 0.00 | - |
| `mixed-release-gate` | 128 | 576 | 62.8 | 0 | 0.00% | 701.72 | 6402.41 | 0.00 | - |
| `mixed-release-gate` | 256 | 499 | 39.8 | 1 | 0.20% | 2116.94 | 12431.94 | 6295.97 | service_unavailable_5s_timeout_cliff:1 |
| `mixed-release-gate` | 512 | 603 | 23.1 | 69 | 11.44% | 8340.58 | 26122.24 | 5772.00 | service_unavailable_unattributed:5, storage_read_quorum:64 |
| `readiness-recovery` | 64 | 1372 | 90.4 | 213 | 15.52% | 312.02 | 4662.16 | 4.58 | readiness_pending:212, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 315 | 315 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 462 | 462 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 430 | 430 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 448 | 448 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 571 | 571 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 479 | 479 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 707 | 707 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 497 | 497 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 30 | 30 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 173 | 107 | 66 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 89 | 60 | 29 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 86 | 86 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 41 | 41 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 230 | 93 | 137 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 94 | 49 | 45 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 92 | 92 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 43 | 41 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | GetObject | 443 | 250 | 193 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 181 | 81 | 100 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 121 | 106 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 256 | measured | DeleteObject | 48 | 30 | 0 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 256 | measured | GetObject | 328 | 151 | 177 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 170 | 74 | 96 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 151 | 116 | 0 | 0 | 0 | namespace_lock_timeout: 35 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 18 | 18 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 26 | 26 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 43 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 84 | 84 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 5 | 0 | 60 | 0 | namespace_lock_timeout: 3 |
| multipart-blitz | 192 | measured | UploadPart | 253 | 230 | 0 | 23 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 22 | 0 | 17 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1099 | 1099 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 365 | 365 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1585 | 1585 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 303 | 303 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2095 | 2095 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 234 | 234 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2224 | 2224 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 285 | 285 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 15 | 15 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 365 | 365 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 9 | 9 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 417 | 417 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 111 | 111 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 12 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 256 | measured | GetObject | 349 | 349 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 27 | 27 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 110 | 110 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 20 | 0 | 0 | 0 | service_unavailable_unattributed: 5 |
| mixed-release-gate | 512 | measured | GetObject | 321 | 257 | 0 | 0 | 0 | storage_read_quorum: 64 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 205 | 205 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | DeleteObjects | 40 | 39 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 646 | 646 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 44 | 44 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 299 | 299 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 12 | 0 | 0 | 4 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | GetObject | 221 | 39 | 0 | 51 | 0 | readiness_pending: 131 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 13 | 6 | 0 | 3 | 0 | readiness_pending: 4 |
| readiness-recovery | 64 | restart target | PutObject | 97 | 10 | 0 | 18 | 0 | readiness_pending: 69 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
