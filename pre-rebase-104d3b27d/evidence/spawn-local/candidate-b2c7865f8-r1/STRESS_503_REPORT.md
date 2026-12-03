# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:39541, http://127.0.0.1:33021, http://127.0.0.1:45029, http://127.0.0.1:36003`)
- **Total Requests (Zero-Retry)**: `19160` | **Total 503**: `210` (`1.096%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1533`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 5/456 first-attempt failures (limit 0.200%), including 3 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 119 | 56.67% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_read_quorum` | 31 | 14.76% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 3 | `storage_timeout` | 28 | 13.33% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `readiness_pending` | 19 | 9.05% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 5 | `service_unavailable_unattributed` | 11 | 5.24% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 1 | 0.48% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `storage_write_quorum` | 1 | 0.48% | `>12.5s (30s_rpc_or_stall)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 625 | 107.6 | 0 | 0.00% | 141.54 | 1379.22 | 0.00 | - |
| `small-put-storm` | 128 | 922 | 118.6 | 0 | 0.00% | 213.29 | 3150.40 | 0.00 | - |
| `small-put-storm` | 256 | 1387 | 141.0 | 0 | 0.00% | 311.70 | 6262.39 | 0.00 | - |
| `small-put-storm` | 512 | 1123 | 86.6 | 0 | 0.00% | 1856.34 | 12866.53 | 0.00 | - |
| `hot-key-contention` | 32 | 258 | 42.6 | 0 | 0.00% | 614.77 | 3116.23 | 0.00 | - |
| `hot-key-contention` | 64 | 310 | 45.9 | 0 | 0.00% | 742.96 | 4724.61 | 0.00 | - |
| `hot-key-contention` | 128 | 492 | 62.9 | 25 | 5.08% | 293.00 | 5591.19 | 5666.02 | namespace_lock_timeout:25 |
| `hot-key-contention` | 256 | 599 | 72.7 | 90 | 15.02% | 696.95 | 6565.64 | 6415.89 | namespace_lock_timeout:90 |
| `multipart-blitz` | 32 | 114 | 9.5 | 0 | 0.00% | 1774.39 | 7543.87 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 9.2 | 0 | 0.00% | 3759.68 | 14993.32 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 8.6 | 2 | 0.44% | 7073.69 | 34052.76 | 19254.83 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 688 | 8.1 | 1 | 0.15% | 13041.62 | 30622.29 | 27174.32 | storage_write_quorum:1 |
| `read-list-saturation` | 64 | 1480 | 276.5 | 0 | 0.00% | 187.40 | 738.80 | 0.00 | - |
| `read-list-saturation` | 128 | 1897 | 325.9 | 0 | 0.00% | 248.75 | 1768.14 | 0.00 | - |
| `read-list-saturation` | 256 | 2264 | 364.6 | 0 | 0.00% | 399.95 | 3539.22 | 0.00 | - |
| `read-list-saturation` | 512 | 2680 | 372.7 | 0 | 0.00% | 689.12 | 5937.05 | 0.00 | - |
| `mixed-release-gate` | 64 | 753 | 98.1 | 0 | 0.00% | 198.74 | 3731.88 | 0.00 | - |
| `mixed-release-gate` | 128 | 694 | 91.3 | 0 | 0.00% | 502.70 | 7474.25 | 0.00 | - |
| `mixed-release-gate` | 256 | 457 | 34.9 | 0 | 0.00% | 2936.02 | 13022.94 | 0.00 | - |
| `mixed-release-gate` | 512 | 595 | 25.4 | 72 | 12.10% | 7444.09 | 23238.44 | 7668.57 | namespace_lock_timeout:2, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:10, storage_read_quorum:31, storage_timeout:28 |
| `readiness-recovery` | 64 | 1138 | 90.1 | 20 | 1.76% | 207.23 | 4502.74 | 1.73 | readiness_pending:19, service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 336 | 336 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 289 | 289 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 623 | 623 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 299 | 299 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1057 | 1057 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 330 | 330 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 692 | 692 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 431 | 431 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 22 | 22 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 116 | 56 | 60 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 47 | 23 | 24 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 73 | 73 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 37 | 37 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 121 | 56 | 65 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 62 | 36 | 26 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 90 | 90 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 40 | 37 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 128 | measured | GetObject | 221 | 123 | 98 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 128 | 71 | 57 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 103 | 81 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | DeleteObject | 43 | 29 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | GetObject | 282 | 95 | 187 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 128 | 45 | 83 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 146 | 70 | 0 | 0 | 0 | namespace_lock_timeout: 76 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 14 | 14 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 81 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 42 | 0 | 3 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 11 | 0 | 56 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1123 | 1123 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 357 | 357 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1603 | 1603 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 294 | 294 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2025 | 2025 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 239 | 239 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2391 | 2391 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 289 | 289 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 18 | 18 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 563 | 563 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 511 | 511 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 67 | 67 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 102 | 102 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 308 | 308 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 29 | 29 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 107 | 107 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 14 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 10 |
| mixed-release-gate | 512 | measured | GetObject | 313 | 266 | 0 | 0 | 0 | storage_read_quorum: 31, storage_timeout: 16 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 205 | 191 | 0 | 0 | 0 | namespace_lock_timeout: 2, storage_timeout: 12 |
| readiness-recovery | 64 | measured | DeleteObjects | 23 | 22 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| readiness-recovery | 64 | measured | GetObject | 568 | 568 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 31 | 31 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 232 | 232 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 8 | 3 | 0 | 4 | 0 | readiness_pending: 1 |
| readiness-recovery | 64 | restart target | GetObject | 192 | 56 | 0 | 136 | 0 |  |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 10 | 6 | 0 | 4 | 0 |  |
| readiness-recovery | 64 | restart target | PutObject | 74 | 40 | 0 | 16 | 0 | readiness_pending: 18 |

Recovery c=64: 0 cluster-only observations, 2 successful writes in 2 post-readiness probes, verified=true.
