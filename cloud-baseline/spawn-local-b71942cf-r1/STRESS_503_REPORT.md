# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:42213, http://127.0.0.1:36415, http://127.0.0.1:45437, http://127.0.0.1:35945`)
- **Total Requests (Zero-Retry)**: `16960` | **Total 503**: `714` (`4.210%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1311`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 98 measured attempts, 55 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 22/98 first-attempt failures (limit 25.000%), including 11 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 43/153 first-attempt failures (limit 25.000%), including 10 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 109/263 first-attempt failures (limit 25.000%), including 41 failures subject to the ordinary budget (limit 0.200%)
- multipart-blitz c=128: 2/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 406 | 56.86% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 180 | 25.21% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_timeout` | 66 | 9.24% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `storage_read_quorum` | 47 | 6.58% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 5 | `service_unavailable_unattributed` | 12 | 1.68% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 2 | 0.28% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `storage_write_quorum` | 1 | 0.14% | `>12.5s (30s_rpc_or_stall)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 716 | 130.6 | 0 | 0.00% | 510.29 | 913.51 | 0.00 | - |
| `small-put-storm` | 128 | 806 | 137.9 | 0 | 0.00% | 776.71 | 1951.82 | 0.00 | - |
| `small-put-storm` | 256 | 956 | 149.1 | 0 | 0.00% | 1096.02 | 4021.29 | 0.00 | - |
| `small-put-storm` | 512 | 1103 | 152.4 | 0 | 0.00% | 2036.13 | 7130.73 | 0.00 | - |
| `hot-key-contention` | 32 | 98 | 12.4 | 22 | 22.45% | 1295.49 | 4934.32 | 5015.54 | namespace_lock_timeout:22 |
| `hot-key-contention` | 64 | 153 | 20.8 | 43 | 28.10% | 144.46 | 4702.29 | 5157.83 | namespace_lock_timeout:43 |
| `hot-key-contention` | 128 | 263 | 34.6 | 109 | 41.44% | 247.22 | 3867.65 | 5023.53 | namespace_lock_timeout:109 |
| `hot-key-contention` | 256 | 422 | 54.1 | 204 | 48.34% | 1425.71 | 5007.02 | 5996.93 | namespace_lock_timeout:204 |
| `multipart-blitz` | 32 | 116 | 10.4 | 0 | 0.00% | 1333.24 | 7926.16 | 0.00 | - |
| `multipart-blitz` | 64 | 230 | 11.2 | 0 | 0.00% | 2715.86 | 14272.25 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 2 | 0.44% | 5404.15 | 26988.53 | 14249.08 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 607 | 10.0 | 4 | 0.66% | 7258.15 | 33034.43 | 31089.72 | namespace_lock_timeout:4 |
| `read-list-saturation` | 64 | 1302 | 247.9 | 0 | 0.00% | 213.51 | 689.71 | 0.00 | - |
| `read-list-saturation` | 128 | 1597 | 287.2 | 0 | 0.00% | 290.68 | 2325.17 | 0.00 | - |
| `read-list-saturation` | 256 | 2189 | 349.9 | 0 | 0.00% | 418.20 | 3512.48 | 0.00 | - |
| `read-list-saturation` | 512 | 2393 | 332.9 | 0 | 0.00% | 823.97 | 6087.23 | 0.00 | - |
| `mixed-release-gate` | 64 | 541 | 75.9 | 0 | 0.00% | 439.20 | 3044.61 | 0.00 | - |
| `mixed-release-gate` | 128 | 519 | 50.8 | 0 | 0.00% | 958.67 | 7261.52 | 0.00 | - |
| `mixed-release-gate` | 256 | 562 | 45.7 | 1 | 0.18% | 1999.82 | 12171.71 | 7889.50 | service_unavailable_unattributed:1 |
| `mixed-release-gate` | 512 | 643 | 25.7 | 148 | 23.02% | 5515.00 | 24967.60 | 7466.71 | namespace_lock_timeout:22, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:11, storage_read_quorum:47, storage_timeout:66, storage_write_quorum:1 |
| `readiness-recovery` | 64 | 1288 | 94.9 | 181 | 14.05% | 349.00 | 4308.29 | 4.89 | readiness_pending:180, service_unavailable_5s_timeout_cliff:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 299 | 299 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 417 | 417 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 400 | 400 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 406 | 406 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 514 | 514 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 442 | 442 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 632 | 632 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 471 | 471 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 6 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 32 | measured | GetObject | 44 | 19 | 15 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 32 | measured | HeadObject | 14 | 7 | 6 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | PutObject | 34 | 26 | 0 | 0 | 0 | namespace_lock_timeout: 8 |
| hot-key-contention | 64 | measured | DeleteObject | 13 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 5 |
| hot-key-contention | 64 | measured | GetObject | 71 | 46 | 18 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | HeadObject | 28 | 17 | 8 | 0 | 0 | namespace_lock_timeout: 3 |
| hot-key-contention | 64 | measured | PutObject | 41 | 13 | 0 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 128 | measured | DeleteObject | 18 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | GetObject | 119 | 69 | 22 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 128 | measured | HeadObject | 49 | 26 | 10 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 128 | measured | PutObject | 77 | 19 | 0 | 0 | 0 | namespace_lock_timeout: 58 |
| hot-key-contention | 256 | measured | DeleteObject | 30 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 24 |
| hot-key-contention | 256 | measured | GetObject | 171 | 36 | 95 | 0 | 0 | namespace_lock_timeout: 40 |
| hot-key-contention | 256 | measured | HeadObject | 99 | 19 | 52 | 0 | 0 | namespace_lock_timeout: 28 |
| hot-key-contention | 256 | measured | PutObject | 122 | 10 | 0 | 0 | 0 | namespace_lock_timeout: 112 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 16 | 16 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 81 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 45 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 97 | 97 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 5 | 0 | 59 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 192 | measured | UploadPart | 279 | 264 | 0 | 15 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 27 | 0 | 12 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 985 | 985 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 317 | 317 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1357 | 1357 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 240 | 240 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1945 | 1945 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 244 | 244 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2113 | 2113 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 280 | 280 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 360 | 360 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 130 | 130 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 10 | 10 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 350 | 350 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 45 | 45 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 114 | 114 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 13 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 398 | 398 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 112 | 112 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 13 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 11 |
| mixed-release-gate | 512 | measured | GetObject | 359 | 286 | 0 | 0 | 0 | namespace_lock_timeout: 7, storage_read_quorum: 47, storage_timeout: 19 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 207 | 144 | 0 | 0 | 0 | namespace_lock_timeout: 15, storage_timeout: 47, storage_write_quorum: 1 |
| readiness-recovery | 64 | measured | DeleteObjects | 40 | 39 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| readiness-recovery | 64 | measured | GetObject | 576 | 576 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 44 | 44 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 306 | 306 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 10 | 0 | 0 | 2 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | GetObject | 202 | 30 | 0 | 72 | 0 | readiness_pending: 100 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 17 | 3 | 0 | 8 | 0 | readiness_pending: 6 |
| readiness-recovery | 64 | restart target | PutObject | 93 | 9 | 0 | 18 | 0 | readiness_pending: 66 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
