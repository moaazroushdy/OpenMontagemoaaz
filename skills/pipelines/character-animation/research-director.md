# Research Director - Character Animation Pipeline

## Goal

Ground the character-animation plan in real references and current technique.
For reference videos, start from `video_analysis_brief`: content, pacing, motion
classification, keyframes, color, and production complexity.

## Process

1. Identify what the reference actually uses:
   - rigged local animation,
   - frame-by-frame traditional animation,
   - video generation,
   - still-image motion,
   - mixed techniques.
2. Research 3-5 relevant examples or techniques.
3. Separate what the pipeline can reproduce locally from what requires manual
   illustration, video generation, or a larger asset library.
4. Record reusable animation primitives:
   - walk cycle,
   - blink,
   - head turn,
   - reach,
   - wing flap,
   - squash/stretch,
   - camera pan/parallax,
   - particles/weather.

## Output Guidance

The `research_brief` should include:

- `character_animation_fit`: high/medium/low,
- `reference_motion_type`,
- `required_character_actions`,
- `rig_complexity`,
- `manual_asset_risks`,
- `local_runtime_candidates`.

## Quality Bar

Be explicit when a reference is hand-drawn or frame-by-frame. The user can still
choose an inspired local rigged style, but the proposal must not imply exact
traditional-animation quality from an automatic rig.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../bounded-hill-climbing/SKILL.md). Apply them to **Research Director - Character Animation Pipeline** — Research Director - Character Animation Pipeline
- **Candidates:** generate diverse art/visual candidates differing by silhouette, composition, palette, lighting, camera, pose, and motion language; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** beauty/appeal 25, story clarity 25, character consistency 20, motion readability 15, production feasibility 15.
- **Hard gates:** no crude placeholder as final; character/style locks preserved; anatomy/hands/text checked; safe zones respected.
- **Evidence:** contact sheet, character/style lock comparison, motion strip, mobile-size review, blind pairwise; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** judge art inside the timed sequence with voice, captions, and platform UI; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.
