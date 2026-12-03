# RustFS Before vs. After A/B Stress 503 Comparison

- **Baseline Total 503**: `796` / `17232` (`4.619%`) | Gate: `FAIL`
- **Candidate Total 503**: `524` / `18968` (`2.763%`) | Gate: `FAIL`

| Scenario | Concurrency | Baseline QPS | Candidate QPS | Baseline 2xx/s | Candidate 2xx/s | Baseline 503 (%) | Candidate 503 (%) | Baseline P99 (ms) | Candidate P99 (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `small-put-storm` | 64 | 135.5 | 141.3 | 135.5 | 141.4 | 0 (0.00%) | 0 (0.00%) | 1018.30 | 942.26 |
| `small-put-storm` | 128 | 141.7 | 147.7 | 141.5 | 147.9 | 0 (0.00%) | 0 (0.00%) | 2120.26 | 1989.94 |
| `small-put-storm` | 256 | 151.7 | 152.6 | 151.8 | 152.6 | 0 (0.00%) | 0 (0.00%) | 5350.71 | 6050.93 |
| `small-put-storm` | 512 | 158.5 | 166.4 | 158.4 | 166.3 | 0 (0.00%) | 0 (0.00%) | 6945.00 | 6917.47 |
| `hot-key-contention` | 32 | 11.7 | 65.5 | 6.4 | 49.8 | 25 (25.77%) | 0 (0.00%) | 5001.62 | 2739.15 |
| `hot-key-contention` | 64 | 16.7 | 73.0 | 7.6 | 45.2 | 52 (38.24%) | 1 (0.20%) | 4953.77 | 4231.52 |
| `hot-key-contention` | 128 | 29.5 | 77.7 | 10.6 | 45.2 | 118 (51.08%) | 11 (1.64%) | 4041.94 | 5388.00 |
| `hot-key-contention` | 256 | 50.7 | 71.4 | 19.2 | 36.0 | 225 (54.74%) | 94 (14.78%) | 4958.94 | 6486.26 |
| `multipart-blitz` | 32 | 9.8 | 10.4 | 9.8 | 10.4 | 0 (0.00%) | 0 (0.00%) | 7842.17 | 7584.76 |
| `multipart-blitz` | 64 | 11.3 | 11.5 | 11.3 | 11.5 | 0 (0.00%) | 0 (0.00%) | 13760.21 | 15031.97 |
| `multipart-blitz` | 128 | 10.6 | 10.7 | 10.5 | 10.6 | 2 (0.44%) | 2 (0.44%) | 28368.78 | 29892.16 |
| `multipart-blitz` | 192 | 9.6 | 10.0 | 8.1 | 8.4 | 1 (0.18%) | 2 (0.34%) | 34471.64 | 32668.01 |
| `read-list-saturation` | 64 | 244.2 | 250.4 | 244.3 | 250.5 | 0 (0.00%) | 0 (0.00%) | 817.89 | 993.24 |
| `read-list-saturation` | 128 | 321.9 | 302.4 | 321.6 | 302.3 | 0 (0.00%) | 0 (0.00%) | 1519.42 | 1396.24 |
| `read-list-saturation` | 256 | 346.5 | 343.4 | 346.2 | 343.2 | 0 (0.00%) | 0 (0.00%) | 3572.16 | 3962.84 |
| `read-list-saturation` | 512 | 339.3 | 341.2 | 339.2 | 341.0 | 0 (0.00%) | 0 (0.00%) | 6250.74 | 5917.66 |
| `mixed-release-gate` | 64 | 72.2 | 70.1 | 72.2 | 70.2 | 0 (0.00%) | 0 (0.00%) | 3379.82 | 3271.12 |
| `mixed-release-gate` | 128 | 62.8 | 60.1 | 62.8 | 60.1 | 0 (0.00%) | 0 (0.00%) | 5520.22 | 7287.77 |
| `mixed-release-gate` | 256 | 42.4 | 35.5 | 42.3 | 35.2 | 1 (0.19%) | 4 (0.88%) | 12229.04 | 12738.06 |
| `mixed-release-gate` | 512 | 26.0 | 20.2 | 20.5 | 17.0 | 139 (21.25%) | 85 (15.86%) | 24957.22 | 26046.01 |
| `readiness-recovery` | 64 | 122.3 | 93.0 | 96.4 | 71.4 | 233 (16.48%) | 325 (17.91%) | 4120.22 | 3714.70 |

## Overload comparison gate

FAIL (minimum successful 2xx/s ratio 0.95, maximum successful-request P99 ratio 1.2)
- hot-key-contention c=256: successful 2xx/s ratio 1.8729, P99 ratio 1.3080
- mixed-release-gate c=256: successful 2xx/s ratio 0.8318, P99 ratio 1.0416
- mixed-release-gate c=512: successful 2xx/s ratio 0.8311, P99 ratio 1.0436
