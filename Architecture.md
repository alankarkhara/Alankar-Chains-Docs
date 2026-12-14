# Architecture and mathematical scope

[Documentation home](README.md)

| Layer | Question it answers | RC3 implementation |
|---|---|---|
| Structural Descent Framework (SDF) | Where is the current representation inadequate? | Explicit evidence contracts and intervals for empirical correspondence, internal dynamical consistency, regime adequacy, symmetry realization and multiscale coherence. |
| Structural Bayesian Inference (SBI) | Which coefficients and supports does the evidence favor? | Linear-Gaussian coefficient posterior for each declared support and an integrated evidence score with a complexity penalty. This is a finite scoped implementation. |
| Alankar Chains | Which structural change should be investigated, and when can it replace the incumbent? | Plateau and cooldown controls, seeded stochastic or greedy proposals, reversible support moves, a separate investigative state, and validation against fresh data. |

## From observation to retained change

1. Refine the coefficients of the current support using observations and the declared acquisition budget.
2. Track evidence and assess whether investigation is warranted. A flat score is not proof of structural inadequacy: poor optimization, noisy data, or an uninformative probe can also cause it.
3. Propose an addition, deletion, replacement, or paired addition in the finite grammar. Evidence directs the search; candidate plausibility does not certify a jump.
4. Freeze the candidate and incumbent and gather fresh observations. Compare both under the same scope, metric, normalization, and evidence contract.
5. Retain a proposed change only if the configured gate accepts it. A rejected proposal can still contribute observations for subsequent inference.

For comparable contracts, if incumbent and candidate inadequacies are bounded by [L_i,U_i] and [L_c,U_c], then the gain lies in [L_i-U_c,U_i-L_c]. A strictly positive lower gain bound is a conservative improvement condition, subject to the validity of those bounds. Physical mode requires measured or analytic labels; the code alone does not prove their real-world provenance. Missing evidence stays unknown. Proxy and exploratory modes are not physical certification.

**Source map in the [Zenodo ZIP](https://doi.org/10.5281/zenodo.25170731):** `rc3/MATHEMATICAL_SPEC.md`, `rc3/engine/engine.py` (continuous inference), `grammar.py` (structural moves), `evaluator.py` (evidence contracts), and `controller.py` (investigation and validation).
