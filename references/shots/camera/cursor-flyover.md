---
name: cursor-flyover
一句话: After an overhead view of the whole page, the camera flies to four feature areas in turn for zoom-in close-ups, an SVG cursor arriving one step ahead to point, a click leaving a ripple and triggering a UI response, and finally it pulls back to the overhead view
适用: A feature tour of a single-page product: one shot takes the viewer through four feature areas, with the cursor as the "tour guide's finger"
时长: About 8.0s (240f@30fps; overhead 22f · four stops of 44f each (flight 20f + hold 24f) · pull-back 24f · hold 18f)
能量: Medium (an even-paced cruise, with the rhythm marked by click ripples)
---

## Intent
A shot-saving alternative to "four features, four edited segments": one continuous camera strings four corners into a single visiting route, and the cursor is the viewer's attention proxy — wherever it goes and clicks, the viewer looks. Spatial continuity also makes the positional relationships between the features memorable along the way.

## Motion core
- The demo uses a porcelain bright field (cool white + cobalt blue), with the video-shotcraft workbench overview (header mark + wordmark) drawn at 1:1 native layout on a 2400×1500 world canvas: the overhead at s=0.66 shows the whole picture, the close-up at s=1.3 (a world 32px font → 42px on screen, readable)
- The camera is a table-lookup stepper: CAMS[0] overhead → the four module centers (upper-left Frames rendered → upper-right Shot previews → lower-right Release flags → lower-left Top shots), with the `x/y/s` three channels interpolated by an asymmetric in-out (bezier 0.55,0,0.18,1: crisp start, very soft landing); mid-flight between stops s additionally pulls out ~8% and pushes back (hop), plus a directional motion blur by screen speed (SpeedBlur amount 0.09, capped at 8px)
- Transform formula `translate(960 − x·s, 540 − y·s) scale(s)` — x/y is the "camera aim point" (world px), and changing the table changes the tour route
- **The cursor is the hand and the camera is the eye**: the cursor goes first (swift 16f, a light arc perpendicular to the displacement, with zero curvature at start and end), the camera starts 2f later and settles in 20f; the cursor "aims" for a beat on the target and then presses (clickAt = start +22f), shrinking to 0.84 over 3f on press and then overshooting back; the cursor is drawn in screen space and is always 40px on screen
- Each of the four landing points is aimed at a real control, and the click gets an immediate UI response: a segmented control 30D→90D (the slider translates + the big number's old value slides up and the new value rises from below + 12 bars springing in a stagger to their new heights) / a data point tooltip popping out with overshoot + a guide line dropping / a toggle spring-sliding + a gray progress bar 0→25% / a table row tinted + an accent bar + a check mark drawn
- Each click triggers an 80px ring ripple (18f, scale 0.3→1.5 fading out)
- After the 4th stop the camera smoothly pulls back to the overhead over 24f, with all four states in one frame (the "tour over" family portrait), and the tail segment pushes in very slowly 1%

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Close-up magnification | s=1.3 (overhead 0.66) | World-native layout; the magnification is back-solved from "text to read ≥40px screen height", and at >1.6 modules go out of frame |
| Stepping rhythm | flight 20f / hold 24f | The hold is the feature-reading slot; shorter than 15f becomes "swept past" with no "visit" |
| Cursor lead | starts 2f early, arrives 6f early | 0 = the cursor is dragged along by the camera (like a screen recording); >10f and the viewer looks at the cursor first and then looks for the picture |
| Click ripple | 18f, scale 0.3→1.5 | The ripple is the metronome, with the four clicks equally spaced (every 44f) — pair with a four-click SFX run |
| Tour order | upper-left → upper-right → lower-right → lower-left | Changing the CAMS / TARGETS tables changes the route; keep adjacent modules visited adjacently, since diagonal jumps are dizzying |
| Closing pull-back | smooth 24f back to overhead | Without the pull-back it stops on the last module; the pull-back puts the four states in one frame as a poster |

## Known pitfalls
- When using real product screenshots, re-mark the TARGETS landing points to the control centers in the screenshot; the screenshot needs native resolution for ≥1.3× close-up magnification (Q2)
- The camera table's x/y are world px coordinates, and when the world canvas aspect ratio changes (e.g. switching to portrait) the whole table needs re-marking
- The cursor and camera are decoupled (a table each), but the start / arrival frame offsets between the two must be changed in pairs, otherwise the camera is still moving at the click and the UI response is eaten by the motion blur
- Do not give too much motion blur: when a bright-field UI is still moving fast at the end of the hop, an amount >0.12 reads as "out of focus" and not "motion"

## Reference implementation
demos/camera/cursor-flyover/
(CursorFlyover.tsx)
