# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:46531, http://127.0.0.1:44567, http://127.0.0.1:42265, http://127.0.0.1:38499`)
- **Total Requests (Zero-Retry)**: `18968` | **Total 503**: `524` (`2.763%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1334`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- multipart-blitz c=128: 2/456 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `readiness_pending` | 323 | 61.64% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 2 | `namespace_lock_timeout` | 110 | 20.99% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 3 | `storage_read_quorum` | 74 | 14.12% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `storage_timeout` | 7 | 1.34% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 5 | `service_unavailable_unattributed` | 5 | 0.95% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 6 | `service_unavailable_5s_timeout_cliff` | 4 | 0.76% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `storage_write_quorum` | 1 | 0.19% | `>12.5s (30s_rpc_or_stall)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 765 | 141.3 | 0 | 0.00% | 446.89 | 942.26 | 0.00 | - |
| `small-put-storm` | 128 | 862 | 147.7 | 0 | 0.00% | 638.49 | 1989.94 | 0.00 | - |
| `small-put-storm` | 256 | 981 | 152.6 | 0 | 0.00% | 1055.91 | 6050.93 | 0.00 | - |
| `small-put-storm` | 512 | 1154 | 166.4 | 0 | 0.00% | 1528.71 | 6917.47 | 0.00 | - |
| `hot-key-contention` | 32 | 402 | 65.5 | 0 | 0.00% | 279.92 | 2739.15 | 0.00 | - |
| `hot-key-contention` | 64 | 499 | 73.0 | 1 | 0.20% | 277.35 | 4231.52 | 5409.21 | namespace_lock_timeout:1 |
| `hot-key-contention` | 128 | 670 | 77.7 | 11 | 1.64% | 416.04 | 5388.00 | 5824.31 | namespace_lock_timeout:11 |
| `hot-key-contention` | 256 | 636 | 71.4 | 94 | 14.78% | 694.44 | 6486.26 | 6579.09 | namespace_lock_timeout:94 |
| `multipart-blitz` | 32 | 115 | 10.4 | 0 | 0.00% | 1414.21 | 7584.76 | 0.00 | - |
| `multipart-blitz` | 64 | 233 | 11.5 | 0 | 0.00% | 2990.03 | 15031.97 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.7 | 2 | 0.44% | 5122.35 | 29892.16 | 18882.79 | namespace_lock_timeout:2 |
| `multipart-blitz` | 192 | 586 | 10.0 | 2 | 0.34% | 6285.39 | 32668.01 | 31521.40 | namespace_lock_timeout:2 |
| `read-list-saturation` | 64 | 1320 | 250.4 | 0 | 0.00% | 198.44 | 993.24 | 0.00 | - |
| `read-list-saturation` | 128 | 1714 | 302.4 | 0 | 0.00% | 272.66 | 1396.24 | 0.00 | - |
| `read-list-saturation` | 256 | 2083 | 343.4 | 0 | 0.00% | 437.62 | 3962.84 | 0.00 | - |
| `read-list-saturation` | 512 | 2554 | 341.2 | 0 | 0.00% | 759.60 | 5917.66 | 0.00 | - |
| `mixed-release-gate` | 64 | 550 | 70.1 | 0 | 0.00% | 445.40 | 3271.12 | 0.00 | - |
| `mixed-release-gate` | 128 | 583 | 60.1 | 0 | 0.00% | 814.64 | 7287.77 | 0.00 | - |
| `mixed-release-gate` | 256 | 454 | 35.5 | 4 | 0.88% | 2858.91 | 12738.06 | 6878.25 | service_unavailable_5s_timeout_cliff:2, service_unavailable_unattributed:2 |
| `mixed-release-gate` | 512 | 536 | 20.2 | 85 | 15.86% | 10258.35 | 26046.01 | 6919.06 | service_unavailable_unattributed:3, storage_read_quorum:74, storage_timeout:7, storage_write_quorum:1 |
| `readiness-recovery` | 64 | 1815 | 93.0 | 325 | 17.91% | 329.16 | 3714.70 | 5.50 | readiness_pending:323, service_unavailable_5s_timeout_cliff:2 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 326 | 326 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 439 | 439 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 442 | 442 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 420 | 420 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 524 | 524 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 457 | 457 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 681 | 681 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 473 | 473 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 31 | 31 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | GetObject | 178 | 113 | 65 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 79 | 48 | 31 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 114 | 114 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 39 | 39 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | GetObject | 261 | 135 | 126 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 108 | 45 | 63 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 91 | 90 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 128 | measured | DeleteObject | 36 | 36 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | GetObject | 367 | 176 | 191 | 0 | 0 |  |
| hot-key-contention | 128 | measured | HeadObject | 151 | 73 | 78 | 0 | 0 |  |
| hot-key-contention | 128 | measured | PutObject | 116 | 105 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 256 | measured | DeleteObject | 43 | 30 | 0 | 0 | 0 | namespace_lock_timeout: 13 |
| hot-key-contention | 256 | measured | GetObject | 317 | 163 | 154 | 0 | 0 |  |
| hot-key-contention | 256 | measured | HeadObject | 139 | 72 | 67 | 0 | 0 |  |
| hot-key-contention | 256 | measured | PutObject | 137 | 56 | 0 | 0 | 0 | namespace_lock_timeout: 81 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 20 | 20 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 15 | 15 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 54 | 54 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 42 | 42 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 23 | 23 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 113 | 113 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 44 | 0 | 0 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 90 | 90 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 7 | 0 | 59 | 0 | namespace_lock_timeout: 2 |
| multipart-blitz | 192 | measured | UploadPart | 265 | 252 | 0 | 13 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 18 | 0 | 21 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1013 | 1013 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 307 | 307 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1436 | 1436 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 278 | 278 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 1855 | 1855 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 228 | 228 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2258 | 2258 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 296 | 296 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 13 | 13 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 368 | 368 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 38 | 38 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 131 | 131 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 11 | 11 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 411 | 411 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 33 | 33 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 128 | 128 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 13 | 9 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2, service_unavailable_unattributed: 2 |
| mixed-release-gate | 256 | measured | GetObject | 308 | 308 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 26 | 26 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 107 | 107 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 22 | 0 | 0 | 0 | service_unavailable_unattributed: 3 |
| mixed-release-gate | 512 | measured | GetObject | 255 | 180 | 0 | 0 | 0 | storage_read_quorum: 74, storage_timeout: 1 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 204 | 197 | 0 | 0 | 0 | storage_timeout: 6, storage_write_quorum: 1 |
| readiness-recovery | 64 | measured | DeleteObjects | 39 | 37 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 2 |
| readiness-recovery | 64 | measured | GetObject | 829 | 829 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 62 | 62 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 431 | 431 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 21 | 0 | 0 | 8 | 0 | readiness_pending: 13 |
| readiness-recovery | 64 | restart target | GetObject | 269 | 27 | 0 | 63 | 0 | readiness_pending: 179 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 15 | 5 | 0 | 2 | 0 | readiness_pending: 8 |
| readiness-recovery | 64 | restart target | PutObject | 149 | 3 | 0 | 23 | 0 | readiness_pending: 123 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
