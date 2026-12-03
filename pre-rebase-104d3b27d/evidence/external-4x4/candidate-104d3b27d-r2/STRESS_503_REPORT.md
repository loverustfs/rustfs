# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **PASS**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `53573` | **Total 503**: `65` (`0.121%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `664`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 62 | 95.38% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_unattributed` | 2 | 3.08% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 3 | `internode_rpc_unavailable_3s_window` | 1 | 1.54% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2141 | 416.1 | 0 | 0.00% | 122.53 | 468.37 | 0.00 | - |
| `small-put-storm` | 128 | 2218 | 423.9 | 0 | 0.00% | 267.20 | 797.92 | 0.00 | - |
| `small-put-storm` | 256 | 2757 | 505.4 | 0 | 0.00% | 434.46 | 1245.12 | 0.00 | - |
| `small-put-storm` | 512 | 3329 | 585.1 | 0 | 0.00% | 613.32 | 2507.30 | 0.00 | - |
| `hot-key-contention` | 32 | 576 | 85.9 | 0 | 0.00% | 81.72 | 2825.39 | 0.00 | - |
| `hot-key-contention` | 64 | 895 | 137.5 | 0 | 0.00% | 168.27 | 3429.58 | 0.00 | - |
| `hot-key-contention` | 128 | 855 | 127.1 | 8 | 0.94% | 180.36 | 4904.01 | 5023.77 | namespace_lock_timeout:8 |
| `hot-key-contention` | 256 | 1214 | 137.4 | 54 | 4.45% | 867.43 | 5079.86 | 5319.53 | namespace_lock_timeout:54 |
| `multipart-blitz` | 32 | 429 | 63.0 | 0 | 0.00% | 422.51 | 2104.80 | 0.00 | - |
| `multipart-blitz` | 64 | 495 | 62.1 | 0 | 0.00% | 852.84 | 4126.05 | 0.00 | - |
| `multipart-blitz` | 128 | 597 | 59.9 | 0 | 0.00% | 1668.47 | 9209.80 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 52.5 | 0 | 0.00% | 2235.83 | 13094.35 | 0.00 | - |
| `read-list-saturation` | 64 | 4854 | 944.8 | 0 | 0.00% | 31.52 | 466.48 | 0.00 | - |
| `read-list-saturation` | 128 | 5795 | 1094.6 | 0 | 0.00% | 45.60 | 798.70 | 0.00 | - |
| `read-list-saturation` | 256 | 7813 | 1407.7 | 0 | 0.00% | 69.31 | 1412.41 | 0.00 | - |
| `read-list-saturation` | 512 | 10032 | 1754.3 | 0 | 0.00% | 90.44 | 2117.43 | 0.00 | - |
| `mixed-release-gate` | 64 | 1657 | 279.7 | 0 | 0.00% | 132.82 | 1079.16 | 0.00 | - |
| `mixed-release-gate` | 128 | 1981 | 334.0 | 0 | 0.00% | 214.15 | 1731.44 | 0.00 | - |
| `mixed-release-gate` | 256 | 2285 | 334.1 | 0 | 0.00% | 399.15 | 3455.47 | 0.00 | - |
| `mixed-release-gate` | 512 | 2962 | 371.1 | 3 | 0.10% | 661.26 | 7080.77 | 1104.77 | internode_rpc_unavailable_3s_window:1, service_unavailable_unattributed:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 696 | 696 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1445 | 1445 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 837 | 837 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1381 | 1381 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1158 | 1158 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1599 | 1599 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1696 | 1696 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1633 | 1633 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 67 | 67 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 217 | 128 | 89 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 115 | 72 | 43 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 177 | 177 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 94 | 94 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 406 | 207 | 199 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 222 | 90 | 132 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 173 | 173 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 67 | 67 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | GetObject | 417 | 314 | 103 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 172 | 123 | 49 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 199 | 191 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 256 | measured | DeleteObject | 84 | 79 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 256 | measured | GetObject | 613 | 250 | 363 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 304 | 150 | 154 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 213 | 164 | 0 | 0 | 0 | namespace_lock_timeout: 49 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 77 | 77 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 77 | 77 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 44 | 44 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 206 | 206 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 89 | 89 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 50 | 50 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 235 | 235 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 32 | 32 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 282 | 282 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 48 | 48 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3027 | 3027 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1827 | 1827 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4099 | 4099 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1696 | 1696 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6393 | 6393 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1420 | 1420 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9061 | 9061 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 971 | 971 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 49 | 49 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 860 | 860 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 692 | 692 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1226 | 1226 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 93 | 93 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 601 | 601 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 43 | 43 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1527 | 1527 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 110 | 110 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 605 | 605 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 50 | 47 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1, service_unavailable_unattributed: 2 |
| mixed-release-gate | 512 | measured | GetObject | 2064 | 2064 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 122 | 122 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 726 | 726 | 0 | 0 | 0 |  |
