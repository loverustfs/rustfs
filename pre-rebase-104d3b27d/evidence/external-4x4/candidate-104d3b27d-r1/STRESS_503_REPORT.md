# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `54754` | **Total 503**: `58` (`0.106%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `660`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 58 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2372 | 461.8 | 0 | 0.00% | 125.24 | 324.13 | 0.00 | - |
| `small-put-storm` | 128 | 2422 | 462.2 | 0 | 0.00% | 258.59 | 580.81 | 0.00 | - |
| `small-put-storm` | 256 | 2778 | 515.7 | 0 | 0.00% | 436.92 | 1277.40 | 0.00 | - |
| `small-put-storm` | 512 | 3392 | 584.0 | 0 | 0.00% | 644.54 | 2568.75 | 0.00 | - |
| `hot-key-contention` | 32 | 721 | 133.3 | 0 | 0.00% | 105.71 | 2283.30 | 0.00 | - |
| `hot-key-contention` | 64 | 774 | 119.9 | 0 | 0.00% | 134.53 | 3155.90 | 0.00 | - |
| `hot-key-contention` | 128 | 1072 | 143.5 | 17 | 1.59% | 64.97 | 4489.01 | 5021.29 | namespace_lock_timeout:17 |
| `hot-key-contention` | 256 | 1580 | 166.6 | 41 | 2.59% | 1284.10 | 5060.35 | 5042.56 | namespace_lock_timeout:41 |
| `multipart-blitz` | 32 | 421 | 61.0 | 0 | 0.00% | 428.94 | 2110.52 | 0.00 | - |
| `multipart-blitz` | 64 | 497 | 63.0 | 0 | 0.00% | 823.71 | 4106.52 | 0.00 | - |
| `multipart-blitz` | 128 | 607 | 60.4 | 0 | 0.00% | 1583.98 | 9383.63 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.7 | 0 | 0.00% | 2305.72 | 13016.81 | 0.00 | - |
| `read-list-saturation` | 64 | 4903 | 958.5 | 0 | 0.00% | 35.84 | 340.36 | 0.00 | - |
| `read-list-saturation` | 128 | 5700 | 1076.5 | 0 | 0.00% | 44.91 | 751.12 | 0.00 | - |
| `read-list-saturation` | 256 | 7859 | 1417.5 | 0 | 0.00% | 67.57 | 1436.31 | 0.00 | - |
| `read-list-saturation` | 512 | 10300 | 1791.4 | 0 | 0.00% | 87.22 | 2364.86 | 0.00 | - |
| `mixed-release-gate` | 64 | 1632 | 284.6 | 0 | 0.00% | 128.40 | 1123.67 | 0.00 | - |
| `mixed-release-gate` | 128 | 1755 | 301.2 | 0 | 0.00% | 264.90 | 2044.72 | 0.00 | - |
| `mixed-release-gate` | 256 | 2367 | 349.6 | 0 | 0.00% | 410.72 | 3257.44 | 0.00 | - |
| `mixed-release-gate` | 512 | 2914 | 383.7 | 0 | 0.00% | 552.17 | 7391.74 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 728 | 728 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1644 | 1644 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 875 | 875 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1547 | 1547 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1194 | 1194 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1584 | 1584 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1689 | 1689 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1703 | 1703 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 84 | 84 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 278 | 164 | 114 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 153 | 78 | 75 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 206 | 206 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 69 | 69 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 373 | 191 | 182 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 167 | 102 | 65 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 165 | 165 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 79 | 73 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 128 | measured | GetObject | 525 | 315 | 210 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 267 | 165 | 102 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 201 | 190 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 256 | measured | DeleteObject | 95 | 86 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 256 | measured | GetObject | 837 | 326 | 511 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 415 | 142 | 273 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 233 | 201 | 0 | 0 | 0 | namespace_lock_timeout: 32 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 75 | 75 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 75 | 75 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 200 | 200 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 52 | 52 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 234 | 234 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 33 | 33 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 112 | 112 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 112 | 112 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 287 | 287 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 49 | 49 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3052 | 3052 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1851 | 1851 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3956 | 3956 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1744 | 1744 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6450 | 6450 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1409 | 1409 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9362 | 9362 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 938 | 938 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 48 | 48 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 850 | 850 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 60 | 60 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 674 | 674 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 53 | 53 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1089 | 1089 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 85 | 85 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 528 | 528 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1547 | 1547 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 118 | 118 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 656 | 656 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2061 | 2061 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 122 | 122 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 685 | 685 | 0 | 0 | 0 |  |
