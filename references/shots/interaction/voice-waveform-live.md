---
name: voice-waveform-live
一句话: A live voiceprint in a recording capsule — 64 thin vertical bars rise and fall with "speech", towering in the middle while speaking and shrinking to dotted lines in pauses, the waveform scrolling from right to left; a complete performance of speak → pause → speak → submit-collapse
适用: A feature shot of voice input / an AI assistant "listening to you"; segments with no UI content to show that still need continuous liveliness to hold the picture
时长: 172f (~5.7s: entrance 14f + speak 1.4s + pause 0.8s + speak 1.4s + submit collapse / tuck into a bubble 0.8s + hold 0.7s)
能量: Medium (functional liveliness, not showmanship)
---

## Intent
This card is a **functional** voiceprint: a live receipt of "listening to you speak". The lifeline is causality:
the waveform jumps with "the user speaking", as the product feature itself, and is not a decorative wrapper jumping with the BGM.
The waveform towers while speaking, shrinks into a row of dotted lines in pauses, and the history scrolls out to the left — the viewer reads from the waveform's rise and fall that "it really is listening", and a 6s+ picture relies entirely on this
liveliness with no other content needed. Division of labor with gauge-readout-moves: a gauge is a mechanical ritual of
"reporting a value", while this card is the vital sign of "continuous listening", with no final value.

## Motion core
- **Frame-deterministic pseudo-randomness is the lifeline**: mulberry32 takes values at integer sample points + smoothstep
  interpolation between neighbors (value noise), with no Math.random — renders are reproducible and adjacent frames continuous
- The scrolling feel: the sampling moment of the i-th bar = f - (N-1-i)·1.6, with the rightmost bar being "now" and the
  history flowing left; it is not the bars translating, but each bar reading the signal of a different moment
- Bar height = the speech envelope (a trapezoid seg with speak / pause two levels + syllable noise 0.55+0.45·noise)
  × the middle spatial weight sin^0.8 × per-bar jitter (0.35+0.65·noise);
  silence clamped to a 6px dotted line
- Submit: the button compresses over 3f scale 1→0.82→1 and rebounds, the waveform collapses over 12f ease-in
  to 0.06, and the microphone's breathing ring expands outward with the envelope
- The demo adds a layer of live transcription (92px bold): each word rises from faint to solid at the syllable start of its beat,
  the word just spoken is in the accent color and a few frames later settles to ink, with a trailing cursor blinking in pauses; on submit the whole transcript moves up, shrinks and tucks into an accent-color message bubble —
  the "pause" can be read from both the text and the waveform at once, and the end frame is a complete conversation poster

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Bar count / gap | 64 bars, gap 5px (a 1240px-wide capsule, the voiceprint area ≈820px) | Fewer than 40 bars reads as an equalizer; denser than 90 bars and individual bars' rise and fall cannot be read |
| Scroll rate | 1.6 frames per sample point | Faster and the history flushes by too fast like a glitch; slower and the "scrolling feel" disappears into jittering in place |
| Speak / pause envelope | seg trapezoid rise 5f / fall 7f; demo speak 15–57f, pause 80–124f | The pause segment must truly collapse into dotted lines — without the contrast of a "pause", the "speech" does not stand |
| Syllable noise | 0.55+0.45·noiseAt(t/4.5) | Without the syllable layer the waveform is a smooth hill and the "cadence of a sentence" cannot be read |
| Middle weight | sin^0.8 spatial envelope | With no weight the whole field is equal height like an equalizer; an exponent >1.5 leaves the middle alone like a single bar jumping |
| Silence clamp | max 6px dotted line (dotted lines in a neutral faint color, speaking bars in an accent gradient) | Clamping to 0 makes the waveform vanish and reads as a broken line; the dotted line is "listening but you're not speaking" |
| Submit collapse | 12f ease-in to 0.06 + button compression rebound 3f | The collapse is "this speech has been taken away"; a fade-out cannot read the submit semantics |
| Transcript rhythm | a word's appearance frame = that word's syllable start (inside the envelope rise segment), faint to solid in 8f | A word appearing before the waveform reads as subtitles ahead of the sound; later by 10f or more reads as delayed recognition |
| Tucking into the bubble | 22f EASE.swift moving up + shrinking to 0.72, the bubble background / white text following 10f later | Only fading out the transcript cannot read "it was sent" |

## Known pitfalls
- The demo was tuned on the warm bright field of video-shotcraft's voice-dictated storyboard ("Shotcraft is listening") — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- **With an audio track the waveform must follow the human voice**: if the film carries a real voiceover / human voice, the envelope's speak and pause segments must align with the track's speech and pauses, and a one-second mismatch gives itself away; only films with a music score and no human voice can use a purely synthetic envelope
- The demo is a bright-field warm-white solid capsule (a 1.5px inner highlight at the top + two layers of landing shadow); for a dark-field film swap in a glass capsule with a 1.5px gradient edge, leaving the voiceprint parameters unchanged
- The microphone is already an SVG line icon (the early emoji + grayscale placeholder has been replaced), and in real use just swap in the brand icon library
- Sound: this card's picture is "the shape of sound", so pairing it with a human voice is smoothest; the submit button gets one light pop + a short descending slide tone for the collapse

## Reference implementation
demos/interaction/voice-waveform-live/
(VoiceWaveformLive.tsx)
Source in the original film: raycast-teams 19.5–26.0s
