# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `721` / `18501` (`3.897%`) | Gate: `FAIL`
- **Candidate Total 503**: `425` / `19671` (`2.160%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 143.2 | 145.8 | 143.3 | 146.0 | 0 (0.00%) | 0 (0.00%) | 919.15 | 869.87 |
| `small-put-storm` | 128 | 155.8 | 153.4 | 155.8 | 153.4 | 0 (0.00%) | 0 (0.00%) | 1735.65 | 1766.41 |
| `small-put-storm` | 256 | 154.3 | 155.4 | 154.4 | 155.4 | 0 (0.00%) | 0 (0.00%) | 3793.43 | 4015.58 |
| `small-put-storm` | 512 | 153.8 | 165.5 | 153.9 | 165.5 | 0 (0.00%) | 0 (0.00%) | 7341.46 | 7056.86 |
| `hot-key-contention` | 32 | 13.1 | 67.4 | 6.4 | 48.7 | 30 (34.09%) | 0 (0.00%) | 4963.16 | 2492.17 |
| `hot-key-contention` | 64 | 26.9 | 76.2 | 18.5 | 50.4 | 44 (20.85%) | 0 (0.00%) | 5240.82 | 4552.39 |
| `hot-key-contention` | 128 | 32.0 | 99.2 | 9.6 | 52.9 | 114 (45.06%) | 22 (2.65%) | 5000.25 | 4822.10 |
| `hot-key-contention` | 256 | 62.9 | 79.0 | 28.7 | 29.4 | 225 (47.97%) | 105 (16.96%) | 4628.09 | 6610.48 |
| `multipart-blitz` | 32 | 10.5 | 9.9 | 10.5 | 9.9 | 0 (0.00%) | 0 (0.00%) | 7613.24 | 8212.15 |
| `multipart-blitz` | 64 | 11.0 | 11.2 | 11.0 | 11.2 | 0 (0.00%) | 0 (0.00%) | 15568.42 | 13471.40 |
| `multipart-blitz` | 128 | 10.7 | 10.4 | 10.7 | 10.4 | 0 (0.00%) | 2 (0.44%) | 30033.99 | 28409.63 |
| `multipart-blitz` | 192 | 10.4 | 10.6 | 9.1 | 9.4 | 0 (0.00%) | 2 (0.31%) | 33511.20 | 33922.44 |
| `read-list-saturation` | 64 | 266.0 | 295.4 | 266.0 | 295.4 | 0 (0.00%) | 0 (0.00%) | 830.17 | 728.78 |
| `read-list-saturation` | 128 | 351.8 | 326.3 | 351.5 | 326.1 | 0 (0.00%) | 0 (0.00%) | 1489.65 | 1750.41 |
| `read-list-saturation` | 256 | 394.1 | 378.1 | 394.4 | 378.4 | 0 (0.00%) | 0 (0.00%) | 3499.42 | 3814.89 |
| `read-list-saturation` | 512 | 385.8 | 354.9 | 385.9 | 354.7 | 0 (0.00%) | 0 (0.00%) | 5880.21 | 6074.75 |
| `mixed-release-gate` | 64 | 66.0 | 79.6 | 66.0 | 79.7 | 0 (0.00%) | 0 (0.00%) | 3760.60 | 3697.79 |
| `mixed-release-gate` | 128 | 65.2 | 66.3 | 65.0 | 66.3 | 1 (0.16%) | 0 (0.00%) | 9035.85 | 8645.10 |
| `mixed-release-gate` | 256 | 42.9 | 38.7 | 42.3 | 38.1 | 7 (1.38%) | 8 (1.65%) | 11819.40 | 12508.12 |
| `mixed-release-gate` | 512 | 90.9 | 89.8 | 57.5 | 58.7 | 176 (23.66%) | 167 (22.36%) | 8127.41 | 8254.20 |
| `readiness-recovery` | 64 | 113.7 | 86.6 | 95.4 | 71.2 | 124 (9.47%) | 119 (10.40%) | 2998.48 | 4379.55 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 1.0240, P99 ratio 1.4283
- mixed-release-gate c=256: successful 2xx/s ratio 0.8998, P99 ratio 1.0583
- read-list-saturation c=512: successful 2xx/s ratio 0.9193, P99 ratio 1.0331
