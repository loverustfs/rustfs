# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `54799` | **Total 503**: `50` (`0.091%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `666`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 49 | 98.00% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `internode_rpc_unavailable_3s_window` | 1 | 2.00% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2373 | 462.7 | 0 | 0.00% | 121.17 | 327.20 | 0.00 | - |
| `small-put-storm` | 128 | 2462 | 469.0 | 0 | 0.00% | 256.78 | 581.05 | 0.00 | - |
| `small-put-storm` | 256 | 2843 | 519.0 | 0 | 0.00% | 419.78 | 1204.60 | 0.00 | - |
| `small-put-storm` | 512 | 3323 | 584.1 | 0 | 0.00% | 626.77 | 2288.64 | 0.00 | - |
| `hot-key-contention` | 32 | 917 | 168.1 | 0 | 0.00% | 139.97 | 988.42 | 0.00 | - |
| `hot-key-contention` | 64 | 887 | 118.8 | 0 | 0.00% | 220.03 | 4502.35 | 0.00 | - |
| `hot-key-contention` | 128 | 753 | 97.9 | 7 | 0.93% | 129.87 | 4890.41 | 5221.16 | namespace_lock_timeout:7 |
| `hot-key-contention` | 256 | 1733 | 177.4 | 42 | 2.42% | 144.79 | 5117.54 | 5216.58 | namespace_lock_timeout:42 |
| `multipart-blitz` | 32 | 399 | 57.1 | 0 | 0.00% | 445.52 | 1992.47 | 0.00 | - |
| `multipart-blitz` | 64 | 510 | 64.2 | 0 | 0.00% | 807.71 | 4109.63 | 0.00 | - |
| `multipart-blitz` | 128 | 581 | 59.9 | 0 | 0.00% | 1629.83 | 9067.94 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.8 | 0 | 0.00% | 2281.62 | 12997.10 | 0.00 | - |
| `read-list-saturation` | 64 | 4834 | 942.8 | 0 | 0.00% | 33.72 | 446.35 | 0.00 | - |
| `read-list-saturation` | 128 | 5787 | 1095.4 | 0 | 0.00% | 47.59 | 767.80 | 0.00 | - |
| `read-list-saturation` | 256 | 7805 | 1407.3 | 0 | 0.00% | 70.63 | 1281.86 | 0.00 | - |
| `read-list-saturation` | 512 | 10143 | 1773.0 | 0 | 0.00% | 94.57 | 2256.70 | 0.00 | - |
| `mixed-release-gate` | 64 | 1623 | 282.0 | 0 | 0.00% | 133.67 | 1078.75 | 0.00 | - |
| `mixed-release-gate` | 128 | 1933 | 333.3 | 0 | 0.00% | 211.93 | 1886.25 | 0.00 | - |
| `mixed-release-gate` | 256 | 2397 | 352.6 | 0 | 0.00% | 405.99 | 3060.55 | 0.00 | - |
| `mixed-release-gate` | 512 | 2808 | 366.3 | 1 | 0.04% | 588.44 | 7328.66 | 3734.20 | internode_rpc_unavailable_3s_window:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 735 | 735 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1638 | 1638 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 892 | 892 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1570 | 1570 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1242 | 1242 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1601 | 1601 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1676 | 1676 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1647 | 1647 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 110 | 110 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 330 | 163 | 167 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 172 | 105 | 67 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 305 | 305 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 84 | 84 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 407 | 190 | 217 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 210 | 98 | 112 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 186 | 186 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 54 | 54 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | GetObject | 371 | 183 | 188 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 169 | 83 | 86 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 159 | 152 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 256 | measured | DeleteObject | 88 | 79 | 0 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 256 | measured | GetObject | 1007 | 704 | 303 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 418 | 264 | 154 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 220 | 187 | 0 | 0 | 0 | namespace_lock_timeout: 33 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 49 | 49 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 185 | 185 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 92 | 92 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 92 | 92 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 50 | 50 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 240 | 240 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 36 | 36 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 107 | 107 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 107 | 107 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 275 | 275 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2983 | 2983 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1851 | 1851 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4091 | 4091 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1696 | 1696 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6376 | 6376 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1429 | 1429 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9206 | 9206 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 937 | 937 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 49 | 49 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 862 | 862 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 57 | 57 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 655 | 655 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 58 | 58 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1201 | 1201 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 88 | 88 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 586 | 586 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 48 | 48 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1569 | 1569 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 127 | 127 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 653 | 653 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 53 | 52 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1 |
| mixed-release-gate | 512 | measured | GetObject | 1967 | 1967 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 112 | 112 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 676 | 676 | 0 | 0 | 0 |  |
