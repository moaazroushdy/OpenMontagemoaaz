---
name: text-to-speech
description: HeyGen native Voice1 and catalog speech, voice discovery, timestamps, and streaming.
---

# HeyGen speech

Use the registered tools, not the retired /v1/audio speech endpoints.

- `heygen_tts`: native HeyGen Voice1 / Turbo / Turbo Free. Native ACTIVE public,
  instant or professional voices from `/v3/models/audio/voices`. Professional
  voices require Voice1 (not Turbo). Output is44.1kHz WAV; text limit5,000 chars.
- `heygen_catalog_tts`: catalog voices from `/v3/voices`; explicit engine selection
  on `/v3/voices/speech` (Starfish, HeyGen Voice, or ElevenLabs). These voice IDs
  are not interchangeable with native clone IDs.
- `heygen_voice_convert`: timing-preserving conversion with an ACTIVE instant
  workspace voice via `/v3/models/audio/sts`.

Read [the October23 provider guide](../provider-refresh-oct23/SKILL.md) for current
request fields, output paths, timestamp/SSE handling, pricing, and retry behavior.
Do not silently fall back between native models, catalog engines, or hosts.
Turbo Free is promotional through November30,2026 and has shared capacity limits.

Official documentation:
https://developers.heygen.com/docs/voices/heygen-voice-speech
https://developers.heygen.com/reference/generate-speech
https://developers.heygen.com/docs/voices/speech-to-speech

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **text-to-speech** — HeyGen native Voice1 and catalog speech, voice discovery, timestamps, and streaming.
- **Candidates:** generate diverse voice/audio candidates differing by performer/voice, emotion direction, pace, pause map, music/SFX, and mix; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** intelligibility 30, emotion fit 25, dialect/pronunciation 20, rhythm 15, mix/loudness 10.
- **Hard gates:** Egyptian dialect where required; no meaning-changing pronunciation error; gender/character match; no music unless ordered/appropriate.
- **Evidence:** hardest-line audition, transcribe-back, loudness/true-peak, first-3s and closing listen; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** check voice against picture beats, captions, emotion arc, and ending; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.
