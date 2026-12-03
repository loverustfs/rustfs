# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `456` / `43525` (`1.048%`) | Gate: `FAIL`
- **Candidate Total 503**: `104` / `46785` (`0.222%`) | Gate: `PASS`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 257.9 | 234.7 | 257.9 | 234.5 | 0 (0.00%) | 0 (0.00%) | 487.58 | 614.62 |
| `small-put-storm` | 128 | 242.0 | 245.2 | 242.1 | 245.3 | 0 (0.00%) | 0 (0.00%) | 1229.67 | 1190.22 |
| `small-put-storm` | 256 | 304.2 | 293.9 | 304.2 | 294.0 | 0 (0.00%) | 0 (0.00%) | 2450.67 | 2767.45 |
| `small-put-storm` | 512 | 301.2 | 312.1 | 301.3 | 312.2 | 0 (0.00%) | 0 (0.00%) | 4797.85 | 4283.90 |
| `hot-key-contention` | 32 | 16.9 | 106.7 | 11.8 | 70.9 | 31 (19.87%) | 0 (0.00%) | 2782.88 | 2205.35 |
| `hot-key-contention` | 64 | 23.1 | 99.3 | 16.5 | 54.0 | 58 (28.16%) | 0 (0.00%) | 5022.53 | 2920.64 |
| `hot-key-contention` | 128 | 39.4 | 102.2 | 19.9 | 48.6 | 122 (41.36%) | 18 (2.08%) | 4760.58 | 5017.98 |
| `hot-key-contention` | 256 | 79.9 | 183.6 | 29.6 | 94.1 | 243 (41.26%) | 86 (4.67%) | 2354.83 | 5184.13 |
| `multipart-blitz` | 32 | 24.8 | 22.7 | 24.8 | 22.7 | 0 (0.00%) | 0 (0.00%) | 1858.42 | 1943.40 |
| `multipart-blitz` | 64 | 27.1 | 26.6 | 27.1 | 26.6 | 0 (0.00%) | 0 (0.00%) | 5018.64 | 5628.21 |
| `multipart-blitz` | 128 | 26.0 | 25.7 | 26.0 | 25.7 | 0 (0.00%) | 0 (0.00%) | 7841.56 | 7663.32 |
| `multipart-blitz` | 192 | 25.5 | 26.7 | 25.5 | 26.7 | 0 (0.00%) | 0 (0.00%) | 18836.30 | 11617.90 |
| `read-list-saturation` | 64 | 592.0 | 633.7 | 592.3 | 633.3 | 0 (0.00%) | 0 (0.00%) | 500.89 | 481.41 |
| `read-list-saturation` | 128 | 844.6 | 977.1 | 844.4 | 976.8 | 0 (0.00%) | 0 (0.00%) | 777.47 | 629.09 |
| `read-list-saturation` | 256 | 1209.2 | 1316.2 | 1208.3 | 1316.0 | 0 (0.00%) | 0 (0.00%) | 1214.68 | 919.51 |
| `read-list-saturation` | 512 | 1692.3 | 1748.5 | 1693.0 | 1748.9 | 0 (0.00%) | 0 (0.00%) | 2279.63 | 2168.45 |
| `mixed-release-gate` | 64 | 191.9 | 223.5 | 191.9 | 223.5 | 0 (0.00%) | 0 (0.00%) | 2151.64 | 1181.07 |
| `mixed-release-gate` | 128 | 305.2 | 325.5 | 305.3 | 325.7 | 0 (0.00%) | 0 (0.00%) | 3233.40 | 2217.89 |
| `mixed-release-gate` | 256 | 470.7 | 477.3 | 471.0 | 477.0 | 0 (0.00%) | 0 (0.00%) | 4383.01 | 5346.57 |
| `mixed-release-gate` | 512 | 298.2 | 244.7 | 298.0 | 244.8 | 2 (0.08%) | 0 (0.00%) | 7928.25 | 7774.67 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 3.1819, P99 ratio 2.2015
- mixed-release-gate c=256: successful 2xx/s ratio 1.0126, P99 ratio 1.2198
- mixed-release-gate c=512: successful 2xx/s ratio 0.8217, P99 ratio 0.9806
