# Design #49 — Neuralyn (Analytics-Dashboard SaaS Hero + Word-Reveal Testimonial)

**Source:** User paste, batch 1, item 49 of 55 (originally numbered #51)
**Captured:** 2026-05-29
**Category:** Analytics-dashboard SaaS landing — pure-black hero with luminosity-blended product shot + scroll-driven testimonial word reveal
**Spec ref:** `knowledge/designs/_staging/49-neuralyn.md`
**Stack inferred:** React + Vite + Tailwind CSS + TypeScript + Framer Motion + shadcn/ui, fontsource-self-hosted fonts, CloudFront-hosted ambient video
**Brand colors:** Pure black `0 0% 0%` + Pure white `0 0% 100%` (shadcn HSL-triple convention)
**Background medium:** CloudFront MP4 — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260307_083826_e938b29f-a43a-41ec-a153-3d4730578ab8.mp4`
**One-line essence:** A pure-black analytics-SaaS landing where a `mixBlendMode: "luminosity"` dashboard image floats over a parallaxed CloudFront video in a `w-screen` full-bleed escape from the parent, then drops into a testimonial whose every word transitions opacity 0.2→1 and color hsl(0 0% 35%)→hsl(0 0% 100%) on scroll position — a two-axis word-by-word reveal in a 4xl/5xl flex-wrap.

---

## First impression

Neuralyn opens on `bg-background` (pure `0 0% 0%` HSL) — the most uncompromising true black in the batch. There's no tinted near-black like Lumina (#41)'s `#0a0a0a`, no cool-navy lean like Convix (#48)'s `#0b0f1a`, no faintly-warm graphite like Mindloop (#26)'s shadcn black. It's `0 0% 0%`. The pure-black canvas sets up the design's central material gesture: the dashboard product shot will be **luminosity-blended** against a video underneath, and luminosity blending against a non-black background would muddy the result. The pure black isn't decorative — it's a *prerequisite* for the blend mode the design hinges on.

The hero stack reads as restrained-SaaS-canonical at first glance: a liquid-glass tag pill ("**New** badge + Say Hello to Corewave v3.2"), a two-line headline ("Your Insights." / "One Clear *Overview*.") where "Overview" swaps into Instrument Serif italic, a subtitle (`text-lg`, color from `--hero-subtitle: 210 17% 95%`), and a single white pill CTA ("Get Started for Free"). The 7xl headline (`text-5xl md:text-7xl`) with `tracking-[-2px]` and `font-medium` is the textbook 2026 marketing display — Inter at 500 weight, aggressive negative tracking, leading 1.15. Three batch signatures stack in three lines: shadcn HSL vars, fontsource self-hosting, single-italic-word emphasis. If the design stopped there it would be a competent member of the Mindloop family.

What makes Neuralyn specific is what happens **below the CTA**: a `w-screen` + `marginLeft: calc(-50vw + 50%)` full-bleed area escapes the parent's max-width constraint, becomes the width of the viewport, holds a 16/9 aspect-ratio container with an autoplay CloudFront video filling the background, and overlays a `max-w-5xl w-[90%] rounded-2xl` dashboard image with `mixBlendMode: "luminosity"`. The dashboard's color is stripped out by the blend mode; only its *luminosity* (light/dark structure) composites against the video. The result is a dashboard that **takes its hue and saturation from the video beneath it** — a true material-physical effect where the product image *inherits the video's chromatic field* while keeping its own structural shapes.

Then both the hero text and the dashboard parallax-scroll on a shared `useScroll` with `offset: ["start start", "end start"]` — the dashboard travels `y: 0 → -250`, the hero text travels `y: 0 → -200` and `opacity: 1 → 0`. A `h-40 bg-gradient-to-b from-background to-transparent z-30` (or the inverse) at the bottom seals the section into the page without a hard edge.

After that the testimonial section appears (`min-h-screen`, `py-24 md:py-32 px-8 md:px-28`, `max-w-3xl mx-auto`) — and this is where the second batch-distinct gesture lives. The testimonial sentence is split into individual `<motion.span>` words, each animated by its own `useTransform` slice on a *different* `useScroll` instance with `offset: ["start end", "end center"]`. Each word gets *two simultaneous transitions* across its scroll slice: opacity from 0.2 to 1, AND color from `hsl(0 0% 35%)` to `hsl(0 0% 100%)`. The viewer scrolls; words fade up *and* brighten in sequence, like a teleprompter that paints itself white one word at a time.

The vibe is **analytics-SaaS-at-craft-tier**. Black-on-black-on-black, two scroll-driven animation systems, one luminosity-blend trick that's barely seen on SaaS pages, two CloudFront videos doing distinct jobs (one as parallax atmosphere, one as the luminosity-blend canvas). This is Mindloop's monochrome editorial sensibility wired into a product-shot hero. The brief is short — two sections plus nav — but each is doing maximum work per pixel.

---

## Layout & composition

### Two sections, two scroll offsets, two animation systems

The page structure is **deliberately minimal**: a hero section that fills the viewport and a testimonial that fills another viewport. No bento, no logo wall, no pricing table, no footer. Two sections is *anti-formula* for a 2026 SaaS landing — most marketing pages run six to ten sections. Neuralyn commits to two and trusts each one to carry the weight a normal six-section page would distribute.

Both sections use `useScroll` from Framer Motion, but with **different offset configurations** — the spec emphasizes this is per-element scroll mapping, not a shared timeline:

| Section | Target ref | Offset | Driven properties |
|---|---|---|---|
| Hero | `sectionRef` | `["start start", "end start"]` | Hero text `y: 0 → -200, opacity: 1 → 0`; Dashboard `y: 0 → -250` |
| Testimonial | `containerRef` | `["start end", "end center"]` | Each word's `opacity: [0.2, 1]` and `color: ["hsl(0 0% 35%)", "hsl(0 0% 100%)"]` across its slice `[i/total, (i+1)/total]` |

The offset choice is **semantically meaningful**:

- `["start start", "end start"]` measures progress from "section top hits viewport top" to "section bottom hits viewport top" — meaning the animation runs while the section is *exiting upward*. Useful for parallax-on-pin: as you scroll past the hero, the content drifts and fades, and by the time the hero is gone, the animation is complete.
- `["start end", "end center"]` measures from "section top hits viewport bottom" to "section bottom hits viewport center" — meaning the animation runs while the section is *entering and partially settling*. This is the **read-along** mapping: words start invisible-grey when the section first appears at the bottom, and finish white when the section sits centered.

Choosing different offsets per section is a sign the designer understands that **scroll-driven animation isn't one tool, it's a family of tools** — each section gets the offset that matches its narrative role. The hero's offset runs the animation on exit (the user is leaving the hero); the testimonial's offset runs the animation on arrival (the user is reading into the testimonial). Same `useScroll` primitive, two completely different reading-phase mappings.

### The `w-screen + calc(-50vw + 50%)` full-bleed escape

The dashboard area is wrapped in:

```jsx
<div
  className="relative w-screen aspect-[16/9] overflow-hidden"
  style={{ marginLeft: 'calc(-50vw + 50%)' }}
>
  {/* video + dashboard image */}
</div>
```

This is the **escape-the-parent-max-width trick**, common in editorial layouts but distinctive in SaaS:

- `w-screen` makes the element exactly viewport-width regardless of its parent's width
- `marginLeft: calc(-50vw + 50%)` pulls the element's left edge to the viewport's left edge
  - `-50vw` shifts left by half a viewport (to the viewport's left edge if the element were 0-width)
  - `+ 50%` adds back half the element's own width (which is `100vw` because of `w-screen`, so `50% = 50vw`)
  - Net: the element starts at `-50vw + 50vw = 0` relative to the viewport, i.e., flush with the left edge
- The parent's max-width (whatever the hero container is constrained to) is **bypassed** — the dashboard area bursts out and spans the full viewport.

This is the same gesture as `margin-left: calc(50% - 50vw)` (which appears in many Tailwind tutorials) — both formulations are equivalent. Neuralyn uses the `-50vw + 50%` form, which reads slightly less intuitively but compiles to the same result.

Why use this instead of just placing the dashboard area outside the constrained parent in the JSX? Because the dashboard area needs to **logically belong to the hero section** (it parallaxes with the hero text, it lives in the same `<section ref={sectionRef}>`) while **visually escaping the hero's content width**. The escape lets you keep the JSX structure clean — everything is a child of the hero section — while the CSS handles the width-break. It's a layout trick that prioritizes *component composition* over *DOM nesting*.

The use of `w-screen` (rather than `100vw`) is also intentional: Tailwind's `w-screen` is `100vw`, but using the utility class makes the responsive variants (`md:w-screen`, etc.) available if needed. In this design they aren't — the escape is unconditional across breakpoints.

### Hero composition

Within the hero's constrained content area, the vertical stack is:

```
[Navbar — horizontal, px-8 md:px-28 py-4]
[Tag pill — liquid-glass with "New" badge + Corewave v3.2 copy]
[Title — text-5xl md:text-7xl, tracking-[-2px], leading-[1.15]]
[Subtitle — text-lg, --hero-subtitle color, br after "goals,"]
[CTA Button — rounded-full px-8 py-3.5]
[Dashboard area — w-screen escape, aspect-16/9, parallax + luminosity blend]
[Bottom gradient fade — h-40 absolute]
```

The hero text content (everything above the dashboard area) is centered (`flex flex-col items-center`) with `mt-16 md:mt-20 px-4`. The dashboard area sits below the CTA in the flow, escaping the hero's content max-width via the `w-screen` trick.

**The bottom gradient fade** (`h-40 absolute bottom-0 left-0 right-0 z-30 pointer-events-none`, gradient from `--background` to `transparent`) is positioned at the bottom of the *hero section*, not the dashboard area — meaning it sits over the bottom 160px of the section's viewport, hiding the bottom of the parallaxed dashboard image into pure black. As the dashboard scrolls up by `y: -250`, its bottom edge would otherwise become visible above the section's bottom; the gradient covers that transition so the dashboard always *fades into black* rather than *cuts off at black*.

The `z-30` is meaningful — it sits **above** the dashboard image (which is `z-20`-ish) but **below** anything that should remain interactive at the section bottom (there's nothing in this case, but the pattern is reusable).

### Testimonial composition

The testimonial is `min-h-screen` (full viewport again), `py-24 md:py-32 px-8 md:px-28`, with content centered to `max-w-3xl mx-auto` and **left-aligned** (`items-start`, `gap-10` vertical between elements):

```
[Quote symbol image — w-14 h-10 object-contain]
[Testimonial text — flex flex-wrap of motion.span words, each with mr-[0.3em]]
[Author row — flex items-center gap-4]
  [Avatar — w-14 h-14 rounded-full border-[3px] border-foreground]
  [Name (text-base font-semibold) + Role (text-sm text-muted-foreground)]
```

The shift from **centered hero** to **left-aligned testimonial** is the section's main compositional gesture. The hero is centered to make the headline-CTA-product the protagonist; the testimonial is left-aligned to make it feel like a *quoted page from a transcript*. Magazine pull-quotes and book testimonial blurbs are conventionally left-aligned; centered testimonial blocks read as ad-copy. Neuralyn's choice puts the testimonial in the editorial tradition, not the SaaS-marketing tradition.

The `max-w-3xl` (48rem, 768px) cap on the testimonial column is the **reading-width foundation** — body text at 4xl/5xl in `text-3xl md:text-5xl font-medium leading-[1.2]` over a 768px column produces approximately 12–18 words per line, which is in the foundations' 60–70ch ideal for body but a *bit narrow for display*. The narrower column means **more lines for the same sentence**, which means **more discrete scroll-reveal moments** — the word-by-word animation runs longer and feels more deliberate when each line holds fewer words.

The `gap-10` between elements (40px) is comfortable. The author row's avatar `w-14 h-14 rounded-full border-[3px] border-foreground` gives the headshot a substantial white ring against the black background — the same visual treatment as portfolio "About me" page headshots, signaling *real person, not stock photo*.

### Section rhythm

Two sections is the entire page. The transition between them is just: end of hero, start of testimonial. There's no logo wall, no feature grid, no pricing. The gradient fade at the bottom of the hero closes Section 1; Section 2 opens with a quote-symbol image at the top-left of its `max-w-3xl` column.

For a SaaS landing this is **extreme restraint**. The Layout foundations call out "Sparse hero → dense bento → sparse quote → dense feature shot → sparse CTA. Each section's job is to make the next one breathe." Neuralyn does sparse hero → sparse quote → end. The page either has more sections not described in the brief (likely), or commits to the radical 2-section structure (also possible — Plain.com and Anthropic-adjacent sites do this).

If this is the complete page, the design is making a **bold positioning bet**: the dashboard image and one testimonial are enough to sell the product. No bento, no pricing, no integrations grid. That's a confidence move only viable when the hero's product shot is *unusually convincing* — which luminosity-blending against a video does help with, because the dashboard ends up looking *unfakeable* (a designer can't easily mock the way a real product would composite against arbitrary video).

---

## Typography

### Inter + Instrument Serif via `@fontsource/*` (npm self-hosting)

The font stack is the canonical 2026 batch pair:
- **Inter** (400, 500, 600, 700) for body/UI via `@fontsource/inter`
- **Instrument Serif** (400, 400-italic) for the single italic word via `@fontsource/instrument-serif`

The loading via fontsource is the **npm-based self-hosting pattern**: instead of `<link>` to Google Fonts (which adds a CSS roundtrip + an inter-origin request), you install the font as an npm package and import its CSS in your entry. Each weight is a separate npm subpath: `import '@fontsource/inter/400.css'` loads only the 400 weight. The fonts ship as woff2, served from the same origin as the app, with no Google Fonts handshake.

This is the same pattern Mindloop (#26) uses, and it's the **most performance-correct font strategy** for a Vite/React app in 2026 — better than Google Fonts (no third-party DNS), as good as `next/font/google` (which auto-self-hosts in Next.js), and ergonomically simple (npm install + import). The choice signals a designer who's optimizing real Lighthouse scores, not just shipping the easy `<link>`.

The four Inter weights (400/500/600/700) is broader than strictly necessary — the design only uses 400 (body), 500 (display + UI emphasis), 600 (the brief mentions but doesn't explicitly show 600 in render — likely loaded for buttons/labels). Loading 700 too is *headroom for production* — if the team later needs a heavier label or a footer mark, the weight is already paid for.

### The 7xl headline with `tracking-[-2px]` and `leading-[1.15]`

`text-5xl md:text-7xl tracking-[-2px] font-medium leading-tight md:leading-[1.15] mb-3`. Three numbers worth examining:

- **text-5xl → text-7xl** (3rem → 4.5rem, so 48px → 72px). The 5xl mobile floor matches Convix's clamp floor of 36px-ish but ticks up to 48px (1.33× as large). The 7xl desktop ceiling is **smaller** than Mindloop's `text-8xl` (96px) but **larger** than Convix's `clamp(... 72px)`. So Neuralyn sits in the **mid-display range** — not as dramatic as Mindloop's editorial pull-out, not as restrained as Convix's clamped subtitle. It's the **canonical 7xl-on-desktop SaaS headline** size.
- **tracking-[-2px]** at 7xl (72px) is approximately `-0.028em` — slightly looser than the foundations' recommendation of `-0.04em` for 64px display, slightly tighter than the conservative `-0.02em`. It's *just enough* negative tracking to feel intentional without crushing the letters. Pixel values for tracking (rather than em values) are a Tailwind-arbitrary-value convention — they evaluate to fixed pixel offsets at all sizes, which means the *relative* tightness changes as the font size changes. At 48px mobile, `-2px` = `-0.042em` (tighter). At 72px desktop, `-2px` = `-0.028em` (looser). The negative tracking scales *inversely* with type size, which is sometimes desirable (display loosens at scale) and sometimes accidental. Em-based tracking would scale proportionally; px-based tracking does not.
- **leading-[1.15]** at md (desktop) is a touch looser than the foundations' display recommendation of 0.95–1.1. The `1.15` lets the descenders of "Insights." and "Overview." breathe under their respective lines. Mindloop used `leading-[0.95]` for its 8xl headlines — much tighter. Neuralyn's looser leading reflects the design's *less-aggressive display posture* — the headline isn't trying to dominate the page; it's reading-friendly, trusting the dashboard image to dominate visually.

### Italic Instrument Serif for "Overview"

```jsx
One Clear <span className="font-serif italic font-normal">Overview</span>.
```

This is the **single-word emphasis pattern** that runs through the batch:

| Design | Italic word | Position |
|---|---|---|
| #26 Mindloop | "Inspired" | "Get *Inspired* with Us" — between sans words |
| #40 Nexora | "Smarter" | "The Future of *Smarter* Automation" — mid-headline |
| #43 dot. | (multiple) | Throughout the calm-typography spec |
| #47 Hotel Booking | "and" | "Book your perfect stay *and* hassle-free" — conjunction |
| #48 Convix | "Agencies" | "Shaping *Agencies* of tomorrow" — second word |
| **#49 Neuralyn** | **"Overview"** | **"One Clear *Overview*." — final word of second line** |

What's distinctive about Neuralyn's instance: the italic word is the **last word of the headline**, the closing note. Most batch instances put the italic in the middle (mid-phrase emphasis) or at the start (opening rhetorical flourish). Neuralyn's "Overview" lands at the end — the *resolution* word, the thing the product *gives you*. This positions the italic less as ornament and more as **the noun the entire headline points toward**. "Your Insights" → "One Clear" → "*Overview*". The headline structures itself as a sentence completing on the italic word.

The `font-normal` is explicit (not `font-medium` like the surrounding sans) because Instrument Serif italic at 400 reads heavier-than-expected relative to its sans cousins at 500. The weight-down in the italic span keeps the visual weight balanced across the headline.

### Subtitle with `--hero-subtitle` CSS variable

```jsx
<p style={{ color: 'hsl(var(--hero-subtitle))' }}>
  Neuralyn helps teams track metrics, goals,<br/>and progress with precision.
</p>
```

The subtitle's `--hero-subtitle: 210 17% 95%` is a **slightly cool, slightly desaturated near-white**. HSL `210 17% 95%`:
- Hue 210° (cool blue)
- Saturation 17% (very low — nearly neutral)
- Lightness 95% (off-white)

Compared to a pure-white subtitle (`0 0% 100%`), the `--hero-subtitle` reads as **a degree dimmer with a hint of cool tint**. The cool tint matches the design's overall cold-tech mood (dashboards, analytics, data); the lightness drop (95% vs 100%) creates *secondary hierarchy* — the subtitle is clearly subordinate to the headline without resorting to a true gray.

This is **micro-tinting for hierarchy** — a more sophisticated move than dropping to `text-muted-foreground` (`0 0% 65%`, which would be a substantial gray jump). The 95%-lightness keeps the subtitle readable at body size while still reading as *not-the-headline*. It's the same trick the Color foundations doc calls out: "*A 14px gray-9 caption next to 14px gray-12 body is hierarchy.*" — except here it's 95%-light vs 100%-light, a much smaller delta, applied to a much larger element.

The `<br/>` after "goals," is a **hard-coded line break for cadence**. The subtitle would naturally wrap, but the explicit break controls *where*. "Neuralyn helps teams track metrics, goals," (line 1, slightly longer) / "and progress with precision." (line 2, shorter). The break creates a *call-and-response* rhythm: the first line establishes what's tracked, the second line establishes *how*. Without the `<br/>`, the wrap would land based on container width and font metrics — unpredictable across browsers.

### Testimonial display type

`text-4xl md:text-5xl font-medium leading-[1.2]` — mobile 36px, desktop 48px. Smaller than the hero headline but still display-grade. The `leading-[1.2]` (versus the hero's `1.15`) gives more breathing room *per line*, which matters because the line-by-line word-reveal animation requires the lines to feel *individually readable* — packed lines would lose the kinetic word-by-word effect.

`flex flex-wrap` for the testimonial container is critical: each word is a `<motion.span>` with `mr-[0.3em]` (right margin 0.3 of the current font size), and the flex-wrap lets each word *flow* into lines determined by the container width and the font metrics. No `<br/>` anywhere in the testimonial — the line breaks happen via flex-wrap math. This means **the animation slices map to scroll position, not to lines** — word #5 might be at the end of line 1 on desktop and the start of line 2 on mobile, but it still gets the same `[5/total, 6/total]` scroll slice. The animation is **word-indexed**, not **line-indexed**.

---

## Color

### shadcn HSL-triple convention

Every color in the brief is specified as a **raw HSL triple** — `0 0% 0%`, `0 0% 100%`, `0 0% 65%`, `0 0% 5%`, `0 0% 20%`, `210 17% 95%` — without the `hsl(...)` wrapper. This is the **shadcn/ui CSS variable convention**:

```css
:root {
  --background: 0 0% 0%;
  --foreground: 0 0% 100%;
  --muted-foreground: 0 0% 65%;
  --card: 0 0% 5%;
  --border: 0 0% 20%;
  --hero-subtitle: 210 17% 95%;
}
```

And usage:
```jsx
<div style={{ background: 'hsl(var(--background))' }}>
```

The wrapper `hsl(...)` happens at the **use site**, not the **definition site**. This lets Tailwind's color utilities work with the variables — `bg-background` becomes `hsl(var(--background) / <alpha-value>)` so you get free opacity support (`bg-background/45`).

This is the same convention as Mindloop (#26) and is **shadcn orthodoxy**. Seeing it in the brief signals a designer who's shipped shadcn projects before and isn't just using shadcn components — they're embracing shadcn's *theming model*. The Color foundations doc emphasizes "**Light and dark versions are paired by step**, not by hex" — shadcn's HSL-triple convention is the technical implementation of that principle.

### The six-step monochrome palette

| Token | HSL triple | Role | Rendered |
|---|---|---|---|
| `--background` | `0 0% 0%` | Page bg | `#000000` pure black |
| `--foreground` | `0 0% 100%` | Primary text + buttons | `#ffffff` pure white |
| `--muted-foreground` | `0 0% 65%` | Secondary text | `#a6a6a6` medium gray |
| `--card` | `0 0% 5%` | Card bg | `#0d0d0d` near-black |
| `--border` | `0 0% 20%` | Border lines | `#333333` dark gray |
| `--hero-subtitle` | `210 17% 95%` | Subtitle text | `#eef1f4` cool off-white |

**Five pure-monochrome tokens plus one cool-tinted accent.** The `--hero-subtitle` is the only token with a non-zero saturation (17%) and a non-zero hue (210° cool blue). Every other surface and text color is *strictly grayscale*.

This is **monochrome-with-one-cool-tint** — even more restrained than the full mono-plus-accent pattern. There's no brand color (no purple like Linear, no blue like Vercel, no orange like Convix). The accent is *just* the cool subtitle, which is barely visible as a tint. The Color foundations doc calls this approach: "*A grayscale UI with one saturated hue for actions only. Forces every choice to earn its color.*" Neuralyn earns its color *in a single subtitle*.

The dashboard, being luminosity-blended over a CloudFront video, **picks up its color from the video** — so the design technically has whatever colors the video has, but those colors are *baked into the moving image*, not into static palette tokens. The brand's palette is mono; the *expression* is whatever the video paints.

### The luminosity blend mode

```jsx
<motion.img
  src="/hero-dashboard.png"
  alt="Dashboard"
  style={{
    mixBlendMode: 'luminosity',
    y: dashboardY,  // parallax transform
  }}
  className="absolute inset-0 m-auto max-w-5xl w-[90%] rounded-2xl"
/>
```

`mixBlendMode: "luminosity"` is one of the eight CSS blend modes that aren't `normal`. The spec from the W3C: *"The element's luminosity replaces the backdrop's luminosity, preserving the backdrop's hue and saturation."* In plain words:
- **Backdrop** (the video below): provides hue and saturation
- **Source** (the dashboard image above): provides luminosity (brightness structure)
- **Result**: the dashboard's color is replaced with the video's color, but the dashboard's *shapes* (its bright/dark structure — text, chart lines, panel edges) remain visible because luminosity carries the shape information

The effect: the dashboard appears to *be made of the video*. Its UI elements take on the video's tint, gradient, and shimmer; the video's color field passes through the dashboard image as if the image were a luminance-keyed window into the video plane.

Compare to other blend modes the design could have used:
- `mixBlendMode: "multiply"` — the dashboard would darken into the video (chroma + luminosity multiply); white dashboard parts would show video colors, dark dashboard parts would stay dark
- `mixBlendMode: "screen"` — inverse of multiply; dashboard would brighten the video where the dashboard is bright, leaving dark dashboard parts as video pass-through
- `mixBlendMode: "overlay"` — combines multiply and screen; the dashboard would "live on top of" the video with both lightening and darkening effects
- `mixBlendMode: "luminosity"` — the chosen one; the dashboard *donates only structure*, the video *donates color*

Luminosity is the **most material-physical** of the options. It produces a result that looks like the dashboard is *projected* onto a translucent screen with the video glowing through. The other blend modes feel digital; luminosity feels optical.

This is also why the page **must be pure black**. If `--background` were `#0a0a0a` instead of `#000`, the dashboard's edges (which sit on the page-level background outside the video container, even briefly during scroll/transition) would composite differently. Pure black is the **null-luminosity** value, making the blend's edge cases predictable.

### Bottom gradient fade

`h-40` (160px) at the section bottom, `bg-gradient-to-t from-background to-transparent`, `z-30`, `pointer-events-none`. This is **a clean section-end seal**:

- 160px height is **substantial** — enough to fade the dashboard's bottom 250px of parallax travel (since `y: 0 → -250`) without the dashboard's bottom ever showing a hard edge
- `from-background to-transparent` goes from solid `#000` at the bottom to transparent at the top of the fade — the dashboard fades *into* black as it scrolls
- `z-30` puts the fade above the dashboard image (which is `z-20`-ish) but below interactive nav (which is `z-40`-ish)
- `pointer-events-none` ensures the fade overlay doesn't block any clicks on elements behind it (though in this design there are no such elements at the section bottom)

The gradient fade is the **anti-edge** technique — the alternative to a hard `border-bottom` or an `overflow-hidden` clip. Both alternatives produce *abrupt* section boundaries; the gradient produces a *vapor* boundary. For a design committed to material-physical effects (luminosity blend, parallax), the vapor boundary is the consistent choice.

---

## Motion

### Two scroll-driven animation systems on different offsets

The design's motion architecture is **two `useScroll` hooks**, each scoped to a different ref, each with a different offset, each driving different properties via `useTransform`.

**Hero scroll system:**

```jsx
const sectionRef = useRef(null);
const { scrollYProgress } = useScroll({
  target: sectionRef,
  offset: ["start start", "end start"]
});

const heroTextY = useTransform(scrollYProgress, [0, 1], [0, -200]);
const heroTextOpacity = useTransform(scrollYProgress, [0, 0.5], [1, 0]);
const dashboardY = useTransform(scrollYProgress, [0, 1], [0, -250]);
```

- Hero text travels up 200px and fades out over the *first half* of the section's scroll (opacity uses `[0, 0.5]` while y uses `[0, 1]`)
- Dashboard travels up 250px over the *full* section scroll — slightly faster than the hero text by 50px, so the dashboard "leads" the parallax

The 50px speed differential is the **parallax depth cue** — the dashboard appearing to move faster than the hero text suggests the dashboard is *closer to the camera*. The hero text recedes; the dashboard advances. This is the inverse of typical hero parallax (background moves slower than foreground); Neuralyn does **foreground-as-product** parallax where the product image is the closest layer.

**Testimonial scroll system:**

```jsx
const containerRef = useRef(null);
const { scrollYProgress } = useScroll({
  target: containerRef,
  offset: ["start end", "end center"]
});

const words = testimonialText.split(' ');
return words.map((word, i) => {
  const start = i / words.length;
  const end = (i + 1) / words.length;
  const opacity = useTransform(scrollYProgress, [start, end], [0.2, 1]);
  const color = useTransform(
    scrollYProgress,
    [start, end],
    ['hsl(0 0% 35%)', 'hsl(0 0% 100%)']
  );
  return (
    <motion.span style={{ opacity, color }} className="mr-[0.3em]">
      {word}
    </motion.span>
  );
});
```

Each word gets its own slice of the section's scroll progress. With ~30 words in the testimonial, each word's slice is roughly `1/30 ≈ 3.33%` of the section's scroll length. As the user scrolls, words light up *sequentially*, each one transitioning across its slice from `0.2 opacity / hsl(0 0% 35%)` (dim gray) to `1 opacity / hsl(0 0% 100%)` (full white).

The **two simultaneous transitions per word** (opacity *and* color) are doing different work:
- **Opacity** controls *visibility* — at 0.2 the word is barely there; at 1 it's solid
- **Color** controls *temperature* — at `hsl(0 0% 35%)` it's a dark gray; at `hsl(0 0% 100%)` it's pure white

The combination means the word **brightens twice over** — once by becoming more opaque (more of its color shows through), once by its color itself becoming whiter. A single opacity transition from 0 to 1 would have the same end state but a different middle state — at 50% progress, the word would be 50% white. With the two-axis transition, at 50% progress the word is 60% opaque AND a medium gray (about `hsl(0 0% 67%)` interpolated), so the *perceived brightness* is roughly the product of opacity and lightness — `0.6 × 0.67 = 0.4`. The word reads as **dimmer in the middle than either transition alone would produce**, which makes the *transition itself* slower-feeling — the word doesn't *snap on*, it *fades in deliberately*.

This is a sophisticated motion-design move. Most scroll-reveal animations are single-axis (opacity-only, or color-only, or transform-only). Neuralyn's two-axis word reveal is **a brighter, more gradient-textured animation** than the single-axis equivalent.

### Entrance animations

The hero has a **staggered fade-up cascade** on mount:

| Element | Initial state | Animate state | Duration | Delay |
|---|---|---|---|---|
| Tag pill | `opacity: 0, y: 10` | `opacity: 1, y: 0` | 0.5s | 0 |
| Title | `opacity: 0, y: 20` | `opacity: 1, y: 0` | 0.6s | 0.1s |
| Subtitle | `opacity: 0, y: 20` | `opacity: 1, y: 0` | 0.6s | 0.2s |
| CTA | `opacity: 0, y: 20` | `opacity: 1, y: 0` | 0.6s | 0.3s |
| Dashboard area | `opacity: 0, y: 40` | `opacity: 1, y: 0` | 0.8s | 0.4s |

The cascade builds **bottom-up vertically** — each element fades up from below, with the dashboard area going the farthest (40px) and the tag pill going the shortest (10px). The total cascade runs for 0.4s + 0.8s = **1.2 seconds** of choreographed entrance.

This is **textbook fade-up cascade** from the Motion foundations: "*Reveal on enter — fade + slight translate-Y, 30–60px, once only.*" The 10–40px range across elements is well within the recommended `30–60px` range; the per-element durations (0.5–0.8s) are slightly long but within reason for a hero where the entrance is the welcome.

The cascade is **complementary to the scroll-driven exit animation** — the hero text fades in over 1.2s on mount, then fades out (`opacity: 1 → 0`) over the first 50% of the user's scroll. Two distinct animation phases: arrive (one-shot, time-based) and depart (scroll-driven). The Motion foundations would approve: each motion has a reason.

### Missing: `prefers-reduced-motion`

The brief doesn't mention `prefers-reduced-motion` guards anywhere. The Motion foundations: "*Always respect `prefers-reduced-motion`. Not optional.*" A production version of this design **must** add:

```jsx
const prefersReducedMotion = useReducedMotion();
const dashboardY = useTransform(
  scrollYProgress,
  [0, 1],
  prefersReducedMotion ? [0, 0] : [0, -250]
);
```

…for every transform. Otherwise users with motion sensitivity (vestibular conditions) get a scrolling page with three simultaneous motion systems running, which can induce nausea. This is the most significant accessibility gap in the brief.

### CTA hover & tap

```jsx
<motion.button
  whileHover={{ scale: 1.03 }}
  whileTap={{ scale: 0.98 }}
  className="bg-foreground text-background rounded-full px-8 py-3.5"
>
  Get Started for Free
</motion.button>
```

`whileHover: scale 1.03` and `whileTap: scale 0.98` are **Framer Motion canonical** for button feedback. The 1.03 hover (3% scale up) is subtle — well within the foundations' recommendation of `1.0 → 1.02` for hover (slightly more aggressive, but still restrained). The 0.98 tap (2% scale down) gives clear physical-press feedback. Both transitions use Framer Motion's default easing, which is a spring with reasonable defaults.

These are the **only hover/tap states specified** in the brief. Nav links, the tag pill, the avatar, the dashboard — none have hover treatments. This is a **CTA-prioritized motion budget** — the design spends its hover energy on the conversion target and lets everything else stay static.

---

## Components

### The Liquid Glass tag pill

```jsx
<div className="liquid-glass px-3 py-2 rounded-lg mb-6 inline-flex items-center gap-2">
  <span className="bg-foreground text-background rounded-md text-sm font-medium px-2 py-0.5">
    New
  </span>
  <span className="text-sm font-medium text-muted-foreground">
    Say Hello to Corewave v3.2
  </span>
</div>
```

The `liquid-glass` class (the brief says "standard pattern") is the canonical 2026 glassmorphism implementation: `bg-white/5 backdrop-blur-md border border-white/10 shadow-inner` or similar. On pure black, the glass shows as a *very subtle elevation* — barely visible as a separate layer until the user looks closely.

The pill structure is **badge-in-pill**: a smaller inner pill (the "New" badge, solid white on black text) sits inside a larger outer pill (the glass capsule with the version copy). The pattern shows up across the batch — Mindloop's social-proof avatar row, Convix's brand badge, Booking Hotel's tagline pill, Neuralyn's tag pill. The inner badge does the *brand-color work*; the outer pill does the *container work*.

Neuralyn's specific instance is **inverted** from the typical pattern: the inner badge is `bg-foreground` (white) with `text-background` (black) — i.e., white badge on black text, on a glass outer pill on a black background. The white inner badge is the **single highest-chroma element above the fold** until the dashboard image appears. It's a small but emphatic moment of *page-defying brightness* in a mostly-black hero.

The "Corewave v3.2" copy is **template-mismatched** (Corewave is not Neuralyn) — same template-carry-over pattern as Hotel Booking (#47)'s "Datacore v3.2" pill. Both are signs the design was adapted from a generic SaaS template and the placeholder version tag wasn't rewritten. Production needs to swap to "Neuralyn v3.2" or "Neuralyn 2.0" or the actual product version.

### The full-bleed dashboard + video area

The most distinctive component in the design:

```jsx
<motion.div
  ref={dashboardRef}
  initial={{ opacity: 0, y: 40 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.8, delay: 0.4 }}
  className="relative w-screen aspect-[16/9] overflow-hidden"
  style={{ marginLeft: 'calc(-50vw + 50%)' }}
>
  {/* Background video */}
  <video
    autoPlay loop muted playsInline
    src="https://d8j0ntlcm91z4.cloudfront.net/.../hf_20260307_083826_....mp4"
    className="absolute inset-0 w-full h-full object-cover"
  />

  {/* Dashboard image with luminosity blend + parallax */}
  <motion.img
    src="/hero-dashboard.png"
    alt="Dashboard"
    style={{
      mixBlendMode: 'luminosity',
      y: dashboardY,  // -250 at scroll end
    }}
    className="absolute inset-0 m-auto max-w-5xl w-[90%] rounded-2xl"
  />

  {/* Bottom gradient fade */}
  <div
    className="absolute bottom-0 left-0 right-0 h-40 z-30 pointer-events-none
               bg-gradient-to-t from-background to-transparent"
  />
</motion.div>
```

Layer-by-layer:

1. **Outer container** — `w-screen` viewport-wide, `aspect-[16/9]` for predictable height, `overflow-hidden` clips both the video bleed and any dashboard overflow during parallax, `marginLeft: calc(-50vw + 50%)` escapes the parent's max-width
2. **Background video** — absolutely positioned `inset-0 w-full h-full object-cover`, plays the CloudFront mp4 as ambient atmosphere
3. **Dashboard image** — absolutely positioned `inset-0 m-auto` (centered), `max-w-5xl w-[90%]` (responsive), `rounded-2xl` for soft corners, `mixBlendMode: 'luminosity'` for the color-stripping blend, `y: dashboardY` for the parallax travel
4. **Bottom gradient fade** — absolutely positioned at bottom 160px, `z-30` over both the video and the dashboard

The composition is **three media layers** plus one effect overlay, all stacked via absolute positioning within a single relative container. The use of `aspect-[16/9]` (rather than a fixed height) means the container's height *scales with viewport width* — on a 1920px screen the container is 1080px tall (1920 × 9/16); on a 1280px screen it's 720px. The dashboard image at `max-w-5xl w-[90%]` similarly scales — on a 1920px screen the image is 1024px wide (5xl cap); on a 768px screen it's 691px wide (90% of 768).

The **parallax travel of -250px** is calibrated to the section's scroll length. With the section being `min-h-screen` and the dashboard area being roughly 56% of the viewport height (16/9 aspect of the viewport width on a 16/9 monitor = viewport height), the dashboard's -250px travel is a substantial fraction of its own height — the dashboard *significantly* moves relative to the viewport. This produces a **visible parallax effect** rather than a subtle one.

### The testimonial word-reveal mechanism

```jsx
function AnimatedWord({ word, scrollYProgress, start, end }) {
  const opacity = useTransform(scrollYProgress, [start, end], [0.2, 1]);
  const color = useTransform(
    scrollYProgress,
    [start, end],
    ['hsl(0 0% 35%)', 'hsl(0 0% 100%)']
  );
  return (
    <motion.span style={{ opacity, color }} className="mr-[0.3em]">
      {word}
    </motion.span>
  );
}

function Testimonial() {
  const containerRef = useRef(null);
  const { scrollYProgress } = useScroll({
    target: containerRef,
    offset: ["start end", "end center"]
  });

  const text = "Neuralyn revolutionized how we handle financial insights using smart analytics. We are now driving better outcomes quicker than we ever imagined! Neuralyn revolutionized how we handle financial insights using smart analytics.";
  const words = text.split(' ');

  return (
    <div ref={containerRef} className="max-w-3xl mx-auto py-24 md:py-32 px-8 md:px-28">
      <img src="/quote-symbol.png" className="w-14 h-10 object-contain" />
      <div className="text-4xl md:text-5xl font-medium leading-[1.2] flex flex-wrap">
        {words.map((word, i) => (
          <AnimatedWord
            key={i}
            word={word}
            scrollYProgress={scrollYProgress}
            start={i / words.length}
            end={(i + 1) / words.length}
          />
        ))}
        <span className="text-muted-foreground ml-2">"</span>
      </div>
      <div className="flex items-center gap-4">
        <img src="/testimonial-avatar.png"
             className="w-14 h-14 rounded-full border-[3px] border-foreground object-cover" />
        <div>
          <div className="text-base font-semibold leading-7 text-foreground">
            Brooklyn Simmons
          </div>
          <div className="text-sm font-normal leading-5 text-muted-foreground">
            Product Manager
          </div>
        </div>
      </div>
    </div>
  );
}
```

The component is **simple-but-elegant**: split text into words, map each word to a `motion.span` with its own scroll slice, let flex-wrap handle line breaks. The `mr-[0.3em]` (right margin 0.3 of font size) creates the inter-word spacing — using `em` units means the spacing scales with the responsive font size (4xl mobile vs 5xl desktop).

The `start = i / words.length` and `end = (i + 1) / words.length` arithmetic divides the section's scroll range evenly across all words. With ~30 words, each word's slice is ~3.33% of the total scroll length. If the section is 100vh tall and the offset spans "start end" to "end center", the *effective* scroll length is roughly 1.5 viewport heights — so each word's slice is ~5% of viewport height of scroll = ~36–55px of scroll on a typical desktop. That's quick — the user scrolls a few pixels and a word lights up. The cumulative effect over the full testimonial is a *fast cascade* — the entire word reveal completes in a single fluent scroll motion, not a labored one.

The brief notes the **testimonial text is repeated mid-sentence** — "Neuralyn revolutionized how we handle financial insights using smart analytics. We are now driving better outcomes quicker than we ever imagined! Neuralyn revolutionized how we handle financial insights using smart analytics." — likely a typo. Production needs to deduplicate.

---

## Information architecture

The page is **two zones**:

1. **Hero zone** — Navbar + headline + dashboard preview + parallax + entrance animations. *The promise + the proof in one section.*
2. **Testimonial zone** — Quote symbol + word-by-word reveal + author attribution. *The third-party validation.*

The visitor's eye journey:

- Lands on the logo (top-left, smallest element but high-chroma white)
- Scans the nav (left to right: Home, Services, Reviews, Contact us, Sign In)
- Drops into the tag pill (white inner badge first, then "Corewave v3.2")
- Reads the headline ("Your Insights." / "One Clear *Overview*.") — the italic "Overview" lands as the final word, the resolution
- Reads the subtitle
- Sees the white "Get Started for Free" CTA
- *Continues past the CTA into the dashboard area* — the luminosity-blended dashboard floating over the CloudFront video
- *Begins to scroll* — hero text fades out and drifts up; dashboard parallaxes up faster; gradient fades it into black at the section bottom
- *Section 2 appears* — quote symbol at top-left
- *Scrolls more* — each word of the testimonial fades in and brightens as it crosses its scroll slice
- Reaches the author row at the bottom — Brooklyn Simmons, Product Manager

The IA is **product → social proof**. There's no feature list, no pricing, no integrations grid. The product shot (luminosity-blended) and one testimonial are the entire argument. This is **maximum-trust positioning** — the design assumes the visitor will believe the product image and the single testimonial. Most SaaS designs cushion this with three more layers of evidence; Neuralyn doesn't.

---

## Copy & voice

- **H1: "Your Insights. One Clear *Overview*."** — six words total, structured as two sentences. The first ("Your Insights.") *names the thing the user already has*. The second ("One Clear Overview.") *promises what the product gives them*. The italic "Overview" is the **noun the headline pivots on**. The two-sentence structure is rare in display headlines — most SaaS heroes use one declarative sentence. Two sentences feels more *reflective*, like the user is reading a short editorial intro.
- **Subtitle: "Neuralyn helps teams track metrics, goals, and progress with precision."** — the canonical "[Product] helps [audience] [verb] [object]" structure. Three objects (metrics, goals, progress) widen the product's scope. "With precision" is the brand-voice closer — precision is the dashboard's promise.
- **CTA: "Get Started for Free"** — generic but specific. "For Free" is the conversion hook — explicit pricing transparency.
- **Tag pill: "Say Hello to Corewave v3.2"** — template-mismatched. "Corewave" is not Neuralyn. The version tag suggests a launch announcement, but the wrong product name dilutes the moment.
- **Testimonial:** "Neuralyn revolutionized how we handle financial insights using smart analytics. We are now driving better outcomes quicker than we ever imagined!" — first half is a value claim, second half is an emotional statement. The exclamation mark is the **only piece of explicit enthusiasm** on the page; everything else is calm-confident. The fact that the testimonial sentence is **repeated immediately after** is almost certainly a brief typo — "Neuralyn revolutionized how we handle financial insights using smart analytics." appears twice in the brief.
- **Author: "Brooklyn Simmons / Product Manager"** — generic name (sounds like a placeholder, possibly from a name generator) but specific role. Production should swap in real attribution.
- **Nav: "Home / Services (ChevronDown) / Reviews / Contact us"** — generic SaaS nav with one tell: "Services" has a ChevronDown, implying a submenu of service offerings. This suggests the product is sold *as a service*, not just *as software* — Neuralyn might be analytics-consulting-with-a-platform, not just a self-serve dashboard.

The voice across the page is **calm, restrained, slightly editorial**. No exclamation marks except the testimonial. No marketing-speak ("revolutionary," "game-changing," "next-gen"). The only superlative is the testimonial's "better outcomes quicker than we ever imagined!" — and that's the customer's voice, not Neuralyn's.

---

## Tech signals

- **React + Vite + TypeScript** — modern stack, Vite over Next.js (the dev experience preference). TypeScript brings type safety to the scroll-driven animations (`useTransform` requires explicit input/output type matching).
- **Framer Motion** for the scroll-driven animations and entrance cascades.
- **shadcn/ui** for theming primitives — HSL CSS variables, Tailwind utility wrappers.
- **Tailwind CSS** for utility-first styling, mixed with inline `style={{}}` for the `marginLeft: calc(...)`, `mixBlendMode`, and HSL-var color references.
- **`@fontsource/inter` + `@fontsource/instrument-serif`** — npm-based self-hosted fonts.
- **CloudFront MP4** — same `d8j0ntlcm91z4.cloudfront.net` + `user_38xzZboKViGWJOttwIXH07lWA1P` as Mindloop (#26), Halo (#44), Stellar.ai (#46), Hotel Booking (#47), Convix (#48), Nexora (#40). Different file (`hf_20260307_083826_...`) but same motionsites lineage.
- **No `prefers-reduced-motion`** — the brief doesn't mention it. Production-critical accessibility gap.
- **No focus-visible states** — keyboard nav users will see default browser focus rings, which clash with the dark theme.
- **No skip-to-content link** — the hero's animated entrance might pose a screen-reader timing problem; a skip link would mitigate.

---

## What's reusable

### 1. The luminosity-blended product-over-video composition

```jsx
<div className="relative w-screen aspect-[16/9] overflow-hidden">
  <video autoPlay loop muted playsInline className="absolute inset-0 w-full h-full object-cover" />
  <img
    src="/product-shot.png"
    style={{ mixBlendMode: 'luminosity' }}
    className="absolute inset-0 m-auto max-w-5xl w-[90%] rounded-2xl"
  />
</div>
```

Use when a product screenshot needs to feel *alive* and *connected to its environment*. The luminosity blend strips the product's color and replaces it with the video's chromatic field — the result is unfakeable, material-physical, and signals craft. Requires a pure-black page background for predictable edge cases.

Use for: SaaS hero product shots, dashboard previews, app screenshots that need to feel *of the world*, not pasted in.

### 2. The `w-screen + calc(-50vw + 50%)` full-bleed escape

```jsx
<div
  className="w-screen"
  style={{ marginLeft: 'calc(-50vw + 50%)' }}
>
  {/* full-viewport-width content inside a constrained parent */}
</div>
```

Use when a constrained section needs to break out and span the full viewport width — for hero media, video backdrops, full-width galleries — while keeping the parent's logical structure intact. The trick is purely CSS, no JS or DOM gymnastics.

Use for: hero product shots, full-bleed images mid-article, video sections inside constrained marketing pages.

### 3. The two-axis scroll-driven word reveal (opacity + color)

```jsx
const opacity = useTransform(scrollYProgress, [start, end], [0.2, 1]);
const color = useTransform(
  scrollYProgress,
  [start, end],
  ['hsl(0 0% 35%)', 'hsl(0 0% 100%)']
);
```

Use when a long quote or paragraph needs to feel *spoken* rather than *displayed*. The dual transition (opacity + color) produces a slower-feeling, gradient-textured reveal that single-axis animation can't match.

Use for: testimonials, manifesto pages, mission statements, long-form quotes in hero sections.

### 4. Two scroll offsets on different elements within one page

```jsx
// Hero: animate while exiting upward
useScroll({ target: sectionRef, offset: ["start start", "end start"] });

// Testimonial: animate while entering from bottom
useScroll({ target: containerRef, offset: ["start end", "end center"] });
```

Use when different sections have different *reading phases*. Exit-driven animations belong on sections the user is leaving; entry-driven animations belong on sections the user is arriving at. The offset matches the role.

Use for: any multi-section page where each section's animation should map to its reading moment, not a global timeline.

### 5. The shadcn HSL-triple theming system

```css
:root {
  --background: 0 0% 0%;
  --foreground: 0 0% 100%;
  --muted-foreground: 0 0% 65%;
  --hero-subtitle: 210 17% 95%;
}
```

```jsx
<div style={{ color: 'hsl(var(--hero-subtitle))' }}>
```

Use when the design needs dark-and-light parity AND wants Tailwind opacity utilities to work with CSS-var colors. The HSL-triple convention enables both.

Use for: any 2026 SaaS landing that takes theming seriously, especially with shadcn/ui adoption.

### 6. The cool-tinted near-white subtitle for sub-hierarchy

`--hero-subtitle: 210 17% 95%` — slightly cool, slightly desaturated, slightly under-luminous. Sits between pure white and muted-gray as a *barely-perceptible* sub-hierarchy.

Use when subtitle text needs to feel *quieter than the headline* without resorting to gray. The cool tint reinforces the design's overall temperature; the slight lightness drop creates hierarchy.

Use for: cold-tech designs (analytics, AI, ops-tools) where pure-white subtitle would feel too loud and a true gray subtitle would feel too far down the hierarchy.

### 7. The fontsource-self-host font pipeline

```bash
npm install @fontsource/inter @fontsource/instrument-serif
```

```js
import '@fontsource/inter/400.css';
import '@fontsource/inter/500.css';
import '@fontsource/inter/600.css';
import '@fontsource/inter/700.css';
import '@fontsource/instrument-serif/400.css';
import '@fontsource/instrument-serif/400-italic.css';
```

Use when shipping Vite or any non-Next.js React app and the design needs to avoid Google Fonts third-party DNS. Each weight is a separate import; only load what you use.

Use for: any production marketing site where Lighthouse Performance score matters.

### 8. The h-40 bottom gradient fade for section-end seal

```jsx
<div className="absolute bottom-0 left-0 right-0 h-40 z-30 pointer-events-none
                bg-gradient-to-t from-background to-transparent" />
```

Use when a section's bottom edge has scrolling or parallaxed content that would otherwise produce a hard cut. The gradient fades the content into the page background, producing a *vapor* boundary rather than a *line* boundary.

Use for: hero sections with parallax media; video-background sections that need to blend into the next section; any layout where `overflow-hidden` would feel too abrupt.

### 9. The `mixBlendMode: 'luminosity'` for material-physical product shots

Beyond the specific Neuralyn implementation, `mixBlendMode: 'luminosity'` is broadly underused in SaaS. It produces results that *feel like the product is part of its environment* in ways that drop-shadows, glass effects, and simple alpha blending can't match.

Use for: any media layered over a colored or video background, when you want the layer to *donate structure* but *take color from beneath*.

### 10. The "split-text-into-spans, animate each" pattern via Framer Motion

The pattern is reusable beyond word reveals — split-text-into-letters, split-text-into-lines, etc. Combined with `useScroll` slices, you get word-by-word, letter-by-letter, or line-by-line scroll-driven animations.

Use for: kinetic typography in heroes, scroll-driven manifestos, animated quote pages, motion-design portfolios.

---

## What's NOT working

1. **The testimonial sentence is repeated** — almost certainly a typo in the brief. "Neuralyn revolutionized how we handle financial insights using smart analytics." appears twice. Production must deduplicate.

2. **"Corewave v3.2" in the tag pill** — template-mismatched copy. The product is Neuralyn, not Corewave. Same issue as Hotel Booking's "Datacore v3.2." Production needs the actual product version.

3. **No `prefers-reduced-motion` guard** — three simultaneous motion systems (hero parallax, dashboard parallax, word reveal) plus an entrance cascade. Users with motion sensitivity will get the full firehose. Critical accessibility gap.

4. **No focus-visible states** — keyboard navigation will show default browser focus rings on the dark theme, breaking the design system.

5. **No skip-to-content** — for screen-reader users, the animated entrance cascade can cause read-aloud timing issues.

6. **Only two sections** — for a SaaS landing this is *aggressively minimal*. The hero promises analytics; one testimonial validates it; the page ends. No pricing, no feature grid, no integrations, no logo wall. Either the brief is partial (likely) or the design commits to ultra-minimalism.

7. **The dashboard image's bottom is permanently hidden by the gradient fade** — even at scroll position 0 (top of page), the bottom 160px of the dashboard area is covered by the fade. The bottom of the dashboard image is *never* seen. If the dashboard has important UI elements near its bottom edge (footer bars, status indicators, action buttons), they're permanently obscured.

8. **The CloudFront video is the dominant visual but unspecified** — what's *in* the video? Abstract motion? Office b-roll? Brand atmospherics? The luminosity blend's effectiveness depends entirely on the video's color and lightness range. Without that info, the design's signature effect is unevaluable.

9. **The word reveal might be too fast on short viewports** — with ~30 words mapped to roughly 1.5 viewport heights of scroll, the cascade finishes quickly. On a tall iPad in portrait, the testimonial section might scroll past too fast for the user to *consciously* register the reveal. The animation needs a *minimum* visibility-time floor.

10. **The two scroll systems share the user's scroll input** — when the user scrolls past the hero into the testimonial, both `useScroll` instances are progressing simultaneously for the duration of the transition. The hero's `["start start", "end start"]` finishes when the section is fully above the viewport top; the testimonial's `["start end", "end center"]` starts when the section first enters from below. There's no conflict (different refs, different sections), but the overlap period is short and the design needs to *feel* like a clean handoff, not a simultaneous animation crisis.

11. **The dashboard's `aspect-[16/9]` is fixed, but the viewport isn't** — on an ultrawide 21:9 monitor, the 16:9 container would have substantial vertical space below the dashboard area before the section bottom is reached. The parallax travel might overshoot or undershoot relative to viewport scroll. Aspect-locked containers in responsive viewports always need scroll-math review.

12. **The "Reviews" nav link is grammatically odd** — Home, Services, Reviews, Contact us. "Reviews" implies a reviews page, but the design only has one testimonial. Either the page is partial and there's a reviews section below, or the nav link doesn't match the product's actual structure.

13. **The Sign In button is solid white (`bg-foreground`)** but doesn't have a `whileHover` or `whileTap` — only "Get Started for Free" does. The two buttons should have parity hover treatments unless there's an explicit reason for the asymmetry.

---

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **`mixBlendMode: 'luminosity'` product-over-video** | SaaS hero product shots | When the product needs to feel *of its environment* |
| **`w-screen + calc(-50vw + 50%)` full-bleed escape** | Constrained sections needing viewport-wide media | When the JSX should stay simple but the layout needs to break out |
| **Two-axis scroll word reveal (opacity + color)** | Testimonials, manifestos, long quotes | When single-axis reveals feel too fast |
| **Two `useScroll` offsets on different elements** | Multi-section pages with phased animations | When exit-animations and entry-animations should coexist |
| **shadcn HSL-triple CSS variables** | Theme-aware design systems | When opacity utilities must work with CSS-var colors |
| **Cool-tinted near-white subtitle** | Dark-mode hero sub-hierarchy | When gray feels too low and white feels too loud |
| **`@fontsource/*` npm self-hosting** | Vite or non-Next.js React apps | When Google Fonts third-party DNS isn't acceptable |
| **h-40 bottom gradient fade** | Section ends with parallax media | When hard `overflow-hidden` cuts feel abrupt |
| **Italic Instrument Serif single-word emphasis at headline end** | Marketing headlines with one resolution noun | When the noun is the headline's destination, not its decoration |
| **Two-section ultra-minimal landing** | Confident SaaS positioning | When the product shot + one testimonial is the entire argument |
| **Pure `0 0% 0%` page background** | Designs with luminosity-blend product shots | When blend-mode edge cases need a null-luminosity baseline |
| **Word-as-motion.span flex-wrap container** | Kinetic typography over flowing text | When line-breaks happen via flex math, not `<br/>` |
| **Inline `<br/>` for subtitle cadence** | Multi-line subtitles needing controlled wrap points | When natural wrap is unpredictable across browsers |
| **CTA-only `whileHover` and `whileTap`** | Conversion-focused designs | When motion budget should concentrate on the primary action |

---

## Open questions

1. **What's in the CloudFront video?** The luminosity blend's effectiveness depends entirely on the video's color and lightness range. Abstract motion? Office b-roll? Brand atmospheric? Without seeing the source frame, the dashboard's appearance is unknowable.

2. **Is the page complete at two sections?** The brief describes hero + testimonial and nothing else. Real SaaS landings have pricing, features, integrations. Is Neuralyn radically minimalist, or is the brief partial?

3. **What does the dashboard PNG actually show?** "Hero-dashboard.png" — analytics charts? KPI tiles? A specific product UI? The luminosity blend renders all of it the same way, but the *shape* of the dashboard determines what the luminosity blend reveals.

4. **What's the `prefers-reduced-motion` fallback?** The brief is silent. A production version needs to disable parallax, disable the entrance cascade, and reduce the word reveal to a simple opacity-only fade.

5. **Why does the testimonial sentence repeat?** Almost certainly a brief typo, but production needs to verify before deduplicating.

6. **What's the dark/light mode story?** The HSL-triple convention enables a paired light mode trivially (swap `--background` from `0 0% 0%` to `0 0% 100%`, etc.), but the design's signature gestures (luminosity blend, pure-black background) are designed for dark. A light version would need to rework the blend mode or accept reduced effect.

7. **Why "Corewave" in the tag pill?** Template copy that wasn't rewritten? Two-product brand? Sub-product callout? The mismatch needs resolution.

8. **What does "Services" submenu contain?** The ChevronDown implies a dropdown. What's listed under Services for an analytics-dashboard SaaS? Implementation? Onboarding? Consulting?

9. **Does the dashboard ever animate without scroll?** A loading sequence where the dashboard fills in its panels? A live-data simulation where charts update? The brief doesn't say — the dashboard might be static or might be its own animated piece.

10. **What's the desktop max-viewport behavior?** On a 2560px ultrawide, the `w-screen` dashboard area is 2560px wide; the `aspect-[16/9]` makes it 1440px tall. That's substantial. Does the parallax travel of -250px scale up, or stay fixed? Fixed travel would feel underweighted on ultrawide.

11. **Is the testimonial reading speed acceptable on mobile?** With ~30 words on a 375px viewport, the word reveal might compress to a few hundred milliseconds of scroll on a quick swipe. Mobile users might miss the reveal entirely.

12. **What's the gauge or chart inside the dashboard?** The luminosity blend renders the dashboard image; that image presumably contains charts. What kind of charts — line, bar, gauge, treemap? The choice affects how the luminosity blend reads.

---

## Cross-references to other batch designs

- **Pure-black `0 0% 0%` shadcn HSL theming** — Mindloop (#26), Neuralyn (#49). Two designs committed to the pure-black HSL-triple convention.
- **`@fontsource/*` npm font hosting** — Mindloop (#26), Neuralyn (#49). The fontsource self-host pattern.
- **Italic Instrument Serif single-word emphasis** — Mindloop (#26 "Inspired"), Nexora (#40 "Smarter"), dot. (#43), Hotel Booking (#47 "and"), Convix (#48 "Agencies"), Neuralyn (#49 "Overview"). Six designs across the batch with the same italic-word move.
- **Scroll-driven word reveal** — Mindloop (#26 mission section with anchor-word emphasis), Neuralyn (#49 testimonial with opacity + color two-axis reveal). Two distinct implementations of the same word-reveal pattern; Neuralyn's is more sophisticated by including color.
- **CloudFront `d8j0ntlcm91z4.cloudfront.net` motionsites videos** — Mindloop (#26), DesignPro (#38), Nexora (#40), Halo (#44), Stellar.ai (#46), Hotel Booking (#47), Convix (#48), Neuralyn (#49). Confirmed motionsites template lineage across at least eight designs.
- **Liquid-glass tag pill with inner badge** — Hotel Booking (#47 "New" + "Datacore v3.2"), Convix (#48 brand badge), Neuralyn (#49 "New" + "Corewave v3.2"). The badge-in-pill pattern.
- **Template-mismatched version-tag copy** — Hotel Booking (#47 "Datacore v3.2" on a hotel site), Neuralyn (#49 "Corewave v3.2" on Neuralyn). Both designs carrying SaaS-template copy that wasn't rewritten.
- **Parallax-on-scroll with Framer Motion `useScroll` + `useTransform`** — Haul Truck (#37), Neuralyn (#49). Two designs using the same primitive for different effects.
- **Bottom gradient fade as section-end seal** — Mindloop (#26 hero, `h-64 from-background to-transparent`), Neuralyn (#49 hero, `h-40 from-background to-transparent`). Same technique, different heights.
- **Analytics / dashboard SaaS category** — Linkflow Boomerang (#12), Aurora (#28), Foundation (#30), Convix (#48), Neuralyn (#49). Five designs in the analytics-or-dashboard family.

---
*Analyzer: design-analyzer (max-depth)*
