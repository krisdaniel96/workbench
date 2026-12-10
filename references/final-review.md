# final-review: independent final review of the finished film

The independent reviewing agent uses this checklist to verify "whether the finished film meets the production baseline of the current creation mode", and combines it with
`aesthetic-rules.md` to check visual technical quality. The reviewing agent must be in a clean context and must not take part in
production; do not give it the reasons, defenses, edit history or expected conclusions from the production process.

## Review inputs

- The latest film MP4 and the key frames of each shot;
- The creation mode: use the template directly, autonomous free creation, or co-creation;
- The product video brief and the features that must be shown;
- The requirement-to-execution decision table;
- The visual direction, brand tokens, styleframe (or the reason it was skipped) and banned styles, confirmed by the user in co-creation or recorded by the agent in autonomous free creation;
  in template mode, provide the original template structure and the actual replacement record;
- The feature-to-shot mapping;
- The Gallery card names and specific variants named by the user or recorded by the agent in the design spec;
- The matching card and `style-key` records in `gallery/api/library.json`;
- The exact demo TSX source located via the card documents;
- The matching Gallery reference previews, or key frames / a contact sheet extracted from them;
- The final storyboard, captions, page states and SFX plan;
- The selected `references/shots/*.md`;
- `aesthetic-rules.md`;
- The data compliance policy.

When an input is missing, mark it "cannot verify" and do not guess the production baseline yourself. When the index, card documents,
demo source and Gallery reference previews conflict with one another, report clearly where the conflict comes from, and do not pick one as the truth yourself.

## Checklist

### P: product goal

- P1: are the product positioning, target users and core selling points clear;
- P2: does the film put its attention on the feature priorities confirmed or recorded in the current mode;
- P3: does it contain feature claims that the project does not have, that were not confirmed, or that are easily misleading.
- P4: can the execution choices in the requirement-to-execution decision table be found landed in the storyboard, copy, page states, audio and assets;
  a fixed stereotype mapping of "audience / purpose → style" must not replace the project evidence.

### F: feature completeness

- F1: does every "must-show feature" have at least one clearly recognizable shot;
- F2: does each shot give new information, and are there repeated features or repeated taglines;
- F3: can the page states let the viewer understand the feature, rather than being merely decorative motion.

### V: visual direction

- V1: do the typography, palette, materials, corner radii, light feel and information density match the confirmed or recorded visual direction;
- V2: do the motion speed, overshoot, hold and energy curve match the confirmed or recorded motion personality;
- V3: has it deviated from the production baseline and drifted into Ink Press, cyber neon or some other unrelated style;
- V4: were banned colors, effects or brand traits used.

### S: shot cards and Gallery variants

- S1: do the shot cards in the feature mapping actually appear in the corresponding shots;
- S2: when the user names a `card-name · style-name`, do the `style-key`, the exact demo TSX and the Gallery
  reference preview point to the same variant, and does the film use that variant;
- S3: comparing the exact demo TSX and the Gallery reference preview, does it keep the recipe card / demo's motion
  grammar, key timings, easing relationships and mask timing;
- S4: does it violate the "known pitfalls / lifelines" marked on the card;
- S5: do the adapted product screenshots, coordinates and brand tokens look natural.
- S6: for styles marked "reference only, needs a custom implementation", did the user name them explicitly, with the implementation risk noted in the report;
  for styles marked "preview missing", does the film avoid claiming consistency with the motion preview.

Pixel-level identity with the Gallery preview is not required. What is checked is whether the motion grammar and key parameters are faithful, while
adjusting screenshots, coordinates, copy, brand visuals and necessary composition for the target product is allowed.

### B: storyboard consistency

- B1: do the shot order, durations and feature information match the confirmed or recorded final storyboard;
- B2: are the main action, page state, asset source, captions, transitions and SFX consistent;
- B3: is the brand wordmark hold at least 1 second, and does batch motion end with at least 0.5 seconds of stillness;
- B4: after the final storyboard was released, were key shots deleted, replaced or added without basis.

### D: data and asset safety

- D1: does it follow the real-data, fictional-data or redaction policy;
- D2: does it expose customers, individuals, secrets, internal addresses or other sensitive information;
- D3: when showing real product pages, does it use real screenshots rather than a low-quality hand-built imitation;
- D4: are the screenshot states, fonts, images and dynamic data fully loaded.
- D5: does the public demo data have a verifiable public nature; have customer, personal, internal, secret, live
  or other sensitive data been fictionalized, redacted or frozen.

### A: audio and rhythm

- A1: does the BGM fit the confirmed or recorded audio direction, and does its volume leave room for SFX and optional voiceover;
- A2: are SFX pinned to the real action key frames, with no obvious misalignment;
- A3: for strong-rhythm music, is the cut-point error no more than 3 frames;
- A4: do the ending energy peak and the riser → impact → sparkle phrase hold up (if the storyboard uses it, source sounds to match the actual actions);
- A5: do long samples (especially action samples >5s) all explicitly give `durationInFrames`, and is there any sound effect that keeps sounding after the action ends;
- A6: is each SFX actually audible in the **rendered output** (do not judge by the preview, which clamps volume to 1.0); for material recorded quietly (peak <-12dB), even at 1.0 it may still be covered by the BGM, so was it replaced / pre-normalized / given enough gain >1, with max_volume not clipping after rendering;
- A7: do UI sound effects have a real-object texture suited to the film type; if a synthesized tone / bleep / notification appears,
  is there a narrative reason for a "system notification" (sound-design §3.3).
- A8: for a film with BGM, were both a with-BGM and a without-BGM (SFX kept) version delivered,
  and do both come from the same timeline (the without-BGM version's picture and SFX are identical frame by frame to the with-BGM version);
- A9: for beat-synced / SFX-dense films, was the output audio track offset and the source peak lag measured and compensated on the finished film
  (sound-design §4.6), and do the compensation constants come with measurement records (the four elements of the render pipeline,
  the probe, the method, the date), with the source analysis values and the output offset kept in separate books (SOURCE_BEAT0
  not contaminated); does the post-render back-test error table show no systematic same-direction offset (music-beat-sync §5b).
- A10: are newly produced / replaced SFX sourced from Freesound (except sources specified by the user); does every file actually used
  have an asset page, author, exact license URL / version, a preview or original-file marker, a hash and an analysis record;
  does CC BY come with a usable attribution for publishing, and are unknown / BY-NC licenses excluded; are the records updated after processing;
  does Remotion read files saved with the project, and are measurements or popularity not passed off as an audition conclusion.

### Q: visual technical quality

Run `aesthetic-rules.md` in full. At minimum check text sharpness, composition, rounded-corner masks, 3D texture
clarity, element placement, camera shake, transition seams, cheap-looking light effects, readable duration and deterministic rendering.

## Report format

Each conclusion uses a number, and issues attach a frame number or screenshot:

```text
P1 ✓ The product positioning and core selling points are clear.
F2 ✗ Frame 340: the confirmed knowledge-graph feature does not appear in the film.
V3 ✗ Frame 420: the large amber paper texture departs from the confirmed deep-blue tech direction.
S2 ✗ Frame 515: the user chose whip-pan, but the actual implementation is flash-cut.
Q2 ✗ Frame 615: body text is blurry after the 3D push-in, see key frame f615.png.
```

At the end, list by severity the must-fix items, the suggested improvements and the items that cannot be verified. Do not replace item-by-item checking with an unsupported
"overall looks good", and do not mark everything as passed just to make the report look good.
