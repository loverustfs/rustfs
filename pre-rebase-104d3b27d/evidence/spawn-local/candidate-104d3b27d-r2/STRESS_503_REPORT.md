# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:45003, http://127.0.0.1:35243, http://127.0.0.1:40819, http://127.0.0.1:37781`)
- **Total Requests (Zero-Retry)**: `20076` | **Total 503**: `565` (`2.814%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1295`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 1/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 273 | 48.32% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `disk_full` | 155 | 27.43% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 3 | `namespace_lock_timeout` | 114 | 20.18% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 4 | `storage_read_quorum` | 15 | 2.65% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `storage_write_quorum` | 4 | 0.71% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 6 | `service_unavailable_5s_timeout_cliff` | 2 | 0.35% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `service_unavailable_unattributed` | 2 | 0.35% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 782 | 146.7 | 0 | 0.00% | 457.51 | 906.18 | 0.00 | - |
| `small-put-storm` | 128 | 879 | 152.4 | 0 | 0.00% | 727.63 | 1818.03 | 0.00 | - |
| `small-put-storm` | 256 | 1021 | 155.7 | 0 | 0.00% | 1101.62 | 3603.33 | 0.00 | - |
| `small-put-storm` | 512 | 1224 | 166.6 | 0 | 0.00% | 1432.86 | 7041.93 | 0.00 | - |
| `hot-key-contention` | 32 | 404 | 69.9 | 0 | 0.00% | 362.65 | 2048.57 | 0.00 | - |
| `hot-key-contention` | 64 | 515 | 72.7 | 1 | 0.19% | 256.09 | 4977.23 | 5416.48 | namespace_lock_timeout:1 |
| `hot-key-contention` | 128 | 518 | 66.5 | 15 | 2.90% | 404.92 | 4627.61 | 5732.38 | namespace_lock_timeout:15 |
| `hot-key-contention` | 256 | 687 | 75.4 | 95 | 13.83% | 536.70 | 6380.03 | 6252.35 | namespace_lock_timeout:95 |
| `multipart-blitz` | 32 | 116 | 10.0 | 0 | 0.00% | 1452.35 | 8009.20 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 10.9 | 0 | 0.00% | 2760.33 | 13882.62 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 1 | 0.22% | 5506.81 | 25389.57 | 13424.21 | namespace_lock_timeout:1 |
| `multipart-blitz` | 192 | 667 | 10.2 | 2 | 0.30% | 8086.31 | 34337.95 | 30432.34 | namespace_lock_timeout:2 |
| `read-list-saturation` | 64 | 1478 | 280.8 | 0 | 0.00% | 183.70 | 653.07 | 0.00 | - |
| `read-list-saturation` | 128 | 1871 | 335.6 | 0 | 0.00% | 244.90 | 1671.10 | 0.00 | - |
| `read-list-saturation` | 256 | 2403 | 390.5 | 0 | 0.00% | 370.87 | 3456.93 | 0.00 | - |
| `read-list-saturation` | 512 | 2604 | 375.0 | 0 | 0.00% | 698.55 | 5988.18 | 0.00 | - |
| `mixed-release-gate` | 64 | 574 | 79.3 | 0 | 0.00% | 399.24 | 3470.19 | 0.00 | - |
| `mixed-release-gate` | 128 | 663 | 78.2 | 0 | 0.00% | 614.91 | 6618.70 | 0.00 | - |
| `mixed-release-gate` | 256 | 468 | 38.6 | 20 | 4.27% | 2843.95 | 12065.37 | 6271.07 | service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:1, storage_read_quorum:15, storage_write_quorum:3 |
| `mixed-release-gate` | 512 | 747 | 93.2 | 158 | 21.15% | 3679.98 | 7968.96 | 7262.87 | disk_full:155, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:1, storage_write_quorum:1 |
| `readiness-recovery` | 64 | 1769 | 103.0 | 273 | 15.43% | 219.09 | 3880.80 | 3.15 | readiness_pending:273 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 329 | 329 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 453 | 453 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 437 | 437 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 442 | 442 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 545 | 545 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 476 | 476 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 734 | 734 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 490 | 490 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 37 | 37 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 181 | 77 | 104 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 75 | 35 | 40 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 111 | 111 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 41 | 41 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 263 | 128 | 135 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 116 | 62 | 54 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 95 | 94 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | DeleteObject | 37 | 34 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 128 | measured | GetObject | 243 | 150 | 93 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 124 | 87 | 37 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 114 | 102 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 256 | measured | DeleteObject | 46 | 31 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 256 | measured | GetObject | 324 | 105 | 219 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 177 | 65 | 112 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 140 | 60 | 0 | 0 | 0 | namespace_lock_timeout: 80 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 16 | 16 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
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
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 117 | 117 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 10 | 0 | 56 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 192 | measured | UploadPart | 319 | 316 | 0 | 3 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 35 | 0 | 4 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1109 | 1109 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 369 | 369 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1578 | 1578 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 293 | 293 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2162 | 2162 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 241 | 241 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2318 | 2318 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 286 | 286 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 17 | 17 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 385 | 385 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 134 | 134 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 484 | 484 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 47 | 47 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 118 | 118 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 12 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 313 | 298 | 0 | 0 | 0 | storage_read_quorum: 15 |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 34 | 34 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 107 | 104 | 0 | 0 | 0 | storage_write_quorum: 3 |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 23 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 1 |
| mixed-release-gate | 512 | measured | GetObject | 401 | 401 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 59 | 59 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 262 | 0 | 0 | 0 | 106 | disk_full: 155, storage_write_quorum: 1 |
| readiness-recovery | 64 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | GetObject | 856 | 856 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 48 | 48 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 385 | 385 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 15 | 0 | 0 | 5 | 0 | readiness_pending: 10 |
| readiness-recovery | 64 | restart target | GetObject | 292 | 41 | 0 | 88 | 0 | readiness_pending: 163 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 13 | 5 | 0 | 6 | 0 | readiness_pending: 2 |
| readiness-recovery | 64 | restart target | PutObject | 122 | 12 | 0 | 12 | 0 | readiness_pending: 98 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
