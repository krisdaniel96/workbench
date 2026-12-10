---
name: canvas-materialize-moves
一句话: Two styles of content "materializing onto the canvas" — panel-to-canvas row-to-card (panel table rows fly out along an arc and morph across containers into canvas cards) and diagram-cascade cascading generation tree (after the prompt types, nodes pop out layer by layer, with the connectors growing before the nodes)
适用: Narrative segments of AI / collaboration tools where "the generated result lands on the canvas"; style A says "existing content has changed its form of existence", and style B says "a structure grows from one sentence"
时长: A ~5s (150f) / B ~6s (180f)
能量: Medium
标签: ui-entrance
---

## Intent
The library's generation narratives so far are only "writing out letter by letter inside a window" (document-typewriter-reveal, a document writing itself out)
and "a chart coming alive by itself" (chart-live-moves); no vocabulary covers **content leaving its container and materializing into a new entity on an
open canvas**. This card fills that gap: the canvas is the stage and the generated objects are the actors taking the stage. Style A's lifeline is cross-container form migration — the same piece of content turns from a "row" into a "card", with position
/ width and height / corner radius / content layout interpolated in sync on one spring, so the viewer reads "it flew over and
became that" and not "one deleted and one added"; style B's lifeline is the cascade timing — the line draws out the node and a layer
feeds the next layer, and the structural feel comes from sequence and not simultaneity.

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A panel-to-canvas row-to-card | The cursor ticks the checkboxes one by one → the button presses → the three rows first lift off and then fly out in a stagger along an upward-tossed arc, with the row form and card form cross-fading en route, landing with a tilt and a landing squash; the panel's row slots collapse into dashed blank space | Bulk import / one-click put on the board: content migrating from a list state to a spatial state |
| B diagram-cascade cascading generation tree | The prompt types out letter by letter (after typing the outline confirms, and after submission the outline's flowing light = generating) → a line drips from the prompt bottom to connect the root (a gradient-outline lead) → 2 children → 4 grandchildren pulled out layer by layer from the top ports, with the elbow connectors' comet heads leading by 10f, the camera pulling out from a prompt close-up to reveal the whole tree, and once the tree is formed the whole thing breathes a beat | An AI-generated structure diagram / mind map / ER diagram: a tree grown from one sentence |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A ticking | 14/24/34f one by one (the cursor hits each in a swift arc), spring(damping 11, stiffness 300) pop + a check stroke drawn over 7f | The ticks are the "preview"; if all are deleted the viewer does not know who will fly; ticking all on the same frame reads as already selected and static |
| A takeoff stagger | The button presses at 52f, the three rows lift at 56/62/68f (4f: enlarge 2% + a deeper shadow) and then take off (staggered 6f) | Flying on the same frame reads as copy-paste; a stagger >12f makes the last row seem to lag; flying without lifting reads as being deleted |
| A flight interpolation | spring(damping 17, stiffness 95, mass 0.9); position along a quadratic bezier with the midpoint raised 220px; width and height converge 3f later | A straight-line flight reads as a pan and not "poured out"; a midpoint lift <100px loses the arc feel; synchronizing size with position loses the weight of "parent first, child after" |
| A form migration | row 626×104 → card 486×300, corner radius 18→24, rowOp fading out over us 0.08→0.4, cardOp lighting over 0.5→0.8 | The cross-fade of the two content sets must be offset — both states visible mid-way gives itself away |
| A landing tilt | −2.5 / 1.8 / −1.2°, landing with a 6f scaleY 0.97 squash rebound | All positive reads as a grid layout; >4° reads as a scatter glitch |
| A speed blur | SpeedBlur amount 0.32, max 14 (along the arc's velocity direction) | Only in the flight segment; back to zero after settling |
| B typing | 0.95–1.2f per character unevenly, a 1.7f pause at spaces; after typing the prompt bar's outline turns purple to confirm, and +4f the submit key presses | Constant-speed typing reads as a machine; without a confirm state there is no causal hook between "done typing" and "start generating" |
| B camera | Opening at 1.3× pushed in with the prompt centered; after submission a 72f smooth pull-out to 1.0 | Without the push-in the lower half of the picture is empty for the first 2s; the pull-out must run together with the cascade, so the tree grows in the space opened as the camera "backs out" |
| B cascade timing | root = submit +14f, 22f between layers, 5f stagger between siblings in a layer; nodes spring(damping 14, stiffness 190), scaling origin = the top edge midpoint (pulled out of the port) | A layer interval <12f reads as everything appearing at once; siblings on the same frame read as a copy; center scaling reads as a popup |
| B connector first | An SVG circular-arc elbow path (parent bottom port → midline → child top port) drawn over 16f ease-out, 10f earlier than the child node; a comet light dot at the line head | "The line pulls out the node" is the source of the causal feel; a line later than the node becomes a patch-up stroke |
| B closing breath | From +22f after the last node, scale 1→1.03→1 about the tree's center (smooth, 28f), with the aurora behind brightening a notch in sync | The breath is the period on "the tree is formed"; >1.06 reads as a scaling glitch |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with chart-live-moves: that card is the liveliness of a data chart itself (stream lines / dot matrices / axis blasts),
  while style B is the **birth process** of a structure diagram — a living diagram ≠ a diagram being generated, so do not use B to act out an existing chart
- A's row slots must collapse into dashed blank space — if the original position is intact after the rows fly away, "migration" degrades into
  "copy" and the semantics are completely lost
- A's cross-fade window (rowOp out before u≈0.45, cardOp up after it) is the lifeline against giving itself away;
  the spring overshoots, u may briefly exceed 1, and the content opacities must all be clamped
- B's breathing origin must be the tree's visual center of gravity (demo 960,620) and not the picture center,
  otherwise it reads as a whole-screen zoom
- B's comet head takes points by path arc length: the elbows use SVG circular arcs (the A command) and not quadratic beziers so the length can be computed exactly,
  and the line head does not come apart from the stroke's end point

## Reference implementation
demos/interaction/canvas-materialize-moves/
(DiagramCascadeBuild.tsx / PanelToCanvasMaterialize.tsx)
Source in the original film: miro-promo 84–92s (style A) / 104–116s (style B)
