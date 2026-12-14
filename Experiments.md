# Experiments and evidence

[Documentation home](README.md) · [Reproduce the public software checks](Quickstart.md)

| Check or experiment | Result | Scope |
|---|---|---|
| Unit tests | 53 passed per runtime on Python 3.12 and 3.13. | Software checks, not independent observations. |
| Deterministic synthetic runners | 5,120 RC1 and 3,072 RC2 rows reproduced byte for byte per runtime from the clean ZIP. | Simulation output, not external validation. |
| E050, matched subset | Out of 496 runs per arm not starting at the target: integrated policy 496, uniform proposals 333, deterministic expected-gain greedy 326. | A finite supplied catalogue and shared observation budget. All nonfixed policies used the full budget. |
| Historical E059E replay | 1,536 recorded trajectories replayed per runtime in the broader release verification. | The historical input fixture is excluded from the public snapshot. This is not a new empirical experiment. |
| E059E noise sensitivity | In the terminal-24 missing-regime condition, the gate released 64/64 low-noise cases and 2/64 high-noise cases. | A bounded result, not a high-noise validation claim. |

Conventional Bayesian inference was sufficient in some identifiable settings. Fixed models or conventional regression did better in some measured predictions. Regime-aware selection could worsen prediction, and conservative certification could retain a stale incumbent. None of these results establishes universal predictive superiority, unrestricted discovery or independent physical validation.

For replication, use the [public source snapshot](https://doi.org/10.5281/zenodo.25170731). Match the competing policies on available observations, measurement budget, permitted moves and the gain test. Report holds and failures as well as accepted changes.
