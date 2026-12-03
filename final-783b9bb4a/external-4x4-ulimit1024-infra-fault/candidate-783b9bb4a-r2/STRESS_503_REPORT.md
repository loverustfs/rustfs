# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `42796` | **Total 503**: `477` (`1.115%`) | **Other HTTP 5xx**: `32` | **OTLP Batches**: `780`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (32) exceeded max_http_500_count (0)
- multipart-blitz c=128: 84/305 first-attempt failures (limit 0.200%), including 2 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `storage_write_quorum` | 296 | 62.05% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 2 | `storage_read_quorum` | 91 | 19.08% | `450-2500ms (backoff_wait)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 3 | `namespace_lock_timeout` | 90 | 18.87% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 1229 | 235.9 | 0 | 0.00% | 409.90 | 557.83 | 0.00 | - |
| `small-put-storm` | 128 | 1328 | 226.7 | 0 | 0.00% | 76.47 | 1333.09 | 0.00 | - |
| `small-put-storm` | 256 | 1955 | 295.8 | 0 | 0.00% | 59.68 | 2698.26 | 0.00 | - |
| `small-put-storm` | 512 | 2114 | 289.8 | 0 | 0.00% | 824.42 | 5283.48 | 0.00 | - |
| `hot-key-contention` | 32 | 527 | 90.8 | 0 | 0.00% | 234.59 | 1918.42 | 0.00 | - |
| `hot-key-contention` | 64 | 767 | 107.7 | 0 | 0.00% | 142.89 | 3330.43 | 0.00 | - |
| `hot-key-contention` | 128 | 919 | 108.3 | 11 | 1.20% | 537.69 | 5054.99 | 5038.52 | namespace_lock_timeout:11 |
| `hot-key-contention` | 256 | 1171 | 115.7 | 75 | 6.40% | 1243.27 | 5298.48 | 5242.68 | namespace_lock_timeout:75 |
| `multipart-blitz` | 32 | 176 | 23.0 | 0 | 0.00% | 1175.54 | 2152.57 | 0.00 | - |
| `multipart-blitz` | 64 | 264 | 24.9 | 0 | 0.00% | 1811.07 | 6242.32 | 0.00 | - |
| `multipart-blitz` | 128 | 305 | 19.8 | 82 | 26.89% | 3650.26 | 9456.98 | 2163.59 | storage_write_quorum:82 |
| `multipart-blitz` | 192 | 388 | 17.6 | 139 | 35.82% | 5204.77 | 12991.50 | 2891.38 | namespace_lock_timeout:4, storage_write_quorum:135 |
| `read-list-saturation` | 64 | 2422 | 466.1 | 0 | 0.00% | 38.22 | 779.00 | 0.00 | - |
| `read-list-saturation` | 128 | 4818 | 907.5 | 0 | 0.00% | 66.70 | 587.63 | 0.00 | - |
| `read-list-saturation` | 256 | 7072 | 1258.7 | 0 | 0.00% | 84.74 | 1122.26 | 0.00 | - |
| `read-list-saturation` | 512 | 9418 | 1605.4 | 0 | 0.00% | 153.08 | 2312.32 | 0.00 | - |
| `mixed-release-gate` | 64 | 1150 | 213.5 | 0 | 0.00% | 43.44 | 1361.17 | 0.00 | - |
| `mixed-release-gate` | 128 | 1813 | 297.6 | 0 | 0.00% | 50.47 | 2986.65 | 0.00 | - |
| `mixed-release-gate` | 256 | 3112 | 426.9 | 0 | 0.00% | 80.12 | 5870.23 | 0.00 | - |
| `mixed-release-gate` | 512 | 1848 | 222.9 | 170 | 9.20% | 733.92 | 8166.50 | 3225.43 | storage_read_quorum:91, storage_write_quorum:79 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 486 | 486 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 743 | 743 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 713 | 713 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 615 | 615 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1298 | 1298 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 657 | 657 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 1334 | 1334 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 780 | 780 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 51 | 51 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 217 | 72 | 145 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 103 | 46 | 57 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 156 | 156 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 58 | 58 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 380 | 172 | 208 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 203 | 102 | 101 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 126 | 126 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 59 | 55 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 128 | measured | GetObject | 476 | 199 | 277 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 229 | 97 | 132 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 155 | 148 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 256 | measured | DeleteObject | 77 | 54 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 256 | measured | GetObject | 570 | 191 | 379 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 330 | 135 | 195 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 194 | 142 | 0 | 0 | 0 | namespace_lock_timeout: 52 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 61 | 61 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 63 | 63 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 28 | 28 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 83 | 83 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 55 | 26 | 0 | 0 | 2 | storage_write_quorum: 27 |
| multipart-blitz | 128 | measured | UploadPart | 114 | 74 | 0 | 0 | 0 | storage_write_quorum: 40 |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 10 | 0 | 0 | 0 | storage_write_quorum: 15 |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 24 | 22 | 0 | 0 | 0 | storage_write_quorum: 2 |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 14 | 0 | 0 | 5 | namespace_lock_timeout: 4, storage_write_quorum: 45 |
| multipart-blitz | 192 | measured | UploadPart | 133 | 61 | 0 | 0 | 10 | storage_write_quorum: 62 |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 11 | 0 | 0 | 2 | storage_write_quorum: 26 |
| read-list-saturation | 64 | measured | GetObject | 1812 | 1812 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 610 | 610 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3689 | 3689 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1129 | 1129 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6058 | 6058 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1014 | 1014 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8579 | 8579 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 839 | 839 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 43 | 43 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 743 | 743 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 57 | 57 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 307 | 307 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1439 | 1439 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 82 | 82 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 242 | 242 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 39 | 35 | 0 | 0 | 4 |  |
| mixed-release-gate | 256 | measured | GetObject | 2675 | 2675 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 251 | 251 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 34 | 22 | 0 | 0 | 12 |  |
| mixed-release-gate | 512 | measured | GetObject | 1446 | 1359 | 0 | 0 | 11 | storage_read_quorum: 76 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 127 | 112 | 0 | 0 | 0 | storage_read_quorum: 15 |
| mixed-release-gate | 512 | measured | PutObject | 241 | 160 | 0 | 0 | 2 | storage_write_quorum: 79 |
