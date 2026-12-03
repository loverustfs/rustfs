# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `714` / `16960` (`4.210%`) | Gate: `FAIL`
- **Candidate Total 503**: `210` / `19160` (`1.096%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 130.6 | 107.6 | 130.7 | 107.6 | 0 (0.00%) | 0 (0.00%) | 913.51 | 1379.22 |
| `small-put-storm` | 128 | 137.9 | 118.6 | 137.8 | 118.7 | 0 (0.00%) | 0 (0.00%) | 1951.82 | 3150.40 |
| `small-put-storm` | 256 | 149.1 | 141.0 | 149.1 | 141.0 | 0 (0.00%) | 0 (0.00%) | 4021.29 | 6262.39 |
| `small-put-storm` | 512 | 152.4 | 86.6 | 152.3 | 86.7 | 0 (0.00%) | 0 (0.00%) | 7130.73 | 12866.53 |
| `hot-key-contention` | 32 | 12.4 | 42.6 | 7.0 | 28.7 | 22 (22.45%) | 0 (0.00%) | 4934.32 | 3116.23 |
| `hot-key-contention` | 64 | 20.8 | 45.9 | 11.4 | 32.4 | 43 (28.10%) | 0 (0.00%) | 4702.29 | 4724.61 |
| `hot-key-contention` | 128 | 34.6 | 62.9 | 16.1 | 39.8 | 109 (41.44%) | 25 (5.08%) | 3867.65 | 5591.19 |
| `hot-key-contention` | 256 | 54.1 | 72.7 | 9.1 | 29.0 | 204 (48.34%) | 90 (15.02%) | 5007.02 | 6565.64 |
| `multipart-blitz` | 32 | 10.4 | 9.5 | 10.4 | 9.5 | 0 (0.00%) | 0 (0.00%) | 7926.16 | 7543.87 |
| `multipart-blitz` | 64 | 11.2 | 9.2 | 11.2 | 9.2 | 0 (0.00%) | 0 (0.00%) | 14272.25 | 14993.32 |
| `multipart-blitz` | 128 | 10.7 | 8.6 | 10.7 | 8.5 | 2 (0.44%) | 2 (0.44%) | 26988.53 | 34052.76 |
| `multipart-blitz` | 192 | 10.0 | 8.1 | 8.5 | 7.5 | 4 (0.66%) | 1 (0.15%) | 33034.43 | 30622.29 |
| `read-list-saturation` | 64 | 247.9 | 276.5 | 248.0 | 276.6 | 0 (0.00%) | 0 (0.00%) | 689.71 | 738.80 |
| `read-list-saturation` | 128 | 287.2 | 325.9 | 287.2 | 325.9 | 0 (0.00%) | 0 (0.00%) | 2325.17 | 1768.14 |
| `read-list-saturation` | 256 | 349.9 | 364.6 | 349.7 | 364.6 | 0 (0.00%) | 0 (0.00%) | 3512.48 | 3539.22 |
| `read-list-saturation` | 512 | 332.9 | 372.7 | 332.8 | 372.7 | 0 (0.00%) | 0 (0.00%) | 6087.23 | 5937.05 |
| `mixed-release-gate` | 64 | 75.9 | 98.1 | 76.0 | 98.0 | 0 (0.00%) | 0 (0.00%) | 3044.61 | 3731.88 |
| `mixed-release-gate` | 128 | 50.8 | 91.3 | 50.8 | 91.2 | 0 (0.00%) | 0 (0.00%) | 7261.52 | 7474.25 |
| `mixed-release-gate` | 256 | 45.7 | 34.9 | 45.6 | 34.9 | 1 (0.18%) | 0 (0.00%) | 12171.71 | 13022.94 |
| `mixed-release-gate` | 512 | 25.7 | 25.4 | 19.8 | 22.3 | 148 (23.02%) | 72 (12.10%) | 24967.60 | 23238.44 |
| `readiness-recovery` | 64 | 94.9 | 90.1 | 74.2 | 75.9 | 181 (14.05%) | 20 (1.76%) | 4308.29 | 4502.74 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 3.1864, P99 ratio 1.3113
- mixed-release-gate c=256: successful 2xx/s ratio 0.7637, P99 ratio 1.0699
- multipart-blitz c=192: successful 2xx/s ratio 0.8777, P99 ratio 0.9270
- small-put-storm c=256: successful 2xx/s ratio 0.9451, P99 ratio 1.5573
- small-put-storm c=512: successful 2xx/s ratio 0.5688, P99 ratio 1.8044
