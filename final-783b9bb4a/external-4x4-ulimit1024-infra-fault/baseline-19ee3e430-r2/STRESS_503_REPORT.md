# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `39003` | **Total 503**: `881` (`2.259%`) | **Other HTTP 5xx**: `35` | **OTLP Batches**: `724`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (35) exceeded max_http_500_count (0)
- hot-key-contention c=32: 28/120 first-attempt failures (limit 25.000%), including 14 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 56/150 first-attempt failures (limit 25.000%), including 23 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 105/308 first-attempt failures (limit 25.000%), including 39 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=64: 7/269 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 89/305 first-attempt failures (limit 0.200%), including 12 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 425 | 48.24% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 301 | 34.17% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 154 | 17.48% | `450-2500ms (backoff_wait)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_5s_timeout_cliff` | 1 | 0.11% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1244 | 237.2 | 0 | 0.00% | 402.10 | 564.14 | 0.00 | - |
| `small-put-storm` | 128 | 1350 | 224.5 | 0 | 0.00% | 67.17 | 1282.00 | 0.00 | - |
| `small-put-storm` | 256 | 1948 | 296.6 | 0 | 0.00% | 54.83 | 2659.43 | 0.00 | - |
| `small-put-storm` | 512 | 2088 | 283.2 | 0 | 0.00% | 674.46 | 5479.95 | 0.00 | - |
| `hot-key-contention` | 32 | 120 | 17.7 | 28 | 23.33% | 61.45 | 4914.01 | 5010.18 | namespace_lock_timeout:28 |
| `hot-key-contention` | 64 | 150 | 21.8 | 56 | 37.33% | 62.69 | 4983.55 | 5013.68 | namespace_lock_timeout:56 |
| `hot-key-contention` | 128 | 308 | 45.9 | 105 | 34.09% | 73.69 | 4033.10 | 5126.29 | namespace_lock_timeout:105 |
| `hot-key-contention` | 256 | 610 | 84.7 | 236 | 38.69% | 113.71 | 4869.28 | 5143.71 | namespace_lock_timeout:236 |
| `multipart-blitz` | 32 | 177 | 22.9 | 0 | 0.00% | 1144.30 | 2054.11 | 0.00 | - |
| `multipart-blitz` | 64 | 269 | 26.0 | 7 | 2.60% | 1814.38 | 5717.77 | 3705.40 | storage_write_quorum:7 |
| `multipart-blitz` | 128 | 305 | 21.3 | 77 | 25.25% | 3708.67 | 8546.61 | 2594.29 | storage_write_quorum:77 |
| `multipart-blitz` | 192 | 378 | 29.2 | 152 | 40.21% | 5254.80 | 9817.21 | 2584.54 | storage_write_quorum:152 |
| `read-list-saturation` | 64 | 2711 | 521.9 | 0 | 0.00% | 48.88 | 806.82 | 0.00 | - |
| `read-list-saturation` | 128 | 4648 | 855.7 | 0 | 0.00% | 60.93 | 688.00 | 0.00 | - |
| `read-list-saturation` | 256 | 6773 | 1191.0 | 0 | 0.00% | 78.16 | 1600.07 | 0.00 | - |
| `read-list-saturation` | 512 | 8449 | 1390.5 | 0 | 0.00% | 177.46 | 2457.03 | 0.00 | - |
| `mixed-release-gate` | 64 | 1164 | 214.4 | 0 | 0.00% | 44.65 | 1392.72 | 0.00 | - |
| `mixed-release-gate` | 128 | 1852 | 313.2 | 0 | 0.00% | 50.79 | 2549.22 | 0.00 | - |
| `mixed-release-gate` | 256 | 3183 | 441.7 | 2 | 0.06% | 79.19 | 5109.85 | 205.90 | storage_read_quorum:2 |
| `mixed-release-gate` | 512 | 1276 | 166.0 | 218 | 17.08% | 1245.62 | 7602.00 | 3066.98 | service_unavailable_5s_timeout_cliff:1, storage_read_quorum:152, storage_write_quorum:65 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 486 | 486 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 758 | 758 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 713 | 713 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 637 | 637 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1289 | 1289 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 659 | 659 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1350 | 1350 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 738 | 738 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 8 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 40 | 15 | 14 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 32 | measured | HeadObject | 9 | 2 | 4 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 63 | 51 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 63 | 32 | 15 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 64 | measured | HeadObject | 27 | 14 | 6 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | PutObject | 46 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 128 | measured | DeleteObject | 17 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | GetObject | 157 | 90 | 44 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 128 | measured | HeadObject | 65 | 35 | 14 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 128 | measured | PutObject | 69 | 13 | 0 | 0 | 0 | namespace_lock_timeout: 56 |
| hot-key-contention | 256 | measured | DeleteObject | 36 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 27 |
| hot-key-contention | 256 | measured | GetObject | 305 | 147 | 93 | 0 | 0 | namespace_lock_timeout: 65 |
| hot-key-contention | 256 | measured | HeadObject | 139 | 62 | 45 | 0 | 0 | namespace_lock_timeout: 32 |
| hot-key-contention | 256 | measured | PutObject | 130 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 62 | 62 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 43 | 43 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 44 | 43 | 0 | 0 | 0 | storage_write_quorum: 1 |
| multipart-blitz | 64 | measured | PutObject | 53 | 47 | 0 | 0 | 0 | storage_write_quorum: 6 |
| multipart-blitz | 64 | measured | UploadPart | 116 | 116 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 66 | 34 | 0 | 0 | 9 | storage_write_quorum: 23 |
| multipart-blitz | 128 | measured | UploadPart | 107 | 69 | 0 | 0 | 1 | storage_write_quorum: 37 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 6 | 0 | 0 | 2 | storage_write_quorum: 17 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 18 | 16 | 0 | 0 | 0 | storage_write_quorum: 2 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 75 | 14 | 0 | 0 | 5 | storage_write_quorum: 56 |
| multipart-blitz | 192 | measured | UploadPart | 122 | 46 | 0 | 0 | 8 | storage_write_quorum: 68 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 9 | 0 | 0 | 4 | storage_write_quorum: 26 |
| read-list-saturation | 64 | measured | GetObject | 1899 | 1899 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 812 | 812 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3522 | 3522 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1126 | 1126 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 5909 | 5909 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 864 | 864 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 7679 | 7679 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 770 | 770 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 44 | 44 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 761 | 761 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 307 | 307 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 56 | 56 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1448 | 1448 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 266 | 266 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 65 | 58 | 0 | 0 | 7 |  |
| mixed-release-gate | 256 | measured | GetObject | 2717 | 2715 | 0 | 0 | 0 | storage_read_quorum: 2 |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 254 | 254 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 33 | 17 | 0 | 0 | 15 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 512 | measured | GetObject | 892 | 744 | 0 | 0 | 10 | storage_read_quorum: 138 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 122 | 108 | 0 | 0 | 0 | storage_read_quorum: 14 |
| mixed-release-gate | 512 | measured | PutObject | 229 | 163 | 0 | 0 | 1 | storage_write_quorum: 65 |
