---
name: lyria
description: Generate and validate music with Google Lyria through the Gemini Interactions API. Use before calling OpenMontage `google_music`, designing Lyria 3.5 or Clip prompts, using image-to-music or custom lyrics, choosing between single-turn Lyria and Lyria RealTime, diagnosing Google music-generation failures, or preparing exact-duration music for a video.
---

# Google Lyria

Model and adapter guidance updated by andromia3 on 2026-10-10; distributed under the repository's AGPL-3.0 license.

Use Lyria 3.5 or Clip as a single-turn music generator. Keep them distinct from Lyria RealTime, which is an experimental WebSocket model for continuously steered instrumental performance.

Read [references/api-and-prompting.md](references/api-and-prompting.md) when choosing a model, designing vocals or custom lyrics, using image inputs, debugging the response, or checking current limits and pricing.

## Required Workflow

1. Confirm the intended role: underscore, loop, instrumental cue, or full song.
2. Confirm vocals, language, target duration, musical structure, and delivery format.
3. Announce the provider, exact model, estimated per-request cost, and whether the call is exploratory or final.
4. Write one structured prompt using the contract below.
5. Make one approved generation call. Treat a retry as another potentially billable stochastic generation.
6. Preserve the returned provider source unchanged.
7. Probe the actual file and listen before recording duration, format, or approval metadata.
8. Derive a separate production master when the edit requires an exact duration.

## Choose The Model Deliberately

| Need | Model | Contract |
|---|---|---|
| Prompt iteration, preview, loop, exact 30-second source | `lyria-3-clip-preview` | Always generates a 30-second MP3; currently $0.04/request |
| Full song, vocals, longer structure, image-conditioned score | `lyria-3.5` | Prompt-influenced duration; currently $0.08/request |
| Explicitly requested legacy Pro workflow | `lyria-3-pro-preview` | Legacy model; verify availability before use; currently $0.08/request |
| Live, continuously steered instrumental performance | `lyria-realtime-exp` | Separate WebSocket workflow; do not route through `google_music` |

The current OpenMontage `google_music` adapter accepts `model="lyria-3.5"` (default) or `model="lyria-3-pro-preview"`. It does not expose Clip, WAV response selection, multiple images, or RealTime controls. Its Lyria 3.5 cost estimator requires a current price quote; do not assume the legacy estimate supplies that quote. Prices above are Gemini Developer API prices checked on 2026-10-10, not a guarantee for every backend or future request.

Do not change models silently. For a 30-second video, either use the approved full-song model plus exact-duration mastering or use Clip through an explicitly supported path.

## Build The Prompt

Specify, in this order:

1. **Purpose and duration** — what the music supports and the requested length.
2. **Genre and era** — use musical vocabulary, not a living artist imitation.
3. **Tempo and harmony** — BPM or tempo range, meter, key or tonal center.
4. **Instrumentation and texture** — name lead, rhythm, bass, and ambient layers.
5. **Structure** — timestamped sections or `[Intro]`, `[Verse]`, `[Chorus]`, `[Bridge]`, `[Outro]`.
6. **Dynamics and synchronization** — entrances, rests, builds, hits, and holds tied to edit times.
7. **Vocal policy** — instrumental-only constraints, a vocal profile, or clearly separated custom lyrics.
8. **Mix and ending** — density, foreground/background role, headroom character, and final decay.
9. **Exclusions** — unwanted vocals, instruments, gestures, clichés, abrupt endings, or copyrighted material.

For video underscore, use timestamp windows that cover the full requested duration. Ask for one primary change per window and identify the exact synchronization moment.

For instrumental-only output, say all of the following when they matter:

```text
Instrumental only. No lead or backing vocals, speech, choir, humming,
vocal chops, spoken samples, lyrical fragments, or recognizable quotations.
```

For custom lyrics, put performance direction before a separate `Lyrics:` block and use section labels. Prompt in the language the singer should use.

## Direct Vocals Deliberately

When vocals are requested, define these before writing the prompt:

1. **Vocal role** — solo lead, duet, call-and-response, backing ensemble, or vocal texture.
2. **Language and script** — name the sung language and keep the custom lyrics in one intentional script; do not silently transliterate or code-switch.
3. **Singer profile** — voice type or range, timbre, intensity, diction, ornamentation, and emotional distance. Do not imitate a named artist.
4. **Section behavior** — state where the lead enters, where harmonies or echoes appear, and which sections remain instrumental.
5. **Lyric contract** — separate directions from a `Lyrics:` block, use `[Verse]`, `[Chorus]`, `[Bridge]`, and `[Outro]`, and reserve parentheses for intentional backing-vocal echoes.

Treat the returned vocal as untrusted until auditioned. Check lyric adherence, language drift, pronunciation, intelligibility, unwanted backing vocals, vocal/instrument balance, and whether the performance follows the requested emotional arc. A technically valid file with poor diction or altered lyrics is not an approved vocal result.

## Treat Duration As Untrusted Until Probed

Full-song duration is controlled through prompt instructions and timestamps, not an exact API parameter. The OpenMontage adapter appends a target-duration instruction and bounds its requested duration to 5–184 seconds, but its returned `duration_seconds` field is the request, not a media probe. Treat those bounds as adapter validation, not proof of the returned duration.

Always inspect the generated file:

```bash
ffprobe -v error -show_entries \
  format=duration,format_name,bit_rate:stream=codec_name,sample_rate,channels \
  -of json output.mp3
```

If exact duration is required:

- keep the provider source untouched;
- record requested and measured durations separately;
- derive a new master by trimming at a musically sensible boundary and applying a short fade;
- do not stretch, loop, or regenerate without the approved production plan;
- record the derivation and probe the master again.

## Authenticate And Diagnose Safely

The Gemini API commonly uses `GEMINI_API_KEY`. OpenMontage also supports `GOOGLE_API_KEY` and Vertex service-account credentials.

- Use one known credential path per run.
- Never print keys or edit credential files while debugging.
- Do not assume a rejected first key will fall through to a second configured key.
- In the API-key path, `GOOGLE_API_KEY` takes precedence over `GEMINI_API_KEY` when both are non-empty. `GOOGLE_GENAI_USE_VERTEXAI=true`/`1` or `GOOGLE_GENAI_USE_ENTERPRISE=true`/`1` selects Vertex instead; a configured service-account file also selects Vertex when neither API key is present.
- Treat `403`, `API_KEY_SERVICE_BLOCKED`, and project/service restrictions as authentication or Google-project configuration failures, not prompt-quality failures.
- Do not spend retries on permission failures. Resolve the credential/project path first.
- Retry only transient rate-limit or timeout failures within the approved retry and budget policy.

## Parse And Record The Result

Prefer `interaction.output_audio`. For interleaved responses, traverse `model_output` steps and select the audio block; capture output text separately if lyrics or a structure description are relevant.

Record:

- provider and exact model;
- original prompt and any image provenance;
- requested duration and probed duration;
- actual codec, sample rate, channels, and file path;
- cost per call and total attempts;
- whether vocals were requested and whether any were detected by listening;
- the provider source and any separately derived production master.

## Quality Checklist

- The prompt states purpose, tempo, instruments, structure, dynamics, vocal policy, and ending.
- Timestamp windows cover the intended runtime without contradictions.
- No artist impersonation or copyrighted lyrics are requested.
- The output file exists, is non-empty, decodes, and contains an audio stream.
- Actual duration and technical properties come from a probe, not request metadata.
- Instrumental output is checked for accidental vocal material.
- The opening, synchronization moments, transitions, and ending are auditioned.
- The untouched source is preserved and any production master has explicit provenance.
- SynthID watermarking and preview-model instability are acknowledged where provenance matters.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **lyria** — Generate and validate music with Google Lyria through the Gemini Interactions API. Use before calling OpenMontage googlemusic, designing Lyria 3.5 or Clip prompts, using image-to-music or custom lyrics, choosing between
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
