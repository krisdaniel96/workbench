# Motion Workbench · Illustrated Guide

After the film is delivered, keep editing it in the browser: move shots, change speed, swap text, adjust color, add motion, add sound effects, then export in one click.
This page walks through each feature by interface area. For the integration contract and production rules see [references/workbench.md](../references/workbench.md),
and for technical notes see [workbench/README.md](README.md).

## How to open it

At delivery wrap-up the skill runs the command below automatically and opens the browser; you can also run it manually at any time:

```bash
node workbench/scripts/open.mjs <film project directory>     # the first run installs dependencies automatically
```

- The address is fixed at `http://localhost:5198/`, and when opened with `?import=project` the film is broken into multiple tracks according to the film manifest.
- Reopening the same version of the film keeps your last edits; only when the film code has changed (the manifest content hash differs) is it re-imported, with the old edits pushed onto the undo stack, and ⌘Z brings them back.
- All edits are saved automatically in the browser (localStorage), so closing the page loses nothing. To stop the service: `kill $(cat workbench/.dev.pid)`.

## Interface overview

![Workbench overview](docs/overview.png)

Five areas, left to right and top to bottom:

| Area | Location | What it does |
|---|---|---|
| Top bar | Top | Project name, undo / redo, export film, export / import JSON, reset example |
| Asset library | Left column | Film units, project assets, 150 demo motions, sound effects and BGM; click to preview, drag onto the track |
| Preview | Center | Live Remotion Player preview + transport controls |
| Property panel | Right column | Copy / font size / color of the selected clip, time and speed, layers |
| Timeline | Bottom | Multi-track editing: move, trim, split, duplicate, speed change, layer order |

All three dividers can be dragged to adjust the widths of the left and right columns and the height of the timeline, and the sizes are remembered.

## Top bar

![Top bar](docs/topbar.png)

- **Project name**: click to edit it directly; it is used as the file name of the exported MP4 / JSON.
- **Undo / redo** (⌘Z / ⇧⌘Z): one step per editing gesture; continuous input on the same control within 0.8 seconds is merged into one step.
- **Export film**: hands the current project to the dev server to render with Remotion, with the progress percentage shown on the button; when done it becomes "✓ Exported · Show file", and clicking it locates the MP4 in Finder (output is in `workbench/exports/`). The exported length is exact to the end of the last clip.
- **Export JSON / Import**: the project is a JSON file, which can be archived, sent to someone else, or pasted into the Props panel of Remotion Studio.
- **Reset example**: switch back to the built-in demo project (undoable).

## Asset library

Three tabs, and for every entry **click = preview in the center, drag onto the timeline = add a clip**.

### Media

![Media tab](docs/library-media.png)

- **Import film**: re-imports by breaking the film apart again according to the film project's `src/workbench.ts` manifest (one undo step).
- **Film units (can add another copy)**: each kind of shot, title card, caption bar and transition in the film is a card, labeled with its duration and "Tunable". To get another title card of the same kind elsewhere, just drag a copy onto the track.
- **Asset files (project public/)**: images and videos that come with the film project, grouped and collapsed by directory.

### Motion library

![Motion library tab](docs/library-cards.png)

- The "Workbench" group is 4 native parameterized cards: generic text, Ink Press title card, narration caption bar, and warm-white flash transition, with copy, color and font size all adjustable.
- Below it, all **150 demo motions** are listed by gallery category (openers and brand, typography, data charts, ...). Thumbnails are poster frames, and **they loop only on mouse hover**, so the screen does not flash everywhere.
- The label shows the card duration; cards marked "Tunable" have a content and style section in the property panel. Once a demo card is on the track it can be trimmed, speed-changed, frozen and given layer transforms.

### Sound effects

The sound page offers a Freesound search entry, this film's audio and BGM alternatives.

- **This film's audio**: the sound effects in the film project's `public/`, with "In film ×N" on the right showing how many times the original film uses each.
- **Freesound**: click the entry to find sound effects and ask the agent to download them into this film following the [sourcing flow](../references/sfx-sourcing.md); after reopening the workbench they are listed under this film's audio.
- **BGM alternatives**: the 5 tracks kept in the repo's `assets/audio/bgm/`.
- Once an audio clip is on the track it can be trimmed in, speed-changed (playbackRate) and volume-adjusted, and it never goes silent.

## Preview and transport

![Preview area](docs/preview.png)

- The center is the Remotion Player, and its picture is identical to the final render frame by frame (verified at the pixel level); changing the property panel or dragging a clip updates the preview instantly.
- Transport bar: ⏮ back to the start, ▶ / ⏸ play (Space), timecode (seconds.frames / total length), loop toggle, aspect ratio and frame rate.
- Clicking the picture itself also plays / pauses; ← / → step frame by frame, and holding Shift steps 10 frames at a time.
- Clicking any entry in the asset library switches to **asset preview** mode, which loops that card on its own; click "Back to project" to return to the timeline preview:

![Asset preview](docs/card-preview.png)

## Property panel

![Property panel](docs/inspector.png)

After selecting a clip on the timeline, the right column has three sections:

- **Content and style**: generated automatically from the schema declared by the card: text, multi-line text, sliders, colors, dropdowns, toggles. For the shots in a film, the context-level parameters (wordmark, eyebrow, annotation, font size, ink color, amber accent color, paper background, ...) are all exposed here; the motion rhythm (pop-in duration, easing, camera path) is deliberately not exposed, to avoid spoiling the quality.
- **Time and speed**: start, duration (seconds), a speed slider with 0.5× / 1× / 1.5× / 2× shortcuts, trim-in point, and "↺ Restore original duration". When the card's frame rate differs from the project's, a line of notice appears here.
- **Layer**: opacity, scale, offset X / Y.

"Delete clip" at the bottom is equivalent to the Delete key.

## Timeline

![Timeline](docs/timeline.png)

- **Toolbar**: ✂ Split (S, cuts the selected clip at the playhead), Duplicate (⌘D, placed right after the original clip), Delete (Delete), + Track (added on top), Fit (zoom to see everything), and the zoom slider.
- **Track header**: drag the handle on the left up and down to change the layer order (upper layers cover lower ones); 👁 hide / show the whole track; × delete the track. When a film is imported, the track order matches the original z-order: transitions > captions > overlays > shots > music > sound effects.
- **Clips**: drag the body to move it (it auto-snaps to the start and end points of other clips), drag it up or down onto another track, and drag the two side handles to trim (left trims the start, right trims the end); the badges on a clip show its duration, speed ratio, trim-in seconds and opacity.
- **Ruler**: click or drag the ruler to jump the playhead; the red line is the current playhead.
- Clips may overlap on the same track (layering is expressed with multiple tracks).

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | Step frame by frame; hold Shift for 10 frames at a time |
| S | Split the selected clip at the playhead |
| ⌘D | Duplicate the selected clip |
| Delete / Backspace | Delete the selected clip |
| ⌘Z / ⇧⌘Z | Undo / redo |

## A typical edit

1. After delivery the workbench opens automatically, with the film already broken apart on the timeline.
2. Click "S1 Ink-line opener" on the timeline, change the "Wordmark" in the right column to the new brand name and enlarge the "Wordmark font size", and the preview updates immediately.
3. If a caption comes too early, just drag the caption clip a bit later; to make a shot slower, slide its speed to 0.8×.
4. Drag a "Data morning-light opener" from the "Motion library" onto the top track as an intro, and drag a whoosh from "Sound effects" to line up with its start.
5. Click "Export film", wait for the progress to finish, and get the MP4 from "Show file".

## Going further

- To make your own film editable property by property: make the shot components expose context parameters as props + schema and write a `src/workbench.ts` manifest; see [references/workbench.md](../references/workbench.md) §2–§3.
- To verify the break-apart is lossless: `cd workbench && npm run parity`, which compares the import result against the original film frame by frame.
- Remotion Studio view: `cd workbench && npm run studio`; each card is a composition, and the Props panel shares its source with the workbench schema.
