# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `52749` | **Total 503**: `115` (`0.218%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `652`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=128: 30/532 first-attempt failures (limit 25.000%), including 8 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 115 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2351 | 458.8 | 0 | 0.00% | 124.31 | 304.69 | 0.00 | - |
| `small-put-storm` | 128 | 2440 | 465.0 | 0 | 0.00% | 268.06 | 597.25 | 0.00 | - |
| `small-put-storm` | 256 | 2845 | 519.8 | 0 | 0.00% | 424.49 | 1246.26 | 0.00 | - |
| `small-put-storm` | 512 | 3264 | 562.8 | 0 | 0.00% | 704.67 | 1993.51 | 0.00 | - |
| `hot-key-contention` | 32 | 962 | 179.8 | 0 | 0.00% | 139.44 | 1019.02 | 0.00 | - |
| `hot-key-contention` | 64 | 469 | 79.5 | 0 | 0.00% | 216.29 | 3893.16 | 0.00 | - |
| `hot-key-contention` | 128 | 532 | 66.8 | 30 | 5.64% | 408.09 | 4921.99 | 5117.77 | namespace_lock_timeout:30 |
| `hot-key-contention` | 256 | 860 | 113.1 | 85 | 9.88% | 780.87 | 4920.19 | 5278.53 | namespace_lock_timeout:85 |
| `multipart-blitz` | 32 | 413 | 61.9 | 0 | 0.00% | 433.45 | 2113.67 | 0.00 | - |
| `multipart-blitz` | 64 | 503 | 64.4 | 0 | 0.00% | 767.94 | 4122.17 | 0.00 | - |
| `multipart-blitz` | 128 | 602 | 59.8 | 0 | 0.00% | 1660.99 | 9039.50 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.5 | 0 | 0.00% | 2341.01 | 13093.97 | 0.00 | - |
| `read-list-saturation` | 64 | 4819 | 937.4 | 0 | 0.00% | 34.12 | 446.55 | 0.00 | - |
| `read-list-saturation` | 128 | 5723 | 1082.3 | 0 | 0.00% | 45.48 | 734.21 | 0.00 | - |
| `read-list-saturation` | 256 | 7788 | 1410.9 | 0 | 0.00% | 73.12 | 1160.23 | 0.00 | - |
| `read-list-saturation` | 512 | 9494 | 1661.6 | 0 | 0.00% | 89.37 | 2195.36 | 0.00 | - |
| `mixed-release-gate` | 64 | 1597 | 294.1 | 0 | 0.00% | 134.48 | 1185.59 | 0.00 | - |
| `mixed-release-gate` | 128 | 1944 | 334.2 | 0 | 0.00% | 226.67 | 1740.23 | 0.00 | - |
| `mixed-release-gate` | 256 | 2436 | 362.2 | 0 | 0.00% | 389.81 | 3199.39 | 0.00 | - |
| `mixed-release-gate` | 512 | 3019 | 393.4 | 0 | 0.00% | 608.97 | 7094.21 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 739 | 739 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1612 | 1612 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 884 | 884 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1556 | 1556 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1258 | 1258 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1587 | 1587 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1552 | 1552 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1712 | 1712 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 104 | 104 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 344 | 188 | 156 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 157 | 97 | 60 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 357 | 357 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 55 | 55 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 206 | 139 | 67 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 79 | 45 | 34 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 129 | 129 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 59 | 54 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 128 | measured | GetObject | 210 | 92 | 112 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 128 | measured | HeadObject | 117 | 62 | 53 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | PutObject | 146 | 129 | 0 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 256 | measured | DeleteObject | 78 | 70 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 256 | measured | GetObject | 365 | 99 | 266 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 225 | 66 | 159 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 192 | 115 | 0 | 0 | 0 | namespace_lock_timeout: 77 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 74 | 74 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 74 | 74 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 197 | 197 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 240 | 240 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 33 | 33 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 111 | 111 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 111 | 111 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 285 | 285 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2995 | 2995 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1824 | 1824 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3999 | 3999 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1724 | 1724 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6377 | 6377 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1411 | 1411 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8437 | 8437 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 1057 | 1057 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 49 | 49 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 827 | 827 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 660 | 660 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 64 | 64 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1189 | 1189 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 90 | 90 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 601 | 601 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1636 | 1636 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 124 | 124 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 624 | 624 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2160 | 2160 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 116 | 116 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 693 | 693 | 0 | 0 | 0 |  |
