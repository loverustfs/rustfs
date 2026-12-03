# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `45142` | **Total 503**: `57` (`0.126%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `772`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 57 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1346 | 258.2 | 0 | 0.00% | 358.76 | 500.84 | 0.00 | - |
| `small-put-storm` | 128 | 1462 | 254.8 | 0 | 0.00% | 78.17 | 1085.14 | 0.00 | - |
| `small-put-storm` | 256 | 2057 | 308.1 | 0 | 0.00% | 56.37 | 2476.22 | 0.00 | - |
| `small-put-storm` | 512 | 2251 | 311.7 | 0 | 0.00% | 693.88 | 4898.75 | 0.00 | - |
| `hot-key-contention` | 32 | 599 | 104.1 | 0 | 0.00% | 177.77 | 1671.08 | 0.00 | - |
| `hot-key-contention` | 64 | 562 | 85.7 | 0 | 0.00% | 467.03 | 3724.30 | 0.00 | - |
| `hot-key-contention` | 128 | 1061 | 131.8 | 16 | 1.51% | 123.93 | 4446.90 | 5138.41 | namespace_lock_timeout:16 |
| `hot-key-contention` | 256 | 892 | 104.0 | 41 | 4.60% | 2100.74 | 5021.70 | 5383.56 | namespace_lock_timeout:41 |
| `multipart-blitz` | 32 | 184 | 26.0 | 0 | 0.00% | 1031.61 | 2072.49 | 0.00 | - |
| `multipart-blitz` | 64 | 279 | 27.8 | 0 | 0.00% | 1577.32 | 4134.74 | 0.00 | - |
| `multipart-blitz` | 128 | 473 | 28.8 | 0 | 0.00% | 2848.18 | 7261.40 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 28.8 | 0 | 0.00% | 3933.40 | 11916.35 | 0.00 | - |
| `read-list-saturation` | 64 | 2884 | 559.5 | 0 | 0.00% | 39.10 | 573.98 | 0.00 | - |
| `read-list-saturation` | 128 | 4273 | 761.2 | 0 | 0.00% | 58.44 | 1042.66 | 0.00 | - |
| `read-list-saturation` | 256 | 7484 | 1352.3 | 0 | 0.00% | 80.23 | 1215.74 | 0.00 | - |
| `read-list-saturation` | 512 | 10193 | 1747.2 | 0 | 0.00% | 131.31 | 2010.66 | 0.00 | - |
| `mixed-release-gate` | 64 | 1248 | 229.6 | 0 | 0.00% | 33.03 | 1094.60 | 0.00 | - |
| `mixed-release-gate` | 128 | 1958 | 321.1 | 0 | 0.00% | 48.22 | 2185.40 | 0.00 | - |
| `mixed-release-gate` | 256 | 3216 | 474.5 | 0 | 0.00% | 72.62 | 4637.53 | 0.00 | - |
| `mixed-release-gate` | 512 | 2032 | 258.7 | 0 | 0.00% | 288.03 | 7302.86 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 516 | 516 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 830 | 830 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 755 | 755 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 707 | 707 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1342 | 1342 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 715 | 715 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1449 | 1449 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 802 | 802 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 63 | 63 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 246 | 111 | 135 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 125 | 61 | 64 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 165 | 165 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 50 | 50 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 262 | 53 | 209 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 125 | 37 | 88 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 125 | 125 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 59 | 57 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | GetObject | 593 | 348 | 245 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 259 | 167 | 92 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 150 | 136 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 256 | measured | DeleteObject | 62 | 54 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 256 | measured | GetObject | 407 | 164 | 243 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 211 | 87 | 124 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 212 | 179 | 0 | 0 | 0 | namespace_lock_timeout: 33 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 69 | 69 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 64 | 64 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 58 | 58 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 224 | 224 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1987 | 1987 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 897 | 897 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3392 | 3392 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 881 | 881 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6255 | 6255 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1229 | 1229 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9237 | 9237 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 956 | 956 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 785 | 785 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 352 | 352 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 71 | 71 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1481 | 1481 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 314 | 314 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 71 | 71 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2691 | 2691 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 307 | 307 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 33 | 33 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 1637 | 1637 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 119 | 119 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 243 | 243 | 0 | 0 | 0 |  |
