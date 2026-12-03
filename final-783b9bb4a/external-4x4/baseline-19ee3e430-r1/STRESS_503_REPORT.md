# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `36714` | **Total 503**: `461` (`1.256%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `864`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 29/108 first-attempt failures (limit 25.000%), including 13 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 54/172 first-attempt failures (limit 25.000%), including 18 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 106/286 first-attempt failures (limit 25.000%), including 37 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 442 | 95.88% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_read_quorum` | 12 | 2.60% | `10-150ms (fast_reject)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 3 | `storage_write_quorum` | 7 | 1.52% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1023 | 193.1 | 0 | 0.00% | 494.05 | 709.03 | 0.00 | - |
| `small-put-storm` | 128 | 1194 | 199.1 | 0 | 0.00% | 62.80 | 1528.01 | 0.00 | - |
| `small-put-storm` | 256 | 1777 | 255.5 | 0 | 0.00% | 65.40 | 3863.59 | 0.00 | - |
| `small-put-storm` | 512 | 1820 | 223.7 | 19 | 1.04% | 820.15 | 6430.32 | 21.64 | storage_read_quorum:12, storage_write_quorum:7 |
| `hot-key-contention` | 32 | 108 | 13.6 | 29 | 26.85% | 1263.29 | 4995.46 | 5015.63 | namespace_lock_timeout:29 |
| `hot-key-contention` | 64 | 172 | 24.7 | 54 | 31.40% | 45.49 | 2631.76 | 5072.35 | namespace_lock_timeout:54 |
| `hot-key-contention` | 128 | 286 | 38.0 | 106 | 37.06% | 103.53 | 4992.50 | 5196.66 | namespace_lock_timeout:106 |
| `hot-key-contention` | 256 | 502 | 70.8 | 251 | 50.00% | 158.14 | 4029.04 | 5191.07 | namespace_lock_timeout:251 |
| `multipart-blitz` | 32 | 157 | 19.1 | 0 | 0.00% | 1332.03 | 2788.17 | 0.00 | - |
| `multipart-blitz` | 64 | 263 | 21.2 | 0 | 0.00% | 1993.18 | 4996.25 | 0.00 | - |
| `multipart-blitz` | 128 | 461 | 22.9 | 0 | 0.00% | 3855.85 | 8448.21 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 21.3 | 2 | 0.29% | 5451.73 | 18946.43 | 5073.94 | namespace_lock_timeout:2 |
| `read-list-saturation` | 64 | 2649 | 505.0 | 0 | 0.00% | 54.69 | 656.31 | 0.00 | - |
| `read-list-saturation` | 128 | 4104 | 755.4 | 0 | 0.00% | 67.57 | 951.39 | 0.00 | - |
| `read-list-saturation` | 256 | 6226 | 1067.0 | 0 | 0.00% | 103.82 | 1481.50 | 0.00 | - |
| `read-list-saturation` | 512 | 8001 | 1313.6 | 0 | 0.00% | 193.56 | 2477.36 | 0.00 | - |
| `mixed-release-gate` | 64 | 1050 | 182.7 | 0 | 0.00% | 44.52 | 2270.98 | 0.00 | - |
| `mixed-release-gate` | 128 | 1739 | 271.5 | 0 | 0.00% | 77.72 | 3295.66 | 0.00 | - |
| `mixed-release-gate` | 256 | 3086 | 409.6 | 0 | 0.00% | 91.56 | 5624.77 | 0.00 | - |
| `mixed-release-gate` | 512 | 1408 | 159.4 | 0 | 0.00% | 1213.89 | 8751.07 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 426 | 426 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 597 | 597 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 683 | 683 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 511 | 511 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1255 | 1255 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 522 | 522 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1171 | 1159 | 0 | 0 | 0 | storage_read_quorum: 12 |
| small-put-storm | 512 | measured | PutObject | 649 | 642 | 0 | 0 | 0 | storage_write_quorum: 7 |
| hot-key-contention | 32 | measured | DeleteObject | 10 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 36 | 10 | 16 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 14 | 7 | 4 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 48 | 33 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 64 | measured | DeleteObject | 15 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 70 | 31 | 29 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 64 | measured | HeadObject | 47 | 17 | 22 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 40 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 29 |
| hot-key-contention | 128 | measured | DeleteObject | 24 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | GetObject | 126 | 50 | 51 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | HeadObject | 68 | 26 | 30 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | PutObject | 68 | 15 | 0 | 0 | 0 | namespace_lock_timeout: 53 |
| hot-key-contention | 256 | measured | DeleteObject | 30 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 255 | 172 | 0 | 0 | 0 | namespace_lock_timeout: 83 |
| hot-key-contention | 256 | measured | HeadObject | 92 | 60 | 0 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 125 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 114 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 52 | 52 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 51 | 51 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 122 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1968 | 1968 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 681 | 681 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3293 | 3293 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 811 | 811 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5524 | 5524 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 702 | 702 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 7284 | 7284 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 717 | 717 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 30 | 30 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 236 | 236 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1403 | 1403 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 216 | 216 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 39 | 39 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2675 | 2675 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 225 | 225 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 28 | 28 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 1073 | 1073 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 225 | 225 | 0 | 0 | 0 |  |
