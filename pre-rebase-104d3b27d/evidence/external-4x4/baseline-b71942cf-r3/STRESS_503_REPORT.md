# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `48929` | **Total 503**: `448` (`0.916%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `656`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 30/104 first-attempt failures (limit 25.000%), including 13 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 60/217 first-attempt failures (limit 25.000%), including 24 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 120/348 first-attempt failures (limit 25.000%), including 45 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 441 | 98.44% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `service_unavailable_unattributed` | 4 | 0.89% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 3 | `internode_rpc_unavailable_3s_window` | 3 | 0.67% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2234 | 435.4 | 0 | 0.00% | 129.88 | 348.61 | 0.00 | - |
| `small-put-storm` | 128 | 2319 | 442.2 | 0 | 0.00% | 282.66 | 632.41 | 0.00 | - |
| `small-put-storm` | 256 | 2675 | 492.7 | 0 | 0.00% | 455.07 | 1432.71 | 0.00 | - |
| `small-put-storm` | 512 | 3226 | 569.0 | 0 | 0.00% | 600.07 | 2317.76 | 0.00 | - |
| `hot-key-contention` | 32 | 104 | 13.2 | 30 | 28.85% | 269.74 | 3634.36 | 5010.10 | namespace_lock_timeout:30 |
| `hot-key-contention` | 64 | 217 | 30.2 | 60 | 27.65% | 28.10 | 4753.25 | 5011.42 | namespace_lock_timeout:60 |
| `hot-key-contention` | 128 | 348 | 51.9 | 120 | 34.48% | 41.20 | 1682.19 | 5011.97 | namespace_lock_timeout:120 |
| `hot-key-contention` | 256 | 451 | 64.9 | 231 | 51.22% | 1348.97 | 4988.65 | 5014.78 | namespace_lock_timeout:231 |
| `multipart-blitz` | 32 | 397 | 58.2 | 0 | 0.00% | 480.09 | 2161.77 | 0.00 | - |
| `multipart-blitz` | 64 | 479 | 61.0 | 0 | 0.00% | 847.78 | 4050.70 | 0.00 | - |
| `multipart-blitz` | 128 | 596 | 60.4 | 0 | 0.00% | 1648.93 | 8936.00 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 51.8 | 0 | 0.00% | 2457.60 | 13235.33 | 0.00 | - |
| `read-list-saturation` | 64 | 4589 | 892.1 | 0 | 0.00% | 36.99 | 468.66 | 0.00 | - |
| `read-list-saturation` | 128 | 5503 | 1034.2 | 0 | 0.00% | 52.12 | 893.66 | 0.00 | - |
| `read-list-saturation` | 256 | 7586 | 1365.4 | 0 | 0.00% | 73.66 | 1564.66 | 0.00 | - |
| `read-list-saturation` | 512 | 9578 | 1652.0 | 0 | 0.00% | 103.14 | 2230.23 | 0.00 | - |
| `mixed-release-gate` | 64 | 1511 | 271.8 | 0 | 0.00% | 146.74 | 1183.26 | 0.00 | - |
| `mixed-release-gate` | 128 | 1759 | 313.4 | 0 | 0.00% | 260.05 | 1882.10 | 0.00 | - |
| `mixed-release-gate` | 256 | 2270 | 353.7 | 0 | 0.00% | 425.81 | 3543.59 | 0.00 | - |
| `mixed-release-gate` | 512 | 2399 | 333.6 | 7 | 0.29% | 745.01 | 6886.74 | 2356.02 | internode_rpc_unavailable_3s_window:3, service_unavailable_unattributed:4 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 709 | 709 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1525 | 1525 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 873 | 873 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1446 | 1446 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1180 | 1180 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1495 | 1495 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1744 | 1744 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1482 | 1482 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 11 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 34 | 11 | 14 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 32 | measured | HeadObject | 11 | 3 | 4 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | PutObject | 48 | 32 | 0 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 94 | 74 | 4 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 64 | measured | HeadObject | 60 | 51 | 1 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | PutObject | 49 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 29 |
| hot-key-contention | 128 | measured | DeleteObject | 23 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | GetObject | 180 | 116 | 31 | 0 | 0 | namespace_lock_timeout: 33 |
| hot-key-contention | 128 | measured | HeadObject | 64 | 38 | 14 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | PutObject | 81 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 60 |
| hot-key-contention | 256 | measured | DeleteObject | 35 | 13 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 194 | 31 | 96 | 0 | 0 | namespace_lock_timeout: 67 |
| hot-key-contention | 256 | measured | HeadObject | 85 | 13 | 44 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 256 | measured | PutObject | 137 | 23 | 0 | 0 | 0 | namespace_lock_timeout: 114 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 70 | 70 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 186 | 186 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 86 | 86 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 86 | 86 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 49 | 49 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 228 | 228 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 30 | 30 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 283 | 283 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 2871 | 2871 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1718 | 1718 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3910 | 3910 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1593 | 1593 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6308 | 6308 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1278 | 1278 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8682 | 8682 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 896 | 896 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 48 | 48 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 805 | 805 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 597 | 597 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1096 | 1096 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 90 | 90 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 519 | 519 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 45 | 45 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1512 | 1512 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 124 | 124 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 589 | 589 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 42 | 35 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 3, service_unavailable_unattributed: 4 |
| mixed-release-gate | 512 | measured | GetObject | 1676 | 1676 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 110 | 110 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 571 | 571 | 0 | 0 | 0 |  |
