---
description: Produce or work on a video using the OpenMontage skills and pipeline system, for whatever task is described.
argument-hint: <what you want made or worked on>
---

Treat the following as a full OpenMontage production/work request and handle it using this repo's skills — do not improvise outside of them:

**Request:** $ARGUMENTS

Follow `AGENT_GUIDE.md`:

1. If the request is vague or exploratory, read `skills/meta/onboarding.md` first.
2. If it references an existing video/URL as inspiration or source footage, read `skills/meta/video-reference-analyst.md` (reference-driven) or use `source_media_review` (footage-led) as appropriate.
3. Otherwise, follow **Rule Zero**: identify the matching pipeline in `pipeline_defs/`, read its manifest, run preflight/tool discovery, then execute stage by stage — reading each stage director skill in `skills/pipelines/<pipeline>/` and any Layer 3 skill in `.agents/skills/` before calling tools.
4. Announce provider/model/runtime decisions before executing them, log them per the decision-log contract, and checkpoint per `skills/meta/checkpoint-protocol.md`.

If no request text was given after `/reel`, ask the user what they want made or worked on instead of guessing.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../skills/bounded-hill-climbing/SKILL.md). Apply them to **Commands** — Produce or work on a video using the OpenMontage skills and pipeline system, for whatever task is described.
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
