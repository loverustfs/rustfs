# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `51028` | **Total 503**: `91` (`0.178%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `648`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 89 | 97.80% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_5s_timeout_cliff` | 1 | 1.10% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 3 | `service_unavailable_unattributed` | 1 | 1.10% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2234 | 433.2 | 0 | 0.00% | 131.16 | 340.37 | 0.00 | - |
| `small-put-storm` | 128 | 2293 | 437.3 | 0 | 0.00% | 272.70 | 621.79 | 0.00 | - |
| `small-put-storm` | 256 | 2687 | 493.6 | 0 | 0.00% | 451.93 | 1187.84 | 0.00 | - |
| `small-put-storm` | 512 | 3148 | 548.6 | 0 | 0.00% | 672.26 | 2232.25 | 0.00 | - |
| `hot-key-contention` | 32 | 677 | 126.7 | 0 | 0.00% | 115.98 | 2613.83 | 0.00 | - |
| `hot-key-contention` | 64 | 480 | 77.7 | 0 | 0.00% | 75.94 | 4489.60 | 0.00 | - |
| `hot-key-contention` | 128 | 560 | 86.5 | 22 | 3.93% | 802.29 | 4920.72 | 5071.67 | namespace_lock_timeout:22 |
| `hot-key-contention` | 256 | 879 | 121.0 | 67 | 7.62% | 193.43 | 4716.87 | 5360.34 | namespace_lock_timeout:67 |
| `multipart-blitz` | 32 | 410 | 60.1 | 0 | 0.00% | 420.04 | 2084.58 | 0.00 | - |
| `multipart-blitz` | 64 | 480 | 61.5 | 0 | 0.00% | 853.02 | 4082.84 | 0.00 | - |
| `multipart-blitz` | 128 | 582 | 58.6 | 0 | 0.00% | 1682.74 | 9121.97 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.6 | 0 | 0.00% | 2402.71 | 13052.30 | 0.00 | - |
| `read-list-saturation` | 64 | 4575 | 891.7 | 0 | 0.00% | 39.54 | 384.51 | 0.00 | - |
| `read-list-saturation` | 128 | 5649 | 1065.9 | 0 | 0.00% | 51.02 | 825.03 | 0.00 | - |
| `read-list-saturation` | 256 | 7585 | 1368.1 | 0 | 0.00% | 73.65 | 1529.11 | 0.00 | - |
| `read-list-saturation` | 512 | 9368 | 1639.6 | 0 | 0.00% | 101.98 | 2166.40 | 0.00 | - |
| `mixed-release-gate` | 64 | 1650 | 286.7 | 0 | 0.00% | 136.83 | 1163.09 | 0.00 | - |
| `mixed-release-gate` | 128 | 1784 | 301.1 | 0 | 0.00% | 265.87 | 2091.01 | 0.00 | - |
| `mixed-release-gate` | 256 | 2407 | 368.2 | 1 | 0.04% | 384.29 | 3130.25 | 1321.88 | service_unavailable_unattributed:1 |
| `mixed-release-gate` | 512 | 2892 | 370.3 | 1 | 0.03% | 642.49 | 6772.09 | 4360.93 | service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 709 | 709 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1525 | 1525 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 842 | 842 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1451 | 1451 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1195 | 1195 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1492 | 1492 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1539 | 1539 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1609 | 1609 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 74 | 74 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 249 | 140 | 109 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 119 | 78 | 41 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 235 | 235 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 55 | 55 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 219 | 109 | 110 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 100 | 53 | 47 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 106 | 106 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 44 | 39 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 128 | measured | GetObject | 238 | 132 | 106 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 122 | 77 | 45 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 156 | 139 | 0 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 256 | measured | DeleteObject | 68 | 59 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 256 | measured | GetObject | 448 | 278 | 170 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 185 | 110 | 75 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 178 | 120 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 73 | 73 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 73 | 73 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 45 | 45 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 196 | 196 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 86 | 86 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 86 | 86 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 50 | 50 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 228 | 228 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 30 | 30 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 107 | 107 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 107 | 107 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 275 | 275 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2822 | 2822 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1753 | 1753 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4015 | 4015 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1634 | 1634 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6262 | 6262 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1323 | 1323 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8385 | 8385 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 983 | 983 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 858 | 858 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 681 | 681 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1093 | 1093 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 85 | 85 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 552 | 552 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 43 | 42 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 1631 | 1631 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 117 | 117 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 616 | 616 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 53 | 52 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 512 | measured | GetObject | 2014 | 2014 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 121 | 121 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 704 | 704 | 0 | 0 | 0 |  |
