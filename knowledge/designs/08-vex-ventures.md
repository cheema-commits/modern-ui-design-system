# Vex Ventures — Design Extraction

**Source:** User paste, batch 1, item 8 of 56
**Captured:** 2026-05-29
**Category:** Brand / Ventures landing
**One-line essence:** Bottom-aligned VC hero with char-stagger heading over dark glass.

## First impression

The screen opens to a raw, unfiltered background video — no overlay, no dim, no gradient wash — while a tiny glass navbar sits in the negative space at the top and the whole page deliberately empties its center. Content lives at the extremes: nav at the top edge, heading + tag at the very bottom. The headline then drops in one character at a time, sliding right out of a leftward offset, like a curtain pulling open word by word. The dark liquid-glass surfaces (rather than the white-tinted glass typical in this batch) feel like a deliberate fingerprint chosen because the video underneath is bright and busy.

## Layout & composition

- Single full-viewport hero. There is **no other section** below — this is an anti-hero brand statement, not a marketing funnel.
- Bottom-aligned content: outer container uses `flex-1 flex flex-col justify-end` with `pb-12 lg:pb-16` so all hero content sinks to the lower 35–40% of the viewport.
- The hero contents resolve into a 2-column grid on `lg`: `lg:grid lg:grid-cols-2 lg:items-end`. Left column holds heading + subhead + CTA row; right column holds the glass tag, justified `lg:justify-end` to hug the right edge.
- Navbar is wrapped in `px-6 md:px-12 lg:px-16` + `pt-6`. Same horizontal padding cascades to the hero container — one shared gutter, one rhythm.
- The vertical space between navbar and hero (the empty middle) is the point. The video gets to perform there.
- Grid signature: top edge + bottom edge use, nothing in the middle. Z-pattern reading: scan logo → CTA top-right → drop diagonally to heading bottom-left → land on glass tag bottom-right → "Start a Chat" closes the loop.

## Typography

- Inter from Google Fonts via `<link>` tag (preconnect to both `fonts.googleapis.com` and `fonts.gstatic.com`), weights `300, 400, 500, 600`.
- Body smoothing: `-webkit-font-smoothing: antialiased` + `-moz-osx-font-smoothing: grayscale`.
- Tailwind config extended: `fontFamily: { sans: ['Inter', 'sans-serif'] }` so the entire `font-sans` chain inherits Inter — single source of truth.
- **Headline:** `text-4xl md:text-5xl lg:text-6xl xl:text-7xl font-normal mb-4` with inline `letterSpacing: -0.04em`. The choice of `font-normal` (400) rather than 500 or 600 is striking — it leans on size and tracking for impact, not weight.
- **Subheading:** `text-base md:text-lg text-gray-300 mb-5` — quiet, two-step lower in hierarchy.
- **Tag card:** `text-lg md:text-xl lg:text-2xl font-light` — using 300 weight here keeps it from competing with the headline.
- **No display serif** — Inter alone carries both display and body. Foundations call this "all-sans with weight contrast" but here the contrast is more *weight + position + glass-surface* than weight alone.
- Tracking on the headline (`-0.04em`) aligns with the foundations' rule: -0.02em at 32px → -0.04em at 64px. Exactly on the curve.

## Color

- **Black background base, white text, `text-gray-300` secondary, `border-white/20`** for any visible borders.
- **The headline distinction:** the `.liquid-glass` background is `rgba(0, 0, 0, 0.4)` — a *dark* glass — instead of the more common `rgba(255, 255, 255, 0.01)` used elsewhere in this batch. The gradient stops on the inner highlight are `0.3 / 0.1` rather than `0.45 / 0.15`, so the highlight is also softer.
- `background-blend-mode: luminosity` is used to keep color saturation under the glass tame.
- `box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1)` gives a faint top edge highlight, the only "metallic" cue on the surface.
- The dark variant earns itself: with no overlay on the video, the glass *has to* darken its underside, otherwise the headline reads against unpredictable luminance.

## Motion

This is the section where Vex Ventures separates from the pack.

- **Char-by-char headline reveal.** `AnimatedHeading` splits by `\n` into lines, then each line into characters. Each char is an inline-block `<span>` with CSS transitions on opacity + transform.
- **Per-char animation:** opacity `0 → 1`, transform `translateX(-18px) → translateX(0)`. Each character transition: **500ms**.
- **Stagger formula:** delay for any char = `(lineIndex * lineLength * charDelay) + (charIndex * charDelay)`, where `charDelay = 30ms`. The whole sequence starts after a `200ms` initial delay.
- **Spaces** are rendered as `&nbsp;` (non-breaking space). This matters: with `-0.04em` negative tracking, regular spaces collapse oddly between spans. The non-breaking space preserves rhythm.
- **Subheading:** `FadeIn` at `800ms` delay, `1000ms` duration. Pure opacity transition.
- **Button row:** `FadeIn` at `1200ms` delay, `1000ms`.
- **Tag card:** `FadeIn` at `1400ms` delay, `1000ms`.
- **Delay ladder:** `0 / 800 / 1200 / 1400` — exact, intentional, audible. Each element gets its own moment, none stack on top of another.
- **Implementation:** zero animation library. Vanilla CSS transitions on inline-block spans, triggered via React `useState` + `setTimeout`. The `FadeIn` is a 20-line wrapper.

> **Fingerprint flag:** Most designs in this batch reach for Framer Motion. Vex Ventures explicitly does not. The whole motion vocabulary is `setTimeout + React state + CSS transition-opacity`. This is a *signal* — either a deliberate weight budget decision or a craft-engineer signature.

## Interaction patterns

- "Start a Chat" appears **twice**: once in the navbar (top-right) and again as the primary hero CTA. This is intentional conversion redundancy — the user can act before or after consuming the headline.
- The hero version of "Start a Chat" is identical styling: white bg, black text, `rounded-lg`, `font-medium`. No subtle variation. The repetition itself is the cue.
- "Explore Now" uses the dark liquid-glass with `border-white/20`, and on hover inverts to `white bg + black text`. This is a glass-to-solid swap, not a tint shift — visually decisive.
- Nav links hover to `gray-300` — same color as the subheading, so the hover state reads as "secondary mode," consistent with the type hierarchy.
- No visible focus states are specified — gap to address in any real build.
- No `prefers-reduced-motion` fallback specified — another gap.

## Information architecture

- **Single page.** No scroll story, no sections below the fold.
- **Nav: Story, Investing, Building, Advisory.** Four items — matches the modern minimum (3–5 nav items, foundations guidance).
- The tag card "Investing. Building. Advisory." restates **three of the four** nav items as the verbal brand essence. "Story" is the about/founder page; the other three are the actual offering.
- This double-encoding (nav + tag) means the brand triple is repeated 3 times in a single viewport: nav links, hero CTA contexts, tag card. Mnemonic density without visual clutter.

## Copy & voice

- Headline: `"Shaping tomorrow\nwith vision and action."` — declarative future-tense, line break before "with" to give "tomorrow" the line.
- Subhead: `"We back visionaries and craft ventures that define what comes next."`
- Tag: `"Investing. Building. Advisory."` — three nouns, three periods, no conjunctions. The most VC-coded line on the page.
- CTAs: `"Start a Chat"` (warm, conversational — not "Get in Touch") and `"Explore Now"` (a vague verb but a confident one).
- Voice register: confident, brief, future-tense, no jargon (no "ecosystem," "synergy," "AI-native"). The kind of restraint that signals "we don't need to oversell."

**Three best lines verbatim:**
1. "Shaping tomorrow with vision and action."
2. "We back visionaries and craft ventures that define what comes next."
3. "Investing. Building. Advisory."

## Tech signals

- **Stack:** React + TypeScript + Vite + Tailwind. Standard 2025/2026 craft stack.
- **No animation library.** Vanilla CSS transitions, React state, `setTimeout`. Framer Motion *conspicuously absent*.
- **AnimatedHeading component:** splits string by `\n` → lines → chars; renders inline-block spans; toggles a `visible` state after `initialDelay`; computes per-char delay from `(lineIndex * line.length * charDelay) + (charIndex * charDelay)`.
- **FadeIn component:** ~15 lines — `useState(false)` → `setTimeout(() => setVisible(true), delay)` → wrap children in a div with `transition-opacity` and inline `transitionDuration`.
- **No icon library used in hero** (lucide-react is mentioned but unused).
- **Liquid-glass CSS** uses `backdrop-filter: blur(4px)` plus a `::before` pseudo-element with masked gradient border (the now-canonical "1px gradient frame" trick using `-webkit-mask` with `mask-composite: xor`).
- **Video:** `<video>` element with `autoplay loop muted playsInline`, `object-cover`, `absolute inset-0`. No `poster` mentioned — possibly a perf gap.

## What's reusable

1. **Vanilla char-by-char heading animation.** ~40 lines of React; works with zero npm deps beyond React. Stagger formula `(lineIndex * lineLength * charDelay) + (charIndex * charDelay)` is the key insight — gives line-aware stagger, not just flat character-index stagger.
2. **Dark liquid-glass variant** (`rgba(0,0,0,0.4)` + `0.3/0.1` border stops) — specifically for **bright or varied background video**. Add to the liquid-glass token system as a `--glass-dark` variant.
3. **Delay-ladder timing on independent elements** (`200 / 800 / 1200 / 1400ms`). Each element gets its solo. Use this when the hero is short enough that the entrance choreography *is* the first scene.
4. **Same-CTA-twice pattern.** Top-nav "Start a Chat" + hero "Start a Chat" — identical styling, no decoration variation. Conversion redundancy without visual noise.
5. **Bottom-aligned hero with empty middle.** `flex-1 flex flex-col justify-end` + `pb-12 lg:pb-16` for the container, content pushed to bottom. Works *only* when the background carries the middle (video, gradient, mesh).
6. **`&nbsp;` between span chars** to preserve negative letter-spacing rhythm. Footnote-tier but critical for char-stagger animations on tight tracking.
7. **Nav vocabulary as brand mnemonic** — the tag card restates 3 of 4 nav items. Repeat without redundancy.
8. **Single-typeface discipline.** Inter at weights 300, 400, 500, 600 covers everything — no display face, no mono. The 300/font-light tag plays off the 400/font-normal headline.

## What's NOT working

1. **No `prefers-reduced-motion` fallback.** The char-by-char animation is the entire arrival experience; for motion-sensitive users it should snap to final state on the 200ms initial frame.
2. **The video plays raw with no overlay** — explicitly noted as a feature. But this means contrast on the headline is gambling on whatever frame is playing. A reader hitting a bright frame mid-animation could lose the first character or two against the video. A whisper-thin `bg-black/15` overlay or vignette would buy contrast without dimming the brand.
3. **`text-4xl` on mobile is small for a hero headline** — only ~36px. Foundations recommend `clamp(2.5rem, 6vw, 5rem)` for fluid scaling. The fixed Tailwind breakpoint ladder feels coarse here, especially since the headline carries the whole page.
4. **No secondary call to "explore" content** — "Explore Now" goes... where? Single-page sites with this CTA usually scroll-trigger a follow-up section. Here it likely links elsewhere, but the destination is not specified.

## Steal-list for future builds

- **Hero recipe:** bottom-aligned 2-col on lg, `flex-1 flex flex-col justify-end`, navbar at top, tag card bottom-right, headline bottom-left. Works for any single-statement brand page.
- **Motion recipe:** vanilla char-stagger via React `useState` + `setTimeout` + inline-block spans with `transition: opacity 500ms, transform 500ms`. Bundle: ~40 lines, zero deps.
- **Color recipe:** dark liquid-glass (`rgba(0,0,0,0.4)`, blur 4px, soft `0.3/0.1` gradient frame) for content surfaces over bright or varied imagery/video.
- **Type recipe:** Inter at four weights (300/400/500/600), `-0.04em` tracking on display headline, `font-normal` on the headline itself for restraint over impact.
- **Delay ladder pattern:** `0 / 800 / 1200 / 1400` ms entrance choreography — let each element have its own moment when there are only four of them on the page.
- **CTA redundancy:** identical primary CTA in nav and hero, no styling variation. Trust the repetition.

## Open questions

- Does "Explore Now" link to a separate page, or trigger an in-page modal/scroll? Single-page hero suggests modal or external route.
- Is there a mobile-only treatment for the headline beyond the responsive sizes? `text-4xl` (~36px) might want a fluid clamp instead.
- Does the video have a poster image for slow connections, and is there an `autoplay` failure fallback (Safari low-power mode)?
- Why no `prefers-reduced-motion` branch — oversight or deliberate "this animation is short enough"?
- Why specifically `30ms` charDelay and `500ms` per-char duration? Tested values or arbitrary defaults? (Math: 30-char line takes ~900ms entrance, comparable to the 800ms subheading delay — feels chosen.)
- Is the navbar planned to be sticky / show solid background on scroll, or does this site have nothing to scroll to?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
