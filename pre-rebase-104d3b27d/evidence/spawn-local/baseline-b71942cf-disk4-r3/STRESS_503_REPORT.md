# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:41657, http://127.0.0.1:33069, http://127.0.0.1:37889, http://127.0.0.1:42099`)
- **Total Requests (Zero-Retry)**: `18683` | **Total 503**: `1265` (`6.771%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1299`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 90 measured attempts, 43 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 24/90 first-attempt failures (limit 25.000%), including 11 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 53/139 first-attempt failures (limit 25.000%), including 22 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 123/291 first-attempt failures (limit 25.000%), including 55 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence
- readiness-recovery c=64: 449/1220 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 441 | 34.86% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 298 | 23.56% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_write_quorum` | 262 | 20.71% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 4 | `storage_read_quorum` | 256 | 20.24% | `150-450ms (~250ms_large_put_gate)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `service_unavailable_unattributed` | 8 | 0.63% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 799 | 144.2 | 0 | 0.00% | 437.97 | 981.11 | 0.00 | - |
| `small-put-storm` | 128 | 894 | 154.8 | 0 | 0.00% | 647.55 | 1897.22 | 0.00 | - |
| `small-put-storm` | 256 | 1058 | 156.7 | 0 | 0.00% | 937.27 | 4268.56 | 0.00 | - |
| `small-put-storm` | 512 | 1265 | 175.6 | 0 | 0.00% | 1404.03 | 7017.10 | 0.00 | - |
| `hot-key-contention` | 32 | 90 | 11.3 | 24 | 26.67% | 568.34 | 4658.31 | 5023.11 | namespace_lock_timeout:24 |
| `hot-key-contention` | 64 | 139 | 19.7 | 53 | 38.13% | 308.44 | 5004.15 | 5016.70 | namespace_lock_timeout:53 |
| `hot-key-contention` | 128 | 291 | 40.0 | 123 | 42.27% | 212.42 | 5000.31 | 5039.58 | namespace_lock_timeout:123 |
| `hot-key-contention` | 256 | 507 | 65.5 | 238 | 46.94% | 438.71 | 4468.23 | 5873.47 | namespace_lock_timeout:238 |
| `multipart-blitz` | 32 | 119 | 11.2 | 0 | 0.00% | 1481.86 | 7227.04 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 10.9 | 0 | 0.00% | 2545.70 | 13970.99 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 11.0 | 0 | 0.00% | 6160.97 | 27396.82 | 0.00 | - |
| `multipart-blitz` | 192 | 544 | 9.9 | 3 | 0.55% | 4752.72 | 31809.72 | 33391.00 | namespace_lock_timeout:3 |
| `read-list-saturation` | 64 | 1486 | 283.3 | 0 | 0.00% | 187.84 | 658.64 | 0.00 | - |
| `read-list-saturation` | 128 | 1824 | 331.6 | 0 | 0.00% | 255.94 | 1680.10 | 0.00 | - |
| `read-list-saturation` | 256 | 2406 | 395.4 | 0 | 0.00% | 360.16 | 3603.02 | 0.00 | - |
| `read-list-saturation` | 512 | 2643 | 380.6 | 0 | 0.00% | 721.56 | 5835.51 | 0.00 | - |
| `mixed-release-gate` | 64 | 613 | 77.8 | 0 | 0.00% | 354.92 | 3131.37 | 0.00 | - |
| `mixed-release-gate` | 128 | 588 | 67.1 | 0 | 0.00% | 786.24 | 6220.45 | 0.00 | - |
| `mixed-release-gate` | 256 | 521 | 39.7 | 0 | 0.00% | 2164.68 | 13068.25 | 0.00 | - |
| `mixed-release-gate` | 512 | 583 | 22.2 | 77 | 13.21% | 9591.24 | 26068.27 | 5806.25 | storage_read_quorum:77 |
| `readiness-recovery` | 64 | 1627 | 93.9 | 747 | 45.91% | 289.78 | 6406.50 | 191.29 | readiness_pending:298, service_unavailable_unattributed:8, storage_read_quorum:179, storage_write_quorum:262 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 328 | 328 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 471 | 471 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 448 | 448 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 446 | 446 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 574 | 574 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 484 | 484 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 799 | 799 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 466 | 466 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 8 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 29 | 3 | 17 | 0 | 0 | namespace_lock_timeout: 9 |
| hot-key-contention | 32 | measured | HeadObject | 9 | 1 | 6 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | PutObject | 44 | 32 | 0 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | DeleteObject | 15 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | GetObject | 58 | 27 | 14 | 0 | 0 | namespace_lock_timeout: 17 |
| hot-key-contention | 64 | measured | HeadObject | 22 | 14 | 3 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | PutObject | 44 | 21 | 0 | 0 | 0 | namespace_lock_timeout: 23 |
| hot-key-contention | 128 | measured | DeleteObject | 19 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | GetObject | 143 | 97 | 6 | 0 | 0 | namespace_lock_timeout: 40 |
| hot-key-contention | 128 | measured | HeadObject | 52 | 35 | 2 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | PutObject | 77 | 23 | 0 | 0 | 0 | namespace_lock_timeout: 54 |
| hot-key-contention | 256 | measured | DeleteObject | 31 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | GetObject | 259 | 175 | 9 | 0 | 0 | namespace_lock_timeout: 75 |
| hot-key-contention | 256 | measured | HeadObject | 96 | 64 | 4 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 256 | measured | PutObject | 121 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 111 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 14 | 14 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 76 | 76 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 6 | 0 | 59 | 0 | namespace_lock_timeout: 3 |
| multipart-blitz | 192 | measured | UploadPart | 237 | 209 | 0 | 28 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 19 | 0 | 20 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1119 | 1119 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 367 | 367 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1532 | 1532 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 292 | 292 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2169 | 2169 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 237 | 237 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2354 | 2354 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 289 | 289 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 18 | 18 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 418 | 418 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 136 | 136 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 11 | 11 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 420 | 420 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 37 | 37 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 120 | 120 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 14 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 358 | 358 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 37 | 37 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 112 | 112 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 25 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 300 | 223 | 0 | 0 | 0 | storage_read_quorum: 77 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 206 | 206 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | DeleteObjects | 39 | 31 | 0 | 0 | 0 | service_unavailable_unattributed: 8 |
| readiness-recovery | 64 | measured | GetObject | 787 | 608 | 0 | 0 | 0 | storage_read_quorum: 179 |
| readiness-recovery | 64 | measured | ListObjectsV2 | 51 | 51 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 343 | 81 | 0 | 0 | 0 | storage_write_quorum: 262 |
| readiness-recovery | 64 | restart target | DeleteObjects | 12 | 0 | 0 | 2 | 0 | readiness_pending: 10 |
| readiness-recovery | 64 | restart target | GetObject | 271 | 42 | 0 | 43 | 0 | readiness_pending: 186 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 10 | 2 | 0 | 2 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | PutObject | 114 | 0 | 0 | 18 | 0 | readiness_pending: 96 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
