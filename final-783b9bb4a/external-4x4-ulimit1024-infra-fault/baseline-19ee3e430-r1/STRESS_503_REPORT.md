# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `35274` | **Total 503**: `834` (`2.364%`) | **Other HTTP 5xx**: `25` | **OTLP Batches**: `780`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (25) exceeded max_http_500_count (0)
- hot-key-contention c=32: 90 measured attempts, 40 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 30/90 first-attempt failures (limit 25.000%), including 15 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 60/142 first-attempt failures (limit 25.000%), including 28 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 103/308 first-attempt failures (limit 25.000%), including 33 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=64: 2/247 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 78/285 first-attempt failures (limit 0.200%), including 8 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 420 | 50.36% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 344 | 41.25% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 70 | 8.39% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1021 | 191.3 | 0 | 0.00% | 519.91 | 738.59 | 0.00 | - |
| `small-put-storm` | 128 | 1169 | 191.2 | 0 | 0.00% | 52.95 | 1668.07 | 0.00 | - |
| `small-put-storm` | 256 | 1745 | 250.8 | 0 | 0.00% | 59.28 | 4051.31 | 0.00 | - |
| `small-put-storm` | 512 | 1983 | 242.0 | 0 | 0.00% | 638.68 | 6267.45 | 0.00 | - |
| `hot-key-contention` | 32 | 90 | 11.4 | 30 | 33.33% | 1321.43 | 4442.11 | 5012.77 | namespace_lock_timeout:30 |
| `hot-key-contention` | 64 | 142 | 21.1 | 60 | 42.25% | 1237.51 | 5006.18 | 5014.08 | namespace_lock_timeout:60 |
| `hot-key-contention` | 128 | 308 | 40.9 | 103 | 33.44% | 119.87 | 4045.19 | 5020.94 | namespace_lock_timeout:103 |
| `hot-key-contention` | 256 | 401 | 53.7 | 224 | 55.86% | 264.41 | 4998.48 | 5374.58 | namespace_lock_timeout:224 |
| `multipart-blitz` | 32 | 149 | 17.5 | 0 | 0.00% | 1608.23 | 2839.24 | 0.00 | - |
| `multipart-blitz` | 64 | 247 | 21.7 | 2 | 0.81% | 2086.02 | 6808.38 | 4530.93 | storage_write_quorum:2 |
| `multipart-blitz` | 128 | 285 | 23.2 | 70 | 24.56% | 3923.90 | 9920.73 | 2265.23 | storage_write_quorum:70 |
| `multipart-blitz` | 192 | 382 | 19.5 | 166 | 43.46% | 7346.17 | 14152.12 | 3170.84 | namespace_lock_timeout:3, storage_write_quorum:163 |
| `read-list-saturation` | 64 | 2564 | 482.4 | 0 | 0.00% | 57.52 | 689.15 | 0.00 | - |
| `read-list-saturation` | 128 | 4088 | 726.3 | 0 | 0.00% | 86.86 | 956.66 | 0.00 | - |
| `read-list-saturation` | 256 | 6100 | 1067.5 | 0 | 0.00% | 108.19 | 1477.51 | 0.00 | - |
| `read-list-saturation` | 512 | 7817 | 1278.1 | 0 | 0.00% | 195.39 | 3015.15 | 0.00 | - |
| `mixed-release-gate` | 64 | 1005 | 165.6 | 0 | 0.00% | 43.18 | 2638.24 | 0.00 | - |
| `mixed-release-gate` | 128 | 1699 | 264.5 | 0 | 0.00% | 67.32 | 3831.99 | 0.00 | - |
| `mixed-release-gate` | 256 | 3088 | 407.3 | 21 | 0.68% | 88.52 | 5869.02 | 127.12 | storage_read_quorum:21 |
| `mixed-release-gate` | 512 | 991 | 129.9 | 158 | 15.94% | 2088.08 | 7531.50 | 5663.73 | storage_read_quorum:49, storage_write_quorum:109 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 449 | 449 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 572 | 572 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 683 | 683 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 486 | 486 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1249 | 1249 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 496 | 496 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1343 | 1343 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 640 | 640 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 6 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 31 | 7 | 13 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 32 | measured | HeadObject | 13 | 2 | 7 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 40 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | DeleteObject | 12 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 63 | 31 | 12 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 64 | measured | HeadObject | 20 | 8 | 4 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 47 | 22 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 24 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | GetObject | 145 | 104 | 17 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 128 | measured | HeadObject | 63 | 46 | 8 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 128 | measured | PutObject | 76 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 256 | measured | GetObject | 167 | 23 | 86 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | HeadObject | 80 | 15 | 36 | 0 | 0 | namespace_lock_timeout: 29 |
| hot-key-contention | 256 | measured | PutObject | 123 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 114 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 44 | 44 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 40 | 40 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 45 | 44 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 64 | measured | UploadPart | 108 | 107 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 25 | 0 | 0 | 7 | storage_write_quorum: 14 |
| multipart-blitz | 128 | measured | UploadPart | 107 | 67 | 0 | 0 | 1 | storage_write_quorum: 39 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 8 | 0 | 0 | 0 | storage_write_quorum: 17 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 18 | 13 | 0 | 0 | 0 | storage_write_quorum: 5 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 125 | 125 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 71 | 9 | 0 | 0 | 1 | namespace_lock_timeout: 3, storage_write_quorum: 58 |
| multipart-blitz | 192 | measured | UploadPart | 129 | 54 | 0 | 0 | 5 | storage_write_quorum: 70 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 7 | 0 | 0 | 2 | storage_write_quorum: 30 |
| read-list-saturation | 64 | measured | GetObject | 1859 | 1859 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 705 | 705 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3287 | 3287 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 801 | 801 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5393 | 5393 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 707 | 707 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 7132 | 7132 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 685 | 685 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 30 | 30 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 191 | 191 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1392 | 1392 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 187 | 187 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 39 | 33 | 0 | 0 | 6 |  |
| mixed-release-gate | 256 | measured | GetObject | 2675 | 2657 | 0 | 0 | 0 | storage_read_quorum: 18 |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 144 | 0 | 0 | 0 | storage_read_quorum: 3 |
| mixed-release-gate | 256 | measured | PutObject | 227 | 227 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 29 | 22 | 0 | 0 | 7 |  |
| mixed-release-gate | 512 | measured | GetObject | 645 | 621 | 0 | 0 | 0 | storage_read_quorum: 24 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 98 | 73 | 0 | 0 | 0 | storage_read_quorum: 25 |
| mixed-release-gate | 512 | measured | PutObject | 219 | 101 | 0 | 0 | 9 | storage_write_quorum: 109 |
