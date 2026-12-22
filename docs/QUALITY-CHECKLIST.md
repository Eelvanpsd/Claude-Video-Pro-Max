# Quality checklist — numbers collected from all sixteen repos

Use as a pre-delivery gate. Source in brackets.

## Hook & pacing
- [ ] Hook in the first 1–2 s; text on screen within 0.5 s *(OpenMontage short-form)*
- [ ] Hook names the viewer's stake/loss or a big **real** number; no news voice, no "in this video…", no greeting; never reuse an old hook verbatim *(reels-sistemi)*
- [ ] Frame 0 is never empty — audio may start a few frames late *(reels-sistemi)*
- [ ] A visual change every 1–3 s; no static hold > 3 s *(OpenMontage)*
- [ ] …but rests exist: ≥ 25 % dead-still frames and one ≥ 1 s quiet stretch *(onetake)* — balance the two
- [ ] Shot lengths vary: coefficient of variation ≥ 0.25, no metronome cuts *(onetake)*
- [ ] ≥ 2 silences, ≥ 4 camera moves *(lemo-opuscar DIRECTOR)*
- [ ] "Fast actions, slow meanings"; one read at a time *(ClaudeAnimationBase)*
- [ ] Every narration cue has a visual landmark within ±1 s *(OpenMontage)*; target 0 ms *(lemo cuecheck)*

## Motion & transitions
- [ ] Every scene has an entrance; the transition is the exit *(hyperframes)*
- [ ] Something carries across each scene boundary *(onetake)*
- [ ] easeOutCubic for entrances; never linear *(OpenMontage, hypit)*
- [ ] No one-frame flashes at handoffs *(hypit review)*
- [ ] Motion blur only on snaps/whips/slams, 1–3 per piece, never on text being read *(hyperframes)*; > 80 px/frame needs blur *(onetake)*
- [ ] Seeded, deterministic randomness *(onetake, ClaudeAnimationBase)*
- [ ] Entries ≈ 12 f ease-out (softLand), exits ≈ 13 f accelerating (accelExit); opacity only a 4–6 f helper; nothing grows from zero *(motionmaxxing)*
- [ ] Sibling stagger 1–3 f with uneven gaps, tails overlapping; overshoot on < 1 in 8 moves and late (peak t ≈ 0.7) *(motionmaxxing)*
- [ ] No run of > 3 frozen frames outside a designed breath (0.6–1.5 s, one living thing on it); end hold ≤ 1.4 s *(motionmaxxing look.py G2/G3)*
- [ ] No page chrome: no corner labels, counters, kicker-over-headline, letter-typed headlines *(motionmaxxing G5)*
- [ ] Already on screen → starts from zero speed (`settle`); only things entering start fast (`approach`); landing tail ≥ 4 f *(cinetic)*
- [ ] Position and size animate through `transform`, never `left`/`top`/`fontSize`; zooms change by a constant ratio per frame *(cinetic)*
- [ ] Every frame of every transition viewed at readable size, cut from the final file (`frames.mjs joins --file`) *(cinetic)*

## Text & captions
- [ ] Vertical: 3–4 words / ≤ 20 chars per cue; horizontal 6–8 words / ≤ 42 chars *(OpenMontage)*
- [ ] Cue 0.5–5 s, ends ~200 ms after its last word *(OpenMontage)*
- [ ] Reading time ≥ Latin chars ÷ 15 + 1.5 s (CJK ÷ 4.5) *(lemo readcheck)*; ≥ max(1.8 s, speech + 0.6 s) *(lemo DIRECTOR)*
- [ ] Keep negation, article+noun, quantity+unit together *(hypit)*
- [ ] Vertical safe zone ≈ 900×1400 centred *(OpenMontage typography)*
- [ ] Captions do not just repeat on-screen text *(OpenMontage reviewer)*
- [ ] Caption timing drift ≤ 0.08 s *(hyperframes check-timing)*

## Audio
- [ ] Integrated loudness −14 LUFS for social (two-pass), true peak ≤ −1.2…−1.5 dBTP *(lemo-opuscar, OpenMontage)*
- [ ] Music 18–20 dB under dialogue; ducks around names/numbers/punchlines *(OpenMontage, hypit)*
- [ ] Whoosh starts 10–20 ms *before* the visual, 400–500 ms long *(OpenMontage)*
- [ ] Don't repeat the same effect on every cut *(hypit)*
- [ ] No clipping; SFX peaks ≈ −8 dBFS *(onetake)*
- [ ] Every SFX file is CC0/PDM, licence re-checked on its landing page, logged with creator + URL *(openverse, earshot real-sound)*
- [ ] Every SFX file reads "real or pro-produced" in `earshot realness`, and `earshot match` against its label is strong/plausible *(earshot)*
- [ ] SFX placed by audible start (chimes/hits by arrival: first 60 ms within 6 dB of the peak), not by file start *(real-sfx)*
- [ ] Same-type sounds < 25 ms apart become one; never > 14 sounds/s *(real-sfx)*
- [ ] Hits within 1 frame of their cue (`earshot timeline --cues`) *(earshot)*
- [ ] Not a hit on every cut — accents on the moments that matter *(earshot launch profile)*
- [ ] Mix survives mono (phone speaker); SFX kept out of the voice band *(real-sfx)*
- [ ] A bed "at the edge of hearing": ≈ −54 dBFS median, never louder than ~−44 dBFS *(real-sfx bed.py blind ladder)*
- [ ] First sound within 0.5 s; no dead air after the last sound *(earshot launch profile)*
- [ ] SFX peak about +3…+9 dB over the bed; the main hit ≤ +12 dB, after a 6–18 f breath in the music *(cinetic, measured on launch films)*
- [ ] Narration take scanned: no unintended long silence, sudden volume jumps, clipping, empty or NaN samples *(VoiceStudio Check audio)*
- [ ] Pauses carry room tone, not digital zero; limiter only above −1 dBFS, leveler works per phrase, not per syllable *(VoiceStudio)*
- [ ] Every voice model used on a monetised video has a commercial-use licence (no CC-BY-NC weights) *(VoiceStudio model inventory)*
- [ ] Caption word times agree between Kokoro `start_ts` and the whisper alignment within 1 frame; disputes resolved by forced alignment *(mlx-audio)*
- [ ] Measured pauses (Silero VAD) match the tiered-pause plan; no unplanned silence > 1.5 s *(mlx-audio)*
- [ ] No third-party AI watermark in the final mix (Perth `get_watermark()` = 0.0); any cloned voice has written consent *(chatterbox)*

## Publishing
- [ ] Caption line 1 = the hook (it is what shows before "more"); then title, a comment prompt, 3–5 tags; no money/earnings promises *(reels-sistemi)*
- [ ] Cover: hook text + subject inside the middle 1440 px — the IG profile grid crops to 3:4 *(reels-sistemi)*
- [ ] First comment repeats the keyword and asks a question *(reels-sistemi)*

## Post-render verification
- [ ] ffprobe: video + audio streams, duration within ±5 %, size > 0 *(OpenMontage)*
- [ ] Re-transcribe the final mix: ≥ 80 % script words, last word matches *(OpenMontage, lemo asr_check)*
- [ ] blackdetect + ebur128 on the master *(lemo DIRECTOR)*
- [ ] Contact sheet of the whole video + per-frame strips of each transition *(ClaudeAnimationBase, kit/tools/contact-sheet.mjs)*
- [ ] `frames.mjs motion` and `tempo.py` run on the final: every dead stop and quiet run is either planned or fixed *(cinetic)*
- [ ] "Done means watched" — watch it once end to end *(hypit)*
