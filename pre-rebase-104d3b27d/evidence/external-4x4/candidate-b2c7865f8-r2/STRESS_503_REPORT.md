# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `52444` | **Total 503**: `119` (`0.227%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `649`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 118 | 99.16% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_unattributed` | 1 | 0.84% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2366 | 462.0 | 0 | 0.00% | 127.27 | 329.69 | 0.00 | - |
| `small-put-storm` | 128 | 2428 | 464.2 | 0 | 0.00% | 260.09 | 587.68 | 0.00 | - |
| `small-put-storm` | 256 | 2903 | 530.6 | 0 | 0.00% | 418.44 | 1113.83 | 0.00 | - |
| `small-put-storm` | 512 | 3370 | 588.5 | 0 | 0.00% | 579.57 | 2893.61 | 0.00 | - |
| `hot-key-contention` | 32 | 792 | 139.9 | 0 | 0.00% | 126.26 | 1703.24 | 0.00 | - |
| `hot-key-contention` | 64 | 390 | 66.0 | 0 | 0.00% | 142.25 | 4376.73 | 0.00 | - |
| `hot-key-contention` | 128 | 520 | 78.6 | 26 | 5.00% | 127.17 | 4844.01 | 5154.48 | namespace_lock_timeout:26 |
| `hot-key-contention` | 256 | 1039 | 123.6 | 92 | 8.85% | 632.63 | 4906.79 | 5347.59 | namespace_lock_timeout:92 |
| `multipart-blitz` | 32 | 400 | 59.1 | 0 | 0.00% | 447.75 | 2145.04 | 0.00 | - |
| `multipart-blitz` | 64 | 509 | 64.7 | 0 | 0.00% | 787.63 | 4159.95 | 0.00 | - |
| `multipart-blitz` | 128 | 602 | 59.1 | 0 | 0.00% | 1580.28 | 9381.82 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.2 | 0 | 0.00% | 2320.09 | 13142.78 | 0.00 | - |
| `read-list-saturation` | 64 | 4881 | 956.1 | 0 | 0.00% | 33.25 | 476.81 | 0.00 | - |
| `read-list-saturation` | 128 | 5719 | 1078.2 | 0 | 0.00% | 47.19 | 874.92 | 0.00 | - |
| `read-list-saturation` | 256 | 7835 | 1403.1 | 0 | 0.00% | 64.82 | 1761.44 | 0.00 | - |
| `read-list-saturation` | 512 | 9720 | 1698.1 | 0 | 0.00% | 95.86 | 1997.45 | 0.00 | - |
| `mixed-release-gate` | 64 | 1591 | 280.2 | 0 | 0.00% | 134.26 | 1136.03 | 0.00 | - |
| `mixed-release-gate` | 128 | 1753 | 310.1 | 0 | 0.00% | 247.82 | 1897.87 | 0.00 | - |
| `mixed-release-gate` | 256 | 2223 | 363.8 | 0 | 0.00% | 417.52 | 3282.74 | 0.00 | - |
| `mixed-release-gate` | 512 | 2715 | 343.0 | 1 | 0.04% | 697.09 | 7522.53 | 1997.11 | service_unavailable_unattributed:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 756 | 756 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1610 | 1610 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 876 | 876 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1552 | 1552 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1326 | 1326 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1577 | 1577 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1744 | 1744 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1626 | 1626 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 99 | 99 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 278 | 160 | 118 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 143 | 92 | 51 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 272 | 272 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 42 | 42 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 150 | 110 | 40 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 68 | 40 | 28 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 130 | 130 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 38 | 36 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 128 | measured | GetObject | 232 | 108 | 124 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 101 | 58 | 43 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 149 | 125 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | DeleteObject | 89 | 82 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 256 | measured | GetObject | 493 | 208 | 285 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 272 | 99 | 173 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 185 | 100 | 0 | 0 | 0 | namespace_lock_timeout: 85 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 71 | 71 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 71 | 71 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 45 | 45 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 189 | 189 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 92 | 92 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 92 | 92 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 49 | 49 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 242 | 242 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 34 | 34 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 111 | 111 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 111 | 111 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 286 | 286 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3062 | 3062 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1819 | 1819 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3975 | 3975 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1744 | 1744 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6435 | 6435 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1400 | 1400 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8723 | 8723 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 997 | 997 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 843 | 843 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 637 | 637 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1115 | 1115 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 81 | 81 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 503 | 503 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 46 | 46 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1486 | 1486 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 111 | 111 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 580 | 580 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 46 | 45 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 512 | measured | GetObject | 1885 | 1885 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 106 | 106 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 678 | 678 | 0 | 0 | 0 |  |
