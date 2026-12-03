# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:44051, http://127.0.0.1:44985, http://127.0.0.1:36617, http://127.0.0.1:42829`)
- **Total Requests (Zero-Retry)**: `19671` | **Total 503**: `425` (`2.160%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1278`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 2/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `disk_full` | 152 | 35.76% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 2 | `namespace_lock_timeout` | 131 | 30.82% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `readiness_pending` | 118 | 27.76% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 4 | `service_unavailable_unattributed` | 11 | 2.59% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `storage_write_quorum` | 11 | 2.59% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 6 | `service_unavailable_5s_timeout_cliff` | 2 | 0.47% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 797 | 145.8 | 0 | 0.00% | 459.23 | 869.87 | 0.00 | - |
| `small-put-storm` | 128 | 890 | 153.4 | 0 | 0.00% | 675.96 | 1766.41 | 0.00 | - |
| `small-put-storm` | 256 | 1016 | 155.4 | 0 | 0.00% | 992.65 | 4015.58 | 0.00 | - |
| `small-put-storm` | 512 | 1170 | 165.5 | 0 | 0.00% | 1695.89 | 7056.86 | 0.00 | - |
| `hot-key-contention` | 32 | 409 | 67.4 | 0 | 0.00% | 277.91 | 2492.17 | 0.00 | - |
| `hot-key-contention` | 64 | 543 | 76.2 | 0 | 0.00% | 208.92 | 4552.39 | 0.00 | - |
| `hot-key-contention` | 128 | 830 | 99.2 | 22 | 2.65% | 255.56 | 4822.10 | 5743.32 | namespace_lock_timeout:22 |
| `hot-key-contention` | 256 | 619 | 79.0 | 105 | 16.96% | 2607.09 | 6610.48 | 6408.42 | namespace_lock_timeout:105 |
| `multipart-blitz` | 32 | 122 | 9.9 | 0 | 0.00% | 1550.75 | 8212.15 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 11.2 | 0 | 0.00% | 2392.29 | 13471.40 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.4 | 2 | 0.44% | 5126.45 | 28409.63 | 17614.91 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 655 | 10.6 | 2 | 0.31% | 7231.73 | 33922.44 | 27166.99 | namespace_lock_timeout:2 |
| `read-list-saturation` | 64 | 1554 | 295.4 | 0 | 0.00% | 164.28 | 728.78 | 0.00 | - |
| `read-list-saturation` | 128 | 1823 | 326.3 | 0 | 0.00% | 252.78 | 1750.41 | 0.00 | - |
| `read-list-saturation` | 256 | 2259 | 378.1 | 0 | 0.00% | 367.71 | 3814.89 | 0.00 | - |
| `read-list-saturation` | 512 | 2710 | 354.9 | 0 | 0.00% | 667.82 | 6074.75 | 0.00 | - |
| `mixed-release-gate` | 64 | 592 | 79.6 | 0 | 0.00% | 393.25 | 3697.79 | 0.00 | - |
| `mixed-release-gate` | 128 | 619 | 66.3 | 0 | 0.00% | 686.87 | 8645.10 | 0.00 | - |
| `mixed-release-gate` | 256 | 486 | 38.7 | 8 | 1.65% | 2400.52 | 12508.12 | 7973.07 | service_unavailable_5s_timeout_cliff:2, service_unavailable_unattributed:6 |
| `mixed-release-gate` | 512 | 747 | 89.8 | 167 | 22.36% | 3627.18 | 8254.20 | 7740.96 | disk_full:152, service_unavailable_unattributed:4, storage_write_quorum:11 |
| `readiness-recovery` | 64 | 1144 | 86.6 | 119 | 10.40% | 305.83 | 4379.55 | 2.93 | readiness_pending:118, service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 332 | 332 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 465 | 465 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 444 | 444 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 446 | 446 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 549 | 549 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 467 | 467 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 690 | 690 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 480 | 480 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 36 | 36 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 186 | 106 | 80 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 86 | 52 | 34 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 101 | 101 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 43 | 43 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 291 | 167 | 124 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 125 | 65 | 60 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 84 | 84 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 42 | 38 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 128 | measured | GetObject | 467 | 212 | 255 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 216 | 106 | 110 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 105 | 87 | 0 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 256 | measured | DeleteObject | 38 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 256 | measured | GetObject | 305 | 111 | 194 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 146 | 56 | 90 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 130 | 45 | 0 | 0 | 0 | namespace_lock_timeout: 85 |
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
| multipart-blitz | 128 | measured | PutObject | 46 | 44 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 3 | 0 | 63 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 192 | measured | UploadPart | 311 | 307 | 0 | 4 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 32 | 0 | 7 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1176 | 1176 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 378 | 378 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1543 | 1543 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 280 | 280 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2013 | 2013 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 246 | 246 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2423 | 2423 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 287 | 287 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 17 | 17 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 392 | 392 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 143 | 143 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 11 | 11 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 459 | 459 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 108 | 108 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 5 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2, service_unavailable_unattributed: 6 |
| mixed-release-gate | 256 | measured | GetObject | 338 | 338 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 27 | 27 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 108 | 108 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 26 | 22 | 0 | 0 | 0 | service_unavailable_unattributed: 4 |
| mixed-release-gate | 512 | measured | GetObject | 410 | 410 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 255 | 0 | 0 | 0 | 92 | disk_full: 152, storage_write_quorum: 11 |
| readiness-recovery | 64 | measured | DeleteObjects | 32 | 31 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| readiness-recovery | 64 | measured | GetObject | 531 | 531 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 254 | 254 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 9 | 1 | 0 | 3 | 0 | readiness_pending: 5 |
| readiness-recovery | 64 | restart target | GetObject | 185 | 41 | 0 | 63 | 0 | readiness_pending: 81 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 10 | 4 | 0 | 4 | 0 | readiness_pending: 2 |
| readiness-recovery | 64 | restart target | PutObject | 82 | 38 | 0 | 14 | 0 | readiness_pending: 30 |

Recovery c=64: 6 cluster-only observations, 1 successful writes in 1 post-readiness probes, verified=true.
