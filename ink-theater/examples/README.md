# Ink Theater examples

## `mocap-figure/` — the canonical runnable example

A self-contained HyperFrames composition: a pencil line **draws itself into a
stick figure**, which then walks / runs / dances / kicks / sits / waves using
**real CMU motion capture** (zero hand-tuning) via `InkPuppet.choreograph(...)`.

It bundles everything it needs (`ink-theater.js`, `ink-puppet.js`, `clips.js`,
`assets/patrickhand.ttf`), so lint and render it directly:

```bash
npx hyperframes lint ink-theater/examples/mocap-figure
```

> Point the linter at a **composition directory** (one that contains an
> `index.html`), not at `examples/` itself — the linter looks for `index.html`
> and there is none at the `examples/` root.

To reuse the engine in your own project, copy `ink-theater.js` (+ `ink-puppet.js`
and `mocap/clips.js` for characters, `assets/patrickhand.ttf` for handwriting)
into the project root — see `../README.md`.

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
