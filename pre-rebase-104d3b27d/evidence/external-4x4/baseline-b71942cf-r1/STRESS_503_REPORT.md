# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `51514` | **Total 503**: `410` (`0.796%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `660`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 16/112 first-attempt failures (limit 25.000%), including 5 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 61/187 first-attempt failures (limit 25.000%), including 27 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 92/312 first-attempt failures (limit 25.000%), including 26 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 410 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2358 | 458.2 | 0 | 0.00% | 127.90 | 318.37 | 0.00 | - |
| `small-put-storm` | 128 | 2457 | 468.8 | 0 | 0.00% | 260.80 | 591.76 | 0.00 | - |
| `small-put-storm` | 256 | 2815 | 519.1 | 0 | 0.00% | 432.34 | 1239.05 | 0.00 | - |
| `small-put-storm` | 512 | 3436 | 605.9 | 0 | 0.00% | 578.77 | 2537.36 | 0.00 | - |
| `hot-key-contention` | 32 | 112 | 15.5 | 16 | 14.29% | 53.17 | 4958.70 | 5012.63 | namespace_lock_timeout:16 |
| `hot-key-contention` | 64 | 187 | 27.4 | 61 | 32.62% | 32.02 | 4041.68 | 5009.18 | namespace_lock_timeout:61 |
| `hot-key-contention` | 128 | 312 | 39.6 | 92 | 29.49% | 1226.08 | 4427.86 | 5118.94 | namespace_lock_timeout:92 |
| `hot-key-contention` | 256 | 588 | 87.1 | 241 | 40.99% | 90.39 | 4094.41 | 5121.34 | namespace_lock_timeout:241 |
| `multipart-blitz` | 32 | 412 | 60.2 | 0 | 0.00% | 448.01 | 2084.03 | 0.00 | - |
| `multipart-blitz` | 64 | 506 | 64.2 | 0 | 0.00% | 830.96 | 4175.68 | 0.00 | - |
| `multipart-blitz` | 128 | 596 | 60.7 | 0 | 0.00% | 1510.11 | 9124.31 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.9 | 0 | 0.00% | 2283.12 | 12963.08 | 0.00 | - |
| `read-list-saturation` | 64 | 4776 | 931.6 | 0 | 0.00% | 32.80 | 483.06 | 0.00 | - |
| `read-list-saturation` | 128 | 5717 | 1078.3 | 0 | 0.00% | 46.56 | 829.15 | 0.00 | - |
| `read-list-saturation` | 256 | 7835 | 1400.9 | 0 | 0.00% | 70.01 | 1673.68 | 0.00 | - |
| `read-list-saturation` | 512 | 9736 | 1698.7 | 0 | 0.00% | 90.06 | 2151.42 | 0.00 | - |
| `mixed-release-gate` | 64 | 1599 | 277.8 | 0 | 0.00% | 130.51 | 1093.83 | 0.00 | - |
| `mixed-release-gate` | 128 | 1923 | 329.4 | 0 | 0.00% | 223.66 | 1782.76 | 0.00 | - |
| `mixed-release-gate` | 256 | 2481 | 365.9 | 0 | 0.00% | 378.95 | 3063.52 | 0.00 | - |
| `mixed-release-gate` | 512 | 2980 | 393.3 | 0 | 0.00% | 529.39 | 7382.64 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 747 | 747 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1611 | 1611 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 886 | 886 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1571 | 1571 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1225 | 1225 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1590 | 1590 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1846 | 1846 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1590 | 1590 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 12 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 45 | 18 | 24 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | HeadObject | 19 | 10 | 7 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | PutObject | 36 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 64 | measured | DeleteObject | 22 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 64 | measured | GetObject | 79 | 55 | 4 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 64 | measured | HeadObject | 41 | 29 | 5 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 45 | 15 | 0 | 0 | 0 | namespace_lock_timeout: 30 |
| hot-key-contention | 128 | measured | DeleteObject | 24 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 128 | measured | GetObject | 141 | 52 | 73 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | HeadObject | 68 | 19 | 39 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | PutObject | 79 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 53 |
| hot-key-contention | 256 | measured | DeleteObject | 34 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 256 | measured | GetObject | 304 | 221 | 12 | 0 | 0 | namespace_lock_timeout: 71 |
| hot-key-contention | 256 | measured | HeadObject | 123 | 87 | 4 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 127 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 115 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 73 | 73 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 73 | 73 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 194 | 194 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 51 | 51 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 239 | 239 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 34 | 34 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 283 | 283 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2968 | 2968 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1808 | 1808 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3986 | 3986 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1731 | 1731 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6410 | 6410 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1425 | 1425 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8732 | 8732 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 1004 | 1004 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 823 | 823 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 60 | 60 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 666 | 666 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 59 | 59 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1194 | 1194 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 95 | 95 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 575 | 575 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1639 | 1639 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 661 | 661 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 37 | 37 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2183 | 2183 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 97 | 97 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 663 | 663 | 0 | 0 | 0 |  |
