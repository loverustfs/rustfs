# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:41105, http://127.0.0.1:45477, http://127.0.0.1:37195, http://127.0.0.1:33761`)
- **Total Requests (Zero-Retry)**: `17464` | **Total 503**: `728` (`4.169%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1318`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 22/105 first-attempt failures (limit 25.000%), including 8 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 53/163 first-attempt failures (limit 25.000%), including 22 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 115/216 first-attempt failures (limit 25.000%), including 48 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 1/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 439 | 60.30% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 234 | 32.14% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_read_quorum` | 33 | 4.53% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `storage_timeout` | 9 | 1.24% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `service_unavailable_5s_timeout_cliff` | 8 | 1.10% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_unattributed` | 5 | 0.69% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 760 | 139.0 | 0 | 0.00% | 471.31 | 893.22 | 0.00 | - |
| `small-put-storm` | 128 | 858 | 148.1 | 0 | 0.00% | 675.87 | 1889.83 | 0.00 | - |
| `small-put-storm` | 256 | 988 | 149.6 | 0 | 0.00% | 1053.84 | 4099.35 | 0.00 | - |
| `small-put-storm` | 512 | 1162 | 149.1 | 0 | 0.00% | 2166.28 | 7570.65 | 0.00 | - |
| `hot-key-contention` | 32 | 105 | 15.3 | 22 | 20.95% | 329.35 | 4776.35 | 5023.70 | namespace_lock_timeout:22 |
| `hot-key-contention` | 64 | 163 | 23.5 | 53 | 32.52% | 112.95 | 4990.02 | 5033.64 | namespace_lock_timeout:53 |
| `hot-key-contention` | 128 | 216 | 27.4 | 115 | 53.24% | 243.21 | 4898.84 | 5404.62 | namespace_lock_timeout:115 |
| `hot-key-contention` | 256 | 470 | 61.2 | 213 | 45.32% | 510.87 | 2646.07 | 6059.11 | namespace_lock_timeout:213 |
| `multipart-blitz` | 32 | 116 | 10.1 | 0 | 0.00% | 1445.25 | 7861.17 | 0.00 | - |
| `multipart-blitz` | 64 | 229 | 11.3 | 0 | 0.00% | 2492.12 | 13724.12 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.6 | 1 | 0.22% | 5620.17 | 28668.81 | 18907.81 | namespace_lock_timeout:1 |
| `multipart-blitz` | 192 | 661 | 10.6 | 3 | 0.45% | 7520.82 | 34513.61 | 29614.71 | namespace_lock_timeout:3 |
| `read-list-saturation` | 64 | 1268 | 242.9 | 0 | 0.00% | 214.15 | 972.75 | 0.00 | - |
| `read-list-saturation` | 128 | 1818 | 327.0 | 0 | 0.00% | 264.62 | 1662.81 | 0.00 | - |
| `read-list-saturation` | 256 | 2251 | 373.7 | 0 | 0.00% | 401.11 | 3588.73 | 0.00 | - |
| `read-list-saturation` | 512 | 2447 | 341.1 | 0 | 0.00% | 801.94 | 6325.15 | 0.00 | - |
| `mixed-release-gate` | 64 | 536 | 68.2 | 0 | 0.00% | 429.16 | 3897.00 | 0.00 | - |
| `mixed-release-gate` | 128 | 565 | 56.4 | 0 | 0.00% | 804.58 | 8223.39 | 0.00 | - |
| `mixed-release-gate` | 256 | 416 | 31.5 | 0 | 0.00% | 3894.46 | 13171.44 | 0.00 | - |
| `mixed-release-gate` | 512 | 570 | 22.8 | 85 | 14.91% | 8848.35 | 24863.46 | 7096.75 | namespace_lock_timeout:32, service_unavailable_5s_timeout_cliff:6, service_unavailable_unattributed:5, storage_read_quorum:33, storage_timeout:9 |
| `readiness-recovery` | 64 | 1409 | 102.3 | 236 | 16.75% | 283.37 | 3528.97 | 3.35 | readiness_pending:234, service_unavailable_5s_timeout_cliff:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 318 | 318 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 442 | 442 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 432 | 432 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 426 | 426 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 530 | 530 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 458 | 458 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 631 | 631 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 531 | 531 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 10 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 46 | 18 | 23 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 32 | measured | HeadObject | 15 | 8 | 4 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 34 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 64 | measured | DeleteObject | 15 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 77 | 44 | 18 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 64 | measured | HeadObject | 33 | 21 | 5 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 38 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 128 | measured | DeleteObject | 16 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 128 | measured | GetObject | 92 | 30 | 31 | 0 | 0 | namespace_lock_timeout: 31 |
| hot-key-contention | 128 | measured | HeadObject | 43 | 15 | 11 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 128 | measured | PutObject | 65 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 60 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 256 | measured | GetObject | 212 | 40 | 129 | 0 | 0 | namespace_lock_timeout: 43 |
| hot-key-contention | 256 | measured | HeadObject | 111 | 20 | 65 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 256 | measured | PutObject | 116 | 0 | 0 | 0 | 0 | namespace_lock_timeout: 116 |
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
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 115 | 115 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 7 | 0 | 58 | 0 | namespace_lock_timeout: 3 |
| multipart-blitz | 192 | measured | UploadPart | 315 | 311 | 0 | 4 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 34 | 0 | 5 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 974 | 974 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 294 | 294 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1534 | 1534 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 284 | 284 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2006 | 2006 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 245 | 245 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2195 | 2195 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 252 | 252 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 16 | 16 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 348 | 348 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 396 | 396 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 116 | 116 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 271 | 271 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 27 | 27 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 105 | 105 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 14 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 6, service_unavailable_unattributed: 5 |
| mixed-release-gate | 512 | measured | GetObject | 289 | 254 | 0 | 0 | 0 | namespace_lock_timeout: 1, storage_read_quorum: 33, storage_timeout: 1 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 204 | 165 | 0 | 0 | 0 | namespace_lock_timeout: 31, storage_timeout: 8 |
| readiness-recovery | 64 | measured | DeleteObjects | 35 | 33 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2 |
| readiness-recovery | 64 | measured | GetObject | 657 | 657 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 44 | 44 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 320 | 320 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 13 | 0 | 0 | 4 | 0 | readiness_pending: 9 |
| readiness-recovery | 64 | restart target | GetObject | 227 | 36 | 0 | 51 | 0 | readiness_pending: 140 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 11 | 1 | 0 | 7 | 0 | readiness_pending: 3 |
| readiness-recovery | 64 | restart target | PutObject | 102 | 3 | 0 | 17 | 0 | readiness_pending: 82 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
