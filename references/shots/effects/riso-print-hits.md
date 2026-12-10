---
name: riso-print-hits
一句话: A misregistration impact frame — riso-misregistration-hit, single shot: the instant the title crash-stops it splits into two-color riso plates, shakes twice, and registers shut with a "snap"
适用: Hit emphasis for titles / cards, the paper-and-ink aesthetic's version of a "glitch flash"; a single-shot climax used 1–2 times per film
时长: 4s (120f, single shot)
能量: High
标签: typography
---

## Intent
The RGB chromatic-aberration glitch flash (part of impact-feedback's C style) is the language of fluorescent screens and clashes with the paper-and-ink
tone. This card offers the print-world equivalent: the element splits into two single-color riso plates (demo: fluorescent pink × blue;
a multiply ink feel and not a screen fluorescent feel, with the two plates overlapping into dark ink when registered),
like a risograph with misaligned plates, shaking a few times
and registering shut with a "snap" — the same impact, with the medium's imagery fully swapped to ink on paper. Single shot:
the plates split at the instant of the crash stop, the oscillation decays, and a hard cut registers them, stamping one hit. The demo is a video-shotcraft
two-color riso promo poster ("CRAFT IT / LOUD." + three selling-point columns, with the round stamp's center the monochrome Jingke mark).

## Method
| Style | Method | Use |
|----|------|------|
| misregistration-hit single shot | The title crash-stops in over 8f, splits into two plates misregistered in opposite directions by ~40px, and after a 44f decaying oscillation hard-cuts into registration + a scale pulse + the "ON REGISTER" round stamp pressing down | A hit stamp used 1–2 times per film; the instant a title / large text lands |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Two plates | Two-color riso inks: fluorescent pink #ff4fa3 + blue #1f5fc4 (overlapping into dark purple when registered). `mix-blend-mode: multiply` over recycled paper (#f3eee2 + static paper fibers / ink grain), with the displacements in opposite directions; registration means both plates zero out and coincide | The ghosting produced by multiply is "ink not lined up"; screen blending instantly becomes a fluorescent glitch; choose complementary hues for the two plates, ideally overlapping into near black when registered, and do not use pure gray (it reads as a shadow) |
| Misregistration envelope | `offset = A·cos(2πt/18)·exp(-t/60)`, A=(20,8)px with the two plates in opposite directions (a 300px title); a hard cut to zero at frame 72 | The lifeline: registration is a **hard-cut jump** and not a gradual close — snapping to zero when the decay reaches a ~11px residual is what gives the "snap"; a pure gradual close cannot read the registration beat |
| Crash-in | 8f Easing.in(cubic) crash-stopping from off-screen, the plates splitting on the hit frame | The split must be on the same frame as the crash stop — 2f late and it reads as two separate things |
| Registration pulse | on the zeroing frame a 4f scale 1.03→1; on the same frame the round stamp presses down scale 1.5→1; on the hit frame the whole page hitches 1.2% over 10f settling back | The stamping beat; omit it and the registration has no weight |
| Scope | The misregistration acts only on the title, while the background (sun / plate marks / info bar) stays registered | Splitting the entire picture reads as a glitch and not printing |
| Close | ≥40f of true stillness after registering | R1 |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- **Misregistration-amplitude perceptibility precedent (this batch's real render)**: the vocabulary-list original of ±5px on a 1920-wide picture
  at normal speed is almost invisible to the naked eye — only starting at 16px per plate / 32px total separation is it perceptible (for a 200–300px big title use 20px/40px);
  when the amplitude is in doubt, make an extreme version to show the user (perceptibility first)
- This card overlaps semantically with impact-feedback C (the negative impact frames) — use this card for paper-and-ink-toned films,
  and the C style for game / anime-toned ones, not both in one film (P4)
- A mix of horizontal and vertical misregistration directions (mainly x with a little y) looks more like misaligned plates; purely horizontal reads as
  side-to-side shaking
- With 300px big text at −0.045em negative letter-spacing, the horizontal strokes of adjacent glyphs may exactly meet (e.g. CRAFT's F→T top bar),
  and the antialiasing on both sides stacks into a hairline bright gap — tighten the previous letter by a further ~0.01em on its own so the two strokes overlap

## Reference implementation
demos/effects/riso-print-hits/
(RisoMisregistrationHit.tsx)
