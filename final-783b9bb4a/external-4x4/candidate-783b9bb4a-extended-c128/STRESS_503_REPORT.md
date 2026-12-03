# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `84457` | **Total 503**: `375` (`0.444%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1748`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 375 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 5510 | 219.7 | 0 | 0.00% | 186.59 | 281.24 | 0.00 | - |
| `small-put-storm` | 64 | 4350 | 172.7 | 0 | 0.00% | 473.76 | 1330.05 | 0.00 | - |
| `small-put-storm` | 128 | 4724 | 180.4 | 0 | 0.00% | 943.04 | 1488.91 | 0.00 | - |
| `hot-key-contention` | 32 | 1940 | 76.8 | 0 | 0.00% | 286.46 | 3342.58 | 0.00 | - |
| `hot-key-contention` | 64 | 1347 | 47.0 | 72 | 5.35% | 828.32 | 5264.52 | 5031.73 | namespace_lock_timeout:72 |
| `hot-key-contention` | 128 | 2204 | 73.1 | 303 | 13.75% | 416.02 | 5624.16 | 5034.06 | namespace_lock_timeout:303 |
| `multipart-blitz` | 32 | 779 | 28.6 | 0 | 0.00% | 1078.23 | 1908.32 | 0.00 | - |
| `multipart-blitz` | 64 | 662 | 21.6 | 0 | 0.00% | 2396.74 | 5604.89 | 0.00 | - |
| `multipart-blitz` | 128 | 849 | 22.1 | 0 | 0.00% | 4685.06 | 12454.09 | 0.00 | - |
| `read-list-saturation` | 32 | 10103 | 403.3 | 0 | 0.00% | 20.82 | 482.82 | 0.00 | - |
| `read-list-saturation` | 64 | 21705 | 865.8 | 0 | 0.00% | 46.48 | 290.77 | 0.00 | - |
| `read-list-saturation` | 128 | 20607 | 815.2 | 0 | 0.00% | 46.71 | 1284.39 | 0.00 | - |
| `mixed-release-gate` | 32 | 2295 | 90.3 | 0 | 0.00% | 239.31 | 1936.18 | 0.00 | - |
| `mixed-release-gate` | 64 | 3044 | 118.4 | 0 | 0.00% | 60.88 | 1626.00 | 0.00 | - |
| `mixed-release-gate` | 128 | 4338 | 163.9 | 0 | 0.00% | 59.88 | 2612.46 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 1610 | 1610 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 3900 | 3900 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 1236 | 1236 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 3114 | 3114 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1493 | 1493 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 3231 | 3231 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 196 | 196 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 592 | 283 | 309 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 268 | 162 | 106 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 884 | 884 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 177 | 160 | 0 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 64 | measured | GetObject | 543 | 162 | 381 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 332 | 110 | 222 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 295 | 240 | 0 | 0 | 0 | namespace_lock_timeout: 55 |
| hot-key-contention | 128 | measured | DeleteObject | 264 | 152 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| hot-key-contention | 128 | measured | GetObject | 932 | 182 | 750 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 628 | 167 | 461 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 380 | 189 | 0 | 0 | 0 | namespace_lock_timeout: 191 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 214 | 214 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 312 | 312 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 27 | 27 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 90 | 90 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 90 | 90 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 212 | 212 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 244 | 244 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 26 | 26 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 137 | 137 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 137 | 137 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 164 | 164 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 370 | 370 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 41 | 41 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | GetObject | 6515 | 6515 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 3588 | 3588 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 14020 | 14020 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 7685 | 7685 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 13144 | 13144 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 7463 | 7463 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 75 | 75 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 923 | 923 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 186 | 186 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 1111 | 1111 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1508 | 1508 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 141 | 141 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 1303 | 1303 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 136 | 136 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2618 | 2618 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 190 | 190 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 1394 | 1394 | 0 | 0 | 0 |  |
