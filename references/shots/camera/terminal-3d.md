---
name: terminal-3d
一句话: Three terminal windows scattered through 3D space, the camera flying between windows and sinusoidally pulling out en route, a typewriter typing the command at each window and the results sliding out line by line — a spatial narrative flow of command execution
适用: A CLI / workflow demo for a developer product: shooting the "three-step command" as a three-stop spatial journey
时长: About 8.2s (246f@30fps; three stops of about 2–3s holds each + two flights of 30f)
能量: Medium (flight gives motion, typing gives rhythm, the whole is a steady technical narrative; it closes on a ● READY highlight)
---

## Intent
Terminal output is by nature the anti-cinematic language of "flat scrolling", and this card spatializes it: each command occupies a physical window in the space, and the camera visits the windows one by one as if passing through a machine room. The pull-out mid-flight lets the viewer glimpse "there are more windows" — the whole-picture feel of the workflow.

## Motion core
- The three windows each hold a pose (x/y/z/ry, world-coordinate px), and the camera takes the **inverse transform**: `translateZ(-pull) rotateX(tilt) rotateY(view−ry) translate3d(-x,-y,-z)` — write the window pose table and you get the camera path; each stop keeps an 8–10° side viewing angle (the VIEW table), so on settling the window is not fully head-on, readable and with volume
- The windows are laid out at real screen size (1180×620, command 52px / output 38px monospaced), rasterized 1:1 when the camera settles — no outer upscaling, so the text is not blurred (Q2)
- Two flights of 30f each (swift asymmetric in-out), with a `sin(π·u^0.85)×1250px` pull-out bulge mid-flight — at the peak the picture shrinks to ~0.6 with all three windows in frame, "glimpsing the whole picture"; a horizontal directional blur is added by the camera's screen speed (effective only in the flight segments)
- Depth of field: each window computes focus by its distance from the current stop → `blur 0–3px + brightness 0.62–1 + opacity 0.72–1`; when pulling out the depth of field deepens overall (the defocus amount narrows with pull), and in the wide view all three windows are still recognizable as terminals
- Spatial anchors: the floor is an SVG perspective grid drawn line by line with a projection formula exactly isomorphic to the world's (constant line width, no flicker); behind the focus window a backlight glow, under it a pool of accent-color reflection (both projected to the screen by the window center); behind each window stands a 560px outlined step number, which parallaxes against the window during flight
- The three elements of the typewriter: the command character by character (each character with a deterministic 0.75–1.65f jitter, spaces pausing an extra 0.6f), a block cursor hugging the end of the text (always on while typing / blinking at an 8f half-period once done), pausing 2f after typing before the Enter; the output is terminal-style fast printing (each line a 6f snappy fade-in + a 10px leftward settle, line spacing 4f), and the status slot first spins a braille spinner for ~6f before landing as ✓
- The typing start points TYPE_AT `[8, 94, 184]` are all after arrival — no typing during flight, so attention does not split; the film's only bloom goes to the third window's ● READY finished-film name (Q4)

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Pull-out bulge | sin(π·u^0.85)×1250px | Cut it and the flight is a "pan" with no "takeoff and landing"; at <800 only two windows are visible mid-flight and the whole-picture feel is gone |
| Flight / hold | fly 30f, in-stop ~60–90f | The hold must fit typing ~20f + output ~20f + a reading beat ≥14f |
| Side viewing angle | 8–10° (the VIEW table) | 0° degrades into a flat screenshot; >18° and the monospaced text is squashed by perspective and unreadable (Q6) |
| Depth of field | blur ≤3px, when pulling out ×(1−0.45) | Too strong a defocus makes the whole flight a blur and the spatial relationships unreadable |
| Typing rhythm | 0.75–1.65f per character + space +0.6f | Constant-speed character-by-character reads as a machine replay; >2.5f per character and the viewer waits impatiently |
| Output printing | 6f snappy, line spacing 4f | A terminal "spits" its output out, and a slow slide-in (>12f) reads as a PPT |
| Window attitude | x spacing ~1500px, z −220~+260, ry ±14–28° | The angle difference and front-back staggering are the source of the "spatial scatter feel"; all facing front degrades into a flat carousel |

## Known pitfalls
- The camera is implemented as an inverse transform, and **the window transform, the world transform and the floor / backlight project() — these three must be isomorphic** — to change a pose change only the POSES / VIEW data, and to change the camera chain change all three together, otherwise the floor grid and the windows will "slide"
- The command / output copy is an illustrative video-shotcraft film-making flow (shotcraft init / render / export: set up the storyboard → render → mix and export); when swapping in a project's real commands keep the information structure of "short commands, 3–5 lines of output"
- Cursor blinking is computed by frame modulo (an 8f half-period) and changing the duration does not affect it; keep the contrast of "always on while typing, slow blink while idle"
- The third window's READY line pops out at ~220f, with at least ~24f of hold left afterward, otherwise the final frame has no settling
- The cursor must hug the characters already typed: do not use opacity 0 placeholders for characters not yet typed (it would push the cursor to the empty end of the line, hanging in the air)
- The whole stack's SpeedBlur is a full-screen SVG filter, enabled only when the flight-segment speed is >0; the still segments cost nothing, so do not change it to always-on

## Reference implementation
demos/camera/terminal-3d/
(Terminal3D.tsx)
