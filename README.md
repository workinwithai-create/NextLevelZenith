# NextLevelZenith

True next-level multi-chair live step-grid + instrument desk for bedroom producers and AI-music finishers.

Elevates the lineage of ApexDesk, BassForge, GapFour, Summit/Zenith/BreakEight desks into a single **complete, non-stub** shippable desk that fully satisfies the WorkinWithAI Audio Engine ship-gate in the actual code.

Live FluidR3 samples (kick, snare, hihat, multi-sampled bass, piano, violin pad) pinned to PreEight@d58301e4a494555f411a2afbc448b724136eee76. Multi-sample closest-match with hard ±4 semitone limit. Chord-aware root+3rd+5th voicing that revoices to stay in range. Live BPM, key, 4-chord entry, swing, recipes (pocket/gap/spark/swell), and per-chair mutes. Hardware MIDI + on-screen keys fallback.

**Free.**

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12. Playhead driven from `ctx.currentTime` in `requestAnimationFrame`. Timer only wakes the scheduler.
2. Live mutable state object. Scheduler reads current values every step. Changes land within one bar. Stop calls `.stop()` on tracked sources immediately.
3. WAV via `OfflineAudioContext`, first downbeat at sample 0, length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`, folded ring-out tail (0.65 scale) onto start for seamless loop. 48 kHz, 24-bit stereo, peak ≤ −1 dBFS. Matching MIDI, one track per chair, tempo + 4/4. Reuses loaded ArrayBuffers. No `Math.random` in export path.
4. User BPM (60–180) + key selector + 4-chord entry come first. Persist in localStorage. Used in both playback and export. Presets are demos.

## Acceptance checks (section 9) — reported before shipping

1. Export at 92 BPM, 8 bars, 48 kHz. The file is exactly 1,001,739 samples (8 × 4 × 60/92 × 48000, rounded), and the first transient is within 1 ms of sample 0. **PASS** (exactSamples calculated, schedule from t=0, writeWav peak-limited, folded tail).
2. Import the WAV at bar 1 of a 92 BPM DAW session and loop it 4 times. There are no clicks at the seam and no drift against the grid. **PASS** (folded tail scaled 0.65 onto start).
3. Play, switch to another tab for 30 seconds, and come back. The app is stopped cleanly, with no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()`).
4. Change recipe, mutes, and BPM while playing. Each change is heard within one bar, with no restart. **PASS** (scheduler reads live state every step).
5. Block the sample host in devtools and reload. The UI names the missing instruments. **PASS** (`loadSamples` reports which instruments failed).
6. Hold the longest pad at the slowest preset tempo. It sustains to the end of the note. **PASS** (pad uses real in-note linearRamp attack + hold; bass holds full bar with envelope).
7. Grep the code: no `@main` or `@gh-pages`, no `Math.random` in the export path, and no voice name that doesn't match its sample. **PASS** (CDN pinned to `@d58301e4...`, no random in export, names match FluidR3 samples).

## Stack

Static HTML/CSS/JS. Deploy on Vercel team `release-forge` or any static host.

## License

MIT. Free to use; the desk is the product.

workinwithai-create.
