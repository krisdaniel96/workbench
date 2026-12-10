---
name: collab-cursor-moves
一句话: Collaboration cursors as actors — cast-ensemble, a five-cursor extras atmosphere layer (staggered fly-in + sinusoidal drift + a typing cameo + gathering to look on)
适用: Collaboration / multi-user themed canvas scenes, laying a "the team is present" body warmth over the picture
时长: A ~5.2s (156f)
能量: A low-medium (an atmosphere layer, can pad any duration)
---

## Intent
Cursors in the library have always been "operating tools" (cursor-flyover's cursor
is a single-cursor click tour). This card promotes collaboration cursors with identity name tags to **actors**:
five cursors enter in a stagger and then keep drifting as atmosphere particles, and the "team is present" feel depends on them entirely, with one of them
able to stop and type (the cameo role). SVG cursors + name-tag chips cost very little and carry a very high narrative density,
the cheapest visual argument for a "collaboration" theme.

## Style
| Style | Method | Use |
|----|------|------|
| A cast-ensemble | Five named colored cursors fly into video-shotcraft's storyboard whiteboard on staggered springs (the avatar group pops out on the same frame, sticky notes carrying their authors' colors) → dual-frequency sinusoidal drift in residence → one sits on the insertion point and types the briefing card's title → at the end everyone gathers smoothly to look on | An atmosphere layer for the whole film of a canvas / whiteboard product; background liveliness needing "others are here too" beyond the main content |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A entrance | 5 cursors staggered at delay 2/7/11/16/22f, spring(damping 15, stiffness 80); name tags fade in 10f later + rise 12px; the top-right avatar group pops out on the same frame (slot width growing with the pop) | A name tag appearing on the same frame as the cursor reads as a sticker; fading in as it decelerates is "a person arriving and introducing themselves" |
| A drift | Dual-frequency sinusoid superposition (0.055/0.021 rad/f, a different phase for each), amplitude ±40/26px | A single-frequency sinusoid reads as a pendulum; dual frequencies out of phase are the "randomness of a human hand" |
| A typing cameo | 48–104f types 29 characters (1.6–2.4f per character with deterministic jitter, an extra 0.9f pause after spaces); the cursor arrow hangs on an inline insertion-point anchor and follows along when the line wraps; the hand is steady while typing (drift pressed to 0) | Computing the arrow and the insertion point separately is bound to misalign; an inline zero-width anchor lets the browser's layout compute it for you |
| A gathering | From 98f a 28f smooth move to the lookers' positions around the card (not covering the title or eyebrow), with the drift amplitude decaying to 25% kept | The drift must not go to zero after gathering — a perfectly still cursor group reads as a crash |

## Known pitfalls
- The demo was tuned on a hand-built picture (a porcelain-white whiteboard + sticky notes + a briefing card, the board name hung with the video-shotcraft mark, title "Ship a launch film by Friday.") — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Name-tag color = identity encoding, and must be consistent across the whole film (blue = Designer stays blue); changing color midway makes the viewer think it is a different person
- When changing the title copy keep the character and space counts, so the typing rhythm (each character's jitter taken by index, extra pause on spaces) and the closing frame stay unchanged
- Drifting cursors must never cover the main content being read — the atmosphere layer must give way, and the drift range avoids the subject's safe zone
- Division of labor with cursor-flyover: that one is a cursor "operating the UI" (clicks carry a payload), while this card's cursors "perform for you" (the displacement is the plot); go back to that card when the cursor needs to click something
- Sound: one very light pop per entrance, silence in the drift segment, soft keyboard in the typing segment

## Reference implementation
demos/interaction/collab-cursor-moves/
(CursorCastEnsemble.tsx)
Source in the original film: figma-devmode 0:05 + the whole of miro-promo + pitch-app 82–90s typing cameo
