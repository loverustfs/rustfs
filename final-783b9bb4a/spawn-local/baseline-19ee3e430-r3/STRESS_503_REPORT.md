# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:36949, http://127.0.0.1:33813, http://127.0.0.1:36339, http://127.0.0.1:44043`)
- **Total Requests (Zero-Retry)**: `17547` | **Total 503**: `608` (`3.465%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1314`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 92 measured attempts, 47 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 24/92 first-attempt failures (limit 25.000%), including 11 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 60/160 first-attempt failures (limit 25.000%), including 29 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 114/253 first-attempt failures (limit 25.000%), including 45 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 2/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: 2/881 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 431 | 70.89% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 131 | 21.55% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_read_quorum` | 33 | 5.43% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_unattributed` | 9 | 1.48% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `storage_timeout` | 2 | 0.33% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 6 | `storage_write_quorum` | 2 | 0.33% | `>12.5s (30s_rpc_or_stall)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 747 | 139.0 | 0 | 0.00% | 465.21 | 907.58 | 0.00 | - |
| `small-put-storm` | 128 | 853 | 145.0 | 0 | 0.00% | 764.26 | 1877.18 | 0.00 | - |
| `small-put-storm` | 256 | 951 | 158.1 | 0 | 0.00% | 1016.08 | 3754.09 | 0.00 | - |
| `small-put-storm` | 512 | 1157 | 160.3 | 0 | 0.00% | 1802.33 | 7040.81 | 0.00 | - |
| `hot-key-contention` | 32 | 92 | 11.6 | 24 | 26.09% | 1301.95 | 5041.89 | 5017.84 | namespace_lock_timeout:24 |
| `hot-key-contention` | 64 | 160 | 21.3 | 60 | 37.50% | 135.52 | 4024.79 | 5016.30 | namespace_lock_timeout:60 |
| `hot-key-contention` | 128 | 253 | 33.5 | 114 | 45.06% | 247.87 | 4881.31 | 5021.59 | namespace_lock_timeout:114 |
| `hot-key-contention` | 256 | 465 | 54.9 | 230 | 49.46% | 430.05 | 4839.73 | 5868.61 | namespace_lock_timeout:230 |
| `multipart-blitz` | 32 | 117 | 9.8 | 0 | 0.00% | 1440.77 | 8332.35 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 11.3 | 0 | 0.00% | 2722.98 | 13822.97 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.6 | 2 | 0.44% | 5763.55 | 30674.35 | 19059.74 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 625 | 10.3 | 1 | 0.16% | 6859.94 | 34838.15 | 28082.33 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1369 | 259.2 | 0 | 0.00% | 201.65 | 664.91 | 0.00 | - |
| `read-list-saturation` | 128 | 1786 | 315.0 | 0 | 0.00% | 264.43 | 1550.94 | 0.00 | - |
| `read-list-saturation` | 256 | 2190 | 354.0 | 0 | 0.00% | 404.83 | 3962.54 | 0.00 | - |
| `read-list-saturation` | 512 | 2588 | 337.2 | 0 | 0.00% | 794.69 | 6243.05 | 0.00 | - |
| `mixed-release-gate` | 64 | 554 | 75.6 | 0 | 0.00% | 453.48 | 3101.25 | 0.00 | - |
| `mixed-release-gate` | 128 | 721 | 83.5 | 0 | 0.00% | 473.59 | 7607.96 | 0.00 | - |
| `mixed-release-gate` | 256 | 422 | 34.0 | 2 | 0.47% | 3536.74 | 12356.19 | 6616.41 | service_unavailable_unattributed:2 |
| `mixed-release-gate` | 512 | 637 | 23.5 | 42 | 6.59% | 7492.20 | 26941.58 | 6392.72 | service_unavailable_unattributed:5, storage_read_quorum:33, storage_timeout:2, storage_write_quorum:2 |
| `readiness-recovery` | 64 | 1174 | 94.2 | 133 | 11.33% | 255.30 | 3886.06 | 2.22 | readiness_pending:131, service_unavailable_unattributed:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 311 | 311 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 436 | 436 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 428 | 428 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 425 | 425 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 528 | 528 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 423 | 423 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 662 | 662 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 495 | 495 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 4 | 2 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 37 | 13 | 17 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 32 | measured | HeadObject | 14 | 6 | 4 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 37 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 67 | 45 | 1 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 64 | measured | HeadObject | 30 | 22 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 49 | 24 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 19 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | GetObject | 110 | 57 | 22 | 0 | 0 | namespace_lock_timeout: 31 |
| hot-key-contention | 128 | measured | HeadObject | 47 | 26 | 7 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 77 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 57 |
| hot-key-contention | 256 | measured | DeleteObject | 29 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 256 | measured | GetObject | 221 | 123 | 36 | 0 | 0 | namespace_lock_timeout: 62 |
| hot-key-contention | 256 | measured | HeadObject | 95 | 52 | 11 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 120 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 113 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 17 | 17 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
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
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 103 | 103 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 11 | 0 | 56 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 291 | 286 | 0 | 5 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 23 | 0 | 16 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1033 | 1033 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 336 | 336 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1496 | 1496 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 290 | 290 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1964 | 1964 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 226 | 226 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2298 | 2298 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 290 | 290 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 365 | 365 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 134 | 134 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 527 | 527 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 65 | 65 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 115 | 115 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 11 | 0 | 0 | 0 | service_unavailable_unattributed: 2 |
| mixed-release-gate | 256 | measured | GetObject | 277 | 277 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 27 | 27 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 105 | 105 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 20 | 0 | 0 | 0 | service_unavailable_unattributed: 5 |
| mixed-release-gate | 512 | measured | GetObject | 352 | 317 | 0 | 0 | 0 | storage_read_quorum: 33, storage_timeout: 2 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 208 | 206 | 0 | 0 | 0 | storage_write_quorum: 2 |
| readiness-recovery | 64 | measured | DeleteObjects | 31 | 29 | 0 | 0 | 0 | service_unavailable_unattributed: 2 |
| readiness-recovery | 64 | measured | GetObject | 564 | 564 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 34 | 34 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 252 | 252 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 12 | 0 | 0 | 6 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | GetObject | 183 | 54 | 0 | 48 | 0 | readiness_pending: 81 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 12 | 7 | 0 | 5 | 0 |  |
| readiness-recovery | 64 | restart target | PutObject | 86 | 27 | 0 | 15 | 0 | readiness_pending: 44 |

Recovery c=64: 12 cluster-only observations, 1 successful writes in 1 post-readiness probes, verified=true.
