# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `669` / `17566` (`3.808%`) | Gate: `FAIL`
- **Candidate Total 503**: `503` / `18837` (`2.670%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 139.3 | 138.2 | 139.2 | 138.2 | 0 (0.00%) | 0 (0.00%) | 867.81 | 1051.70 |
| `small-put-storm` | 128 | 145.1 | 143.6 | 145.0 | 143.6 | 0 (0.00%) | 0 (0.00%) | 1789.21 | 1935.10 |
| `small-put-storm` | 256 | 142.7 | 152.7 | 142.8 | 152.7 | 0 (0.00%) | 0 (0.00%) | 3719.83 | 3312.99 |
| `small-put-storm` | 512 | 173.7 | 149.1 | 173.8 | 149.1 | 0 (0.00%) | 0 (0.00%) | 6678.13 | 7281.55 |
| `hot-key-contention` | 32 | 11.3 | 57.2 | 5.4 | 38.6 | 28 (30.43%) | 0 (0.00%) | 5027.93 | 2831.39 |
| `hot-key-contention` | 64 | 18.2 | 79.1 | 6.9 | 56.5 | 50 (35.97%) | 2 (0.35%) | 5001.61 | 4861.27 |
| `hot-key-contention` | 128 | 32.4 | 80.4 | 13.0 | 40.4 | 96 (41.92%) | 20 (2.88%) | 4229.87 | 5606.04 |
| `hot-key-contention` | 256 | 56.9 | 84.0 | 12.0 | 38.4 | 218 (50.58%) | 98 (12.23%) | 4929.19 | 6551.06 |
| `multipart-blitz` | 32 | 9.4 | 9.9 | 9.4 | 9.9 | 0 (0.00%) | 0 (0.00%) | 8438.42 | 8572.09 |
| `multipart-blitz` | 64 | 11.4 | 11.0 | 11.4 | 11.0 | 0 (0.00%) | 0 (0.00%) | 13417.24 | 14085.07 |
| `multipart-blitz` | 128 | 10.7 | 10.8 | 10.7 | 10.8 | 3 (0.66%) | 0 (0.00%) | 29277.43 | 30531.66 |
| `multipart-blitz` | 192 | 10.6 | 10.1 | 9.5 | 8.7 | 1 (0.15%) | 1 (0.16%) | 34251.80 | 34096.18 |
| `read-list-saturation` | 64 | 261.3 | 278.1 | 261.3 | 278.2 | 0 (0.00%) | 0 (0.00%) | 717.39 | 681.58 |
| `read-list-saturation` | 128 | 303.2 | 291.4 | 303.5 | 291.5 | 0 (0.00%) | 0 (0.00%) | 2103.15 | 1620.61 |
| `read-list-saturation` | 256 | 364.5 | 350.2 | 364.6 | 350.1 | 0 (0.00%) | 0 (0.00%) | 3705.95 | 3659.99 |
| `read-list-saturation` | 512 | 373.2 | 357.5 | 373.3 | 357.3 | 0 (0.00%) | 0 (0.00%) | 5941.45 | 6037.06 |
| `mixed-release-gate` | 64 | 69.2 | 78.7 | 69.2 | 78.7 | 0 (0.00%) | 0 (0.00%) | 3605.12 | 3045.65 |
| `mixed-release-gate` | 128 | 64.8 | 67.7 | 64.7 | 67.6 | 1 (0.17%) | 1 (0.17%) | 6900.63 | 7832.18 |
| `mixed-release-gate` | 256 | 39.4 | 43.7 | 39.1 | 43.6 | 3 (0.59%) | 2 (0.39%) | 12945.56 | 11692.81 |
| `mixed-release-gate` | 512 | 20.1 | 20.9 | 15.5 | 14.4 | 127 (22.92%) | 169 (30.84%) | 27401.84 | 26198.60 |
| `readiness-recovery` | 64 | 85.6 | 91.8 | 71.3 | 71.9 | 142 (11.09%) | 210 (15.35%) | 4262.00 | 3688.58 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 3.1957, P99 ratio 1.3290
- mixed-release-gate c=512: successful 2xx/s ratio 0.9295, P99 ratio 0.9561
- multipart-blitz c=192: successful 2xx/s ratio 0.9185, P99 ratio 0.9955
- small-put-storm c=512: successful 2xx/s ratio 0.8578, P99 ratio 1.0904
