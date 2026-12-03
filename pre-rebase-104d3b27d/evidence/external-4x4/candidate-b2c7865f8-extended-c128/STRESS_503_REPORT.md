# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `120892` | **Total 503**: `369` (`0.305%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1688`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 369 | 100.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 9870 | 393.7 | 0 | 0.00% | 72.98 | 190.14 | 0.00 | - |
| `small-put-storm` | 64 | 9593 | 381.5 | 0 | 0.00% | 151.27 | 398.61 | 0.00 | - |
| `small-put-storm` | 128 | 9937 | 393.9 | 0 | 0.00% | 313.06 | 692.32 | 0.00 | - |
| `hot-key-contention` | 32 | 2732 | 107.8 | 0 | 0.00% | 192.47 | 2252.85 | 0.00 | - |
| `hot-key-contention` | 64 | 1193 | 44.0 | 90 | 7.54% | 869.24 | 5053.02 | 5049.98 | namespace_lock_timeout:90 |
| `hot-key-contention` | 128 | 1764 | 61.9 | 279 | 15.82% | 803.45 | 5381.88 | 5055.56 | namespace_lock_timeout:279 |
| `multipart-blitz` | 32 | 1595 | 61.8 | 0 | 0.00% | 444.13 | 2010.85 | 0.00 | - |
| `multipart-blitz` | 64 | 1689 | 62.7 | 0 | 0.00% | 861.86 | 4034.76 | 0.00 | - |
| `multipart-blitz` | 128 | 1860 | 64.8 | 0 | 0.00% | 1328.77 | 10283.70 | 0.00 | - |
| `read-list-saturation` | 32 | 22909 | 915.7 | 0 | 0.00% | 30.41 | 118.28 | 0.00 | - |
| `read-list-saturation` | 64 | 22378 | 891.1 | 0 | 0.00% | 33.88 | 506.98 | 0.00 | - |
| `read-list-saturation` | 128 | 23263 | 918.7 | 0 | 0.00% | 35.89 | 1293.29 | 0.00 | - |
| `mixed-release-gate` | 32 | 2568 | 96.6 | 0 | 0.00% | 61.89 | 3337.17 | 0.00 | - |
| `mixed-release-gate` | 64 | 3802 | 133.2 | 0 | 0.00% | 152.31 | 5741.82 | 0.00 | - |
| `mixed-release-gate` | 128 | 5739 | 192.4 | 0 | 0.00% | 383.11 | 5027.29 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 3005 | 3005 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 6865 | 6865 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 2848 | 2848 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 6745 | 6745 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 2821 | 2821 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 7116 | 7116 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 220 | 220 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 818 | 495 | 323 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 315 | 197 | 118 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 1379 | 1379 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 176 | 166 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 64 | measured | GetObject | 457 | 149 | 308 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 268 | 93 | 175 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 292 | 212 | 0 | 0 | 0 | namespace_lock_timeout: 80 |
| hot-key-contention | 128 | measured | DeleteObject | 201 | 137 | 0 | 0 | 0 | namespace_lock_timeout: 64 |
| hot-key-contention | 128 | measured | GetObject | 787 | 212 | 574 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | HeadObject | 373 | 87 | 286 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 403 | 189 | 0 | 0 | 0 | namespace_lock_timeout: 214 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 284 | 284 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 284 | 284 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 175 | 175 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 769 | 769 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 301 | 301 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 301 | 301 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 184 | 184 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 806 | 806 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 97 | 97 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 334 | 334 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 334 | 334 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 190 | 190 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 883 | 883 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 119 | 119 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | GetObject | 14892 | 14892 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 8017 | 8017 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 14518 | 14518 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 7860 | 7860 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 14960 | 14960 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 8303 | 8303 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 75 | 75 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 1026 | 1026 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 1340 | 1340 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1536 | 1536 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 2043 | 2043 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 145 | 145 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2526 | 2526 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 202 | 202 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 2866 | 2866 | 0 | 0 | 0 |  |
