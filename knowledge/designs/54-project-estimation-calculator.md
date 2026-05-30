# Design #54 — Project Estimation Calculator Section

**Source:** User paste, batch 1, item 54 of 55 (originally numbered #56a — first half of mashed entry)
**Captured:** 2026-05-29
**Category:** Interactive pricing-calculator section — first batch design with real calculation logic, deployed as a 2-column dark conversion frame with manipulative-but-effective 3-tier price comparison
**Spec ref:** `knowledge/designs/_staging/54-project-estimation-calculator.md`
**One-line essence:** A full-width dark calculator section with `id="calculator-section"` where a 2-column rounded-2xl frame splits into a `#0D0D0D` input form (radio service-type selector, 1-30 page slider, checkbox add-ons, timeline radios — all in vivid `#FF5656` red-pink accents) and a `bg-muted/50` output panel with three stacked cost cards stack-ranking "Typical Agency" and "Regular Freelancer" muted competitors beneath a `bg-gradient-to-r from-pink-500 to-orange-500` "With Webfluin Studio" winner card, the right column held to an oddly-specific `min-height: 717.98px` that betrays it was measured from the final design.

---

## First impression

Project Estimation Calculator is the **first design in the batch with real calculation logic** — not animated counters, not scroll-driven progress bars, not visual estimations, but **a working JavaScript calculator that computes a live cost estimate from form inputs**. Every prior batch design has been **presentation-layer-only** — beautifully spec'd hero blocks, card grids, footers, and feature walls that render once and stay static. Calculator #54 is **the first design where the visitor's actions change the rendered numbers**, and that shift in interaction-class rearranges every other decision.

The calculator format is **a conversion machine disguised as a transparency tool**. The surface promise is *we'll help you understand what your project costs* — the actual mechanic is *we'll show you that we're 80% cheaper than the agencies and freelancers you're considering as alternatives*. The visitor adjusts the sliders, picks the service type, toggles the add-ons — and at every input change, **three numbers update in parallel**: the Typical Agency cost (computed via `8000 + (pages - 1) * 1000`, scaling aggressively), the Regular Freelancer cost (`3000 + (pages - 1) * 500`, also scaling), and Your Webfluin Studio price (computed via the studio's actual pricing formula, scaling far less aggressively). The third number is **always the smallest by an obvious margin**, because the agency and freelancer formulas use **inflated base + per-page rates designed to make the studio look like a steal**.

What lands first is the **chromatic discipline of `#FF5656`** — a **vivid red-pink that occupies the same retina-grabbing territory as warning signs, lipstick-tube red, and 1990s-Pepsi can red**. The hex sits at roughly **OKLCH `~0.66 0.21 26`** — high lightness (66%), high chroma (0.21, well into saturated territory), red-orange hue (26°, slightly warmer than pure red). The color is **everywhere a CTA, accent, or price needs the visitor's attention** — the radio dot center on the active service-type option, the slider thumb and progress fill, the inside of the checked checkbox, the "+$50/pages" add-on price annotations, the "Number of Pages" current-value display — and **nowhere else**. The strict accent discipline turns the form into **a visual scanning tool**: the visitor's eye learns *red-pink = where I'm engaging, where I'm spending, where the cost dimensions live*.

The vibe is **dev-shop self-aware conversion** — the kind of calculator a 5-10 person digital studio (Webfluin Studio, per the "Your price" card) builds when they want to convert visitors who arrived after reading three competitor reviews. The 3-card price comparison's **explicit naming of "Typical Agency" and "Regular Freelancer"** is the conversion-design moment: most competitor comparisons are abstract ("traditional providers", "industry alternatives"); naming the categories the visitor is actually considering elsewhere is **the self-aware-positioning craft move**. The visitor reads it as *yes, you were comparing me to agencies and freelancers — here's what those cost, and here's what I cost*.

The min-height: 717.98px on the right column is **the design's most revealing detail**. The specific pixel value (with **two decimal places of precision**) cannot come from any 4 or 8 or 12 pt grid; it can only come from **`getBoundingClientRect()` on a fully-rendered final design**. Someone measured the actual rendered height of the right column at maximum content state (probably with default `pages=5`, the longest competitor name "Typical Agency charges minimum", all 3 cards stacked) and **hardcoded that number as the min-height** to prevent layout shift when the form values change. This is **production-grade UI-stability engineering**, masquerading as a one-off number.

---

## Layout & composition

### The full-width section with max-w-7xl 2-column inner

```jsx
<section
  id="calculator-section"
  className="w-full bg-background py-16 md:py-28 px-4 md:px-16"
>
  <div className="max-w-7xl mx-auto">
    {/* Header: kicker + h2 */}
    <div className="grid grid-cols-1 lg:grid-cols-2 rounded-2xl overflow-hidden">
      <div className="bg-[#0D0D0D] p-8 lg:p-12 divide-y divide-[#1E1E1E]">
        {/* Calculator form */}
      </div>
      <div className="p-8 lg:p-12 border border-white/10 rounded-r-2xl"
           style={{ minHeight: '717.98px' }}>
        {/* Cost estimation cards */}
      </div>
    </div>
  </div>
</section>
```

The architecture is **three nested containers with two responsive transitions**:

1. **Outer section** — full-viewport-width, `bg-background` (the theme's neutral dark — typically `oklch(0.13 0 0)` or near `#0a0a0a` per a shadcn dark theme), generous responsive padding (`py-16 md:py-28 px-4 md:px-16` — 64-112px vertical, 16-64px horizontal). The outer section reads as **a held breathable container** within the larger page, not a flush-against-other-sections band.
2. **Inner max-w-7xl** — 1280px maximum content width, `mx-auto` centered. This is **the foundations' default marketing max-width** (1280-1440px), making the calculator feel **proportional to the surrounding page** rather than overflowing.
3. **2-column grid** — `grid-cols-1 lg:grid-cols-2` collapses to single-column on mobile/tablet (everything below 1024px lg breakpoint), splits to 50/50 on desktop. The `rounded-2xl overflow-hidden` (16px border radius with content clipping) creates the **single rounded container that contains both columns** — visually they read as **one card with an internal vertical divider**, not as two separate cards with a gap.

The **zero-gap** between columns is the **critical calligraphic decision**. Most 2-column layouts use `gap-4` or `gap-8` to separate columns visually; Calculator #54 uses **no gap**, making the two columns share an internal edge. The left column's right edge is **the visual divider** between input and output — the form *physically connects* to the result panel. This is **the calculator-as-single-instrument metaphor** — input and output are two faces of one device, not two separate widgets sitting next to each other.

The **`overflow-hidden` on the grid** is **structurally required** — without it, the left column's `bg-[#0D0D0D]` would not respect the parent's `rounded-2xl` and the corners would render square inside the rounded container. The clip enforces the **single-card visual** at the geometry level.

### The 3-tier dark surface system

The page uses **three distinct dark surfaces** with **different roles**:

1. **`bg-background`** — the section's outer background (theme's neutral dark). This is the **page-level surface** that the calculator sits *on*.
2. **`bg-muted/50`** — the right column's competitor cards (Typical Agency, Regular Freelancer). The `/50` opacity over `bg-muted` (typically `oklch(0.21 0 0)` in shadcn dark) produces a **translucent muted-grey at ~50% mix with the parent** — a **subtle elevation** that lifts the cards off the background without being aggressive.
3. **`#0D0D0D`** — the left column (calculator form) background, also referenced as a custom value (`#0D0D0D` is roughly `oklch(0.10 0 0)`). This is **deliberately darker than `bg-background`** — making the form column read as **the recessed, more-private surface** where the visitor enters their data.

The **3-tier dark stack** is **dark-mode elevation done right per the foundations**: the form (most-recessed) sits *into* the section background, the right column matches the section background, and the cards within the right column elevate *up* from that background. The visitor's eye reads **the form as the receptive surface** and **the cards as the emergent results** — even though the form column is *visually darker*, not lighter, than the result column.

The choice of `#0D0D0D` over the more common `#0A0A0A` or `#111111` is **likely brand-tuned** — at OKLCH ~0.10, it's between Apple's `#0a0a0e` (cool near-black) and the foundations' "premium" recommendation of `#0d0d10`. The `#0D0D0D` value drops the blue-tint that `#0d0d10` would have (the last `0` vs `0` in green channel, vs the slight `10` blue in `#0d0d10`) — keeping the form chromatically neutral against the `#FF5656` red-pink accent.

### The min-height: 717.98px constraint

```jsx
<div className="..."
     style={{ minHeight: '717.98px' }}>
  {/* Right column content */}
</div>
```

The `min-height: 717.98px` is **the design's most-revealing engineering detail**. The value is:
- **Not a 4-grid multiple** (717.98 / 4 = 179.495 — non-integer)
- **Not an 8-grid multiple** (717.98 / 8 = 89.7475 — non-integer)
- **Not a clean fraction** (no /2, /3, /5, /6 produces it)
- **Has 2 decimal places** — `.98`, not `.0` or `.5`

The only plausible origin is **`element.getBoundingClientRect().height`** measured on a fully-rendered version of the right column at its maximum content state. The developer (or designer) computed the actual rendered height with the 3 cards stacked, the heading, and the description paragraph, and **hardcoded that number as the min-height** to prevent vertical layout shift when the form values change.

This matters because **the right column's content changes height across price values**. The `.toLocaleString()` formatted prices have variable character counts: `$1,234` (5 chars), `$12,345` (6 chars), `$123,456` (7 chars). At the `text-4xl` and `text-5xl` sizes used for the prices, the character-count differences would produce **wrapping behavior at narrower column widths** (mobile) and **subtle baseline shifts even at desktop widths**. Without the min-height pin, **changing the slider value would cause the entire right column to subtly resize** — a CLS (Cumulative Layout Shift) penalty that's both Web-Vitals-bad and visitor-experience-jarring.

The choice to use a min-height (not a fixed height) is **the correct discipline** — the column **can grow** if content exceeds 717.98px (defensive against future content additions), but **won't shrink below** the measured maximum (preventing the CLS jitter). This is **production-grade UI-stability engineering** — the kind of detail that separates a portfolio prototype from a deployed conversion surface.

### The form's 4-section divide-y rhythm

```jsx
<div className="bg-[#0D0D0D] p-8 lg:p-12 divide-y divide-[#1E1E1E]">
  <section>{/* Service Type radios */}</section>
  <section>{/* Number of Pages slider */}</section>
  <section>{/* Add-ons checkboxes */}</section>
  <section>{/* Timeline radios */}</section>
</div>
```

The `divide-y divide-[#1E1E1E]` is **the foundations-canonical CSS divider pattern** — Tailwind's `divide-y` utility adds `border-top` (or equivalent) between all sibling children, with `divide-[#1E1E1E]` setting the divider color to a hairline near-black. At `#1E1E1E` (OKLCH ~0.19) on `#0D0D0D` (OKLCH ~0.10), the divider has roughly **9% lightness delta** from the background — visible enough to register as a deliberate separator, subtle enough not to compete with the form content for attention.

The **4-section vertical rhythm** maps to the **4 distinct decisions the calculator makes**:
1. *What kind of service?* (radio: design / development / both)
2. *How many pages?* (slider: 1-30)
3. *What add-ons?* (checkboxes: content help, SEO)
4. *How fast?* (radio: 7 days / 14 days / regular)

Each section is **a single decision dimension** — the form doesn't mix radios and sliders within a section, doesn't put two unrelated inputs on the same row. This is **the foundations' restraint principle applied to form design** — *one decision per section, one input pattern per decision*. The visitor reads top-down and answers each question in turn; the form doesn't ask them to context-switch within a single block.

The `p-8 lg:p-12` (32-48px) padding is **generous form padding** — the form sections breathe internally without feeling like they're crammed against the column edges. The `divide-y` lines extend the full inner width (from `p-8` left edge to `p-8` right edge), creating **horizontal rhythm bars** that visually segment the form into its 4 questions.

### The right column's vertical card stack

```jsx
<div className="p-8 lg:p-12 border border-white/10 rounded-r-2xl"
     style={{ minHeight: '717.98px' }}>
  <h3>Estimated Cost</h3>
  <p>{description}</p>
  <div className="space-y-4">
    <div className="bg-muted/50 rounded-2xl p-6 space-y-3">{/* Agency */}</div>
    <div className="bg-muted/50 rounded-2xl p-6 space-y-3">{/* Freelancer */}</div>
    <div className="bg-gradient-to-r from-pink-500 to-orange-500
                    text-white rounded-2xl p-6 space-y-3">{/* Yours */}</div>
  </div>
</div>
```

The right column is **a heading + description + 3 stacked cards** with **deliberate progression**: title → context → comparison. The 3 cards are **stacked vertically** (not in a 3-column grid) because the layout already commits horizontal space to the form/result split — there isn't room for a 3-column inner. The vertical stack also **enforces a reading order**: Agency (read first, anchor the visitor on the high price), Freelancer (read second, intermediate price), Your Price (read third, the smallest price — the conclusion).

The `border border-white/10` is **a 1px hairline at 10% white alpha** — `rgba(255, 255, 255, 0.10)` — producing a visible edge against the `bg-background` parent. This is **the column-separator hairline** that gives the right column its own card-like definition within the larger 2-column frame. Combined with the `rounded-r-2xl` (16px radius on the right side only, since the left side connects to the form column at the inner divider), the right column reads as **half of a rounded container** — its right edge curves, its left edge is flat (against the form).

The `space-y-4` (16px) gap between cards is **standard card stacking** — close enough that the 3 cards read as **a single comparison set**, not 3 unrelated cards.

---

## Typography

### The header: mono uppercase kicker + h2 display

```jsx
<div className="text-center mb-12">
  <p className="text-sm font-mono uppercase tracking-widest text-muted-foreground">
    Try project estimation calculator
  </p>
  <h2 className="text-3xl md:text-4xl lg:text-5xl font-normal mt-4">
    Get premium website within your budget
  </h2>
</div>
```

The kicker is **mono uppercase with `tracking-widest`** — Tailwind's `tracking-widest` is `0.1em`, well within foundations' "+0.05em to +0.1em for caps" range. The mono font (likely Geist Mono or similar from the theme) and the uppercase treatment together produce **a technical-precision register** — appropriate for a calculator section where the message is *measurement, computation, transparency*. The `text-muted-foreground` (typically `oklch(0.55 0 0)` in shadcn dark — a desaturated mid-grey) keeps the kicker **quiet** — it's a label, not a headline.

The h2 uses **fluid sizing** (`text-3xl md:text-4xl lg:text-5xl` — roughly 30px → 36px → 48px across breakpoints) with `font-normal` (400 weight). The **400-weight headline at 48px** is **the foundations' "premium-restraint" pattern** — heavier weight (600+) reads as **sales-conversion-pushy**, the lighter 400 weight at large size reads as **editorial-confidence**. Pairing **wide caps kicker (technical) + restrained-weight large h2 (editorial)** produces the **technical-but-not-engineering register** — *we use real math, but we're not nerds about it*.

The h2 copy "Get premium website within your budget" is **the calculator's promise compressed into 6 words** — "premium" (quality positioning) + "within your budget" (affordability positioning). The phrase **doesn't promise the cheapest price** (which would erode the premium claim) — it promises **premium-quality work that fits whatever budget you have**. The calculator then enforces that promise by showing the visitor a price that's lower than the alternatives.

### The form section h3 headings

```jsx
<h3>What kind of service do you need?</h3>
<h3>Number of Pages: <span className="text-[#FF5656]">{pages}</span></h3>
<h3>How fast do you need this?</h3>
```

The form h3 headings are **questions, not labels** — *What kind of service*, *How fast*, etc. The question form is **the conversational-form-design pattern** — talking *to* the visitor rather than labeling fields *for* the visitor. This is the same register as Typeform, Tally, Stripe Checkout's progressive forms — *we're asking you, you're answering us*.

The Number of Pages h3 embeds **the current value as a `#FF5656`-colored span** — `Number of Pages: 5` with the "5" in red-pink. This is **the slider's primary feedback mechanism** — without it, the visitor would have to interpret the slider's position to know the current value. The colored value also gives the slider section **a brand-color moment** that doesn't require physically touching the slider — *the form pulses red at every value-change*.

### The price card typography hierarchy

```jsx
// Agency card
<p className="text-sm text-muted-foreground">Typical Agency charges minimum</p>
<p className="text-4xl font-bold">{`$${agency.toLocaleString()}`}</p>
<p className="text-sm text-muted-foreground">+ Too much extra time & additional cost</p>

// Freelancer card (parallel)
<p className="text-sm text-muted-foreground">Regular Freelancer charges minimum</p>
<p className="text-4xl font-bold">{`$${freelancer.toLocaleString()}`}</p>
<p className="text-sm text-muted-foreground">+ Too much headache & back-and-forth</p>

// Your price card
<p className="text-sm text-white/80">With Webfluin Studio</p>
<p className="text-5xl font-bold text-white">{`$${total.toLocaleString()}`}</p>
<p className="text-sm text-white/80">Save your money, time & headache</p>
```

The price hierarchy is **3 sizes across 3 levels**: `text-sm` for the labels (14px), `text-4xl` for the agency/freelancer prices (36px), `text-5xl` for the Your Price (48px). The **8px size jump** from competitor cards to Your card is **the visual hierarchy that closes the conversion** — the Your Price is **literally larger on the page** than the alternatives, reinforcing the message that *this is the answer you should pick*.

The `font-bold` (700 weight) on the prices is **appropriate for the numeric-emphasis context** — prices need to read as **the loudest typographic element on the card**, and bold weight at 36-48px is **unmistakably the focus**. The `font-bold` is **the heaviest weight in the design** — the form headings are `font-normal`, the body is `font-normal`, only the prices commit to bold. This **weight-reserved-for-numbers** discipline keeps the bold's impact intact.

The subtitle text uses **`text-muted-foreground` on the competitor cards** (the muted-grey theme color) and **`text-white/80` on the Your card** (80% white alpha on the gradient). The `/80` opacity produces **soft white** that reads as **readable but not stark** against the pink-orange gradient — a key contrast tuning detail, because pure white on bright pink-orange would feel **clinical-sterile**; the 80% opacity adds **warmth and integration**.

### The "+$50/pages" price annotations

```jsx
<span className="text-[#FF5656] text-sm">+$50/pages</span>
```

The add-on price annotations are **`#FF5656` at `text-sm`** — small (14px), red-pink, sitting beside the checkbox labels. The format `+$50/pages` is **slightly grammar-loose** — it should technically be "+$50/page" (singular) since the cost is *per page*, or "+$50 × pages" to express the multiplication, but the casual `+$50/pages` reads as **dev-shop-informal** rather than **enterprise-formal**. The casualness is **on-brand for a digital studio** — the calculator doesn't try to feel like enterprise procurement software.

The same `#FF5656` color is used for **the rush/fast timeline annotations**: `+$100/pages` (rush), `+$25/pages` (fast). The consistent color treatment **tells the visitor at a glance which decisions cost more money** — every red-pink annotation in the form is **a cost-increasing toggle**.

---

## Color

### The `#FF5656` brand color discipline

`#FF5656` is the **single chromatic identity** of the calculator section. The hex breaks down as:
- **R: 255, G: 86, B: 86** — pure-channel red plus equal green/blue middles
- **OKLCH equivalent**: ≈ `oklch(0.66 0.21 26)` — high lightness (66%), saturated chroma (0.21), red-orange hue (26°)
- **Display-P3**: enhances slightly (the red channel is at max sRGB, can extend ~10% wider in P3)

The color sits in **the warm-red-pink family**, distinguishable from:
- **Pure red `#FF0000`** (hue 30°, chroma 0.27) — `#FF5656` is **less saturated, more pink-leaning**
- **Coral `#FF7F50`** (hue 40°, chroma 0.16) — `#FF5656` is **redder, more saturated**
- **Salmon `#FA8072`** (hue 27°, chroma 0.12) — `#FF5656` is **more saturated, more vivid**
- **Hot pink `#FF1493`** (hue 0°, chroma 0.30) — `#FF5656` is **redder, less aggressive**

The `#FF5656` is **the calculator's emotional accelerant** — high-saturation reds trigger urgency/excitement responses in most observers, appropriate for **a pricing tool that wants the visitor to feel the engagement of every dollar-decision**.

The color is used in **5 strict places**:
1. **Radio active state**: `border-[#FF5656]` outer ring + `bg-[#FF5656]` inner dot
2. **Slider thumb + filled-track**: the shadcn Slider's primary color override
3. **Checkbox checked state**: `border-[#FF5656] bg-[#FF5656]` with white checkmark
4. **Add-on price annotations**: `text-[#FF5656]` for "+$50/pages" etc.
5. **Slider current-value display**: `text-[#FF5656]` for the dynamic page count

**Nowhere else** does `#FF5656` appear. Not on the section's h2, not on the cards, not on the buttons (there are no buttons), not on any text outside the cost annotations. This is **monochrome-plus-one-accent done with foundations-canonical discipline** — the moment a second accent (say, blue for "info" tooltips or green for "savings") were added, the spell would break.

### The 3-tier dark surface palette

The dark surfaces:
- **`bg-background`** — theme's neutral dark, typically `oklch(0.13 0 0)` ≈ `#1F1F1F` or similar (depends on the active shadcn theme; commonly `#0a0a0a` for default-dark)
- **`bg-muted/50`** — translucent muted-grey, ~50% opacity over the muted theme color (typically `oklch(0.21 0 0)` ≈ `#363636` at full opacity; at /50 it mixes with parent producing ~`oklch(0.17 0 0)`)
- **`#0D0D0D`** — explicit custom value, ≈ `oklch(0.10 0 0)` — **darker than bg-background, the form's recessed surface**

The **3 surfaces** create a **clear depth ordering**: `#0D0D0D` (form, recessed) → `bg-background` (section, neutral) → `bg-muted/50` (cards, elevated). The visitor's eye reads the cards as **lifting up** from the section background, even though the section sits between the recessed form and the elevated cards. This **non-linear depth ordering** (recessed-flat-elevated, not flat-recessed-elevated) is **psychologically deliberate**: the form is the **input chamber** (recessed = private, where you commit your data), the cards are the **answer panel** (elevated = visible, where you see the result).

### The pink-to-orange gradient

```jsx
className="bg-gradient-to-r from-pink-500 to-orange-500"
```

The Your Price card uses **Tailwind's default `pink-500` to `orange-500` gradient**, left-to-right. The colors:
- **`pink-500`** = `#ec4899` — OKLCH `~0.65 0.23 350` — saturated pink, hue 350° (near-magenta-pink)
- **`orange-500`** = `#f97316` — OKLCH `~0.71 0.20 41` — saturated orange, hue 41° (warm orange)

The hue rotation across the gradient spans **350° → 41°**, which is roughly **51° of hue rotation** crossing through **0° (pure red) and beyond into orange**. This is the **warm-spectrum sweep** — the gradient doesn't cross into cool colors (no blue, no purple), staying entirely within **the warm half of the color wheel**. The perceptual result is **a warm-glow card** that reads as **energy, optimism, savings, opportunity**.

The gradient is **horizontal `to-r`**, not diagonal — making the gradient direction **align with the visitor's left-to-right reading direction**. The card reads as **starting in pink (where the eye enters) and resolving into orange (where the eye exits)** — a left-to-right gradient progression that **mirrors the visitor's scanning behavior**.

The choice of pink-orange specifically (vs the more obvious purple-pink Stripe-style gradient, or the blue-cyan AI-tech gradient, or the green-yellow money-success gradient) is **the design's most aesthetic-judgment moment**. Pink-orange is **the "warm-tropical-sunset" gradient palette** — Instagram-coded, generationally-millennial, optimistic-without-being-saccharine. It signals **a digital studio that knows current visual trends** without being **chronically online**. The same gradient family is used by Notion's brand, Linear's accent moments, and dozens of 2024-2026 Y Combinator landing pages.

The contrast between **the warm pink-orange gradient** and **the muted-grey competitor cards** is **chromatic-emotional storytelling**: the competitors are **literally grey, drained of color, monochromatic** — Your Price card is **literally chromatic, full of warmth, visually alive**. The visitor reads the comparison as **dead/alive, dull/vibrant, expensive/exciting** before they even read the numbers.

### What's absent

- **No semantic color system** — no success-green, danger-red, info-blue. The page is **purely `#FF5656` + gradient + neutrals** — semantic colors aren't needed because there's no error or success state to surface (the calculator either computes a result or doesn't render).
- **No second accent** — pink-orange gradient is *only* on the Your Price card, not echoed elsewhere. The `#FF5656` and the gradient are **chromatic relatives** (both warm-red-pink family) but **functionally separate** — `#FF5656` is the form-engagement color, gradient is the conversion-climax color.
- **No glass / backdrop-filter** — the cards are solid surfaces with explicit backgrounds.

---

## Motion

The calculator's motion vocabulary is **almost entirely state-change-driven** — the major motion moments are *value updates triggered by user input*, not entrance animations or scroll-driven reveals.

### The slider thumb drag

Shadcn's `<Slider>` component (Radix UI under the hood) provides **the slider's interaction motion**: as the visitor drags the thumb (`w-5 h-5` circle, customized to `bg-[#FF5656]`), the track fill animates with `transition-all` at the default shadcn duration (~150ms). The thumb itself moves **in real-time with the cursor** — no lag, no easing on the drag itself; the easing only applies to **post-release snap-to-step** behavior.

The `step=1` constraint means the slider snaps to integer page counts (1, 2, 3, ... 30) — there's **no float value possible**. The snap behavior is **invisible during drag** but visible on release if the cursor was between steps.

### The price number updates

When the slider value changes (or any radio/checkbox toggles), the three price numbers **update instantly** — no animated counter, no easing transition between values. The `total.toLocaleString()` outputs a new string and React re-renders the `<p>` with the new content. The visual effect is **a hard swap** — the old number disappears, the new number appears, with no in-between state.

The choice **not to animate the number transitions** is **deliberate UX engineering** — animated number transitions (CountUp, react-spring number tweens) feel **slow at scale**. When a visitor drags the slider from 5 to 30 pages, animated counters would either **lag behind the drag** (showing every intermediate value as the slider moves) or **interfere with the next drag-event**. Hard-swap updates **respect the visitor's tempo** — they see the new number immediately, can adjust again immediately.

The trade-off: **no satisfying "number rolling up" moment** that animated counters provide. For a one-time hero stat (visitor counts, revenue dashboards), animated counters work; for an interactive calculator where the visitor changes the value 5-10 times in a session, hard-swap is the right choice.

### The radio/checkbox state transitions

```jsx
// Radio (active)
<div className="w-5 h-5 rounded-full border-2 border-[#FF5656]
                flex items-center justify-center">
  <div className="w-2 h-2 rounded-full bg-[#FF5656]" />
</div>

// Radio (inactive)
<div className="w-5 h-5 rounded-full border-2 border-white/20" />

// Checkbox (checked)
<div className="w-5 h-5 border-2 rounded border-[#FF5656] bg-[#FF5656]
                flex items-center justify-center">
  <Check className="w-3 h-3 text-white" strokeWidth={3} />
</div>
```

The radio/checkbox transitions between active/inactive states use **CSS `transition-colors` (or `transition-all`) at default shadcn timing** (~150ms). The border-color shift from `border-white/20` to `border-[#FF5656]` produces a **subtle perceptual moment** — the empty circle/square *gains color* when selected.

The **inner dot/checkmark** (the `w-2 h-2 rounded-full bg-[#FF5656]` for radio, the `<Check />` SVG for checkbox) **appears instantly** when the state changes — no scale-in, no fade-in, no animation. This is **the foundations-correct minimal-state-change motion** — the visitor's click/tap *immediately* reflects in the visual, with no lag.

The `strokeWidth={3}` on the Check icon is **heavier than lucide's default 2.0** — making the checkmark **read as confident, deliberate, action-completed**. At 3px stroke on a 12×12px (`w-3 h-3`) icon, the checkmark fills the checkbox's interior visually, making the checked state **unmistakable at a glance**.

### What's absent

- **No entrance animations** — no fade-up-on-scroll, no stagger between sections, no hero-text reveal
- **No hover animations on the form inputs** — radios/checkboxes don't lift, don't scale, don't shadow-up on hover
- **No card hover motion** — the 3 price cards don't respond to hover (they're informational, not actionable)
- **No `prefers-reduced-motion` guard specified** — production should add at minimum a reduced-motion override on the shadcn Slider's transitions
- **No animated price-update easing** — deliberate, per the discussion above

The calculator is **near-zero-motion by design** — every visual change is triggered by the visitor's explicit action, never by ambient/decorative motion. This is **the foundations' "motion has a reason" principle taken to its discipline limit** — if removing the motion wouldn't lose information, it isn't there.

---

## Components

### The custom radio button

```jsx
// Active state
<button onClick={() => setServiceType('both')}
        className="flex items-center gap-3 cursor-pointer">
  <div className="w-5 h-5 rounded-full border-2 border-[#FF5656]
                  flex items-center justify-center">
    <div className="w-2 h-2 rounded-full bg-[#FF5656]" />
  </div>
  <span>Design + Development</span>
</button>

// Inactive state
<button onClick={() => setServiceType('design')}
        className="flex items-center gap-3 cursor-pointer">
  <div className="w-5 h-5 rounded-full border-2 border-white/20" />
  <span>Only Design</span>
</button>
```

The custom radio is **a 20×20px circle with 2px border**, optionally containing **an 8×8px filled inner circle**. The geometry produces a **6px gap between inner dot and outer ring** — visually clear separation, no risk of the dot reading as a fill. The `border-2` (2px) is **heavier than the typical 1px border** — appropriate for **brand-controlled form inputs** where the border *is* the affordance.

The choice to use **native `<button>` elements** (not `<input type="radio">`) is **likely** — the spec doesn't show the exact element, but the pattern is canonical for custom radios. The trade-off: **loss of native radio keyboard navigation** (arrow keys to move between options, space to select). Production-grade implementation should add **explicit `onKeyDown` handlers** to restore keyboard nav, or use **Radix UI's `<RadioGroup>`** (which provides custom styling on top of native radio semantics).

The labels use **conversational copy**: "Only Design", "Only Development", "Design + Development" — not technical labels like "Design Only", "Dev Only", "Full Stack". The "Only" prefix on the single-discipline options is **a quiet positioning move** — it implies the **third option (both) is the default/comprehensive choice**, which matches the `default=both` state.

### The custom checkbox

```jsx
// Checked
<div className="w-5 h-5 border-2 rounded border-[#FF5656] bg-[#FF5656]
                flex items-center justify-center">
  <Check className="w-3 h-3 text-white" strokeWidth={3} />
</div>

// Unchecked
<div className="w-5 h-5 border-2 rounded border-white/20" />
```

The checkbox is **a 20×20px rounded square with 2px border** — same geometry as the radio's outer ring, but **with corners** (`rounded` = 4px in Tailwind default) instead of fully circular. The differentiation **radio = circle, checkbox = square-with-rounded-corners** is **the foundations-canonical form-control convention** — visitors recognize the shape before reading the label.

The checked state **fills the entire interior with `#FF5656`** (no inner dot pattern like the radio) and **overlays a white Check icon at 60% of the interior** (`w-3 h-3` ≈ 12px on a 20px container). The `strokeWidth={3}` makes the checkmark **visually heavy** — appropriate for a 12px icon that needs to read clearly.

### The shadcn Slider

```jsx
<Slider
  min={1}
  max={30}
  step={1}
  value={[pages]}
  onValueChange={(v) => setPages(v[0])}
  className="..."
/>
```

The Slider is **shadcn/ui's component** (built on Radix UI), customized via Tailwind classes to make the **thumb, track, and range fill** all use `#FF5656`. The component provides:
- **Thumb**: 20×20px circle, `bg-[#FF5656]`, slightly raised shadow
- **Track**: thin line, `bg-white/10` (or similar muted), full slider width
- **Range fill**: the portion of the track from `min` to current value, `bg-[#FF5656]`

The `min={1}` and `max={30}` constraints are **practically-reasonable bounds**:
- **1 page** = a single landing page / one-page site
- **30 pages** = a substantial multi-page site (most marketing sites are 5-15 pages; 30 represents a small business directory or content-heavy publication)

The labels "1" and "30" below the slider are **the boundary markers** — the visitor sees the range without needing to interact. The **current value displayed in the h3** (`Number of Pages: 5`) is **the primary feedback** — the slider's position is **secondary information**.

### The price comparison cards (3 variants)

```jsx
// Agency card (muted)
<div className="bg-muted/50 rounded-2xl p-6 space-y-3">
  <p className="text-sm text-muted-foreground">Typical Agency charges minimum</p>
  <p className="text-4xl font-bold">{`$${agency.toLocaleString()}`}</p>
  <p className="text-sm text-muted-foreground">+ Too much extra time & additional cost</p>
</div>

// Freelancer card (muted, parallel)
<div className="bg-muted/50 rounded-2xl p-6 space-y-3">
  <p className="text-sm text-muted-foreground">Regular Freelancer charges minimum</p>
  <p className="text-4xl font-bold">{`$${freelancer.toLocaleString()}`}</p>
  <p className="text-sm text-muted-foreground">+ Too much headache & back-and-forth</p>
</div>

// Your card (gradient, climactic)
<div className="bg-gradient-to-r from-pink-500 to-orange-500
                text-white rounded-2xl p-6 space-y-3">
  <p className="text-sm text-white/80">With Webfluin Studio</p>
  <p className="text-5xl font-bold text-white">{`$${total.toLocaleString()}`}</p>
  <p className="text-sm text-white/80">Save your money, time & headache</p>
</div>
```

The 3 cards share **identical geometry** (`rounded-2xl p-6 space-y-3` — 16px corners, 24px padding, 12px internal vertical spacing) and **identical content structure** (label → price → subtitle). The only **variant axis** is **the surface treatment**:
- **Agency, Freelancer**: `bg-muted/50`, muted text, 36px price
- **Yours**: pink-orange gradient, white text, 48px price (33% larger)

The **parallel structure** is **the comparison's craft moment** — by giving the 3 cards the **same layout, same spacing, same internal structure**, the comparison is **fair on the surface, manipulative in the values**. The visitor's eye reads each card the same way; only the **content** (the actual numbers and the colored surface) differentiates them. This is **the visual rhetoric of "we're showing you all options equally"** while **the values are tuned to make Your Price look like the obvious winner**.

The **subtitle copy** is **the design's emotional-positioning craft**:
- Agency: "Too much extra time & additional cost" — slow + expensive
- Freelancer: "Too much headache & back-and-forth" — chaotic + tedious
- Yours: "Save your money, time & headache" — addresses *all 3* competitor pain points (money/cost, time/extra time, headache/back-and-forth)

The Your card's subtitle is **the explicit synthesis of the competitor problems** — *they're slow, they're expensive, they're stressful, we solve all three*. This isn't subtle — but the calculator's purpose isn't subtlety, it's conversion.

---

## Pricing logic

The actual calculation logic, per the spec:

```js
calculatePrice() {
  const basePrices = {
    design:      { base: 399, perPage: 100 },
    development: { base: 199, perPage: 100 },
    both:        { base: 499, perPage: 200 }
  };
  const { base, perPage } = basePrices[serviceType];

  let total = Math.max(base, base + (pages - 1) * perPage);
  if (needContent) total += pages * 50;
  if (needSEO)     total += pages * 50;
  if (timeline === 'rush') total += pages * 100;
  if (timeline === 'fast') total += pages * 25;

  return total;
}

calculateAgencyCost() {
  const perPage = serviceType === 'both' ? 1000 : 400;
  return 8000 + (pages - 1) * perPage;
}

calculateFreelancerCost() {
  const perPage = serviceType === 'both' ? 500 : 200;
  return 3000 + (pages - 1) * perPage;
}
```

**Worked example** at the default state (serviceType=both, pages=5, no add-ons, regular timeline):
- **Your price**: `499 + (5-1) * 200` = `499 + 800` = **$1,299**
- **Agency**: `8000 + (5-1) * 1000` = `8000 + 4000` = **$12,000**
- **Freelancer**: `3000 + (5-1) * 500` = `3000 + 2000` = **$5,000**

At default, **Your Price is 11% of Agency, 26% of Freelancer**. The ratio is **dramatic by design**.

**Scaling at 30 pages, both service, content + SEO + rush**:
- Your: `499 + 29*200 + 30*50 + 30*50 + 30*100` = `499 + 5800 + 1500 + 1500 + 3000` = **$12,299**
- Agency: `8000 + 29*1000` = **$37,000**
- Freelancer: `3000 + 29*500` = **$17,500**

At max engagement, **Your Price is still 33% of Agency, 70% of Freelancer**. Even at the highest billable configuration, Webfluin Studio remains **the price-rational choice** per the displayed comparison.

The **calculation discipline** is:
- **`base`** scales with service complexity: development (199) < design (399) < both (499)
- **`perPage`** doubles for "both" service (200 vs 100) — recognizing that combined design+dev work per page costs roughly 2x single-discipline
- **Add-ons scale with page count** (`pages * 50`) — content help and SEO are **per-page services**, not flat fees
- **Timeline urgency scales aggressively with page count** (rush = `pages * 100`) — recognizing that **delivering 30 pages in 7 days is exponentially harder than delivering 1 page in 7 days**

The **`Math.max(base, ...)`** on the total is **a defensive minimum-floor** — even if `pages = 0` somehow (which the slider's min=1 prevents), the price would not go below `base`. This is **defensive coding for an edge case the UI shouldn't allow**, but it's foundations-correct *don't add error handling for scenarios that can't happen* with one exception: **input validation at trust boundaries**. The slider is the input boundary; the `Math.max` is the validation.

The **agency/freelancer formulas** are **deliberately inflated**:
- Agency base $8,000 + $1,000/page (both) — this matches the **real high-end of US/EU digital agency pricing** for small business sites
- Freelancer base $3,000 + $500/page (both) — this matches **mid-range Upwork/Toptal freelancer pricing**

The numbers are **not invented from thin air** — they're calibrated to **match actual competitor pricing**, lending the calculator credibility. A visitor who recently received an agency quote in this range will read the calculator as **honest about the market**, which makes them more likely to trust the Webfluin Studio price.

---

## Information architecture

The IA is **single-purpose conversion-funnel** in **2-column horizontal layout**:

1. **Header (centered)** — kicker + h2 establishes the section's purpose: *get a real estimate*
2. **Left column (form, 4 sections)** — the visitor's input chamber:
   - Service Type (3 radios)
   - Number of Pages (slider 1-30)
   - Add-ons (2 checkboxes)
   - Timeline (3 radios)
3. **Right column (output, 3 cards)** — the conversion proof:
   - Typical Agency (anchor high)
   - Regular Freelancer (anchor medium)
   - Your Price (the conclusion, the conversion)

The visitor's natural reading pattern is **left-to-right**: see the form, recognize the inputs, then **glance right to see what they cost**. The 2-column layout makes this glance instant — no scroll required. As the visitor adjusts inputs, the right column updates in their peripheral vision, creating **a tight feedback loop** that encourages further engagement.

The **single-column mobile collapse** (`grid-cols-1 lg:grid-cols-2`) means on phones, the form sits **above** the result. The visitor fills the form, then scrolls down to see the price. This is **less optimal than the desktop layout** (the feedback loop is broken by the scroll), but mobile-form constraints make the side-by-side layout impossible — the columns would each be too narrow.

**No CTA inside the calculator** — there's no "Get this price" button, no "Book a call" button, no "Sign up to lock in" button. The calculator is **a transparency tool**, not a checkout. The conversion action presumably lives **elsewhere on the page** (in the section above or below this one) — likely a "Book a discovery call" CTA that the visitor takes after seeing the favorable price comparison.

The **lack of a CTA inside the calculator is a deliberate restraint**. Adding a "Get Started" button to the Your Price card would **make the calculator feel like a sales pitch**; leaving the visitor to **see the price and then act on their own initiative** makes the calculator feel like **a fair transparency tool that happens to favor the studio**. The conversion happens at the visitor's pace, not the calculator's.

---

## Copy & voice

- **Header kicker: "Try project estimation calculator"** — verb-first ("Try"), category-clear ("project estimation calculator"). The mono-uppercase treatment converts the phrase to **a technical-tool label**. Not "Pricing", not "Get a Quote" — *Try the calculator*, an invitation to interact.
- **H2: "Get premium website within your budget"** — 6 words. "Premium" (quality claim) + "within your budget" (affordability claim) without claiming the *cheapest*. The phrase is **strategically chosen** — it doesn't promise the lowest price, only that the premium quality will fit whatever budget the visitor has.
- **Form question copy**: All h3s are **questions** — *What kind of service do you need?*, *How fast do you need this?*. The question form is **the conversational-form pattern** — second-person, low-friction.
- **Radio labels**: "Only Design", "Only Development", "Design + Development" — the "Only" prefix on single-discipline options subtly positions "Design + Development" as the **comprehensive default**.
- **Add-on labels**: "I will need help with content" and "I want to optimize my website for SEO" — **first-person from the visitor's perspective**, not third-person service descriptions. The visitor reads the checkbox as **a statement they're making about themselves**, not a service the studio is offering.
- **Timeline labels**: "Within 7 Days", "Within 14 Days", "Regular Speed (Based on discussion)" — the "(Based on discussion)" parenthetical on the default option is **a soft trust signal** — *the regular speed isn't a fixed number, it's a conversation*.
- **Agency card label**: "Typical Agency charges minimum" — "charges minimum" is **legally-precise hedging** — *this is what agencies charge at a minimum*, implying *they could charge more*. The "minimum" word does load-bearing legal work without being prominent.
- **Freelancer card label**: "Regular Freelancer charges minimum" — parallel construction to Agency, "Regular" instead of "Typical". The two adjectives subtly differentiate: Agency = the standard / common case, Freelancer = the average / unexceptional case.
- **Your card label**: "With Webfluin Studio" — preposition-first phrasing ("With" not "From" or "At"). The "With" reads as **collaborative-partnership**, not transactional-purchase.
- **Agency subtitle**: "+ Too much extra time & additional cost" — the **+** prefix mirrors the price annotations elsewhere (`+$50/pages`), creating a visual link: *with this option, you also get all these bad things on top of the price*.
- **Freelancer subtitle**: "+ Too much headache & back-and-forth" — different pain points (process pain, not money pain). The two competitor subtitles **cover the two main complaint categories** about traditional service providers.
- **Your subtitle**: "Save your money, time & headache" — **synthesizes the competitor pain points** into a single positive statement. *Money* (vs Agency's "additional cost"), *time* (vs Agency's "extra time"), *headache* (vs Freelancer's "headache and back-and-forth").

The voice is **dev-shop-confident-with-edge** — first-person from the visitor's perspective ("I will need", "I want to optimize"), questions instead of labels, slight grammatical looseness ("/pages" instead of "/page") that reads as **informal-honest** rather than **formal-corporate**. The competitor subtitles are **borderline-aggressive** — calling agencies and freelancers out by name and listing their problems isn't subtle, but it's **the calculator's job to be that direct**.

---

## Tech signals

- **React + TypeScript + Tailwind CSS + shadcn/ui** — the standard batch stack, with shadcn's `<Slider>` component as the only non-trivial dependency.
- **State management**: 5 `useState` hooks for `serviceType`, `pages`, `needContent`, `needSEO`, `timeline`. No external state library; the calculator is **self-contained client state**.
- **Calculation as derived state**: `calculatePrice()`, `calculateAgencyCost()`, `calculateFreelancerCost()` are **pure functions** called on every render. No `useMemo` is specified — for a calculation this cheap (10 lines of math), memoization is unnecessary.
- **Number formatting**: `.toLocaleString()` for thousand-separator display — `12000 → "12,000"`. This **respects the visitor's locale** (en-US gets comma separators, en-DE gets period separators, etc.), which is **the foundations-correct internationalization-by-default approach**.
- **`useToast` hook** is listed as a dependency but the spec **doesn't specify when toasts are triggered**. Likely candidate: a "Price updated" or "Quote sent" toast on some action — but no action triggers it in the visible spec. May be a **vestigial import** from a template; production should audit and remove if unused.
- **lucide-react** for the Check icon in the checkbox.
- **No analytics specified** — for a conversion-focused calculator, production should track every input change (serviceType selections, slider drags, checkbox toggles) plus the final displayed price. The price the visitor settled on is **the most valuable signal** for follow-up sales calls.
- **No form submission handler** — the calculator is presentation-only. The conversion (book a call, request a quote) happens elsewhere on the page.
- **No `prefers-reduced-motion` handling** on the Slider — production should respect motion preferences (Radix UI's Slider does respect them by default, but custom CSS overrides should match).
- **The min-height: 717.98px** — as discussed, this is **measured from the final rendered design**, not derived from a grid system. Production-maintainability note: if the cards' content changes (new card added, subtitle copy lengthened, price font size adjusted), **the min-height value must be re-measured** or replaced with a CSS Grid layout that doesn't require fixed heights.

---

## What's reusable

### 1. The interactive pricing-calculator pattern (form + live result)

```jsx
const [pages, setPages] = useState(5);
const [serviceType, setServiceType] = useState('both');
// ... other state

const total = calculatePrice();
const agency = calculateAgencyCost();
const freelancer = calculateFreelancerCost();

return (
  <div className="grid lg:grid-cols-2">
    <form>{/* inputs */}</form>
    <output style={{ minHeight: '<measured>' }}>
      <Card>{`$${agency.toLocaleString()}`}</Card>
      <Card>{`$${freelancer.toLocaleString()}`}</Card>
      <Card highlight>{`$${total.toLocaleString()}`}</Card>
    </output>
  </div>
);
```

Use when a service-business landing page needs **transparent pricing without revealing the actual price card**. Appropriate for: digital studios, freelancer portfolios, consulting firms, SaaS plans with usage-based pricing. The calculator gives the visitor **agency over the price**, which is more conversion-effective than a static pricing table.

### 2. The 3-card competitor-comparison rhetoric

```jsx
<Card muted>Agency: $$$$$ + bad things</Card>
<Card muted>Freelancer: $$$ + bad things</Card>
<Card gradient highlight>Yours: $$ + all the good things</Card>
```

Use when a brand needs to **position against named competitors** without naming specific brands. The "Typical Agency" + "Regular Freelancer" + "Yours" trio is **the conversion-rhetoric template** — works for any service vertical where the visitor is comparing options.

### 3. The strict `#FF5656` (or any high-chroma) accent on form controls

```jsx
// Radio active: border + dot in brand color
border-[#FF5656]    + inner bg-[#FF5656]

// Checkbox checked: full fill in brand color
border-[#FF5656] bg-[#FF5656]

// Price annotation: text in brand color
text-[#FF5656]
```

Use when a form needs **a single brand color that ties together the visitor's interaction surfaces**. The accent color appears on **every interactive element + every price annotation**, creating a **visual scanning ribbon** that helps the visitor instantly identify *where I'm engaging and where I'm spending*.

### 4. The pink-orange gradient highlight on the conversion card

```jsx
className="bg-gradient-to-r from-pink-500 to-orange-500 text-white"
```

Use when a single card in a comparison group needs to **stand out chromatically** without being **gaudy or out-of-place**. The warm-spectrum gradient signals **energy/optimism**, the white text ensures legibility, the `to-r` direction respects reading order.

### 5. The 3-tier dark surface stack (`bg-background + bg-muted/50 + #0D0D0D`)

```jsx
<section className="bg-background">           {/* tier 1: section */}
  <div className="bg-[#0D0D0D]">              {/* tier 2: recessed input */}
    <div className="bg-muted/50">             {/* tier 3: elevated card */}
```

Use when a dark-mode section needs **3 distinct surface elevations** that don't rely on shadows (which don't read on dark backgrounds). The recessed/neutral/elevated pattern creates **clear visual depth** through lightness alone.

### 6. The `min-height: <measured pixel value>` CLS-prevention pattern

```jsx
<div style={{ minHeight: '717.98px' }}>{/* dynamic-height content */}</div>
```

Use when a container holds **content that changes height based on state**, and the layout shift would be jarring. Measure the maximum content height with `getBoundingClientRect()` (or DevTools), hardcode that value as `min-height`. **Document the measurement** in a comment so future maintainers know why the value is specific.

### 7. The CSS `divide-y` form-section pattern

```jsx
<div className="divide-y divide-[#1E1E1E]">
  <section>{/* question 1 */}</section>
  <section>{/* question 2 */}</section>
  <section>{/* question 3 */}</section>
</div>
```

Use when a form has **multiple distinct decision dimensions** that should be visually separated without explicit divider components. Tailwind's `divide-y` adds the borders **between siblings only**, eliminating the need to manually add `border-top` or `<hr />` between sections.

### 8. The first-person checkbox label pattern

```jsx
<Checkbox label="I will need help with content" />
<Checkbox label="I want to optimize my website for SEO" />
```

Use when checkboxes are **statements the visitor is making about themselves**, not features the brand is offering. The first-person framing increases **visitor identification** with the choice — they're saying *yes, this is me*, not *yes, give me this thing*.

---

## What this design rejects

- **Static pricing tables** — the calculator's premise is that fixed-price tiers don't reflect real project variance
- **Vague competitor language** — "Typical Agency" and "Regular Freelancer" are named, not abstracted
- **Subtle/hedged pricing claims** — the competitor cards explicitly list pain points ("Too much extra time", "back-and-forth")
- **Animated price counters** — hard-swap updates respect the visitor's drag tempo
- **A CTA inside the calculator** — the calculator is transparency, not checkout
- **Multiple accent colors** — strict single-accent (`#FF5656`) + one gradient (pink-orange) discipline
- **Native form controls** — fully custom radios and checkboxes for brand control
- **Layout shift on value changes** — the `min-height: 717.98px` pin prevents CLS jitter

---

*Analyzed 2026-05-29. The calculator's craft is in the *combination*: real math + strict accent color + manipulative-but-effective comparison rhetoric + measured-from-final-design min-height. The pattern transfers to any service business that wants transparent-feeling pricing while still controlling the comparison narrative.*
