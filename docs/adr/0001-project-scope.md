# ADR 0001 — Scope and evidence-first development

- Date: 2026-12-31
- Status: Accepted for initial planning
- Context: TensorForge should address a practical compiler problem rather than duplicate established AI compilers.

## Decision

Start with research and an independently verifiable static memory plan for fixed-shape CPU inference. Use C++ for the core; evaluate LLVM/MLIR after the initial memory lab. The Simulation2D Pimentão Verde project is the first proposed pilot, not a dependency of the core.

## Alternatives

- Build a general-purpose tensor language immediately: deferred until contracts prove useful.
- Replace existing inference runtimes: out of scope initially.
- Contribute upstream instead of building a separate tool: a valid outcome of R0 if an existing project adequately addresses the hypothesis.

## Consequences

The first deliverable is a research-backed memory lab, not a complete compiler. Novelty, technical feasibility and performance are unproven. Every subsequent decision must have evidence, constraints, alternatives and a review trigger.

## Review trigger

End of R0: compare current tools and reproduce a concrete case before committing to implementation. License, name, frontend syntax and backend selection remain proposals.
