# Design #44 — Halo / USD Halo (Stablecoin Landing)

**Source:** User paste, batch 1, item 44 of 55 (originally numbered #48a — first half of mashed entry)
**Captured:** 2026-05-29
**Category:** Fintech / DeFi stablecoin landing — card-as-hero with video background
**Spec ref:** `knowledge/designs/_staging/44-halo-usd-stablecoin.md`
**One-line essence:** TT Norms Pro fintech landing where the entire viewport is a single rounded-2xl video card on warm-grey concrete, with per-brand-font marquees and a recursive card-with-video Use Cases section.

---

## First impression

Halo opens with a calculation that's almost architectural: a full-viewport flex column on `bg-[#F5F5F5]` where everything visible is a single `rounded-2xl` card with `height: calc(100vh - 96px)` containing an ambient looping video. The transparent navbar sits absolutely positioned above it, the headline "Your Wealth / Works" lives in the upper-left padding of the card, and beneath the CTA — pushed down by `mt-24` — a small marquee of recognizable DeFi brand names slides past in a 22-second loop. Each brand name is set in *its actual brand font* (Stripe in Georgia, Coinbase in Arial Black caps, Uniswap in italic Trebuchet, Aave in Courier mono caps), which is the kind of brand-fidelity move that costs hours of debate and pays off in three seconds of recognition.

The vibe is **TradFi-meets-DeFi institutional restraint**. This is not the gradient-mesh-and-3D-coin crypto aesthetic; it's closer to Plaid, Mercury, or the early Brex. Warm-grey page, deep cool-navy `#2B2644` accent surface, one heavy font weight (`font-medium`, 600), black-on-white pill CTAs with white inset arrow discs. The video card-as-hero paradigm is shared with RIVR (#24) and Foundation (#30), but where RIVR pushes glassmorphism and Foundation goes editorial-corner, Halo's choice is **full-bleed video card with editorial headline pinned to the upper-left**, and a marquee of competitor logos as a confidence flex. The recursive moment — the Use Cases section's right column being *itself* a rounded-3xl card with its own background video — is the design's signature structural idea. Once you see the card-with-video pattern, it shows up at every scale.

The custom 256×256 SVG halo logo (two interlocking rounded squares) does heavy semantic work: it's both literal (a halo encloses the wealth) and abstract (interlocking represents the coin's peg + reward duality). At `w-7 h-7` in the nav it reads as a confident geometric mark, not a generic crypto-coin.

## Layout & composition

### The 88rem max-width signature

The container width is `max-w-[88rem]` (1408px) — **deliberately one notch narrower than the more common `max-w-7xl` (1440px) but wider than `max-w-[80rem]` (1280px) Linear-style discipline**. 88rem is 5.5rem inset on a 1920px viewport, which keeps the design from feeling either pinched (1280px) or oceanic (1536px+). It reads as "premium SaaS that knows what it's doing" — wide enough for the brand-fidelity marquee to breathe, narrow enough that headline copy stays in a comfortable reading column without `max-w` constraints.

This is **a meaningful divergence from the 1440px norm**. Most of the batch defaults to either Tailwind's `max-w-7xl` (1440px) or arbitrary `max-w-[1400px]` (Foundation #30) or `max-w-[1536px]` (RIVR #24, page-as-card). 88rem is the rare deliberate "between sizes" choice.

### Hero as a card-within-flex-1

The structural pattern that defines the page:

```
<div className="h-screen flex flex-col overflow-hidden">
  <nav className="absolute top-0 left-0 right-0 z-20" />   ← floats over card
  <section className="flex-1 px-6 pt-20 pb-6 flex items-end">  ← flex-1 grows
    <div className="relative w-full rounded-2xl overflow-hidden"
         style={{ height: 'calc(100vh - 96px)' }}>           ← card fills flex-1
      <video className="absolute inset-0 object-cover" />
      <div className="relative z-10 ... p-12 pt-36">
        <h1>Your Wealth Works</h1>
        ...
      </div>
    </div>
  </section>
</div>
```

The `h-screen overflow-hidden` outer container clips anything that overflows the viewport — which is intentional, because the brand marquee at the bottom of the card is *meant to clip* against the lower edge, creating the "marquee disappearing under the fold" effect. The `flex-1` middle section grows to fill remaining height after the absolute navbar takes its slice (the nav is absolute, so `flex-1` doesn't actually compete with it — the `pt-20` padding accommodates the nav visually).

The card itself is sized by `calc(100vh - 96px)` which is the viewport minus a 96px gutter that the `pt-20 pb-6` and the implicit nav region account for. The result is a **near-full-viewport rounded card** that touches `px-6` of inset on the left/right and a similar margin on top/bottom. This is the **card-as-hero paradigm** in its purest form: the card *is* the hero, the page is the mat the card sits on.

Compared to RIVR (#24) which uses a `max-w-[1536px] rounded-[1.5rem md:rounded-[3rem]` page-as-card with a `p-3 md:p-5` outer gutter, Halo's `px-6` + `rounded-2xl` (16px) is **less aggressive** — softer radius, smaller inset. This makes Halo read as more professional/institutional and less art-direction-forward.

### Hero content composition (upper-left editorial)

Within the card, the content overlay uses `flex-col items-start justify-start h-full p-12 pt-36`. The `pt-36` (144px top padding inside the card) plus the card's offset from the nav creates a deliberate "headline lives in the upper third" rule. This is the **editorial-corner composition** — same family as Foundation #30 where the message lives in one corner and the brand atmosphere fills the rest.

The headline's `max-w-xl` (576px) deliberately constrains "Your Wealth / Works" to a narrow column even on a 1408px container. This forces the line break to happen exactly where the spec requests (`<br/>` after "Wealth"), creating the two-line stacked treatment. Below it the paragraph constrains tighter at `max-w-md` (448px), a textbook example of **hierarchy through nested container widths** (display container wider than body container).

The CTA + marquee sit below the paragraph stack. The marquee's own `mt-24 w-full max-w-md overflow-hidden` gives it a 384px viewport — narrower than the headline's 576px — which makes the marquee feel like a "ticker tape" inside the hero rather than a section divider. The `overflow-hidden` clips the brand names at both sides of the 384px window, so you only ever see 2–3 brands at once even though there are 7 in the track.

### Info Section: 2-col grid with 4-col card row underneath

Row 1 of "Meet USD Halo." is `grid-cols-1 md:grid-cols-2 gap-12 mb-16 items-start`. Left is the section h2 + CTA; right is the description paragraph. The paragraph being `text-2xl md:text-3xl leading-relaxed` is **larger than the h2's body intent and approaches display size** — a deliberate inversion where the description has display-grade type weight to balance the h2 visually. This is a common premium SaaS move (Vercel, Linear).

Row 2 is `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4`, with Card 1 spanning 2 cols on lg (so the grid effectively reads as a 2+1+1 layout on desktop). The first card has a background image (CloudFront higgs.ai proxied) while cards 2 and 3 are solid `#2B2644` navy. This creates **a hierarchy of card weight**: the wide image-backed card is the "feature" card, the narrower solid navy cards are the "supporting facts" cards.

### Use Cases: the recursive card-with-video pattern

The Use Cases section structure is `grid-cols-1 md:grid-cols-2 gap-8 items-start`. Left column is text-only (eyebrow + h2 "Use modes" + paragraph). Right column is `relative rounded-3xl overflow-hidden min-h-[720px]` with its own background video — *the same card-with-video pattern from the hero, recursed inside a section*.

This is the most important structural idea in the design: **once you've established a primary pattern (card-with-video as hero), you can reuse it at a smaller scale (card-with-video as section right-column)**. The radius escalates from `rounded-2xl` (16px) in the hero to `rounded-3xl` (24px) in the Use Cases card, signaling that the section card is "softer" than the hero card. The `min-h-[720px]` ensures it's tall enough to feel substantial (not a thin banner) but not so tall it competes with the hero.

This recursive-card pattern is rarer than it should be — most designs use video once (hero) and switch to static for sections. Halo's commitment to "card-with-video as the primary visual primitive" is a structural choice worth stealing.

## Typography

### TT Norms Pro: the Polivanov commercial geometric sans

This is the **first appearance of TT Norms Pro in the batch**, and it's a significant flag. TT Norms Pro is Mikhail Polivanov's commercial geometric sans from TypeType foundry — a premium commercial font that's become a fintech standard since ~2019. It's used by Revolut, multiple neo-banks, and broadly across the "modern banking app" aesthetic. Its character:

- **Geometric but warm** — closer to Avenir or Proxima than to a strict Futura. The `g` is two-story; the `a` has a defined bowl with a curved counter.
- **Wide proportions** at heavier weights — feels confident at display sizes without leaning into Helvetica's tightness
- **Premium licensing** — not free, not open-source. TypeType sells it at €99+ per weight. Its presence signals a brand that has a real type budget.

Loading is via `@font-face` from `/fonts/tt-norms-pro-regular.woff2` (400) and `/fonts/tt-norms-pro-semibold.woff2` (600), with `font-display: swap`. Only two weights are loaded, and the design uses both heavily:
- **400 (Regular)** for body, paragraph copy, nav links, marquee captions
- **600 (Semibold)** as the heaviest weight, used for h1/h2/h3 display and the word "Halo" in the nav

The spec is explicit: **"Use `font-medium` (600) as the heaviest weight throughout."** There is no font-bold (700), no font-black (900). This **two-weight discipline** mirrors the foundations doctrine that "most sites use 2 weights total" — TT Norms Pro Regular + Semibold is the entire type system.

### Display sizing & letter-spacing

The headline scale is restrained:
- **Hero h1 "Your Wealth Works"**: `text-5xl md:text-6xl font-medium leading-tight max-w-xl mb-4` with inline `letterSpacing: '-0.04em'`. That's 48px → 60px responsive, with a tight `-0.04em` tracking. Not a 120px Linear-style display moment — Halo is intentionally **medium-display**, not maxi-display.
- **Info h2 "Meet USD Halo."**: `text-4xl md:text-5xl font-medium leading-tight mb-8`, `letterSpacing: '-0.03em'`. Slightly looser tracking than the hero (-0.03 vs -0.04) — a quiet signal that section headers are "lighter" than the hero.
- **Use Cases h2 "Use modes"**: `text-5xl md:text-6xl font-medium leading-none mb-6`, `letterSpacing: '-0.04em'`. The same scale as the hero, but with `leading-none` (1.0) instead of `leading-tight` (~1.25). This makes the "Use modes" headline feel tighter and more graphic.
- **Use Cases h3 "Commerce"**: `text-4xl md:text-5xl font-medium leading-tight`, `letterSpacing: '-0.03em'`. Same scale as the Info h2.

The **negative letter-spacing escalation by size** is textbook: -0.03em at 36–48px, -0.04em at 48–60px. This matches the foundations rule: `tracking: -0.02em at 32px → -0.04em at 64px → -0.06em at 128px`. Halo never reaches the 128px display moment, but it follows the scale faithfully up to its ceiling.

### The Inter paragraph escape hatch

The hero paragraph has an inline `fontFamily: "'Inter', ui-sans-serif, system-ui, sans-serif"` — meaning **the hero supporting prose uses Inter, not TT Norms Pro**. Why? Most likely:
- The paragraph copy at 16–18px reads cleaner in Inter than in TT Norms Pro Regular (Inter has tighter hinting at body sizes)
- TT Norms Pro Regular at body size can read slightly "ad-copy" — its proportions are tuned for display, not body
- Inter at body size is the modern default for reading comfort

This is a **pragmatic display+body pairing** masquerading as a single-family system. Headings get TT Norms Pro for brand character; body gets Inter for legibility. This is the same pairing pattern as Tobias-display + Söhne-body or Reckless-display + Inter-body, but with both faces being sans-serifs.

This escape hatch is only applied to the hero paragraph (explicitly inline-styled). The rest of the body copy (paragraph in Info row 1, Use Cases left column paragraph, brand marquee text) defaults to TT Norms Pro from the global inheritance. So Inter only appears in one specific location. It's either a deliberate exception or an oversight — the spec is consistent in calling for it only on the hero paragraph.

### The per-brand inline-styled marquee (the design's most ambitious typographic move)

This is the **typographic flex of the entire design**. Inside the hero's brand marquee, each brand name is rendered in *its actual brand font*:

| Brand | Font | Weight | Tracking | Size | Transform |
|---|---|---|---|---|---|
| Stripe | Georgia (serif) | 700 | -0.02em | 15px | — |
| Coinbase | Arial (sans) | 900 | 0.08em | 13px | uppercase |
| Uniswap | Trebuchet MS | 600 | 0.01em | 15px | italic |
| Aave | Courier New (mono) | 700 | 0.12em | 13px | uppercase |
| Compound | Palatino / Book Antiqua | 400 | -0.01em | 16px | — |
| MakerDAO | Impact / Arial Narrow | 400 | 0.04em | 14px | — |
| Chainlink | Verdana | 700 | -0.03em | 13px | — |

**Seven brands, seven typefaces.** Every brand's actual wordmark font is approximated using **system fonts (Georgia, Arial, Trebuchet MS, Courier New, Palatino, Impact, Verdana)** — meaning *no external font files are loaded for this marquee*. The brand fidelity is achieved purely through inline `fontFamily` styles falling back to system-installed fonts.

Why this works:
- **Brand fidelity through tracking + weight + transform** — Coinbase's actual logo uses Helvetica Bold Caps with positive tracking; the spec approximates it with `Arial / 900 / 0.08em letter-spacing / uppercase`. Functionally indistinguishable at 13px.
- **Aave's Courier with `0.12em` tracking** matches Aave's actual brand mark (which is a monospace wordmark with wide tracking)
- **Stripe in Georgia 700 with `-0.02em`** is a serif treatment that mirrors Stripe's own historical wordmark choices

Why this is **astonishing brand fidelity**:
1. It costs zero KB — no font files loaded for the marquee
2. It scales instantly (system fonts paint immediately, no FOIT)
3. The variety of typefaces in the marquee creates **a "logo strip without logos"** — a textual moment that reads as a logo strip because each item is visually distinct

This is reusable far beyond marquees: **anytime you want to reference recognizable brands in copy or marquee without loading their actual logos, use system-font brand-fidelity with weight + tracking + transform tuning**. It's a craft-tier technique that most teams never think to do because it requires both type literacy *and* the patience to tune each brand individually.

### Heaviest weight is 600 — the discipline

The repeated spec note "Use `font-medium` (600) as the heaviest weight throughout" matters because it means **no bold buttons, no bold metrics, no bold body emphasis**. Everything that wants weight uses 600. Everything else uses 400. Hierarchy comes from size, color, and opacity — not from a weight ramp.

This is the same discipline as RIVR's single-Helvetica-regular doctrine, just shifted up one notch: Halo uses two weights (400 + 600) instead of one. Both designs reject the typical 4-weight ramp (400/500/600/700). It's a **modern subset-typography move** — fewer weights, more discipline.

## Color

### The two-color palette

The brief is explicit: **"Strict 1-color brand (black) + 1 surface color (`#2B2644`)"**. The functional palette is:

- **Page background:** `#F5F5F5` — warm-grey neutral, sits between `#eee` and `#f1f1f1`. Lighter and warmer than RIVR's `#f0f0f0`, cooler than Foundation's `#f9fafb`. This is the **"concrete"** of premium fintech — not white, not grey, a specific warm-cool middle.
- **Primary brand:** `#000` (black) — used for h1/h2/h3 text, logo, primary CTA backgrounds, primary action text
- **Accent surface:** `#2B2644` — deep cool-navy with a slight purple cast. The hex breaks down to RGB (43, 38, 68), where the blue channel (68) is dominant but red (43) and green (38) are close, giving a **plum-navy** rather than pure navy. This sits in the Linear/Stripe purple family but darker.
- **Text on accent:** `text-white/60` for body, white for headings — soft on the dark surface
- **Text low-contrast:** `text-black/70`, `text-black/60` — alpha-black for hero paragraph, eyebrow, Use Cases description
- **Hover states:** `hover:bg-gray-800` on the black CTA — slight lightening of the black, almost imperceptible but signals interactivity

### The `#2B2644` decision

This color is the design's most specific signature. It's not Linear's purple (`#5E6AD2`), not Stripe's purple (`#635BFF`), not a generic navy (`#1F2937`, `#0F172A`). `#2B2644`:
- **Has a slight purple tilt** — distinguishes it from corporate navy
- **Is dark enough to read as "premium"** — not slate-700, not slate-800, but deeper
- **Pairs with warm-grey `#F5F5F5`** — the cool-purple sits opposite the warm-grey on the color wheel, creating tension without conflict

It's used as the background for Cards 2 and 3 in the Info section (a feature card and "Fully automated" card). It does NOT appear in the hero, navbar, or footer. **The accent surface is reserved for the Info section's content cards** — it lives in one specific place, never spreads.

This is the foundations rule held religiously: **"One brand color held religiously. Two brand colors becomes a 'color system' — three becomes a clown costume."** Halo treats `#2B2644` as the *surface accent* (where content lives) and black as the *interaction color* (where actions are). They never overlap in role.

### Alpha-black hierarchy

Black is used as both a solid (h1, h2, h3, CTA bg) and as an alpha ramp:
- `text-black` (1.0) — display headings
- `text-black/70` — body paragraphs, supporting prose
- `text-black/60` — eyebrows, captions, brand marquee text
- `text-black/50` — backers marquee text (one step lighter, lower-importance)

This **4-stop alpha ramp on black** is the same structural idea as RIVR's alpha-navy ramp (`rgba(30, 50, 90, 0.05→1.0`), just simpler. RIVR uses 8 stops; Halo uses 4. The discipline is identical — use opacity as a hierarchy tool, not a separate hex per shade.

### What's absent

- **No semantic colors** — no green for "earning yield," no red for warnings, no amber for caution. The entire stablecoin landing avoids the obvious "DeFi green = money" cliché.
- **No gradient** in headers, buttons, or cards. The mesh-gradient era is conspicuously skipped.
- **No glass / backdrop-blur** — no `bg-white/30 backdrop-blur-xl` cards over the video. Halo rejects the glassmorphism that RIVR embraces.
- **No accent hue beyond `#2B2644`** — no secondary purple, no warm beige, no Mercury-style coral.

The design is **strict mono-plus-one-surface**. The only chromatic events on the page are the video colors (which the designer can't fully control) and the deep-navy cards. Every other pixel is a value on the black-to-grey-to-white scale.

## Motion

The motion specification is **extraordinarily sparse for a video-heavy fintech landing**. There are no entrance animations, no scroll choreography, no parallax. The entire motion vocabulary is:

### 1. Two CSS keyframe marquees

```css
@keyframes marquee {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
.marquee-track {
  display: flex;
  width: max-content;
  animation: marquee 22s linear infinite;  /* hero */
  /* or 30s for backers */
}
```

- **22s hero brand marquee** — fast enough to read each brand, slow enough not to blur
- **30s backers marquee** — slower because the strip is longer (more brand names + the descriptor cell)
- Both use **render-the-list-twice trick** — track is `width: max-content` containing the brand list duplicated, animating `translateX(0 → -50%)`. At -50%, the second copy occupies the position the first copy started in, creating seamless loop.
- **`linear` easing** is correct here — marquees should never accelerate/decelerate (would look broken when looping)

This is the same dual-marquee pattern as Max Reed Portfolio #20, but Halo's are **both linear (same direction, different speeds)** vs Max Reed's inverse pair (opposite directions). Halo's design intent: layered ticker tape feel. Max Reed's: dialogue between two strips.

### 2. Looping background videos (×2)

Both videos use `autoplay muted loop playsInline`. The hero video is in the rounded card; the Use Cases right column has its own. The CloudFront URLs confirm motionsites lineage (`d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`). Both videos are 2026-04-23 generated, dated consecutively (`161253` and `183428` timestamps).

No `<source>` fallback, no poster frame, no `prefers-reduced-motion` guard — same accessibility gaps as the rest of the motionsites batch. Two looping videos on a single page is **bandwidth-heavy**; a real production version would need lower-res mobile sources and a reduced-motion static poster.

### 3. Color-transition hovers

Every button uses `transition-colors duration-200`:
- Black CTAs: `hover:bg-gray-800` — black → gray-800 (`#1f2937`), a barely-perceptible lightening
- Nav links: `text-gray-700 hover:text-black` — secondary text gains weight on hover via color shift
- White circle on the arrow disc: `hover:bg-white` (already white in resting state, but the spec includes the hover for the chromatic mirror version)

200ms is **the canonical UI hover duration** per the motion foundations. Tracking-color rather than scale-or-shadow means the buttons don't pop visually on hover — they just darken/brighten. Restrained interaction.

### Missing motion (intentional or oversight?)

- **No entrance animation on h1/h2/h3** — no fade-up, no scale-from-0.98, no stagger cascade. Halo skips the RIVR-style choreographed reveal entirely.
- **No scroll-driven reveal** — every section just paints at scroll position.
- **No FLIP on the marquees** — they're just continuous translates.
- **No `prefers-reduced-motion`** for the marquees or videos.
- **No scroll-triggered headline reveal** on the Use Cases h2.

The decision to **skip entrance animations entirely** is unusual for a premium fintech landing. Possible reads:
1. **Trust signal** — animations can read as "marketing-y." A pure static-but-video-backed landing reads more institutional.
2. **Performance** — fewer JS animations means smaller bundle, faster LCP.
3. **Spec brevity** — the brief may have skipped what wasn't essential.

If this is a deliberate restraint, it's a coherent choice. If it's an oversight, the design would benefit from a 0.6s fade-up cascade on the hero headline + paragraph + CTA, plus an IntersectionObserver-driven reveal on each section.

## Interaction patterns

### The arrow-in-circle CTA anatomy

Both CTAs (hero "Join us", Info "Discover it", Use Cases "Know more") use the same pill pattern:

```jsx
<button className="inline-flex items-center gap-3 bg-black text-white text-base md:text-lg font-medium pl-8 pr-2 py-2 rounded-full hover:bg-gray-800">
  Join us
  <div className="bg-white rounded-full p-2">
    <ArrowRight className="w-5 h-5 text-black" />
  </div>
</button>
```

The anatomy:
- **Asymmetric padding** — `pl-8 pr-2` means the text has generous left padding but the right edge hugs the arrow disc
- **Arrow lives in a white circle** — `bg-white rounded-full p-2` creates a 36px white disc inside the black pill
- **The arrow icon is black, not white** — the disc inverts the color logic, so the action target reads as "the arrow points OUT of the disc"

This is **the two-color disc pill** pattern from RIVR (#24), adapted here for fintech: navy → black, white/20 disc → solid white disc. The Use Cases variant uses `bg-white/80 backdrop-blur` on the disc — the only place backdrop-blur appears in the entire design, because that card sits over a video and needs the disc to feel "lifted."

### The "Inline-flex link" pattern

Use Cases's "Know more" is rendered as `inline-flex items-center gap-3 group` containing an icon disc + the text. This is a **link, not a button**, but it borrows the disc + label anatomy. The `group` class enables `group-hover:bg-white` on the disc — so hovering the link area lightens the disc.

It's a subtle **affordance escalation**: buttons have full pill bg, links have only the icon disc. The text isn't underlined, isn't bolded — the disc is the entire affordance.

### Navbar transparent-over-video

The navbar is `absolute top-0 left-0 right-0 z-20 px-6 py-5` with no background fill. It floats over the hero card's video, so its visibility depends on the video's contrast at the top. The hero text (h1, paragraph, CTA) all use `text-black`, so the navbar's `text-black` for logo + `text-gray-700` for links assumes a generally light-colored video frame.

There's no scroll-driven state change spec — the navbar stays transparent forever (the design is short-scroll enough that this works). A production version would likely add `scroll-position > 100 ? add bg-white/90 backdrop-blur : transparent`.

## Information architecture

The page is four sections deep:

1. **Hero (full viewport)** — Brand mark, primary value prop ("Your Wealth Works"), product description, primary CTA ("Join us"), social-proof marquee of recognizable DeFi partners
2. **Info ("Meet USD Halo.")** — Product name introduction, plain-language description, then 4-card grid explaining 3 product attributes (Savings/yield, Liquidity/peg, Automation)
3. **Backed By** — Investor/backer marquee with a single intro line on the left (1/4 col) and the marquee on the right (3/4 col)
4. **Use Cases** — Audience-facing copy (builders, companies, treasuries) with one anchor case study ("Commerce") inside a card-with-video

This is a **trust-architecture funnel**:
- Section 1: brand confidence (hero) + partner ecosystem (marquee)
- Section 2: product explanation (what it is + 3 attributes)
- Section 3: investor proof (backers marquee)
- Section 4: use case proof (one named vertical — Commerce — with promise to "more")

The order — **product attributes BEFORE backers BEFORE use cases** — is the institutional fintech order. Consumer fintech would lead with use cases ("Earn 5% APY on your savings") and bury attributes; institutional fintech leads with what-it-is and uses backers + use cases as social proof. Halo is positioned for institutional (treasuries, builders, companies — the explicit audience in the Use Cases copy).

The brand marquee in the hero is **partners/integrations** (Stripe, Coinbase, Uniswap, Aave, Compound, MakerDAO, Chainlink — actual DeFi protocols). The backers marquee in section 3 is **investors** (Fundamental Labs, KUCOIN, NGC, NxGen, Matter Labs, DEXTools, NGRAVE, Polychain — VC firms and infra companies). The two marquees serve different trust functions: "we integrate with the giants" vs. "we're funded by the giants."

## Copy & voice

- **H1: "Your Wealth Works"** — 3 words, possessive, abstract-but-concrete. "Works" is a verb pulling double duty (it labors for you / it functions correctly / it's a stablecoin that works as a peg). The line break (`Your Wealth / Works`) emphasizes "Works" as the punchline.
- **Hero paragraph:** "An automated, reward-powered digital dollar built for native passive earnings and effortless connection into DeFi." — packs four product claims (automated, reward-earning, dollar-pegged, DeFi-native) into one sentence. The word "native" is doing important work: it signals "we're not bolting DeFi onto a TradFi product, we're DeFi-first."
- **Section 2 h2: "Meet USD Halo."** — Apple-style imperative. The period (not question or exclamation) is deliberately calm.
- **Card 1 title: "Savings that bloom"** — botanical metaphor. The word "bloom" is the only floral/organic word in the entire copy — it stands out.
- **Card 2 title: "Always fluid, always pegged."** — chiastic structure (parallel "Always X" clauses). "Fluid" picks up RIVR's fluid/liquid metaphor (perhaps a shared writer or copy template).
- **Card 3 title: "Fully automated"** — the simplest title. Lower-stakes claim.
- **Section 3 line: "Funded by premier partners and forward-thinking leaders."** — "premier partners" + "forward-thinking leaders" is corporate-speak deliberately. It's positioning for institutional audiences who expect this register.
- **Use Cases h2: "Use modes"** — odd phrasing. Not "Use cases," not "Industries," but "Use modes" — sounds like a feature toggle in a settings panel. Either deliberate or a translation artifact (TT Norms Pro's Russian foundry; "modes" might be a translation of a Russian word that means "applications" or "scenarios").
- **Use Cases h3: "Commerce"** — single noun. Massive headline weight for a single category label.
- **Commerce paragraph:** "Lift customer retention by offering USD Halo, a trusted dollar-backed stablecoin with strong yields, letting your patrons earn with zero effort on your platform." — long sentence aimed at e-commerce platform operators. "Patrons" is unusual word choice (vs "customers" or "users"). "Lift customer retention" is the explicit benefit framing.

The voice is **institutional-DeFi**: corporate-formal but accessible, no crypto-bro slang, no $$ symbols, no APY callouts. It expects readers who know what "DeFi" and "stablecoin" mean without explanation.

## Tech signals

- **Vite + React + TS + Tailwind + lucide-react** — the canonical stack. Same as ~80% of the batch.
- **No motion library specified** — Halo is pure CSS + HTML5 video. The "no Framer Motion / motion.dev" choice is notable; most batch designs include `motion/react` for entrances.
- **`@font-face` from local `/fonts/`** — TT Norms Pro is bundled, not Google-fonted (it's a paid commercial font, can't be Google-served). The `/fonts/tt-norms-pro-regular.woff2` + `/fonts/tt-norms-pro-semibold.woff2` paths assume self-hosted assets.
- **Inline `fontFamily` for system fonts** — Stripe/Coinbase/Uniswap/etc. all use system-installed fonts (Georgia, Arial, Trebuchet MS, Courier New, Palatino, Impact, Verdana). Zero additional font loading for the marquee.
- **CloudFront videos × 2** — `d8j0ntlcm91z4.cloudfront.net` URLs confirm motionsites template lineage. The two video sources are the design's heaviest payload by far.
- **No backdrop-filter** except on one disc in Use Cases — Halo is the rare design that almost completely skips backdrop-blur.
- **No focus-visible spec** — accessibility gap, same as RIVR.
- **No reduced-motion guards** — two videos + two marquees + no `prefers-reduced-motion: reduce` overrides.
- **Tailwind arbitrary values** — `max-w-[88rem]`, `bg-[#F5F5F5]`, `bg-[#2B2644]`, `text-black/70`, inline `style={{ height: 'calc(100vh - 96px)' }}`. Mixed token-and-arbitrary world, characteristic of Tailwind v3-style usage.
- **No CSS variables (`@theme`)** — unlike RIVR/Foundation which use Tailwind v4 `@theme` tokens, Halo's brief is hex-and-arbitrary throughout. Could be v3 or v4-without-tokens.

## What's reusable

### 1. The card-as-hero with `calc(100vh - 96px)`

```jsx
<div className="h-screen flex flex-col overflow-hidden">
  <nav className="absolute top-0 left-0 right-0 z-20" />
  <section className="flex-1 px-6 pt-20 pb-6 flex items-end">
    <div className="relative w-full rounded-2xl overflow-hidden"
         style={{ height: 'calc(100vh - 96px)' }}>
      <video className="absolute inset-0 w-full h-full object-cover" />
      <div className="relative z-10 p-12 pt-36">{/* content */}</div>
    </div>
  </section>
</div>
```

This is **the simplest expression of the card-as-hero paradigm** in the batch. RIVR adds glass, Foundation adds editorial offset, Halo just gives you a clean rounded card holding a video. Use this anytime you want "fullbleed video" but with `rounded-2xl` softness and `px-6` gutter framing.

### 2. The per-brand inline-styled marquee

Per-brand `style={{ fontFamily, fontWeight, letterSpacing, fontSize, textTransform, fontStyle }}` tuned to match each brand's actual wordmark, using **system fonts only**. The astonishing detail: 7 brands, 7 typefaces, zero font loading. Pattern of pattern-recognition that pays off in three seconds.

Use when: showing recognizable brand names in marquee or inline copy without loading their logos. Tune each brand's font/weight/tracking individually based on the actual wordmark.

### 3. Recursive card-with-video

Use the same `relative rounded-X overflow-hidden` + `absolute inset-0 object-cover video` + `relative z-10 content` pattern at multiple scales: hero (rounded-2xl, full viewport), section column (rounded-3xl, 720px min height). The radius escalates with the "softness" of the use.

Use when: the design has a strong primary visual primitive (e.g. card-with-video) and you want to reuse it as a structural rhythm rather than visual repetition.

### 4. 88rem max-width (1408px)

A deliberate "between sizes" container width. Wider than `max-w-7xl` (1280px), narrower than `max-w-[1536px]` (RIVR). Sits at the "professional but not editorial" middle.

Use when: the default Tailwind containers feel either pinched or oversized for the layout's content density.

### 5. Two-weight discipline + alpha-black ramp

TT Norms Pro Regular (400) + Semibold (600) only, hierarchy via `text-black`, `text-black/70`, `text-black/60`, `text-black/50`. No medium, no bold, no black weights. Pairs the foundations rule ("most sites use 2 weights total") with the alpha-color rule (RIVR's `rgba(30,50,90,*)` adapted to black).

Use when: the brand should feel restrained, premium, and committed to type discipline.

### 6. Strict one-surface accent

`#2B2644` lives in exactly 2 places (Info Card 2 + Info Card 3) and never spreads to nav, hero, buttons, or footer. The "surface accent" role is held religiously — never used as a text color, button color, or border color.

Use when: the brand needs a single bold accent color but you want to confine it to a specific content role (not interaction, not branding, just surface).

### 7. The arrow-in-white-circle CTA

Black pill + asymmetric padding (`pl-8 pr-2`) + white-disc-with-black-arrow on the right. Inverts the color logic — the action target is the disc, the button is the chrome.

Use when: pill buttons need more visual identity than a flat pill. Counter-anatomy to the standard "icon left, text right, both same color."

### 8. Dual linear marquees at different speeds

22s (faster, hero) + 30s (slower, footer/backers) = same direction, different tempos. Reads as "ticker tape" rather than "dialogue" (which is what opposite-direction dual marquees do).

Use when: two marquees serve different trust functions (e.g. partners + backers) and should feel related but distinct.

### 9. The Inter-body / TT-Norms-Pro-display escape hatch

For brands that want display character but body legibility, pair the display face (TT Norms Pro) with Inter for body via inline `fontFamily` on specific paragraphs. The display family handles brand; Inter handles reading.

Use when: the chosen display face is brand-perfect but unproven at small body sizes.

### 10. Custom 256×256 SVG logo with two interlocking rounded squares

The halo logo's path is symbolic (encloses wealth, dual nature of peg + reward) and geometric (two paths that interlock via even-odd fill). It's distinctive without being literal.

Use when: a brand needs a logo mark that reads as both abstract and meaningful. Geometric interlocks are an underused logo primitive.

## What's NOT working

1. **No entrance animations anywhere** — the page loads and just exists. For a fintech landing with a video card hero, a 0.6s fade-up cascade on h1 + paragraph + CTA would lift the perceived production value significantly. The current spec produces a "static screenshot that happens to have a video and marquees" feel.

2. **Two simultaneous looping videos** — bandwidth-heavy without mobile-source variants. A real production version would need `<source media="(max-width: 768px)" src="mobile.mp4">` plus a poster fallback. As specified, mobile users on cellular will see jank.

3. **No `prefers-reduced-motion` for marquees or videos** — accessibility gap. The hero brand marquee + backers marquee + 2 looping videos = 4 animations running constantly. Users with vestibular sensitivities need a way to pause all of this.

4. **No focus-visible states specified** — keyboard users get default browser focus rings on the black pill buttons, which is unstyled and looks broken against the design system.

5. **"Use modes" is awkward phrasing** — either a translation artifact or a deliberate choice to avoid "Use cases." Either way, it reads as slightly off-brand for a fintech aimed at builders/companies. "Use cases" or "Industries" would feel more native.

6. **The hero paragraph's Inter escape hatch is inconsistent** — only one paragraph uses Inter; all other body copy uses TT Norms Pro. Either commit to TT Norms Pro for body everywhere (and accept its slight ad-copy feel) or commit to Inter for body everywhere. The split treatment risks feeling like an oversight.

7. **The brand marquee at `mt-24` from the CTA is far** — 96px of vertical space between the "Join us" button and the marquee. On smaller screens (1080p, 13" laptop), this pushes the marquee below the fold inside the card, defeating its purpose as social proof.

8. **No mobile-specific layout for the per-brand marquee** — the system fonts (Georgia, Palatino, Impact, Verdana) will render very differently on iOS Safari vs Android Chrome vs desktop. Brand fidelity is desktop-perfect but mobile-variable.

9. **The Info section's Card 1 with background image is described vaguely** — "CloudFront higgs.ai proxied image" without a specific URL or description. The card's character depends entirely on what that image is. If the image is bad, the card is bad.

10. **The Use Cases section only describes one use case ("Commerce")** — but the left-column copy claims "USD Halo powers a wide range of modes for builders, companies and treasuries." The promise/delivery mismatch (multiple modes promised, one mode shown) is a design+copy alignment issue. Either show 3+ use cases (tabs, cards) or rewrite the copy to claim only Commerce.

11. **The navbar has no scroll-driven background fill** — when the user scrolls past the hero, the navbar stays transparent over `bg-[#F5F5F5]`. This is fine functionally, but a production version would benefit from a soft `bg-white/80 backdrop-blur` on scroll.

12. **No footer in the brief** — the page ends at the Use Cases section. Real production needs a footer with nav links, legal, compliance (Halo is a stablecoin — needs regulatory disclosures, audits, security pages), social.

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **Card-as-hero with `calc(100vh - 96px)`** | Marketing pages where the video should be the hero | When fullbleed video feels too "agency" and you want softened framing |
| **Per-brand inline-styled marquee (system fonts)** | Logo strips, partner marquees, anywhere brand names appear in copy | When loading actual brand SVGs is overkill |
| **Recursive card-with-video pattern** | Section right-columns inside a card-hero page | When the primary visual primitive should reappear at a smaller scale |
| **88rem max-width** | Premium SaaS marketing | When `max-w-7xl` (1280px) feels pinched and `max-w-[1536px]` feels oceanic |
| **Two-weight TT Norms Pro discipline** | Fintech / institutional brands | When the brand budget supports premium type and the team wants restraint |
| **Strict one-surface accent (`#2B2644`)** | Brand systems with a single bold accent | When the accent should live in a specific content role only |
| **Arrow-in-white-circle CTA** | Primary CTAs on dark/branded backgrounds | When pill buttons need more visual identity than flat |
| **Dual linear marquees (22s + 30s)** | Pages with two trust-functions (partners + backers) | When you need ticker-tape rhythm without dialogue |
| **`#F5F5F5` warm-grey "concrete"** | Premium fintech page backgrounds | When white is too clinical and slate-50 is too cool |
| **Alpha-black ramp (`text-black/70 → /50`)** | Hierarchy without weight changes | When the type system uses 2 weights total and needs more steps |
| **Inter-body / brand-display split** | Designs where display face is brand-perfect but body needs legibility | When the brand face is tuned for display, not 16px reading |
| **Asymmetric padding pill button (`pl-8 pr-2`)** | CTAs with icon disc on right | When the disc should hug the button edge |
| **TT Norms Pro from a paid foundry** | High-budget brands where commercial type is part of the identity | When the brand can afford TypeType licensing |
| **Custom geometric interlock logo** | Brands needing a mark that reads abstract + symbolic | When generic crypto-coin / circle marks feel cliché |
| **Reserved `overflow-hidden` for marquee fade** | Hero containers with marquees that should clip under fold | When you want the marquee to feel like it continues off-screen |

## Open questions

1. **What happens on mobile?** The 88rem container shrinks fine, but the per-brand marquee's system fonts render differently across iOS/Android. Does the spec test mobile rendering? Should some brand fonts be loaded as webfonts on mobile for fidelity?

2. **What's the scroll-driven nav state?** The navbar is `absolute` over the hero card. After scrolling past the hero, does it stay transparent over `#F5F5F5`? Add a `bg-white/80 backdrop-blur` on scroll? The spec doesn't say.

3. **Why Inter for the hero paragraph but TT Norms Pro everywhere else?** Deliberate readability choice or oversight? If deliberate, why isn't the rule applied to the Use Cases description and the Info row 1 paragraph (which both default to TT Norms Pro)?

4. **What's in Card 1 of the Info section?** "CloudFront higgs.ai proxied image" — the entire card depends on this image. What is it? A coin render? An abstract gradient? A product screenshot?

5. **What are the other "Use modes" beyond Commerce?** The h2 promises "modes" (plural) but the spec only details Commerce. Are there tabs, a stacked list of more cards, or is "Use modes" itself just an evocative section title and Commerce is the only one shown?

6. **What's the dark mode story?** None of the colors (`#F5F5F5`, `#2B2644`, `text-black`) translate cleanly to a dark theme. Is dark mode out of scope, or does the brand have a dark variant?

7. **What does the production footer look like?** Stablecoin landing pages need extensive footers (terms, compliance, audits, security, careers, social). The spec stops at Use Cases.

8. **What's the actual content of the marquee videos?** Both are autoplay/muted/loop CloudFront B-roll. The hero video must work with `text-black` overlay (so the video should be light-colored / abstract). The Use Cases video must work with the same. What are they showing — abstract motion, money-related imagery, brand atmosphere?

9. **Is `#2B2644` chosen for brand reasons or palette tension?** The plum-navy is distinctive enough to be a brand choice but unusual enough to feel like it could shift in a v2. Is it the brand color or a placeholder?

10. **Why no entrance animations?** Deliberate restraint or under-spec? A 0.6s fade-up cascade would significantly lift the perceived polish without compromising the institutional restraint.

11. **What happens to the brand marquee on slow connections?** The 22s loop starts immediately. If the video underneath hasn't loaded, the marquee floats over the card background until the video paints. Does the spec want a skeleton state?

12. **How does the design scale to 4+ Use Case verticals?** "Commerce" is one card. Production likely needs Lending, Treasury, Payroll, etc. Does each get a card-with-video? A tab system? A stacked list?

---
*Analyzer: design-analyzer (max-depth)*
