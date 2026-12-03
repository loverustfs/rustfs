# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `40973` | **Total 503**: `773` (`1.887%`) | **Other HTTP 5xx**: `33` | **OTLP Batches**: `756`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (33) exceeded max_http_500_count (0)
- hot-key-contention c=32: 90 measured attempts, 35 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 31/90 first-attempt failures (limit 25.000%), including 13 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 49/130 first-attempt failures (limit 25.000%), including 20 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 110/255 first-attempt failures (limit 25.000%), including 43 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=64: 10/265 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 86/326 first-attempt failures (limit 0.200%), including 15 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 407 | 52.65% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 294 | 38.03% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 72 | 9.31% | `450-2500ms (backoff_wait)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1077 | 204.1 | 0 | 0.00% | 468.62 | 727.38 | 0.00 | - |
| `small-put-storm` | 128 | 1218 | 205.9 | 0 | 0.00% | 80.09 | 1550.38 | 0.00 | - |
| `small-put-storm` | 256 | 1821 | 264.4 | 0 | 0.00% | 84.33 | 3534.00 | 0.00 | - |
| `small-put-storm` | 512 | 2043 | 257.0 | 0 | 0.00% | 833.10 | 5104.75 | 0.00 | - |
| `hot-key-contention` | 32 | 90 | 13.6 | 31 | 34.44% | 217.29 | 4046.46 | 5016.16 | namespace_lock_timeout:31 |
| `hot-key-contention` | 64 | 130 | 20.0 | 49 | 37.69% | 2461.60 | 5062.27 | 5053.50 | namespace_lock_timeout:49 |
| `hot-key-contention` | 128 | 255 | 32.7 | 110 | 43.14% | 126.38 | 5026.36 | 5105.31 | namespace_lock_timeout:110 |
| `hot-key-contention` | 256 | 498 | 73.1 | 216 | 43.37% | 100.44 | 4921.11 | 5191.62 | namespace_lock_timeout:216 |
| `multipart-blitz` | 32 | 177 | 23.2 | 0 | 0.00% | 1111.71 | 2113.33 | 0.00 | - |
| `multipart-blitz` | 64 | 265 | 25.0 | 10 | 3.77% | 1829.15 | 5519.28 | 2327.49 | storage_write_quorum:10 |
| `multipart-blitz` | 128 | 326 | 23.9 | 71 | 21.78% | 3667.40 | 8661.74 | 2332.55 | storage_write_quorum:71 |
| `multipart-blitz` | 192 | 378 | 19.2 | 148 | 39.15% | 5173.23 | 10910.01 | 2241.90 | namespace_lock_timeout:1, storage_write_quorum:147 |
| `read-list-saturation` | 64 | 3230 | 622.2 | 0 | 0.00% | 40.48 | 512.77 | 0.00 | - |
| `read-list-saturation` | 128 | 4290 | 777.5 | 0 | 0.00% | 48.74 | 1009.10 | 0.00 | - |
| `read-list-saturation` | 256 | 7326 | 1316.6 | 0 | 0.00% | 85.01 | 1048.75 | 0.00 | - |
| `read-list-saturation` | 512 | 10095 | 1729.3 | 0 | 0.00% | 134.99 | 2122.46 | 0.00 | - |
| `mixed-release-gate` | 64 | 1129 | 207.5 | 0 | 0.00% | 35.45 | 1466.72 | 0.00 | - |
| `mixed-release-gate` | 128 | 1885 | 307.4 | 0 | 0.00% | 55.81 | 2451.61 | 0.00 | - |
| `mixed-release-gate` | 256 | 3234 | 443.1 | 0 | 0.00% | 64.30 | 4763.94 | 0.00 | - |
| `mixed-release-gate` | 512 | 1506 | 183.0 | 138 | 9.16% | 1020.76 | 8181.67 | 3768.29 | storage_read_quorum:72, storage_write_quorum:66 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 453 | 453 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 624 | 624 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 686 | 686 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 532 | 532 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1260 | 1260 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 561 | 561 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1291 | 1291 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 752 | 752 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 9 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | GetObject | 32 | 6 | 16 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 14 | 3 | 8 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | PutObject | 35 | 19 | 0 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 64 | measured | DeleteObject | 13 | 9 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 64 | measured | GetObject | 56 | 0 | 42 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 64 | measured | HeadObject | 25 | 0 | 19 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | PutObject | 36 | 11 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 21 | 13 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 128 | measured | GetObject | 111 | 33 | 47 | 0 | 0 | namespace_lock_timeout: 31 |
| hot-key-contention | 128 | measured | HeadObject | 51 | 15 | 24 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 128 | measured | PutObject | 72 | 13 | 0 | 0 | 0 | namespace_lock_timeout: 59 |
| hot-key-contention | 256 | measured | DeleteObject | 33 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | GetObject | 219 | 83 | 83 | 0 | 0 | namespace_lock_timeout: 53 |
| hot-key-contention | 256 | measured | HeadObject | 118 | 45 | 47 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 256 | measured | PutObject | 128 | 16 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 62 | 62 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 55 | 45 | 0 | 0 | 0 | storage_write_quorum: 10 |
| multipart-blitz | 64 | measured | UploadPart | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 32 | 32 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 84 | 83 | 0 | 0 | 1 |  |
| multipart-blitz | 128 | measured | PutObject | 63 | 29 | 0 | 0 | 13 | storage_write_quorum: 21 |
| multipart-blitz | 128 | measured | UploadPart | 122 | 88 | 0 | 0 | 0 | storage_write_quorum: 34 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 8 | 0 | 0 | 1 | storage_write_quorum: 16 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 20 | 18 | 0 | 0 | 0 | storage_write_quorum: 2 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 17 | 0 | 0 | 8 | namespace_lock_timeout: 1, storage_write_quorum: 42 |
| multipart-blitz | 192 | measured | UploadPart | 127 | 52 | 0 | 0 | 1 | storage_write_quorum: 74 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 10 | 0 | 0 | 0 | storage_write_quorum: 29 |
| read-list-saturation | 64 | measured | GetObject | 2161 | 2161 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 1069 | 1069 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3438 | 3438 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 852 | 852 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6172 | 6172 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1154 | 1154 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9207 | 9207 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 888 | 888 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 40 | 40 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 54 | 54 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 292 | 292 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 60 | 60 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1450 | 1450 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 91 | 91 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 284 | 284 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 68 | 68 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 2718 | 2718 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 301 | 301 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 32 | 14 | 0 | 0 | 18 |  |
| mixed-release-gate | 512 | measured | GetObject | 1131 | 1061 | 0 | 0 | 8 | storage_read_quorum: 62 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 116 | 106 | 0 | 0 | 0 | storage_read_quorum: 10 |
| mixed-release-gate | 512 | measured | PutObject | 227 | 160 | 0 | 0 | 1 | storage_write_quorum: 66 |
