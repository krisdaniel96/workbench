# pipeline: the eight-stage production pipeline

Eight stages, so that directional questions never enter the expensive shot-by-shot stages.
The empirical details come from retrospectives on several delivered promo films (the template film is in `template/`).

## Contents

- Stage 0: product understanding and execution constraints
- Stage 1: visual direction and styleframe
- Stage 2: feature-to-shot mapping
- Stage 3: storyboard and production release
- Stage 4: final asset capture
- Stage 5: shot-by-shot implementation
- Stage 6: sound design
- Stage 7: independent final review and delivery

This file is the complete pipeline for **autonomous free creation**: the judgments of stages 0–3 are made
and recorded by the agent on its own from the project content, without waiting for user confirmation at each stage, and then it proceeds continuously through stages 4–7. The user's
stated purpose, audience, features, aspect ratio, audio or data requirements are all hard constraints.

Using the Ink Press template directly does not enter this pipeline; follow the original replacement flow in `template/TEMPLATE.md`. When the template document
refers to stage 4, it borrows only the asset capture method from it.

**When co-creation enters this file from `guided-free-creation.md`, do not rerun from the start.** That flow
has already completed and confirmed stages 0–3; continue directly from stage 4, final asset capture, without re-asking or redesigning.

Two execution principles (lessons from real practice already absorbed):

1. **The final design spec and the storyboard together constitute production release.** The storyboard table lives in the design spec
   (four columns `| # | Time | Shot | Key motion |`); confirming the release does not reopen business or creative questions that are already confirmed,
   and only fills in the open items needed for implementation.
2. **Acceptance runs through the whole process; it is not the last stage.** Each shot task ends with an `npx remotion still`
   still-frame visual check (artifacts archived by version in `out/qa/`), and the full film is re-rendered after each round of feedback changes.
   Stage 7 only upgrades this running routine into a formal self-check report against aesthetic-rules.md.

A note on flexible ordering: the styleframe may first use HTML and a small amount of safe pre-check assets; what matters is that **before shot-by-shot
implementation starts, the final assets must be captured according to the finalized storyboard**. If an asset direction error is only exposed after the shot-by-shot stage,
the whole set of scenes is scrapped.

---

## Stage 0: product understanding and execution constraints

Before writing video code or capturing final assets, do a read-only inspection of the project's positioning, main features, page states, visual
tokens, startup method and data risks. Based on the project evidence and the user's existing description, produce a product brief and a requirement-to-execution
decision table, making clear how the purpose, audience, core selling points, must-show features, duration / aspect ratio / language, audio and
data policy actually affect this film.

In autonomous free creation, the agent makes dynamic judgments on missing items and writes them into the design spec, without pausing to ask the user to confirm.
When the user has specified BGM, first analyze the rhythm per `references/music-beat-sync.md`; when not specified, the agent
picks it in stage 6 based on the product and the publishing context. Public demo data may be used once its public nature is confirmed; customer,
personal, internal, secret, live or other sensitive data must always first be fictionalized, redacted or frozen.

**Output**: the product brief; the requirement-to-execution decision table; clear data and audio constraints.

---

## Stage 1: visual direction and styleframe

**Goal**: lock the film's overall palette, typography, light feel and camera temperament with the cheapest artifacts,
so that every directional argument happens before the first line of Remotion code is written.

**What to do**:

1. Based on the current project, generate up to 3 text directions. Each direction comes with a set of **motion personality tokens**
   (see the "brand → motion parameters" table below for how to derive them), but do not make Ink Press a fixed option.
2. The agent chooses the most suitable direction on its own from the product visuals, purpose and audience, and writes the choice and trade-offs into the
   design spec; it does not pause to wait for the user to choose.
3. For the chosen direction, **do not render video and do not write Remotion code**; write a pure HTML/CSS
   styleframe page containing 2–3 static 1920×1080 key frames.
4. Verify typography, palette, materials, composition, light feel and information density with Playwright/Puppeteer screenshots;
   easing and camera speed are still judged from tokens, Gallery previews or short motion tests. If strict brand guidelines
   or an explicit reference film already exist, the styleframe may be skipped after recording the reason.
5. If the user gave a reference film: after downloading, extract frames with ffmpeg (`select=eq(n,…)` for ~100 frames,
   `tile=4x5` to build a contact sheet) and do a motion breakdown of each animation / transition / effect,
   writing it as a three-column table "technique | how the reference film does it | trade-off" into the design spec. **Adapt selectively,
   do not force-fit.** Image references work the same way: they describe the feel of "one kind of shot",
   not a style order for the whole film.

**Deriving motion parameters from the brand**. Do not pick easing / duration by feel; first place the brand on two axes,
then start from the nearest preset:

- **Energy axis**: low (calm / premium / institutional) ↔ high (sports / startup / entertainment),
  which determines duration, overshoot and squash amplitude;
- **Tone axis**: serious (finance / medical / enterprise) ↔ playful (consumer / social / kids),
  which determines how straight or curved the paths are and how many secondary actions there are. The product's visuals are themselves evidence (sharp geometry → engineered feel,
  rounded corners + bright colors → soft and playful); brand words stated by the user override visual inference.

| Preset (category) | Main duration @30fps | Entrance easing | Overshoot | squash |
|---|---|---|---|---|
| Professional trust (fintech / enterprise / B2B) | ~21f | bezier(0,0,0.2,1) | 1.0, no bounce | 0 |
| Refined premium (luxury / fashion) | ~48f | bezier(0.4,0,0.6,1) | ≤1.02 | 0 |
| Energetic bold (sports / games / startup) | ~18f | bezier(0.16,1,0.3,1) | 1.12 | 0.25 |
| Lively delightful (consumer / social) | ~27f | bezier(0.34,1.56,0.64,1) | 1.08 | 0.18 |
| Calm caring (health / education) | ~42f | symmetric ease-in-out | 1.0 | ≤0.04 |
| Warm friendly (small business / community) | ~26f | bezier(0.25,0.46,0.45,0.94) | 1.04 | 0.08 |

Usage: pick a preset → fine-tune along the two axes → write the tokens into the design spec. Two self-checks:
① describe the film's motion in three words: do they match the brand words? ② one set of tokens must govern
entrances / transitions / hold rhythm all at once; one brand has one motion voice, and mixing two sets reads as a patchwork.
Note that when a preset value conflicts with a hard precedent in the library, the precedent wins: where a landing must bounce, y1 must be >1,
and "professional trust does not bounce" refers to fade-in / slide-type moves that have no landing metaphor.

**Output**: a styleframe for the chosen direction; palette / typography / light tokens + motion personality tokens;
(when there is a reference film) a motion breakdown table.

**Common pitfalls**:

- Using a rendered video for the style proposal: too expensive, and the psychological cost of changing direction is high too. Static frames are enough to set the tone.
- Applying a reference-driven style move globally in one stroke: stylized camera angles are decided shot by shot (information-dense
  list / stack shots read better head-on).

---

## Stage 2: feature-to-shot mapping

**Goal**: choose a suitable motion grammar for each must-show feature, without writing the full storyboard ahead of time at this stage.

**What to do**:

1. **First list the product's features and map each one to a shot.** Missing a core feature means rework;
   one animation technique (fly-in / stack / page flip) is the hero only once in the whole film, and homogeneity is a rework signal.
2. Scan the frontmatter of all cards in `references/shots/`, and choose a first-choice and an alternate card for each feature according to its purpose, energy, suggested duration,
   limits and required page state; the agent decides on its own and records the basis.
3. Read the selected cards in full and locate the exact demo source via "Reference implementation". When there is no suitable card, a new one may be written,
   but the scope and verification risk must be stated in the design spec.

**Output**: the feature-to-shot mapping table; selected card names, variants, demo source and reference preview locations.

---

## Stage 3: storyboard and production release

**Goal**: arrange the finalized feature-to-shot mapping into a full shot sequence with an energy curve, and turn it into a frame-level
implementation plan. In autonomous free creation the agent releases it itself and does not pause to wait for confirmation.

**What to do**:

1. First check `references/sequences/` for an applicable segment template; if there is one, follow its fill-in flow to allocate slots
   and the frame budget, then arrange the mapped shots as low-energy opener → feature segments alternating with breathing spots → high-energy finish.
2. **When a BGM has been specified**: first produce a music structure table (full-energy start point / breakdown beat numbers,
   see music-beat-sync.md §2), anchor all shot boundaries to beat numbers, and give the strongest hits to
   the 2–3 big slams of the whole film; the breakdown section is naturally the brand's breathing spot.
3. Write the complete storyboard table: shot order, duration, feature information, concrete page state, shot card and variant, main action,
   asset source, captions, transitions and SFX. Each shot tells only one main motion idea.
4. When laying out the timeline **reserve a hold / rest frame budget**: hold the brand wordmark ≥1s (30f) once it lands,
   leave 0.5s of stillness at the end of batch motion, and give the opening subject action ≥3s. Rhythm rework is one-directional:
   too fast always gets reworked, while slowing down has never been rejected.
5. After the agent checks that the storyboard is consistent with the product brief, requirement decisions, visual direction and shot mapping, it releases it on its own,
   and translates the storyboard into a frame-level timeline in the implementation plan:
   `| shot | from | duration | content |` (for beat-synced films from/to are all expressed with `beatF(n)`),
   and assigns each shot a source file and acceptance frame numbers.

**Output**: the design spec (including style tokens + motion breakdown + storyboard table);
the frame-level timeline.

**Common pitfalls**:

- Arranging shots by feel without checking the feature list: core features get missed and animation techniques become homogeneous, and both mean rework.
- Greedy openers: keep opening information focused and minimal, with one hero and one complete action arc.
- A duration budget with no breathing room: if motion fills every frame, adding hold shot by shot later means moving frames across the whole film.

---

## Stage 4: final asset capture

**Precondition**: the final design spec and storyboard have been released. Co-creation treats user confirmation as the release; autonomous
free creation treats the agent finishing the consistency check and recording it as the release. The few safe
screenshots taken earlier for the styleframe can only serve as direction validation and must not directly replace the final assets.

**Goal**: strictly follow the final storyboard to get all the real page assets that every shot needs, including full-page textures, element
slices and the coordinate table, to lay the foundation for 2.5D camera moves and page-space animation.

**What to do**:

1. Start the product's local dev server (for a desktop product use a window screenshot tool, which likewise produces the three-piece set).
2. Copy `assets/scripts/capture-template.mjs` into the project, change BASE_URL and the selectors,
   and run it once to produce the three-piece set:
   - **Full-page 2x screenshot**: viewport 1920×1080, `deviceScaleFactor: 2`; before the screenshot,
     `document.fonts.ready` + 600ms settle, and for live-syncing pages wait another 1.5–2s.
   - **Per-element cutout**: capture element by element with semantic selectors; floating pieces use a transparent background, and for shots that need
     "a card flying onto an empty board" also capture an empty backplate.
   - **layout.json**: records each element's `{x,y,w,h}` bbox in the full-page coordinate system and each page's
     `pageH`, for direct use as fly-in target positions, mask positions and entrance regions.
3. Support incremental re-capture per page / per element. Live data sources are first frozen, fictionalized or redacted according to the stage 0 data policy,
   and only then does final capture proceed.

**Output**: full-page images, element slices and empty backplates in `public/textures/`; `layout.json`;
a re-runnable capture script.

**Common pitfalls**:

- Doing a full capture before the storyboard is released: the page states and asset scope are not yet settled, causing repeated capture.
- Rebuilding an existing page as hand-written HTML: reproduction defaults to real screenshots; hand-built UI is used only for non-reproduction scenes.
- Not locking live data sources, or capturing only the full page without recording layout coordinates.

---

## Stage 5: shot-by-shot implementation

**Precondition**: a runnable Remotion project must already exist (30fps, 1920×1080, with `src/index.ts`
registering the Composition; a new project can be initialized with `npx create-video@latest` and then the
`assets/lib/` components copied in; on the template route start directly from `template/`).

**Goal**: land shots one by one according to the frame-level timeline, with each shot proving its own quality when done.
Acceptance starts at this stage and is not left to the end.

**What to do**:

1. **For each shot, resolve first and read three times** (a hard rule, never skipped): validate the card name and `style-key` with
   `gallery/api/library.json` → read the full matching recipe card →
   locate and read the full exact demo TSX through the card's "Reference implementation" → copy the matching `assets/lib/`
   components into the project. Also save the Gallery reference preview path of that style, for implementation comparison and the final review.
   Styles marked "reference only, needs a custom implementation" are not recommended by default and may be implemented only after the user names them explicitly,
   with the risk noted; styles marked "preview missing" must not be claimed as reproduced from a motion preview.
   The demo code is the truth of the tuned parameters (easing, timing ratios,
   mask-removal timing and how to avoid the known pitfalls are all in it). Adaptive changes for the target product are allowed,
   but parameters marked "known pitfalls / lifelines" on the recipe card must not be downgraded: the quality bar only goes up, never down.
   Writing a new one from the card name and your own understanding means throwing away all the accumulated tuning, and the measured texture comes out a notch worse.
2. **PageCam is the foundation of every "real page" shot**: a full-page texture + keyframed 2.5D camera +
   page-space overlay, with children positioned in page CSS px and sharing the layout.json coordinate system.
3. **Still-frame acceptance (the highest-frequency action)**: in the plan, fix 2 acceptance frame numbers for each shot,
   and when it is done run `npx remotion still src/index.ts <Comp> out/qa/<name>.png
   --frame=<N>`, then visually check composition / glitches / text sharpness yourself before it counts as finished.
   Archive the still outputs by iteration version in `out/qa/`, so that when the user pastes a frame as feedback it can be matched directly.
4. **Render the full film after every round of changes**: `npx remotion render src/index.ts <Comp>
   out/promo.mp4`, then use `ffmpeg -i out/promo.mp4 -vf "select=eq(n,…)"`
   to extract key frames from the film and review them. The actual form is "still the frames of whichever shot you changed,
   then re-render the full film", and the cost is acceptable and it rules out seam surprises.
5. Keep small tools ready for pixel-level self-checks: crop and zoom to check text sharpness (crop), pixel diff between two frames,
   and measure element bboxes against the composition.
6. **The iron rule of deterministic rendering**: no `Date.now()` / `Math.random()` / argument-less `new Date()`.
   All pseudo-randomness uses a fixed seed (mulberry32 / a hash function, with the seed derived from the index),
   guaranteeing frame-by-frame reproducibility and zero jitter between renders.
7. Check yourself against `references/aesthetic-rules.md` as you go (do not wait for stage 7):
   easing for a landing that must bounce needs y1 >1, glow effects are clipped into rounded corners, and when text blurs under 3D, first check
   the rasterization path (CSS `zoom` for layout-level magnification rather than transform scale) instead of tuning DoF.
8. For user feedback with an ambiguous referent ("the first title"), confirm the target before acting; if a change goes wrong, revert the whole
   commit and start over rather than patching on the wrong version. Each change is its own commit
   so it can be rolled back cleanly.
9. **Leave an interface for the post-delivery Motion Workbench** (`references/workbench.md` §2–3): write the timing table only once
   (`SHOTS` is the single source of truth, and the caption table / SFX frame pins / transition points are derived from it and `export`ed); expose a shot's context-level
   parameters (copy / color / font size / position) as props with default values, and keep the rhythm lifelines constant;
   in `src/workbench.ts` import these tables and add `component` / `props` / `schema` for each unit.
   The template route already includes it (`template/src/workbench.ts`); for free creation add it once the timeline is finalized,
   and before delivery run `cd workbench && npm run parity` to prove the break-apart is lossless.

**Output**: per-shot commits; the `out/qa/` still-frame archive; a full-film rendered mp4 for each round; the `src/workbench.ts` manifest.

**Stage output**: the full-film rendered video (one version per iteration) + key still frames. Autonomous free creation does not pause for confirmation because of this output;
user feedback, when given on their own initiative, is taken into the next round.
The user may give feedback by "capturing a frame from the film and pasting the image", and both sides review based on the frame.

**Common pitfalls**:

- Handing the first check to the user: you must extract frames and watch the film yourself before delivery; a problem like "the shot angle is bad
  and there is a small jitter" should not be discovered by the user.
- Skipping the demo code and writing from scratch: the parameters were tuned through several rounds of real rulings,
  so a newly written version almost certainly steps on the known pitfalls again.
- Product promos do not add handheld shake by default; camera noise is used only when a documentary feel is explicitly wanted.
- Decorative glint / bloom sprayed across many elements: batch elements enter through the motion itself. A single high-quality light effect can work,
  while spraying it across many looks cheap.
- Blurry text under a 3D push-in: the root cause is the texture source resolution / rasterization path, so first check the asset chain
  (2x texture + CSS zoom + separate 4x captures of key elements) before touching the camera and depth of field.
- Fly-in animation ends hanging in the air: elements must land in a real slot of the page layout (embedded, seated, lined up into the scroll flow);
  floating above the page without landing looks fake.

---

## Stage 6: sound design

**Goal**: BGM sets the film's energy skeleton, and SFX are pinned beat by beat to the key frames of the motion,
with timbres that fit the "product promo" film type rather than UI-event semantics.

**Precondition (the most expensive ordering lesson)**: **start only after the picture timeline is locked.**
Every time the picture moves, the whole frame-pin table has to be re-aligned. If the picture really did change again, the closing action always
includes "re-align every SFX frame number in the table", and audio-video misalignment is a must-check item.

**What to do** (details and precedents are in `references/sound-design.md`):

1. Read `references/sound-design.md` and `references/sfx-sourcing.md`, and search Freesound for SFX according to the storyboard's
   actions, materials, durations and timbres. A new project does not pick sounds from the template or a shared local library.
   CC0 by default, with CC BY optional when attribution is allowed; relevance and sound-source match come first, and download counts / number of ratings are only secondary.
2. Download with `assets/scripts/sfx-source.py get` into the project's `public/audio/sfx/`, check the license on the detail page,
   and save `audio-manifest.json` and `FREESOUND-CREDITS.md`. What the script downloads is an MP3 preview,
   not to be treated as the original lossless audio; for original-quality requirements, obtain it via the flow supported by the asset page and re-measure.
3. **BGM**: if specified, reuse the earlier rhythm analysis; if not, choose it together with the product direction, and the
   alternatives in `assets/audio/bgm/` can be used. Candidates must be laid under the film and auditioned, and the volume is set by measurement to leave room for SFX / voiceover.
   BGM is controlled independently by the `bgm` inputProp, and the same timeline delivers a with-BGM and a without-BGM (SFX kept) version.
4. Judge timbre by the film type and the actual sound source: whoosh for camera moves, impact for landings, riser for build-up, sparkle for light effects,
   transition for transitions; clicks / switches / shattering need Foley. Synthesized feedback beeps are used only when there is a clear narrative reason.
5. **A central SFX table + relative frame pinning**: `{ from, src, volume }[]`, with each entry annotated with its action,
   `from` using `SHOTS.x.from + offset` or `beatF(n)`, and never bare absolute frame numbers;
   subtract the source's peak and the output track offset per sound-design §4.6. Remotion uses the fixed files inside the project.
6. The analysis records from download time are used to decide the playback window, gain and candidate peaks. For action samples >5s give
   `durationInFrames` explicitly, lay ambient sound in by section, and keep the natural tail on impact reverb. After processing, re-analyze and update the
   file hash and the modification record; a 10ms energy peak is not LUFS / true peak, and does not automatically equal the semantic landing point.
7. Avoid a machine-gun feel in rapid-fire hits: alternate different samples, decrease volume, let the spacing follow the animation's acceleration, and merge dense passages into a swoosh.
   For films with strong drum hits, only give SFX to actions unique to the picture, and leave the accents to the few peaks in the storyboard.
8. Audition and check peaks in the context of the film, confirming the Foley is audible, does not clip, and does not cover required voice.
   Metadata and measurements cannot stand in for an audition conclusion; when a candidate has not yet been auditioned, record that honestly.
9. If the storyboard uses the three-beat ending phrase, use Freesound's riser → impact → sparkle fitted to the actual actions,
   without copying the template's sound source names / frame numbers. When a download fails, do not silently substitute the old library; retry only the failed items according to the results.

**Output**: the full film with sound; the SFX relative frame-pin table; fixed audio inside the project, the source and license manifest, the attribution file and the analysis records.
Attribution for CC BY material ships with the delivery and goes into the description or the film credits when published.

**Stage output**: the full-film render with sound. Autonomous free creation continues into the final review without pausing for confirmation.

**Common pitfalls**:

- Pinning sounds precisely before the picture is locked, so later changes miss the SFX recheck.
- Picking a mismatched sound source by download count alone, or treating a synthesized beep as real UI Foley.
- Not setting a playback window for long samples, or copying the gain while ignoring the material's own peak.
- Treating an MP3 preview as original lossless audio, keeping only a search tag for the license, or leaving the CC BY attribution only inside the project.
- Referencing remote URLs directly in the render timeline, so network changes make the film non-reproducible.

---

## Stage 7: acceptance

**Goal**: upgrade the self-checks of stills / full film that ran through the process into one formal full-film review pass,
while verifying that the film faithfully executes the confirmed or recorded product brief, requirement-to-execution decision table, visual direction, shot mapping and storyboard of the current mode,
produce a report item by item against the final review and the aesthetic rules, and then do the final render and deliver.

**What to do**:

1. Render the latest full film and extract all key frames with ffmpeg (at least three per shot: mid-entrance,
   action peak, and after settling). A film with BGM gets two versions rendered here: the with-BGM version
   and the without-BGM version (SFX kept). The without-BGM version is rendered from the same timeline via the `bgm` inputProp reserved in stage 6:
   write a `props-nobgm.json` (content `{"bgm":false}`)
   and then `npx remotion render … --props=props-nobgm.json` (reliable across platforms;
   on macOS/Linux you can also inline `--props='{"bgm":false}'`, but the Windows shell strips the double quotes of inline JSON,
   so it must go through a file). Do not create a separate project and do not use ffmpeg to pull the track in post.
   Name them distinctly (e.g. `promo.mp4` / `promo-nobgm.mp4`).
2. **Independent final review (mandatory)**: dispatch a clean-context subagent for a third-party review.
   Do not give it any defenses from the production process, edit history or hints that it "should pass"; provide only: the latest film
   (both versions for a film with BGM, for the A8 check),
   the extracted key frames, the creation mode, the product brief, the requirement-to-execution decision table, the confirmed or recorded visual direction / tokens, the styleframe or the reason it was skipped,
   the feature-to-shot mapping,
   Gallery card names and the specific variants, the matching records in `library.json`, the exact
   demo TSX located via the card documents, the Gallery reference previews or key frames extracted from them, the final storyboard, the selected shot cards,
   `references/final-review.md` and `references/aesthetic-rules.md`.
3. The reviewing agent checks, per `final-review.md`, the product goal, feature completeness, visual direction consistency,
   shot card / variant fidelity, storyboard consistency, data safety, audio-video sync and visual technical quality. It goes shot by shot,
   watching frames and the film, and gives conclusions like "F2 ✗ (the confirmed knowledge-graph feature is missing at frame 340)" or
   "Q2 ✗ (text is blurry at frame 615)", with every issue attaching a frame number / screenshot that can be re-checked.
   Adapting a shot card is not required to be pixel-identical to the Gallery preview, but it must keep the motion grammar, key timings,
   known-pitfall / lifeline parameters and the specific variant the user named.
4. Content-level self-check: for each shot ask "what new information does it give"; delete repeated shots / repeated taglines;
   rewrite the copy against the final picture, and even pure-animation segments need a narration caption, leaving no mute segments.
5. Final audio-video alignment check: replay every SFX against its frame to confirm no misalignment (if the timeline was
   changed after stage 6, re-align first and then verify). For beat-synced films, do the post-render back-test per music-beat-sync.md §5;
   it passes only when all cut-point errors are ≤3f.
6. The fixes from the review report go back into a small loop through stage 3 / 5 / 6: plan or storyboard deviations go back to stage 3, picture implementation
   problems to stage 5, and sound problems to stage 6; the final render happens only after the checklist passes.
   The final render repeats the two-version render of step 1: a film with BGM is delivered with a with-BGM and a without-BGM version,
   and the without-BGM version lets the user add their own music or a platform soundtrack in post.

**Output**: the independent review report (final-review + aesthetic-rules checklist + frame-number evidence)
+ the final-rendered film (with-BGM and without-BGM versions).

**Deliverables**: the review report + both versions of the film (with BGM + without BGM).

After delivery, first proactively open the Motion Workbench with `node workbench/scripts/open.mjs <project directory>` (the browser automatically
splits the film into multiple tracks, and the user can fine-tune it visually and export directly; see `references/workbench.md`), then at the very end mention
three things in order 1-2-3: ① when publishing, recommend (not required) mentioning the
skill author in the bio (with links for all three platform accounts); ② invite them to put the film on the showcase page (in everyday language,
and they can leave their own accounts); ③ a JianYing project file can be exported (if needed, read
`references/jianying-export.md` and execute). The exact wording and account links for each item are in the "Delivery wrap-up" of `SKILL.md`.

**Common pitfalls**:

- Treating acceptance as "something done only at the end": this stage is only the wrap-up. If the first five stages skipped still-frame self-checks,
  the volume of issues piled up here would make the checklist meaningless. Acceptance running through the whole process is the fixed practice.
- A self-check report that degenerates into "all ✓": users read every word on the screen and capture frames to compare themselves,
  so every conclusion in the report should attach a frame number / screenshot that can be re-checked.
- The production agent writing its own review report: confirmation bias is unavoidable, and an independent subagent review
  cannot be omitted.
- Checking only "does it look good" and not "does it meet the production baseline of the current mode": a missed feature, drift in visual direction,
  a wrongly used shot variant and unconfirmed data all count as final review failures.
