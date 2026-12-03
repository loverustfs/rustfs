# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `57822` | **Total 503**: `247` (`0.427%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `728`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=64: 4/392 first-attempt failures (limit 25.000%), including 4 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 115/461 first-attempt failures (limit 25.000%), including 59 failures subject to the ordinary budget (limit 0.200%)
- mixed-release-gate c=128: 4/1623 first-attempt failures (limit 0.200%), including 0 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 220 | 89.07% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 21 | 8.50% | `450-2500ms (backoff_wait)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `service_unavailable_unattributed` | 4 | 1.62% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 4 | `service_unavailable_5s_timeout_cliff` | 1 | 0.40% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |
| 5 | `storage_timeout` | 1 | 0.40% | `450-2500ms (backoff_wait)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2450 | 478.4 | 0 | 0.00% | 148.31 | 267.83 | 0.00 | - |
| `small-put-storm` | 128 | 2800 | 537.1 | 0 | 0.00% | 232.35 | 572.13 | 0.00 | - |
| `small-put-storm` | 256 | 3395 | 628.1 | 0 | 0.00% | 369.15 | 1017.29 | 0.00 | - |
| `small-put-storm` | 512 | 4319 | 745.0 | 0 | 0.00% | 308.55 | 1962.45 | 0.00 | - |
| `hot-key-contention` | 32 | 1002 | 180.2 | 2 | 0.20% | 105.84 | 1130.05 | 322.70 | storage_write_quorum:2 |
| `hot-key-contention` | 64 | 392 | 55.5 | 4 | 1.02% | 335.43 | 5558.36 | 251.55 | storage_write_quorum:4 |
| `hot-key-contention` | 128 | 461 | 40.1 | 115 | 24.95% | 360.75 | 6634.99 | 5003.47 | namespace_lock_timeout:109, storage_write_quorum:6 |
| `hot-key-contention` | 256 | 581 | 57.8 | 120 | 20.65% | 1123.66 | 6627.82 | 5003.85 | namespace_lock_timeout:111, storage_write_quorum:9 |
| `multipart-blitz` | 32 | 327 | 45.4 | 0 | 0.00% | 458.40 | 2936.39 | 0.00 | - |
| `multipart-blitz` | 64 | 457 | 48.9 | 0 | 0.00% | 861.70 | 5557.91 | 0.00 | - |
| `multipart-blitz` | 128 | 557 | 48.9 | 0 | 0.00% | 1575.07 | 10641.98 | 0.00 | - |
| `multipart-blitz` | 192 | 688 | 47.9 | 0 | 0.00% | 2475.96 | 14203.31 | 0.00 | - |
| `read-list-saturation` | 64 | 5996 | 1183.9 | 0 | 0.00% | 28.59 | 317.87 | 0.00 | - |
| `read-list-saturation` | 128 | 6860 | 1324.6 | 0 | 0.00% | 39.04 | 493.33 | 0.00 | - |
| `read-list-saturation` | 256 | 8494 | 1583.2 | 0 | 0.00% | 65.09 | 1182.77 | 0.00 | - |
| `read-list-saturation` | 512 | 10735 | 1902.1 | 0 | 0.00% | 108.66 | 2284.95 | 0.00 | - |
| `mixed-release-gate` | 64 | 1646 | 260.6 | 0 | 0.00% | 92.80 | 1207.12 | 0.00 | - |
| `mixed-release-gate` | 128 | 1623 | 247.9 | 4 | 0.25% | 200.22 | 2121.35 | 1973.37 | service_unavailable_unattributed:4 |
| `mixed-release-gate` | 256 | 2372 | 293.8 | 0 | 0.00% | 236.23 | 4721.76 | 0.00 | - |
| `mixed-release-gate` | 512 | 2667 | 236.9 | 2 | 0.07% | 616.84 | 7010.06 | 4902.49 | service_unavailable_5s_timeout_cliff:1, storage_timeout:1 |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 759 | 759 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1691 | 1691 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1032 | 1032 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1768 | 1768 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1543 | 1543 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1852 | 1852 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 2390 | 2390 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1929 | 1929 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 104 | 102 | 0 | 0 | 0 | storage_write_quorum: 2 |
| hot-key-contention | 32 | measured | GetObject | 323 | 86 | 237 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 145 | 30 | 115 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 430 | 430 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 49 | 45 | 0 | 0 | 0 | storage_write_quorum: 4 |
| hot-key-contention | 64 | measured | GetObject | 161 | 52 | 109 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 50 | 14 | 36 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 132 | 132 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 42 | 30 | 0 | 0 | 0 | namespace_lock_timeout: 6, storage_write_quorum: 6 |
| hot-key-contention | 128 | measured | GetObject | 167 | 96 | 32 | 0 | 0 | namespace_lock_timeout: 39 |
| hot-key-contention | 128 | measured | HeadObject | 63 | 34 | 15 | 0 | 0 | namespace_lock_timeout: 14 |
| hot-key-contention | 128 | measured | PutObject | 189 | 139 | 0 | 0 | 0 | namespace_lock_timeout: 50 |
| hot-key-contention | 256 | measured | DeleteObject | 56 | 35 | 0 | 0 | 0 | namespace_lock_timeout: 12, storage_write_quorum: 9 |
| hot-key-contention | 256 | measured | GetObject | 210 | 97 | 67 | 0 | 0 | namespace_lock_timeout: 46 |
| hot-key-contention | 256 | measured | HeadObject | 66 | 29 | 21 | 0 | 0 | namespace_lock_timeout: 16 |
| hot-key-contention | 256 | measured | PutObject | 249 | 212 | 0 | 0 | 0 | namespace_lock_timeout: 37 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 56 | 56 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 56 | 56 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 154 | 154 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 14 | 14 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 81 | 81 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 81 | 81 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 52 | 52 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 218 | 218 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 25 | 25 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 102 | 102 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 102 | 102 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 270 | 270 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 36 | 36 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 124 | 124 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 333 | 333 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 39 | 39 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3748 | 3748 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 2248 | 2248 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 4489 | 4489 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 2371 | 2371 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6669 | 6669 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1825 | 1825 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 9836 | 9836 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 899 | 899 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 49 | 49 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1016 | 1016 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 51 | 51 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 530 | 530 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 62 | 58 | 0 | 0 | 0 | service_unavailable_unattributed: 4 |
| mixed-release-gate | 128 | measured | GetObject | 1119 | 1119 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 85 | 85 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 357 | 357 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 55 | 55 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | GetObject | 1752 | 1752 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 147 | 147 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 418 | 418 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | DeleteObjects | 58 | 57 | 0 | 0 | 0 | service_unavailable_5s_timeout_cliff: 1 |
| mixed-release-gate | 512 | measured | GetObject | 2003 | 2003 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 136 | 136 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 470 | 469 | 0 | 0 | 0 | storage_timeout: 1 |
