# About Alankar Chains

**A research project on when a model should change its structure.**  
**Principal investigator:** Alankar Sukhdev Singh Khara · Natural Philosophy Research Centre, British Columbia, Canada  
**Current software:** v0.1.0-rc.3 · [Download and cite on Zenodo](https://doi.org/10.5281/zenodo.25170731)

## The research question

When a model stops improving, should we keep refining its parameters, take better measurements, or change what the model is able to represent? A flat score does not distinguish these explanations. More data may settle an uncertain coefficient. Better optimization may improve the same model. But if a model class rules out a relationship by construction, no amount of parameter tuning within that class can recover it.

Alankar Chains studies how to make that decision explicit. The goal is to show where the current model falls short, identify a candidate revision, and test whether independent evidence justifies retaining it. The outcome can be to **refit**, **investigate**, **accept a structural revision**, or **hold**. A hold is useful when the evidence cannot distinguish a promising candidate from a misleading one.

## How the pieces work together

| Component | Role | What it does not decide |
|---|---|---|
| **Structural Descent Framework (SDF)** | Defines inadequacy relative to the evidence and evaluation scope. RC3 tracks five dimensions: empirical correspondence, internal dynamical consistency, regime adequacy, symmetry realization, and multiscale coherence. | A smaller prediction error on one task does not imply lower inadequacy across all dimensions. Missing evidence is represented as uncertainty rather than counted as a pass. |
| **Structural Bayesian Inference (SBI)** | Estimates coefficients within a structure and weighs declared alternatives by their evidence. RC3 uses a finite linear-Gaussian formulation with a complexity penalty. | Relative support does not by itself prove a model is correct or authorize a jump. This implementation does not validate all of canonical SBI. |
| **Alankar Chains controller** | Decides what to investigate, proposes changes within a finite reversible grammar, and tests whether to retain them. It keeps the model under investigation separate from the retained one. | Exploratory observations are not a substitute for the fresh observations used for validation. A rejected change can still contribute evidence for later proposals. |

In a simple hypothetical example, an additive model cannot represent an interaction between two variables. The controller can investigate a candidate that adds the interaction without committing to it. Both models are then tested against fresh observations under the same evaluation contract. If the evidence supports the gain and the applicable checks pass, the revision can be retained. If not, the incumbent stays in place. This illustrates the mechanism; it is not an empirical result.

## What makes the comparison fair?

A structural jump is **necessary for a stated target** only if the best admissible refit cannot meet that target, and a valid revision can meet it under the same evaluation scope. A jump can be **beneficial** without being necessary. Useful comparisons should match the information available, measurement budget, permitted moves and confirmation criteria. Report cases where the fixed model suffices as well as cases where a change helps.

With structural jumps disabled and the same kernel and starting distribution, the fixed-theory dynamics reduce to the corresponding Markov chain. A Markov model on an enlarged state space can also represent structural switching. The research distinction is between operating **within a declared representation** and explicitly **investigating and validating a change to that representation**.

## What RC3 adds

- **RC1** established the finite reference engine: plateau monitoring, evidence-weighted proposals, and gain-based acceptance.
- **RC2** added discrete inference over a supplied structural catalogue, composite moves, separate validation, measurement budgets, and updates from rejected proposals.
- **RC3** adds continuous coefficient inference, reversible additions and deletions, replacements and paired additions, evidence-directed observation, interval-based inadequacy evaluation, and a clearer separation between investigative and retained states.

Approximate lookahead exists, but full stochastic planning and reliable autonomous stopping are still open. The grammar defines the structures that RC3 can explore; the engine does not invent arbitrary theories.

## What the evidence says

The clean source snapshot passed **53 unit tests on each of Python 3.12 and 3.13**. On both versions, it reproduced **8,192 synthetic benchmark rows** byte for byte. In the matched E050 subset of 496 nontrivial starts per arm, the integrated policy recovered 496, uniform proposals recovered 333, and deterministic expected-gain greedy recovered 326. The nonfixed arms all spent the full shared observation budget, so these results do not show a reduction in measurement cost.

The evidence also includes failures and limits. Ordinary Bayesian inference was enough in some correctly specified settings. Fixed models or regression made better predictions in some measured comparisons. Regime-aware selection sometimes worsened performance, and conservative validation could keep an outdated model in place. In one E059E condition, the gate released 64/64 low-noise cases but only 2/64 high-noise cases. The broader release replayed 1,536 historical trajectories per runtime; the public snapshot does not include that input fixture. Tests and replays are software checks, not independent scientific samples.

RC3 does not establish AGI, universal convergence toward truth, general predictive superiority, or independent physical validation of all five dimensions.

## How to review or reproduce the work

1. Use the [quickstart](Quickstart.md) to verify the ZIP, install the pinned dependencies and run the synthetic controller demo and tests.
2. Read the [architecture guide](Architecture.md) for the evidence and acceptance rules and the [experiments page](Experiments.md) for denominators and negative results.
3. Consult the [research preprint](https://philarchive.org/rec/KHAACS-9) for motivation, and use the [version-specific citation](Releases-and-Citation.md) when discussing the software.
4. For independent review, pick a case where the incumbent and proposed revision can be compared on fresh observations. Report whether a stronger refit or a simpler comparator could have met the same target. The [roadmap](FAQ-and-Roadmap.md) lists specific open questions.

This repository provides public documentation. The Zenodo deposit contains the clean source, tests, synthetic runners, demonstrations, and technical specifications. Raw research archives, internal logs, and development history are not included.
