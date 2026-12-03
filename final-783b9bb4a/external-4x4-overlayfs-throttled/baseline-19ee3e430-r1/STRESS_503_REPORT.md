# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `43630` | **Total 503**: `769` (`1.762%`) | **Other HTTP 5xx**: `2` | **OTLP Batches**: `740`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (2) exceeded max_http_500_count (0)
- hot-key-contention c=32: 96 measured attempts, 50 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 27/96 first-attempt failures (limit 25.000%), including 12 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 61/192 first-attempt failures (limit 25.000%), including 27 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 110/292 first-attempt failures (limit 25.000%), including 43 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=64: 8/264 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 152/342 first-attempt failures (limit 0.200%), including 12 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 414 | 53.84% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 346 | 44.99% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 9 | 1.17% | `450-2500ms (backoff_wait)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1392 | 267.3 | 0 | 0.00% | 351.47 | 454.72 | 0.00 | - |
| `small-put-storm` | 128 | 1382 | 237.1 | 0 | 0.00% | 68.15 | 1193.70 | 0.00 | - |
| `small-put-storm` | 256 | 2016 | 289.0 | 0 | 0.00% | 60.59 | 2708.64 | 0.00 | - |
| `small-put-storm` | 512 | 2357 | 312.0 | 0 | 0.00% | 711.41 | 4672.51 | 0.00 | - |
| `hot-key-contention` | 32 | 96 | 14.1 | 27 | 28.12% | 890.45 | 4363.27 | 5012.08 | namespace_lock_timeout:27 |
| `hot-key-contention` | 64 | 192 | 28.2 | 61 | 31.77% | 53.07 | 4255.92 | 5012.17 | namespace_lock_timeout:61 |
| `hot-key-contention` | 128 | 292 | 42.3 | 110 | 37.67% | 70.12 | 4333.97 | 5021.66 | namespace_lock_timeout:110 |
| `hot-key-contention` | 256 | 549 | 70.8 | 216 | 39.34% | 102.30 | 4443.36 | 5219.51 | namespace_lock_timeout:216 |
| `multipart-blitz` | 32 | 188 | 25.6 | 0 | 0.00% | 1134.76 | 1929.43 | 0.00 | - |
| `multipart-blitz` | 64 | 264 | 25.4 | 8 | 3.03% | 1660.50 | 4847.66 | 3539.79 | storage_write_quorum:8 |
| `multipart-blitz` | 128 | 342 | 31.7 | 140 | 40.94% | 1505.12 | 8803.89 | 3744.59 | storage_write_quorum:140 |
| `multipart-blitz` | 192 | 436 | 22.7 | 199 | 45.64% | 2609.51 | 13538.08 | 10876.67 | storage_read_quorum:5, storage_write_quorum:194 |
| `read-list-saturation` | 64 | 2962 | 561.2 | 0 | 0.00% | 54.00 | 743.49 | 0.00 | - |
| `read-list-saturation` | 128 | 4864 | 889.7 | 0 | 0.00% | 59.23 | 713.82 | 0.00 | - |
| `read-list-saturation` | 256 | 7431 | 1266.4 | 0 | 0.00% | 76.24 | 1135.95 | 0.00 | - |
| `read-list-saturation` | 512 | 11213 | 1844.5 | 0 | 0.00% | 111.68 | 2467.28 | 0.00 | - |
| `mixed-release-gate` | 64 | 1200 | 220.0 | 0 | 0.00% | 81.72 | 1323.92 | 0.00 | - |
| `mixed-release-gate` | 128 | 1805 | 287.4 | 0 | 0.00% | 140.61 | 2349.32 | 0.00 | - |
| `mixed-release-gate` | 256 | 2817 | 375.6 | 0 | 0.00% | 125.07 | 4265.31 | 0.00 | - |
| `mixed-release-gate` | 512 | 1832 | 235.8 | 8 | 0.44% | 594.44 | 7540.10 | 4508.32 | storage_read_quorum:4, storage_write_quorum:4 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 529 | 529 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 863 | 863 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 639 | 639 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1316 | 1316 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 700 | 700 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1499 | 1499 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 858 | 858 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 6 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | GetObject | 37 | 14 | 15 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 32 | measured | HeadObject | 15 | 7 | 4 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 38 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 13 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | GetObject | 91 | 71 | 0 | 0 | 0 | namespace_lock_timeout: 20 |
| hot-key-contention | 64 | measured | HeadObject | 33 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 55 | 27 | 0 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 128 | measured | DeleteObject | 20 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 128 | measured | GetObject | 143 | 103 | 10 | 0 | 0 | namespace_lock_timeout: 30 |
| hot-key-contention | 128 | measured | HeadObject | 54 | 39 | 2 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 128 | measured | PutObject | 75 | 19 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | GetObject | 263 | 105 | 106 | 0 | 0 | namespace_lock_timeout: 52 |
| hot-key-contention | 256 | measured | HeadObject | 137 | 58 | 54 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | PutObject | 118 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 115 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 65 | 65 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 7 | 7 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 57 | 50 | 0 | 0 | 0 | storage_write_quorum: 7 |
| multipart-blitz | 64 | measured | UploadPart | 111 | 110 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 11 | 10 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 132 | 101 | 0 | 0 | 0 | storage_write_quorum: 31 |
| multipart-blitz | 128 | measured | PutObject | 65 | 35 | 0 | 0 | 4 | storage_write_quorum: 26 |
| multipart-blitz | 128 | measured | UploadPart | 104 | 40 | 0 | 0 | 8 | storage_write_quorum: 56 |
| multipart-blitz | 128 | measured | UploadPartCopy | 30 | 4 | 0 | 0 | 0 | storage_write_quorum: 26 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 27 | 22 | 0 | 0 | 0 | storage_write_quorum: 5 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 165 | 55 | 0 | 0 | 0 | storage_write_quorum: 110 |
| multipart-blitz | 192 | measured | PutObject | 111 | 26 | 0 | 0 | 23 | storage_write_quorum: 62 |
| multipart-blitz | 192 | measured | UploadPart | 115 | 92 | 0 | 0 | 6 | storage_write_quorum: 17 |
| multipart-blitz | 192 | measured | UploadPartCopy | 18 | 13 | 0 | 0 | 0 | storage_read_quorum: 5 |
| read-list-saturation | 64 | measured | GetObject | 2042 | 2042 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 920 | 920 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3654 | 3654 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1210 | 1210 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6277 | 6277 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1154 | 1154 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 10296 | 10296 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 917 | 917 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 42 | 42 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 58 | 58 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 357 | 357 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 44 | 44 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1391 | 1391 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 92 | 92 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 278 | 278 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2340 | 2340 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 279 | 279 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 37 | 25 | 0 | 0 | 12 |  |
| mixed-release-gate | 512 | measured | GetObject | 1426 | 1422 | 0 | 0 | 0 | storage_read_quorum: 4 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 128 | 128 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 241 | 237 | 0 | 0 | 0 | storage_write_quorum: 4 |
