# PrepTrail Website — TODO (from grill 2026-09-14)

## Locked decisions
- [x] Hero locked (eyebrow scalable, H1 why, lead roster promise, generic 4-word flow, no equation card).
- [x] Section 2 Tool 1 locked: Eyebrow Why answers alone mislead, 3 cards plain-language, Card 1 has subtle TEKS map line, no DB terms.
- [x] Section 3 Tool 2 locked: split (text-left checklist + solid visual-right, faux-overlap via margin, stacks mobile). Keep gradient color bar on visual. Preview in section3-preview.html. No stats/jargon.
- [x] Section 4 locked strengths-based: Eyebrow For campuses ready for sharper momentum, H2 student-level "Every student has a few concepts that unlock the next gain." No "struggling/flatlined" on-page. Preview in section4-preview.html (CSS-only clusters, keep for now; FUTURE: replace with wireframe from original app).
- [ ] Wireframe teacher dashboard mock (clusters of students weak in a topic) — CSS-only v1, static, illustrative, no real data. Reuse color-bar card style from Section 3.
- [x] Later section: teacher dashboard mock — clusters of students weak in a topic (static image only, no student data, illustrative).
- [x] Target: ONE reader = coach / principal at struggling 6-8 campus. Goal = email inquiry with campus + grade + reporting category where Approaches flatlined.
- [x] Structure: ONE static page (no split to /isd, /principal yet). Use anchors (`/#struggling`, `/#districts`) for targeted sharing.
- [x] IA cut to 6 blocks: 1 hero + 2 tool + 2 school/principal + 1 contact
  - Hero (static, no carousel)
  - Tool 1: STAAR First (TEKS spine, STAAR-shaped, accountability legible)
  - Tool 2: How It Works (step → concept → evidence)
  - School 1: For Struggling Campuses (referral snapshot → roster, not report)
  - School 2: For ISD / Pilot Scorecard (7-week plan, replaces projection)
  - Contact (working path — deferred impl, see below)
- [x] Kill 3-slide auto-carousel (6.5s timer hides pitch). Replace with 1 static hero.
- [x] Kill projection bars (`3-5x`, `-40%`, `+12-18pp` + Before/After bars). Replace with 7-week pilot scorecard in words:
  - Week 1-2: diagnose → named roster
  - Weeks 3-6: 2-3 misconception groups, 20-min protocol
  - Week 7: re-check same TEKS on fresh variant
  - Success = per-concept Solid movement + group dissolution. Label: "Modeled, not measured."

## To do — content
- [ ] Rewrite hero to 60-sec version: eyebrow + H1 + 2-sentence lead + 2 CTAs (For struggling campuses / How it works) + 3 meta pills. No carousel markup.
- [ ] Collapse old sections: merge Why Scores Mislead into Struggling intro (avoid duplicate). Fold Coverage + FAQ to compact blocks or footer. Keep FAQ to 4 max (not tutoring, vs interim %, misconception-tagged, where to start).
- [ ] Write School 2 scorecard copy (no numbers as promises, one disclaimer line).
- [ ] Audit all claims vs `prep-trail/goals.md` reality (33 Qs, 2 topics, no pilot). Flag any remaining guarantee language.

## To do — design
- [ ] Remove carousel JS/CSS + dots/arrows + auto-rotate. Keep single `.hero` layout, mobile-stacked.
- [x] Palette switcher: dev-only, remove from nav/footer in finished site (keep CSS tokens only).
- [x] Cut STAAR trace card (`4x+8=20` mismatch). Replace with generic Steps → Concept → Evidence diagram, labeled Illustrative.
- [ ] Mobile nav: keep toggle, verify focus/close behavior after carousel removal.
- [ ] Contact (DEFERRED per founder): replace fake submit with working path — mailto with prefilled subject/body (`Pilot: [Campus] [Grade] [TEKS]`) + 3 fields only. Delete "no data was sent" state.
- [ ] Contact inbox: still placeholder hello@preptrail.example — update to real ISD-facing address before publish.
- [x] Section 5 locked direction: image-left (wmremove-transformed.webp) / text-right, turnaround copy, no action items. Preview in section5-preview.html.
- [x] Section 6 H2 rephrase: avoid homework tone ("Tell us where momentum stalled"). Use invitational H2. Preview in section6-preview.html.
- [ ] Performance/a11y: check contrast, `aria-hidden` on decorative SVGs, single H1, image sizes for logo.

## Open questions
- [ ] Exact titles for the 2+2? Proposed: Tool = "Built around STAAR" / "Every item is a reasoning path"; School = "When Approaches is stuck" / "Pilot in 7 weeks".
- [ ] Keep STAAR trace card? If yes, as static side card in How It Works, labeled "Illustrative only, TEKS 6.2B".
- [ ] Contact endpoint: mailto now vs Formspree/worker later? Needs real inbox (replace hello@preptrail.example).

## Risks to watch
- Illustrative numbers sneaking back in without pilot data.
- Placeholder CTA burning trust at conversion moment.
- Splitting to multi-page too early (thin content × maintenance).

## Done means
- [ ] One page, 6 blocks, no carousel, no bars, scorecard in, mobile + desktop readable, contact path sends a real email with campus/grade/category.
