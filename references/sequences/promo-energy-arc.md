---
name: promo-energy-arc
一句话: The whole-film energy skeleton: low-key brand opening → a single-hero portrait → a feature climb with title cards giving breathing gaps → a launch-event peak finish
适用: The default whole-film structure for a 30–60s multi-feature web product promo (fill in the skeleton first at the storyboard stage, then pick the cards)
段数: 4 slots + 2–4 breathing title cards
---

## Intent

Combine the rhythm rules scattered across R1–R3 / Q5 / Q8 / P4 into one whole-film curve that can be filled in directly.
The finished template film (1085f) and two independent reproductions (900f each) all converged on the same
skeleton in their three tables. It is a default and not an order: each project may deviate knowingly, and the deviation is written into the project spec.

## Slot table

| Slot | Share of duration | Energy | Role | Candidate recipe cards |
|------|----------|------|------|------------|
| ① Brand opening | 8–12% (30s film); opening + portrait together can reach 20% (the template film) | Low | Wordmark stamped in + hold ≥1s (R1), handing over to the product pages | brand-ink-open |
| ② Single-hero portrait | 12–15% | Medium (highest texture, slowest rhythm) | One hero, one complete action arc ≥3s (Q5/R3), establishing the product's atomic unit | spotlight-hero-card (+ the aesthetic-rules.md Q2 high-resolution rasterize technique) |
| ③ Feature climb | 55–65% | Medium-high ⇄ low alternating | Each shot is tied to one distinct feature, and one technique is the hero only once (P4); insert breathing title cards between shots as needed | deck-deal-flyin / type-and-filter / list-stack-press / row-embed / document-typewriter-reveal |
| ④ Launch-event finish | 13–16% | Peak (highest of the film) | Each feature already shown contributes a representative element to a group photo around the wordmark (Q8), sign-off hold ≥1s (R1) | outro-group-photo-launch |

Breathing title card (paper-title-card) rules: insert one after every 1–2 feature shots, each 50–55f (≈1.8s) long, 2–4 in the whole film; before an important feature appears, use it as a lead-in title card (C2).
In the template film, title cards take 4 of the 10 shots, and the two reproductions have 2 each. Set the density by the number of feature shots.

## Fill-in flow (replaces ad-hoc derivation)

1. List the product's features (P4) and count the number of feature shots N.
2. Allocate the total frames by the slot table: first deduct the budget of ① ② ④ and the title cards, and split the remainder evenly across ③.
   Within each shot's budget, **first carve out the hold / rest frames** (R1 landing ≥30f, batch finish 15f, R3),
   and only then lay out the motion, and not the other way round of laying out motion and then looking for gaps.
3. Alternate energy in ③: place high-energy shots (dealing / stacking) and steady-rhythm shots (interaction / reading segments)
   alternately, and put the shot with the highest information density (document / report type) before the peak finish.
   The template film and both reproductions all put the document / report shot in 2nd–3rd place from the end.
4. Scan the shots/ frontmatter slot by slot to pick cards, and read the full text of the selected cards.
5. Once the shots are set, choose a transition style for each seam (the three-style selection of the shot-transitions technique card),
   and write it into the "Key motion" column of the storyboard table; the transition frames are carved out of the adjacent shots' budgets.

## Known pitfalls

- Applying the skeleton as a style order rigidly across the whole film: the slot shares are single-example evidence from the template film (marked: a single-example precedent).
  A 15s short film or a single-feature product should boldly merge slots, but the ① hold / ④ peak at both ends cannot be dropped.
- Piling only high-energy shots into ③: continuous high energy reads as noisy; alternation and title cards are the rhythm itself.
- Writing the breathing title cards as a second pass of the tagline: delete a title card whose copy repeats the outro (P4 precedent:
  de-duplicating the outro tagline).

## Reference implementation

The AIFL_SHOTS slot table in template/src/aifl/Main.tsx (sum=1085f).
