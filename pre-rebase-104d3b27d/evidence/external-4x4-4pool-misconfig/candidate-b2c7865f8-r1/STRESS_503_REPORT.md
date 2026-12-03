# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `56964` | **Total 503**: `270` (`0.474%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `715`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 10/989 first-attempt failures (limit 25.000%), including 10 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 14/249 first-attempt failures (limit 25.000%), including 14 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 85/328 first-attempt failures (limit 25.000%), including 64 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 228 | 84.44% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 38 | 14.07% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_timeout` | 2 | 0.74% | `450-2500ms (backoff_wait)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `internode_rpc_unavailable_3s_window` | 1 | 0.37% | `2.5-4.2s (~3s_peer_rpc_timeout)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `service_unavailable_unattributed` | 1 | 0.37% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2383 | 466.0 | 0 | 0.00% | 155.52 | 282.94 | 0.00 | - |
| `small-put-storm` | 128 | 2927 | 559.7 | 0 | 0.00% | 243.01 | 566.99 | 0.00 | - |
| `small-put-storm` | 256 | 3484 | 643.7 | 0 | 0.00% | 401.97 | 1048.52 | 0.00 | - |
| `small-put-storm` | 512 | 4385 | 784.3 | 0 | 0.00% | 298.73 | 1984.79 | 0.00 | - |
| `hot-key-contention` | 32 | 989 | 143.6 | 10 | 1.01% | 91.62 | 2156.18 | 116.59 | storage_write_quorum:10 |
| `hot-key-contention` | 64 | 249 | 36.0 | 14 | 5.62% | 305.21 | 6118.53 | 681.43 | namespace_lock_timeout:6, storage_write_quorum:8 |
| `hot-key-contention` | 128 | 328 | 38.0 | 85 | 25.91% | 354.82 | 5097.21 | 5003.13 | namespace_lock_timeout:78, storage_write_quorum:7 |
| `hot-key-contention` | 256 | 510 | 43.2 | 157 | 30.78% | 998.81 | 7796.52 | 5003.68 | namespace_lock_timeout:144, storage_write_quorum:13 |
| `multipart-blitz` | 32 | 346 | 40.9 | 0 | 0.00% | 472.82 | 3250.57 | 0.00 | - |
| `multipart-blitz` | 64 | 339 | 36.1 | 0 | 0.00% | 899.73 | 5778.93 | 0.00 | - |
| `multipart-blitz` | 128 | 517 | 46.9 | 0 | 0.00% | 1606.12 | 10354.66 | 0.00 | - |
| `multipart-blitz` | 192 | 698 | 47.5 | 0 | 0.00% | 2461.34 | 14424.77 | 0.00 | - |
| `read-list-saturation` | 64 | 5372 | 1052.0 | 0 | 0.00% | 30.52 | 314.11 | 0.00 | - |
| `read-list-saturation` | 128 | 6883 | 1337.0 | 0 | 0.00% | 43.02 | 343.53 | 0.00 | - |
| `read-list-saturation` | 256 | 8413 | 1575.0 | 0 | 0.00% | 68.16 | 914.12 | 0.00 | - |
| `read-list-saturation` | 512 | 10494 | 1900.5 | 0 | 0.00% | 96.07 | 2089.06 | 0.00 | - |
| `mixed-release-gate` | 64 | 1708 | 306.9 | 0 | 0.00% | 82.91 | 1209.49 | 0.00 | - |
| `mixed-release-gate` | 128 | 1835 | 292.3 | 1 | 0.05% | 196.16 | 1981.04 | 772.46 | storage_timeout:1 |
| `mixed-release-gate` | 256 | 2317 | 310.0 | 2 | 0.09% | 368.14 | 3322.92 | 1450.05 | service_unavailable_unattributed:1, storage_timeout:1 |
| `mixed-release-gate` | 512 | 2787 | 271.8 | 1 | 0.04% | 637.15 | 7543.81 | 2524.65 | internode_rpc_unavailable_3s_window:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 754 | 754 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1629 | 1629 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1069 | 1069 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1858 | 1858 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1550 | 1550 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1934 | 1934 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 2459 | 2459 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1926 | 1926 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 90 | 80 | 0 | 0 | 0 | storage_write_quorum: 10 |
| hot-key-contention | 32 | measured | GetObject | 357 | 160 | 197 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 150 | 63 | 87 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 392 | 392 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 34 | 26 | 0 | 0 | 0 | storage_write_quorum: 8 |
| hot-key-contention | 64 | measured | GetObject | 80 | 24 | 51 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | HeadObject | 30 | 8 | 21 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 64 | measured | PutObject | 105 | 105 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 31 | 20 | 0 | 0 | 0 | namespace_lock_timeout: 4, storage_write_quorum: 7 |
| hot-key-contention | 128 | measured | GetObject | 128 | 51 | 35 | 0 | 0 | namespace_lock_timeout: 42 |
| hot-key-contention | 128 | measured | HeadObject | 42 | 19 | 8 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | PutObject | 127 | 110 | 0 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 256 | measured | DeleteObject | 47 | 24 | 0 | 0 | 0 | namespace_lock_timeout: 10, storage_write_quorum: 13 |
| hot-key-contention | 256 | measured | GetObject | 180 | 57 | 56 | 0 | 0 | namespace_lock_timeout: 67 |
| hot-key-contention | 256 | measured | HeadObject | 59 | 18 | 19 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | PutObject | 224 | 179 | 0 | 0 | 0 | namespace_lock_timeout: 45 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 162 | 162 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 18 | 18 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 58 | 58 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 58 | 58 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 49 | 49 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 158 | 158 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 16 | 16 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 94 | 94 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 94 | 94 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 253 | 253 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 29 | 29 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 126 | 126 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 126 | 126 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 337 | 337 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 41 | 41 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3287 | 3287 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 2085 | 2085 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4500 | 4500 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 2383 | 2383 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6681 | 6681 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1732 | 1732 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9519 | 9519 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 975 | 975 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 48 | 48 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1091 | 1091 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 518 | 518 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 71 | 71 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1260 | 1260 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 422 | 421 | 0 | 0 | 0 | storage_timeout: 1 |
| mixed-release-gate | 256 | measured | DeleteObjects | 76 | 75 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 1631 | 1631 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 149 | 149 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 461 | 460 | 0 | 0 | 0 | storage_timeout: 1 |
| mixed-release-gate | 512 | measured | DeleteObjects | 60 | 59 | 0 | 0 | 0 | internode_rpc_unavailable_3s_window: 1 |
| mixed-release-gate | 512 | measured | GetObject | 2064 | 2064 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 132 | 132 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 531 | 531 | 0 | 0 | 0 |  |
