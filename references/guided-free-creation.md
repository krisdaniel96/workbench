# guided-free-creation: the co-creation guided flow

Co-creation mode is for users who want to take part in the key business and creative decisions of a product short film. It hands the product brief,
requirement decisions, visual direction, shot mapping and final storyboard to the user to confirm, and leaves the video engineering details to the
agent. Autonomous free creation does not read this file and does not use the stage-by-stage confirmation points here.

## Contents

- Product brief and safe asset pre-check
- Requirement-to-execution decision table
- Visual direction and styleframe
- Feature-to-shot mapping
- Gallery shot name resolution
- Storyboard confirmation and production release

## 1. Product brief

First inspect the project read-only: do not write video code, do not modify the business project, and do not capture or export sensitive content. Check the tech stack,
entry points, startup commands, page routes, main components, interaction states, APIs, page copy, CSS visual tokens,
external dependencies and data risks, and judge which features can be expressed clearly through real page states.

Output a product brief table filled in first by the agent. Every row must first give a judgment or recommendation,
and then state the basis; do not hand all the fields to the user to fill in as they are.

```text
Current stage: product understanding

| Item | Agent's judgment or recommendation | Basis |
|---|---|---|
| Project positioning |  |  |
| Target users |  |  |
| Video purpose |  |  |
| Core selling points |  |  |
| Must-show features |  |  |
| Available pages / states |  |  |
| First-screen claim |  |  |
| Desired duration / aspect ratio / language |  |  |
| Music / voiceover |  |  |
| Data compliance policy |  |  |
| Visual cues |  |  |

Needs confirmation:
1. List only matters that cannot be determined from the project or the user's existing description.
2. For matters that can be recommended but still need the user's decision, write "recommended plan + basis" first, then ask here.
```

Rules for filling it in:

- What can be determined from the README, source, routes, page states, copy or computed styles gets the judgment
  and evidence filled in directly, with no further asking;
- What cannot be fully determined but can be reasonably recommended from the project gets a dynamic recommendation, the basis for it and the options the user
  has to decide on;
- What cannot be judged at all is explicitly written as "cannot be judged from the current material", and only goes into the questions below;
- Each round asks only 1–3 questions that most affect the video result; do not show a "confidence" field;
- Recommendations must come from the currently uploaded project or page, and must not use fixed answers.

After the user confirms the brief, first do one **temporary safe-asset pre-check** according to the data policy: capture only the few page screenshots or tokens needed to produce
the styleframe, with no full slicing, full export or final asset ingestion.
Public demo data may be kept only if the brief explicitly confirms it; customer, personal, internal, secret, live or other
sensitive data must first be replaced, redacted or frozen. Do not re-ask for information that was already explicitly provided.

## 2. Requirement-to-execution decision table

Write the confirmed user requirements, project evidence and the agent's execution choices into one traceable table. It is not a
fixed "audience → style" rule table: every row must state the basis brought by the current project and the user's materials,
and the agent may propose recommendations that differ from the usual playbook.

```text
Current stage: from requirements to production decisions

| Confirmed requirement | Project / user basis | Execution scope affected | Agent recommendation | Items to confirm |
|---|---|---|---|---|
| Video purpose |  | Narrative structure, information load, CTA |  |  |
| Target audience and their situation |  | Scenes, language, rhythm, feature priority |  |  |
| Core selling points and must-show features |  | Page states, shots, copy |  |  |
| Duration / aspect ratio / language |  | Shot count, caption density, composition |  |  |
| Music / voiceover |  | Rhythm, pauses, SFX headroom |  |  |
| Data compliance policy |  | Capture, mock, masking, final review |  |  |
| Visual direction |  | Tokens, materials, transition tone |  |  |
```

The table records only items that will actually affect the current video. Items that cannot be determined stay in "Items to confirm",
and at most 1–3 are asked per round in total; items already confirmed must not be asked again. The later visual direction, shot mapping,
storyboard, asset capture, sound design and final review must all be traceable back to this table and saved in the design spec.

## 3. Visual direction

Extract the typography, palette, corner radii, information density, light feel and motion
personality from the pages, source or computed styles. The visual direction is confirmed in two rounds:

1. First give up to 3 text directions generated from the current project. Each direction states: a name, a one-line
   visual proposition, 3–5 keywords, typography / color / materials, the camera-movement personality, why it fits and the trade-offs.
   Ink Press is listed as a candidate only when the product really suits a paper, editorial or narrative texture; it must not
   be added by default just because it is in the repo.
2. The user picks 1–2 shortlisted directions, or explicitly authorizes the agent to pick. For the shortlisted directions, build a pure
   HTML/CSS side-by-side styleframe comparison page: each direction shows 2–3 static 1920×1080
   key frames (for example brand opener, core feature, brand ending), using the current product's real
   page assets or the extracted visual tokens, without writing Remotion code or rendering the full video.
3. Capture the styleframe comparison image with Playwright/Puppeteer, showing the typography, palette,
   materials, composition, light feel and information density of the directions side by side. Only after the user confirms the final direction may it move on to feature-to-shot mapping.

The styleframe confirms the static visual language and cannot by itself prove easing, camera speed or rhythm; those still need to be judged with
motion tokens and Gallery reference previews. If the motion differences cannot be judged from text and previews, make
a short motion test. When the user has provided strict brand guidelines or an explicit reference film, directly picked Ink Press, or
explicitly authorized the agent to choose and skip the visual confirmation, the styleframe comparison may be skipped after recording the reason.

## 4. Feature-to-shot mapping

First list the product features, then scan the purpose, energy, suggested duration and limits in the frontmatter of each card in `references/shots/`.
Recommend a first-choice and an alternate shot for each must-show feature:

| Feature | First-choice shot | Alternate shot | What the picture should express | Page state needed |
|---|---|---|---|---|

The user can accept, replace, delete, or authorize the agent to choose. Once the mapping is set, the selected cards must be read in full,
and the exact demo source located via their "Reference implementation"; when there is no suitable shot, a new one may be written, but its scope
and verification risk must be stated. Styles marked "reference only, needs a custom implementation" in the Gallery are not recommended by default; a custom implementation is allowed only after the user
names them explicitly, and the risk is written into the design spec.

This mapping table is not a full storyboard, and production must not start directly after the user confirms the mapping. It only determines "which
product feature uses which shot grammar"; afterwards it must go on to section 5 to expand the shot order, durations,
page states, concrete actions, assets, captions, transitions and sound.

## 5. Gallery shot name resolution

The Gallery (https://vincentwei1021.github.io/video-shotcraft/) is only the interface where users browse and pick
motion previews; the shot definitions and implementation source are already contained in this repo. The user does not need to describe an animation,
only to copy and supply the shot name.

After receiving a shot name, handle it in this order:

1. Read `gallery/api/library.json`, validate `card-name` against `cards[].name` in it,
   and validate `style-key` against that card's `styles[].key`; do not substitute fuzzy guessing for index validation;
2. Use the `source` in the index to locate and fully read `references/shots/*.md`;
3. Following the explicit path in the card's "Reference implementation", resolve the specific style to the exact demo TSX; if the document only gives a
   demo directory, read the files in the directory and determine the matching file from export names, comments and style semantics;
4. Resolve the index's `styles[].media.url` to the reference preview (if local `gallery/media/`
   has no mp4, first run `gallery/fetch-media.sh` to pull it from the release, or use the corresponding link of the online
   Gallery directly), and record in the design spec: the card name, style-key, card document,
   exact demo TSX and reference preview;
5. If the card needs a shared component, also read and copy the matching file from `assets/lib/`;
6. Keep the easing, timing ratios, mask timing and "known pitfalls / lifeline" parameters already tuned in the demo;
7. Replace only the target product's screenshots, layout coordinates, copy, brand tokens and necessary composition parameters.

The Gallery may copy out in two forms:

```text
spotlight-hero-card
shot-transitions · whip-pan
```

- Card name only: use the card's default variant; if the card's variants differ clearly in what they express, the agent first recommends one concrete variant based on
  the neighboring shots and the product temperament, explains why, and has the user confirm if needed.
- `card-name · style-name`: use the specific variant the user named first, read the corresponding implementation, and do not switch styles on your own.
- Name does not exist: report that it cannot be matched and give the closest real card name in the repo; do not make something up from the name.
- Marked "reference only, needs a custom implementation" in the index: do not recommend it proactively; after the user names it explicitly, state clearly that
  the style has no complete reusable implementation, produce it from the recipe parameters and the reference preview, and write the implementation risk into the design spec.
- Marked "preview missing" in the index: the exact source may be read and used for production, but it must not be claimed that it was checked against a motion preview.

Never rewrite an approximate animation based only on what the card name means. The card file provides the semantics, and the demo source is the truth of the
parameters. After the user selects several shots, map them to the product features and then continue to generate the full storyboard.

## 6. Storyboard confirmation

Combine the confirmed features and shots into a storyboard containing at least:

```text
| # | Time/frame | Feature information | Shot card | Main action | Asset source | Caption/SFX |
```

Check that each shot tells only one main motion idea, the brand wordmark holds at least 1 second, batch motion ends with at least
0.5 seconds of stillness, and no tagline is repeated and no one motion is made the hero over and over. After the user confirms the storyboard and the final design spec,
the two together constitute **production release**: do not reopen the business or creative questions that were confirmed earlier, only fill in the open items needed for
implementation. Only then do the final full asset capture (full-page 2x screenshots, element slices, layout.json),
translate the approved storyboard into a frame-level timeline, and enter `pipeline.md` stage 4 final asset capture, stage 5
shot-by-shot implementation, stage 6 sound design and stage 7 final review.

Save the user-confirmed product brief, requirement-to-execution decision table, visual direction / tokens, styleframe or skip reason,
feature-to-shot mapping, Gallery card names and specific variants, final storyboard and data compliance policy as a stable design spec
(or provide it in full at the final review handoff), as the review baseline of `final-review.md`. Do not make the independent
reviewing agent guess from scattered chat records what the user confirmed.

## Defaults and skip rules

When the user authorizes the agent to decide everything, it must still derive things dynamically from the product content: generate directions from visual tokens,
choose shots from the core features and page states, recommend duration / aspect ratio /
language from the publishing channel, the number of features and the reading density, and recommend music from the brand's energy and rhythm. Only when neither the project nor the user's description has any relevant clue
should 30–38 seconds at 1920×1080 be used as a fallback. The data policy is decided by project risk: public demo data may be kept,
while customer, personal or internal data is replaced with fictional / redacted content. Before the first full render, a storyboard record must still be submitted, unless the
user explicitly asks not to see intermediate artifacts.

## Format of each round's reply

```text
Current stage:
Confirmed:
To confirm this round:
Delivered after confirmation:
```
