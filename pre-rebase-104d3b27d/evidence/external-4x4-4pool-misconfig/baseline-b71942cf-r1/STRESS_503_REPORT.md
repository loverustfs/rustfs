# RustFS High-Concurrency Stress & 503 Attribution Report

- **Profile**: `release-gate`
- **Gate Verdict**: **FAIL**
- **Cluster Mode**: `external` (`http://172.27.64.2:9000, http://172.27.64.3:9000, http://172.27.64.4:9000, http://172.27.64.5:9000`)
- **Total Requests (Zero-Retry)**: `53884` | **Total 503**: `188` (`0.349%`) | **Other HTTP 5xx**: `0` | **OTLP Batches**: `700`

First-attempt rate budgets apply through c=128. Higher steps characterize overload. The minimum sample, successful response, non-503 HTTP 5xx and recovery checks span all steps.

## Gate Violations

- hot-key-contention c=32: 4/963 first-attempt failures (limit 25.000%), including 4 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=64: 4/289 first-attempt failures (limit 25.000%), including 4 failures subject to the ordinary budget (limit 0.200%)
- hot-key-contention c=128: 49/281 first-attempt failures (limit 25.000%), including 44 failures subject to the ordinary budget (limit 0.200%)

## Ranked HTTP 503 Root Causes

| Rank | Canonical Cause | Count | Share | Dominant Latency Cliff | Code Path | Recommended Fix |
|---:|---|---:|---:|---|---|---|
| 1 | `namespace_lock_timeout` | 155 | 82.45% | `4.2-6.5s (~5s_lock_drive_permit_cliff)` | `crates/lock/src/distributed_lock.rs & crates/lock/src/fast_lock/state.rs (RUSTFS_OBJECT_LOCK_ACQUIRE_TIMEOUT=5s)` | Enable internode channel isolation so bulk I/O cannot stall Lock/UnLock RPCs; mitigate writer-preference reader starvation on hot keys |
| 2 | `storage_write_quorum` | 30 | 15.96% | `150-450ms (~250ms_large_put_gate)` | `crates/protos/src/lib.rs (INTERNODE_CONTROL_RPC_CONCURRENCY_LIMIT=64, 2MiB H2 window) & crates/ecstore/src/disk/error_reduce.rs` | Enable RUSTFS_INTERNODE_CHANNEL_ISOLATION=true by default and enlarge internode HTTP/2 stream/connection windows (4MiB/16MiB) |
| 3 | `storage_timeout` | 2 | 1.06% | `450-2500ms (backoff_wait)` | `crates/config/src/constants/drive.rs (RUSTFS_DRIVE_METADATA_TIMEOUT_SECS=5s) & ecstore remote_disk` | Isolate internode bulk RPCs from metadata RPCs and tune RUSTFS_DRIVE_TIMEOUT_PROFILE=high_latency on shared/rotational media |
| 4 | `service_unavailable_unattributed` | 1 | 0.53% | `450-2500ms (backoff_wait)` | `rustfs/src/error.rs & rustfs/src/server/gateway_handlers/error.rs` | Inspect x-rustfs-503-subcause header, OTLP metric deltas, and /rustfs/admin/v3/top/locks snapshot in artifacts |

## Scenario Concurrency Ramp Breakdown

| Scenario | Concurrency | Requests | QPS | 503 Count | 503 Rate | OK P50 (ms) | OK P99 (ms) | 503 P50 (ms) | Top Causes |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `small-put-storm` | 64 | 2455 | 478.3 | 0 | 0.00% | 146.69 | 271.69 | 0.00 | - |
| `small-put-storm` | 128 | 2846 | 547.6 | 0 | 0.00% | 245.59 | 573.70 | 0.00 | - |
| `small-put-storm` | 256 | 3446 | 636.5 | 0 | 0.00% | 371.01 | 994.98 | 0.00 | - |
| `small-put-storm` | 512 | 4297 | 748.9 | 0 | 0.00% | 327.23 | 2350.13 | 0.00 | - |
| `hot-key-contention` | 32 | 963 | 181.8 | 4 | 0.42% | 73.12 | 1484.96 | 71.84 | storage_write_quorum:4 |
| `hot-key-contention` | 64 | 289 | 48.2 | 4 | 1.38% | 830.77 | 4520.51 | 187.93 | storage_write_quorum:4 |
| `hot-key-contention` | 128 | 281 | 33.8 | 49 | 17.44% | 1129.83 | 5426.19 | 5003.05 | namespace_lock_timeout:41, storage_write_quorum:8 |
| `hot-key-contention` | 256 | 473 | 41.2 | 128 | 27.06% | 1827.06 | 8674.52 | 5003.74 | namespace_lock_timeout:114, storage_write_quorum:14 |
| `multipart-blitz` | 32 | 280 | 35.3 | 0 | 0.00% | 484.52 | 4441.06 | 0.00 | - |
| `multipart-blitz` | 64 | 341 | 41.9 | 0 | 0.00% | 811.08 | 6984.63 | 0.00 | - |
| `multipart-blitz` | 128 | 512 | 45.5 | 0 | 0.00% | 1627.77 | 10824.69 | 0.00 | - |
| `multipart-blitz` | 192 | 693 | 46.2 | 0 | 0.00% | 2492.99 | 13986.46 | 0.00 | - |
| `read-list-saturation` | 64 | 5461 | 1078.9 | 0 | 0.00% | 30.05 | 419.10 | 0.00 | - |
| `read-list-saturation` | 128 | 5474 | 1048.7 | 0 | 0.00% | 43.19 | 1264.68 | 0.00 | - |
| `read-list-saturation` | 256 | 8350 | 1564.8 | 0 | 0.00% | 67.43 | 962.72 | 0.00 | - |
| `read-list-saturation` | 512 | 9187 | 1666.1 | 0 | 0.00% | 140.29 | 2581.97 | 0.00 | - |
| `mixed-release-gate` | 64 | 1589 | 283.4 | 0 | 0.00% | 88.53 | 1121.03 | 0.00 | - |
| `mixed-release-gate` | 128 | 1910 | 262.3 | 0 | 0.00% | 165.36 | 2833.66 | 0.00 | - |
| `mixed-release-gate` | 256 | 2304 | 278.5 | 3 | 0.13% | 351.22 | 3783.56 | 688.30 | service_unavailable_unattributed:1, storage_timeout:2 |
| `mixed-release-gate` | 512 | 2733 | 295.0 | 0 | 0.00% | 649.24 | 6715.75 | 0.00 | - |

## First attempts by operation

| Scenario | c | Target | Operation | Attempts | 2xx | Expected 404 | Transport | Other failures | 503s by cause |
|---|---:|---|---|---:|---:|---:|---:|---:|---|
| small-put-storm | 64 | measured | GetObject | 754 | 754 | 0 | 0 | 0 |  |
| small-put-storm | 64 | measured | PutObject | 1701 | 1701 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | GetObject | 1024 | 1024 | 0 | 0 | 0 |  |
| small-put-storm | 128 | measured | PutObject | 1822 | 1822 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | GetObject | 1572 | 1572 | 0 | 0 | 0 |  |
| small-put-storm | 256 | measured | PutObject | 1874 | 1874 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | GetObject | 2384 | 2384 | 0 | 0 | 0 |  |
| small-put-storm | 512 | measured | PutObject | 1913 | 1913 | 0 | 0 | 0 |  |
| hot-key-contention | 32 | measured | DeleteObject | 92 | 88 | 0 | 0 | 0 | storage_write_quorum: 4 |
| hot-key-contention | 32 | measured | GetObject | 350 | 164 | 186 | 0 | 0 |  |
| hot-key-contention | 32 | measured | HeadObject | 166 | 89 | 77 | 0 | 0 |  |
| hot-key-contention | 32 | measured | PutObject | 355 | 355 | 0 | 0 | 0 |  |
| hot-key-contention | 64 | measured | DeleteObject | 30 | 26 | 0 | 0 | 0 | storage_write_quorum: 4 |
| hot-key-contention | 64 | measured | GetObject | 90 | 36 | 54 | 0 | 0 |  |
| hot-key-contention | 64 | measured | HeadObject | 35 | 15 | 20 | 0 | 0 |  |
| hot-key-contention | 64 | measured | PutObject | 134 | 134 | 0 | 0 | 0 |  |
| hot-key-contention | 128 | measured | DeleteObject | 34 | 25 | 0 | 0 | 0 | namespace_lock_timeout: 1, storage_write_quorum: 8 |
| hot-key-contention | 128 | measured | GetObject | 94 | 27 | 41 | 0 | 0 | namespace_lock_timeout: 26 |
| hot-key-contention | 128 | measured | HeadObject | 33 | 9 | 14 | 0 | 0 | namespace_lock_timeout: 10 |
| hot-key-contention | 128 | measured | PutObject | 120 | 116 | 0 | 0 | 0 | namespace_lock_timeout: 4 |
| hot-key-contention | 256 | measured | DeleteObject | 40 | 14 | 0 | 0 | 0 | namespace_lock_timeout: 12, storage_write_quorum: 14 |
| hot-key-contention | 256 | measured | GetObject | 172 | 75 | 23 | 0 | 0 | namespace_lock_timeout: 74 |
| hot-key-contention | 256 | measured | HeadObject | 54 | 22 | 10 | 0 | 0 | namespace_lock_timeout: 22 |
| hot-key-contention | 256 | measured | PutObject | 207 | 201 | 0 | 0 | 0 | namespace_lock_timeout: 6 |
| multipart-blitz | 32 | measured | CompleteMultipartUpload | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | CreateMultipartUpload | 46 | 46 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | PutObject | 50 | 50 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPart | 125 | 125 | 0 | 0 | 0 |  |
| multipart-blitz | 32 | measured | UploadPartCopy | 13 | 13 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CompleteMultipartUpload | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | CreateMultipartUpload | 60 | 60 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | PutObject | 41 | 41 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPart | 159 | 159 | 0 | 0 | 0 |  |
| multipart-blitz | 64 | measured | UploadPartCopy | 21 | 21 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CompleteMultipartUpload | 93 | 93 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | CreateMultipartUpload | 93 | 93 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | PutObject | 47 | 47 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPart | 248 | 248 | 0 | 0 | 0 |  |
| multipart-blitz | 128 | measured | UploadPartCopy | 31 | 31 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CompleteMultipartUpload | 125 | 125 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | CreateMultipartUpload | 125 | 125 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | PutObject | 68 | 68 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPart | 335 | 335 | 0 | 0 | 0 |  |
| multipart-blitz | 192 | measured | UploadPartCopy | 40 | 40 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | GetObject | 3398 | 3398 | 0 | 0 | 0 |  |
| read-list-saturation | 64 | measured | ListObjectsV2 | 2063 | 2063 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | GetObject | 3954 | 3954 | 0 | 0 | 0 |  |
| read-list-saturation | 128 | measured | ListObjectsV2 | 1520 | 1520 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | GetObject | 6668 | 6668 | 0 | 0 | 0 |  |
| read-list-saturation | 256 | measured | ListObjectsV2 | 1682 | 1682 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | GetObject | 8409 | 8409 | 0 | 0 | 0 |  |
| read-list-saturation | 512 | measured | ListObjectsV2 | 778 | 778 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | DeleteObjects | 50 | 50 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | GetObject | 1000 | 1000 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | ListObjectsV2 | 52 | 52 | 0 | 0 | 0 |  |
| mixed-release-gate | 64 | measured | PutObject | 487 | 487 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | DeleteObjects | 70 | 70 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | GetObject | 1329 | 1329 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | ListObjectsV2 | 86 | 86 | 0 | 0 | 0 |  |
| mixed-release-gate | 128 | measured | PutObject | 425 | 425 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | DeleteObjects | 62 | 61 | 0 | 0 | 0 | service_unavailable_unattributed: 1 |
| mixed-release-gate | 256 | measured | GetObject | 1628 | 1628 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | ListObjectsV2 | 146 | 146 | 0 | 0 | 0 |  |
| mixed-release-gate | 256 | measured | PutObject | 468 | 466 | 0 | 0 | 0 | storage_timeout: 2 |
| mixed-release-gate | 512 | measured | DeleteObjects | 60 | 60 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | GetObject | 2032 | 2032 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | ListObjectsV2 | 134 | 134 | 0 | 0 | 0 |  |
| mixed-release-gate | 512 | measured | PutObject | 507 | 507 | 0 | 0 | 0 |  |
