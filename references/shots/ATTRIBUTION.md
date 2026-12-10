# Shot card sources and licensing notes (48 added in 2026-08, 38 remaining after the 2026-10 trim)

The motion techniques behind this batch of shot cards were studied from publicly released product promo films and open-source project homepages.
**All implementations were rewritten from scratch** (re-implemented from scratch): the repo contains no
original film clips, screenshots, art assets or brand elements; the copy, colors and UI content in the implementations are all
neutral placeholder templates. The original authors did not take part in this project, and the sources noted on the cards are only for tribute and research provenance
("reference only, re-implemented").

## Legal boundary (important)

- The abstract motion **techniques / methods** (timing structure, easing approach, choreography logic) generally belong to
  the realm of methods and ideas; but the **specific expression** (the original film's pictures, artwork, copy, brand elements,
  the recognizable overall audiovisual presentation) is protected by copyright, trademark and other rights. This project studies only the former,
  and avoids copying the latter by rewriting everything, de-branding and using placeholders.
- A source work being "publicly released" **does not** mean a license to reproduce or derive from it was granted. This table records research
  provenance and is not a license credential; for sources without explicit permission, what we rely on is the practice of "technique reference +
  independent rewrite, no original material", and not any authorization from the rights holder.
- If any rights holder believes that the implementation of a card still amounts to copying their specific expression, please open an issue,
  and we will promptly adjust or remove the corresponding content and attribution.

## Source list

Note: the table below records sources by **research batch** (one batch corresponds to one reference film or one reference site,
covering the several cards derived from that batch); the card files themselves carry no source notes, and the per-card attribution is in the appendix
"Per-card source mapping" at the end.

| Research batch | Source | Type | Status |
|---|---|---|---|
| anime.js | https://animejs.com/ official site demos (GitHub: juliangarnier/anime) | Open-source project homepage (an MIT project; the copyright of the artistic presentation of the site demos belongs to the author) | Technique reference, re-implemented; its code and artwork were not used |
| remotion-bits.dev | https://remotion-bits.dev/ | Open-source example collection | Technique reference, re-implemented; its code was not used |
| x.com/amirdzm | Two motion works publicly posted on X (about 13s "Storyboard → Result", etc.) | Personal works (publicly posted, no permission to reproduce) | Technique reference, re-implemented; no original material |
| x.com/1amanly | Motion works publicly posted on X | Same as above | Same as above |
| x.com/Jerrythe2d | A motion work publicly posted on X (about 84s) | Same as above | Same as above |
| x.com/bohdanmotion | A motion work publicly posted on X (about 26s) | Same as above | Same as above |
| x.com/thiswillblossom | A SaaS concept ad publicly posted on X (about 2.1s four-panel grid) | Same as above | Same as above |
| x.com/tvnxty | Firecrawl brand / product promo film (about 66s, publicly released) | Commercial promo film (publicly released, no permission to reproduce) | Technique reference, re-implemented; no original material |
| x.com/aizal_mp4 (a few cards) | Willow Voice product promo film (work of motion designer aizal, about 41s) | Commercial promo film (publicly released, no permission to reproduce) | Technique reference, re-implemented; no original material |
| Douyin 观机社 (Guanjishe) (dy09) | An edit of Honor's AI concept film posted by the Douyin account "观机社" (about 22.6s) | A repost edit; the underlying content is brand-oriented concept content (involving Honor brand elements) | Technique reference, re-implemented; the brand wordmark was replaced with a neutral placeholder word |
| Douyin 江经怜 (Jiang Jinglian) (dy08, a few cards) | A work publicly posted by the Douyin account "江经怜" (about 19.4s, vertical) | Personal work (publicly posted, no permission to reproduce) | Technique reference, re-implemented; no original material |
| reference/brand-scan | Customized from a reference image provided by a user | Internal request | Original implementation |

> Known precision limit: the X / Douyin sources were recorded at the account homepage level at the time, and the specific
> post URLs were not kept one by one (the original films were kept locally only during the research period and were not committed to the repo). The table has tried to add
> the duration and content description of each identifiable work; for item-by-item tracing, search the corresponding account using these.

## Per-card source mapping

The correspondence between the 38 remaining cards and the research batches (from the original-film time-segment mapping records of the research period):

| Source | Cards |
|---|---|
| anime.js site demos | `radial-wave`, `value-stagger-gradient` |
| remotion-bits.dev | `basic-3d-scene`, `blur-slide`, `card-stack`, `carousel-3d`, `cursor-flyover`, `flying-words`, `fracture`, `glitch-cycle`, `gradient-transition`, `list-reveal`, `mosaic-reframe`, `terminal-3d` |
| x.com/1amanly | `avatar-bracket-carousel`, `countdown-arc-scatter`, `pill-chip-slot-cycle-handled`, `radial-ripple-phone-chips` |
| x.com/Jerrythe2d | `bezier-source-converge-merge`, `chip-grid-single-select-blackout`, `doc-park-left-pill-deal`, `picker-carousel-feature-cycle`, `scan-bracket-sweep`, `vertical-word-roll-blur-cycle` |
| x.com/aizal_mp4 (Willow Voice) | `aurora-bloom-bg-flip`, `glass-pill-dictation-typing` |
| x.com/amirdzm (work a) | `brace-expand`, `grain-dissolve` |
| x.com/bohdanmotion | `outline-word-fill`, `word-relay-geometry` |
| x.com/thiswillblossom | `quad-split-parallel-scenes` |
| x.com/tvnxty (Firecrawl promo film) | `product-card-progressive-assemble`, `research-card-stack-scroll` |
| Douyin 观机社 (Guanjishe) | `logo-shrink-wordmark-lockup`, `white-flash-logo-simplify-cut` |
| Customized from a user reference image (brand-scan) | `assemble-then-type-flyin`, `scanline-annotate-focus`, `scanline-assemble-flyin` |
