---
name: pika-h3-flex
description: |
  Generate 3-15 second video with native synchronized audio using Pika H3 Flex through the Pika API (`pika_video`). Use for text-to-video, first/last-frame conditioning, and reference-guided generation from up to 9 images, 3 videos and 3 audio clips, with 480p/768p native output and 1080p/2k/4k upscale. Covers the prompt structure the model responds to, when to turn prompt rewriting off, reference rules, pricing and billing behavior, and resume after a polling timeout.
---

# Pika H3 Flex

Pika H3 Flex is Pika's post-trained H3 model for professional iteration: six
sampling steps, synchronized stereo audio (dialogue, ambience, music) in one
pass, and shot direction through references and prompts. `pika_video` calls
the hosted Pika API; the open weights are also published on Hugging Face for
local ComfyUI use, which is a separate, unverified path.

## Route and billing

| Item | Value |
|------|-------|
| Tool | `pika_video`, `model: "pika-h3-flex"` |
| Credential | `PIKA_API_KEY` from https://dev.pika.art (API Keys) |
| Support | support@pika.art for API, billing and key problems |
| Billing | Prepaid per output second, charged to the user's own Pika organization. Failed jobs are not charged. A job covered by a Pika promotional allowance settles at $0 and reports `data.free_generation`. |
| Price | 480p $0.01/s, 768p $0.02/s, 1080p $0.035/s, 2k $0.04/s, 4k $0.08/s. Reference-to-video: 480p $0.03/s, 768p $0.06/s, 1080p $0.075/s, 2k $0.08/s, 4k $0.10/s, plus reference video input seconds at the same rates. |
| Cost reporting | `cost_usd` is the settled charge from the job record. `data.cost_status` is `settled`, `pending` or `unavailable`; only `settled` is final. |

OpenMontage's default budget policy asks the user before any single action over
$0.50 and the first time a new paid tool is used. A 768p 15 second clip is $0.30
and runs unprompted; any 4k clip of 7 seconds or more prompts.

Set `dry_run: true` to validate the request and get the exact quoted price from
Pika's free quote endpoint without uploading or generating. For
reference-to-video with video references, pass `reference_video_seconds` so the
preflight estimate includes the input-video charge.

## Operations

| Operation | Inputs | Notes |
|-----------|--------|-------|
| `text_to_video` | `prompt` | Default when nothing else is supplied. |
| `image_to_video` | `prompt` + `image_url` or `image_path` (first frame), or `last_frame_image_url` / `last_frame_image_path` | Either frame alone is valid. `reference_image_url` / `reference_image_path` are accepted as first-frame aliases. |
| `first_last_frame_to_video` | `prompt` + both frames | Describe the motion between the two frames. |
| `reference_to_video` | `prompt` + references | `references` in Pika's native ordered shape, or `reference_image_urls` / `reference_video_urls` / `reference_audio_urls` and the `*_paths` equivalents. Local files are uploaded to Pika. |

Operation is inferred from the inputs when omitted. Supplying frames with
`operation: "text_to_video"` is an error, not a silent downgrade.

### Reference rules

- At most 9 images, 3 videos and 3 standalone audio clips, 12 files total.
- At least one image or video is required; audio alone is rejected locally.
- Each video or audio clip must be 2 to 15 seconds; combined video and combined
  standalone audio must each fit in 15 seconds. A video's own soundtrack stays
  with that video and is not counted as a standalone audio reference.
- Order matters. The per-type lists are sent as images, then videos, then audio.
  Use `references` when a different order is intended.

## Shared parameters

- `duration`: whole seconds, 3 to 15, default 5. Output rounds up to the
  model's frame grid (124 frames for a 5 second request at 24 fps), so clips run
  slightly long. Plan edits on the delivered length, not the requested one.
- `resolution`: `480p` or `768p` native; `1080p`, `2k`, `4k` are generated at
  768p and upscaled once, preserving audio and frame rate. Draft at 480p, then
  rerun the approved take at the delivery resolution.
- `aspect_ratio`: `auto`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`,
  `3:4`, `2:3`, `9:16`, `9:21`. Omitted: `auto` when rewriting, otherwise the
  first keyframe's ratio or 16:9. Keyframes are resized and center-cropped.
- `seed`: integer. Same seed and same request reproduce closely, not exactly.
- `rewrite`: default `true`. Pika improves the prompt before generation. Turn it
  off for exact prompt control, for A/B tests across seeds, or when the prompt
  already follows the structure below. `prompt_optimizer` is accepted as an alias.
- Audio is always generated. `generate_audio: false` is rejected; strip audio in
  post with `video_compose` if a silent clip is needed.

## Prompting

Write the prompt as a shot list, not a caption. The model follows explicit
structure well:

1. **Scene**: setting, time of day, lighting, lens or style in one sentence.
2. **Subjects**: who or what, with the one or two details that must hold.
3. **Action and camera**: what happens, in order, with camera moves named
   (slow push-in, orbit, handheld follow, whip pan, hard cut to).
4. **Audio**: dialogue in quotes with the speaker named, then ambience and music
   intent. Dialogue is lip-synced when the speaker is on screen.
5. **Text on screen**: exact words, placement, and when they appear, for motion
   graphics.

Multi-shot stories work in one prompt: separate shots with "Cut to:" and keep
each shot's subject and lighting consistent by repeating the locks. For
reference-guided work, say what each reference is for ("first image: the
product; video: the dance to follow; audio: the track to cut to").

Keep prompts under 8,000 characters. Describe motion that fits the duration; a
15 second request is the ceiling, not a target.

## Failure handling

- `insufficient_balance` or `cycle_limit_exceeded`: the user's Pika balance is
  empty. Point them to https://dev.pika.art. Do not switch provider silently.
- `rate_limited` (HTTP 429): honor `data.retry_after`, then submit again.
- `content_moderation` or `invalid_input`: revise the prompt or inputs; the
  message names the problem.
- Poll timeout: the result carries `data.resume_job`. Call `pika_video` again
  with that object (and a longer `poll_timeout`) to keep waiting on the same job
  instead of paying for a new one. Set `job_path` to persist the checkpoint.
- The tool never retries a paid submission on its own.

## Provenance

Every result records `data.request` (the exact payload sent), `data.job_id`,
`data.usage`, `data.billing` and `data.resume_job`. Keep these with the clip for
reproducibility and cost reconciliation.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **pika-h3-flex** — |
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
