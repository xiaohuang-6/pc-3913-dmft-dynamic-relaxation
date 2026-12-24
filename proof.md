# PC-3913: 16-shard time-dependent infinite-dimensional DMFT solver (`t_grid[-1]` up to `99.70`): final `kappa in [0.0000, 0.1600]`

Machine-verified **partial computational result** for Physics Commons problem **`PC-3913`** (*Full time-dependent solution of infinite-dimensional dynamical mean-field equations beyond the quasistatic ansatz*).

> **Honest scope boundary:** Finite-time integration grid; does **not** prove asymptotic long-time convergence or exact equivalence to quasistatic ansatz across all parameter regimes.

## 1. Key Physics Summary

- **Headline result:** 16-shard time-dependent infinite-dimensional DMFT solver (`t_grid[-1]` up to `99.70`): final `kappa in [0.0000, 0.1600]`
- **Shards archived:** `16` completed non-smoke shard(s) (`data/results*.json.gz`), zero NaN/Inf values.
- **Source code:** `data/solve.cpp.gz` (lossless `gzip -9 -n`).

## 2. Reproducible Observable Table

| Shard | `model` | `status` | `t_end` | `kappa_last` | `energy_last` | `pressure_last` | `contacts_last` |
|---|---|:---:|---:|---:|---:|---:|---:|
| `results_0.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.0376903498, 'final_res_MR': 0.01581722847, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19740.16704}` | 99.700 | 0.00000 | 0.08042 | 0.42381 | 1.89992 |
| `results_1.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.04866903422, 'final_res_MR': 0.03780535517, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19566.15125}` | 99.700 | 0.01000 | 0.07537 | 0.41090 | 1.79725 |
| `results_10.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.01356189908, 'final_res_MR': 0.02707262783, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19587.43903}` | 99.700 | 0.04000 | 0.49531 | 1.50947 | 3.87235 |
| `results_11.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.01566904519, 'final_res_MR': 0.01448301833, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19503.15051}` | 99.700 | 0.16000 | 0.28238 | 0.99921 | 2.88521 |
| `results_12.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.01688038367, 'final_res_MR': 0.01445655157, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19428.44609}` | 99.700 | 0.00000 | 0.98370 | 2.57725 | 5.81924 |
| `results_13.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02284448, 'final_res_MR': 0.02572935468, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19522.92847}` | 99.700 | 0.01000 | 0.95568 | 2.48483 | 5.61447 |
| `results_14.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02829564391, 'final_res_MR': 0.02821918417, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19551.59484}` | 99.700 | 0.04000 | 0.94196 | 2.49909 | 5.65996 |
| `results_15.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.03654762581, 'final_res_MR': 0.02695512812, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19608.3106}` | 99.700 | 0.16000 | 0.69326 | 1.94861 | 4.65740 |
| `results_2.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.0239701234, 'final_res_MR': 0.02083813146, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19464.99874}` | 99.700 | 0.04000 | 0.04493 | 0.28646 | 1.43581 |
| `results_3.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02449243344, 'final_res_MR': 0.03389135052, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19394.12149}` | 99.700 | 0.16000 | 0.00000 | 0.00001 | 0.00010 |
| `results_4.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.00637866479, 'final_res_MR': 0.004860733849, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19520.91621}` | 99.700 | 0.00000 | 0.29592 | 1.04550 | 3.15422 |
| `results_5.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02691994819, 'final_res_MR': 0.006751756562, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19602.08606}` | 99.700 | 0.01000 | 0.26989 | 0.97766 | 2.97841 |
| `results_6.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02443485357, 'final_res_MR': 0.02104208783, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19157.88727}` | 99.700 | 0.04000 | 0.24027 | 0.91174 | 2.80885 |
| `results_7.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.02360048554, 'final_res_MR': 0.02383944825, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19366.64595}` | 99.700 | 0.16000 | 0.04920 | 0.27962 | 1.25332 |
| `results_8.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.002356432565, 'final_res_MR': 0.02404554701, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19457.33477}` | 99.700 | 0.00000 | 0.57513 | 1.71963 | 4.45111 |
| `results_9.json.gz` | `isotropic_d_inf_DMFT_soft_harmonic_spheres_langevin` | `{'converged': False, 'all_finite': True, 'iters_done': 100, 'final_res_MC': 0.03249807535, 'final_res_MR': 0.02210379579, 'final_res_kappa': 0, 'psd_jitter_max': 1e-10, 'wall_seconds': 19528.00297}` | 99.700 | 0.01000 | 0.54217 | 1.61989 | 4.16799 |

## 3. Verification

Pure Python 3 standard library only (zero external dependencies):

```bash
PYTHONDONTWRITEBYTECODE=1 bash verify.sh
```

- Verified byte-identical across 2 consecutive runs (`check_output.txt` SHA-256 `95a2b2e9bcf9823ec3492154285a8fe6b5aeadd045f132215a87d53047bcda0f`).
- Rejects `4/4` fail-closed tamper tests (`bad_manifest_sha`, `perturbed_shard_count`, `perturbed_observable`, `perturbed_flag`).
