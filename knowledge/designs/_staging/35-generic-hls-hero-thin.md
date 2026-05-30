# Design #35 — Generic HLS Hero (THIN — limited content)

**Source:** User paste, batch 1, item 35 of 56 (originally numbered #37)

---

⚠️ **THIN EXTRACTION NOTE:** This entry contains only one sentence. Most extraction sections will be marked "Not specified — flag for enrichment".

## Brief (verbatim)

Create a modern React landing page with a full-screen HLS video background, glassmorphic navigation header, and hero content positioned in the bottom-left corner.

## What's specified

- **Tech:** Modern React landing page
- **Video:** Full-screen HLS video background (no URL given)
- **Navigation:** Glassmorphic navigation header
- **Hero content placement:** Bottom-left corner

## What's NOT specified

- HLS video URL/source
- Headline, subhead, CTA text
- Font choices
- Color palette
- Animation choices
- Tech stack details (which React framework? Vite? Next?)
- Section count
- Mobile menu pattern
- Brand name

## Inferences from "HLS + glassmorphic + bottom-left"

- **HLS** suggests Mux or similar streaming (compare: design #06 Asme v1, #26 Mindloop's CTA, #29 CodeNest, #52 AI website builder)
- **Glassmorphic nav** suggests `.liquid-glass` or `.glass-pill` pattern from the batch (rounded-full pill, backdrop-blur, low-alpha bg)
- **Bottom-left content anchor** matches SENTINEL AI Spline #31 and Vex Ventures #08 — `flex items-end` + content padded from bottom-left
- Likely uses Inter or Instrument Serif (batch defaults)
- Likely uses Framer Motion for entrance animations
- Likely fade-up or blur-fade-up stagger

## Reusable

**Nothing specific.** The pattern "HLS bg + glass nav + bottom-left content" is already documented across multiple other designs (SENTINEL #31, Mindloop #26 CTA, etc.). This entry adds no new technique.

## Recommendation

Skip in synthesis OR substitute with one of the more-complete bottom-left hero designs that match the pattern (SENTINEL #31, Vex Ventures #08).

---
*Analyzer: design-analyzer (THIN-EXTRACTION) | Limited data — not full max-depth*
