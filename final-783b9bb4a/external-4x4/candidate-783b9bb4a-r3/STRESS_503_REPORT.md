# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `46785` | **Total 503**: `104` (`0.222%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `796`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 104 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1231 | 234.7 | 0 | 0.00% | 383.54 | 614.62 | 0.00 | - |
| `small-put-storm` | 128 | 1403 | 245.2 | 0 | 0.00% | 66.98 | 1190.22 | 0.00 | - |
| `small-put-storm` | 256 | 2008 | 293.9 | 0 | 0.00% | 45.69 | 2767.45 | 0.00 | - |
| `small-put-storm` | 512 | 2282 | 312.1 | 0 | 0.00% | 678.69 | 4283.90 | 0.00 | - |
| `hot-key-contention` | 32 | 599 | 106.7 | 0 | 0.00% | 232.14 | 2205.35 | 0.00 | - |
| `hot-key-contention` | 64 | 684 | 99.3 | 0 | 0.00% | 265.49 | 2920.64 | 0.00 | - |
| `hot-key-contention` | 128 | 866 | 102.2 | 18 | 2.08% | 97.22 | 5017.98 | 5078.09 | namespace_lock_timeout:18 |
| `hot-key-contention` | 256 | 1841 | 183.6 | 86 | 4.67% | 112.78 | 5184.13 | 5039.28 | namespace_lock_timeout:86 |
| `multipart-blitz` | 32 | 181 | 22.7 | 0 | 0.00% | 1497.18 | 1943.40 | 0.00 | - |
| `multipart-blitz` | 64 | 277 | 26.6 | 0 | 0.00% | 1870.14 | 5628.21 | 0.00 | - |
| `multipart-blitz` | 128 | 464 | 25.7 | 0 | 0.00% | 3435.92 | 7663.32 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 26.7 | 0 | 0.00% | 4419.81 | 11617.90 | 0.00 | - |
| `read-list-saturation` | 64 | 3249 | 633.7 | 0 | 0.00% | 41.47 | 481.41 | 0.00 | - |
| `read-list-saturation` | 128 | 5177 | 977.1 | 0 | 0.00% | 62.28 | 629.09 | 0.00 | - |
| `read-list-saturation` | 256 | 7304 | 1316.2 | 0 | 0.00% | 86.03 | 919.51 | 0.00 | - |
| `read-list-saturation` | 512 | 10231 | 1748.5 | 0 | 0.00% | 135.24 | 2168.45 | 0.00 | - |
| `mixed-release-gate` | 64 | 1207 | 223.5 | 0 | 0.00% | 34.08 | 1181.07 | 0.00 | - |
| `mixed-release-gate` | 128 | 1941 | 325.5 | 0 | 0.00% | 55.37 | 2217.89 | 0.00 | - |
| `mixed-release-gate` | 256 | 3110 | 477.3 | 0 | 0.00% | 69.67 | 5346.57 | 0.00 | - |
| `mixed-release-gate` | 512 | 2042 | 244.7 | 0 | 0.00% | 618.94 | 7774.67 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 486 | 486 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 745 | 745 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 742 | 742 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 661 | 661 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1339 | 1339 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 669 | 669 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1455 | 1455 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 827 | 827 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 66 | 66 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 227 | 95 | 132 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 129 | 60 | 69 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 177 | 177 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 59 | 59 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 331 | 106 | 225 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 150 | 63 | 87 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 144 | 144 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 62 | 59 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 128 | measured | GetObject | 426 | 148 | 278 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 223 | 65 | 158 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 155 | 140 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 256 | measured | DeleteObject | 89 | 59 | 0 | 0 | 0 | namespace_lock_timeout: 30 |
| hot-key-contention | 256 | measured | GetObject | 1048 | 469 | 579 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 504 | 272 | 232 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 200 | 144 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 66 | 66 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 62 | 62 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2091 | 2091 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1158 | 1158 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3815 | 3815 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1362 | 1362 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6182 | 6182 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1122 | 1122 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9333 | 9333 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 898 | 898 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 49 | 49 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 764 | 764 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 60 | 60 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 334 | 334 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 73 | 73 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1477 | 1477 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 90 | 90 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 301 | 301 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2675 | 2675 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 249 | 249 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 32 | 32 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 1673 | 1673 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 99 | 99 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 238 | 238 | 0 | 0 | 0 |  |
