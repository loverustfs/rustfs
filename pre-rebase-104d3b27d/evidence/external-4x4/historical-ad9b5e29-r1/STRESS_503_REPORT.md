# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `51348` | **Total 503**: `418` (`0.814%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `659`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 25/118 first-attempt failures (limit 25.000%), including 11 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 57/164 first-attempt failures (limit 25.000%), including 26 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 122/263 first-attempt failures (limit 25.000%), including 55 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 417 | 99.76% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_unattributed` | 1 | 0.24% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2392 | 466.0 | 0 | 0.00% | 120.70 | 335.86 | 0.00 | - |
| `small-put-storm` | 128 | 2443 | 467.9 | 0 | 0.00% | 258.51 | 589.73 | 0.00 | - |
| `small-put-storm` | 256 | 2799 | 517.6 | 0 | 0.00% | 426.15 | 1199.12 | 0.00 | - |
| `small-put-storm` | 512 | 3284 | 575.7 | 0 | 0.00% | 675.78 | 2094.36 | 0.00 | - |
| `hot-key-contention` | 32 | 118 | 14.0 | 25 | 21.19% | 61.77 | 5000.60 | 5009.13 | namespace_lock_timeout:25 |
| `hot-key-contention` | 64 | 164 | 24.4 | 57 | 34.76% | 33.73 | 5009.74 | 5008.77 | namespace_lock_timeout:57 |
| `hot-key-contention` | 128 | 263 | 41.2 | 122 | 46.39% | 55.26 | 4895.51 | 5088.70 | namespace_lock_timeout:122 |
| `hot-key-contention` | 256 | 515 | 79.4 | 213 | 41.36% | 98.71 | 4226.51 | 5232.39 | namespace_lock_timeout:213 |
| `multipart-blitz` | 32 | 397 | 58.7 | 0 | 0.00% | 423.22 | 2214.20 | 0.00 | - |
| `multipart-blitz` | 64 | 506 | 64.2 | 0 | 0.00% | 763.91 | 4207.60 | 0.00 | - |
| `multipart-blitz` | 128 | 611 | 60.3 | 0 | 0.00% | 1474.10 | 9270.97 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.7 | 0 | 0.00% | 2324.14 | 13017.27 | 0.00 | - |
| `read-list-saturation` | 64 | 4951 | 962.9 | 0 | 0.00% | 32.74 | 452.37 | 0.00 | - |
| `read-list-saturation` | 128 | 5779 | 1085.3 | 0 | 0.00% | 44.44 | 962.21 | 0.00 | - |
| `read-list-saturation` | 256 | 7790 | 1410.2 | 0 | 0.00% | 68.93 | 1111.81 | 0.00 | - |
| `read-list-saturation` | 512 | 9931 | 1742.4 | 0 | 0.00% | 100.36 | 2232.84 | 0.00 | - |
| `mixed-release-gate` | 64 | 1635 | 283.6 | 0 | 0.00% | 138.10 | 1174.97 | 0.00 | - |
| `mixed-release-gate` | 128 | 1841 | 314.7 | 0 | 0.00% | 243.35 | 1819.12 | 0.00 | - |
| `mixed-release-gate` | 256 | 2246 | 334.2 | 0 | 0.00% | 432.79 | 3600.11 | 0.00 | - |
| `mixed-release-gate` | 512 | 2995 | 387.8 | 1 | 0.03% | 581.45 | 7121.82 | 751.61 | service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 756 | 756 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1636 | 1636 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 897 | 897 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1546 | 1546 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1226 | 1226 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1573 | 1573 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1598 | 1598 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1686 | 1686 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 11 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 38 | 12 | 18 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 32 | measured | HeadObject | 12 | 4 | 5 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 57 | 45 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 12 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 76 | 57 | 1 | 0 | 0 | namespace_lock_timeout: 18 |
| hot-key-contention | 64 | measured | HeadObject | 22 | 14 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 54 | 28 | 0 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 128 | measured | DeleteObject | 18 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | GetObject | 131 | 91 | 0 | 0 | 0 | namespace_lock_timeout: 40 |
| hot-key-contention | 128 | measured | HeadObject | 50 | 35 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | PutObject | 64 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 55 |
| hot-key-contention | 256 | measured | DeleteObject | 32 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 256 | measured | GetObject | 251 | 85 | 120 | 0 | 0 | namespace_lock_timeout: 46 |
| hot-key-contention | 256 | measured | HeadObject | 115 | 33 | 51 | 0 | 0 | namespace_lock_timeout: 31 |
| hot-key-contention | 256 | measured | PutObject | 117 | 1 | 0 | 0 | 0 | namespace_lock_timeout: 116 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 187 | 187 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 91 | 91 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 51 | 51 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 240 | 240 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 33 | 33 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 292 | 292 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3149 | 3149 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1802 | 1802 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4070 | 4070 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1709 | 1709 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6371 | 6371 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1419 | 1419 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8949 | 8949 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 982 | 982 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 840 | 840 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 683 | 683 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1160 | 1160 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 93 | 93 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 534 | 534 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1475 | 1475 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 114 | 114 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 619 | 619 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 50 | 49 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 512 | measured | GetObject | 2122 | 2122 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 696 | 696 | 0 | 0 | 0 |  |
