---
name: provider-model-refresh
description: Use the September 2026 image, video, speech and Avatar V adapters with explicit model/host contracts.
---

# Provider model refresh

For media production, first follow AGENT_GUIDE.md and the selected pipeline.
These adapters are discoverable through the normal BaseTool registry. Inspect
their input schema and status before making a request. An API credential indicates
configuration, not verified account entitlement. No paid live test is implied.

## Routing

Use `preferred_tool` to require an exact adapter and `hosting_provider` to require
an API host. `preferred_provider` remains a legacy ranking preference. Select an
exact `model` for images/video or `model_id` for speech. An unavailable exact
model must fail rather than silently substitute a different model.

| Model | Direct tool | Aggregator tools |
| --- | --- | --- |
| GPT Image 2.5 Flare / Sunburst | openai_image | openai_fal_image, atlas_refresh_image |
| Gemini 3 Pro Image / Nano Banana Pro | google_imagen | gemini_fal_image, gemini_replicate_image, atlas_refresh_image |
| Ideogram 4.5 / Precise Edit | ideogram_image | ideogram_fal_image |
| Wan 3.0 | — | wan_fal_video, wan_atlas_video, wan_replicate_video |
| H3 Max | — | h3_max_video (fal) |
| Kling O3 video (Standard / Pro / 4K) | kling_official_video is separate | kling_o3_fal_video |
| Kling Image O3 | kling_official_image is separate | kling_o3_fal_image |
| LTX-2.5 Fast / Pro | ltx_api_video | — |
| Eleven v4 / v4 Turbo | elevenlabs_tts | fal_elevenlabs_tts (v4 only) |
| Gemini 3.8 Flash / Flash-Lite TTS | gemini_tts | — |
| Lyria 3.5 | google_music | — |
| Sonic 3.6 | cartesia_tts | — |
| Inworld TTS-2 / Flash | inworld_tts | — |
| Qwen Image 2.1 | qwen_image_21 (local) | — |
| HeyGen Avatar V | heygen_avatar | — |

## Image requests

GPT Image 2.5 uses separate `gpt-image-2.5-flare` and
`gpt-image-2.5-sunburst` IDs. Use Flare for speed and Sunburst for demanding
edits. Describe what changes and what must remain. Direct edits use local
`image_path`/`image_paths` and optional `mask_path`. Keep alpha output in PNG or
WebP. The old GPT Image 2 default remains available for compatibility.

Google Pro's exact ID is `gemini-3-pro-image`; it is distinct from
`gemini-3.1-flash-image` (Nano Banana 2). Use up to 14 reference images, and
1K/2K/4K on supported routes. Replicate fallback is disabled.

Ideogram direct `generation_mode=precise_edit` preserves unaffected pixels;
use `image_path` followed by up to four references in `image_paths`. With a
mask, only three references are allowed. Black edits, white preserves. Precise
Edit cannot specify output size. `dry_run=true` validates and prices the exact
request without generating. On fal, `precise_edit` sets `edit_precision=high`.

Qwen Image 2.1 requires the actual local model directory and compatible
Diffusers. It never downloads weights implicitly. Check the Qwen Research
License for the intended use. Transparent generation validates the returned
alpha channel rather than adding an opaque alpha channel.

## Video and jobs

`operation` selects text_to_video, image_to_video or reference_to_video.
Replicate Wan supports text and first-frame image only. Wan on Atlas uses
`refers` objects and `duration=-1` for automatic length; fal uses reference URL
arrays and nullable duration. Do not transfer native parameters between hosts.
Pass route-specific controls in `provider_params`; checked-in schemas under
tools/provider_contracts validate the complete request before submission.

LTX-2.5 supports text/image/audio generation, not retake or extend. Frame rates
are 24, 25, 48, 50; long durations require Fast at 720p/1080p and 24/25 FPS.
`duration=null` lets the model choose length, but cannot combine with a last
frame. H3 Max is separate from the older H3 endpoint.

Kling O3 on fal exposes five video modes on each of `kling-o3-standard`,
`kling-o3-pro`, and `kling-o3-4k`: `text_to_video`, `image_to_video`,
`reference_to_video`, `video_to_video_reference`, `video_to_video_edit`.
The separate `kling-o3-image` supports `text_to_image` and `image_to_image`.
Select `preferred_tool=kling_o3_fal_video` (or `kling_o3_fal_image`) and an
exact model/operation; use `FAL_KEY`, not the official Kling credentials.
For `reference_to_video`, provide `start_image_url` for the first frame and
`image_urls`/`image_paths` for `@Image1` identity references. `image_url`
belongs to `image_to_video` (and its local `image_path` alternative); it is
rejected on the reference route to avoid duplicate references. For V2V,
specify edit or reference explicitly and pass `video_url`; edit has no
`duration` or `aspect_ratio`. Never auto-select O3 for a legacy Kling request.

Set `job_path` to persist a checkpoint. On timeout, pass the returned
`resume_job` to the same tool; this polls the existing job without a second
paid submission. A submission timeout without an ID is ambiguous: check the
provider dashboard before submitting again. Preserve provenance and outputs.
Unknown pricing is reported explicitly, never treated as a free service.

## Speech and music

Direct Eleven IDs are `eleven_v4` / `eleven_v4_turbo`; fal uses `eleven-v4`.
fal v4 accepts at most 5,000 characters and has no speed/style control.
Direct v4 accepts up to 10,000. Voice catalogs and rights differ by host.
Gemini TTS uses Interactions with speech annotations; configure each dialogue
speaker's voice and turn text separately. Its current adapter outputs WAV.
Cartesia uses API version 2026-08-14 and WAV. Inworld uses a portal-issued
Base64 credential with Basic auth, MP3, and at most 2,000 UTF-16 code units.
Lyria duration is a prompt target, not guaranteed exact timing.

## Avatar V

Use `heygen_avatar` in the avatar-spokesperson pipeline. First `list_looks` or
`inspect_look`; generation checks `avatar_type=digital_twin` and
`supported_api_engines` before POST. Avatar V is explicitly requested with
`engine=avatar_v`; it never falls back to IV. Provide exactly one of
`script` (+ `voice_id`), `audio_url`, or `audio_asset_id`. A reference look must
be a digital twin in the same verified group. Use an authorized existing
presenter and preserve HeyGen's consent/account requirements.

## Evidence and limitations

The original refresh contracts were inspected 2026-10-03; each schema records
its official source. Kling O3 fal video/image schemas were refreshed 2026-10-25.
See docs/provider-update-plan-2026-10-03.md for release research. Public Kling 4
generation endpoints remain unverified, so do not invent a model ID. Live voice
agents require a separate streaming/session integration beyond batch narration.

## October 23 follow-up

For current Google retirement handling, Eleven v4 transports, and newly supported
providers, read [provider-refresh-oct23](../provider-refresh-oct23/SKILL.md).
The v4 narration HTTP payload is dialogue inputs/settings, not legacy TTS
text/voice_settings; v4 Turbo is WebSocket-only in the direct file adapter.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **provider-model-refresh** — Use the September 2026 image, video, speech and Avatar V adapters with explicit model/host contracts.
- **Candidates:** generate diverse model/feature candidates differing by data source, feature set, model family, blend, calibration, and explanation; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** unseen accuracy 40, interval calibration 20, robustness 15, explanation/completeness 15, latency/cost 10.
- **Hard gates:** no leakage; time/unseen split; asking vs executed data labelled; uncertainty shown; lawful data use.
- **Evidence:** holdout/time-split metrics, error slices, calibration/coverage, latency and completeness checks; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify current-price accuracy and explanation in the real user flow; then run the repo final-whole climb before ship/publish.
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
