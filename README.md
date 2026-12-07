# ANIMA Research Salon

**Independent Teams → Adversarial Examiner → Repair → Elimination/Inheritance → Next Generation → Final Verification**

ANIMA Research Salon is a working prototype for studying whether AI research systems can improve across generations while preserving criticism, failed approaches, and reusable knowledge.

The project asks three long-horizon questions:

1. Can AI research improve across generations rather than restart from scratch?
2. Can one generation inherit useful knowledge and unresolved objections from earlier generations?
3. Can accumulated knowledge be compressed, searched, and transferred without losing critical context?

## What the prototype does

Each generation runs multiple AI research roles, records claims and objections, and produces a final report. Later generations can review earlier outputs, narrow unsupported claims, retain counterexamples, and attempt stronger verification.

The system has evolved from exploratory single-generation research into a structured process with:

- persistent generational reports;
- explicit hypothesis, dispute, and rejection states;
- inherited research memory;
- independent teams and adversarial review;
- Office Action-style examination and correction cycles;
- conservative final decisions, including a valid "no accepted result" outcome.

## Public milestone reports

| Generation | Public milestone | What changed |
|---|---|---|
| G1 | [G1 Final Report](reports/G1_FINAL_REPORT.md) | Initial exploratory research with explicit non-proof status |
| G8 | [G8 Milestone Report](reports/G8_MILESTONE_REPORT.md) | Larger claim portfolio and systematic narrowing of weak paths |
| G13 | [G13 Milestone Report](reports/G13_MILESTONE_REPORT.md) | Indexed heritage retrieval and more explicit provenance handling |
| G19 | [G19 Milestone Report](reports/G19_MILESTONE_REPORT.md) | Mandatory archive review and stricter source-bound synthesis |
| G20 | [G20 Milestone Report](reports/G20_MILESTONE_REPORT.md) | Team-based research, tournament selection, and integrated adversarial review |

## Current research status

The public reports do **not** claim a proof of the Riemann Hypothesis or any other major open problem. No result in these milestones passed the project's highest independent verification standard. The primary evidence of progress is methodological: better rejection of weak claims, stronger preservation of objections, clearer proof obligations, and more disciplined generational transfer.

## Separate reproducible mathematics

The [GF(2) polynomial multiplication repository](https://github.com/animaresearch/gf2-poly-mult-rank-experiments#research-index) provides [explicit formulas](https://github.com/animaresearch/gf2-poly-mult-rank-experiments/blob/main/research-2026-12-07/FORMULAS.md), verifier code, and computational records. Those artifacts verify the stated mathematics, not the Salon prototype or its generational performance.

## Repository scope

This repository is a portfolio-level public record. It intentionally excludes private memory databases, raw model transcripts, credentials, unpublished implementation details, patent-sensitive mechanisms, and internal research artifacts.

See [Public Disclosure Scope](PUBLIC_DISCLOSURE_SCOPE.md).

See [Evaluation Plan](docs/EVALUATION_PLAN.md) for the experimental metrics used to evaluate generational improvement.

## Project status

Working prototype. Research and evaluation are ongoing.

Copyright © 2026 ANIMA Research. All rights reserved.
