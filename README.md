# PC-3913 — Partial Computational Result

Machine-verified partial result for Physics Commons **`PC-3913`** (*Full time-dependent solution of infinite-dimensional dynamical mean-field equations beyond the quasistatic ansatz*):

- **16-shard time-dependent infinite-dimensional DMFT solver (`t_grid[-1]` up to `99.70`): final `kappa in [0.0000, 0.1600]`**
- See [`proof.md`](proof.md) for the full observable table and honest scope limits.
- Reproduce with `PYTHONDONTWRITEBYTECODE=1 bash verify.sh` (`check_output.txt` SHA-256 `95a2b2e9bcf9823ec3492154285a8fe6b5aeadd045f132215a87d53047bcda0f`, byte-identical twice, `4/4` tamper tests rejected).
