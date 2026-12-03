# Pre-Registered Capacity Envelope, Error Margins & Acceptance Thresholds

**Locked At (Pre-Backtest):** `2026-12-02T22:46:00+08:00`  
**Product Exact Baseline:** `b71942cf2609642d1656bd5106b28037ff25fcac`  
**Historical Reference (`#9857` Merge Commit):** `ad9b5e29e60b51632b865254d5d683ff55579ad4`  
**Companion Test Suites (Unmodified SHAs):**
- `rustfs/DST#22`: `869f60eb5bb86d3f940bf507e0aad918c5f4f8a7`
- `rustfs/Jepsen#25`: `fd06a629515466f2bbe84bc179ff21c78486ef48`
- `rustfs/auto-testing#197`: `f23b4940159c88f4f33c9a9fbb5e95658915cfa6`

---

## 1. Hardware, Topology & Capacity Definition

Capacity is jointly defined by hardware, erasure layout, object size, operation mix, sustained arrival rate, and client deadlines (`max_attempts = 1`, zero automatic client retries on the primary control):

1. **Isolated 4-Node × 4-Drive Cloud Cluster (`4×4` Distributed Erasure Set, 16 Independent Cloud Disks)**:
   - **Storage Nodes (`n1..n4`)**: 4 independent Linux `6.8.0-147-generic x86_64` VMs (`172.27.64.2..5`), each with 4 vCPUs, 7.4 GiB RAM, 40 GiB OS disk (`vda`), and **4 dedicated 40 GiB block devices (`vdb`, `vdc`, `vdd`, `vde`)** formatted with `XFS` (`noatime`) mounted at `/var/lib/rustfs/data{1..4}`.
   - **Network**: Dedicated `172.27.64.0/20` VPC (`<0.5 ms` RTT intra-VPC).
   - **Erasure Layout**: 1 pool × 1 erasure set × 16 drives (`EC:4` standard parity, read quorum = 12 shards, write quorum = 12/13 shards per set policy; distributed lock quorum = strict majority 3/4 nodes).
   - **Dedicated Load/Control Hosts**:
     - `ctrl-stress` (`172.27.64.6`): `auto-testing#197` load generator (`rustfs-stress`) and `spawn-local` gate host.
     - `ctrl-jepsen` (`172.27.64.7`): `Jepsen#25` controller.
     - `ctrl-lb` (`172.27.64.8`): Real `HAProxy` L7 Load Balancer (`retries 0`, same-backend `/health/ready` + `/minio/health/cluster` probes).
     - `ctrl-build` (`172.27.64.9`): Isolated candidate builder & `DST#22` model runner.
2. **Contracted In-Capacity Operating Envelope (`c <= 128`)**:
   - Concurrency steps `c in {16, 32, 64, 128}` across `mixed-release-gate` (4 KiB–1 MiB GET/PUT/HEAD/LIST/DELETE), `read-list-saturation` (GET/HEAD/LIST), `small-put-storm` (4 KiB PUT/GET/DELETE), `multipart-blitz` (32 MiB Large PUT + 4×8 MiB `UploadPart` / `UploadPartCopy` + `CompleteMultipartUpload`), and `readiness-recovery` (`c = 64` single-node restart).
   - Client request timeout: per `configs/stress_503_gate.toml` (`30s` default request deadline; `max_attempts = 1` first-attempt accounting).
3. **Overload Envelope (`c > 128`, e.g. `c in {192, 256, 512}`)**:
   - Above contracted capacity, bounded admission rejection (`503 SlowDown` with explicit `x-rustfs-503-subcause`) is permitted, provided HTTP `500` remains `0`, healthy requests maintain goodput and bounded P99 latency, and steady-state error rate returns to `<= 0.2%` promptly once overload subsides.

---

## 2. Pre-Registered Acceptance Thresholds & Statistical Power Rules

### A. Official `auto-testing#197` Release Gate (`configs/stress_503_gate.toml`, Unmodified)
- **Ordinary scenarios at `c <= 128`** (`mixed-release-gate`, `multipart-blitz`, `small-put-storm`, `read-list-saturation`, `readiness-recovery` steady/post-recovery):
  - First-attempt failure rate (HTTP `503` + transport errors + client timeouts + HTTP `200` embedded XML S3 transient errors): **`<= 0.20%` (`0.002`)** per safe step.
  - HTTP `500 InternalError` count: **`0`**.
  - Unattributed HTTP `503` (`missing x-rustfs-503-subcause`): **`0`**.
  - Post-admission false `readiness_pending` `503`: **`0`**.
- **Hot-Key Contention (`hot-key-contention`, `K=4` shared keys) at `c <= 128`**:
  - Release-gate ceiling: total first-attempt failure rate **`<= 25.0%` (`0.25`)**, where the extra allowance applies **exclusively** to server-attributed `namespace_lock_timeout` on hot `PutObject` / `DeleteObject`.
  - Non-`namespace_lock_timeout` failures (quorum errors, cold/read 503s, unattributed 503s, transport/timeout errors): **`<= 0.20%` (`0.002`)**.
  - **Additional Engineering Targets set for this PR**:
    1. Cold/unrelated object `GET`/`HEAD` availability under hot-key contention: **`>= 99.8%`** (`<= 0.2%` error rate), with cold-read P99 reported separately.
    2. Hot-key `c=32` & `c=128` total `503` rate must pass the `< 25%` gate across all rounds (vs Baseline `28%–49%` failure), and hot-key committed write goodput (ops/s) must be **`>= 1.00x`** Baseline (no artificial throughput collapse to hide 503s).
- **Multipart / Large Write Targets (`multipart-blitz` at `c <= 128`)**:
  - `UploadPart`, `UploadPartCopy`, `CompleteMultipartUpload`, and 32 MiB `PutObject` first-attempt failure rate **`<= 0.20%`** at `c=32, 64, 128`.
  - Whole-MPU completion rate at `c <= 128`: **`>= 99.8%`**.
  - Completed write throughput (MiB/s) at `c <= 128`: **`>= 0.95x`** Baseline.
- **Overload Comparison (`rustfs-stress compare`, `c in {192, 256, 512}`)**:
  - Pre-registered `MIN_GOODPUT_RATIO = 0.95` (candidate overload goodput must be at least 95% of baseline, targeting `>= 1.00x`).
  - Pre-registered `MAX_P99_RATIO = 1.20` (candidate successful-request P99 under overload must not exceed 1.20x baseline without corresponding higher goodput, i.e., never trade 503s into unbounded client timeouts/stalls).
  - Post-overload recovery time to steady state (`<= 0.2%` error rate after dropping back to `c <= 64`): **`<= 5.0s`**.

### B. Sample Size & Statistical Sufficiency Rule
- A `100`-attempt step is only a minimum coverage sanity check in `stress_503_gate.toml`; `0/100` has a 95% Clopper-Pearson upper bound of `~3.6%`, which is insufficient alone to certify `<= 0.2%`.
- Therefore:
  1. We run **`>= 3` alternating ABBA/ABAB rounds** of the unmodified `release-gate` profile on both `spawn-local` and the isolated `4×4` physical-disk cluster, reporting per-round and pooled `(numerator / denominator)`, round-to-round variance, and temporal clustering of any failures.
  2. In addition, we run an **extended-window statistical validation** at the capacity boundary (`c = 128`) so pooled in-capacity ordinary requests exceed **`>= 1,500` attempts** per critical scenario (`0/1500` gives 95% one-sided upper confidence bound `< 0.20%`, directly supporting the `0.2%` target statistically).

### C. Correctness, History & Restart Contracts
- **`DST#22` (Model)**: `100%` pass on workspace suite, `peer-health-progress` seed `2026` deterministic replay, and multi-seed sweep (`>= 50` seeds on `4x4` and `3x2`).
- **`Jepsen#25` (Checked Histories on `4×4` Cluster)**: `:valid? true` across `--faults none`, `--faults kill --kill-targets one`, and `--faults slow-disk`:
  - `0` lost committed versions, `0` stale post-ack reads, `0` conditional `If-Match`/`If-None-Match` violations, `0` post-recovery readiness-barrier first-read failures across all 4 nodes.
  - Indeterminate (`:info`) writes are never counted as committed successes nor assumed aborted; linearizability/register checker validates all legal histories including indeterminate writes.
- **Production Rolling Restart vs Unplanned Fault Recovery (Section 二.4)**:
  - Planned rolling restart (`n1 -> n2 -> n3 -> n4` behind HAProxy with drain + `/health/ready` + `/minio/health/cluster` + survivor `unavailableDrives == []` gate): **`0` `503` responses** on LB-routed client traffic (`0.00%`), **`0` post-admission `readiness_pending`**, and **`0` cross-node data/version mismatches** across all 4 nodes.
  - Direct-to-restarting-node pre-admission requests returning `503 readiness_pending` are recorded separately as expected startup protection.
