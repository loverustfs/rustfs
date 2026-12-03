# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `49826` | **Total 503**: `410` (`0.823%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `664`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 27/112 first-attempt failures (limit 25.000%), including 13 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 51/149 first-attempt failures (limit 25.000%), including 20 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 105/349 first-attempt failures (limit 25.000%), including 32 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 410 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2358 | 462.2 | 0 | 0.00% | 123.63 | 324.72 | 0.00 | - |
| `small-put-storm` | 128 | 2471 | 470.6 | 0 | 0.00% | 263.40 | 582.86 | 0.00 | - |
| `small-put-storm` | 256 | 2861 | 527.1 | 0 | 0.00% | 414.28 | 1168.43 | 0.00 | - |
| `small-put-storm` | 512 | 3343 | 583.7 | 0 | 0.00% | 653.71 | 1969.06 | 0.00 | - |
| `hot-key-contention` | 32 | 112 | 12.8 | 27 | 24.11% | 204.05 | 3890.09 | 5009.65 | namespace_lock_timeout:27 |
| `hot-key-contention` | 64 | 149 | 19.2 | 51 | 34.23% | 1005.31 | 4357.86 | 5010.76 | namespace_lock_timeout:51 |
| `hot-key-contention` | 128 | 349 | 54.2 | 105 | 30.09% | 44.14 | 3894.40 | 5110.26 | namespace_lock_timeout:105 |
| `hot-key-contention` | 256 | 486 | 69.4 | 227 | 46.71% | 112.84 | 4971.92 | 5201.48 | namespace_lock_timeout:227 |
| `multipart-blitz` | 32 | 388 | 57.3 | 0 | 0.00% | 441.41 | 2013.73 | 0.00 | - |
| `multipart-blitz` | 64 | 502 | 65.0 | 0 | 0.00% | 780.61 | 4116.57 | 0.00 | - |
| `multipart-blitz` | 128 | 607 | 60.5 | 0 | 0.00% | 1645.30 | 9440.54 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.0 | 0 | 0.00% | 2319.88 | 13189.81 | 0.00 | - |
| `read-list-saturation` | 64 | 4400 | 859.6 | 0 | 0.00% | 38.35 | 315.49 | 0.00 | - |
| `read-list-saturation` | 128 | 5316 | 1009.1 | 0 | 0.00% | 52.67 | 727.29 | 0.00 | - |
| `read-list-saturation` | 256 | 7575 | 1358.8 | 0 | 0.00% | 71.58 | 1632.45 | 0.00 | - |
| `read-list-saturation` | 512 | 9745 | 1692.9 | 0 | 0.00% | 111.87 | 2563.21 | 0.00 | - |
| `mixed-release-gate` | 64 | 1545 | 281.2 | 0 | 0.00% | 142.31 | 1208.51 | 0.00 | - |
| `mixed-release-gate` | 128 | 1781 | 304.6 | 0 | 0.00% | 249.07 | 1983.64 | 0.00 | - |
| `mixed-release-gate` | 256 | 2236 | 326.0 | 0 | 0.00% | 446.34 | 3474.74 | 0.00 | - |
| `mixed-release-gate` | 512 | 2914 | 379.7 | 0 | 0.00% | 577.03 | 7274.87 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 746 | 746 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1612 | 1612 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 893 | 893 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1578 | 1578 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1275 | 1275 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1586 | 1586 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1645 | 1645 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1698 | 1698 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 14 | 14 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 43 | 14 | 19 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 9 | 0 | 6 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 46 | 32 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | DeleteObject | 13 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 59 | 25 | 19 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 64 | measured | HeadObject | 24 | 12 | 7 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | PutObject | 53 | 28 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 25 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | GetObject | 164 | 115 | 29 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 128 | measured | HeadObject | 99 | 66 | 21 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | PutObject | 61 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | DeleteObject | 33 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | GetObject | 237 | 93 | 79 | 0 | 0 | namespace_lock_timeout: 65 |
| hot-key-contention | 256 | measured | HeadObject | 94 | 41 | 28 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | PutObject | 122 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 180 | 180 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 239 | 239 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 34 | 34 | 0 | 0 | 0 |  |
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
| read-list-saturation | 64 | measured | GetObject | 2726 | 2726 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1674 | 1674 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3800 | 3800 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1516 | 1516 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6298 | 6298 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1277 | 1277 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8897 | 8897 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 848 | 848 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 48 | 48 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 816 | 816 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 627 | 627 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1135 | 1135 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 81 | 81 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 519 | 519 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 43 | 43 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1467 | 1467 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 120 | 120 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 606 | 606 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2091 | 2091 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 121 | 121 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 648 | 648 | 0 | 0 | 0 |  |
