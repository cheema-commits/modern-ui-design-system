# RIVR — Design Extraction

**Source:** User paste, batch 1, item 24 of 56
**Captured:** 2026-05-29
**Category:** DeFi product landing (glassmorphism hero)
**One-line essence:** Page-as-card video hero with cutout corner cards over alpha-blended navy.

## First impression

RIVR opens with a deliberately "framed" sensation — the entire viewport is padded by a `p-3 md:p-5` gutter of soft `#f0f0f0` background, inside of which a `max-w-[1536px]` rounded `rounded-[1.5rem] md:rounded-[3rem]` card holds the full-bleed looping video. The page itself reads like a single physical card sitting on a soft mat, an aesthetic decision familiar from Axion Studio (#15) but pushed harder here by the heavier mobile corner radius and the more aggressive glassmorphism overlays. The first beat that hits the eye is the centered display headline "Fluid Asset Streams" in a `text-[80px]` Helvetica Regular at a near-mid-gray `#5E6470`, which sits as a clean, unbold lockup over what feels like underwater B-roll. The vibe is calm-confident DeFi — closer to financial-product-as-fine-jewelry than crypto-bro-launch. The "Fluid Staking" pill with a Sparkles glyph signals AI/automation adjacency without leaning on the AI-native visual language. Beneath that quiet center, two floating glass cards anchor the bottom corners: the stat card on the left ("5.2K Active Yielders" plus a "Join Discord" pill) and a documentation entry-point on the right that uses one of the most distinctive structural moves in the entire batch — a faux-cutout that makes the bottom-right card appear to have been carved INTO the parent rounded container rather than sitting on top of it. The motion choreography is restrained (opacity fade + 20px translates staggered at 0.2s, 0.4s) but the layout itself carries the energy. Compared to other motion-site batch members, RIVR feels like the financial-product variant of motionsites — the CloudFront video confirms the platform lineage but the rounded-page-card composition and inverted-corner mask take it visually further than the standard fullbleed-video-with-headline pattern.

## Layout & composition

The structure is a **page-as-card** pattern: a `min-h-screen` body in `bg-[#f0f0f0]` wraps a single `h-screen flex items-center justify-center p-3 md:p-5` container, which in turn holds the actual `<section>` at `max-w-[1536px] h-full rounded-[1.5rem] md:rounded-[3rem] overflow-hidden`. The outer 12–20px gutter of `#f0f0f0` is what gives the design its "framed" quality. Inside that section, three layers stack:

1. **z-0 video plane** — `absolute inset-0 w-full h-full object-cover object-[65%] lg:object-center`. The `object-[65%]` on mobile and `lg:object-center` on desktop is a tasteful piece of responsive object-positioning: it nudges the video framing to keep the subject of interest visible when the aspect ratio narrows.
2. **z-10 content layer** — vertical flex column holding the nav at top, centered hero text in `pt-8 px-6 text-center max-w-4xl`, and two bottom-anchored absolutely-positioned cards.
3. **z-10 corner accents** — the BottomLeftCard (glass) and BottomRightCorner (cutout-style solid card) anchor the lower edge, creating an asymmetric composition that opens space in the bottom-center for the video subject.

The headline lockup uses `max-w-4xl` (56rem / ~896px) which is generous for a 4-word headline at `lg:text-[80px]` — meaning the headline width is constrained by text length, not container. The paragraph below tightens to `max-w-xl` (36rem / ~576px), enforcing a comfortable reading column even though the parent is much wider. This is hierarchy through container width as well as type size.

The two bottom cards apply asymmetric positioning rules:
- **BottomLeftCard** sits `bottom-28 right-4 left-auto` on mobile (top-right area of the lower band) but flips to `md:left-6 md:right-auto md:bottom-6` then `lg:bottom-10 lg:left-10` on larger screens. Mobile-to-desktop position inversion is a notable signal of mobile-first care.
- **BottomRightCorner** stays `bottom-0 right-0` flush against the inner container's corner, claiming the corner real estate.

The headline–subhead–badge stack obeys the canonical hero rule: badge (small accent), display (the protagonist), paragraph (the supporting commentary). The whole composition is **reading pattern: Z** — eye enters top-center (badge → headline → subhead), drops to the bottom-left card (stat + CTA), then exits to bottom-right (documentation portal).

## Typography

This is **the first design in the batch using a single typeface for everything**, no serif, no mono — Helvetica Regular only, loaded as a webfont from onlinewebfonts.com with the full `eot/woff2/woff/ttf/svg` legacy fallback chain. The choice is significant. Helvetica as the only family signals a deliberate "no-design design" — a Swiss-grotesque neutrality that lets the composition and glass do the talking. It also lands the brand in a different lineage from the geometric-sans (Geist) or humanist-sans (Inter/Söhne) batches we've seen.

The type scale is restrained:
- **Display (h1)**: `text-4xl sm:text-5xl md:text-6xl lg:text-[80px] font-normal tracking-tight leading-[1.05]` — Note `font-normal` (400), not bold or semibold. This is a deliberate choice — Helvetica at 80px regular reads thinner than the typical 500–600 weight modern hero. Combined with `tracking-tight` (~`-0.025em`) and `leading-[1.05]`, the display has the classic Helvetica condensed-look feel without actually being condensed. Color is `#5E6470`, a mid-gray-blue that sits visually behind the video — a counterintuitive choice (most hero copy is high-contrast) that makes the text feel embedded in the page rather than floating above it.
- **Subhead (p)**: `text-sm sm:text-base md:text-lg text-[#5E6470] opacity-80 leading-relaxed max-w-xl font-normal`. Same color as display, dropped to 80% opacity. `leading-relaxed` (1.625) is generous for marketing prose.
- **Badge label**: `text-[14px] font-normal text-[rgba(30,50,90,0.9)]` — note the shift from `#5E6470` (hero text) to the navy alpha family (UI text).
- **Nav links**: `text-[rgb(45,45,45)] font-normal text-sm` — yet a third near-black color (45,45,45) for the nav, distinct from both the hero gray and the navy.
- **Stat metric**: `text-2xl md:text-3xl font-normal text-[rgba(30,50,90,0.9)] tracking-tight` — same regular weight, just larger size, holding to the discipline of single-weight typography.
- **Stat caption**: `text-[10px] md:text-[12px] font-normal uppercase tracking-wider text-[rgba(30,50,90,0.6)]` — caps with `tracking-wider` for the only optical adjustment that mimics small-caps.

Crucially: **every line in the design uses `font-normal`** (weight 400). There is no `font-medium`, no `font-semibold`, no `font-bold`. Hierarchy is created entirely through **size, color, opacity, and capitalization** — never weight. This is the most disciplined typographic move in the design and a reusable doctrine for Helvetica-led work: don't add weights, the eye reads weight differences as wrong-Helvetica.

## Color

The palette is a **single-hue alpha-blending system** anchored on one navy: `rgb(30, 50, 90)`. Every UI element that isn't background, video, or the hero copy itself samples an alpha value from this hue:

- Icons: `rgba(30,50,90,0.8)` (Sparkles, ArrowUpRight on documentation)
- Button bg primary: `rgba(30,50,90,0.8)` (Book Demo nav button)
- Button hover: `rgba(30,50,90,1)` (full opacity)
- Badge / stat numeric text: `rgba(30,50,90,0.9)`
- Documentation title: `rgba(30,50,90,0.95)`
- Captions / sublabels: `rgba(30,50,90,0.6)`
- Borders: `rgba(30,50,90,0.1)` and `rgba(30,50,90,0.2)` for the icon circle border
- Icon backgrounds: `rgba(30,50,90,0.05)` (very faint, for the doc card's icon disc) and `rgba(30,50,90,0.1)` (for the join discord button's icon disc)

This is a **9-step alpha ramp on a single hue** — 0.05 / 0.1 / 0.2 / 0.6 / 0.8 / 0.9 / 0.95 / 1.0. Functionally identical to a Radix 12-step ramp but constructed via alpha instead of distinct hex codes. The discipline is extreme: there's no second accent, no semantic green/red, no warning yellow. Everything UI is navy-with-opacity, and the only colors that break the family are:

- Page background `#f0f0f0` (warm-cool neutral, sits between #eee and #f1)
- Hero text `#5E6470` (mid gray with subtle blue tilt — a desaturated cousin of the navy)
- Nav links `rgb(45,45,45)` (near-black, oddly different from the navy family)
- White and `bg-white/30 backdrop-blur-xl` for the left card glass
- `bg-white/60` for the badge glass

The fact that `bg-white/30` is the standard glass and `bg-white/60` is the badge means **glass opacity itself is a hierarchy tool** — the more opaque, the more "promoted" the element.

This is **the alpha-on-single-hue palette doctrine**, and it's the strongest color move in the batch. It's a different solution to the "one brand color, used everywhere" rule from foundations: instead of using `--brand-9` as a solid, sample alpha values from a single rgb root to manufacture an entire scale.

## Motion

Motion is purposefully sparse. Three entrance choreographies and two interactive states:

**Entrance staggered cascade:**
- HeroBadge: `opacity 0→1, y 20→0`, `duration 0.6, ease 'easeOut'`, no delay — fires first
- Headline: `opacity 0→1, scale 0.98→1`, `duration 0.8, delay 0.2`
- Subhead: `opacity 0→1`, `duration 0.8, delay 0.4` (no scale)
- BottomLeftCard: `opacity 0→1, x −20→0`, `duration 0.8, delay 0.2` — slides in from the left edge
- BottomRightCorner: `opacity 0→1, y 20→0`, `duration 0.8, delay 0.4` — rises from below

Total stagger window: ~0.6 + 0.4 = 1.0 seconds end-to-end. The 0.2s offset between elements is the canonical "sequential reveal" timing — enough to read intent, not so much it feels slow.

The headline gets `scale 0.98→1` (a 2% scale-up entrance). This is Emil Kowalski's "breathing" intro — barely perceptible, but it gives the headline a subtle "settling in" feel. The subhead does NOT get scale, only fade — preserving the headline's status as the protagonist.

**Interactive states:**
- All primary buttons (Book Demo, Join Discord): `whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.98 }}` — the canonical 2% up on hover, 2% down on press. Restrained, won't read as bouncy.
- ChevronRight on nav dropdown hints: `transition-transform group-hover:translate-x-0.5` — 2px lateral nudge on hover, a quiet "the dropdown is over there" signal.

**Missing motion (intentional):**
- No scroll-driven animation on hero (it's a single fold, no scroll narrative)
- No parallax on the video
- No looping motion graphics on cards
- No backdrop animation (the video provides all background movement)

This is **motion in service of arrival and feedback, nothing more**. The video does the visual heavy lifting; the React animations exist to onboard the eye into the static composition.

## Interaction patterns

- **Nav dropdown affordances**: Items with `hasDropdown` (Economics, Governance) show a ChevronRight that translates 0.5 units on hover. No actual dropdown menu is specified, but the affordance is there — a hint that the production version would have flyouts.
- **Group-based hover propagation**: The outer `<section>` carries a `group` class, which suggests the design anticipates a hover-driven effect on the whole hero (cursor-near-card glow, button reveal on idle). The brief doesn't spec it, but the class is reserved.
- **Pill button anatomy**: Both primary CTAs (Book Demo, Join Discord) use the same pill-button pattern: `flex items-center rounded-full pl-1.5/pl-2 pr-4/pr-5/pr-6 py-1.5/py-2 gap-2/gap-3` with an icon-in-disc on the left and a text label on the right. This is a **two-color disc pill**: the disc background sits between the button background and the page, providing a chromatic break that reads as "this is the action target."
  - Book Demo: navy button + `bg-white/20` disc + white icon
  - Join Discord: white button + `bg-[rgba(30,50,90,0.1)]` disc + navy icon
  - They're chromatic mirrors of each other — same anatomy, inverted color logic.
- **Documentation card** is a hover-link composite: ArrowUpRight icon-disc on the left (decorative, no hover state specified) and the "Library + ChevronRight" cluster on the right (hover changes text color from `rgba(30,50,90,0.6)` to `rgba(30,50,90,0.8)`).
- **Cursor signals**: `cursor-pointer` is applied on nav items and the Library link, telegraphing interactivity at the OS level.

## Information architecture

The hero is the entire page (this brief covers only the hero, no scroll). The IA above the fold:

1. **Top nav**: Ecosystem · Economics ▾ · Developers · Governance ▾ — four primary categories. The two with dropdowns suggest deeper nav for the things that have multiple sub-products (Economics may include staking yield, fee structures, tokenomics; Governance may include voting, proposals, treasury).
2. **Right-rail CTA**: "Book Demo" — singular CTA, no secondary "Sign Up" or "Read Docs" at the top. The CTA on a DeFi product asking visitors to book a demo (not "Start Earning" or "Connect Wallet") signals a B2B / institutional posture, not a consumer crypto product.
3. **Hero copy**: "Fluid Asset Streams" + "Access Smart Vaults, stake RIVR, NFTs, transform rigid holdings into liquid cash instantly." — the four product areas (Smart Vaults, RIVR staking, NFT support, liquidity transformation) are packed into one sentence.
4. **Floating stat (BottomLeftCard)**: "5.2K Active Yielders" + Join Discord — social proof number + community CTA.
5. **Documentation portal (BottomRightCorner)**: "Documentation / Library →" — developer / power-user entry point.

The two corner cards split audience: left card targets the community / yield-curious user (Discord, headline metric of active users); right card targets the technically-oriented user (docs library). It's a clean two-track entry-funnel design — one path for participants, one path for builders.

## Copy & voice

- **Headline**: "Fluid Asset Streams" — three words. Metaphor-forward (fluid suggests both DeFi's liquidity concept and the literal video of flowing water/liquid). "Streams" pulls double duty: streaming payments / streaming finance (a real DeFi vertical) and the visual metaphor.
- **Badge**: "Fluid Staking" — reinforces the fluid metaphor, narrows to a product feature.
- **Subhead**: "Access Smart Vaults, stake RIVR, NFTs, transform rigid holdings into liquid cash instantly." — this sentence does heavy lifting. It lists product surfaces (Smart Vaults, stake RIVR, NFTs) and ends on the benefit ("transform rigid holdings into liquid cash instantly"). The grammar is slightly choppy — the comma between "RIVR" and "NFTs" reads as a list continuation but should arguably be "stake RIVR, [stake] NFTs" or "stake RIVR and NFTs." Editorial flaw or intentional rhythm.
- **CTAs**: "Book Demo" (institutional), "Join Discord" (community). The two-track funnel made textual.
- **Stat**: "5.2K Active Yielders" — "Yielders" is product-specific neologism (yield-farmers but branded). Caption in caps reinforces it's a category label.
- **Resource**: "Documentation / Library" — clinical and direct.

The voice is **confident-but-restrained DeFi**: it doesn't shout numbers (no "$3B TVL" giant figure), doesn't promise (no "earn 20% APY"), doesn't crypto-bro. It uses fluid/liquid metaphor consistently, names the products simply, and points to community + docs as next steps.

## Tech signals

- **Tailwind v4** confirmed by `@import "tailwindcss"` and `@theme { --font-helvetica: ... }`. Same generation as NHM (#13). Not v3 with `@tailwind base/components/utilities`.
- **Motion library**: `motion/react` (the renamed Framer Motion). Used for `<motion.div>`, `<motion.h1>`, `<motion.p>`, `<motion.button>` with `initial`/`animate`/`transition` props and `whileHover`/`whileTap`.
- **lucide-react**: Sparkles, ChevronRight, ArrowUpRight icons. Standard 2025/2026 icon pack.
- **Webfont loading via legacy CDN**: onlinewebfonts.com with full eot/woff2/woff/ttf/svg fallback chain. This is dated practice — modern best is `next/font` or self-hosted woff2 with `font-display: swap`. The legacy `.eot` fallback (IE-era) is unnecessary in 2026. Likely the brief is faithfully copying a real source that hasn't modernized its font loading.
- **No font-display directive**: missing `font-display: swap` will cause FOIT until the font loads.
- **No preload**: no `<link rel="preload">` for the font — first paint will be unstyled.
- **CloudFront video CDN**: `d8j0ntlcm91z4.cloudfront.net/user_...mp4` confirms motionsites lineage. This is a B-roll video hosted on CloudFront with a user-id-based path, characteristic of the motionsites template ecosystem.
- **Plain HTML5 video** with `autoPlay muted loop playsInline` — no fallback poster, no `prefers-reduced-motion` check. Accessibility gap.
- **No reduced-motion guard**: none of the Motion components or the video have `prefers-reduced-motion` honoring. This is a meaningful gap in a design that uses 5 entrance animations + a looping background video.
- **No focus-visible states specified**: the spec doesn't include focus rings. Likely an omission, not a deliberate choice.
- **Tailwind arbitrary values used liberally**: `rounded-[1.5rem]`, `text-[80px]`, `text-[14px]`, `bg-[rgba(30,50,90,0.8)]`, `object-[65%]` — Tailwind v4's @theme custom values plus arbitrary square-bracket syntax. The design lives in a v4 token-meets-arbitrary world.

## What's reusable

### 1. The inverted-corner mask pattern (faux-cutout)
Two absolutely-positioned SVG paths in the BG color (`#f0f0f0`) carve concave quarter-circles into the outer container, creating the illusion that the inner solid card cuts INTO the rounded parent. The paths:
- Top: `M56 56V0C56 30.9279 30.9279 56 0 56H56Z` placed at `-top-[3.5rem] right-0`
- Left: `M56 56H0C30.9279 56 56 30.9279 56 0V56Z` placed at `bottom-0 -left-[3.5rem]`

The math: 30.9279 is approximately `56 * (1 - 1/√2)` — the inset distance for a quarter-circle that bulges concavely into a 56×56 square. This is **the most distinctive structural primitive in the batch** and is reusable any time you need a "card slotted into the corner of a rounded container." Name it **"inverted-corner mask"** or **"wave-cutout"** in the library.

### 2. Single-hue alpha-blending color discipline
`rgba(30, 50, 90, [0.05, 0.1, 0.2, 0.6, 0.8, 0.9, 0.95, 1.0])` as the entire interactive color system. Use this anywhere the brand wants a single-color-feel without explicitly using monochrome. Especially good for products where the brand has one hero color (navy, deep green, burgundy) and you want the entire UI to feel hue-unified without the rigidity of a fixed 12-step ramp.

### 3. Page-as-card outer frame
The `min-h-screen bg-[#f0f0f0]` body + `p-3 md:p-5` outer + `rounded-[1.5rem] md:rounded-[3rem]` inner card pattern. Reusable on any marketing page that wants to feel "framed" / "presented." Pairs especially well with video heroes (the rounded corners aestheticize the video) but works for any hero.

### 4. Two-color disc pill button
The pill anatomy with an icon-in-a-disc on the left and a text label on the right, where the disc background sits between the button bg and the page bg (e.g., navy button + white/20 disc + white icon). Universal reusable button pattern for CTAs that want a little more visual identity than a flat pill.

### 5. HeroBadge primitive
`flex items-center gap-2 px-4 py-2 rounded-full bg-white/60 backdrop-blur-md border border-white/20` with Sparkles icon + short label. Reusable above-headline accent badge for any hero. Glass version of the standard pill-tag.

### 6. Responsive object-position
`object-cover object-[65%] lg:object-center` for video / image positioning that needs different framing at narrow vs wide. Use when the visual focal point isn't centered.

### 7. Bottom-corner asymmetric card pair
Glass-stat-card on bottom-left + solid-link-card on bottom-right. Architectural pattern for video heroes that need to anchor the bottom edge with two functional cards without distracting from the centered hero copy above.

### 8. Single-weight typographic discipline
Helvetica Regular only, no font-weight changes anywhere. Hierarchy via size + color + opacity + caps. Reusable when the brand wants a "no-design design" Swiss feel.

## What's NOT working

1. **Headline contrast is dangerously low** — `#5E6470` on a video background varies wildly in legibility depending on the video frame. On a darker frame it could read fine; on a lighter frame it'll vanish. The brief doesn't specify a fallback or a backdrop scrim on the headline. This is the biggest visual risk.
2. **No prefers-reduced-motion**: 5 entrance animations + looping video, zero respect for users with motion sensitivity.
3. **Webfont loading is anachronistic**: eot/svg fallback chain is IE-era. No `font-display: swap`, no preload — FOIT on first load.
4. **Nav link color (`rgb(45,45,45)`) breaks the color system**: it's not in the navy alpha family, not in the hero gray family. Why is the nav a third color? Either move to `rgba(30,50,90,0.8)` to match the brand family or to `#5E6470` to match the hero text.
5. **The headline color (`#5E6470`) doesn't match the navy family either** — this creates two parallel color families (`#5E6470` for hero copy, `rgba(30,50,90,*)` for UI) that should arguably be one.
6. **No focus-visible styles** specified — accessibility gap.
7. **The subhead grammar is awkward**: "stake RIVR, NFTs, transform" reads as a comma splice. Should be "stake RIVR and NFTs, [or] transform rigid holdings..."
8. **5.2K Active Yielders is a small number** to lead with — most DeFi products lead with TVL or transaction counts, not user counts. 5.2K users is honest, but it doesn't position the product as established.
9. **Documentation card hover only changes text color** — the icon disc has no hover state. Inconsistent interactive feedback within the same card.
10. **`shadow-none` is explicitly set** on the inner container — meaning the design rejects elevation. Combined with the rounded outer frame, this is fine, but it leaves no fallback if the inner card needed to feel "lifted" in a future variant.
11. **No loading state for the video** — autoplay video without a poster frame means viewers see blank space on slow connections.

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **Inverted-corner SVG mask** | Whenever a card sits in the corner of a rounded container and needs to feel "carved out" | Bento corners, card-in-card compositions, modal corner notches |
| **Single-hue alpha-blend palette** | Any brand with one strong hero color | Replace 12-step ramps when you want unified hue feel |
| **Page-as-card frame** | Marketing pages with video heroes | When you want "presented" rather than "fullbleed" |
| **Two-color disc pill** | All primary CTAs | Default button anatomy upgrade |
| **HeroBadge w/ glass + icon** | Above-headline announce badge | Replace plain text "NEW" or "Beta" pills |
| **`object-[65%]` responsive video framing** | Mobile video heroes | When the focal point isn't centered |
| **2-percent breathing scale on headline entrance** | All hero headlines | `scale: 0.98 → 1, duration: 0.8` |
| **0.2s stagger cascade** | Multi-element hero entrance | Badge → headline → subhead → corners |
| **`bg-white/30 backdrop-blur-xl` over video** | Glass cards over motion backgrounds | Heavier than 5–10% glass; reads as solid frosted |
| **Single-weight Helvetica discipline** | Any "no-design design" brand | When weight changes would feel like "wrong Helvetica" |
| **Asymmetric bottom-corner card pair** | Video hero IA anchors | When two audience tracks share the same hero |
| **Caps + `tracking-wider` as small-caps substitute** | Labels and captions | At 10–12px sizes |

## Open questions

1. **What about the scroll?** The brief covers only the hero. What does scrolling RIVR reveal? Is the rounded-page-card pattern maintained or does scroll break out of the frame?
2. **Is the navy `rgb(30, 50, 90)` the only brand color?** Or is there an accent (success-green for yields, danger-red for liquidations) that only appears in the product UI?
3. **What happens to BottomRightCorner if the page background changes** (e.g., a future dark mode)? The SVG mask is hardcoded to `#f0f0f0`. The mask color needs to be tokenized.
4. **Is the `#5E6470` headline color a brand choice or a video-overlay accommodation?** If the video changes, does the text color change with it?
5. **Reduced-motion fallback for the video** — does it freeze on first frame, swap to a static poster, or disappear?
6. **What's the dark mode story?** Glass cards over a dark video would need re-tuned opacity values; the navy alpha family would need to invert to a light alpha family.
7. **The `group` class on the section suggests an unspecified hover effect** — what does the production version do on cursor hover over the section?
8. **How does this scale to a longer page?** The page-as-card frame is gorgeous for the hero. Does the next section break the frame, nest inside it, or repeat the pattern?

---
*Analyzer: design-analyzer (max-depth)*
