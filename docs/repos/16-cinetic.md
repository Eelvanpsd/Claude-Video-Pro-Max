# cinetic — Leonxlnx/cinetic

> Source (vendored): [`repos/cinetic`](../../repos/cinetic) · License: **MIT** (runs on Remotion, which has its own licence; logos stay their owners' trademarks) · Verdict: ✅ **Adopt the curves, the join pieces and the render checks; ❌ skip its launch-film house style and its Mixkit sound**

## What it is
A motion-design skill for coding agents that makes launch films from code, by the author of [earshot](10-earshot.md).
Vendored at `3f7836b` (2026-12-19, two commits after v3.0.0). It ships **two independent skills**:

| Skill | What | Stack |
|---|---|---|
| `skills/cinetic` (v2) | A **Remotion 4 project kit**: motion helpers, a searchable library of type moves, turns, effects, camera moves and UI, plus render/QA scripts and long reference guides | React + Remotion 4.0.545, Node 22+, ffmpeg 6+ |
| `skills/cinetic-studio` (v3) | A **renderer-independent** directing skill with 12 Python tools: compositing effects, lettering, music comparison, pace and delivery review | Python 3.10+, ffmpeg; NumPy (some tools also OpenCV, SciPy, Skia, HarfBuzz) |

The author recommends Studio for new films. **For us v2 is the more useful half**: it is the only repo in this collection
built on the same engine as our pipeline (Remotion 4 + React 19), so its pieces can be ported without translation.

| Path | What |
|---|---|
| `skills/cinetic/kit/src/kit/motion.ts` | Every curve and helper; imports only `remotion` |
| `skills/cinetic/kit/src/kit/library/` | The pieces, by category; found with `frames.mjs library` |
| `skills/cinetic/kit/scripts/frames.mjs` | Sheets, strips, join images, `motion` and `check` measurements, loudness |
| `skills/cinetic/references/` | Film grammar, taste, type, sound design, motion recipes |
| `skills/cinetic-studio/scripts/` | `tempo.py`, `review.py`, `study.py`, `rhythm.py`, `listen.py`, `fx.py`, `lettering.py` … |
| `examples/`, `evals/` | Three worked examples; the author's own tests |

## How to run
```bash
# On any finished mp4. No npm install, no project needed:
node repos/cinetic/skills/cinetic/kit/scripts/frames.mjs motion out/video.mp4 --out out/motion.png   # pops, dead stops, hard starts, stepping, stillness
python3 repos/cinetic/skills/cinetic-studio/scripts/tempo.py out/video.mp4                           # quietest passages vs the busiest one (NumPy)
python3 repos/cinetic/skills/cinetic-studio/scripts/review.py out/video.mp4 --out out/review         # cadence, LUFS / true peak, spikes, overview sheet

# Search the motion library (no install either):
cd repos/cinetic/skills/cinetic/kit
node scripts/frames.mjs library --purpose join          # also --category, --subject, --mood
node scripts/frames.mjs library --show StepTear

# As a skill:
npx skills add Leonxlnx/cinetic --skill cinetic-studio  # or --skill cinetic for the Remotion kit
```

**Tried here** on a 71.7 s, 720×1280, 30 fps vertical history short. Each tool finished in under 3 s on an Apple-Silicon Mac:

- `motion`: 17 pops, 10 dead stops, 5 hard starts, 8.0 % still frames, median tail 12 f. The author's typical values are ≈ 6.9 % still and a ≈ 9.5 f tail.
- `tempo.py`: named three quiet runs (2.9–5.7 s, 12.9–15.8 s, 42.7–45.0 s) with frame numbers.
- `review.py`: −14.1 LUFS, −1.0 dBTP, and flagged that audio and picture differ in length.

Not run here: a full film render, the effects preview (`fx_preview.py` needs OpenCV) and the Skia lettering tools.

## Video-quality techniques
| Area | Technique | Where |
|---|---|---|
| **Arrival vs move from rest** | `approach(f, start, halfLife)` starts at full speed: only for things *entering* (off frame, through a cut, from blur). `settle()` is critically damped and starts at zero speed: for things already on screen | `motion.ts`, `references/motion/entrances.md` |
| **Half-life instead of duration** | 3–4 f small UI, 4–7 f a card or word, 8–14 f camera. A soft landing keeps 84–90 % of its speed per frame; a tail under 4 f reads as a dead stop | same |
| **Chained moves** | `chain()` carries speed through every key; `keys()` stops on each one. `follow()` re-aims mid-move without a jump | `motion.ts` |
| **Zoom in log space** | `logMix` / `logScale`: a constant ratio per frame, so a push-in never seems to speed up or slow down | `motion.ts` |
| **Living holds** | `live()` layers slow sines plus a tiny push; about 0.3–1 % of the frame per second | `motion.ts` |
| **No stepped motion** | Animate `transform`, never `left`/`top`/`fontSize`. Its measurement: a 20 px move over 60 frames stood still on 15–38 of 58 frames with `left`, on none with `translate` | `entrances.md` › Smooth motion |
| **Stillness limits** | `check` fails > 15 still frames in a row or > 15 % still overall (last 1.5 s excluded) | `references/film-grammar.md` |
| **Joins** | 23 turn components. For us: `StepTear` (paper torn away in held steps), `VelocityCut` (speed doubles into the cut, next scene brakes out of it), `ShapeMatch`, `DiveInto`, `CrossFall` | `kit/library/turns/` |
| **Join proof** | `frames.mjs joins --file final.mp4 --at 120+14`: every frame of a transition at readable size, cut from the delivered file | `scripts/frames.mjs` |
| **Sound** | Effects peak +3…+9 dB over the bed and die in 60–180 ms; ≈ 1 audible effect per second; a 6–18 f breath in the music before the main hit; the ending is music only | `references/sound-design.md` |
| **Picking music** | `listen.py`: switch between candidate tracks at matched loudness against the same picture | `cinetic-studio/scripts/listen.py` |
| **Words first** | Play the script alone, timed, before any picture exists | `cinetic-studio/references/tools.md` |

The sound figures are the author's own measurements of launch films, and the guide states their error rates. Treat them as
starting points, not as facts about narrated documentaries.

## Licences
- The repo is **MIT**: copying code into our kit with the notice is fine, monetised use included.
- **Remotion** (its engine and ours) is free for individuals and companies of up to 3 people; larger companies need a paid licence.
- **Logos** in `kit/public/logos/` are trademarks. File licences and sources are listed in its `CREDITS.md`; use them only to name the product.
- **Sound and music are links, not files.** The kit fetches Mixkit and Kenney recordings and licensed music at film time, and
  Studio's catalogue lists tracks under several terms, many CC BY (credit required). Mixkit's free licence is *not* CC0.
- Upstream's launch film and media live on a separate branch and are not vendored.

## Free vs paid
Everything runs locally and free. No API key is required (stock-photo search can use an optional one). Network access is only for fetching sounds, music, logos and stock pictures.

## Adopt
1. 🔜 **Port `approach`, `settle`, `chain`, `follow`, `logMix`, `live`** into the planned `kit/remotion/eases.ts`, beside the
   motionmaxxing eases. They complement each other: motionmaxxing gives fixed-length curves, cinetic gives velocity-continuous ones.
2. 🔜 **`frames.mjs motion` + `tempo.py` in post-render QA**. They need no setup and name exact frames. Read dead stops and
   quiet runs as questions, because planned pauses are part of our narration.
3. 🔜 **`joins --file`** on every torn-paper transition, replacing hand-picked contact-sheet strips.
4. 💡 Try **`StepTear`** as a second paper transition beside `PaperTear.tsx`, and `VelocityCut` for time jumps.
5. 💡 `listen.py` to choose the music bed at matched loudness.
6. 💡 Audit our scenes for `left`/`top`/`fontSize` animation and switch them to transforms.

## Skip
- **The launch-film house style**: sans serif only, no handwriting, no decorative props, no flashes or slams. Written for
  SaaS films, it contradicts our paper-and-ink look and `SlamStamp`.
- **The Mixkit effects**. Our rule is CC0 recordings. Its "never a chime" rule is also a product-film taste, not a law.
- **−16 LUFS from `frames.mjs final`**. Social masters stay at −14 LUFS.
- The product-UI, host-screen and logo pieces: no use in history shorts.
- Its worked films (`brief`, `forge`, `fieldnote`, `lumen`, `inkwell`) as models: the skill itself says they predate its current rules.
