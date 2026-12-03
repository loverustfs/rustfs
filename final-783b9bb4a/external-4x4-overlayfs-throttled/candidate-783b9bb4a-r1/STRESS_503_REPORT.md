# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `40595` | **Total 503**: `323` (`0.796%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `812`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=64: 5/242 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 70/297 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `storage_write_quorum` | 235 | 72.76% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 2 | `namespace_lock_timeout` | 88 | 27.24% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1312 | 250.0 | 0 | 0.00% | 373.47 | 479.34 | 0.00 | - |
| `small-put-storm` | 128 | 1343 | 229.3 | 0 | 0.00% | 60.80 | 1214.91 | 0.00 | - |
| `small-put-storm` | 256 | 1958 | 282.3 | 0 | 0.00% | 69.70 | 2735.63 | 0.00 | - |
| `small-put-storm` | 512 | 2076 | 249.7 | 0 | 0.00% | 768.87 | 5298.53 | 0.00 | - |
| `hot-key-contention` | 32 | 497 | 90.8 | 0 | 0.00% | 258.31 | 1632.69 | 0.00 | - |
| `hot-key-contention` | 64 | 661 | 87.3 | 0 | 0.00% | 310.70 | 4142.18 | 0.00 | - |
| `hot-key-contention` | 128 | 945 | 103.3 | 16 | 1.69% | 150.40 | 4898.64 | 5044.39 | namespace_lock_timeout:16 |
| `hot-key-contention` | 256 | 1304 | 132.2 | 72 | 5.52% | 244.10 | 5469.85 | 5563.58 | namespace_lock_timeout:72 |
| `multipart-blitz` | 32 | 153 | 17.7 | 0 | 0.00% | 1477.13 | 2912.05 | 0.00 | - |
| `multipart-blitz` | 64 | 242 | 16.5 | 5 | 2.07% | 2177.38 | 7178.42 | 7209.20 | storage_write_quorum:5 |
| `multipart-blitz` | 128 | 297 | 16.2 | 70 | 23.57% | 2743.23 | 12064.59 | 7332.86 | storage_write_quorum:70 |
| `multipart-blitz` | 192 | 370 | 23.9 | 159 | 42.97% | 4066.75 | 10331.56 | 5924.30 | storage_write_quorum:159 |
| `read-list-saturation` | 64 | 2644 | 506.7 | 0 | 0.00% | 68.25 | 565.02 | 0.00 | - |
| `read-list-saturation` | 128 | 4236 | 719.7 | 0 | 0.00% | 86.36 | 961.02 | 0.00 | - |
| `read-list-saturation` | 256 | 6298 | 1108.2 | 0 | 0.00% | 104.19 | 1470.65 | 0.00 | - |
| `read-list-saturation` | 512 | 7823 | 1292.4 | 0 | 0.00% | 197.70 | 3163.36 | 0.00 | - |
| `mixed-release-gate` | 64 | 1154 | 206.1 | 0 | 0.00% | 78.05 | 1761.77 | 0.00 | - |
| `mixed-release-gate` | 128 | 1864 | 296.8 | 0 | 0.00% | 96.72 | 2181.91 | 0.00 | - |
| `mixed-release-gate` | 256 | 2922 | 402.9 | 0 | 0.00% | 137.21 | 3660.28 | 0.00 | - |
| `mixed-release-gate` | 512 | 2496 | 318.6 | 1 | 0.04% | 326.72 | 6794.55 | 4075.28 | storage_write_quorum:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 511 | 511 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 801 | 801 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 713 | 713 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 630 | 630 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1290 | 1290 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 668 | 668 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1317 | 1317 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 759 | 759 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 52 | 52 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 206 | 81 | 125 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 79 | 44 | 35 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 160 | 160 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 55 | 55 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 333 | 127 | 206 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 156 | 70 | 86 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 117 | 117 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 54 | 50 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 128 | measured | GetObject | 531 | 184 | 347 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 227 | 106 | 121 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 133 | 121 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 256 | measured | DeleteObject | 67 | 49 | 0 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 256 | measured | GetObject | 730 | 459 | 271 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 334 | 199 | 135 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 173 | 119 | 0 | 0 | 0 | namespace_lock_timeout: 54 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 37 | 32 | 0 | 0 | 0 | storage_write_quorum: 5 |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 29 | 29 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 29 | 0 | 0 | 0 | storage_write_quorum: 17 |
| multipart-blitz | 128 | measured | UploadPart | 115 | 83 | 0 | 0 | 0 | storage_write_quorum: 32 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 4 | 0 | 0 | 0 | storage_write_quorum: 21 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 18 | 18 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 15 | 0 | 0 | 0 | storage_write_quorum: 53 |
| multipart-blitz | 192 | measured | UploadPart | 121 | 54 | 0 | 0 | 0 | storage_write_quorum: 67 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 0 | 0 | 0 | 0 | storage_write_quorum: 39 |
| read-list-saturation | 64 | measured | GetObject | 1877 | 1877 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 767 | 767 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3341 | 3341 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 895 | 895 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5554 | 5554 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 744 | 744 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 7184 | 7184 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 639 | 639 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 36 | 36 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 324 | 324 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1413 | 1413 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 303 | 303 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 57 | 57 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2412 | 2412 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 150 | 150 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 303 | 303 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 36 | 34 | 0 | 0 | 2 |  |
| mixed-release-gate | 512 | measured | GetObject | 2042 | 2042 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 160 | 160 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 258 | 257 | 0 | 0 | 0 | storage_write_quorum: 1 |
