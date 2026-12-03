# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:46695, http://127.0.0.1:35653, http://127.0.0.1:46221, http://127.0.0.1:36831`)
- **Total Requests (Zero-Retry)**: `18684` | **Total 503**: `346` (`1.852%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1307`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 5/456 first-attempt failures (limit 0.200%), including 1 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 209 | 60.40% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 92 | 26.59% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_read_quorum` | 39 | 11.27% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_5s_timeout_cliff` | 3 | 0.87% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `service_unavailable_unattributed` | 2 | 0.58% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `storage_timeout` | 1 | 0.29% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 757 | 139.3 | 0 | 0.00% | 458.00 | 897.87 | 0.00 | - |
| `small-put-storm` | 128 | 834 | 145.3 | 0 | 0.00% | 711.16 | 1872.22 | 0.00 | - |
| `small-put-storm` | 256 | 995 | 149.9 | 0 | 0.00% | 1188.93 | 4080.30 | 0.00 | - |
| `small-put-storm` | 512 | 1129 | 157.0 | 0 | 0.00% | 2000.70 | 7158.81 | 0.00 | - |
| `hot-key-contention` | 32 | 443 | 75.1 | 0 | 0.00% | 263.84 | 1836.21 | 0.00 | - |
| `hot-key-contention` | 64 | 421 | 64.4 | 0 | 0.00% | 263.52 | 4472.60 | 0.00 | - |
| `hot-key-contention` | 128 | 550 | 66.3 | 9 | 1.64% | 1513.00 | 5485.99 | 5639.52 | namespace_lock_timeout:9 |
| `hot-key-contention` | 256 | 739 | 77.0 | 74 | 10.01% | 1031.75 | 6563.66 | 6578.51 | namespace_lock_timeout:74 |
| `multipart-blitz` | 32 | 120 | 10.7 | 0 | 0.00% | 1364.76 | 7415.42 | 0.00 | - |
| `multipart-blitz` | 64 | 228 | 11.3 | 0 | 0.00% | 3223.60 | 12404.20 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 4 | 0.88% | 5670.96 | 30557.08 | 17991.13 | namespace_lock_timeout:4 |
| `multipart-blitz` | 192 | 625 | 10.1 | 1 | 0.16% | 6599.59 | 34608.82 | 31978.54 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1469 | 277.1 | 0 | 0.00% | 188.86 | 643.99 | 0.00 | - |
| `read-list-saturation` | 128 | 1618 | 292.0 | 0 | 0.00% | 288.66 | 1600.55 | 0.00 | - |
| `read-list-saturation` | 256 | 2201 | 357.0 | 0 | 0.00% | 409.50 | 3630.41 | 0.00 | - |
| `read-list-saturation` | 512 | 2543 | 341.3 | 0 | 0.00% | 777.98 | 6222.32 | 0.00 | - |
| `mixed-release-gate` | 64 | 547 | 74.1 | 0 | 0.00% | 440.57 | 3205.47 | 0.00 | - |
| `mixed-release-gate` | 128 | 621 | 77.8 | 0 | 0.00% | 622.58 | 6713.39 | 0.00 | - |
| `mixed-release-gate` | 256 | 452 | 37.7 | 1 | 0.22% | 2972.62 | 11966.70 | 6414.96 | service_unavailable_5s_timeout_cliff:1 |
| `mixed-release-gate` | 512 | 630 | 24.6 | 47 | 7.46% | 7468.73 | 24941.47 | 6837.49 | namespace_lock_timeout:4, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:2, storage_read_quorum:39, storage_timeout:1 |
| `readiness-recovery` | 64 | 1306 | 89.5 | 210 | 16.08% | 334.83 | 3313.48 | 5.09 | readiness_pending:209, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 317 | 317 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 440 | 440 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 423 | 423 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 411 | 411 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 520 | 520 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 475 | 475 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 617 | 617 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 512 | 512 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 36 | 36 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 191 | 114 | 77 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 97 | 48 | 49 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 119 | 119 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 32 | 32 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 203 | 93 | 110 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 94 | 44 | 50 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 92 | 92 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 37 | 37 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | GetObject | 278 | 147 | 131 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 125 | 66 | 59 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 110 | 101 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 256 | measured | DeleteObject | 47 | 33 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | GetObject | 377 | 171 | 206 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 182 | 94 | 88 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 133 | 73 | 0 | 0 | 0 | namespace_lock_timeout: 60 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 15 | 15 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 41 | 0 | 1 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 103 | 103 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 8 | 0 | 59 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 291 | 282 | 0 | 9 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 27 | 0 | 12 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1106 | 1106 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 363 | 363 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1369 | 1369 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 249 | 249 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1965 | 1965 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 236 | 236 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2264 | 2264 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 279 | 279 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 352 | 352 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 140 | 140 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 433 | 433 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 123 | 123 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 13 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 256 | measured | GetObject | 291 | 291 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 107 | 107 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 22 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 2 |
| mixed-release-gate | 512 | measured | GetObject | 346 | 306 | 0 | 0 | 0 | storage_read_quorum: 39, storage_timeout: 1 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 207 | 203 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| readiness-recovery | 64 | measured | DeleteObjects | 40 | 39 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 581 | 581 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 44 | 44 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 314 | 314 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 9 | 0 | 0 | 2 | 0 | readiness_pending: 7 |
| readiness-recovery | 64 | restart target | GetObject | 209 | 49 | 0 | 41 | 0 | readiness_pending: 119 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 15 | 5 | 0 | 4 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | PutObject | 94 | 7 | 0 | 10 | 0 | readiness_pending: 77 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
