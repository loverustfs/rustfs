# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `36407` | **Total 503**: `451` (`1.239%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `864`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 29/116 first-attempt failures (limit 25.000%), including 15 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 46/153 first-attempt failures (limit 25.000%), including 14 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 104/272 first-attempt failures (limit 25.000%), including 35 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 430 | 95.34% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_read_quorum` | 17 | 3.77% | `10-150ms (fast_reject)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 3 | `storage_write_quorum` | 4 | 0.89% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 985 | 184.3 | 0 | 0.00% | 526.56 | 789.40 | 0.00 | - |
| `small-put-storm` | 128 | 1173 | 193.4 | 0 | 0.00% | 53.88 | 1695.37 | 0.00 | - |
| `small-put-storm` | 256 | 1792 | 259.1 | 0 | 0.00% | 69.00 | 3714.39 | 0.00 | - |
| `small-put-storm` | 512 | 1844 | 222.7 | 21 | 1.14% | 968.29 | 6265.27 | 16.18 | storage_read_quorum:17, storage_write_quorum:4 |
| `hot-key-contention` | 32 | 116 | 14.9 | 29 | 25.00% | 583.92 | 4006.46 | 5006.90 | namespace_lock_timeout:29 |
| `hot-key-contention` | 64 | 153 | 22.1 | 46 | 30.07% | 56.44 | 4962.76 | 5040.56 | namespace_lock_timeout:46 |
| `hot-key-contention` | 128 | 272 | 37.3 | 104 | 38.24% | 168.69 | 5012.39 | 5025.72 | namespace_lock_timeout:104 |
| `hot-key-contention` | 256 | 507 | 74.9 | 249 | 49.11% | 197.07 | 1727.02 | 5214.11 | namespace_lock_timeout:249 |
| `multipart-blitz` | 32 | 164 | 19.7 | 0 | 0.00% | 1268.86 | 2715.72 | 0.00 | - |
| `multipart-blitz` | 64 | 266 | 19.8 | 0 | 0.00% | 2122.34 | 4844.43 | 0.00 | - |
| `multipart-blitz` | 128 | 467 | 19.7 | 0 | 0.00% | 3813.70 | 10580.15 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 28.8 | 2 | 0.29% | 4449.23 | 12045.64 | 8845.95 | namespace_lock_timeout:2 |
| `read-list-saturation` | 64 | 2584 | 501.5 | 0 | 0.00% | 45.15 | 682.97 | 0.00 | - |
| `read-list-saturation` | 128 | 3823 | 662.7 | 0 | 0.00% | 44.16 | 1472.74 | 0.00 | - |
| `read-list-saturation` | 256 | 6315 | 1077.5 | 0 | 0.00% | 103.37 | 1321.63 | 0.00 | - |
| `read-list-saturation` | 512 | 6757 | 1069.2 | 0 | 0.00% | 227.48 | 2790.72 | 0.00 | - |
| `mixed-release-gate` | 64 | 904 | 156.2 | 0 | 0.00% | 63.51 | 2793.64 | 0.00 | - |
| `mixed-release-gate` | 128 | 1598 | 202.3 | 0 | 0.00% | 103.01 | 5386.50 | 0.00 | - |
| `mixed-release-gate` | 256 | 3098 | 454.0 | 0 | 0.00% | 81.41 | 5390.60 | 0.00 | - |
| `mixed-release-gate` | 512 | 2901 | 365.1 | 0 | 0.00% | 374.43 | 7038.40 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 426 | 426 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 559 | 559 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 683 | 683 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 490 | 490 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1264 | 1264 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 528 | 528 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1214 | 1197 | 0 | 0 | 0 | storage_read_quorum: 17 |
| small-put-storm | 512 | measured | PutObject | 630 | 626 | 0 | 0 | 0 | storage_write_quorum: 4 |
| hot-key-contention | 32 | measured | DeleteObject | 7 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 44 | 17 | 16 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 32 | measured | HeadObject | 11 | 3 | 4 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 54 | 41 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 64 | measured | DeleteObject | 19 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 70 | 48 | 14 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | HeadObject | 27 | 19 | 2 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | PutObject | 37 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 20 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 128 | measured | GetObject | 125 | 40 | 64 | 0 | 0 | namespace_lock_timeout: 21 |
| hot-key-contention | 128 | measured | HeadObject | 44 | 18 | 12 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 83 | 25 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | DeleteObject | 33 | 4 | 0 | 0 | 0 | namespace_lock_timeout: 29 |
| hot-key-contention | 256 | measured | GetObject | 257 | 140 | 40 | 0 | 0 | namespace_lock_timeout: 77 |
| hot-key-contention | 256 | measured | HeadObject | 99 | 56 | 15 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 256 | measured | PutObject | 118 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 115 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 22 | 22 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 22 | 22 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 51 | 51 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 52 | 52 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 224 | 224 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 66 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1876 | 1876 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 708 | 708 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3163 | 3163 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 660 | 660 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5499 | 5499 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 816 | 816 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 6119 | 6119 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 638 | 638 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 21 | 21 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 698 | 698 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 144 | 144 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 19 | 19 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1358 | 1358 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 72 | 72 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 149 | 149 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2675 | 2675 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 238 | 238 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2409 | 2409 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 169 | 169 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 285 | 285 | 0 | 0 | 0 |  |
