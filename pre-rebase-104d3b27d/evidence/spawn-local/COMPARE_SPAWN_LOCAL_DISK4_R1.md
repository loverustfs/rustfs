# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `592` / `18543` (`3.193%`) | Gate: `FAIL`
- **Candidate Total 503**: `447` / `19957` (`2.240%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 147.6 | 144.0 | 147.8 | 144.0 | 0 (0.00%) | 0 (0.00%) | 856.53 | 844.56 |
| `small-put-storm` | 128 | 155.8 | 159.1 | 155.8 | 159.0 | 0 (0.00%) | 0 (0.00%) | 1881.64 | 1783.20 |
| `small-put-storm` | 256 | 165.4 | 156.4 | 165.5 | 156.4 | 0 (0.00%) | 0 (0.00%) | 3521.66 | 3780.32 |
| `small-put-storm` | 512 | 165.4 | 156.0 | 165.3 | 156.0 | 0 (0.00%) | 0 (0.00%) | 7219.42 | 7594.63 |
| `hot-key-contention` | 32 | 13.3 | 65.0 | 6.9 | 49.8 | 23 (26.14%) | 0 (0.00%) | 5031.68 | 2685.72 |
| `hot-key-contention` | 64 | 21.7 | 78.0 | 11.3 | 52.2 | 57 (38.00%) | 1 (0.17%) | 4907.85 | 4046.90 |
| `hot-key-contention` | 128 | 33.2 | 75.1 | 9.8 | 47.8 | 101 (42.44%) | 15 (2.27%) | 4082.40 | 5217.82 |
| `hot-key-contention` | 256 | 57.1 | 83.3 | 9.7 | 65.9 | 209 (47.83%) | 73 (9.14%) | 5004.42 | 6383.25 |
| `multipart-blitz` | 32 | 9.9 | 10.7 | 9.9 | 10.7 | 0 (0.00%) | 0 (0.00%) | 8418.28 | 7978.39 |
| `multipart-blitz` | 64 | 11.5 | 11.4 | 11.5 | 11.4 | 0 (0.00%) | 0 (0.00%) | 12434.84 | 13346.15 |
| `multipart-blitz` | 128 | 10.6 | 10.6 | 10.6 | 10.6 | 0 (0.00%) | 2 (0.44%) | 26088.63 | 27458.63 |
| `multipart-blitz` | 192 | 10.2 | 10.1 | 8.9 | 8.5 | 4 (0.63%) | 4 (0.69%) | 33784.22 | 34610.70 |
| `read-list-saturation` | 64 | 273.0 | 274.8 | 272.8 | 274.9 | 0 (0.00%) | 0 (0.00%) | 779.04 | 635.67 |
| `read-list-saturation` | 128 | 333.4 | 323.4 | 333.5 | 323.2 | 0 (0.00%) | 0 (0.00%) | 1583.01 | 1443.69 |
| `read-list-saturation` | 256 | 376.6 | 399.6 | 376.4 | 399.7 | 0 (0.00%) | 0 (0.00%) | 3004.65 | 3372.62 |
| `read-list-saturation` | 512 | 359.7 | 382.7 | 359.8 | 382.9 | 0 (0.00%) | 0 (0.00%) | 6250.61 | 5912.20 |
| `mixed-release-gate` | 64 | 93.9 | 77.5 | 93.9 | 77.6 | 0 (0.00%) | 0 (0.00%) | 2971.96 | 2964.26 |
| `mixed-release-gate` | 128 | 63.4 | 83.3 | 63.1 | 83.3 | 2 (0.32%) | 0 (0.00%) | 6252.53 | 8739.85 |
| `mixed-release-gate` | 256 | 43.9 | 35.9 | 43.7 | 35.7 | 2 (0.36%) | 2 (0.47%) | 12214.66 | 11794.17 |
| `mixed-release-gate` | 512 | 25.3 | 21.9 | 24.9 | 18.2 | 9 (1.34%) | 97 (16.84%) | 26505.21 | 25831.32 |
| `readiness-recovery` | 64 | 127.5 | 109.0 | 103.9 | 85.7 | 185 (12.75%) | 253 (16.44%) | 4311.61 | 3666.87 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 6.8217, P99 ratio 1.2755
- mixed-release-gate c=256: successful 2xx/s ratio 0.8179, P99 ratio 0.9656
- mixed-release-gate c=512: successful 2xx/s ratio 0.7302, P99 ratio 0.9746
- small-put-storm c=256: successful 2xx/s ratio 0.9449, P99 ratio 1.0734
- small-put-storm c=512: successful 2xx/s ratio 0.9433, P99 ratio 1.0520
