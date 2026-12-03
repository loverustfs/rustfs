# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:35559, http://127.0.0.1:36387, http://127.0.0.1:44273, http://127.0.0.1:38265`)
- **Total Requests (Zero-Retry)**: `17566` | **Total 503**: `669` (`3.808%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1342`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 92 measured attempts, 44 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 28/92 first-attempt failures (limit 25.000%), including 13 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 50/139 first-attempt failures (limit 25.000%), including 19 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 96/229 first-attempt failures (limit 25.000%), including 30 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 3/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 396 | 59.19% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 141 | 21.08% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_timeout` | 67 | 10.01% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `storage_read_quorum` | 53 | 7.92% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `service_unavailable_unattributed` | 9 | 1.35% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 3 | 0.45% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 756 | 139.3 | 0 | 0.00% | 459.79 | 867.81 | 0.00 | - |
| `small-put-storm` | 128 | 844 | 145.1 | 0 | 0.00% | 750.57 | 1789.21 | 0.00 | - |
| `small-put-storm` | 256 | 998 | 142.7 | 0 | 0.00% | 1200.55 | 3719.83 | 0.00 | - |
| `small-put-storm` | 512 | 1180 | 173.7 | 0 | 0.00% | 1498.44 | 6678.13 | 0.00 | - |
| `hot-key-contention` | 32 | 92 | 11.3 | 28 | 30.43% | 1383.50 | 5027.93 | 5019.06 | namespace_lock_timeout:28 |
| `hot-key-contention` | 64 | 139 | 18.2 | 50 | 35.97% | 1331.25 | 5001.61 | 5028.23 | namespace_lock_timeout:50 |
| `hot-key-contention` | 128 | 229 | 32.4 | 96 | 41.92% | 239.04 | 4229.87 | 5533.24 | namespace_lock_timeout:96 |
| `hot-key-contention` | 256 | 431 | 56.9 | 218 | 50.58% | 453.10 | 4929.19 | 5958.74 | namespace_lock_timeout:218 |
| `multipart-blitz` | 32 | 125 | 9.4 | 0 | 0.00% | 1422.01 | 8438.42 | 0.00 | - |
| `multipart-blitz` | 64 | 229 | 11.4 | 0 | 0.00% | 2451.78 | 13417.24 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 3 | 0.66% | 5491.36 | 29277.43 | 13539.77 | namespace_lock_timeout:3 |
| `multipart-blitz` | 192 | 658 | 10.6 | 1 | 0.15% | 7608.62 | 34251.80 | 29883.00 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1385 | 261.3 | 0 | 0.00% | 200.70 | 717.39 | 0.00 | - |
| `read-list-saturation` | 128 | 1748 | 303.2 | 0 | 0.00% | 271.99 | 2103.15 | 0.00 | - |
| `read-list-saturation` | 256 | 2213 | 364.5 | 0 | 0.00% | 396.99 | 3705.95 | 0.00 | - |
| `read-list-saturation` | 512 | 2572 | 373.2 | 0 | 0.00% | 808.30 | 5941.45 | 0.00 | - |
| `mixed-release-gate` | 64 | 570 | 69.2 | 0 | 0.00% | 425.00 | 3605.12 | 0.00 | - |
| `mixed-release-gate` | 128 | 596 | 64.8 | 1 | 0.17% | 663.56 | 6900.63 | 5925.56 | service_unavailable_5s_timeout_cliff:1 |
| `mixed-release-gate` | 256 | 511 | 39.4 | 3 | 0.59% | 2474.21 | 12945.56 | 6499.61 | service_unavailable_5s_timeout_cliff:2, service_unavailable_unattributed:1 |
| `mixed-release-gate` | 512 | 554 | 20.1 | 127 | 22.92% | 9577.77 | 27401.84 | 8000.93 | service_unavailable_unattributed:7, storage_read_quorum:53, storage_timeout:67 |
| `readiness-recovery` | 64 | 1280 | 85.6 | 142 | 11.09% | 332.52 | 4262.00 | 2.81 | readiness_pending:141, service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 313 | 313 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 443 | 443 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 419 | 419 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 425 | 425 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 522 | 522 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 476 | 476 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 735 | 735 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 445 | 445 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 7 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 34 | 10 | 15 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 32 | measured | HeadObject | 11 | 2 | 5 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 40 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 51 | 11 | 25 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 64 | measured | HeadObject | 26 | 11 | 11 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 64 | measured | PutObject | 48 | 23 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 16 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | GetObject | 101 | 52 | 33 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | HeadObject | 47 | 25 | 8 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 65 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 57 |
| hot-key-contention | 256 | measured | DeleteObject | 27 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 196 | 56 | 83 | 0 | 0 | namespace_lock_timeout: 57 |
| hot-key-contention | 256 | measured | HeadObject | 90 | 26 | 39 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | PutObject | 118 | 4 | 0 | 0 | 0 | namespace_lock_timeout: 114 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 81 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 44 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 114 | 114 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 11 | 0 | 56 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 313 | 308 | 0 | 5 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 34 | 0 | 5 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1042 | 1042 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 343 | 343 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1466 | 1466 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 282 | 282 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1986 | 1986 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 227 | 227 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2296 | 2296 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 276 | 276 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 19 | 19 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 372 | 372 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 138 | 138 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 10 | 9 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 128 | measured | GetObject | 429 | 429 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 111 | 111 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 11 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2, service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 338 | 338 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 34 | 34 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 125 | 125 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 18 | 0 | 0 | 0 | service_unavailable_unattributed: 7 |
| mixed-release-gate | 512 | measured | GetObject | 271 | 193 | 0 | 0 | 0 | storage_read_quorum: 53, storage_timeout: 25 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 206 | 164 | 0 | 0 | 0 | storage_timeout: 42 |
| readiness-recovery | 64 | measured | DeleteObjects | 30 | 29 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| readiness-recovery | 64 | measured | GetObject | 586 | 586 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 35 | 35 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 309 | 309 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 14 | 3 | 0 | 3 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | GetObject | 192 | 45 | 0 | 53 | 0 | readiness_pending: 94 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 15 | 12 | 0 | 3 | 0 |  |
| readiness-recovery | 64 | restart target | PutObject | 99 | 48 | 0 | 12 | 0 | readiness_pending: 39 |

Recovery c=64: 10 cluster-only observations, 1 successful writes in 1 post-readiness probes, verified=true.
