# Generic HLS Hero — Design Extraction (THIN)
**Source:** User paste, batch 1, item 35 of 56
**Captured:** 2026-05-29
**Category:** Hero (incomplete brief)
**One-line essence:** Placeholder hero with HLS bg + glass nav + bottom-left content
**⚠️ THIN EXTRACTION:** One sentence of content.

## What's specified
- HLS video background (full-screen, no URL)
- Glassmorphic navigation header
- Hero content positioned bottom-left
- Tech: modern React landing page

## Inferences from pattern matching across batch
- Likely uses `.liquid-glass` or `.glass-pill` (batch convention: rounded-full pill, backdrop-blur, low-alpha bg, hairline border)
- Bottom-left anchor matches SENTINEL #31 / Vex Ventures #08 (`flex items-end` with content padded from bottom-left, headline left-aligned, CTA row beneath)
- Likely Inter or Instrument Serif (batch defaults — sans for nav/UI, serif for editorial headline if any contrast wanted)
- Likely Framer Motion entrance: fade-up or blur-fade-up stagger, 60–80ms between siblings, ~600ms duration, ease-out
- Likely HLS via hls.js or Mux Player; muted, autoplay, playsInline, loop; poster frame for LCP
- Likely a dark scrim gradient bottom-left to ensure text contrast over arbitrary video content
- Likely monochrome-plus-one-accent palette (batch default) — white type on video, single saturated accent for primary CTA

## What's NOT specified
- HLS URL / video source
- Headline, subhead, CTA copy
- Brand name / wordmark
- Color palette (no accent specified)
- Font choices (no family named)
- Animation specifics (no motion direction)
- React framework (Next? Vite? Remix?)
- Section count beyond hero
- Mobile menu pattern
- Reduced-motion fallback
- Poster image / first-frame strategy

## Reusable
Nothing new. The composition "HLS bg + glass nav + bottom-left content" is already documented at higher fidelity across:
- **SENTINEL AI Spline #31** — bottom-left hero anchor, glass pill nav
- **Vex Ventures #08** — bottom-left content with serif headline
- **Mindloop #26 CTA** — HLS background pattern
- **Asme v1 #06**, **CodeNest #29**, **AI website builder #52** — HLS streaming setup

No technique, token, or composition unique to this brief.

## Recommendation
**Skip in synthesis.** This entry is a stub — the same pattern is fully specified in SENTINEL #31 and Vex #08 with concrete copy, palette, motion, and typography. When the synthesis pass needs a "HLS hero with bottom-left anchor" exemplar, pull from those instead and treat #35 as a duplicate vote for the pattern's frequency in the batch (signal: this composition is a batch favorite, ~5+ occurrences).

---
*Analyzer: design-analyzer (THIN) | Limited data — one-sentence brief, all specifics inferred*
