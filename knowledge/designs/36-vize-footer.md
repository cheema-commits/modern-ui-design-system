# Design #36 — Vize Footer (Glass-Filter Wordmark)

**Batch position:** 36 of 56
**Component scope:** Premium footer component with massive SVG-filtered wordmark beneath
**Stack:** React + Vite + Tailwind v4 + `lucide-react` + `motion/react`
**Single-typeface system:** Inter 300/400/500/600/700
**Brand color:** `#31A8FF` (sky blue), used twice in the entire composition
**The point:** A footer that is also a wordmark moment, with the wordmark rendered through a handcrafted nine-primitive SVG filter chain that synthesises glass without any image asset, gradient, or backdrop-filter.

---

## First impression

The deliverable is, ostensibly, a footer. Footers are usually the section a designer treats as homework — sitemap, legal, copyright, done. Here the brief inverts that hierarchy: the footer card is the controlled, dense, *useful* element, and beneath it sits the **enormous "vize" wordmark** scaled to `text-[min(25vw,400px)]` — at a 1440px viewport that is 360px tall, capped at 400px on giant screens. The wordmark is not a hero. It is a *signature*, dropped below the deliverable like a designer's monogram at the bottom of a printed poster.

The second impression is the layered surface system. Three near-white tiers stack — page `#F0F1F3`, outer body `#E9EBEE`, inner box `#FFFFFF` — separated by a `48px → 40px` rounded-corner step and a `m-2` (8px) inset. This is exactly the **card-in-card** pattern Apple uses in System Settings and that Notion popularised in document containers. The eye reads three lightness steps before it has registered a single piece of content.

The third impression — and the actual reason this design exists — is the **glass filter on the wordmark**. White inner highlight bleeding from the top, black inner shadow rising from the bottom, an outer `dy=4 / stdDeviation=6` drop shadow grounding the whole thing. No gradient, no image, no mesh. The depth is fabricated entirely from `feFlood + feComposite + feMerge`. This is SVG filter craft at a level you rarely see outside type foundries.

Beyond those three: an asymmetric 5-column grid, lucide-react social pills in `44×44` white-with-shadow treatment (not the dark/glass pill that has dominated since 2023), and a 1.8-second `cubic-bezier(0.16, 1, 0.3, 1)` reveal on the wordmark that is significantly slower than any other animation in this batch.

---

## Layout

The composition is a stack of three vertically-arranged tiers.

**Tier 1 — Page container** (`App.tsx`):
- `min-h-screen md:h-screen` — natural height on mobile (let it scroll), fixed-viewport on desktop (clip overflow).
- `bg-[#F0F1F3]` — the lightest near-grey neutral.
- `flex flex-col items-center justify-start md:justify-center` — top-aligned on mobile, vertically-centred on desktop.
- `overflow-y-auto md:overflow-hidden` — mobile scrolls, desktop doesn't.
- `pt-8 md:pt-0 p-4` — 16px gutter all around, plus extra 32px top on mobile to avoid hugging the status bar.

**Tier 2 — Footer container** (`<footer>`):
- `w-full flex flex-col items-center gap-0`
- `gap-0` is deliberate — the wordmark sits flush below the card, no visual gap. The wordmark's negative space *is* the gap.

**Tier 3 — FooterCard** (the actual footer):
- Container: `w-full max-w-6xl mx-auto` — caps at 1152px even on huge displays. This is a SaaS-tier max-width (Linear and Vercel use ~1280px; this is slightly narrower, giving the card a more "object-like" feel rather than a "section" feel).
- Outer body: `bg-[#E9EBEE] rounded-[48px] border border-slate-200 shadow-sm overflow-hidden`. The 48px radius is generous — at this card width it reads as "rounded rectangle", not "pill". Combined with `shadow-sm` (Tailwind's `0 1px 2px 0 rgb(0 0 0 / 0.05)`), it floats gently.
- Inner box: `bg-white rounded-[40px] m-2 shadow-sm`. The `m-2` = 8px ring of `#E9EBEE` showing around the inner card. The 8px difference between 48px outer and 40px inner is **not arbitrary** — it equals the margin, keeping the curves concentric. This is the "concentric radius" rule that Apple and Notion designers internalise: `inner-radius = outer-radius - margin`.
- Content grid: `p-8 md:p-10 lg:p-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-12`. Padding scales 32/40/48 across breakpoints. Gap is fixed at 48px regardless — generous, magazine-like.

**The 5-column grid** is where the layout earns its sophistication:
- Brand block: `lg:col-span-2` — eats 2 of 5, giving brand 40% weight.
- Product / Science / Company: 1 column each, totaling 60%.
- On `md` it collapses to 2 columns (brand on top spanning both, then a 2×2 of the link columns).
- On mobile it stacks single-column.

The "5 columns with col-span-2 for brand" pattern is a deliberate departure from the typical "4 equal columns" footer. It gives the brand block room to breathe (description text up to `max-w-[320px]`, social row of 3 icons) without dwarfing the link columns. Asymmetric grids communicate confidence — symmetric grids communicate "I used a template."

**Bottom legal bar** sits INSIDE the outer grey wrap but OUTSIDE the white inner box. Container: `px-6 sm:px-12 md:px-16 lg:px-20 py-5 flex flex-col md:flex-row justify-between items-center gap-6`. This is a clever IA move — the legal bar visually belongs to the same card surface (it's in the grey body) but is hierarchically separate from the navigational content (which is in the white card). On mobile it stacks vertically with `gap-6`; on desktop it spreads with `justify-between`.

**Wordmark block** (`GlassText`):
- `relative w-full flex items-center justify-center select-none pt-0`
- The `pt-0` is explicit — no padding above. The wordmark sits as close to the card as possible.
- Inside, the `<motion.div className="relative">` wraps the `<h1>` so the animation transforms the wordmark independently of the SVG filter definition.
- The `<h1>` is `text-[min(25vw,400px)] font-bold tracking-normal leading-none select-none text-white px-4`.

Note that `leading-none` and `select-none` apply to the wordmark — line-height collapsed to 1.0 so the filter glow isn't cut off, and selection disabled because dragging-selecting a 400px wordmark is comical.

**Layout playbook value:** the page-bg → outer-card → inner-card three-tier surface system, combined with the wordmark-as-signature placement below the deliverable, is a transferable composition idea. It works any time you need a single bounded "object" of content (settings panel, dashboard card, hero card, contact form) and want it to feel like a *physical* object rather than a section of a page.

---

## Typography

**Single typeface: Inter.** Loaded from Google Fonts with weights 300, 400, 500, 600, 700. Only three of those weights are actually used in the markup (400 normal, 500 medium, 700 bold) — the 300 and 600 are loaded speculatively. (Aside: this is a small payload waste; in production you'd drop 300 and 600 from the URL.)

**Type stack (from largest to smallest):**

| Element | Class | Computed size | Weight | Color | Purpose |
|---|---|---|---|---|---|
| Wordmark "vize" | `text-[min(25vw,400px)] font-bold tracking-normal leading-none` | 25vw up to 400px | 700 | `#FFFFFF` (then filter) | Brand signature |
| Brand "vize" inline | `text-[26px] font-bold tracking-tight text-[#0F172A]` | 26px | 700 | `#0F172A` | Logo lockup |
| Body description | `text-[16px] font-normal leading-relaxed` | 16px | 400 | `#64748B` | Subhead |
| Link items | `text-[15px] font-medium` | 15px | 500 | `#1E293B` | Nav links |
| Legal bar | `text-[15px] font-medium` | 15px | 500 | `#64748B` / `#1E293B` hover | Legal text |
| Column headers | `text-[14px] font-medium` | 14px | 500 | `#94A3B8` | Section labels |

The progression is **26 → 16 → 15 → 14** for the inline content, plus the **400px outlier wordmark**. The inline scale is dense and SaaS-like — not the editorial 64/24/18 pattern. It uses a Minor Third-ish ratio (16/15 ≈ 1.07, 15/14 ≈ 1.07) but skips the modular jumps because there's no display copy in the card itself.

**Tracking discipline:**
- Logo lockup uses `tracking-tight` (-0.025em on Tailwind v4) — correct for 26px display.
- Wordmark uses `tracking-normal` (0em) — counter-intuitive but correct at this scale because the filter creates apparent edge-blur that *adds* perceived spacing. Tight tracking on the filtered glyphs would make them collide visually.
- Everything else inherits default tracking (effectively 0).

**Weight discipline:**
- Body sits at 400.
- Everything labelable sits at 500 — link items, legal text, column headers, the `© 2025 Vize` line, even the social icons (via inheritance).
- Only the two "vize" instances use 700.

That's a **2-weight system** for the content (400 / 500), plus 700 for the brand mark. This is exactly the "most sites use 2 weights total" principle from the typography foundation — `Body regular + body medium (for emphasis) + display semibold = three uses, two weights`.

**The wordmark scale: `text-[min(25vw,400px)]`.** At 1280px viewport that's 320px. At 1600px+ it caps at 400px. At 600px (small mobile) it's 150px. The `min()` is critical — without the cap, ultra-wide screens would push the wordmark past 500px and it would break the page composition. Fluid typography with a ceiling is the modern responsive type pattern (the typography foundation cites `clamp(2.5rem, 6vw, 5rem)` for h1; this is the extreme version).

**Why `text-white`?** Because the filter generates the visible appearance. The text itself is a flat white `SourceGraphic` that gets composited with the merged filter outputs. If the source were any other colour, the inner-shadow blacks would contaminate the apparent hue. White source → cleanest filter result.

---

## Color

**The palette is monochrome-plus-one.**

| Token | Hex | Use |
|---|---|---|
| Page bg | `#F0F1F3` | App container |
| Card body | `#E9EBEE` | Outer rounded-[48px] body |
| Card inner | `#FFFFFF` | White rounded-[40px] inner |
| Brand mark | `#0F172A` | "vize" logo text (Slate 900) |
| Link default | `#1E293B` | Nav links (Slate 800) |
| Link hover / Logo bg | `#31A8FF` | THE BRAND COLOR |
| Body / Legal | `#64748B` | Subhead + legal text (Slate 500) |
| Column headers | `#94A3B8` | Section labels (Slate 400) |
| Wordmark source | `#FFFFFF` | Pre-filter source for the SVG filter |
| Borders | `border-slate-100/200/300` | Surface separations |

**Three near-white surfaces** (`#F0F1F3 → #E9EBEE → #FFFFFF`) stepping up in lightness as you move from page to outer-card to inner-card. The deltas are small — about 3% L difference between each — and that subtlety is the whole point. Big lightness jumps would look like "panels"; small jumps look like *paper*. This is the same surface model Notion uses for its document layers, and Apple uses for System Settings.

**The brand color `#31A8FF`.** A sky blue at the bright/saturated end of the blue spectrum. In OKLCH terms roughly `oklch(72% 0.165 245)` — high lightness, moderate chroma, mid blue hue. It appears **exactly twice in the rendered footer**:
1. As the logo icon's background fill.
2. As the link hover colour (`hover:text-[#31A8FF]`).

This is the **2-touchpoint accent discipline** at its purest. The colour foundation calls this "the most underused pattern" — a grayscale UI with one saturated hue for actions only. The Vize brief is even stricter than typical mono-plus-accent: there is no third use of the colour anywhere (no underlines, no focus rings, no progress bars, no buttons). The accent's only jobs are *identity* and *affordance signalling*.

**Slate scale dominance.** Everything that isn't pure white or the brand blue is a Tailwind slate: `slate-100` (border), `slate-200` (border), `slate-300` (separator), `slate-400 = #94A3B8` (header text), `slate-500 = #64748B` (body/legal), `slate-800 = #1E293B` (link), `slate-900 = #0F172A` (brand mark). The brief is using Tailwind's pre-existing slate ramp as the *neutral palette*, then layering one brand hue on top. This is the canonical "Radix step model" applied with Tailwind tokens.

**No semantic colours**, because there are no states to signal. No success green, no warning amber, no danger red. A footer doesn't need them.

**Where the colour discipline almost breaks:** the `#31A8FF` logo background versus the `#31A8FF` link hover. These two uses occupy different *roles* (identity vs. interaction) but the same *hue*. In a stricter system you might desaturate the link hover slightly so the brand sky blue is reserved for identity alone. The brief makes the opposite call: same hue, same hex, both uses. Defensible — and arguably *better*, because it reinforces brand recognition every time a user hovers a link.

---

## Motion

The motion design is **almost minimal and one place very deliberate**.

**The wordmark reveal:**
```tsx
<motion.div
  initial={{ opacity: 0, scale: 0.98 }}
  whileInView={{ opacity: 1, scale: 1 }}
  transition={{ duration: 1.8, ease: [0.16, 1, 0.3, 1] }}
  className="relative"
>
```

- `duration: 1.8` — **1800 milliseconds**. By the motion-foundation rule that "UI motion should be 150–400ms, longer for narrative," this is firmly narrative-duration. It says: "stop, look, this is the brand." If the wordmark snapped in at 200ms the filter wouldn't have time to register on the eye.
- `scale: 0.98 → 1.0` — a 2% scale change. Tiny. At 400px wordmark size, that's 8px of horizontal change across 1.8s — a barely-perceptible "settling in" rather than a "popping in."
- `ease: [0.16, 1, 0.3, 1]` — the **"decisive arrival" curve** cited verbatim in the motion foundation. Out-expo-ish, front-loads the motion so the wordmark moves fast early then *eases gently* into its final state. This is the same curve Linear uses on most of its UI entrances.
- `whileInView` — fires only when the element enters the viewport. Critical, because the wordmark sits below the FooterCard and would otherwise have completed its animation before the user scrolled to see it.

**Hover motions on links:**
- `hover:text-[#31A8FF] transition-colors` — colour transition only. Default Tailwind duration (150ms), no easing customisation.

**Hover motions on social pills:**
- `hover:bg-slate-50 transition-all active:scale-95`
- Hover changes background tint subtly. Active press scales to 0.95 — a 5% squeeze, well within the "80–120ms tap" recommendation, though no explicit duration here (uses default).
- `group` class added — anticipating future child-element transitions, currently unused. (Latent code.)

**No other motion.** No scroll-driven anything inside the FooterCard. No staggered entry on the link columns. No icon spin on hover. The footer is *quiet*; the wordmark below is *loud and slow*. The contrast is the design.

**Reduced-motion handling:** not explicitly addressed in the brief. The `whileInView` Motion API will honour `prefers-reduced-motion` if Motion's defaults are respected, but the brief doesn't add an explicit fallback. A production version should add `useReducedMotion()` check from `motion/react` and skip the scale transform when motion is reduced.

---

## Interaction patterns

**Links:** anchor tags with `href="#"` placeholders, basic colour transition on hover, no underline, no focus ring beyond browser default. Production would need a visible `:focus-visible` ring (the colour-foundation reminds us of the 3:1 contrast requirement for focus rings).

**Social pills:** `<button>` elements (not anchors — odd for socials, which should navigate). 44×44 hit area meets WCAG touch-target minimums. The `active:scale-95` plus `transition-all` plus `hover:bg-slate-50` creates a layered feedback: hover tints, press shrinks, both finished in the default ~150ms.

**Legal links:** standard anchor with `hover:text-[#1E293B] transition-colors` — they darken on hover from `#64748B` slate-500 to `#1E293B` slate-800. Notice this is **not** the brand `#31A8FF` — legal links are tertiary nav, they shouldn't compete with primary nav for the brand colour.

**Vertical separator** between legal links: `<div className="w-[1px] h-4 bg-slate-300" />`. 1px wide, 16px tall, slate-300 (`#CBD5E1`). Drawn from the same toolkit as the colour discipline elsewhere — quiet, gridded, exact.

**Selection behaviour:** the wordmark uses `select-none`. So does its container. This prevents accidentally drag-selecting 400px of "vize" text and seeing the raw white text without the filter — which would briefly reveal the trick.

---

## IA

**Footer information architecture:**

1. **Brand block (40% width)** — logo + wordmark + tagline + socials. The "who" of the company.
2. **Product (12% width)** — Features, Solutions, Pricing, Updates. The "what."
3. **Science (12% width)** — Approach, Identity, Research, Metrics. The "how." (Unusual label — most sites would call this "Methodology" or "Approach" but "Science" claims rigour.)
4. **Company (12% width)** — About Us, Partners, Careers. The "who-makes-this."
5. **Legal bar (full width, separate visual tier)** — copyright + Legal Center + User Agreement.

The 4-column groupings (Brand / Product / Science / Company) follow standard SaaS footer convention. What's unusual is the **"Science" column label** — Vize is presumably a marketing or branding agency, and "Science" is a positioning play, claiming methodological rigour against competitors who would call this "Process." This is voice work as much as IA work.

**Newsletter:** none. Many modern footers cram in a newsletter signup; this one doesn't. The absence is deliberate restraint.

**Sitemap completeness:** 11 links total (4+4+3). Lean. A typical SaaS footer would have 25–40 links. The Vize footer treats footer-as-sitemap minimally because the brand-as-wordmark is doing the heavy lifting.

---

## Copy & voice

Sparse — most footer copy is link labels — but the description carries the voice:

> "Premium strategic solutions designed to elevate your brand presence through advanced marketing."

This is **agency-speak**, executed competently:
- "Premium strategic solutions" — claims tier without naming category.
- "designed to elevate your brand presence" — outcome-focused.
- "through advanced marketing" — capabilities-suggestive.

The voice is corporate, confident, slightly impersonal. It matches the visual restraint — no exclamation, no rhetorical questions, no first-person plural ("we"). This is a footer for a buyer who doesn't want personality from their agency.

The legal bar: `© 2025 Vize. All rights reserved.` Standard. The link labels — `Legal Center`, `User Agreement` — are interesting. "Legal Center" instead of "Legal" suggests a destination (a hub) rather than a page. "User Agreement" instead of "Terms of Service" feels slightly Apple/Microsoft-y, less startup-y. Voice consistency without trying.

The column headers — `Product`, `Science`, `Company` — are single words, all sentence-case, no punctuation. Tight.

---

## Tech signals

**Tailwind v4** — this is the cluster including designs #13, #24, #28, #30, #34. Signature lines:
- `@import "tailwindcss";` (v4's one-line replacement for v3's three directives)
- `@theme { --font-sans: ... }` block (v4's CSS-first theming)
- `@layer utilities` for the three custom utility classes

**Inline Google Fonts via `@import url(...)`** — debatable practice in 2026 (introduces a render-blocking roundtrip; production should self-host via `next/font/local` or equivalent, per the typography foundation). For a brief/demo, acceptable.

**`motion/react`** — the rebranded Framer Motion (now just "Motion"), per the motion foundation entry. The brief uses `whileInView` rather than `IntersectionObserver` directly — leaning on the library to handle the visibility detection.

**`lucide-react` for icons** — modern open-source icon set, tree-shakable, 1300+ icons. Used here for `Linkedin`, `Twitter`, `Instagram` glyphs at `w-5 h-5`.

**Triple-utility CSS — only one used.** `.glass-card`, `.text-glass`, and `.liquid-glass` are all defined in `index.css`, but **the markup uses none of them**. The actual glass effect on the wordmark comes from the SVG filter, not from these utilities. They are *latent* — defined for future composability or copy-pasted from another design and left in.

The `.liquid-glass::before` pseudo-element with its `mask-composite: exclude` border-gradient trick is particularly sophisticated:
```css
-webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
-webkit-mask-composite: xor;
mask-composite: exclude;
```
This is the canonical recipe for a **gradient border** (where the border itself is a gradient, not the fill). It's a known technique but rarely seen well-implemented. The 1.4px padding-as-border is intentional — slightly thicker than a true 1px hairline so the gradient remains visible.

**The SVG filter.** This is the centrepiece tech signal.

```xml
<filter id="glass-effect" x="-50%" y="-50%" width="200%" height="200%">
  <feDropShadow dx="0" dy="4" stdDeviation="6" floodColor="#000000" floodOpacity="0.25" result="outer-shadow"/>
  <feComponentTransfer in="SourceAlpha" result="alpha"><feFuncA type="linear" slope="1" /></feComponentTransfer>
  <feOffset in="alpha" dx="0" dy="4" result="offset-white" />
  <feGaussianBlur in="offset-white" stdDeviation="4" result="blur-white" />
  <feComposite in="alpha" in2="blur-white" operator="out" result="inner-white-mask" />
  <feFlood floodColor="#ffffff" floodOpacity="0.25" result="white-fill" />
  <feComposite in="white-fill" in2="inner-white-mask" operator="in" result="inner-white-final" />
  <feGaussianBlur in="alpha" stdDeviation="6" result="blur-black" />
  <feComposite in="alpha" in2="blur-black" operator="out" result="inner-black-mask" />
  <feFlood floodColor="#000000" floodOpacity="0.25" result="black-fill" />
  <feComposite in="black-fill" in2="inner-black-mask" operator="in" result="inner-black-final" />
  <feMerge>
    <feMergeNode in="outer-shadow" />
    <feMergeNode in="SourceGraphic" />
    <feMergeNode in="inner-white-final" />
    <feMergeNode in="inner-black-final" />
  </feMerge>
</filter>
```

The filter's expanded bounding box (`x="-50%" y="-50%" width="200%" height="200%"`) prevents the drop shadow from clipping at the source's edge — necessary because `stdDeviation=6` blur extends well beyond the glyph outlines.

**The recipe, decoded:**
1. `feDropShadow` → outer black shadow (4px down, 6px blur, 25% opacity). Grounds the wordmark.
2. `feComponentTransfer` on `SourceAlpha` → pull alpha as a working channel.
3. `feOffset dy=4` then `feGaussianBlur stdDeviation=4` → offset the alpha 4px down and soften it.
4. `feComposite operator="out"` of the alpha against the blurred-offset → produces an **inner highlight mask** in the upper portion of the glyph.
5. `feFlood #ffffff 0.25` → make a white sheet.
6. `feComposite operator="in"` → confine the white sheet to the highlight mask.
7. Repeat the mask trick *without* offset, using a bigger `stdDeviation=6` blur, to get a **softer all-around inner shadow mask**.
8. `feFlood #000000 0.25` → black sheet.
9. `feComposite operator="in"` → confine black sheet to the shadow mask.
10. `feMerge` → stack `outer-shadow`, `SourceGraphic`, `inner-white-final`, `inner-black-final` in z-order.

The result: a glyph with white from above, black wrapping around the rest, and a drop shadow grounding the whole thing. **It looks like blown glass.** Not because of `backdrop-filter`, not because of an image, not because of any browser-supported glass primitive — entirely from compositing primitives that have been in SVG since 2001.

This is genuinely sophisticated. Most "glass text" effects rely on `background-clip: text` plus a CSS gradient and call it done. This filter is at the level of Adobe Illustrator's Layer Effects panel — multiple stacked operations, each with a specific job.

---

## What's reusable

1. **The full glass-text SVG filter.** Drop the `<defs>` block into any project's invisible SVG, give an `<h1>` or `<span>` `style={{ filter: 'url(#glass-effect)' }}`, set the text to white. Works on any size, any font. Reusable as-is for: hero wordmarks, splash-screen brand marks, dramatic CTA labels, 404-page typography. The filter's bounding-box expansion (`-50% / 200%`) means it scales cleanly to giant text.

2. **The card-in-card-in-page surface system.** Three near-white tiers (`#F0F1F3` page, `#E9EBEE` body, `#FFFFFF` card) plus concentric radii (48 / 40 = 8px margin) plus a soft `shadow-sm` on each. Transfers to: dashboard widgets, settings panels, modal compositions, hero cards on marketing pages. The discipline is the *concentric radius rule* — inner radius = outer radius minus margin.

3. **The 5-column grid with col-span-2 for brand.** Asymmetric weight in footers (and other multi-column blocks) is rare and reads as confident. Useful any time you have one heavy block and multiple lightweight blocks (brand + link columns; primary feature + secondary features; lead story + sidebar items).

4. **The 1.8s `[0.16, 1, 0.3, 1]` "premium signature" curve.** Slow enough to feel narrative, fast enough not to bore. Reusable for: wordmarks, logo reveals, large hero illustrations, anything that *is* the brand statement.

5. **The 2-touchpoint accent discipline.** Pick ONE brand colour and use it exactly twice — once for identity (logo, monogram), once for interaction (hover, focus). The forced scarcity makes both uses land harder. Audit any palette by counting touchpoints: if the brand colour appears more than 2–3 times, you've diluted it.

6. **The wordmark-below-footer placement.** Inverts the hero-as-wordmark convention. Useful for portfolios, agency sites, brand-led products where the wordmark closes the page rather than opens it.

7. **The latent gradient-border via `mask-composite: exclude`.** The `.liquid-glass::before` recipe is a transferable trick for any time you want a 1px border that is itself a gradient (rather than a solid colour).

8. **Three near-white surface tokens.** `#F0F1F3 / #E9EBEE / #FFFFFF` is a workable mini-system for any product UI that needs subtle elevation. Equivalent dark-mode tokens (`#0D0D10 / #16161A / #1C1C20`) form the inverse.

---

## What's NOT working

- **`.text-glass` utility is defined but not used.** Dead code in `index.css`. Either delete it or use it somewhere (perhaps as a hover state on the brand mark, or as treatment for a section heading elsewhere).

- **`.glass-card` and `.liquid-glass` are also defined but not used in this footer.** The brief is showing a footer in isolation; presumably these utilities are for *other* parts of the same hypothetical app. But if this is a standalone deliverable, they bloat the CSS.

- **Inline `@import url(...)` from Google Fonts.** Render-blocking, third-party roundtrip. Production-grade would self-host via `next/font/local` or a similar bundler-aware loader.

- **Inter weights 300 and 600 loaded but never used.** Unnecessary payload. Trim to `wght@400;500;700`.

- **No `prefers-reduced-motion` handling on the 1.8s wordmark reveal.** Motion's `whileInView` may default-honour the OS preference, but for a 1.8-second slow scale animation, explicit handling is best practice.

- **Social icons are `<button>` elements** — should be anchors (`<a href="...">`) since they navigate to external URLs. Buttons fail keyboard expectations (no middle-click to open in new tab).

- **No focus-visible rings on any interactive element.** Links and social pills rely on browser defaults. A focus-ring system needs to be added for keyboard users — the colour foundation reminds us of the 3:1 contrast minimum.

- **The `group` class on social pills is unused.** Nothing in the children responds to `group-hover` or `group-focus`. Either add a child interaction or remove the class.

- **`tracking-tight` on the 26px logo lockup, `tracking-normal` on the 400px wordmark.** Logically backwards — larger type wants *more* negative tracking, not less. The wordmark's `tracking-normal` is defensible because the filter creates apparent edge-glow that fills the gaps, but a `tracking-tight` or `tracking-[-0.02em]` would tighten the form. Worth A/B testing.

- **The wordmark is decorative `<h1>`.** From a semantic-HTML perspective, `<h1>` should be the page's main heading. If this is a footer below a real page (with its own `<h1>`), the wordmark should be a `<div>` or `<p aria-hidden="true">` with `role="img" aria-label="Vize"`.

- **No mobile preview of the wordmark behaviour.** At narrow viewports the `min(25vw, 400px)` collapses to 25vw — on a 320px phone that's an 80px wordmark with the filter applied, which may look weak. Worth specifying a minimum (`max(80px, min(25vw, 400px))` or similar).

---

## Steal-list

1. **The full `feMerge` glass filter.** Drop it in, point a white `<h1>` at it, ship.
2. **Card-in-card-in-page surface stack** with concentric radii.
3. **2-touchpoint accent discipline** — brand colour used exactly twice (identity + interaction).
4. **5-column grid with col-span-2 for the heavy block.**
5. **1.8s `[0.16, 1, 0.3, 1]` reveal** for premium wordmark moments.
6. **Wordmark-below-footer** as signature placement.
7. **Three near-white surface tokens** as a mini-system.
8. **`max-w-6xl` (1152px) card width** — narrower than typical SaaS, makes the card feel object-like.
9. **`leading-none` + `select-none` + `text-white` source pattern** for filter-driven typography.
10. **Slate-scale neutral system + one OKLCH-equivalent brand hue** as a Radix-step palette substitute.

---

## Open questions

1. **What does the `<h1>` page hierarchy actually look like?** If this footer is below a marketing page with its own `<h1>` ("Premium marketing for ambitious brands" or similar), then the wordmark-as-`<h1>` is a semantic conflict. Resolve.

2. **Mobile wordmark legibility.** At 320px viewport the wordmark is 80px tall. Does the filter still read at that size, or does the inner-highlight/inner-shadow collapse into a smudge? The brief doesn't address this — a min-size floor (`clamp(120px, 25vw, 400px)`) might be needed.

3. **Dark mode.** Not specified. Inverting the three-tier surface system (`#0D0D10 / #16161A / #1C1C20`) is straightforward, but the SVG filter's `feFlood #ffffff` and `#000000` would need reconsidering — in dark mode, the inner-highlight white may be too bright against a near-black surface, and the inner-shadow black may vanish into the bg.

4. **Why "Science" as a column header?** Is the brand actually a marketing-science agency, or is this positioning language? The label's specificity affects the rest of the IA.

5. **What's on the rest of the page?** A footer this strong implies a hero and middle-sections that don't fight it. The wordmark below the FooterCard becomes the visual punctuation of the whole page — if the rest of the page also has loud type or competing surface treatments, the wordmark will lose impact.

6. **Performance of the SVG filter at 400px.** SVG filters are CPU-rendered. At a 400px wordmark, on a low-end device, the filter may add 16–40ms to the first paint. Worth measuring.

7. **The `whileInView` trigger threshold.** Motion's default fires when the element is 50% visible. For a 400px wordmark that may already be too late (the user has *seen* it un-animated for a frame). Consider an earlier threshold or `viewport={{ once: true, amount: 0.1 }}`.

8. **Why no newsletter signup?** Most agency footers include one. The absence is either deliberate restraint or a missed conversion opportunity — depends on the business model.

9. **Why three glass utility classes if only the SVG-filter approach is used?** Is the brief copy-pasted from a larger system, or are these utilities intended for other components elsewhere? Affects whether to delete them or keep them.

10. **Is the brand colour `#31A8FF` a Display-P3 candidate?** In sRGB it's already vivid; in P3 it could pop slightly more, matching the saturation often seen in Apple-tier brand colours. Worth experimenting.
