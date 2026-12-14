# FAQ and research roadmap

[Documentation home](README.md) · [Architecture](Architecture.md) · [Experiments](Experiments.md)

**Does a plateau prove that a model must change?** No. A structural necessity claim needs a declared scope and target, evidence that the best admissible refit cannot meet that target, and fresh validation that a proposed revision meets it. A transient stall or a favorable posterior is not enough.

**Are Alankar Chains outside Markov theory?** Not in general. When structural moves are disabled, using the same kernel and starting state gives the corresponding fixed-theory chain. A Markov model on a suitably enlarged state space can encode structural moves. The useful distinction is between a model restricted to one declared structure and a process that explicitly investigates and validates revisions to it.

**Does RC3 discover arbitrary theories?** No. It searches a declared finite feature grammar, with known modeled assumptions. It is not a proof of AGI or universal ontic convergence. A simulation demonstrating a change is not proof of external physical validity.

**Can the experiments be reproduced from the public ZIP?** The tests, synthetic controller demonstration, and synthetic benchmark runners can. Historical replay needs fixtures intentionally excluded from public distribution.

## Priorities for independent review

- Design an instrumented dynamical benchmark where incumbent refits and structural alternatives get the same information and budget.
- Measure each SDF axis independently and report what data establish each bound. Separate local prediction from adequacy across regimes.
- Compare plateau triggers, stopping rules, and high-noise outcomes with confidence and cost reported separately.
- Compare against matched adaptive alternatives that can explore the same edits and use fresh validation. Approximate lookahead is implemented; full stochastic Bellman planning is not.
- Record holds, rejected proposals and cases where simpler models win. These help identify when structural search is warranted.
