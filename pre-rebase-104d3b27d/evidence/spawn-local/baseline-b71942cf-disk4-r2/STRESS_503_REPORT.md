# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `spawn-local-4x4` (`http://127.0.0.1:37521, http://127.0.0.1:32875, http://127.0.0.1:45163, http://127.0.0.1:38227`)
- **Total Requests (Zero-Retry)**: `18217` | **Total 503**: `597` (`3.277%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `1307`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 83 measured attempts, 44 successful 2xx (minimum 100 attempts and one success)
- hot-key-contention c=32: 18/83 first-attempt failures (limit 25.000%), including 6 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 50/145 first-attempt failures (limit 25.000%), including 18 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 110/249 first-attempt failures (limit 25.000%), including 45 failures subject to the ordinary budget (limit 0.200%)
- readiness-recovery c=64: missing verified restart and post-readiness write evidence

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 395 | 66.16% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `readiness_pending` | 169 | 28.31% | `<10ms (immediate_reject)` | `rustfs/src/server/readiness.rs & rustfs/src/server/health.rs` | Route client load via /health/ready or /minio/health/cluster so restarting nodes are drained until FullReady |
| 3 | `storage_read_quorum` | 16 | 2.68% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/storage/sse.rs (SlowDownRead) & crates/ecstore/src/runtime/instance.rs (ListReadBudget=64, 5s walk_dir timeout)` | Isolate internode bulk ReadAll/BatchReadVersion channels and prevent ListReadBudget starvation of metadata quorum reads |
| 4 | `service_unavailable_unattributed` | 7 | 1.17% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `storage_timeout` | 7 | 1.17% | `6.5-12.5s (~10s_multipart_or_disk_cliff)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 6 | `service_unavailable_5s_timeout_cliff` | 2 | 0.34% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 7 | `storage_write_quorum` | 1 | 0.17% | `>12.5s (30s_rpc_or_stall)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 793 | 144.1 | 0 | 0.00% | 446.95 | 977.48 | 0.00 | - |
| `small-put-storm` | 128 | 920 | 157.6 | 0 | 0.00% | 638.71 | 1780.40 | 0.00 | - |
| `small-put-storm` | 256 | 1009 | 157.1 | 0 | 0.00% | 1047.82 | 3410.48 | 0.00 | - |
| `small-put-storm` | 512 | 1275 | 166.0 | 0 | 0.00% | 1452.38 | 7330.77 | 0.00 | - |
| `hot-key-contention` | 32 | 83 | 12.9 | 18 | 21.69% | 104.96 | 4674.39 | 5150.21 | namespace_lock_timeout:18 |
| `hot-key-contention` | 64 | 145 | 21.2 | 50 | 34.48% | 163.99 | 5003.77 | 5035.12 | namespace_lock_timeout:50 |
| `hot-key-contention` | 128 | 249 | 31.5 | 110 | 44.18% | 237.49 | 4755.85 | 5428.45 | namespace_lock_timeout:110 |
| `hot-key-contention` | 256 | 457 | 60.3 | 205 | 44.86% | 434.92 | 4064.05 | 5946.42 | namespace_lock_timeout:205 |
| `multipart-blitz` | 32 | 121 | 10.3 | 0 | 0.00% | 1239.33 | 7950.46 | 0.00 | - |
| `multipart-blitz` | 64 | 229 | 11.0 | 0 | 0.00% | 2744.02 | 14067.93 | 0.00 | - |
| `multipart-blitz` | 128 | 456 | 10.5 | 0 | 0.00% | 5308.16 | 27277.67 | 0.00 | - |
| `multipart-blitz` | 192 | 661 | 10.6 | 4 | 0.61% | 8082.12 | 34357.27 | 31416.77 | namespace_lock_timeout:4 |
| `read-list-saturation` | 64 | 1498 | 284.4 | 0 | 0.00% | 178.34 | 674.10 | 0.00 | - |
| `read-list-saturation` | 128 | 1799 | 322.3 | 0 | 0.00% | 267.30 | 1654.94 | 0.00 | - |
| `read-list-saturation` | 256 | 2241 | 362.5 | 0 | 0.00% | 384.66 | 4069.91 | 0.00 | - |
| `read-list-saturation` | 512 | 2681 | 386.0 | 0 | 0.00% | 736.93 | 5819.14 | 0.00 | - |
| `mixed-release-gate` | 64 | 577 | 77.2 | 0 | 0.00% | 421.33 | 3324.05 | 0.00 | - |
| `mixed-release-gate` | 128 | 737 | 91.7 | 0 | 0.00% | 492.72 | 6057.45 | 0.00 | - |
| `mixed-release-gate` | 256 | 500 | 40.7 | 4 | 0.80% | 2419.41 | 12227.43 | 6792.26 | service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:3 |
| `mixed-release-gate` | 512 | 589 | 23.4 | 37 | 6.28% | 6838.12 | 25020.73 | 7225.20 | namespace_lock_timeout:8, service_unavailable_5s_timeout_cliff:1, service_unavailable_unattributed:4, storage_read_quorum:16, storage_timeout:7, storage_write_quorum:1 |
| `readiness-recovery` | 64 | 1197 | 93.4 | 169 | 14.12% | 294.85 | 3828.61 | 3.03 | readiness_pending:169 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 324 | 324 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 469 | 469 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 464 | 464 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 456 | 456 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 538 | 538 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 471 | 471 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 758 | 758 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 517 | 517 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 4 | 3 | 0 | 0 | 0 | namespace_lock_timeout: 1 |
| hot-key-contention | 32 | measured | GetObject | 39 | 20 | 15 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 32 | measured | HeadObject | 10 | 2 | 6 | 0 | 0 | namespace_lock_timeout: 2 |
| hot-key-contention | 32 | measured | PutObject | 30 | 19 | 0 | 0 | 0 | namespace_lock_timeout: 11 |
| hot-key-contention | 64 | measured | DeleteObject | 14 | 7 | 0 | 0 | 0 | namespace_lock_timeout: 7 |
| hot-key-contention | 64 | measured | GetObject | 60 | 34 | 14 | 0 | 0 | namespace_lock_timeout: 12 |
| hot-key-contention | 64 | measured | HeadObject | 28 | 12 | 10 | 0 | 0 | namespace_lock_timeout: 6 |
| hot-key-contention | 64 | measured | PutObject | 43 | 18 | 0 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 128 | measured | DeleteObject | 18 | 8 | 0 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | GetObject | 115 | 58 | 27 | 0 | 0 | namespace_lock_timeout: 30 |
| hot-key-contention | 128 | measured | HeadObject | 49 | 22 | 12 | 0 | 0 | namespace_lock_timeout: 15 |
| hot-key-contention | 128 | measured | PutObject | 67 | 12 | 0 | 0 | 0 | namespace_lock_timeout: 55 |
| hot-key-contention | 256 | measured | DeleteObject | 28 | 6 | 0 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | GetObject | 215 | 105 | 67 | 0 | 0 | namespace_lock_timeout: 43 |
| hot-key-contention | 256 | measured | HeadObject | 94 | 38 | 31 | 0 | 0 | namespace_lock_timeout: 25 |
| hot-key-contention | 256 | measured | PutObject | 120 | 5 | 0 | 0 | 0 | namespace_lock_timeout: 115 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 16 | 16 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 57 | 57 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 6 | 6 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 24 | 24 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 110 | 110 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 82 | 82 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 221 | 221 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 115 | 115 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 11 | 0 | 53 | 0 | namespace_lock_timeout: 4 |
| multipart-blitz | 192 | measured | UploadPart | 315 | 315 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 30 | 0 | 9 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 1126 | 1126 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 372 | 372 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 1518 | 1518 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 281 | 281 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 2020 | 2020 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 221 | 221 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 2388 | 2388 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 293 | 293 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 19 | 19 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 375 | 375 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 41 | 41 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 142 | 142 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 12 | 12 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 551 | 551 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 61 | 61 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 113 | 113 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 14 | 10 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 3 |
| mixed-release-gate | 256 | measured | GetObject | 350 | 350 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 29 | 29 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 107 | 107 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 25 | 20 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1, service_unavailable_unattributed: 4 |
| mixed-release-gate | 512 | measured | GetObject | 307 | 291 | 0 | 0 | 0 | storage_read_quorum: 16 |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 205 | 189 | 0 | 0 | 0 | namespace_lock_timeout: 8, storage_timeout: 7, storage_write_quorum: 1 |
| readiness-recovery | 64 | measured | DeleteObjects | 33 | 33 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | GetObject | 557 | 557 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | ListObjectsV2 | 40 | 40 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | measured | PutObject | 268 | 268 | 0 | 0 | 0 |  |
| readiness-recovery | 64 | restart target | DeleteObjects | 6 | 0 | 0 | 1 | 0 | readiness_pending: 5 |
| readiness-recovery | 64 | restart target | GetObject | 199 | 35 | 0 | 54 | 0 | readiness_pending: 110 |
| readiness-recovery | 64 | restart target | ListObjectsV2 | 11 | 5 | 0 | 5 | 0 | readiness_pending: 1 |
| readiness-recovery | 64 | restart target | PutObject | 83 | 15 | 0 | 15 | 0 | readiness_pending: 53 |

Recovery c=64: 0 cluster-only observations, 0 successful writes in 0 post-readiness probes, verified=false.
