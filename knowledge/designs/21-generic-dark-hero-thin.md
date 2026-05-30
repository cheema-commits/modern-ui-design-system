# Generic Dark Hero — Design Extraction (THIN)

**Source:** User paste, batch 1, items 21+22 of 56 (dedup'd)
**Captured:** 2026-05-29
**Category:** Hero (incomplete brief)
**One-line essence:** Placeholder dark hero with Cloudinary video — needs enrichment
**⚠️ THIN EXTRACTION:** Only video URL + one sentence provided.

## What's specified (verbatim from brief)
- Full-screen dark hero with cinematic, premium aesthetic
- Video: `https://res.cloudinary.com/dfonotyfb/video/upload/v1775585556/dds3_1_rqhg7x.mp4`
- Implementation: `<video autoPlay loop muted playsInline className="absolute inset-0 w-full h-full object-cover z-0">`

## Tech signals (from URL alone)
- **Cloudinary host** (`res.cloudinary.com/dfonotyfb`) — NOT the motionsites batch (their videos sit on `d8j0ntlcm91z4.cloudfront.net`)
- Account fingerprint `dfonotyfb` — first appearance in this corpus. Suggests a **3rd toolchain** distinct from:
  1. motionsites (CloudFront `d8j0ntlcm91z4`)
  2. NHM toolchain (Cloudinary `dsdxaxkiz`)
  3. **NEW:** Cloudinary `dfonotyfb` (this design)
- Asset slug `dds3_1_rqhg7x.mp4` is opaque — no semantic clue to content
- Cloudinary version stamp `v1775585556` indicates a recent upload
- Standard React/Next JSX pattern (`className`, `playsInline`, `object-cover`) — Tailwind utilities, z-stacked layout

## What's NOT specified (and would need enrichment)
- Headline text
- Subhead / body copy
- CTA(s) — label, count, hierarchy
- Font choices (no foundry, no family named)
- Color palette beyond "dark"
- Animation choices (entrance, scroll, hover)
- Navigation pattern (logo, menu, mobile drawer)
- Tech stack beyond React/JSX inference
- Section count (likely hero-only, but unconfirmed)
- Brand identity / sector

## Inferences allowed (from "dark + cinematic + premium")
- Likely uses a liquid-glass / translucent surface over the video (batch convention)
- Likely uses Instrument Serif (display) or Inter (UI) for typography (batch convention)
- Likely has a centered headline + subhead + CTA composition (batch convention)
- Likely has a navbar at top — minimal, possibly glass
- Likely uses a subtle dark gradient overlay (e.g. `bg-gradient-to-b from-black/60 via-black/30 to-black/80`) to lift text contrast over moving footage

## What's reusable
**Nothing specific yet.** This is a stub. The generic "full-screen video as bg" pattern is already documented across multiple richer entries in this corpus. The only net-new takeaway is the **3rd Cloudinary account fingerprint** — useful for provenance tracking when later designs reference the same `dfonotyfb` slug pool.

## Recommendation
Skip this design in synthesis until the user provides:
- Headline + subhead text
- CTA copy + count
- Color tokens (beyond "dark")
- Font choices
- Any specific aesthetic reference (site, agency, mood)

If the user can't enrich, treat this as a duplicate of the canonical "dark cinematic video hero" pattern already captured elsewhere — do not double-weight it.

## Open questions
- Is the `dfonotyfb` Cloudinary account the user's own, or borrowed from a reference site?
- Does the video content imply a sector (product, fashion, finance, agency)?
- Is this a standalone hero or part of a longer page?
- See "What's NOT specified" above for the rest.

---
*Analyzer: design-analyzer (THIN-EXTRACTION) | Limited data — not full max-depth*
