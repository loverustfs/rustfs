# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:33259, http://127.0.0.1:45475, http://127.0.0.1:38153, http://127.0.0.1:46297`)
- **Total Requests (Zero-Retry)**: `18501` | **Total 503**: `721` (`3.897%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1270`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 88 measured attempts, 43 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 30/88 first-attempt failures (limit 25.000%), including 14 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 44/211 first-attempt failures (limit 25.000%), including 15 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 114/253 first-attempt failures (limit 25.000%), including 49 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: 2/982 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 413 | 57.28% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `disk_full` | 151 | 20.94% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 3 | `readiness_pending` | 122 | 16.92% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 4 | `storage_write_quorum` | 14 | 1.94% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 5 | `storage_read_quorum` | 13 | 1.80% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 6 | `service_unavailable_5s_timeout_cliff` | 3 | 0.42% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `internode_rpc_unavailable_3s_window` | 2 | 0.28% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 8 | `storage_timeout` | 2 | 0.28% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 9 | `service_unavailable_unattributed` | 1 | 0.14% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 788 | 143.2 | 0 | 0.00% | 436.62 | 919.15 | 0.00 | - |
| `small-put-storm` | 128 | 907 | 155.8 | 0 | 0.00% | 656.97 | 1735.65 | 0.00 | - |
| `small-put-storm` | 256 | 1011 | 154.3 | 0 | 0.00% | 1045.96 | 3793.43 | 0.00 | - |
| `small-put-storm` | 512 | 1199 | 153.8 | 0 | 0.00% | 1664.94 | 7341.46 | 0.00 | - |
| `hot-key-contention` | 32 | 88 | 13.1 | 30 | 34.09% | 354.87 | 4963.16 | 5020.89 | namespace_lock_timeout:30 |
| `hot-key-contention` | 64 | 211 | 26.9 | 44 | 20.85% | 105.52 | 5240.82 | 5195.23 | namespace_lock_timeout:44 |
| `hot-key-contention` | 128 | 253 | 32.0 | 114 | 45.06% | 202.47 | 5000.25 | 5289.95 | namespace_lock_timeout:114 |
| `hot-key-contention` | 256 | 469 | 62.9 | 225 | 47.97% | 415.39 | 4628.09 | 5768.64 | namespace_lock_timeout:225 |
| `multipart-blitz` | 32 | 116 | 10.5 | 0 | 0.00% | 1590.53 | 7613.24 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 11.0 | 0 | 0.00% | 2680.33 | 15568.42 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 0 | 0.00% | 5817.19 | 30033.99 | 0.00 | - |
| `multipart-blitz` | 192 | 640 | 10.4 | 0 | 0.00% | 6585.99 | 33511.20 | 0.00 | - |
| `read-list-saturation` | 64 | 1402 | 266.0 | 0 | 0.00% | 187.84 | 830.17 | 0.00 | - |
| `read-list-saturation` | 128 | 1944 | 351.8 | 0 | 0.00% | 242.81 | 1489.65 | 0.00 | - |
| `read-list-saturation` | 256 | 2374 | 394.1 | 0 | 0.00% | 364.02 | 3499.42 | 0.00 | - |
| `read-list-saturation` | 512 | 2674 | 385.8 | 0 | 0.00% | 632.25 | 5880.21 | 0.00 | - |
| `mixed-release-gate` | 64 | 553 | 66.0 | 0 | 0.00% | 443.03 | 3760.60 | 0.00 | - |
| `mixed-release-gate` | 128 | 626 | 65.2 | 1 | 0.16% | 705.54 | 9035.85 | 3530.70 | internode_rpc_unavailable_3s_window:1 |
| `mixed-release-gate` | 256 | 509 | 42.9 | 7 | 1.38% | 2406.99 | 11819.40 | 11304.69 | internode_rpc_unavailable_3s_window:1, service_unavailable_5s_timeout_cliff:1, storage_write_quorum:5 |
| `mixed-release-gate` | 512 | 744 | 90.9 | 176 | 23.66% | 3899.06 | 8127.41 | 7409.92 | disk_full:151, service_unavailable_5s_timeout_cliff:1, storage_read_quorum:13, storage_timeout:2, storage_write_quorum:9 |
| `readiness-recovery` | 64 | 1309 | 113.7 | 124 | 9.47% | 274.44 | 2998.48 | 2.17 | readiness_pending:122, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 324 | 324 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 464 | 464 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 455 | 455 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 452 | 452 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 543 | 543 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 468 | 468 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 686 | 686 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 513 | 513 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 4 | 2 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 36 | 14 | 12 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 11 | 4 | 3 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 37 | 23 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | DeleteObject | 12 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 118 | 93 | 17 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | HeadObject | 42 | 30 | 5 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 39 | 15 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 128 | measured | DeleteObject | 17 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | GetObject | 114 | 35 | 44 | 0 | 0 | namespace_lock_timeout: 35 |
| hot-key-contention | 128 | measured | HeadObject | 52 | 19 | 19 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 70 | 17 | 0 | 0 | 0 | namespace_lock_timeout: 53 |
| hot-key-contention | 256 | measured | DeleteObject | 27 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 234 | 151 | 25 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | HeadObject | 88 | 51 | 5 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 120 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 113 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 16 | 16 | 0 | 0 | 0 |  |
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
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 108 | 108 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 2 | 0 | 66 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 301 | 300 | 0 | 1 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 24 | 0 | 15 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1069 | 1069 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 333 | 333 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1630 | 1630 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 314 | 314 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2122 | 2122 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 252 | 252 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2386 | 2386 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 288 | 288 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 15 | 15 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 365 | 365 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 133 | 133 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 11 | 10 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1 |
| mixed-release-gate | 128 | measured | GetObject | 449 | 449 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 44 | 44 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 122 | 122 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 15 | 13 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1, service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 256 | measured | GetObject | 357 | 357 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 26 | 26 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 111 | 106 | 0 | 0 | 0 | storage_write_quorum: 5 |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 24 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 512 | measured | GetObject | 402 | 389 | 0 | 0 | 0 | storage_read_quorum: 13 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 58 | 58 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 259 | 0 | 0 | 0 | 97 | disk_full: 151, storage_timeout: 2, storage_write_quorum: 9 |
| readiness-recovery | 64 | measured | DeleteObjects | 32 | 30 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 1 |
| readiness-recovery | 64 | measured | GetObject | 598 | 598 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 56 | 56 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 296 | 296 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 16 | 4 | 0 | 6 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | GetObject | 196 | 62 | 0 | 57 | 0 | readiness_pending: 77 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 15 | 7 | 0 | 7 | 0 | readiness_pending: 1 |
| readiness-recovery | 64 | restart target | PutObject | 100 | 45 | 0 | 17 | 0 | readiness_pending: 38 |

Recovery c=64: 13 cluster-only observations, 1 successful writes in 1 post-readiness probes, verified=true.
