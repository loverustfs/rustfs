# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:33409, http://127.0.0.1:38425, http://127.0.0.1:41781, http://127.0.0.1:42251`)
- **Total Requests (Zero-Retry)**: `18684` | **Total 503**: `772` (`4.132%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1258`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 25/148 first-attempt failures (limit 25.000%), including 9 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 59/159 first-attempt failures (limit 25.000%), including 27 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 102/237 first-attempt failures (limit 25.000%), including 37 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 433 | 56.09% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 242 | 31.35% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_read_quorum` | 41 | 5.31% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `storage_timeout` | 23 | 2.98% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `storage_write_quorum` | 23 | 2.98% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 6 | `service_unavailable_unattributed` | 7 | 0.91% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `service_unavailable_5s_timeout_cliff` | 3 | 0.39% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 788 | 144.0 | 0 | 0.00% | 428.53 | 880.29 | 0.00 | - |
| `small-put-storm` | 128 | 900 | 154.8 | 0 | 0.00% | 682.11 | 1888.54 | 0.00 | - |
| `small-put-storm` | 256 | 1006 | 158.3 | 0 | 0.00% | 993.22 | 3633.64 | 0.00 | - |
| `small-put-storm` | 512 | 1225 | 160.1 | 0 | 0.00% | 1525.83 | 7027.98 | 0.00 | - |
| `hot-key-contention` | 32 | 148 | 15.9 | 25 | 16.89% | 81.06 | 4833.96 | 5020.26 | namespace_lock_timeout:25 |
| `hot-key-contention` | 64 | 159 | 20.9 | 59 | 37.11% | 116.58 | 4615.94 | 5030.76 | namespace_lock_timeout:59 |
| `hot-key-contention` | 128 | 237 | 32.0 | 102 | 43.04% | 253.17 | 4412.04 | 5475.44 | namespace_lock_timeout:102 |
| `hot-key-contention` | 256 | 503 | 66.1 | 237 | 47.12% | 421.58 | 2544.62 | 5877.83 | namespace_lock_timeout:237 |
| `multipart-blitz` | 32 | 117 | 10.1 | 0 | 0.00% | 1323.79 | 8553.51 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 11.4 | 0 | 0.00% | 2696.79 | 13249.32 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.5 | 0 | 0.00% | 5383.63 | 26189.67 | 0.00 | - |
| `multipart-blitz` | 192 | 607 | 10.2 | 1 | 0.16% | 6893.11 | 33895.13 | 33659.10 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1546 | 292.7 | 0 | 0.00% | 181.85 | 634.07 | 0.00 | - |
| `read-list-saturation` | 128 | 1792 | 322.1 | 0 | 0.00% | 266.07 | 1583.64 | 0.00 | - |
| `read-list-saturation` | 256 | 2405 | 401.4 | 0 | 0.00% | 367.63 | 3430.64 | 0.00 | - |
| `read-list-saturation` | 512 | 2733 | 383.7 | 0 | 0.00% | 718.24 | 5952.10 | 0.00 | - |
| `mixed-release-gate` | 64 | 553 | 72.7 | 0 | 0.00% | 422.37 | 3320.34 | 0.00 | - |
| `mixed-release-gate` | 128 | 655 | 67.1 | 0 | 0.00% | 704.65 | 7603.24 | 0.00 | - |
| `mixed-release-gate` | 256 | 605 | 49.0 | 2 | 0.33% | 1551.18 | 12304.93 | 6808.72 | service_unavailable_unattributed:2 |
| `mixed-release-gate` | 512 | 551 | 54.9 | 102 | 18.51% | 7200.93 | 9828.59 | 6328.23 | namespace_lock_timeout:9, service_unavailable_5s_timeout_cliff:3, service_unavailable_unattributed:3, storage_read_quorum:41, storage_timeout:23, storage_write_quorum:23 |
| `readiness-recovery` | 64 | 1470 | 102.9 | 244 | 16.60% | 187.16 | 4428.07 | 2.14 | readiness_pending:242, service_unavailable_unattributed:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 324 | 324 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 464 | 464 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 449 | 449 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 451 | 451 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 546 | 546 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 460 | 460 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 710 | 710 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 515 | 515 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 8 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | GetObject | 73 | 44 | 23 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 32 | measured | HeadObject | 19 | 9 | 7 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 48 | 35 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 64 | measured | DeleteObject | 13 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 80 | 61 | 0 | 0 | 0 | namespace_lock_timeout: 19 |
| hot-key-contention | 64 | measured | HeadObject | 28 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 38 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 128 | measured | DeleteObject | 17 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | GetObject | 104 | 47 | 34 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 128 | measured | HeadObject | 52 | 17 | 21 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 64 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| hot-key-contention | 256 | measured | DeleteObject | 30 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | GetObject | 263 | 179 | 18 | 0 | 0 | namespace_lock_timeout: 66 |
| hot-key-contention | 256 | measured | HeadObject | 93 | 59 | 4 | 0 | 0 | namespace_lock_timeout: 30 |
| hot-key-contention | 256 | measured | PutObject | 117 | 1 | 0 | 0 | 0 | namespace_lock_timeout: 116 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 17 | 17 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 97 | 97 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 11 | 0 | 56 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 279 | 266 | 0 | 13 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 25 | 0 | 14 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1168 | 1168 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 378 | 378 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1504 | 1504 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 288 | 288 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2154 | 2154 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 251 | 251 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2443 | 2443 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 290 | 290 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 16 | 16 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 358 | 358 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 138 | 138 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 16 | 16 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 448 | 448 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 55 | 55 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 136 | 136 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 12 | 0 | 0 | 0 | service_unavailable_unattributed: 2 |
| mixed-release-gate | 256 | measured | GetObject | 431 | 431 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 120 | 120 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 19 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 3, service_unavailable_unattributed: 3 |
| mixed-release-gate | 512 | measured | GetObject | 268 | 204 | 0 | 0 | 0 | storage_read_quorum: 41, storage_timeout: 23 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 206 | 147 | 0 | 0 | 27 | namespace_lock_timeout: 9, storage_write_quorum: 23 |
| readiness-recovery | 64 | measured | DeleteObjects | 39 | 37 | 0 | 0 | 0 | service_unavailable_unattributed: 2 |
| readiness-recovery | 64 | measured | GetObject | 747 | 747 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 277 | 277 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 11 | 0 | 0 | 3 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | GetObject | 252 | 24 | 0 | 63 | 0 | readiness_pending: 165 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 12 | 4 | 0 | 5 | 0 | readiness_pending: 3 |
| readiness-recovery | 64 | restart target | PutObject | 92 | 7 | 0 | 19 | 0 | readiness_pending: 66 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
