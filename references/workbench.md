# Motion Workbench: visual fine-tuning after delivery

`workbench/` is a JianYing-style browser workbench (multi-track timeline + asset library + property panel + live
Remotion preview + one-click export), ported from the `workbench/` of the sibling series project video-talkcraft.
After the skill renders the finished film it **proactively opens it**, so the user does not have to go back into the code to edit tsx and can:
move a shot, lengthen a hold, change a line of title-card copy, swap a sound effect,
or speed-change a segment, then export the MP4 directly.

**When to trigger**: after the film is delivered in any mode, first run the command below to open the workbench and tell the user the address, then say
the 1-2-3 of the "delivery wrap-up" (see `SKILL.md`). Do not wait for the user to ask.

```bash
# Run from the skill root; <film project directory> = the level that contains package.json / remotion.config.ts
node workbench/scripts/open.mjs <film project directory>
# → link the project's src/ and public/ → generate the index → start the dev server (5198) → open the browser and auto-import the film
```

The first run does an automatic `npm install` (one-time, about 1 minute). The dev server stays resident in the background; stop it with `kill $(cat workbench/.dev.pid)`.
The two skills use different workbench ports (talkcraft 5199 / shotcraft 5198), so both can be open at once.

## 1. Three levels of editability: what can be changed, and what the code must satisfy

The workbench breaks a film into clips (Project → Track → Clip), and each clip has three editable layers:

| Layer | What the user can change | Requirement on the motion code |
|---|---|---|
| **Time and layers** (every clip has this) | Start / duration (beyond the original length the last frame freezes) / speed 0.25×–4× / trim-in point / opacity / scale / offset / change track / hide the whole layer | The component is a pure function of `useCurrentFrame()`, all tweens are clamped, and there is no `Date.now` / `Math.random`, which this skill's rule 9 already guarantees. **Existing demos (150 of 152 hook in automatically, see §4) and all shots of a finished film need no changes** to go on the track |
| **Content and style** (property panel) | Copy / color / font size / position / toggles / enums, tuned visually item by item | The component exposes context-level parameters as **props with default values** and provides a `schema` (field list, see §3). The `CONFIG` constants at the top of a demo are not tunable if left alone, so only time / layers can be changed |
| **Break-apart import** (split a finished film into multiple tracks in one click) | Each shot / transition / caption / sound effect becomes its own segment, which can be moved, deleted or duplicated individually | The film project provides a `src/workbench.ts` manifest (§2) whose timing table has the **same source** as Main.tsx, so after import, without changing anything, the render is the original film |

This corresponds one-to-one with talkcraft's approach: talkcraft copies its 79 template cards one by one into `gen/*.tsx`
(CONFIG → props + schema, with the "rhythm lifeline" kept FIXED), while finished films are symlinked into the project via `@kbsrc`
and broken apart by the `SHOTS` / `SFX_CUES` / `WIPE_TIMES` tables, with per-shot parameterization achieved by hand-writing a `kscene-sNN` card for each shot.
The difference on the shotcraft side: all 150 demo components hook in **as they are** (no per-card parameterized copies, to avoid maintaining two versions),
and the per-shot editability of a finished film is declared by the **`schema` in the manifest**, so "whether a future film can be edited property by property"
depends on whether the shot components were written per §3 at production time, not on changing the workbench afterwards.

## 2. The film project's hook-in manifest `src/workbench.ts`

Export a `WORKBENCH` constant with this structure (the TypeScript types are in `workbench/src/cards/manifest.ts`; the project
file does not need to import them, structural compatibility is enough):

```ts
export const WORKBENCH = {
  name: 'Ink Press · AIFL promo',
  fps: 30, width: 1920, height: 1080,
  total: AIFL_TOTAL,                 // total frames of the film
  background: '#f2eee6',             // background color of Main's outermost AbsoluteFill
  revision: undefined,               // optional version number; if omitted, "is this the same version of the film" is judged by a hash of the manifest contents
  shots: [                           // shots: from/duration correspond one-to-one with <Sequence> (absolute frames)
    { id: 'morning', label: 'S1 Ink-line opener', from: 0, duration: 220, component: SceneOpen },
    { id: 'card1', label: 'Title card ①', from: 220, duration: 55,
      component: TitleCardUnit,                     // a component that takes props
      props: { text: 'All your team’s research, *one* place to go.' },  // the actual values in the film
      schema: [{ type: 'textarea', key: 'text', label: 'Copy', default: '' }],
      durationProp: 'duration',                     // inject the clip duration into this prop (so the tail fade-out follows)
      cardId: 'title-card', cardName: 'Title card' },     // the four title cards share one card
    …
  ],
  transitions: [...],                // transition layers (white flash / light bar), same structure as above
  captions: [...],                   // captions / narration bar
  overlays: [...],                   // overlay layers present throughout the film (grid / vignette)
  sfx: SFX.map(s => ({ from: s.from, duration: 90, src: `audio/${s.src}`, volume: s.volume })),
  bgm: [{ from: 0, duration: TOTAL, src: 'audio/bgm.mp3', volume: 0.34 }],
  order: ['transitions', 'captions', 'overlays'],   // z-order of the overlay layers (top → bottom), this is the default
  original: AiflMain,                // the original composition, for parity comparison
};
```

**How parameterized the example is**: the template's six scenes + title card + narration bar all export `*_DEFAULTS` (copy / font size / palette) and read them
as props with default values, and the manifest schema references the same object directly, so what you change in the property panel is the value on screen; easing / timing / camera keys are not exposed.
Scene constants in a demo (`CONFIG` / top-level `const`) can be hooked in by lifting them into `DEFAULTS + Partial<typeof DEFAULTS>` in this pattern.

**Same-source principle**: every table in the manifest is `import`ed from Main.tsx (`SHOTS` / `CAPTIONS` / `SFX` / the title-card copy table),
and a second copy must not be hand-typed. Example: `template/src/workbench.ts` + `template/src/aifl/Main.tsx`
(`AIFL_SHOTS` / `TITLE_CARDS` / `CAPTIONS` / `SFX` / `FLASH_CUTS` / `sfxDuration` are all `export`ed,
so rendering and the manifest share one set of data).

**Version criterion**: when opened with `?import=project`, the project is re-imported only if the saved `source` differs from `manifestKey(manifest)`. The key = name + total frames + `revision`;
when `revision` is not written, a hash of the manifest contents is used (timing table / label / props / unit-to-card grouping topology / component displayName / sound-effect table). Changing shot positions, copy,
sound effects or swapping a component counts as a new version; the old save is pushed onto the undo stack and ⌘Z can bring it back.

**Grouping rule**: units with the same `cardId` (or the same `component` reference) share one "film unit card",
which appears only once in the asset library and can be dragged onto the track again; `label` is the display name on the timeline (Chinese or English both work: the workbench UI defaults to English, and when displaying, Chinese labels are translated into the current UI language (English / Russian) using the dictionary in `workbench/src/i18n.ts`; if not found they are shown as is). The card id is
`proj:<kind>:<cardId|first unit id>`; when an explicit `cardId` collides with another group's first unit id (or unit ids repeat),
the later group gets a `~2` suffix and a console warning is shown. Give the unit a new id or write an explicit `cardId`, and do not rely on the suffix.

**Asset paths**: `sfx[].src` and the like are always relative to the project's `public/` (the workbench links the project's `public/*` into its own
`public/`; on Windows directories use junctions, and when a file link fails with `EPERM` it falls back to copying and records the ownership). When switching projects, only managed copies that
were not modified or replaced are deleted, real user files are kept, and a name conflict raises an error. After a copy, an updated source file requires re-running
`open.mjs <project directory>`. The `*word*` notation in caption / title-card copy is the emphasis-word DSL of the Ink Press title card (`parseWords`);
other projects can define their own DSL, and as long as the props are strings / numbers / booleans they can go in the property panel.

## 3. How to write shots when producing a new film (so it is "editable in the future")

When implementing each shot in pipeline stage 5:

1. **Context-level parameters → props (with default values)**: copy, color, font size, position, toggles, data (for multiple entries use a line-by-line
   text DSL). **Keep the rhythm lifelines constant** (pop-in duration, stagger interval, easing curve, camera path), because they determine
   the quality of the motion, and exposing them makes them easy to break. This matches talkcraft's "FIXED / open" boundary.
2. **Props of the `duration` / `dur` kind must actually be used** (the exit fade-out is computed from them), and `durationProp` must be declared in the manifest,
   so that after a clip is lengthened the fade-out moves with it instead of staying frozen at the original duration.
3. **Write the timing table only once**: the `SHOTS` in `timeline.ts` / `Main.tsx` is the single source of truth, and the SFX frame pins, caption
   table and transition points are all derived from it and `export`ed; `workbench.ts` only imports and adds component / schema.
4. **Pure functions, deterministic**: do not read `useVideoConfig().durationInFrames` to assume absolute times (the motion-lab
   family's `useT()` normalization is an exception and is handled correctly by the workbench: lengthening the clip = slowing the animation).
5. Before delivery run `npm run parity` (§5) once to confirm the break-apart is lossless.
6. **The live preview has to run smoothly**: the Player composes in real time, unlike rendering, which waits for each frame to finish rasterizing before capturing it. Procedural gradients / `backdrop-filter`
   that cover a huge plane (thousands of px square) and sit in a 3D layer like PageCam whose `zoom` changes every frame
   flicker on and off wholesale when Chrome's rasterization cannot keep up. The metal desktop in scene S3 of the Ink Press template once flickered wildly in the preview for this reason,
   while all other shots had 0 anomalies across the whole film (measured with CDP screencast, checking luminance pulses frame by frame). For purely decorative repaint content of this kind, branch on
   `getRemotionEnvironment().isRendering`: rendering uses the original effect, and the preview uses a solid color / a lighter stand-in, with geometry
   and timing unchanged (`METAL_PREVIEW` in `SceneFlyIn.tsx` is the example). Parity compares only render output, so it still holds.

Schema field types: `text` / `textarea` / `number` (min/max/step/unit) / `slider` / `color` /
`select` (options) / `boolean`, defined in `workbench/src/cards/types.ts`.

## 4. How the motion library (demos/) appears in the workbench

`scripts/gen-index.mjs` scans `demos/<category>/<card>/<component>.tsx`, and any file that exports `<component>: React.FC` (no required
props) is hooked in as a card (150 of 152 tsx files are hooked in: `ClipCardLooping` needs a real mp4 asset, and
`page-waterfall-wall/VerticalTicker` is a helper component, so both are skipped). The display name / category / one-line summary come from the gallery's `library.json` + `translations.js`,
and the preview uses `gallery/media/<style>.mp4` (run `gallery/fetch-media.sh` first to fetch it; otherwise the Player loops in real time).
Duration lookup chain: the demo's exported `*_DURATION|*_DUR` → the `NNNf` in the shot card md's "时长:" (duration) field → a
`const *DUR*` inside the file → the default 150f; the source is written to `DEMO_MODULES[].durationSource`, and once a clip is on the track it can be trimmed at any time.
All demo schemas are empty (time / layers are editable, properties are not). To tune parameters property by property, lift CONFIG into props per §3
and add `export const schema`… it is not read automatically yet, and remains a future extension point.

The workbench ships with 4 parameterized native cards: generic text, the Ink Press title card, the narration caption bar, and the warm-white flash transition
(`workbench/src/cards/inkpress/`, derived from the template components, with the motion identical word for word and copy / color / font size opened up).

## 5. Export, Studio and lossless verification

- **Export the film**: the top bar's "Export film" → the dev server launches the Remotion CLI to render the current project (`workbench/exports/`).
  Before rendering, `public/` is dereferenced and synced into `.render-public/` (the Remotion static server refuses to serve symlinks).
  `remotion.config.ts` uses the same settings as the template: jpeg frames, ANGLE GL, concurrency 4.
  The error format of the export API is `{ error: { code, details? } }`; the polling result of a failed task also contains `error`.
  `code` is one of `alreadyRunning`, `invalidProject`, `syncFailed`, `spawnFailed`, `notFound` or
  `renderFailed` (see `workbench/src/export-errors.ts`). The client translates the message into the current English / Chinese / Russian,
  keeping the original technical details; `lastLine` / `logTail` remain the raw render log.
- **Remotion Studio**: `cd workbench && npm run studio`: `Main` (paste the project JSON), `ProjImported`
  (the film just imported), `ProjOriginal` (the original composition), plus one composition per card (the schema is auto-converted to Zod, tuned in the official Inspector).
- **Lossless verification**: `npm run parity -- --frames 150,240,470,1000` renders the same frames of `ProjImported` and `ProjOriginal`
  as PNGs and compares them pixel by pixel (needs python3 + Pillow); a difference under 0.1% of pixels counts as identical. Exit code 0 means identical / 1 means differences /
  2 means no conclusion could be reached (Pillow missing, comparison not run), so it never gives a false green. Run it once after changing the manifest or the timing table in Main.tsx.

## 6. Known limits

- Clips may overlap on the same track (layering is expressed with multiple tracks); speed change is a uniform remap (no curve-based speed ramps).
- The card library (demos / native cards) is arranged at 30fps (`CARD_FPS`), while film unit cards use the fps of the film manifest (`CardDef.sourceFps`);
  when the project fps differs, dragging a card onto the track converts the duration via `clipDefaultsFor` and counter-adjusts the speed so playback speed is unchanged; media cards
  (video / audio / image, `timing: "realtime"`) only convert the duration and do not change speed. Freeze does not change `useVideoConfig().fps`,
  so if a card uses per-second timing such as `spring({fps})`, the rhythm shifts in a non-30fps project; the property panel shows a warning, and film units are unaffected
  (their frame rate matches the project). Timecodes / segment seconds / preview headroom are all counted in the project fps.
- `open.mjs` only restarts a dev server that it started itself (verified via `.dev.pid` + the process command line); if the port is
  occupied by a manually started server it exits with an error, because the `@proj` alias is fixed when vite starts and a refresh will not switch projects.
- On import, audio clips are trimmed to the total length of the film (a `<Sequence>` in the original that runs past the end of the composition was already truncated).
- Grayscale textures needed by demo cards (`textures/live/*.png`): if the project brings its own `public/textures` the project wins,
  otherwise the workbench falls back to linking `demos/_textures`; when a project texture and a demo texture share a name but differ, the demo preview gets "re-skinned".
- The project `src/` is bundled into the workbench via symlink, and `react` / `remotion` resolve to the workbench's node_modules
  (remotion 4.0.484 / React 19); if the project uses packages other than `@remotion/three`, `three`, `@remotion/motion-blur` and
  `@remotion/google-fonts`, install the same versions in `workbench/` first.
- Division of labor with the JianYing export (`jianying-export.md`): JianYing is for users who "keep editing in external editing software"; the workbench is for
  users who "make a few changes in the browser on this machine and get the film out", and it can change the parameterized properties inside a shot (JianYing can only change the speed of a whole segment).
