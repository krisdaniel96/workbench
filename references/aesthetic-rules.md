# Aesthetic rules (precedent-based)

Source: precedents distilled from rework on several real promo films (the film template is in `template/`).

**How to use**:
- Each rule = a rule (one actionable sentence) + a precedent (the user's own words / how the rework went) + a self-check question; none of the three may be missing.
- When pipeline.md stage 7 does acceptance it **goes through every rule one by one** and outputs a self-check report, in the form `number ✓` or `number ✗(location)` (location = shot name / frame number).
- A rule may be violated knowingly (when the style needs it), but each violation must be written into that project's documentation (which rule was violated and why).
- Numbering: R (rhythm) / Q (texture · camera · composition) / S (sound) / C (copy) / P (process). Once published a number is never renumbered, and new items are only appended.

## Contents

- Rhythm (R)
- Texture, camera and composition (Q)
- Sound (S)
- Copy (C)
- Process (P)

---

## Rhythm (R)

### R1. Key information must breathe after it lands; hold the brand wordmark for a full 1 second
Rule: after an information-carrying element (title card / number / overview of the grid) lands, hold still ≥1s before cutting; give the breathing pause first to brand memory points (the moment the wordmark lands), not to ordinary content cards.
Precedent: the user: "after the first title is typed out, stay for one second", "not the first title card, I mean the animation where AI field lab appears at the beginning and the end, extend its hold by 1 second after it appears". The pause was first put on the wrong object and reverted before redoing; the settled version is that the wordmark at the opening and at the ending each hold a full 1 second.
Self-check: does every "picture the viewer should remember" have a full still moment? Does the pause go to the brand / key information, or was it handed to an ordinary element at random?

### R2. A sense of speed comes from acceleration, not constant fast speed; group motion carries a physical metaphor, and the finish leaves a 0.5s pause
Rule: fly-ins / scrolls always use nonlinear easing + uneven staggering, because constant-speed motion reads as a cheap slide deck; for many elements of the same kind entering, use a "faster and faster" hard-acceleration cadence, ideally tied to a physical metaphor (such as dealing cards from a deck), and after the board is full hold still 0.5s before the next beat.
Precedent: the user: "when the cards keep stacking downward, it should get faster and faster, and the scroll speed should also get faster and faster, with a 0.5 second pause at the end", "the final speed is not fast enough either... the cards fly to their positions automatically in order, seating faster and faster". It was first made as an accelerating scroll + a 0.5s pause, then changed to a deal-style hard acceleration: the abstract flood did not converge in five rounds, and swapping in the dealing metaphor passed in one round.
Self-check: is any element moving in a constant-speed straight line? Does the batch entrance get faster and faster, and is there a still breath at the end?

### R3. Slow rather than fast: slow the first draft down a notch by default, the main action arc ≥3s, and interaction demos at real human operating speed
Rule: the opening main action (focus → hover → seat, one complete arc) takes at least 3 seconds; simulated real interactions (typing, filtering, clicking) go at the speed a person really operates, so the viewer can follow along and do it once; when laying out the timeline reserve a hold / rest frame budget, since the first version is almost always too fast.
Precedent: six independent pieces of feedback across the whole film all pointed to "slow down / linger", and not once did the opposite feedback of "too slow" come. The user: "the first shot is still too fast, slow it down to 3 seconds", "the process of entering the search box to type and then filtering out the cards is too fast, slow it down a bit". The opening was slowed several times down to a 3s macro opening, and the interaction segment was changed to an unhurried type-and-filter.
Self-check: watch each shot as if for the first time: what could not be seen clearly? Could you follow the interaction segment and operate along with it yourself?

### R4. Beat-locking constrains timing, not amplitude: full-frame beat impacts ≤3 in the whole film, and by default only the element layer moves
Rule: for a strong-rhythm BGM film, "cut points land on the beat" does not mean "hit the picture on every beat". An impact that acts on the whole frame / camera layer (whole-frame scale pump / screen shake / flash frame / negative frame) is managed like a big slam: ≤3 in the whole film, pinned to the strongest-hit list of music-beat-sync §2b, with adjacent ones ≥16 beats apart; all other beat motion acts only on the hero element layer; beat-pump types hit consecutively at most 4 beats at a time and at most once in the whole film. The kick hit table is a candidate pool, not a trigger. **The counting unit is one use of a technique / set-piece, not the number of internal sub-events**: one application of one card (a paparazzi triple flash, a trailer-bumper triple cut) counts as one slot, and the card's own annotated burst structure and the whole-film count limit still apply, and are not counted frame by frame again because of this rule.
Precedent: user feedback (2026-08-22): "if music is given, the shots shake with the rhythm, which hurts the viewing experience". The root cause was executing music-beat-sync's kick → impact mapping as a whole-frame pump on every beat: strong-drum tracks have a kick on almost every beat, so getting "hit" on every beat stacked on the camera layer becomes picture shake at the beat frequency. It is in the same family as Q3: Q3 bans noise-type shake (handheld), and this rule bans beat-type shake.
Self-check: pick any 8 consecutive beats in a high-energy section and replay frame by frame: does the whole-frame scale / offset pulse on every beat? Count the impacts on the whole frame / camera layer across the film: more than 3? Does each one match the strongest-hit list?

---

## Texture, camera and composition (Q)

### Q1. Reproducing an existing page must use real screenshots; hand-built UI is limited to non-reproduction scenes whose quality / expression meet the bar; data is handled by risk policy
Rule: for any shot that shows a product's existing page, step one is to capture the real page with a headless browser (full-page texture + element-level cutouts + a coordinate json), and not to hand-build a simulated texture imitation; non-reproduction scenes (abstract openers / brand segments / standalone showcase components that do not exist on the page) may use hand-built UI, but quality (publication-grade texture, against the Q10 standard) and clarity of expression (the viewer sees at a glance what it is) are hard gates, and if they are not met go back to the screenshot route. Public demo data may be kept only after the product brief explicitly confirms it; customer, personal, internal, secret, live or other sensitive content must first be fictionalized, redacted or frozen. This policy applies equally to hand-built material.
Precedent: the user: "what I want is to use the real page and then add animation", "do not use real data, make a fake one, and do not mention customer names". It was rebuilt using the real dashboard page, and the hand-built texture imitation made over the previous afternoon was scrapped in full. Revision (2026-07-13, user ruling): "it does not all have to come from real page screenshots, you can hand-build UI components, you just have to guarantee the quality and clarity of expression", so the precedent's constraint narrowed to "do not hand-build imitations of existing pages".
Self-check: for each piece of UI material: is it imitating an existing page? If so it must come from a screenshot; can the texture and expression of a hand-built piece pass Q10-level scrutiny? Does the source data meet the confirmed data policy, and does it contain no unauthorized customer, personal, internal or secret information?

### Q2. Under 3D perspective, UI textures are rasterized at native size and then scaled down; for blurry text, first check the texture resolution chain
Rule: UI textures in a 3D scene are rasterized natively at 2–4 times the display size and downsampled in 3D (magnification goes through layout-level CSS zoom, not transform scale); for blurry text first check the rasterization path, not the camera / DoF.
Precedent: the user hit it three rounds in a row: "the card clearly became blurry", "still not sharp enough... there are pixelated blocks", "the text sharpness of the first shot is still not solved". Tuning DoF first only treated the symptom and did nothing; switching to native-size rasterization got real 4x sharpness, and finally extending CSS zoom to all 3D page layers fixed it at the root.
Self-check: capture frame by frame of zoom / perspective shots and look at the text edges: any pixel blocks? Is the texture source resolution ≥ 2 times the display size?

Technique detail (the former hires-rasterize-3d-text technique card is distilled here, reference implementation template/src/aifl/live/PageCam.tsx):
- **Root cause**: Chromium rasterizes a 3D compositing layer at the 1920 layout width and then scales it up on the GPU; content that is downsampled first and magnified afterwards is necessarily blurry, regardless of camera / depth-of-field parameters.
- **Fix**: do the magnification not with `transform: scale(zoom)` but with the CSS `zoom` property (layout-level scaling), so Chromium rasterizes at the magnified device size and downsamples from a high-resolution source. Coordinates must be converted as `Tx = 960/zoom − cx` to keep the framing identical to flat mode (PageCam.tsx:100-114 has the full derivation); forgetting the conversion shifts the focal point.
- **Companions**: full-page 2x (deviceScaleFactor: 2), hero elements captured separately at 4x element level, and a 6f cross-fade during the push-in to cover the low-magnification page texture (if the fade is too long you see two misaligned layers).
- **Troubleshooting order**: blurry text → first check the texture source resolution chain (capture scale → rasterization path → scaling method), and only last consider the camera. DoF is only for atmosphere and is never the fix for sharpness (proven ineffective). For verification, crop and enlarge frame-by-frame captures to look at the text edges; a thumbnail seen by eye will not reveal it.

### Q3. Keep the camera steady: product promos do not add handheld shake by default
Rule: bright-scene UI promos ban handheld shake; camera noise is used only in dark atmosphere films that explicitly want a documentary feel, at a very small value, and rendered frames must be self-checked to confirm there is no unintended shake.
Precedent: the user: "the shot angle is very bad, and there is a small shake, I don't know why". After removing the handheld shake and recomposing, there were zero shake complaints; another dark atmosphere film kept shake=0.02 and drew no complaint, which marks the applicable boundary (an inferred boundary).
Self-check: watch the rendered frames shot by shot: is there any camera shake without a narrative intent?

### Q4. Highlight / sweep-light effects: better too few than too many, never sprayed across many, at most once for the hero per shot, and clipped into the rounded-corner boundary
Rule: glint / bloom-sweep effects are not applied to many elements at once: batch elements enter through the motion itself and not by glowing one by one; any light effect kept must be clipped by the carrying element's border-radius / overflow, since light spilling past rounded corners is a typical source of a cheap look. The light-effect technique itself is not banned: a single, hero-only sheen / bloom with solid implementation quality is fine, and after making it ask yourself "does it look good" against the rendered frames before handing it in.
Precedent: the user vetoed it twice: "there is no need for every card to flash", "cancel the bloom sweep when the card appears, it does not look good". Accordingly the per-card glint was removed, the bloom sweep taken out, and the chip highlight sweep clipped inside the rounded-corner boundary. Clarification (2026-07-13, user): the veto was aimed at "the implemented version does not look good", and "does not mean this technical route / effect type is not feasible". The ban on spraying and the rounded-corner clipping stay unchanged, but bloom / sweep techniques may be retried with a higher implementation standard.
Self-check: count the glint / sweep occurrences in the whole film: any more than "once for the hero element"? Is every light effect clipped by the rounded corners? For each light effect kept, did you watch it at normal speed and find it good-looking yourself?

### Q5. Give the opening a single hero: one subject + one complete action arc beats a group dance
Rule: opening information should be minimal and focused: one hero element, one complete arc (spotlight → push in → hover → outline light → seat back); multiple elements dancing together cannot carry a first impression.
Precedent: the user: "the first shot only needs to focus on one card and give it more texture". The opening was torn down six times in one night, and after the single-card structure was set the structure was not touched again until the final film.
Self-check: how many things in the opening shot are "meant for the viewer to look at"? Is the hero's action arc complete (start-develop-land)?

### Q6. The camera angle serves readability: head-on for information-dense shots, side-horizontal for text close-ups, and stylized tilts verified shot by shot
Rule: stylized camera angles are decided shot by shot: narrative / emotional shots may tilt, while information-dense shots such as lists / stacks stay head-on; close-ups of cards with text use a side-horizontal angle, avoiding steep low / high angles that break text readability; applying one camera style globally in one stroke is forbidden.
Precedent: tilting the whole film uniformly was rejected by the user, "it was not done well... the change to the content list page (the paper list in the template film) is also bad, roll it back", and the list page was immediately reverted to head-on on its own; the user: "focus on a card... shoot from the left side, not from below", changed to a left-side hero camera.
Self-check: for each tilted-camera shot: what is the reason for the tilt? Can the text in the picture still be read at this angle?

### Q7. Object close-up four-piece set: side tilt angle + perceptible height + orbit + a contrasting dark-material background
Rule: object / asset close-up shots must do the environment work properly: a side-tilted camera, a stacked volume with perceptible height, the camera orbiting the subject, and a background of a dark material that contrasts with the main scene (such as brushed metal), then a synchronized pull-back transitioning to the main scene.
Precedent: the user: "the camera should be tilted shooting from the side, the stacked items should have a certain height, and then the camera rotates around the stack. The whole scene should be a dark metallic background. Then as the camera pulls back, the dashboard background appears at the same time". The pile close-up orbit went from first version to final: a dark brushed-metal background + a taller stack + an orbiting camera move.
Self-check: does the close-up's subject have a sense of volume and environmental contrast? Is the camera locked off, or does it orbit / pull back?

### Q8. Make the ending a "launch-event group photo": elements from the whole film fly in from all sides around the wordmark, pushing the energy to the film's peak
Rule: for multi-feature products, the ending uses a "family photo" structure: each feature already shown contributes one representative element that flies in from several directions and freezes; the spec matches the film's energy peak (crane camera move + stage light + particles), and a first-draft ending is almost always too conservative, so add a notch by default.
Precedent: the user: "the core elements of each page fly in from different directions... forming a picture like a group photo", "add more effects, animation, camera moves... like a product launch". It went from a group-photo assembly up to launch-event level: crane camera move, stage light, gold dust.
Self-check: is the ending the highest energy point of the film? In the group photo, does every feature that was shown have a representative element?

### Q9. The end point of a fly-in animation must be a real slot in the page layout, and elements must not hover above the page
Rule: after flying in, elements must be "embedded" in the page (seated in real grid slots, extending the scroll flow); hovering above it without landing looks fake.
Precedent: the user: "the research-question list should fly in from the air and embed into the dashboard", "do not let the 10 project cards hover above it, but keep scrolling down and line up below, with no overlap". Accordingly the row elements were made to fly in and embed in the layout, and the grid was changed to extend with the scroll (a near-complete file rewrite).
Self-check: after each fly-in element lands, does it have real coordinates in the page layout? Is any element permanently floating above the page?

### Q10. Mock content for document-type shots must be publication-grade: native typography, filled-in text, and the full layout in frame
Rule: the viewer will read every word on the screen. A mock for a document / report shot must fill in fake content at real density using the product's native typography, with layout elements such as the sidebar / comment column fully in frame; a fake document at the "texture + tagline" level means reworking the whole shot.
Precedent: the user: "the text of the weekly report content should use the same typography and style as now, only the content is mock, the text content fills the page, and the left sidebar and the right comment column should be fully shown" (the shot in the template film is the weekly report page). The first-draft "texture + tagline" fake document was redone as a whole shot, and the final version has native typography with full mock content and both columns fully in frame.
Self-check: pause on any frame of the document shot: does the content read like the real thing? Is the layout (sidebar / comments / header) complete?

### Q11. Text that is meant to be read has a minimum effective height: captions ≥5% of frame height, auxiliary text ≥3%; measured in final pixels, not fontSize
Rule: calibrate readability of a 1080p film for phone / embedded small-window playback: the shot's narrative captions need an **effective text height ≥56px (≥5.2% of frame height, the 60px tier recommended)**, and auxiliary text such as subtitles / stats / URLs ≥32px (≥3%); effective text height = fontSize × all ancestor scales × perspective compression (for 3D shots estimate with `cos(rotY)`), and acceptance measures the actual pixels on the rendered frame, not the fontSize in code. Text has only two states: **"texture"** (small decorative text inside a screenshot cutout, which must be clearly blurred / dimmed so the viewer does not try to read it) or **"to be read"** (a compliant size + enough contrast, with a scrim / shadow when it sits over a light background); there is no in-between state of "rearranged but still unreadable", and text that cannot be read is better deleted. The closing URL / call to action is the line in the whole film that should least be small.
Precedent: the user (2026-07-25): "there are a few shots in it where you can see the text is very small... the text in those shots is too small, it can't be seen at all". Reviewing the gallery intro film: the S1/S2/S4 captions at 38–40px (about 3.5% of frame height), the S6 sub-line at 30px and the ending URL at 25px were all below the line, and the S2 panel's "rearranged for readability" subtitle got only 19px, a counterexample of rearranging without meeting the standard (the in-between state); after all six places were raised to the 60/40/34px tiers the fix passed.
Self-check: take one frame of each shot with captions and shrink it to 480px wide (simulating a phone small window): can each sentence still be read? Measure the actual pixel height of the "to be read" text frame by frame: captions ≥56px, auxiliary ≥32px? Is any text in the in-between state of "meant to be read but unreadable"?

---

## Sound (S)

### S1. Choose music and sound effects by "film type", not by "event": a strong-drum electronic bed + a cinematic SFX vocabulary, and ban game sound-pack timbres (ban the timbre, not the action)
Rule: the product promo SFX vocabulary = whoosh (camera moves) / impact (landings) / riser (build-up) / sparkle (light effects) / transition (transitions), and game sound-pack timbres are banned; for BGM choose a strong-drum, strong-rhythm electronic bed (tech-house types), and candidate tracks must be laid under the film and auditioned, since a track cannot be judged on its own for its temperament.
Precedent: the user: "this music and the sound effects are both too much like a game. Help me find the kind with strong drums and a strong sense of rhythm, and the sound effects should be the typical sound effects of a product promo video". Mixkit tech-house + whoosh / impact / riser / sparkle replaced, as a whole batch, all the Kenney CC0 game sounds introduced earlier; the BGM went through three drafts within 34 minutes and the final one has been kept since.

**What is banned is the timbre, not the action** (easy to misread, keep the two apart): this rule rules out the **texture** of game sound packs such as "synth pluck / bloop, cartoon bounce, game-over scales", and not "no sound for clicks". If a click / switch / shatter really happens in the picture, it should get its Foley, which is what S4 requires. Test question: does the sound resemble **what that object really makes in the real world** (shutter, mechanical switch, glass, paper), or **a feedback beep from a game engine**? Use the former and discard the latter.
- The template film itself uses `click-camera.mp3` and gives it the highest SFX loudness in the film, 0.6: a real camera shutter sound, not a UI beep.
- Freesound UI search results must also be checked one by one: real switch Foley and synthesized confirmation / tone / bleep /
  notification are often mixed together; the latter are used only when the film deliberately presents a system notification, see sound-design §3.3.
- Real glass, paper and other material sounds are Foley, to be chosen as the picture requires.


Self-check: with eyes closed, listen to the audio track only: does it sound like a product launch trailer, or a mobile game? Was the BGM chosen after auditioning in the film? For each UI-type sound effect, is it a real-object texture or a game feedback beep?

### S2. Manage SFX by pinning frame by frame; for rapid-fire sounds, use two-sample alternation + a stepped volume decrease + accelerating spacing, and never repeat at the same loudness
Rule: manage SFX centrally in a declarative table of "frame number + source + volume", annotating each entry with the picture action it corresponds to, to rule out laying sound by feel; to avoid a machine-gun feel when elements of the same kind fire in succession, use three tricks: alternate two samples, step the volume down along the sequence (such as six steps 0.40→0.25), and let the spacing follow the animation curve and accelerate; when it gets so dense that it smears into one, fade the sound out into a swoosh (this repo has proven that there is no playbackRate pitch shift, and avoiding the machine-gun feel does not rely on pitch shifting).
Precedent: the user: "when each week appears in the weekly report's left sidebar, the sound effect can be changed, one that goes with the appearance of each week" (in the template film this is the weekly report page). First the SFX frame-number table structure pinned beat by beat was set up (kept through to the final film), then pluck two-sample alternation with the spacing accelerating 8→3f, and finally the six-shot per-week pop volume was made a 0.40→0.25 stepped decrease.
Self-check: is each SFX pinned to a specific frame number and annotated with the action it corresponds to? Does a rapid-fire passage sound like "a rhythm you can count" or like mechanical repetition?

### S3. Sound is done after the picture is locked; once the timeline moves, re-pin the whole SFX table
Rule: BGM / SFX are arranged after the picture structure is basically locked; any change that alters shot duration / order always includes, as its closing action, "re-align every SFX frame number in the table", and audio-video misalignment is a must-check item before delivery.
Precedent: the user: "after making these changes, readjust the sound effect positions to match the new timeline". Accordingly the whole SFX table was re-pinned against the new timeline (total length 1085f); the chain of lessons: 11 hours after the first-version SFX were pinned the picture was heavily reworked and the whole table was re-pinned, and two of the three re-pins were purely the knock-on cost of picture rework.
Self-check: did any shot duration / order change this round? If so, was the SFX table re-aligned entry by entry?

### S4. Foley comes before decorative sound: give a picture action that action's real sound, and trim the audio to exactly the length of the action
Rule: whatever action happens in the picture gets that sound (keyboard sound for typing pictures, one pop each for items dropping in one by one); a generic swoosh cannot cover a recognizable picture action; long samples are trimmed to the picture segment (Sequence truncation), with the duration exactly equal to the action.
Precedent: the user: "typing sound effects can be added when the weekly report page content appears" (in the template film this is the weekly report page). Accordingly a typewriter sound was added to the document page reveal, and keyboard.mp3 was trimmed to 24f / 44f for two uses by context.

Operating points (sound-design §4.1): decide the playback window and gain from the actual measurements of the newly downloaded file.
**Action samples >5s explicitly give `durationInFrames`**, ambient sound is laid to the shot length, and impact reverb keeps its natural tail.
**Quiet material with peak <-12dB**: `volume` is a multiplicative coefficient, and even at 1.0 it may still be covered by the BGM;
first choose to replace the material or pre-process it, and when necessary give a gain >1 and check the peak on the render output; after processing re-measure and update the source record.


Self-check: does every recognizable picture action (typing / clicking / landing) have its own Foley? Does any sound effect keep sounding after the action has ended? Is each sound effect really audible in the finished film (is the volume enough for quiet material)?

### S5. Compensate two offsets for audio-video alignment: the output audio track offset is measured per render pipeline and subtracted uniformly, and the source peak lag is measured per file
Rule: the whole audio track of a rendered film has a fixed lag relative to the video, and the root cause is in the output encoding / muxing chain (AAC encoder priming, typically 2048 samples ≈1.28f@30fps at 48kHz; Remotion tracks it at remotion-dev/remotion#7099), not in the behavior of `<Audio>` / `Sequence.from`. Measure it and archive it per render pipeline (Remotion version + codec + sample rate + container) (extract the audio track from the rendered film, take the original files of 2–3 sharp SFX and compute a normalized cross-correlation; it counts as measured only when the residuals agree), and compensate by subtracting it uniformly in the render layer's `from` expression, not by editing frame numbers one by one; the source's own peak lag (the peak is not at the file head) is measured per file. The unified formula is `from = target peak frame − peak lag − output offset`; for the method and boundaries (the window of a truncated-type sound effect is not lengthened, and the first 2f of the film cannot be fully compensated) see sound-design §4.6.
Precedent: in AiflPromo the click lag was measured at 2032 samples and the impact at 2066 samples (≈1.27–1.29f), matching the AAC priming fingerprint, and the elst of the rendered output does not declare trimming of the head padding; in the promo-ink era 4f was measured (≈133ms, far beyond the priming magnitude, root cause unverified), so a constant cannot be carried across pipelines. Without compensation the two add up and the heaviest hit is 0.27s late, clearly read as audio-video out of sync; in a beat-synced film a 2–3 frame difference is enough for a reasonable beat-locked motion to be read as pointless shake (one cause of the 2026-08-22 user feedback).
Self-check: has this pipeline's output audio track offset been measured (where are the Remotion version / codec / sample rate / container recorded with the value)? Was the compensation subtracted uniformly in the `from` expression, or scattered across individual frame numbers? For sources with a clear attack peak, has the peak lag been measured?

---

## Copy (C)

### C1. Rewrite the copy against the final shots after the picture is locked, and give pure-animation segments narration too
Rule: the first-draft copy is only a placeholder; after the picture is finalized rewrite it shot by shot against the finished film; pure-animation shots get a short narration caption, leaving no "mute segments" (the brand ending shot excepted, which stays clean).
Precedent: the user: "based on my complete video content now, rewrite the copy; I feel the current one does not match the video picture very well, and also, should we add some narration to the animation parts?". Accordingly the title copy was rewritten, and captions with narration were added to the live-action shots.
Self-check: compare sentence by sentence: does each line of copy match the picture it sits on? Is there any animation segment longer than 3 seconds without narration?

### C2. Write taglines as "team + product feature name + concrete benefit", and make abstract metaphor words concrete
Rule: a tagline should be concrete and carry the product feature name (Paper Radar / weekly report), avoiding abstract metaphor words (generalized slogans of the board / place kind); add a lead-in title card before an important feature appears.
Precedent: the user edited word by word: "change 'All your research, one board' to 'All team's research, one place to go'… change the 'The morning reading' line to 'Paper Radar, tailored for your morning reading'"; "before the final document page is shown there should also be a text screen" (in the template film this is the weekly report page). Accordingly the three lines were replaced word by word, and a lead-in title card was added before the document page.
Self-check: does each tagline contain a concrete feature name / benefit word? Is there any sentence held up only by a metaphor?

### C3. Annotation text in a 3D shot lives in the same 3D space: page-space, same perspective, shot at an angle, with large type + a highlighter highlight
Rule: when adding in-picture annotation to a subject in a 3D scene, the text must enter the same 3D space (the page coordinate system, the same camera perspective, translateZ floating + a cast shadow); flat overlaid text is disconnected from the scene; the style uses large serif type + a marker highlight on the keywords.
Precedent: the user: "put the text on the left, make it bigger and more eye-catching, with a highlight, and the text's viewpoint should also be 3D floating, shot at an angle" (redone after the first-version flat title card was rejected). The hero-hover annotation was changed to sit in 3D: viewed obliquely in the page coordinate system, with a marker highlight.
Self-check: for each piece of text in a 3D shot: does it move with the scene camera, or is it stuck on the screen glass?

---

## Process (P)

### P1. Before delivery you must render and capture frames and check each one yourself, and not hand the first check to the user
Rule: after each round of changes, first render key frames and check them one by one yourself (composition / shake / text sharpness / glitches), and when necessary prove it with pixel-level tools (crop and enlarge / two-frame diff), before giving it to the user.
Precedent: the first time the user watched the film they asked, "did you check the quality with screenshots yourself? The shot angle is very bad, and there is a small shake, I don't know why". After that the pipeline grew crop / diff / measure self-check scripts and a version-by-version still-frame archive in out/qa/, and both sides moved to frame-based review.
Self-check: which frames have I watched myself before handing this version out? Is there screenshot evidence for the key shots?

### P2. Break reference material down frame by frame into a list of techniques first, then judge fit shot by shot, and never apply it globally
Rule: when there is a reference film, first extract frames and do a motion breakdown (a list of how each animation / transition / effect is implemented) written into the spec, and choose by fit to the project; an image reference describes the feel of "one kind of shot" and not a style order for the whole film. Before landing, judge shot by shot whether it applies, and self-check after changes before handing in.
Precedent: the user: "capture as many frames as possible from the original video... reproduce them and adapt them to our project, and do not force-adapt the ones that do not fit": after the reference film's motion breakdown was written into the spec, it was released consecutively. Counterexample: three reference images were applied globally as a uniform tilted camera and rejected as "not done well... roll it back", then redone shot by shot.
Self-check: does each technique of the reference material have an explicit "adopt / drop" decision? Did I treat a single reference image as a style order for the whole film?

### P3. For feedback with an ambiguous referent, confirm the target first; if you changed the wrong thing, revert the whole commit cleanly, and do not patch on the wrong version
Rule: for vague feedback of the "the first title" kind, confirm what is meant before acting; if you landed on the wrong target, revert the whole commit at once and start over; keep each change as its own commit so it can be rolled back cleanly.
Precedent: the user: "not the first title card, I mean the animation where AI field lab appears at the beginning and the end". It was first misunderstood and card1 was held; within 8 minutes it was cleanly reverted, and then redone on the right target and passed.
Self-check: am I sure of the referent of this feedback? If the current commit granularity goes wrong, can it be rolled back in one step?

### P4. First list the features and map each to a shot; one animation technique is the hero only once in the whole film, and repeated shots / information are always cut
Rule: before shooting, list the product's features (dashboard / detail / papers / weekly report / brand) and map each to a shot; missing a core feature means rework; one technique (fly-in / stack / page flip) is the hero only once in the whole film; the editing self-check filters by "what new information does this shot give", the same material / information appears only once in the whole film, and repetition is cut.
Precedent: the user: "the other animations are a bit homogeneous. They do not fully show the characteristics of the whole website", "pretty good, but is there no showing of the weekly report part?" (in the template film this is the weekly report page): accordingly feature shots were added; "the second-to-last shot is a repeated shot of the project cards, it can be removed": accordingly the repeated overview shot was deleted and the ending tagline de-duplicated.
Self-check: does every item on the feature list have a corresponding shot? Are two shots using the same technique as the hero, or telling the same thing?
