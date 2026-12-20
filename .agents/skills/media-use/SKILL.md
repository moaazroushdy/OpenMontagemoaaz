---
name: media-use
description: Agent Media OS — resolve any media need (BGM, SFX, image, icon) into a frozen local file + ledger record. One verb (`resolve`) handles the full cascade — project cache, global cache, HeyGen catalog search, freeze, register. Keeps search noise on disk, hands the agent a path. Use when a composition needs background music, sound effects, images, or icons.
---

# media-use

Resolve media needs into frozen local files. One verb, four types, zero context noise.

## When to use

Call `resolve` whenever a composition needs media — background music, sound effects, images, or icons. media-use searches the HeyGen catalog, downloads the best match, freezes it locally, and registers it in a manifest. The agent gets back one line; all search noise stays on disk.

## Resolve

```bash
node <SKILL_DIR>/scripts/resolve.mjs --type <type> --intent "<description>" --project <dir>
```

Returns one line: `resolved <id> → <path> (<type>, <metadata>)`

### Types

| Type    | What it finds       | Provider                                 |
| ------- | ------------------- | ---------------------------------------- |
| `bgm`   | Background music    | HeyGen audio catalog (10k+ tracks)       |
| `sfx`   | Sound effects       | Bundled 19-file library + HeyGen catalog |
| `image` | Photos, backgrounds | HeyGen asset search (75k+ vectors)       |
| `icon`  | Icons, logos        | HeyGen asset search (type=icon)          |

### Examples

```bash
# Background music
node <SKILL_DIR>/scripts/resolve.mjs --type bgm --intent "upbeat tech launch" --project .
# → resolved bgm_001 → .media/audio/bgm/bgm_001.mp3 (bgm, 25s)

# Sound effect
node <SKILL_DIR>/scripts/resolve.mjs --type sfx --intent "whoosh" --project .
# → resolved sfx_001 → .media/audio/sfx/sfx_001.mp3 (sfx, 0.57s)

# Image
node <SKILL_DIR>/scripts/resolve.mjs --type image --intent "gradient tech background" --project .
# → resolved image_001 → .media/images/image_001.jpg (image)

# Icon
node <SKILL_DIR>/scripts/resolve.mjs --type icon --intent "rocket" --project .
# → resolved icon_001 → .media/images/icon_001.png (icon, transparent)
```

### Flags

| Flag            | Description                                |
| --------------- | ------------------------------------------ |
| `--type, -t`    | Media type: bgm, sfx, image, icon          |
| `--intent, -i`  | What you need (natural language)           |
| `--entity, -e`  | Entity name for cache matching (optional)  |
| `--project, -p` | Project directory (default: .)             |
| `--adopt`       | Bulk-import existing assets/ into manifest |
| `--json`        | Output JSON instead of one-line result     |

## How it works

1. Check project `.media/manifest.jsonl` for exact-prompt match
2. Scan existing `assets/` directory for unregistered files matching the need
3. Check global cache `~/.media/` for reusable asset
4. Search via provider (HeyGen audio catalog, HeyGen asset search)
5. Freeze file to `.media/<type>/`, register in manifest, regenerate `index.md`

The agent gets back **one line**. Candidates, scores, provenance stay on disk.

## Adopt existing projects

Most HyperFrames projects already have assets in `assets/`. media-use adopts them:

```bash
node <SKILL_DIR>/scripts/resolve.mjs --adopt --project .
# → adopted 9 assets from assets/
#   bgm_001 → assets/bgm/mango-fizz.mp3 (bgm, 146.6s)
#   image_001 → assets/images/avatar.jpg (image, 400×400)
```

`ffprobe` extracts real duration and dimensions. During resolve, unregistered files in `assets/` matching the intent are adopted on the fly.

## Reading the inventory

After resolve or adopt, read `.media/index.md` for the full inventory:

```
# .media · 4 assets

id         type   dur   dims       path                          description
bgm_001    bgm    25s   —          .media/audio/bgm/bgm_001.mp3  upbeat tech launch
sfx_001    sfx    0.6s  —          .media/audio/sfx/sfx_001.mp3  whoosh
image_001  image  —     1920×1080  .media/images/image_001.jpg   gradient tech background
icon_001   icon   —     200×200    .media/images/icon_001.png    rocket
```

## Cross-project reuse

Assets are cached automatically on resolve. Subsequent resolves for the same prompt hit the global cache at `~/.media/` — no re-download, no provider call. Promote an asset explicitly with `organize --promote <id>` to make it reusable across all projects.

## Files

- `.media/manifest.jsonl` — machine SSOT, one JSON record per line
- `.media/index.md` — agent-readable table (id, type, dur, dims, path, description)
- `~/.media/` — global cross-project reuse cache (content-addressed, SHA-256)

## CLI tools used

| Tool      | Purpose                                    | Required?     |
| --------- | ------------------------------------------ | ------------- |
| `ffprobe` | Probe duration, dimensions, codec on adopt | Yes           |
| `heygen`  | Audio catalog, asset search                | For providers |

Install the `heygen` CLI (single static binary, no runtime) and authenticate:

```bash
curl -fsSL https://static.heygen.ai/cli/install.sh | bash   # installs latest to ~/.local/bin
heygen update                                               # if already installed: needs >= v0.1.6
export HEYGEN_API_KEY=<your-key>                            # or: heygen auth login --key <key>
```

Requires **heygen >= v0.1.6** — the providers tag requests with the allowlisted `--headers 'X-HeyGen-Client-Source: media-use'` flag, added in v0.1.6. `asset search` is a pre-launch command hidden from `heygen --help`, but it runs. Without a `heygen` on PATH (or a valid key) the providers print a one-line diagnostic to stderr and resolve falls through to "no provider could resolve".

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../../../skills/bounded-hill-climbing/SKILL.md). Apply them to **media-use** — Agent Media OS — resolve any media need BGM, SFX, image, icon into a frozen local file + ledger record. One verb resolve handles the full cascade — project cache, global cache, HeyGen catalog search, freeze, register. Ke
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
