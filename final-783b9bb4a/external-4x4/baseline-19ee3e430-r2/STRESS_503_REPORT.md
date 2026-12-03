# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `45355` | **Total 503**: `422` (`0.930%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `776`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 29/108 first-attempt failures (limit 25.000%), including 15 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 57/172 first-attempt failures (limit 25.000%), including 26 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 119/311 first-attempt failures (limit 25.000%), including 51 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 422 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1392 | 268.4 | 0 | 0.00% | 356.09 | 466.35 | 0.00 | - |
| `small-put-storm` | 128 | 1472 | 258.2 | 0 | 0.00% | 69.62 | 1098.49 | 0.00 | - |
| `small-put-storm` | 256 | 2099 | 325.0 | 0 | 0.00% | 48.21 | 2259.40 | 0.00 | - |
| `small-put-storm` | 512 | 2190 | 302.4 | 0 | 0.00% | 648.19 | 4922.22 | 0.00 | - |
| `hot-key-contention` | 32 | 108 | 14.1 | 29 | 26.85% | 189.31 | 5022.77 | 5009.66 | namespace_lock_timeout:29 |
| `hot-key-contention` | 64 | 172 | 25.9 | 57 | 33.14% | 60.24 | 5019.53 | 5011.04 | namespace_lock_timeout:57 |
| `hot-key-contention` | 128 | 311 | 44.4 | 119 | 38.26% | 71.41 | 4562.90 | 5123.48 | namespace_lock_timeout:119 |
| `hot-key-contention` | 256 | 540 | 81.7 | 217 | 40.19% | 114.68 | 3938.99 | 5248.12 | namespace_lock_timeout:217 |
| `multipart-blitz` | 32 | 186 | 26.3 | 0 | 0.00% | 1102.69 | 1884.81 | 0.00 | - |
| `multipart-blitz` | 64 | 287 | 29.4 | 0 | 0.00% | 1542.26 | 3496.34 | 0.00 | - |
| `multipart-blitz` | 128 | 479 | 29.3 | 0 | 0.00% | 3153.82 | 7011.51 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 25.9 | 0 | 0.00% | 4868.71 | 15816.87 | 0.00 | - |
| `read-list-saturation` | 64 | 3107 | 605.2 | 0 | 0.00% | 36.47 | 494.00 | 0.00 | - |
| `read-list-saturation` | 128 | 5354 | 1019.1 | 0 | 0.00% | 58.29 | 535.57 | 0.00 | - |
| `read-list-saturation` | 256 | 7643 | 1381.8 | 0 | 0.00% | 77.65 | 1092.40 | 0.00 | - |
| `read-list-saturation` | 512 | 10709 | 1830.8 | 0 | 0.00% | 125.45 | 2064.46 | 0.00 | - |
| `mixed-release-gate` | 64 | 1224 | 228.8 | 0 | 0.00% | 34.01 | 1147.90 | 0.00 | - |
| `mixed-release-gate` | 128 | 1909 | 312.0 | 0 | 0.00% | 53.34 | 2234.30 | 0.00 | - |
| `mixed-release-gate` | 256 | 3265 | 455.9 | 0 | 0.00% | 76.97 | 4109.00 | 0.00 | - |
| `mixed-release-gate` | 512 | 2220 | 266.5 | 0 | 0.00% | 446.10 | 7495.49 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 538 | 538 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 854 | 854 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 773 | 773 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 699 | 699 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1340 | 1340 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 759 | 759 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1419 | 1419 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 771 | 771 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 8 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 31 | 9 | 11 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 32 | measured | HeadObject | 13 | 6 | 3 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 56 | 44 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 88 | 64 | 5 | 0 | 0 | namespace_lock_timeout: 19 |
| hot-key-contention | 64 | measured | HeadObject | 24 | 17 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 46 | 22 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 128 | measured | DeleteObject | 20 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | GetObject | 161 | 124 | 2 | 0 | 0 | namespace_lock_timeout: 35 |
| hot-key-contention | 128 | measured | HeadObject | 67 | 49 | 2 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | PutObject | 63 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 277 | 154 | 69 | 0 | 0 | namespace_lock_timeout: 54 |
| hot-key-contention | 256 | measured | HeadObject | 114 | 61 | 28 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | PutObject | 118 | 2 | 0 | 0 | 0 | namespace_lock_timeout: 116 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 71 | 71 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 72 | 72 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 69 | 69 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2119 | 2119 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 988 | 988 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3851 | 3851 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1503 | 1503 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6352 | 6352 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1291 | 1291 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9726 | 9726 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 983 | 983 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 788 | 788 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 325 | 325 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 69 | 69 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1463 | 1463 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 295 | 295 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 75 | 75 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2728 | 2728 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 315 | 315 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 1777 | 1777 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 155 | 155 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 249 | 249 | 0 | 0 | 0 |  |
