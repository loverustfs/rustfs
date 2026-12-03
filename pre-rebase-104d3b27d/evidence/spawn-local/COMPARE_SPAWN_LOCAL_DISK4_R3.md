# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `1265` / `18683` (`6.771%`) | Gate: `FAIL`
- **Candidate Total 503**: `359` / `19393` (`1.851%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 144.2 | 143.9 | 144.2 | 143.9 | 0 (0.00%) | 0 (0.00%) | 981.11 | 879.74 |
| `small-put-storm` | 128 | 154.8 | 152.8 | 154.9 | 152.7 | 0 (0.00%) | 0 (0.00%) | 1897.22 | 1682.14 |
| `small-put-storm` | 256 | 156.7 | 163.4 | 156.7 | 163.3 | 0 (0.00%) | 0 (0.00%) | 4268.56 | 3897.22 |
| `small-put-storm` | 512 | 175.6 | 161.3 | 175.7 | 161.4 | 0 (0.00%) | 0 (0.00%) | 7017.10 | 7383.57 |
| `hot-key-contention` | 32 | 11.3 | 60.7 | 5.4 | 45.4 | 24 (26.67%) | 0 (0.00%) | 4658.31 | 4406.67 |
| `hot-key-contention` | 64 | 19.7 | 65.2 | 9.8 | 39.2 | 53 (38.13%) | 0 (0.00%) | 5004.15 | 4204.32 |
| `hot-key-contention` | 128 | 40.0 | 86.7 | 22.0 | 52.6 | 123 (42.27%) | 17 (2.16%) | 5000.31 | 4952.55 |
| `hot-key-contention` | 256 | 65.5 | 77.2 | 33.1 | 41.1 | 238 (46.94%) | 53 (7.60%) | 4468.23 | 6546.93 |
| `multipart-blitz` | 32 | 11.2 | 9.6 | 11.2 | 9.6 | 0 (0.00%) | 0 (0.00%) | 7227.04 | 7586.77 |
| `multipart-blitz` | 64 | 10.9 | 10.9 | 10.9 | 10.9 | 0 (0.00%) | 0 (0.00%) | 13970.99 | 17498.58 |
| `multipart-blitz` | 128 | 11.0 | 10.7 | 11.0 | 10.6 | 0 (0.00%) | 3 (0.66%) | 27396.82 | 28741.36 |
| `multipart-blitz` | 192 | 9.9 | 9.9 | 7.9 | 8.1 | 3 (0.55%) | 3 (0.53%) | 31809.72 | 34815.83 |
| `read-list-saturation` | 64 | 283.3 | 277.7 | 283.0 | 277.8 | 0 (0.00%) | 0 (0.00%) | 658.64 | 822.69 |
| `read-list-saturation` | 128 | 331.6 | 340.6 | 331.6 | 340.8 | 0 (0.00%) | 0 (0.00%) | 1680.10 | 1800.93 |
| `read-list-saturation` | 256 | 395.4 | 392.8 | 395.1 | 392.7 | 0 (0.00%) | 0 (0.00%) | 3603.02 | 3977.11 |
| `read-list-saturation` | 512 | 380.6 | 349.8 | 380.8 | 349.9 | 0 (0.00%) | 0 (0.00%) | 5835.51 | 6061.14 |
| `mixed-release-gate` | 64 | 77.8 | 76.5 | 77.8 | 76.5 | 0 (0.00%) | 0 (0.00%) | 3131.37 | 3247.45 |
| `mixed-release-gate` | 128 | 67.1 | 62.8 | 67.0 | 62.8 | 0 (0.00%) | 0 (0.00%) | 6220.45 | 6402.41 |
| `mixed-release-gate` | 256 | 39.7 | 39.8 | 39.7 | 39.7 | 0 (0.00%) | 1 (0.20%) | 13068.25 | 12431.94 |
| `mixed-release-gate` | 512 | 22.2 | 23.1 | 19.3 | 20.4 | 77 (13.21%) | 69 (11.44%) | 26068.27 | 26122.24 |
| `readiness-recovery` | 64 | 93.9 | 90.4 | 47.1 | 71.4 | 747 (45.91%) | 213 (15.52%) | 6406.50 | 4662.16 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 1.2422, P99 ratio 1.4652
- read-list-saturation c=512: successful 2xx/s ratio 0.9188, P99 ratio 1.0387
- small-put-storm c=512: successful 2xx/s ratio 0.9186, P99 ratio 1.0522
