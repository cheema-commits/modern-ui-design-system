# Prisma — Design Extraction

**Source:** User paste, batch 1, item 3 of 56
**Captured:** 2026-05-28
**Category:** Studio portfolio / Creative collective
**One-line essence:** Cinematic creative-studio site led by a colossal cream wordmark.

## First impression

Quiet confidence verging on theatrical. The page opens on a full-bleed video framed by inset rounding so the hero reads as a "card on a black stage," topped by a hanging black pill navbar — the chrome itself feels like proscenium framing. A 19–26vw "Prisma" wordmark in warm cream (#E1E0CC) sits the bottom of the frame, accompanied by founder-voice copy. Three sections only: Hero, About, Features. Sparse to dense, dark throughout, with a single brand cream as the only chromatic decision.

## Layout & composition

- **3 sections**: Hero (full viewport, video bg) → About (max-w-6xl card on black) → Features (4-col card grid, min-h-screen)
- **Inset hero framing**: section uses `p-4 md:p-6` and inner container has `rounded-2xl md:rounded-[2rem]` + `overflow-hidden`. This produces the signature "card on dark stage" hero — a recent counter to edge-to-edge heroes
- **Hero bottom-alignment**: content positioned `absolute bottom-0 left-0 right-0` rather than vertically centered — gives the giant wordmark a stage to sit on
- **12-column hero grid**: 8 cols for the "Prisma" display heading / 4 cols for description paragraph + CTA. This asymmetric split (instead of centered title + centered subtitle) is what makes it feel editorial rather than SaaS
- **About card**: `bg-[#101010]` inner card with `max-w-6xl`, centered text — a small island of slightly lifted surface on the black background. Subtle elevation via tint, not shadow (correct dark-mode practice per color-systems doc)
- **Features grid**: 4 cards switching `1-col (mobile) → 2-col (md) → 4-col (lg)`, fixed `lg:h-[480px]`, gaps tighten on larger screens (`gap-3 sm:gap-2 md:gap-1`) — unusual reverse-gap pattern that pulls cards into a unified block on desktop
- **Section rhythm**: sparse (single wordmark) → medium-dense (Marcus Chen statement) → dense (4 product cards). Textbook density alternation
- **Hanging-pill navbar**: `bg-black rounded-b-2xl md:rounded-b-3xl`, top-center, hanging *from* the top edge of the hero — not floating below it. This is the design's most copyable chrome detail

## Typography

- **Display + body**: Almarai (weights 300/400/700/800) is the global default — a humanist sans with bilingual roots, slightly warmer than Inter, mostly invisible in body
- **Editorial accent**: Instrument Serif (italic only) used as a single-phrase inline italic inside the About heading via the `WordsPullUpMultiStyle` component. This is the classic 2024–2026 sans+serif-italic moment
- **Hero wordmark**: clamp-like responsive cascade `text-[26vw] sm:text-[24vw] md:text-[22vw] lg:text-[20vw] xl:text-[19vw] 2xl:text-[20vw]` with `font-medium leading-[0.85] tracking-[-0.07em]`. Tracking -0.07em is at the aggressive end of the typography-foundation guidance (-0.06em at 128px); leading 0.85 is below the 0.95–1.1 display recommendation — both choices serve the "wordmark as logo" reading
- **Asterisk detail**: superscript `*` on the final "a" of "Prisma" positioned with `absolute top-[0.65em] -right-[0.3em] text-[0.31em]` — a footnote-style flourish that signals craft and editorial pedigree
- **About heading scale**: `text-3xl sm:text-4xl md:text-5xl lg:text-6xl xl:text-7xl` with `leading-[0.95] sm:leading-[0.9]` — fluid scale but stepped (not clamp). Mixes Almarai normal + Instrument Serif italic + Almarai normal across three segments inside a single visual sentence
- **Body**: `text-xs sm:text-sm md:text-base` is the workhorse size, with `line-height: 1.2` on the hero description — tighter than the 1.4–1.6 body recommendation, but the description is short enough (3 lines max) that it functions as caption-text, not reading text

## Color

- **Background**: `#000` (true black) globally — OLED-friendly, dramatic. The brief leans into the "elevation = lighter tint" principle: About surface is `#101010`, Features cards are `#212121`
- **Cream brand**: TWO cream values used interchangeably — `#E1E0CC` via inline styles, `#DEDBC8` as the Tailwind `primary` token. This is a **system smell** (see "What's NOT working")
- **Navbar links**: `rgba(225, 224, 204, 0.8)` resting → `#E1E0CC` hover — opacity-based hover state on the same hue, classic restrained pattern
- **Supporting grays**: `text-gray-400`, `text-gray-500` for secondary metadata in feature cards and the muted second line of the Features header
- **Check icons**: `text-primary` (cream) — no semantic green. Even though Check from lucide-react would naturally trend green-success, the brief uses cream to preserve mono+single-accent discipline
- **Net palette**: 3 surfaces (black / #101010 / #212121), 1 brand cream (with the dual-token caveat), 2 supporting grays, transparent overlay blacks for the hero video. Six color decisions total. Very disciplined

## Motion

- **WordsPullUp (foundational)**: text split on spaces, each word becomes a `motion.span` sliding from `y:20` to `y:0` with `0.08s` stagger, triggered by `useInView({ once: true })`, easing `[0.16, 1, 0.3, 1]` (the "decisive arrival" out-expo-ish curve from the motion-foundations doc)
- **WordsPullUpMultiStyle**: same animation primitive but accepts an array of `{text, className}` segments so per-word styling (italic + serif vs. normal sans) can co-exist inside a single pull-up choreography. The component flattens, splits each segment by spaces, preserves segment className per word, then animates. Container is `inline-flex flex-wrap justify-center`
- **AnimatedLetter (scroll-linked)**: each character of the About body paragraph gets its own `motion.span` whose opacity is `useTransform`-driven by scroll progress. `useScroll` with `offset: ['start 0.8', 'end 0.2']`; per-character `charProgress = index / totalChars`; opacity range `[charProgress - 0.1, charProgress + 0.05]` mapped to `[0.2, 1]`. Produces a left-to-right "reading reveal" tied to scroll position — feels like the page itself is reading the paragraph to you
- **Card entrance**: `scale: 0.95 → 1` + fade, `useInView({ once: true, margin: "-100px" })`, `0.15s` stagger between cards, easing `[0.22, 1, 0.36, 1]` (the standard "premium ease-out" curve)
- **CTA microinteraction**: `hover:gap-3` (gap widens between label and circle) + `group-hover:scale-110` (the embedded black circle pops). Two-property compound hover beats one — the gap-widening is the more novel half
- **Hero description + CTA reveal**: fade up from `y:20`, delays `0.5s` and `0.7s` respectively, same `[0.16, 1, 0.3, 1]` easing — a deliberate 200ms gap that lets the description settle before the CTA arrives

## Interaction patterns

- **Hanging-pill navbar**: `bg-black rounded-b-2xl md:rounded-b-3xl px-4 py-2 md:px-8`. Hangs from the top edge of the hero card, only bottom corners rounded. 5 nav items with `gap-3 sm:gap-6 md:gap-12 lg:gap-14` — extreme gap variation from mobile to large desktop. Resting link color is alpha-reduced cream, hover is full opacity
- **"Join the lab" CTA**: bg-primary (cream) pill with embedded black circle (`w-9 h-9 sm:w-10 sm:h-10`) containing a white ArrowRight icon. The circle is *inside* the pill, not adjacent — a "nested affordance" pattern. Hover compound: `gap` widens + circle scales 110%
- **"Learn more" links**: ArrowRight icon rotated `-45deg` to point up-and-right — visual code for "open / detail / outbound" without being a literal external-link icon
- **Checklist items**: Check icon from lucide-react in cream (`text-primary`), description in `text-gray-400` — checklists used as feature affordances inside cards, not as form state
- **No menu toggle, no scroll-effect on nav, no command-k**: this is a portfolio. The visible nav is the navigation

## Information architecture

- **Three sections only**: Hero (identity), About (founder credibility), Features (the product/programs).
- **Primary nav**: Our story / Collective / Workshops / Programs / Inquiries — collective-language, not corporate
- **Reading flow**: linear single-scroll, no jumps, no anchors
- **Above the fold**: full wordmark + tagline + CTA. No social proof, no logo strip, no metrics — confidence over evidence
- **Implied depth**: 5 nav items suggest a multi-page site, but the visible page is the homepage only — typical studio portfolio shape

## Copy & voice

- **Voice**: founder-led, declarative, cinematic. First-person singular ("I am Marcus Chen,") not the editorial "we"
- **Tone**: considered, craft-driven, cinema-adjacent — references "Berlin-based production house", "festivals", "color grading, visual effects, and narrative design"
- **Headline pattern**: declarative ID statement → credential burst → capability list, all in one sentence with mid-sentence italic emphasis on the most identity-bearing phrase

3 best lines verbatim:

1. "Prisma is a worldwide network of visual artists, filmmakers and storytellers bound not by place, status or labels but by passion and hunger to unlock potential through our unique perspectives."
2. "I am Marcus Chen, a self-taught director. I have skills in color grading, visual effects, and narrative design."
3. "Studio-grade workflows for visionary creators. Built for pure vision. Powered by art."

The last is the most steal-worthy template: `[positioning claim]. Built for [audience]. Powered by [ethos].`

## Tech signals

- **Build**: Vite + React 18 + TypeScript + Tailwind CSS 3 — the 2025/2026 default studio stack
- **Motion**: framer-motion (now `motion` package, but project uses framer-motion naming). Four primitives: `motion.span`, `useInView`, `useScroll`, `useTransform`
- **Icons**: lucide-react (ArrowRight, Check). Two icons total — restraint
- **Media hosting**: CloudFront MP4s (`d8j0ntlcm91z4.cloudfront.net`). Images proxied through `images.higgs.ai` for WebP conversion + resizing (`?default=1&output=webp&w=1280&q=85`)
- **Video attributes**: `autoPlay loop muted playsInline object-cover` — the four required attributes for autoplay on iOS Safari (`playsInline` is the one most teams forget)
- **Noise overlays**: two inline SVG `feTurbulence` filters as Tailwind utility classes — `.noise-overlay` (baseFreq 0.85, numOctaves 3) for hero video, `.bg-noise` (baseFreq 0.9, numOctaves 4) for Features. Higher octaves = more detailed noise. Both delivered as data-URI SVG — zero network round-trips
- **No mention of**: dark/light toggle (it's dark-only), prefers-reduced-motion fallback (a gap — see critiques), font preloading strategy (Google Fonts CDN, not self-hosted)

## What's reusable

1. **Hanging-pill navbar recipe**: `bg-black rounded-b-2xl px-4 py-2`, absolute top-center, sits over an inset rounded hero container. Five short nav items, alpha-cream resting, full-cream hover, gap scales aggressively from `gap-3` mobile to `gap-14` desktop
2. **Inset hero framing**: section gets `p-4 md:p-6`, inner container gets `rounded-2xl md:rounded-[2rem] overflow-hidden`. Turns any full-bleed video/image hero into a "card on a stage" without code beyond two utility classes
3. **WordsPullUpMultiStyle component**: split-by-segment-then-by-word architecture that allows mixed sans/serif styling inside a single pull-up animation. Reusable across any heading where you want italic-mid-sentence editorial emphasis
4. **AnimatedLetter scroll-opacity**: per-character `useTransform` mapping scroll progress to `[0.2, 1]` opacity. The math: `charProgress = i / total`, range `[charProgress - 0.1, charProgress + 0.05]`. Produces "page reading itself" effect tied to scroll
5. **Compound CTA hover**: `hover:gap-3` (gap widens) + `group-hover:scale-110` on embedded shape. Two simultaneous transforms feel richer than one. The widening gap is the more novel half
6. **Nested-affordance CTA**: pill button with an embedded contrasting circle containing the arrow icon. The circle is *inside* the pill, not appended — creates a "button within a button" double affordance
7. **Tint-based surface elevation**: `#000` base / `#101010` card / `#212121` card-of-card. Three step-ups via tint instead of shadow — correct dark-mode practice
8. **Asterisk wordmark footnote**: superscript `*` positioned absolutely on the last character via `top-[0.65em] -right-[0.3em] text-[0.31em]` — em-relative units make it scale with the wordmark
9. **Mono+single-cream palette discipline**: even semantic icons (Check) use brand cream instead of semantic green. Preserves the visual identity at the cost of conventional success-state legibility — a deliberate trade
10. **Density-alternating 3-section layout**: sparse hero → medium About → dense Features. Three sections, no logo strip, no testimonials, no pricing — studio confidence

## What's NOT working

1. **Dual cream tokens (#E1E0CC vs #DEDBC8)** — the brief explicitly says cream text is `#E1E0CC` (inline style) while Tailwind's `primary` is `#DEDBC8`. These are perceptually close but **not the same**. Why it matters: the moment two cream tokens exist, someone will accidentally use them next to each other and the boundary will show as a 2–3 step OKLCH lightness difference under bright displays. Fix: pick one (the Tailwind token), delete the inline-style override, refactor all `style={{ color: '#E1E0CC' }}` to `text-primary`. This is the classic "two near-identical brand colors because no one consolidated" mistake the color-systems doc calls out (see "no semantic layer" anti-pattern). It also smells like a designer-vs-developer handoff issue: the designer specified one cream in Figma, the developer set up the Tailwind token from a screenshot

2. **No `prefers-reduced-motion` fallback called out**. The brief has at least four motion primitives (pull-up, multi-style pull-up, scroll-linked letter opacity, card scale-in) and zero mention of reduced-motion handling. The motion-foundations doc is explicit: "Always respect `prefers-reduced-motion`. Not optional." The scroll-linked AnimatedLetter is the worst offender — for vestibular-sensitive users, per-character opacity shifts driven by scroll position can be triggering. Minimum: wrap the variants in `useReducedMotion()` and short-circuit to opacity 1, no transforms

3. **Hero body line-height is too tight for actual reading**. `line-height: 1.2` on a 3-line description paragraph is editorial-display territory; body-foundation guidance is 1.4–1.6. At desktop `text-base` (~16px), 1.2 leading produces ~19px line distance — tight enough that descenders touch ascenders below them. Acceptable for short caption-style copy, but the paragraph crosses into "actual reading" territory. Loosen to 1.35–1.4

## Steal-list for future builds

- **Hero recipe**: full viewport + inset padding (`p-4 md:p-6`) + inner rounded container (`rounded-2xl md:rounded-[2rem] overflow-hidden`) + background video/image + noise overlay (mix-blend-overlay 0.7) + gradient overlay (from-black/30 via-transparent to-black/60) + hanging-pill navbar + 12-col bottom-aligned content. The whole "card on stage" hero is replicable in <50 lines
- **Section rhythm recipe**: 3 sections, sparse → medium → dense, dark throughout, tint-based surface elevation. No logo strip, no testimonials. Use when brand confidence > evidence
- **Motion recipe**: WordsPullUp (entry) + WordsPullUpMultiStyle (entry with mixed styles) + AnimatedLetter (scroll-tied opacity) + card stagger (scale + fade). Four named motion primitives that can be reused across any portfolio. Always with `[0.16, 1, 0.3, 1]` or `[0.22, 1, 0.36, 1]` as the easing palette
- **Type recipe**: humanist sans default (Almarai or Inter or Söhne) + serif-italic accent (Instrument Serif / Reckless Italic) used only inside a single mid-sentence phrase, surfaced via a multi-style splitting component
- **Color recipe**: true-black background, three-step tint-elevation surfaces (#000 / #101010 / #212121), single brand cream, two supporting grays. Six color decisions total. Even semantic states (success Check icon) use brand color, not semantic green
- **CTA recipe**: pill with embedded contrasting circle holding the arrow. Compound hover: gap-widen + scale. Use `group` + `group-hover:` Tailwind utilities to choreograph both at once
- **Noise overlay recipe**: two SVG `feTurbulence` data-URIs as utility classes — one for video overlay (baseFreq 0.85, octaves 3, blend overlay 0.7), one for section background (baseFreq 0.9, octaves 4, opacity 0.15). Zero network cost, infinite reuse

## Open questions

- Is there a mobile menu? The brief says nav items just shrink (`text-[10px] sm:text-xs md:text-sm`, `gap-3 sm:gap-6`) — no hamburger pattern mentioned. With 5 items at 10px on mobile, that's borderline legible. Does the design break, or accept the squeeze?
- What happens when the hero video fails to load? No poster image, no fallback gradient mentioned
- Are the videos preloaded or lazy? Two CloudFront MP4s in the document — without `preload="metadata"` or lazy loading, this is heavy on LCP
- The asterisk on the "a" of Prisma — does it link to a real footnote/note somewhere on the page, or is it pure typographic flourish? If pure flourish, it's a craft signal; if it links, it's an editorial device
- Why two cream tokens? Genuine question — does `#E1E0CC` get used in *contexts* where `#DEDBC8` reads too cool (e.g., over the video where the warm gradient pulls it cool)? If so, that's a defensible context-dependent color choice and the system needs a `primary-warm` token. If not, it's a consolidation bug

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
