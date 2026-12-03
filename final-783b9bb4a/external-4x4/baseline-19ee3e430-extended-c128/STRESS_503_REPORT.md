# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `78342` | **Total 503**: `1053` (`1.344%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1748`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 147/557 first-attempt failures (limit 25.000%), including 69 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 313/747 first-attempt failures (limit 25.000%), including 133 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 593/806 first-attempt failures (limit 25.000%), including 244 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 1053 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 5222 | 208.4 | 0 | 0.00% | 191.94 | 432.81 | 0.00 | - |
| `small-put-storm` | 64 | 4363 | 173.3 | 0 | 0.00% | 475.89 | 674.31 | 0.00 | - |
| `small-put-storm` | 128 | 4444 | 172.7 | 0 | 0.00% | 928.54 | 1873.69 | 0.00 | - |
| `hot-key-contention` | 32 | 557 | 19.2 | 147 | 26.39% | 30.56 | 4971.48 | 5008.32 | namespace_lock_timeout:147 |
| `hot-key-contention` | 64 | 747 | 26.6 | 313 | 41.90% | 34.27 | 3065.41 | 5008.63 | namespace_lock_timeout:313 |
| `hot-key-contention` | 128 | 806 | 27.1 | 593 | 73.57% | 1601.67 | 5090.84 | 5013.19 | namespace_lock_timeout:593 |
| `multipart-blitz` | 32 | 639 | 23.0 | 0 | 0.00% | 1318.93 | 2331.91 | 0.00 | - |
| `multipart-blitz` | 64 | 659 | 20.8 | 0 | 0.00% | 2496.82 | 5594.72 | 0.00 | - |
| `multipart-blitz` | 128 | 592 | 17.6 | 0 | 0.00% | 6294.38 | 16184.00 | 0.00 | - |
| `read-list-saturation` | 32 | 10098 | 400.3 | 0 | 0.00% | 36.97 | 542.60 | 0.00 | - |
| `read-list-saturation` | 64 | 19752 | 786.9 | 0 | 0.00% | 47.45 | 314.65 | 0.00 | - |
| `read-list-saturation` | 128 | 21244 | 834.9 | 0 | 0.00% | 62.78 | 595.86 | 0.00 | - |
| `mixed-release-gate` | 32 | 2082 | 81.1 | 0 | 0.00% | 304.19 | 2440.86 | 0.00 | - |
| `mixed-release-gate` | 64 | 2995 | 116.2 | 0 | 0.00% | 63.25 | 1643.70 | 0.00 | - |
| `mixed-release-gate` | 128 | 4142 | 156.6 | 0 | 0.00% | 56.17 | 3062.70 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 1540 | 1540 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 3682 | 3682 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 1236 | 1236 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 3127 | 3127 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1463 | 1463 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 2981 | 2981 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 38 | 28 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | GetObject | 185 | 85 | 49 | 0 | 0 | namespace_lock_timeout: 51 |
| hot-key-contention | 32 | measured | HeadObject | 59 | 27 | 14 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 32 | measured | PutObject | 275 | 207 | 0 | 0 | 0 | namespace_lock_timeout: 68 |
| hot-key-contention | 64 | measured | DeleteObject | 71 | 35 | 0 | 0 | 0 | namespace_lock_timeout: 36 |
| hot-key-contention | 64 | measured | GetObject | 284 | 184 | 8 | 0 | 0 | namespace_lock_timeout: 92 |
| hot-key-contention | 64 | measured | HeadObject | 113 | 65 | 7 | 0 | 0 | namespace_lock_timeout: 41 |
| hot-key-contention | 64 | measured | PutObject | 279 | 135 | 0 | 0 | 0 | namespace_lock_timeout: 144 |
| hot-key-contention | 128 | measured | DeleteObject | 80 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 62 |
| hot-key-contention | 128 | measured | GetObject | 290 | 32 | 83 | 0 | 0 | namespace_lock_timeout: 175 |
| hot-key-contention | 128 | measured | HeadObject | 120 | 15 | 36 | 0 | 0 | namespace_lock_timeout: 69 |
| hot-key-contention | 128 | measured | PutObject | 316 | 29 | 0 | 0 | 0 | namespace_lock_timeout: 287 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 184 | 184 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 250 | 250 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 214 | 214 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 241 | 241 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 26 | 26 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 85 | 85 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 85 | 85 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 167 | 167 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 230 | 230 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | GetObject | 6413 | 6413 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 3685 | 3685 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 12693 | 12693 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 7059 | 7059 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 13609 | 13609 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 7635 | 7635 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 66 | 66 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 869 | 869 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 117 | 117 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 1030 | 1030 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1480 | 1480 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 141 | 141 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 1282 | 1282 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 132 | 132 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2573 | 2573 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 182 | 182 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 1255 | 1255 | 0 | 0 | 0 |  |
