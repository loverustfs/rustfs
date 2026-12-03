# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `54688` | **Total 503**: `1246` (`2.278%`) | **Other HTTP 5xx**: `3` | **OTLP Batches**: `1792`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- HTTP 5xx responses other than 503 (3) exceeded max_http_500_count (0)
- hot-key-contention c=32: 155/609 first-attempt failures (limit 25.000%), including 74 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 302/645 first-attempt failures (limit 25.000%), including 116 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 616/845 first-attempt failures (limit 25.000%), including 265 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 176/527 first-attempt failures (limit 0.200%), including 3 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 1073 | 86.12% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 172 | 13.80% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_read_quorum` | 1 | 0.08% | `150-450ms (~250ms_large_put_gate)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 32 | 5215 | 207.8 | 0 | 0.00% | 199.93 | 347.15 | 0.00 | - |
| `small-put-storm` | 64 | 4043 | 159.5 | 0 | 0.00% | 522.52 | 845.58 | 0.00 | - |
| `small-put-storm` | 128 | 4076 | 158.6 | 0 | 0.00% | 1067.78 | 1589.77 | 0.00 | - |
| `hot-key-contention` | 32 | 609 | 20.9 | 155 | 25.45% | 30.54 | 3124.78 | 5010.74 | namespace_lock_timeout:155 |
| `hot-key-contention` | 64 | 645 | 22.4 | 302 | 46.82% | 279.07 | 4996.58 | 5011.04 | namespace_lock_timeout:302 |
| `hot-key-contention` | 128 | 845 | 30.8 | 616 | 72.90% | 202.69 | 4996.12 | 5016.16 | namespace_lock_timeout:616 |
| `multipart-blitz` | 32 | 486 | 17.0 | 0 | 0.00% | 1727.42 | 3312.29 | 0.00 | - |
| `multipart-blitz` | 64 | 561 | 15.9 | 0 | 0.00% | 3003.16 | 12243.45 | 0.00 | - |
| `multipart-blitz` | 128 | 527 | 14.0 | 173 | 32.83% | 6000.67 | 19512.58 | 5750.62 | storage_read_quorum:1, storage_write_quorum:172 |
| `read-list-saturation` | 32 | 4983 | 194.7 | 0 | 0.00% | 38.79 | 882.31 | 0.00 | - |
| `read-list-saturation` | 64 | 11678 | 460.0 | 0 | 0.00% | 83.06 | 659.14 | 0.00 | - |
| `read-list-saturation` | 128 | 12486 | 494.7 | 0 | 0.00% | 100.89 | 1083.69 | 0.00 | - |
| `mixed-release-gate` | 32 | 1891 | 73.2 | 0 | 0.00% | 375.87 | 2426.83 | 0.00 | - |
| `mixed-release-gate` | 64 | 2902 | 112.7 | 0 | 0.00% | 83.63 | 1849.04 | 0.00 | - |
| `mixed-release-gate` | 128 | 3741 | 143.1 | 0 | 0.00% | 57.18 | 4752.74 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 32 | measured | GetObject | 1539 | 1539 | 0 | 0 | 0 |  |
| small-put-storm | 32 | measured | PutObject | 3676 | 3676 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | GetObject | 1146 | 1146 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 2897 | 2897 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1343 | 1343 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 2733 | 2733 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 46 | 38 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 32 | measured | GetObject | 206 | 126 | 25 | 0 | 0 | namespace_lock_timeout: 55 |
| hot-key-contention | 32 | measured | HeadObject | 67 | 43 | 5 | 0 | 0 | namespace_lock_timeout: 19 |
| hot-key-contention | 32 | measured | PutObject | 290 | 217 | 0 | 0 | 0 | namespace_lock_timeout: 73 |
| hot-key-contention | 64 | measured | DeleteObject | 78 | 36 | 0 | 0 | 0 | namespace_lock_timeout: 42 |
| hot-key-contention | 64 | measured | GetObject | 221 | 27 | 114 | 0 | 0 | namespace_lock_timeout: 80 |
| hot-key-contention | 64 | measured | HeadObject | 112 | 14 | 62 | 0 | 0 | namespace_lock_timeout: 36 |
| hot-key-contention | 64 | measured | PutObject | 234 | 90 | 0 | 0 | 0 | namespace_lock_timeout: 144 |
| hot-key-contention | 128 | measured | DeleteObject | 81 | 14 | 0 | 0 | 0 | namespace_lock_timeout: 67 |
| hot-key-contention | 128 | measured | GetObject | 319 | 118 | 9 | 0 | 0 | namespace_lock_timeout: 192 |
| hot-key-contention | 128 | measured | HeadObject | 131 | 56 | 2 | 0 | 0 | namespace_lock_timeout: 73 |
| hot-key-contention | 128 | measured | PutObject | 314 | 30 | 0 | 0 | 0 | namespace_lock_timeout: 284 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 67 | 67 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 67 | 67 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 151 | 151 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 184 | 184 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 17 | 17 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 85 | 85 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 85 | 85 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 136 | 136 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 230 | 230 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 35 | 28 | 0 | 0 | 0 | storage_write_quorum: 7 |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 130 | 129 | 0 | 0 | 1 |  |
| multipart-blitz | 128 | measured | PutObject | 128 | 54 | 0 | 0 | 2 | storage_write_quorum: 72 |
| multipart-blitz | 128 | measured | UploadPart | 198 | 122 | 0 | 0 | 0 | storage_write_quorum: 76 |
| multipart-blitz | 128 | measured | UploadPartCopy | 36 | 18 | 0 | 0 | 0 | storage_read_quorum: 1, storage_write_quorum: 17 |
| read-list-saturation | 32 | measured | GetObject | 3182 | 3182 | 0 | 0 | 0 |  |
| read-list-saturation | 32 | measured | ListObjectsV2 | 1801 | 1801 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 7563 | 7563 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 4115 | 4115 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 7834 | 7834 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 4652 | 4652 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | DeleteObjects | 59 | 59 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | GetObject | 788 | 788 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | ListObjectsV2 | 107 | 107 | 0 | 0 | 0 |  |
| mixed-release-gate | 32 | measured | PutObject | 937 | 937 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 91 | 91 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1418 | 1418 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 141 | 141 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 1252 | 1252 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 120 | 120 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 2483 | 2483 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 152 | 152 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 986 | 986 | 0 | 0 | 0 |  |
