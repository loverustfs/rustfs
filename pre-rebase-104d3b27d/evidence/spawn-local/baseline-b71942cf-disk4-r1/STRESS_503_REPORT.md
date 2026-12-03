# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:41103, http://127.0.0.1:38087, http://127.0.0.1:36731, http://127.0.0.1:33059`)
- **Total Requests (Zero-Retry)**: `18543` | **Total 503**: `592` (`3.193%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1302`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 88 measured attempts, 46 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 23/88 first-attempt failures (limit 25.000%), including 12 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 57/150 first-attempt failures (limit 25.000%), including 26 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 101/238 first-attempt failures (limit 25.000%), including 33 failures subject to the ordinary budget (limit 0.200%)
- mixed-release-gate c=128: 2/622 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 395 | 66.72% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 185 | 31.25% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `service_unavailable_unattributed` | 4 | 0.68% | `>12.5s (30s_rpc_or_stall)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 4 | `storage_timeout` | 4 | 0.68% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `service_unavailable_5s_timeout_cliff` | 2 | 0.34% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `internode_rpc_unavailable_3s_window` | 1 | 0.17% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `storage_read_quorum` | 1 | 0.17% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 792 | 147.6 | 0 | 0.00% | 431.37 | 856.53 | 0.00 | - |
| `small-put-storm` | 128 | 891 | 155.8 | 0 | 0.00% | 658.49 | 1881.64 | 0.00 | - |
| `small-put-storm` | 256 | 1031 | 165.4 | 0 | 0.00% | 1023.19 | 3521.66 | 0.00 | - |
| `small-put-storm` | 512 | 1212 | 165.4 | 0 | 0.00% | 1720.26 | 7219.42 | 0.00 | - |
| `hot-key-contention` | 32 | 88 | 13.3 | 23 | 26.14% | 1126.37 | 5031.68 | 5010.24 | namespace_lock_timeout:23 |
| `hot-key-contention` | 64 | 150 | 21.7 | 57 | 38.00% | 142.06 | 4907.85 | 5015.28 | namespace_lock_timeout:57 |
| `hot-key-contention` | 128 | 238 | 33.2 | 101 | 42.44% | 270.04 | 4082.40 | 5471.18 | namespace_lock_timeout:101 |
| `hot-key-contention` | 256 | 437 | 57.1 | 209 | 47.83% | 1595.26 | 5004.42 | 5899.94 | namespace_lock_timeout:209 |
| `multipart-blitz` | 32 | 123 | 9.9 | 0 | 0.00% | 1370.24 | 8418.28 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 11.5 | 0 | 0.00% | 2551.57 | 12434.84 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.6 | 0 | 0.00% | 5322.48 | 26088.63 | 0.00 | - |
| `multipart-blitz` | 192 | 634 | 10.2 | 4 | 0.63% | 7326.95 | 33784.22 | 33470.59 | namespace_lock_timeout:4 |
| `read-list-saturation` | 64 | 1443 | 273.0 | 0 | 0.00% | 187.54 | 779.04 | 0.00 | - |
| `read-list-saturation` | 128 | 1851 | 333.4 | 0 | 0.00% | 255.42 | 1583.01 | 0.00 | - |
| `read-list-saturation` | 256 | 2326 | 376.6 | 0 | 0.00% | 364.48 | 3004.65 | 0.00 | - |
| `read-list-saturation` | 512 | 2670 | 359.7 | 0 | 0.00% | 744.77 | 6250.61 | 0.00 | - |
| `mixed-release-gate` | 64 | 665 | 93.9 | 0 | 0.00% | 338.76 | 2971.96 | 0.00 | - |
| `mixed-release-gate` | 128 | 622 | 63.4 | 2 | 0.32% | 703.39 | 6252.53 | 3353.68 | internode_rpc_unavailable_3s_window:1, service_unavailable_unattributed:1 |
| `mixed-release-gate` | 256 | 562 | 43.9 | 2 | 0.36% | 1939.32 | 12214.66 | 6445.03 | service_unavailable_5s_timeout_cliff:2 |
| `mixed-release-gate` | 512 | 673 | 25.3 | 9 | 1.34% | 5401.24 | 26505.21 | 9219.12 | namespace_lock_timeout:1, service_unavailable_unattributed:3, storage_read_quorum:1, storage_timeout:4 |
| `readiness-recovery` | 64 | 1451 | 127.5 | 185 | 12.75% | 232.73 | 4311.61 | 3.90 | readiness_pending:185 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 329 | 329 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 463 | 463 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 454 | 454 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 437 | 437 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 553 | 553 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 478 | 478 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 693 | 693 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 519 | 519 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 7 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 29 | 5 | 15 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 32 | measured | HeadObject | 15 | 8 | 4 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 37 | 28 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 64 | measured | DeleteObject | 11 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 64 | measured | GetObject | 66 | 35 | 13 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 64 | measured | HeadObject | 25 | 15 | 2 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 48 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 27 |
| hot-key-contention | 128 | measured | DeleteObject | 19 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | GetObject | 101 | 36 | 46 | 0 | 0 | namespace_lock_timeout: 19 |
| hot-key-contention | 128 | measured | HeadObject | 51 | 16 | 21 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 67 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 59 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | GetObject | 195 | 32 | 110 | 0 | 0 | namespace_lock_timeout: 53 |
| hot-key-contention | 256 | measured | HeadObject | 90 | 26 | 44 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 256 | measured | PutObject | 121 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 18 | 18 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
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
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 106 | 106 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 7 | 0 | 57 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 192 | measured | UploadPart | 297 | 279 | 0 | 18 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1097 | 1097 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 346 | 346 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1543 | 1543 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 308 | 308 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2062 | 2062 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 264 | 264 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2390 | 2390 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 280 | 280 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 22 | 22 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 452 | 452 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 150 | 150 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 14 | 12 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1, service_unavailable_unattributed: 1 |
| mixed-release-gate | 128 | measured | GetObject | 445 | 445 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 42 | 42 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 121 | 121 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 11 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2 |
| mixed-release-gate | 256 | measured | GetObject | 400 | 400 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 30 | 30 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 119 | 119 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 22 | 0 | 0 | 0 | service_unavailable_unattributed: 3 |
| mixed-release-gate | 512 | measured | GetObject | 387 | 386 | 0 | 0 | 0 | storage_read_quorum: 1 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 209 | 204 | 0 | 0 | 0 | namespace_lock_timeout: 1, storage_timeout: 4 |
| readiness-recovery | 64 | measured | DeleteObjects | 37 | 37 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | GetObject | 749 | 749 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 262 | 262 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 14 | 0 | 0 | 4 | 0 | readiness_pending: 10 |
| readiness-recovery | 64 | restart target | GetObject | 244 | 80 | 0 | 55 | 0 | readiness_pending: 109 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 11 | 5 | 0 | 5 | 0 | readiness_pending: 1 |
| readiness-recovery | 64 | restart target | PutObject | 94 | 9 | 0 | 20 | 0 | readiness_pending: 65 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
