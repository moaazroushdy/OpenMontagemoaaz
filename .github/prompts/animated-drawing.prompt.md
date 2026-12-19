---
description: Animate a SUPPLIED drawing/photo of a character with real mocap (Meta AnimatedDrawings) → raster GIF/MP4. To create a vector doodle from scratch, use /ink-art.
---

Read `skills/creative/animated-drawing.md`, then set up and run Meta's open-source **AnimatedDrawings** to animate the user's supplied drawing with the requested motion (dance / walk / jump / wave).

- Only for animating an *existing* humanoid drawing/photo. To create a vector doodle from scratch that draws itself → use `/ink-art`.
- Output is **raster** (the original drawing warped) — no vector, no draw-on reveal.
- Prefer the turnkey bundled-character path; the auto-rig path needs Docker + ~670 MB models.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../skills/bounded-hill-climbing/SKILL.md). Apply them to **Prompts** — Animate a SUPPLIED drawing/photo of a character with real mocap Meta AnimatedDrawings → raster GIF/MP4. To create a vector doodle from scratch, use /ink-art.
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
