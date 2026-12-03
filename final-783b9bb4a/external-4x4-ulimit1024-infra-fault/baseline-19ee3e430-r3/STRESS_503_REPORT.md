# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `41206` | **Total 503**: `750` (`1.820%`) | **Other HTTP 5xx**: `60` | **OTLP Batches**: `716`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (60) exceeded max_http_500_count (0)
- hot-key-contention c=32: 88 measured attempts, 40 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 30/88 first-attempt failures (limit 25.000%), including 15 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 57/201 first-attempt failures (limit 25.000%), including 22 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 88/361 first-attempt failures (limit 25.000%), including 20 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=64: 8/249 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 102/288 first-attempt failures (limit 0.200%), including 20 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 393 | 52.40% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 248 | 33.07% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 109 | 14.53% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1229 | 234.0 | 0 | 0.00% | 397.44 | 570.73 | 0.00 | - |
| `small-put-storm` | 128 | 1364 | 236.5 | 0 | 0.00% | 66.05 | 1220.69 | 0.00 | - |
| `small-put-storm` | 256 | 1947 | 305.1 | 0 | 0.00% | 75.72 | 2825.40 | 0.00 | - |
| `small-put-storm` | 512 | 2146 | 275.1 | 0 | 0.00% | 733.76 | 5637.70 | 0.00 | - |
| `hot-key-contention` | 32 | 88 | 13.4 | 30 | 34.09% | 185.15 | 5013.12 | 5011.92 | namespace_lock_timeout:30 |
| `hot-key-contention` | 64 | 201 | 26.2 | 57 | 28.36% | 43.98 | 4787.85 | 5012.27 | namespace_lock_timeout:57 |
| `hot-key-contention` | 128 | 361 | 53.2 | 88 | 24.38% | 42.57 | 4635.05 | 5150.94 | namespace_lock_timeout:88 |
| `hot-key-contention` | 256 | 519 | 68.3 | 218 | 42.00% | 1160.68 | 4945.33 | 5035.45 | namespace_lock_timeout:218 |
| `multipart-blitz` | 32 | 178 | 23.2 | 0 | 0.00% | 1130.64 | 2216.41 | 0.00 | - |
| `multipart-blitz` | 64 | 249 | 24.6 | 8 | 3.21% | 1902.42 | 5692.44 | 3945.73 | storage_write_quorum:8 |
| `multipart-blitz` | 128 | 288 | 26.8 | 82 | 28.47% | 3207.43 | 5223.15 | 2843.36 | storage_write_quorum:82 |
| `multipart-blitz` | 192 | 405 | 28.3 | 138 | 34.07% | 5384.12 | 11329.18 | 2870.16 | storage_write_quorum:138 |
| `read-list-saturation` | 64 | 2894 | 536.1 | 0 | 0.00% | 41.38 | 568.45 | 0.00 | - |
| `read-list-saturation` | 128 | 4595 | 853.9 | 0 | 0.00% | 57.65 | 900.59 | 0.00 | - |
| `read-list-saturation` | 256 | 7090 | 1165.9 | 0 | 0.00% | 78.87 | 1798.49 | 0.00 | - |
| `read-list-saturation` | 512 | 9335 | 1601.2 | 0 | 0.00% | 151.37 | 2367.22 | 0.00 | - |
| `mixed-release-gate` | 64 | 1180 | 220.6 | 0 | 0.00% | 37.39 | 1170.88 | 0.00 | - |
| `mixed-release-gate` | 128 | 1841 | 304.8 | 0 | 0.00% | 53.59 | 2891.12 | 0.00 | - |
| `mixed-release-gate` | 256 | 3255 | 461.1 | 26 | 0.80% | 69.48 | 5346.32 | 134.18 | storage_read_quorum:24, storage_write_quorum:2 |
| `mixed-release-gate` | 512 | 2041 | 265.5 | 103 | 5.05% | 413.39 | 7587.40 | 2519.24 | storage_read_quorum:85, storage_write_quorum:18 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 486 | 486 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 743 | 743 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 727 | 727 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 637 | 637 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1285 | 1285 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 662 | 662 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1392 | 1392 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 754 | 754 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 10 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 32 | 8 | 13 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 32 | measured | HeadObject | 13 | 4 | 5 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 33 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 64 | measured | DeleteObject | 12 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 110 | 86 | 9 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 64 | measured | HeadObject | 33 | 24 | 2 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 46 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 128 | measured | DeleteObject | 18 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | GetObject | 203 | 123 | 71 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | HeadObject | 75 | 35 | 29 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 128 | measured | PutObject | 65 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 59 |
| hot-key-contention | 256 | measured | DeleteObject | 35 | 14 | 0 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 256 | measured | GetObject | 235 | 48 | 132 | 0 | 0 | namespace_lock_timeout: 55 |
| hot-key-contention | 256 | measured | HeadObject | 107 | 26 | 55 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 256 | measured | PutObject | 142 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 116 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 37 | 37 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 56 | 52 | 0 | 0 | 0 | storage_write_quorum: 4 |
| multipart-blitz | 64 | measured | UploadPart | 102 | 99 | 0 | 0 | 0 | storage_write_quorum: 3 |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 12 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 17 | 17 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 73 | 36 | 0 | 0 | 13 | storage_write_quorum: 24 |
| multipart-blitz | 128 | measured | UploadPart | 91 | 47 | 0 | 0 | 4 | storage_write_quorum: 40 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 4 | 0 | 0 | 3 | storage_write_quorum: 18 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 18 | 13 | 0 | 0 | 0 | storage_write_quorum: 5 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 126 | 126 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 97 | 25 | 0 | 0 | 14 | storage_write_quorum: 58 |
| multipart-blitz | 192 | measured | UploadPart | 125 | 50 | 0 | 0 | 21 | storage_write_quorum: 54 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 6 | 0 | 0 | 12 | storage_write_quorum: 21 |
| read-list-saturation | 64 | measured | GetObject | 1998 | 1998 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 896 | 896 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3557 | 3557 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1038 | 1038 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6234 | 6234 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 856 | 856 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8491 | 8491 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 844 | 844 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 45 | 45 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 755 | 755 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 319 | 319 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1446 | 1446 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 257 | 257 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 70 | 59 | 0 | 0 | 11 |  |
| mixed-release-gate | 256 | measured | GetObject | 2761 | 2742 | 0 | 0 | 1 | storage_read_quorum: 18 |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 141 | 0 | 0 | 0 | storage_read_quorum: 6 |
| mixed-release-gate | 256 | measured | PutObject | 277 | 275 | 0 | 0 | 0 | storage_write_quorum: 2 |
| mixed-release-gate | 512 | measured | DeleteObjects | 32 | 20 | 0 | 0 | 12 |  |
| mixed-release-gate | 512 | measured | GetObject | 1644 | 1566 | 0 | 0 | 5 | storage_read_quorum: 73 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 126 | 114 | 0 | 0 | 0 | storage_read_quorum: 12 |
| mixed-release-gate | 512 | measured | PutObject | 239 | 221 | 0 | 0 | 0 | storage_write_quorum: 18 |
