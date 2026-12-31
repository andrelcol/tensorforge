# TensorForge

**Resource-aware compilation and verification for AI inference in autonomous multi-agent systems.**

TensorForge is an early-stage compiler research and engineering project. It investigates explicit resource contracts, static tensor memory planning, and independent verification of inference execution plans. Its proposed real-world pilot is the Pimentão Verde RoboCup Soccer Simulation 2D team.

## Status

**R0 — Discovery.** No compiler or benchmark results exist yet. We will review existing solutions, reproduce relevant problems, and evaluate whether the proposed verifier provides useful differentiation before building a larger compiler.

## Project records

| Record | Purpose |
|---|---|
| [Founding roadmap (v0.1, Portuguese)](docs/roadmap.md) | Vision, scope, hypotheses, architecture, validation and milestones |
| [Architecture decisions](docs/adr/) | Decision records and alternatives |
| [Research and experiments](docs/research/) | Evidence, protocols and reproducibility |
| [Project log](docs/PROJECT_LOG.md) | Chronological milestones |
| [Issues](https://github.com/andrelcol/tensorforge/issues) | Tasks, acceptance criteria and progress |
| [Contributing](CONTRIBUTING.md) | Development and review workflow |

## Initial direction

- Start with a C++ memory lab for fixed-shape inference graphs.
- Specify resource contracts and independently check allocation plans.
- Evaluate native code generation with MLIR/LLVM and compare against existing runtimes.
- Validate a small decision model in Simulation2D without replacing the player's existing tactical safeguards.

The compiler is not yet implemented; all proposed performance and memory benefits must be demonstrated through reproducible experiments.

## Maintainer

André Luiz Cunha de Oliveira ([@andrelcol](https://github.com/andrelcol)).

**License:** pending final selection. Apache-2.0 is a candidate, not yet adopted.
