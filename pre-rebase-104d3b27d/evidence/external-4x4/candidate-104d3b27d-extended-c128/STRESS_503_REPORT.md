# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `129464` | **Total 503**: `336` (`0.260%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1708`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 336 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 10649 | 424.6 | 0 | 0.00% | 68.50 | 173.51 | 0.00 | - |
| `small-put-storm` | 64 | 10247 | 407.7 | 0 | 0.00% | 145.61 | 368.20 | 0.00 | - |
| `small-put-storm` | 128 | 10591 | 420.4 | 0 | 0.00% | 302.08 | 629.76 | 0.00 | - |
| `hot-key-contention` | 32 | 2827 | 111.2 | 0 | 0.00% | 179.22 | 2271.51 | 0.00 | - |
| `hot-key-contention` | 64 | 1354 | 47.3 | 56 | 4.14% | 835.66 | 5244.40 | 5044.66 | namespace_lock_timeout:56 |
| `hot-key-contention` | 128 | 2224 | 74.0 | 280 | 12.59% | 1142.90 | 5480.28 | 5048.38 | namespace_lock_timeout:280 |
| `multipart-blitz` | 32 | 1665 | 64.0 | 0 | 0.00% | 423.72 | 2078.50 | 0.00 | - |
| `multipart-blitz` | 64 | 1845 | 68.0 | 0 | 0.00% | 788.96 | 4079.38 | 0.00 | - |
| `multipart-blitz` | 128 | 1976 | 66.8 | 0 | 0.00% | 1198.08 | 14618.07 | 0.00 | - |
| `read-list-saturation` | 32 | 24525 | 979.9 | 0 | 0.00% | 27.80 | 114.28 | 0.00 | - |
| `read-list-saturation` | 64 | 24098 | 958.9 | 0 | 0.00% | 30.62 | 480.29 | 0.00 | - |
| `read-list-saturation` | 128 | 24888 | 983.3 | 0 | 0.00% | 32.63 | 1251.81 | 0.00 | - |
| `mixed-release-gate` | 32 | 2526 | 96.3 | 0 | 0.00% | 56.21 | 3200.12 | 0.00 | - |
| `mixed-release-gate` | 64 | 3833 | 136.3 | 0 | 0.00% | 134.29 | 5510.77 | 0.00 | - |
| `mixed-release-gate` | 128 | 6216 | 203.8 | 0 | 0.00% | 320.24 | 6201.97 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 3227 | 3227 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 7422 | 7422 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 2988 | 2988 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 7259 | 7259 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 3018 | 3018 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 7573 | 7573 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 240 | 240 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 904 | 505 | 399 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 355 | 220 | 135 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 1328 | 1328 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 196 | 175 | 0 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 64 | measured | GetObject | 528 | 238 | 290 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 333 | 122 | 211 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 297 | 262 | 0 | 0 | 0 | namespace_lock_timeout: 35 |
| hot-key-contention | 128 | measured | DeleteObject | 252 | 147 | 0 | 0 | 0 | namespace_lock_timeout: 105 |
| hot-key-contention | 128 | measured | GetObject | 940 | 232 | 708 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 623 | 150 | 473 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 409 | 234 | 0 | 0 | 0 | namespace_lock_timeout: 175 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 298 | 298 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 298 | 298 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 175 | 175 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 809 | 809 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 85 | 85 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 334 | 334 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 334 | 334 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 175 | 175 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 888 | 888 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 114 | 114 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 357 | 357 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 357 | 357 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 191 | 191 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 945 | 945 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 126 | 126 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | GetObject | 15924 | 15924 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 8601 | 8601 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 15650 | 15650 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 8448 | 8448 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 15978 | 15978 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 8910 | 8910 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 75 | 75 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 1019 | 1019 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 1305 | 1305 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1553 | 1553 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 2057 | 2057 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 142 | 142 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2671 | 2671 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 193 | 193 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 3210 | 3210 | 0 | 0 | 0 |  |
