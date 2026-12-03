# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `43525` | **Total 503**: `456` (`1.048%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `812`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 31/156 first-attempt failures (limit 25.000%), including 14 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 58/206 first-attempt failures (limit 25.000%), including 28 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 122/295 first-attempt failures (limit 25.000%), including 54 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 454 | 99.56% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_5s_timeout_cliff` | 2 | 0.44% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1341 | 257.9 | 0 | 0.00% | 366.77 | 487.58 | 0.00 | - |
| `small-put-storm` | 128 | 1387 | 242.0 | 0 | 0.00% | 78.03 | 1229.67 | 0.00 | - |
| `small-put-storm` | 256 | 2084 | 304.2 | 0 | 0.00% | 53.83 | 2450.67 | 0.00 | - |
| `small-put-storm` | 512 | 2305 | 301.2 | 0 | 0.00% | 734.33 | 4797.85 | 0.00 | - |
| `hot-key-contention` | 32 | 156 | 16.9 | 31 | 19.87% | 45.58 | 2782.88 | 5012.46 | namespace_lock_timeout:31 |
| `hot-key-contention` | 64 | 206 | 23.1 | 58 | 28.16% | 105.64 | 5022.53 | 5010.49 | namespace_lock_timeout:58 |
| `hot-key-contention` | 128 | 295 | 39.4 | 122 | 41.36% | 92.98 | 4760.58 | 5021.96 | namespace_lock_timeout:122 |
| `hot-key-contention` | 256 | 589 | 79.9 | 243 | 41.26% | 151.66 | 2354.83 | 5018.20 | namespace_lock_timeout:243 |
| `multipart-blitz` | 32 | 180 | 24.8 | 0 | 0.00% | 1172.07 | 1858.42 | 0.00 | - |
| `multipart-blitz` | 64 | 276 | 27.1 | 0 | 0.00% | 1607.42 | 5018.64 | 0.00 | - |
| `multipart-blitz` | 128 | 470 | 26.0 | 0 | 0.00% | 3050.16 | 7841.56 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 25.5 | 0 | 0.00% | 4561.03 | 18836.30 | 0.00 | - |
| `read-list-saturation` | 64 | 3062 | 592.0 | 0 | 0.00% | 36.43 | 500.89 | 0.00 | - |
| `read-list-saturation` | 128 | 4560 | 844.6 | 0 | 0.00% | 53.95 | 777.47 | 0.00 | - |
| `read-list-saturation` | 256 | 7153 | 1209.2 | 0 | 0.00% | 79.70 | 1214.68 | 0.00 | - |
| `read-list-saturation` | 512 | 10141 | 1692.3 | 0 | 0.00% | 128.91 | 2279.63 | 0.00 | - |
| `mixed-release-gate` | 64 | 1038 | 191.9 | 0 | 0.00% | 38.74 | 2151.64 | 0.00 | - |
| `mixed-release-gate` | 128 | 1835 | 305.2 | 0 | 0.00% | 69.44 | 3233.40 | 0.00 | - |
| `mixed-release-gate` | 256 | 3269 | 470.7 | 0 | 0.00% | 73.17 | 4383.01 | 0.00 | - |
| `mixed-release-gate` | 512 | 2490 | 298.2 | 2 | 0.08% | 317.52 | 7928.25 | 5454.02 | service_unavailable_5s_timeout_cliff:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 516 | 516 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 825 | 825 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 718 | 718 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 669 | 669 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1345 | 1345 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 739 | 739 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1439 | 1439 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 866 | 866 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 8 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | GetObject | 57 | 34 | 13 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 19 | 12 | 3 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 72 | 58 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | DeleteObject | 19 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 93 | 71 | 1 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 64 | measured | HeadObject | 28 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 66 | 43 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 128 | measured | DeleteObject | 20 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | GetObject | 143 | 89 | 15 | 0 | 0 | namespace_lock_timeout: 39 |
| hot-key-contention | 128 | measured | HeadObject | 62 | 38 | 9 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | PutObject | 70 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | DeleteObject | 36 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | GetObject | 281 | 126 | 84 | 0 | 0 | namespace_lock_timeout: 71 |
| hot-key-contention | 256 | measured | HeadObject | 137 | 61 | 44 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 135 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 115 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 65 | 65 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 61 | 61 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 55 | 55 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 224 | 224 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2072 | 2072 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 990 | 990 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3515 | 3515 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1045 | 1045 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6134 | 6134 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1019 | 1019 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9238 | 9238 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 903 | 903 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 30 | 30 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 224 | 224 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1446 | 1446 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 251 | 251 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 75 | 75 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2735 | 2735 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 312 | 312 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 36 | 34 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2 |
| mixed-release-gate | 512 | measured | GetObject | 2056 | 2056 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 251 | 251 | 0 | 0 | 0 |  |
