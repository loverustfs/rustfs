# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:33611, http://127.0.0.1:35189, http://127.0.0.1:44715, http://127.0.0.1:42463`)
- **Total Requests (Zero-Retry)**: `17593` | **Total 503**: `611` (`3.473%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1326`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 92 measured attempts, 47 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 24/92 first-attempt failures (limit 25.000%), including 12 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 56/194 first-attempt failures (limit 25.000%), including 26 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 113/246 first-attempt failures (limit 25.000%), including 47 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 1/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 361 | 59.08% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 189 | 30.93% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_timeout` | 40 | 6.55% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `storage_read_quorum` | 13 | 2.13% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `service_unavailable_unattributed` | 7 | 1.15% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 1 | 0.16% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 719 | 133.0 | 0 | 0.00% | 472.74 | 972.43 | 0.00 | - |
| `small-put-storm` | 128 | 800 | 135.0 | 0 | 0.00% | 730.48 | 2076.99 | 0.00 | - |
| `small-put-storm` | 256 | 903 | 138.3 | 0 | 0.00% | 1217.71 | 4002.78 | 0.00 | - |
| `small-put-storm` | 512 | 1042 | 138.5 | 0 | 0.00% | 1880.85 | 7383.92 | 0.00 | - |
| `hot-key-contention` | 32 | 92 | 11.1 | 24 | 26.09% | 1356.62 | 5215.37 | 5023.04 | namespace_lock_timeout:24 |
| `hot-key-contention` | 64 | 194 | 24.3 | 56 | 28.87% | 138.80 | 5116.77 | 5025.92 | namespace_lock_timeout:56 |
| `hot-key-contention` | 128 | 246 | 33.6 | 113 | 45.93% | 323.49 | 5043.75 | 5046.01 | namespace_lock_timeout:113 |
| `hot-key-contention` | 256 | 441 | 54.2 | 157 | 35.60% | 422.51 | 5012.28 | 6080.71 | namespace_lock_timeout:157 |
| `multipart-blitz` | 32 | 116 | 10.3 | 0 | 0.00% | 1496.60 | 7632.43 | 0.00 | - |
| `multipart-blitz` | 64 | 229 | 11.1 | 0 | 0.00% | 2665.24 | 13327.99 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.5 | 1 | 0.22% | 5853.70 | 26395.97 | 16212.91 | namespace_lock_timeout:1 |
| `multipart-blitz` | 192 | 607 | 10.1 | 4 | 0.66% | 6688.81 | 34556.99 | 32105.33 | namespace_lock_timeout:4 |
| `read-list-saturation` | 64 | 1415 | 267.0 | 0 | 0.00% | 193.47 | 823.91 | 0.00 | - |
| `read-list-saturation` | 128 | 1751 | 314.4 | 0 | 0.00% | 276.41 | 1436.15 | 0.00 | - |
| `read-list-saturation` | 256 | 2176 | 339.4 | 0 | 0.00% | 408.68 | 4001.25 | 0.00 | - |
| `read-list-saturation` | 512 | 2742 | 371.5 | 0 | 0.00% | 698.10 | 6160.54 | 0.00 | - |
| `mixed-release-gate` | 64 | 574 | 72.3 | 0 | 0.00% | 422.98 | 3525.17 | 0.00 | - |
| `mixed-release-gate` | 128 | 560 | 61.0 | 0 | 0.00% | 769.70 | 6510.65 | 0.00 | - |
| `mixed-release-gate` | 256 | 552 | 41.5 | 1 | 0.18% | 1845.66 | 13161.79 | 5172.62 | service_unavailable_5s_timeout_cliff:1 |
| `mixed-release-gate` | 512 | 649 | 26.4 | 66 | 10.17% | 5846.45 | 24348.78 | 9341.15 | namespace_lock_timeout:6, service_unavailable_unattributed:7, storage_read_quorum:13, storage_timeout:40 |
| `readiness-recovery` | 64 | 1329 | 114.8 | 189 | 14.22% | 324.44 | 2946.66 | 4.37 | readiness_pending:189 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 312 | 312 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 407 | 407 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 407 | 407 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 393 | 393 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 473 | 473 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 430 | 430 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 595 | 595 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 447 | 447 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 7 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 29 | 6 | 15 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 32 | measured | HeadObject | 12 | 2 | 6 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 44 | 33 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 64 | measured | DeleteObject | 12 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 97 | 77 | 0 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 64 | measured | HeadObject | 40 | 34 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | PutObject | 45 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 128 | measured | DeleteObject | 18 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | GetObject | 107 | 30 | 43 | 0 | 0 | namespace_lock_timeout: 34 |
| hot-key-contention | 128 | measured | HeadObject | 51 | 18 | 20 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 128 | measured | PutObject | 70 | 14 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| hot-key-contention | 256 | measured | DeleteObject | 28 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 256 | measured | GetObject | 198 | 67 | 117 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | HeadObject | 93 | 20 | 65 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 256 | measured | PutObject | 122 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 16 | 16 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 45 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 97 | 97 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 12 | 0 | 52 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 192 | measured | UploadPart | 279 | 264 | 0 | 15 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 27 | 0 | 12 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1062 | 1062 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 353 | 353 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1464 | 1464 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 287 | 287 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1953 | 1953 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 223 | 223 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2457 | 2457 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 285 | 285 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 18 | 18 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 374 | 374 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 141 | 141 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 10 | 10 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 385 | 385 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 119 | 119 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 12 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 256 | measured | GetObject | 389 | 389 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 32 | 32 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 118 | 118 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 18 | 0 | 0 | 0 | service_unavailable_unattributed: 7 |
| mixed-release-gate | 512 | measured | GetObject | 363 | 336 | 0 | 0 | 0 | storage_read_quorum: 13, storage_timeout: 14 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 207 | 175 | 0 | 0 | 0 | namespace_lock_timeout: 6, storage_timeout: 26 |
| readiness-recovery | 64 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | GetObject | 597 | 597 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 60 | 60 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 301 | 301 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 9 | 0 | 0 | 3 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | GetObject | 208 | 36 | 0 | 71 | 0 | readiness_pending: 101 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 19 | 6 | 0 | 2 | 0 | readiness_pending: 11 |
| readiness-recovery | 64 | restart target | PutObject | 96 | 9 | 0 | 16 | 0 | readiness_pending: 71 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
