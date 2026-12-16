# Research Positioning, Guardrails & Multi-Tool Collaboration Rules

Reusable baseline rules distilled from top-journal paper engineering. Copy or adapt into any new project's root `AGENTS.md`.

## 1. Research Positioning Guardrails (Customizable per Project)
- **Primary Focus**: New system framework architecture and mechanism design (allocation rules + payment/accountability incentive rules).
- **Explicit Non-Goals (unless overridden by the user)**:
  - Do NOT steer the paper into SOTA ML/DL algorithm chasing or benchmark leaderboard grinding.
  - Do NOT inflate heavy pure-math theorem proofs; keep theoretical claims intuitive, transparent, and verifiable (2–3 crisp propositions).
  - Do NOT pivot into adversarial/Byzantine security attacks when the paper's core contribution is economic mechanism & framework design.
- **Scientific Honesty**: Treat every theoretical conjecture (e.g., adaptive shrinkage advantage, deposit sweet spot) as a **falsifiable hypothesis** until verified by controlled experiments; report failure boundaries honestly rather than tuning parameters to force wins.

## 2. Literature & Comparison Guardrails
- **Intro Surveys**: Anchor §I Introduction on **exactly 2 formally published top surveys** (zero arXiv preprints in §I; place cutting-edge preprints in §II Related Work).
- **Target-Journal Community Fit**: Always cite **2–3 recent (last 2–3 years) papers from the primary target journal** in §II Related Work.
- **Lineage Deduplication**: Verify authors & affiliations before adding baselines to Table I; drop earlier workshop/conference versions when a journal successor by the same team exists.
- **Objective Table I**: Use neutral, community-recognized column headers with `✅ / ◐ / ❌` + brief factual notes crediting each competing paper's genuine strengths.

## 3. Multi-Tool Collaboration & Isolation Rules
- Separate responsibilities into dedicated directories (e.g., `Architect/` for blueprints & audits, `Drafts/` for manuscript drafting, `exp_<name>/` for isolated experiments).
- Keep all sealed historical runs, raw datasets, and prior archives strictly **read-only**.
- Never fabricate citations, metrics, or experimental results; use explicit `[TBD-*]` placeholders in drafts prior to verified execution.

## 4. Experiment Engineering Standards
- Every experiment design or execution prompt MUST specify:
  1. Exact separation between **real dataset inputs** and **controlled simulation parameters**;
  2. Complete entity attribute table (public vs. private) and explicit DGP/utility formulas;
  3. Quantitative falsification / acceptance criteria;
  4. **Multi-core parallel execution settings** (e.g., Windows PowerShell 5.1 & Python `spawn` compatible `ProcessPoolExecutor` with `multiprocessing.freeze_support()`);
  5. **Realistic runtime and API budget estimates**.
