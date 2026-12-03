# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:43243, http://127.0.0.1:46747, http://127.0.0.1:41635, http://127.0.0.1:34797`)
- **Total Requests (Zero-Retry)**: `17232` | **Total 503**: `796` (`4.619%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1300`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 97 measured attempts, 53 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 25/97 first-attempt failures (limit 25.000%), including 12 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 52/136 first-attempt failures (limit 25.000%), including 20 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 118/231 first-attempt failures (limit 25.000%), including 50 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 4/456 first-attempt failures (limit 0.200%), including 2 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 424 | 53.27% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 232 | 29.15% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_read_quorum` | 65 | 8.17% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `storage_timeout` | 61 | 7.66% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `service_unavailable_unattributed` | 14 | 1.76% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 733 | 135.5 | 0 | 0.00% | 449.48 | 1018.30 | 0.00 | - |
| `small-put-storm` | 128 | 828 | 141.7 | 0 | 0.00% | 707.90 | 2120.26 | 0.00 | - |
| `small-put-storm` | 256 | 944 | 151.7 | 0 | 0.00% | 1124.73 | 5350.71 | 0.00 | - |
| `small-put-storm` | 512 | 1123 | 158.5 | 0 | 0.00% | 1845.56 | 6945.00 | 0.00 | - |
| `hot-key-contention` | 32 | 97 | 11.7 | 25 | 25.77% | 1028.45 | 5001.62 | 5016.20 | namespace_lock_timeout:25 |
| `hot-key-contention` | 64 | 136 | 16.7 | 52 | 38.24% | 463.39 | 4953.77 | 5019.99 | namespace_lock_timeout:52 |
| `hot-key-contention` | 128 | 231 | 29.5 | 118 | 51.08% | 261.26 | 4041.94 | 5087.97 | namespace_lock_timeout:118 |
| `hot-key-contention` | 256 | 411 | 50.7 | 225 | 54.74% | 517.00 | 4958.94 | 5616.89 | namespace_lock_timeout:225 |
| `multipart-blitz` | 32 | 116 | 9.8 | 0 | 0.00% | 1425.16 | 7842.17 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 11.3 | 0 | 0.00% | 2859.67 | 13760.21 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.6 | 2 | 0.44% | 5184.14 | 28368.78 | 16106.69 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 565 | 9.6 | 1 | 0.18% | 6207.87 | 34471.64 | 19199.43 | namespace_lock_timeout:1 |
| `read-list-saturation` | 64 | 1290 | 244.2 | 0 | 0.00% | 206.76 | 817.89 | 0.00 | - |
| `read-list-saturation` | 128 | 1801 | 321.9 | 0 | 0.00% | 272.63 | 1519.42 | 0.00 | - |
| `read-list-saturation` | 256 | 2164 | 346.5 | 0 | 0.00% | 428.94 | 3572.16 | 0.00 | - |
| `read-list-saturation` | 512 | 2405 | 339.3 | 0 | 0.00% | 812.68 | 6250.74 | 0.00 | - |
| `mixed-release-gate` | 64 | 538 | 72.2 | 0 | 0.00% | 430.97 | 3379.82 | 0.00 | - |
| `mixed-release-gate` | 128 | 576 | 62.8 | 0 | 0.00% | 838.51 | 5520.22 | 0.00 | - |
| `mixed-release-gate` | 256 | 520 | 42.4 | 1 | 0.19% | 2041.56 | 12229.04 | 10501.41 | namespace_lock_timeout:1 |
| `mixed-release-gate` | 512 | 654 | 26.0 | 139 | 21.25% | 5881.85 | 24957.22 | 7817.74 | service_unavailable_unattributed:13, storage_read_quorum:65, storage_timeout:61 |
| `readiness-recovery` | 64 | 1414 | 122.3 | 233 | 16.48% | 277.03 | 4120.22 | 3.00 | readiness_pending:232, service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 311 | 311 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 422 | 422 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 414 | 414 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 414 | 414 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 506 | 506 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 438 | 438 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 632 | 632 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 491 | 491 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 7 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 35 | 12 | 15 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 32 | measured | HeadObject | 12 | 4 | 4 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 43 | 31 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 16 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 53 | 23 | 17 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 64 | measured | HeadObject | 20 | 8 | 5 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 47 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 27 |
| hot-key-contention | 128 | measured | DeleteObject | 16 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 128 | measured | GetObject | 105 | 50 | 21 | 0 | 0 | namespace_lock_timeout: 34 |
| hot-key-contention | 128 | measured | HeadObject | 43 | 18 | 9 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | PutObject | 67 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 57 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 256 | measured | GetObject | 178 | 88 | 24 | 0 | 0 | namespace_lock_timeout: 66 |
| hot-key-contention | 256 | measured | HeadObject | 71 | 38 | 6 | 0 | 0 | namespace_lock_timeout: 27 |
| hot-key-contention | 256 | measured | PutObject | 131 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 111 |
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
| multipart-blitz | 128 | measured | PutObject | 46 | 42 | 0 | 2 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 17 | 0 | 50 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 192 | measured | UploadPart | 251 | 222 | 0 | 29 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 27 | 0 | 12 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 984 | 984 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 306 | 306 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1502 | 1502 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 299 | 299 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1922 | 1922 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 242 | 242 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2142 | 2142 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 263 | 263 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 357 | 357 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 12 | 12 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 402 | 402 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 121 | 121 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 366 | 366 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 26 | 26 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 115 | 114 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 12 | 0 | 0 | 0 | service_unavailable_unattributed: 13 |
| mixed-release-gate | 512 | measured | GetObject | 369 | 295 | 0 | 0 | 0 | storage_read_quorum: 65, storage_timeout: 9 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 208 | 156 | 0 | 0 | 0 | storage_timeout: 52 |
| readiness-recovery | 64 | measured | DeleteObjects | 31 | 30 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| readiness-recovery | 64 | measured | GetObject | 744 | 744 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 37 | 37 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 248 | 248 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 18 | 0 | 0 | 5 | 0 | readiness_pending: 13 |
| readiness-recovery | 64 | restart target | GetObject | 236 | 36 | 0 | 45 | 0 | readiness_pending: 155 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 18 | 9 | 0 | 4 | 0 | readiness_pending: 5 |
| readiness-recovery | 64 | restart target | PutObject | 82 | 10 | 0 | 13 | 0 | readiness_pending: 59 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
