---
name: provider-refresh-oct23
description: API contracts and production routing for the October 23, 2026 provider refresh.
---

# October 23 provider integrations

Read the tool's current input schema before use. Announce tool, host, exact model,
operation and quoted cost before production. No automatic host/model fallback.
Use explicit output paths under the production project. Account access is not
established merely by having a credential configured. Most new prices require a
fresh account quote; do not use expired promotions as permanent prices.

## Google and ElevenLabs migrations

- `gemini_omni_video`: direct Gemini Interactions API model is
  `gemini-omni-1.1-flash`. Old preview retired October 22. Continue editing with
  `previous_interaction_id`; do not substitute it inside a Veo request.
- `veo_video`: Google backend requires Vertex; fal retains its own contracts.
  Gemini API Veo has retired. Select Omni explicitly for the replacement workflow.
- `google_imagen`: new default `gemini-nano-banana-2.1`; Imagen models require
  Vertex. Native Gemini image models use generate_content, not Imagen predict.
- `elevenlabs_tts`: `eleven_v4` uses HTTP Text to Dialogue with `inputs` and
  `settings`. Keep each narration request <=2,000 characters. `next_text` maps to
  `future_text`; context strings <=100 characters. Style/speed/speaker boost are
  not dialogue settings. `eleven_v4_turbo` uses the dialogue WebSocket; this file
  adapter does not support timestamps or continuity controls on Turbo. It waits
  for global `is_final`, not the per-turn marker. The current official realtime
  tutorial documents Turbo although the older WebSocket reference says v3-only.

## Narration and conversion

- `heygen_tts`: model_id `heygen-voice-1`, `heygen-voice-1-turbo`, or
  `heygen-voice-1-turbo-free`. Pass an ACTIVE native public/workspace voice ID;
  `operation=list_voices` discovers native voices. Professional clones only work
  with the non-Turbo model. `voice_type` can prevalidate the category; the service
  validates actual ownership/status. Completed speech and SSE both write WAV.
  SSE parts are individual WAV containers, decoded before assembly. Timestamps
  become an alignment sidecar and word_timestamps. Free access ends November 30,
  2026; failures never switch to paid. Rate rejection retries are bounded and honor
  short Retry-After delays; larger delays surface to the caller.
- `heygen_catalog_tts`: separate catalog IDs, `/v3/voices/speech`; explicitly choose
  `engine` (starfish, heygen_voice, elevenlabs). Native professional clone IDs do
  not belong here. Catalog output can be MP3 or WAV. Supply either suffix; the returned artifact
  path uses the actual response codec suffix and preserves the audio.
- `heygen_voice_convert`: ACTIVE instant workspace voice only, at most300 seconds.
  Exactly one audio_path (<=16 MB), audio_url or asset_id. Output WAV. Supply a
  stable idempotency_key if resuming after an ambiguous timeout; no automatic retry.
- `grok_tts`: xAI narration `/v1/tts`, not Grok Voice realtime. `language=auto` by
  default, voice_id defaults to eve; list_voices discovers voices. output_format
  is an object, e.g. {"codec":"wav","sample_rate":24000}; this file adapter exposes
  MP3/WAV, not headerless telephony codecs. Optional character alignment is saved.
- `mistral_tts`: model_id `voxtral-mini-tts-3-0`; exactly one voice_id or local
  reference_audio_path. mp3/wav/flac/opus. Inline emotion/pace tags and expressiveness;
  free-form style instructions are not available at launch. No realtime TTS claim.
- `mai_tts`: Azure Speech key/region, model_id MAI-Voice-2.1 or MAI-Voice-2.1-Flash.
  voice_id is a managed voice base such as en-US-Harper (the model suffix is added).
  The TTS selector translates speed and pitch through the Azure SSML adapter.
  This adapter does not provision personal voice clones or grant gated access.
- `mistral_stt`: Voxtral Mini/Small Transcribe3, local audio files; timestamps are
  segments, not words. Diarization implies segment timestamps. Raw transcript JSON
  is persisted, including speaker and usage metadata.
- `elevenlabs_soundtrack`: video_paths (<=10, combined <=200 MB / 600seconds),
  optional description/tags, add_sfx/use_audio_as_reference/separate_tracks. Separate
  tracks return playable files in a sibling *_tracks directory; never treat a ZIP
  as an audio file. The adapter rejects unsafe archive paths and oversized archives.

## Images and video

| Model | Explicit tools / hosts |
|---|---|
| Nano Banana2.1 | google_imagen, gemini_fal_image, gemini_replicate_image |
| FLUX3 Image | bfl_image, flux3_fal_image, flux3_replicate_image |
| FLUX3 Max video | flux3_video (fal) |
| Vidu Q4 | vidu_video (fal), image_to_video or reference_to_video; no text-only route |
| Fibo2 | bria_image direct or bria_fal_image |
| MAI Image2.6 / Flash | mai_image, deployed Foundry models |
| Grok Imagine1.5 / Lite | grok_video direct xAI |

fal and Replicate have checked-in endpoint schemas under tools/provider_contracts.
Pass provider_params only when documented by that host. Do not copy fal fields to
Replicate or direct APIs. Existing Pro image model defaults remain unchanged on
aggregators; select the new model explicitly.

BFL bounding-box layouts are encoded in the prompt per BFL docs, not a fabricated
`boxes` endpoint field. BFL supports up to10 reference images; width/height must be
provided together. Its API reference is authoritative over older narrative examples.
Bria persists structured metadata for later editing. Its shared endpoint can route
some legacy combinations to older Fibo models; the direct tool rejects those
combinations when advertising Fibo2. MAI requires model identity to match the
configured deployment; PNG output and <=2,359,296 pixels with each side >=768.

Grok1.5 references are limited to720p. Lite has no reference audio, reference images,
last_frame or keyframes. Full1.5 supports preset voice references; custom audio
references remain partner gated. Mid-video pins must be inside duration and occupy
different1/3-second slots. No model substitution on failure. fal/Replicate/BFL/Grok
jobs expose resume metadata; save job_path before polling and resume pending jobs
instead of submitting duplicate paid generations.

## Realtime is separate from narration

`realtime_audio` is a bounded one-response file runner for Grok Voice3,
Eleven Realtime Mini/Max and MAI-Transcribe-2-Streaming. Input is text or mono PCM16
WAV (16/24kHz; Eleven requires24kHz). Voice output is WAV; MAI output is event JSON.
Input sending and event receiving run concurrently. MAI commits explicitly and
waits for final transcription, not a commit acknowledgment. Eleven uses ephemeral
session credentials and bursty input pacing for recorded files.

For live audio, VAD, interruptions, multiple turns, or function calls, use the
context-managed `tools.audio._realtime_session.RealtimeAudioSession` transport:
`append_audio`, `commit`, `receive`, `request_response`, `cancel`, and
`submit_tool_result`. The caller owns the session lifecycle and tool approvals.
Received tool calls are never executed automatically. The finite file runner
rejects tools because it cannot continue them after closing the socket. No microphone
UI, browser app, or voice-agent orchestration is implied by this transport layer.
Secrets remain in memory. No realtime translation or Kling4 support was added.

## Primary references

- https://ai.google.dev/gemini-api/docs/deprecations
- https://elevenlabs.io/docs/api-reference/text-to-dialogue/convert
- https://elevenlabs.io/docs/eleven-api/guides/how-to/websockets/realtime-tdd
- https://elevenlabs.io/docs/api-reference/music/video-to-music
- https://developers.heygen.com/docs/voices/heygen-voice-speech
- https://developers.heygen.com/docs/voices/speech-to-speech
- https://developers.heygen.com/reference/generate-speech
- https://docs.x.ai/developers/model-capabilities/audio/text-to-speech
- https://docs.x.ai/developers/model-capabilities/video/overview
- https://docs.mistral.ai/studio/audio/overview
- https://docs.bfl.ml/api-reference/utility/generate-an-image-with-flux-3
- https://docs.bria.ai/whats-new/fibo-2
- https://learn.microsoft.com/azure/ai-services/speech-service/mai-voices
- https://learn.microsoft.com/azure/foundry/foundry-models/how-to/use-foundry-models-mai-image
- https://learn.microsoft.com/azure/ai-services/speech-service/mai-transcribe-2-streaming-realtime
- https://elevenlabs.io/docs/eleven-agents/guides/openai-realtime-compatibility
- https://docs.x.ai/developers/rest-api-reference/inference/voice

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **provider-refresh-oct23** — API contracts and production routing for the October 23, 2026 provider refresh.
- **Candidates:** generate diverse implementation/skill candidates differing by boundary, contract, algorithm, instruction structure, example, and guardrail; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** correctness/task success 35, simplicity/maintainability 20, performance/cost 15, safety 15, regression resistance 15.
- **Hard gates:** contracts frozen; tests/evals pass; no secret leakage; no unrelated feature removal; errors surfaced honestly.
- **Evidence:** benchmark/test suite, diff/ripple review, runtime evidence, regression ledger; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the integrated system in its real environment, not isolated snippets; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
- **Viral Front Gate:** before production, this skill inherits Stage 0 seed/persona, demand, one promise, packaging/opening, retention, share/save, emotion, and score/gate; no script/render before pass or logged owner override.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: verdict/evidence table fills on story beats; strongest row last.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: most-exciting-scene cold open for stories; anticipation/fake-out/danger where they fit; wisdom/verdict as payoff. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
