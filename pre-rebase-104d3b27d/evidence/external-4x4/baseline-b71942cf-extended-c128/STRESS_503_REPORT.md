# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `117445` | **Total 503**: `1041` (`0.886%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1697`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 151/540 first-attempt failures (limit 25.000%), including 61 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 306/667 first-attempt failures (limit 25.000%), including 120 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 584/906 first-attempt failures (limit 25.000%), including 241 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 1041 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 9799 | 390.9 | 0 | 0.00% | 79.23 | 182.47 | 0.00 | - |
| `small-put-storm` | 64 | 9761 | 387.9 | 0 | 0.00% | 157.95 | 380.63 | 0.00 | - |
| `small-put-storm` | 128 | 9931 | 393.6 | 0 | 0.00% | 337.99 | 629.61 | 0.00 | - |
| `hot-key-contention` | 32 | 540 | 19.4 | 151 | 27.96% | 18.86 | 4766.17 | 5010.12 | namespace_lock_timeout:151 |
| `hot-key-contention` | 64 | 667 | 23.9 | 306 | 45.88% | 22.30 | 4730.16 | 5009.43 | namespace_lock_timeout:306 |
| `hot-key-contention` | 128 | 906 | 32.6 | 584 | 64.46% | 72.31 | 4987.58 | 5010.06 | namespace_lock_timeout:584 |
| `multipart-blitz` | 32 | 1606 | 61.4 | 0 | 0.00% | 444.12 | 2133.24 | 0.00 | - |
| `multipart-blitz` | 64 | 1719 | 63.7 | 0 | 0.00% | 852.26 | 4136.77 | 0.00 | - |
| `multipart-blitz` | 128 | 1879 | 65.2 | 0 | 0.00% | 1367.07 | 11467.38 | 0.00 | - |
| `read-list-saturation` | 32 | 22932 | 915.9 | 0 | 0.00% | 30.24 | 117.76 | 0.00 | - |
| `read-list-saturation` | 64 | 22455 | 893.5 | 0 | 0.00% | 32.81 | 523.78 | 0.00 | - |
| `read-list-saturation` | 128 | 23298 | 919.0 | 0 | 0.00% | 35.55 | 1360.09 | 0.00 | - |
| `mixed-release-gate` | 32 | 2457 | 93.9 | 0 | 0.00% | 67.46 | 3541.06 | 0.00 | - |
| `mixed-release-gate` | 64 | 3800 | 133.8 | 0 | 0.00% | 159.15 | 5817.85 | 0.00 | - |
| `mixed-release-gate` | 128 | 5695 | 195.8 | 0 | 0.00% | 387.80 | 4504.00 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 2958 | 2958 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 6841 | 6841 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 2933 | 2933 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 6828 | 6828 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 2824 | 2824 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 7107 | 7107 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 39 | 30 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 32 | measured | GetObject | 171 | 71 | 54 | 0 | 0 | namespace_lock_timeout: 46 |
| hot-key-contention | 32 | measured | HeadObject | 68 | 24 | 29 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 32 | measured | PutObject | 262 | 181 | 0 | 0 | 0 | namespace_lock_timeout: 81 |
| hot-key-contention | 64 | measured | DeleteObject | 78 | 33 | 0 | 0 | 0 | namespace_lock_timeout: 45 |
| hot-key-contention | 64 | measured | GetObject | 274 | 173 | 9 | 0 | 0 | namespace_lock_timeout: 92 |
| hot-key-contention | 64 | measured | HeadObject | 101 | 70 | 3 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 64 | measured | PutObject | 214 | 73 | 0 | 0 | 0 | namespace_lock_timeout: 141 |
| hot-key-contention | 128 | measured | DeleteObject | 84 | 24 | 0 | 0 | 0 | namespace_lock_timeout: 60 |
| hot-key-contention | 128 | measured | GetObject | 372 | 105 | 93 | 0 | 0 | namespace_lock_timeout: 174 |
| hot-key-contention | 128 | measured | HeadObject | 124 | 20 | 37 | 0 | 0 | namespace_lock_timeout: 67 |
| hot-key-contention | 128 | measured | PutObject | 326 | 43 | 0 | 0 | 0 | namespace_lock_timeout: 283 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 285 | 285 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 285 | 285 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 181 | 181 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 774 | 774 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 81 | 81 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 308 | 308 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 308 | 308 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 179 | 179 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 825 | 825 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 99 | 99 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 339 | 339 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 339 | 339 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 184 | 184 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 898 | 898 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 119 | 119 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | GetObject | 14900 | 14900 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 8032 | 8032 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 14566 | 14566 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 7889 | 7889 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 14982 | 14982 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 8316 | 8316 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 69 | 69 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 968 | 968 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 117 | 117 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 1303 | 1303 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1538 | 1538 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 2039 | 2039 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 144 | 144 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2507 | 2507 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 202 | 202 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 2842 | 2842 | 0 | 0 | 0 |  |
