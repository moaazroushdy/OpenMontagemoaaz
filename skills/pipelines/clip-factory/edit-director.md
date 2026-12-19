# Edit Director - Clip Factory Pipeline

## When To Use

This stage turns the approved clips into independent mini-edits. Each clip must work alone, but the collection should still feel like a coherent series.

## Prerequisites

| Layer | Resource | Purpose |
|-------|----------|---------|
| Schema | `schemas/artifacts/edit_decisions.schema.json` | Artifact validation |
| Prior artifacts | `state.artifacts["assets"]["asset_manifest"]`, `state.artifacts["scene_plan"]["scene_plan"]`, `state.artifacts["script"]["script"]` | Assets, layouts, transcripts |
| Playbook | Active style playbook | Transition and subtitle consistency |

## Process

### 1. Build A Shared Edit Template

Lock the batch defaults first:

- subtitle style,
- hook timing,
- lower-third timing,
- watermark behavior,
- audio fade lengths.

Then apply per-clip overrides only where necessary.

### 2. Optimize The First 2-3 Seconds

For every clip:

- start on motion, face, or result,
- show hook text immediately if needed,
- let subtitles begin with the first spoken word,
- avoid intros that delay the point.

### 3. Keep Boundaries Clean

- no cuts mid-word,
- no trailing silence after the point lands,
- no "setup for setup's sake" before the hook,
- no outro cards unless they earn the time.

### 4. Use Metadata For Multi-Variant Detail

Recommended metadata keys:

- `batch_template`
- `clip_variants`
- `hook_windows`
- `cta_windows`

### 5. Quality Gate

- each clip is self-contained,
- the first seconds hook fast,
- overlay stack is readable on mobile,
- the batch retains consistent styling and fades.

## Common Pitfalls

- Building one highlight reel instead of independent clips.
- Letting branding delay the hook.
- Overcrowding the screen with hook text, subtitles, watermark, and lower third simultaneously.
- Applying inconsistent transition timing across the batch.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../bounded-hill-climbing/SKILL.md). Apply them to **Edit Director - Clip Factory Pipeline** — Edit Director - Clip Factory Pipeline
- **Candidates:** generate diverse edit/transition candidates differing by cut point, motion direction, sound bridge, rhythm, and information reveal; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** comprehension 25, retention/state change 25, continuity 20, emotion 15, technical cleanliness 15.
- **Hard gates:** no still/dead gap beyond format limit; cuts on meaning/beat; no confusing camera chaos; captions/audio stay synced.
- **Evidence:** frame strip around cuts, motion QA, loudness/sync checks, muted and sound-on review; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** watch the full sequence for rhythm, fatigue, and payoff timing; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.
