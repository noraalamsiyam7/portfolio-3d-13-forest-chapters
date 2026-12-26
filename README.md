# Portfolio 3D 13 — Forest Chapters

Serial **13**, idea taken from Siyam's uploaded video of a laptop portfolio walkthrough.

## Ideas inspected from the video
- Forest green / cream / coral-orange palette
- Hero: huge bold surname with gold script first name written over it, portrait, role pills, “Book a meeting” + “Write it again”, left stats rail, top nav About/Journey/Strengths/Gallery + Contact
- Chapter storytelling: roots/ambition statement, stats timeline, credentials cards orbiting a central quote
- “Stages so far” timeline, Strengths as expanding photo strips, Moments & Chapters gallery
- “Let's Meet” numbered meeting cards, “Find me here” with flipping social cards
- Footer values: Roots / Discipline / Leadership / Vision

## This demo (original content)
- Fictional demo person: Arman Chowdhury, Managing Director / public figure, Dhaka
- Same style/structure, original demo text, no copied photos or personal details
- Orbiting credential cards, expanding strengths strips, flipping connect card, script rewrite button
- Mobile sticky Book/Gallery bar, reduced-motion support, no external assets

## Before client launch
Replace demo name/photo/stats/chapters/socials with real permitted details, connect booking/WhatsApp, add domain/SEO/OG/analytics, QA on real phone.

## Same-to-same fidelity pass (frames inspected)
Extracted 27 frames (every 4s) + 3 contact sheets to /tmp and read them visually. Matched: sage hero glow (sampled ≈ #649c8f, edges #497872) over deep green #0f3d31, whiter cream #f8f4ec, coral #f27a2e, peach script #f7a95c; condensed Archivo-Narrow/Arial-Narrow surname + headings at larger scale, thin elegant script overlapping lower-right of surname; pill buttons (white Contact pill in header, orange Book + outline Write it again), dark translucent role pills, left stats rail with divider line, arched full-height portrait panel; plain divider stats row (no cards); darker orbit (#0c352a) with small gradient credential cards, one orange, one gold-outlined, smaller serif quote; white stage cards; photo-strip strengths with split-colour “Str/engths” heading; asymmetric moments gallery ending in green “Your moment next?” + script card; 2-column numbered meeting cards (green/orange, last wide); tall flipping connect card + plain underline link rows; footer values with coral Discipline and outline-stroke Vision.
Remaining differences (honest): reference uses real cutout/photo imagery — demo keeps labelled gradient portrait/strips (no reference person's photo/name); script uses system Brush Script/Segoe fallback, not the reference's exact handwriting font; exact condensed font depends on device fallback; hero portrait position is an arch panel, not a photographic cutout. Original fictional demo details kept, demo labelled, reduced-motion + no external assets preserved. JS verified with node --check.

## Signature wow moment
The gold script name writes itself across the surname on load (replay with “Write it again”); hover or tap the credentials orbit and the cards spin 3× faster around the quote; tap a Strengths strip to expand it (accordion on phone), and tap the connect card to flip it. Orbit pauses off-screen/hidden; reduced-motion shows everything still.
