# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `37437` | **Total 503**: `114` (`0.304%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `880`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 114 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 984 | 184.7 | 0 | 0.00% | 519.98 | 750.21 | 0.00 | - |
| `small-put-storm` | 128 | 1175 | 195.5 | 0 | 0.00% | 52.61 | 1655.74 | 0.00 | - |
| `small-put-storm` | 256 | 1798 | 252.8 | 0 | 0.00% | 58.39 | 3592.75 | 0.00 | - |
| `small-put-storm` | 512 | 1833 | 214.4 | 0 | 0.00% | 921.53 | 6458.13 | 0.00 | - |
| `hot-key-contention` | 32 | 527 | 89.2 | 0 | 0.00% | 262.02 | 1552.93 | 0.00 | - |
| `hot-key-contention` | 64 | 564 | 80.0 | 2 | 0.35% | 248.14 | 4823.81 | 5145.75 | namespace_lock_timeout:2 |
| `hot-key-contention` | 128 | 601 | 73.3 | 10 | 1.66% | 261.13 | 5078.09 | 5307.20 | namespace_lock_timeout:10 |
| `hot-key-contention` | 256 | 990 | 103.2 | 102 | 10.30% | 1583.02 | 5432.50 | 5420.67 | namespace_lock_timeout:102 |
| `multipart-blitz` | 32 | 165 | 20.3 | 0 | 0.00% | 1321.34 | 2686.98 | 0.00 | - |
| `multipart-blitz` | 64 | 252 | 19.1 | 0 | 0.00% | 2114.05 | 7374.75 | 0.00 | - |
| `multipart-blitz` | 128 | 465 | 22.6 | 0 | 0.00% | 3966.37 | 8115.33 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 20.7 | 0 | 0.00% | 5738.08 | 17141.95 | 0.00 | - |
| `read-list-saturation` | 64 | 2322 | 434.8 | 0 | 0.00% | 52.09 | 712.25 | 0.00 | - |
| `read-list-saturation` | 128 | 4143 | 773.2 | 0 | 0.00% | 84.82 | 808.46 | 0.00 | - |
| `read-list-saturation` | 256 | 6174 | 1103.0 | 0 | 0.00% | 111.87 | 1273.40 | 0.00 | - |
| `read-list-saturation` | 512 | 7854 | 1299.9 | 0 | 0.00% | 193.49 | 2716.89 | 0.00 | - |
| `mixed-release-gate` | 64 | 1093 | 197.2 | 0 | 0.00% | 47.23 | 1589.75 | 0.00 | - |
| `mixed-release-gate` | 128 | 1692 | 269.0 | 0 | 0.00% | 64.94 | 3720.38 | 0.00 | - |
| `mixed-release-gate` | 256 | 3066 | 428.5 | 0 | 0.00% | 100.27 | 5558.63 | 0.00 | - |
| `mixed-release-gate` | 512 | 1051 | 117.0 | 0 | 0.00% | 2284.31 | 8940.13 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 426 | 426 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 558 | 558 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 683 | 683 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 492 | 492 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1255 | 1255 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 543 | 543 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1179 | 1179 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 654 | 654 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 48 | 48 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 220 | 87 | 133 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 113 | 48 | 65 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 146 | 146 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 37 | 36 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 64 | measured | GetObject | 299 | 130 | 169 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 128 | 63 | 65 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 100 | 99 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | DeleteObject | 44 | 44 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | GetObject | 316 | 264 | 52 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 120 | 105 | 15 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 121 | 111 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 256 | measured | DeleteObject | 72 | 57 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 256 | measured | GetObject | 519 | 144 | 375 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 261 | 68 | 193 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 138 | 51 | 0 | 0 | 0 | namespace_lock_timeout: 87 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 22 | 22 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 22 | 22 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 55 | 55 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 50 | 50 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 224 | 224 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1749 | 1749 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 573 | 573 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3308 | 3308 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 835 | 835 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5374 | 5374 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 800 | 800 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 7160 | 7160 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 694 | 694 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 260 | 260 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 37 | 37 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1389 | 1389 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 80 | 80 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 186 | 186 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2659 | 2659 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 221 | 221 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 29 | 29 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 740 | 740 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 68 | 68 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 214 | 214 | 0 | 0 | 0 |  |
