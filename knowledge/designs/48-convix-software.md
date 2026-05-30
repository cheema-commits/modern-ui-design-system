# Design #48 — Convix Software (PR-Agency SaaS Hero + Dashboard Preview)

**Source:** User paste, batch 1, item 48 of 55 (originally numbered #50)
**Captured:** 2026-05-29
**Category:** PR / marketing-agency SaaS landing — card-as-hero with video background + bleeding dashboard preview
**Spec ref:** `knowledge/designs/_staging/48-convix-software.md`
**One-line essence:** A bright-orange #ef4d23 PR-agency SaaS hero where a full-viewport rounded video card holds an italic-Serif "Agencies" headline above a warm-cream dashboard tray whose realistic gauges and metric cards deliberately bleed off the bottom edge of the clipped container.

---

## First impression

Convix opens on `bg-[#ededed]` with a `p-3 sm:p-4` outer gutter — the same "page-as-mat" framing pattern as RIVR (#24), Foundation (#30), and Halo (#44). Inside that mat sits a single `rounded-2xl sm:rounded-3xl` card with `overflow-hidden` and `h-[calc(100vh-24px)] sm:h-[calc(100vh-32px)]` — almost the full viewport, minus only the gutter the page bg supplies. The card's background is `#d9d9d9` (a degree warmer/darker than the page bg), so before the video paints there's already a visible elevation: light-mid-grey card on lighter-grey page. A `bg-white/10` overlay sits over the video to soften saturation and make the foreground content readable on any frame the loop happens to be on.

The hero's foreground is calm and confident: a floating pill navbar (`bg-white rounded-full shadow-sm border border-neutral-200 max-w-[760px]`), a small white badge with the brand name + an orange dot, the headline "Shaping *Agencies* of tomorrow" where the word "Agencies" swaps into italic Instrument Serif, a one-line subtitle, and a near-black `#0b0f1a` pill CTA with the now-canonical white/15 inset circle holding a ChevronRight. So far this is the standard 2026 SaaS-hero anatomy. What makes Convix specific is what happens *below* the CTA: a `bg-[#f5f2ee]` (warm cream) `rounded-3xl` dashboard tray containing three realistic product cards — Clicks (6,896 with a -3,382/33% red pill), a Save-and-cancel settings form, and Video Starts at 0 — *bleeding off the bottom edge* of the outer rounded container because the overall card has `overflow-hidden`.

That bleed is the design's signature structural move. The dashboard isn't shown in full. It's *clipped*. The bottom row of dashboard cards visually disappears under the page fold not because the viewport ends, but because the rounded hero container intentionally hides everything below its bottom edge. The visual implication: there's more product than you can see; what's visible is a teaser; the *real* dashboard is on the other side of the clip. This is the **scroll-promise gesture** done structurally rather than with a `Scroll ↓` indicator — RIVR's lift, Foundation's editorial corner, Halo's marquee-clip, and now Convix's dashboard-clip are four different solves for the same problem.

The vibe is **fintech-realism applied to PR-agency-SaaS**. The Clicks card's "-3,382 (33%)" is a real percentage of 6,896 (33.4%, off by rounding). The "Month Target achieved" gauge at 92% with "389K / 425K" end labels — 389,000 is 91.5% of 425,000, so the gauge value tracks the labels. The data isn't placeholder lorem; it's been calculated to be internally consistent. This is the same fintech-realism move as Aurora (#28), Foundation (#30), and Linkflow Boomerang (#12) — *the dashboard preview only works if a careful viewer can audit the numbers*.

---

## Layout & composition

### The 3-tier light surface system

This is the design's quietest but most distinctive choice. There are three light-grey surfaces in play, all unsaturated, all close in value, deliberately stepping in *temperature* rather than *lightness*:

| Surface | Hex | Role | Temperature |
|---|---|---|---|
| Page background | `#ededed` | Outer mat the card sits on | Neutral cool |
| Hero card bg | `#d9d9d9` | Card body under the video | Neutral cool, darker |
| Dashboard tray | `#f5f2ee` | Warm cream, holds the white cards | Distinctly warm |

The `#ededed → #d9d9d9` step is **cool-on-cool elevation** (Δ20 in lightness, same hue). The `#d9d9d9 → #f5f2ee` step is **warm-on-cool contrast** — the dashboard tray reads visibly warmer than the surrounding card because its hex has more red and yellow channels (`f5 f2 ee` vs `d9 d9 d9`). On a single page you get cool-cool-warm rhythm, which is rarer than the typical cool-cool-cool or warm-warm-warm gradient.

Why this works:
- **The page-and-card pairing reads as "physical layers"** — `#ededed` is the desk, `#d9d9d9` is the laptop screen edge, the video is the desktop wallpaper. The temperature match keeps the metaphor coherent.
- **The cream tray feels like a different material** — paper-on-aluminum, or a printed report card on a tablet. The warmth shift is *just enough* to read as "this is a different surface, not the same surface lit differently."
- **All three values sit in the high-light range** — there is no dark surface anywhere in the design. The entire page is bright. Hierarchy comes from temperature steps and corner-radius escalation (`rounded-2xl` outer → `rounded-3xl` tray → `rounded-2xl` cards), not from value contrast.

This 3-tier light system is more nuanced than RIVR's `#f0f0f0`-mono or Halo's `#F5F5F5`-mono. It's closest in spirit to Foundation (#30)'s editorial pairing, but Foundation uses one warm + one near-black. Convix commits to **three lights with a deliberate temperature step**.

### The clip-and-bleed dashboard

The structural pattern:

```jsx
<div className="bg-[#ededed] p-3 sm:p-4">
  <div className="relative w-full overflow-hidden bg-[#d9d9d9] rounded-2xl sm:rounded-3xl
                  h-[calc(100vh-24px)] sm:h-[calc(100vh-32px)]">
    <video className="absolute inset-0 w-full h-full object-cover" />
    <div className="absolute inset-0 bg-white/10" />
    <div className="relative z-10">
      {/* nav */}
      {/* hero text + CTA */}
      <div className="bg-[#f5f2ee] rounded-3xl p-4 sm:p-6 max-w-[880px] mx-auto">
        {/* 3-col dashboard grid */}
      </div>
    </div>
  </div>
</div>
```

The dashboard's `max-w-[880px] mx-auto` sets it as a content-width tray *centered* under the headline, narrower than the headline's `max-w-4xl` (~896px) by a hair. The tray is a child of the `z-10` content layer; it doesn't escape the parent's `overflow-hidden`. Because the hero content (nav + headline + CTA + dashboard) is taller than the `calc(100vh - 24px)` card, the dashboard *literally extends past the bottom of the card* — and the card clips it.

This is structurally elegant for three reasons:
1. **No JS needed** — the bleed is just CSS overflow clipping. No `position: sticky`, no scroll listener, no viewport math.
2. **It's responsive automatically** — on a shorter viewport, more of the dashboard gets clipped. On a taller viewport, more is visible. The bleed is *adaptive*, never fixed.
3. **It signals "scroll for more" without an icon** — the visual incompleteness of the dashboard *is* the scroll prompt. You don't need a chevron; the clipped card row is the chevron.

Compare to Halo (#44)'s clipped marquee, which uses the same `overflow-hidden` outer container to clip a marquee track at the bottom. The pattern family is identical; the content is different. Halo clips a sliding text strip; Convix clips a static dashboard. Both make the hero feel "shorter than the design" — which paradoxically makes the page feel *longer and richer* on first view.

### The floating pill navbar

Same paradigm as Foundation (#30) — `bg-white rounded-full shadow-sm border border-neutral-200 max-w-[760px]`. The 760px max-width is meaningfully narrow: it doesn't stretch to the card edges, doesn't even reach `max-w-3xl` (768px). On a 1920px viewport, the navbar floats as a discrete pill with substantial gutters on either side. On mobile (`md:hidden`), the desktop links collapse to a hamburger that opens an `absolute top-full left-2 right-2 mt-2 bg-white rounded-2xl shadow-lg` dropdown.

The navbar's anatomy is asymmetric:
- **Left (`shrink-0`):** orange flower logo at `w-7 sm:w-8`, no wordmark
- **Center (`hidden md:flex gap-6`):** "Home" (with a 1.5px black dot affordance), "Features", "About", "Pages" (in orange `#ef4d23` with a ChevronDown — implying a submenu)
- **Right (`ml-auto`):** ShoppingCart icon (hidden on mobile — odd choice for PR-agency SaaS, suggests an e-commerce or template-marketplace adjacency), then the orange "Get early access" / "Early access" CTA with white/20 inset disc

The "Pages" link being colored orange (`#ef4d23`) while the others are neutral is a **trail breadcrumb** — it tells you which nav item the current page lives under without needing a separate breadcrumb bar. It's a quiet IA cue.

### The hero content stack (centered editorial)

`flex flex-col items-center px-4 pt-10 sm:pt-16 pb-8 sm:pb-12 text-center`. The composition:

| Element | Class | Notes |
|---|---|---|
| Badge | `inline-flex ... bg-white rounded-full px-4 py-1.5 shadow-sm` | 13px + orange dot + "Convix Software" |
| Headline | `mt-5 sm:mt-6 max-w-4xl`, inline-styled | clamp(36px, 8vw, 72px), 1.05 leading, weight 500, -0.02em tracking |
| Subtitle | `mt-4 sm:mt-6 text-neutral-700` | clamp(13px, 3.5vw, 16px) |
| CTA | `mt-6 sm:mt-8 inline-flex ... bg-[#0b0f1a]` | 14px, "Get Started" + white/15 disc |
| Dashboard tray | (no `mt-` — sits at bottom of content flow) | `max-w-[880px]` cream tray with 3-col grid |

The vertical rhythm `5/6 → 4/6 → 6/8` (badge to headline to subtitle to CTA) is the textbook *compress-then-open* sequence: badge and headline sit tight together (the badge introduces the brand name; the headline introduces the value prop), then a slightly looser gap to the subtitle (which extends the headline), then a wider gap to the CTA (which separates the *promise* zone from the *action* zone).

The `text-center` commitment is total — every element including the dashboard tray is centered. Center-alignment for a marketing hero only works when the hero stack is short and visually unified, which Convix's is.

### The dashboard tray's 3-column grid

`grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-4`. Standard responsive grid: 1 col mobile → 2 col tablet → 3 col desktop. The `gap-3 sm:gap-4` (12px → 16px) is tight — the cards feel "snug" inside the tray rather than spread out.

Each of the three cards is `bg-white rounded-2xl p-5`. The tray's outer radius is `rounded-3xl` (24px), the cards inside are `rounded-2xl` (16px). The 8px corner-radius differential signals that the tray is *one piece* and the cards are *separate pieces inside it* — corner-radius hierarchy as a structural cue.

---

## Typography

### Inter at 4 weights + Instrument Serif at 1

The font stack is restrained:
- **Inter** at 400 (body), 500 (display + emphasis), 600 (big numbers), 700 (not actively used in the brief but loaded for headroom)
- **Instrument Serif** at regular + italic, but only the **italic regular** is actually used in the visible design — for the single word "Agencies" in the headline

Both families are imported from Google Fonts via `/src/styles/fonts.css`. Inter is the canonical 2026 marketing default; Instrument Serif is the rising indie alternative to Editorial New, Reckless, and Tobias for italic emphasis moments.

This is a **4-weights-of-one-family + 1-italic-cut-of-another** system. The display headline is Inter 500 (medium), not 600 (semibold). At `clamp(36px, 8vw, 72px)`, Inter 500 with `-0.02em` tracking reads as confident-but-not-bold. The choice of 500 instead of 600 keeps the headline from competing with the orange logo and orange CTA — both of which are heavier visual elements than the text itself.

### The `clamp(36px, 8vw, 72px)` headline

Inline-styled because Tailwind doesn't have a `clamp` utility by default. Three numbers:
- **36px floor** — the headline's minimum size on the narrowest mobile (320–375px viewports)
- **8vw preferred** — at 1024px viewport, this evaluates to 81.92px (capped by the max); at 720px, it's 57.6px; at 600px, 48px; at 450px, 36px (matches the floor)
- **72px ceiling** — the headline tops out at 72px regardless of viewport width

So the headline scales smoothly from 36px → 72px between roughly 450px → 900px viewport width, then sits at 72px for everything wider. The `8vw` slope is **aggressive** — most marketing pages use 4–6vw. 8vw means the headline grows quickly with viewport, hitting the 72px ceiling at a relatively modest 900px screen.

Why 72px (not 96px, not 80px)? Because at the rendered viewport on which the design will be primarily judged (1280–1440px desktop), 8vw would otherwise produce 102–115px — overflowing the design's `max-w-4xl` (896px) constraint and breaking the two-line wrap. Capping at 72px keeps the headline at a comfortable two-line length: "Shaping *Agencies*" line one (with the italic span), "of tomorrow" line two. The line break is hard-coded with a `<br>` after "Agencies" — it doesn't rely on the container's max-width to wrap, so the break is guaranteed regardless of font metrics.

The `lineHeight: 1.05` is tight even for display — most display sets use 1.1 or 1.15. The 0.05 tightening makes the two lines feel like a *single unit* rather than two separate sentences. The `-0.02em` tracking is moderate (foundations say `-0.02em at 32px → -0.04em at 64px` — at 72px Convix sits closer to -0.04em territory but stays at -0.02em, leaning *looser* than the foundations recommendation for safety with Instrument Serif's italic glyphs).

### Italic Instrument Serif "Agencies" mid-headline

This is the design's **typographic punctuation**. One word in the middle of an otherwise-sans display headline switches to italic serif. The pattern:

```jsx
<h1>
  Shaping{" "}
  <span style={{
    fontFamily: "'Instrument Serif', serif",
    fontStyle: "italic",
    fontWeight: 400
  }}>Agencies</span>
  <br />
  of tomorrow
</h1>
```

The italic-serif-mid-sans-headline pattern shows up across the batch — Viktor Oddy (#27), Aurora Sign-up (#28), Stellar.ai-adjacent designs, and now Convix. It's the **2026 italic-emphasis-noun pattern**, replacing the older "*highlight the keyword in a brand color*" approach. The italic serif:
- **Conveys editorial sophistication** without changing color
- **Creates a typographic *anchor*** — the eye lands on the serif word first
- **Slows the reading pace** at exactly the noun the brand wants emphasized
- **Carries gendered/cultural connotations** of luxury, fashion, journalism, art — appropriate for a *PR-agency* product targeting the creative-services industry

Instrument Serif's regular italic is the workhorse cut here. At ~72px, the italic glyphs read clearly even with `-0.02em` tracking (italic faces typically need looser tracking; Convix takes the small risk of keeping the same tracking across both faces). The `fontWeight: 400` is explicit — Instrument Serif at weight 400 italic is the right pairing with Inter 500 sans-roman.

### Body and supporting type

- **Subtitle:** `clamp(13px, 3.5vw, 16px)` `text-neutral-700`. The clamp range is narrow (13–16px) because subtitles don't need dramatic scaling. Color is muted but readable — `text-neutral-700` is roughly `#404040`-ish in Tailwind's neutral ramp.
- **Badge:** 13px Inter, no weight specified (so 400). The orange dot is a 6×6 colored circle (the spec just says "orange dot").
- **CTA:** 14px Inter, weight implied 500. Black-on-near-black with white text.
- **Dashboard cards:** 13px for labels and "This Month" captions; 28px weight 600 for the big metric number ("6,896", "0"); 11px for the trend pill ("-3,382 (33%)"); 22px weight 600 for the gauge center value.

The type system across the dashboard uses **3 distinct sizes** (28px metric / 22px gauge / 13px label / 11px caption) plus the headline scale above. This is appropriately restrained for a hero zone — a real product dashboard would need more sizes; the hero teaser only needs 3-4.

---

## Color

### Bright orange #ef4d23 as the singular brand voice

The brand color is **bright, saturated, hot — `#ef4d23`**. In HSL: roughly H=10°, S=87%, L=54% — a warm red-orange that sits between pure red (`#ef0000`) and pure orange (`#ef7f00`), leaning red. In OKLCH: roughly `oklch(64% 0.20 35)` — a high-chroma warm hue with substantial lightness. It's brighter and more saturated than CTA-defaults like Vercel blue (`#0070f3`), Linear purple (`#5E6AD2`), or Stripe purple (`#635BFF`).

The color appears in **5+ touchpoints** across the design — held religiously across both branding and interaction:

1. **The 8-petal flower logo SVG** in the navbar
2. **The orange dot in the brand badge** below the navbar
3. **The "Pages" link in the navbar** (the only colored nav link)
4. **The "Get early access" / "Early access" CTA** in the navbar's right cluster
5. **The "Clicks" card title** in the dashboard
6. **The gauge fill in Card 1** at 92%
7. **The "Save" button in the form card**
8. **The "Video Starts" card title** in the dashboard

That's eight touchpoints, distributed across logo (1), badge accent (1), nav link (1), CTA (1), card titles (2), gauge fill (1), action button (1). The orange is doing the entire *brand identity work* — there is no secondary brand color, no accent gradient, no tint variation.

### The `#0b0f1a` primary CTA

The hero's primary CTA "Get Started" uses `bg-[#0b0f1a]` — not pure black, not Tailwind's `neutral-900`, but a specific near-black with a slight blue tilt. In RGB: (11, 15, 26). Blue channel dominant by 11 over red and 15 over green — giving the black a *very* slight cool-navy cast. At display sizes you can't see the tint; in the design's overall warm-orange context, the cool near-black reads as a **complementary anchor** — orange (warm, advancing) versus near-black-with-blue-tilt (cool, recessive). The two colors create the page's only chromatic tension.

The CTA's `pl-6 sm:pl-7 pr-2 py-2 sm:py-2.5` asymmetric padding is the **two-color disc pill pattern** from RIVR (#24), Halo (#44), and now Convix. The white-15 inset disc (`w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white/15`) holds a 4×4 ChevronRight. The disc's `bg-white/15` (not solid white, not transparent) is barely visible against the near-black — it reads as a *subtle inset* rather than a contrasting circle. This is the same physical-button gesture as VaultShield (#11): the disc isn't loud, it's *implied*.

### The dashboard's micro-color palette

Inside the dashboard cards, color is doing semantic work that the brand orange isn't:

- **Card 1 — Clicks:**
  - Title "Clicks": `text-[#ef4d23]` (orange)
  - "This Month" caption: neutral
  - "-3,382 (33%)" trend pill: `bg-red-50 text-red-600` — *red, not orange*. Red signals "down/negative"; orange signals "brand."
  - Gauge fill: orange `#ef4d23` (matches title)
- **Card 2 — Form:**
  - Labels: neutral
  - Dropdown buttons: bordered neutral
  - "Save" button: orange `#ef4d23` (primary action color)
  - "Cancel" underline: neutral (secondary action)
  - X icon: neutral, pushed to right
- **Card 3 — Video Starts:**
  - Title "Video Starts": orange (matches Card 1 title)
  - "today" caption: neutral
  - "+0" pill: neutral (not green, not red — *neutral* for zero-state)
  - Gauge fill: **gray `#9ca3af`** — the gauge is *intentionally inactive-colored* because the card is showing "0 starts today"

This is **semantic state coloring** layered onto the brand-orange identity. Orange = brand and primary actions. Red = negative trend. Neutral = zero-state or secondary affordances. Gray gauge = inactive metric. The dashboard uses **4 semantic color roles** without breaking the "one brand color" discipline at the page level.

### What's absent

- **No gradients anywhere** — the entire design is solid fills, no gradient buttons, no mesh hero, no shimmer.
- **No semantic green** — even the +0 pill in Card 3 is neutral, not green. Green would imply "growth"; the page deliberately avoids that.
- **No dark mode** — every surface is a high-light value. Dark mode is out of scope.
- **No backdrop-filter / blur** — the `bg-white/10` overlay over the video is the only translucency on the page. No glass cards, no frosted nav.

---

## Motion

The motion specification is **explicitly minimal**: "No custom animations; only the native looping muted background video." This makes Convix the **least-animated design in the batch** alongside Halo (#44). The total motion vocabulary is:

### 1. Looping background video

```jsx
<video
  autoPlay loop muted playsInline
  preload="auto"
  disableRemotePlayback
  webkit-playsinline="true"
  x5-playsinline="true"
  poster="https://images.unsplash.com/photo-1557683316-973673baf926?w=1600&q=60"
>
  <source src="https://d8j0ntlcm91z4.cloudfront.net/.../hf_20260424_064411_..." />
</video>
```

The attribute stack is **maximalist for cross-platform video autoplay**:
- `autoPlay` — initiates playback on load
- `loop` — restarts when reaching end
- `muted` — required for autoplay on iOS Safari and most modern browsers (autoplay-with-sound is blocked by user-policy)
- `playsInline` — keeps the video inside the page on iOS (default behavior would force fullscreen)
- `preload="auto"` — load the entire video before play (vs `metadata` or `none`)
- `disableRemotePlayback` — prevents AirPlay-style remote casting (the video is decoration, not content)
- `webkit-playsinline="true"` — legacy iOS Safari attribute, redundant with `playsInline` but ensures compat on older iOS
- `x5-playsinline="true"` — Tencent X5 browser kernel attribute (used by WeChat in-app browser on Android in China)

That last one is the giveaway: **the spec is designed to work in WeChat in-app browsers**. Most Western marketing sites don't include `x5-playsinline`. Either the design's team has Chinese-market customers, or the spec was copied from a template originally designed for global PR-agency reach (PR agencies do operate across China). It's a **production-grade video attribute set**, not a developer's first attempt.

The poster fallback is a generic Unsplash workplace photo (`photo-1557683316-973673baf926` — likely an office/meeting room shot). It paints immediately while the video loads, preventing the card from showing as `#d9d9d9` blank during the load fetch.

### 2. The `bg-white/10` overlay

Not motion exactly, but the overlay's purpose is to **smooth out the video's frame-to-frame chromatic variation** so the foreground content reads consistently regardless of which frame the loop is on. A `bg-white/10` (10% white) over a video desaturates and lightens the underlying frame just enough that black-text overlay reads cleanly without needing a darker overlay (which would obscure the video) or no overlay (which would risk illegible text on bright frames).

### 3. Hamburger menu toggle

`useState('open')` toggles the mobile-only dropdown panel. When `open === true`:

```jsx
<div className="absolute top-full left-2 right-2 mt-2 bg-white rounded-2xl shadow-lg
                border border-neutral-200 p-3 z-20">
  {/* vertical list of nav items */}
</div>
```

No animation specified — the panel just appears. A production version would benefit from a 200ms scale/opacity in via Motion or CSS, but the spec doesn't include it. It's the simplest possible dropdown: state flips, panel renders.

### Missing motion (deliberate?)

- **No entrance animations on hero text** — no fade-up cascade, no stagger.
- **No scroll-driven reveal** on the dashboard tray.
- **No hover states** on the dashboard cards.
- **No gauge animation** — the gauge renders at its final value (92% / 68%) instantly. A production version would likely animate `value` from 0 to target over 800–1200ms with `ease-out-cubic`.
- **No tab/toggle pill animation** — the "Impressions / Clicks" toggle inside Card 1 is interactive but no transition is specified.
- **No `prefers-reduced-motion`** guard for the video.

The complete absence of entrance motion is consistent with the design's **calm institutional voice**. A PR-agency SaaS targeting senior agency operators wants to read as *competent and quiet*, not *startup-bouncy*. The static delivery is appropriate. But a small (0.4s fade-up) hero stagger would not break the voice and would lift perceived production value.

---

## Components

### The 8-petal orange flower logo (custom geometric brand mark)

```jsx
<svg viewBox="0 0 32 32" className="w-7 h-7 sm:w-8 sm:h-8">
  {/* 8 petals at radius 10 around center (16,16) */}
  {Array.from({length: 8}).map((_, i) => {
    const angle = (i / 8) * 2 * Math.PI;
    const x = 16 + 10 * Math.cos(angle);
    const y = 16 + 10 * Math.sin(angle);
    return <circle cx={x} cy={y} r={3.5} fill="#ef4d23" />;
  })}
  {/* center circle */}
  <circle cx={16} cy={16} r={3.5} fill="#ef4d23" />
</svg>
```

The geometry:
- **32×32 viewBox** — small SVG, scales cleanly
- **9 circles total** — 8 around perimeter + 1 in center
- **Petals at radius 10** from center (16,16) — meaning petal centers sit at distance 10 from the canvas center
- **Each circle r=3.5** — petals overlap slightly (two adjacent petals are at distance ≈ 7.65 apart, both with r=3.5, so they touch and slightly overlap at r=3.5 each — the visible overlap creates a *blossom* shape rather than discrete dots)
- **Single fill color `#ef4d23`** — flat solid orange, no gradient, no stroke

The result reads as an **8-petal flower** — a calendula or marigold geometry. PR-agency context: flowers signal *blooming*, *growth*, *bouquet*, *spread* (as in "a flower spreads its petals" — apt metaphor for PR campaigns spreading reach). The 8 petals also evoke a **compass rose** (north/south/east/west + four intercardinals), suggesting *360° coverage* — also apt for a PR agency that "reaches every direction."

This is the **first geometric flower logo in the batch**. Previous logos have been letterforms, abstract marks, interlocking shapes, or stars. The flower geometry is **distinctive within the batch** and within SaaS logo conventions broadly — most SaaS logos avoid floral imagery (too "wellness brand"). Convix using a flower for a PR-agency SaaS is **counter-conventional positioning**: PR agencies are typically corporate; the flower says *creative, organic, blooming*. It's a positioning choice as much as a visual choice.

The petals being **slightly overlapping** at r=3.5 with center distance ≈ 7.65 (between adjacent petals) is the **fingerprint detail**. If the radius were 3.0 they'd be disconnected dots; if 4.0 they'd merge into a near-circle. 3.5 sits at the **optical sweet spot** where the petals read as distinct but unified — the *flower* gestalt is unmistakable.

### The reusable Gauge SVG component

The dashboard's signature visual is a **custom semicircular gauge**, drawn entirely in SVG, with this geometry:

```jsx
function Gauge({ value, color = "#ef4d23", showLabels = false, min = 0, max = 100 }) {
  const r = 80; // outer radius
  const cx = 100, cy = 100;
  const ticks = 40;
  const active = Math.round((value / 100) * ticks);

  return (
    <div>
      <svg viewBox="0 0 200 120" style={{ maxWidth: 260 }}>
        {Array.from({length: ticks}).map((_, i) => {
          const angle = Math.PI + (i / (ticks - 1)) * Math.PI; // π → 2π
          const x1 = cx + (r - 10) * Math.cos(angle);
          const y1 = cy + (r - 10) * Math.sin(angle);
          const x2 = cx + r * Math.cos(angle);
          const y2 = cy + r * Math.sin(angle);
          return (
            <line
              x1={x1} y1={y1} x2={x2} y2={y2}
              stroke={i < active ? color : "#d4d4d8"}
              strokeWidth={2.5}
              strokeLinecap="round"
            />
          );
        })}
        <text x={cx} y={105} textAnchor="middle" fontSize={22} fontWeight={600}>
          {value}%
        </text>
      </svg>
      {showLabels && (
        <div className="flex justify-between text-[11px] text-neutral-500">
          <span>{min}</span><span>{max}</span>
        </div>
      )}
    </div>
  );
}
```

Geometry detail by detail:

- **viewBox `0 0 200 120`** — 200×120 aspect ratio (5:3), giving a horizontal rectangle that contains the half-disc + the bottom margin for the center text.
- **maxWidth 260px** — gauge scales down to 260px on desktop; the SVG itself maintains aspect ratio.
- **Center at (100, 100)** — the gauge's geometric center sits 100 units from the left and 100 units from the top. With viewBox height 120, this places the center 20 units from the bottom of the SVG, giving room for the text "92%" to sit below the arc's lowest point.
- **40 tick marks spanning 180°** — 40 ticks is *high resolution for a gauge*. Most gauges use 20–30 ticks. 40 gives the gauge a *segmented* feel rather than a *continuous* feel — it reads as a counter or progress bar bent into an arc, not a speedometer.
- **Angle range π → 2π** — π radians (180°) is "left horizontal," 2π (360°) is "right horizontal," sweeping through 3π/2 (bottom, 270°). Wait — actually `Math.cos(π) = -1, Math.sin(π) = 0` → that's the **left side, center y**. `Math.cos(2π) = 1, Math.sin(2π) = 0` → **right side, center y**. The sweep π → 2π through 3π/2 means the arc passes through **the bottom** (3π/2 = 270° in standard math, sin = -1 but in SVG coordinates with y flipped, this places the ticks at the **top** of the gauge canvas). The arc is a **half-disc opening downward** — the gauge's "needle" would point up from the center. This is the **inverted speedometer orientation** — most automotive gauges open downward (arc above center); Convix's gauge opens *downward* (arc above center). Standard orientation for a *progress* gauge.
- **Each tick is a line from radius `r-10=70` to `r=80`** — each tick is **10 units long**, drawn radially. strokeWidth 2.5 makes each tick a substantial line; strokeLinecap "round" gives each tick a soft cap on both ends. The result reads as **rounded rectangular pegs**, not hairlines.
- **Inactive ticks `#d4d4d8`** — a light neutral grey (Tailwind's `neutral-300`/`zinc-300` family). Active ticks use the per-instance `color` prop.
- **Center text `${value}%`** at `y=105`, `fontSize=22`, `fontWeight=600` — positioned 5 units below the center (because text baseline puts the glyphs visually centered around the y coordinate). The 22px font size at 200-unit viewBox means the actual rendered text is ~22 × (260/200) = ~28.6px at desktop max width — readable and prominent.
- **Optional `showLabels`** end labels — `flex justify-between text-[11px] text-neutral-500`. Both labels appear *below* the SVG, aligned to the left and right edges of the SVG's max-width. This gives the gauge a *min-to-max* scale anchor when the value isn't a percentage but a real number.

Card 1's instance: `<Gauge value={92} color="#ef4d23" showLabels min="389K" max="425K" />` — 92% active orange, with end labels showing the absolute numbers behind the percentage.

Card 3's instance: `<Gauge value={68} color="#9ca3af" showLabels={false} />` — 68% active gray (because the metric is at 0, the gauge is showing a *target progress* in inactive coloring), no end labels.

The Gauge is **the most reusable single component in the design**. It packages:
1. **A canonical semicircular progress visualization**
2. **40-tick segmentation** (enough resolution to feel precise, not so much it reads as continuous)
3. **State-driven color** (orange for active brand metric, gray for inactive/zero state)
4. **Optional end labels** (toggleable for context vs no-context display)
5. **A center value readout** (the "%" suffix baked in — would need a small prop for non-percentage units)

It's **not a chart library** — there's no D3, no Recharts, no Nivo. It's hand-rolled SVG with one `Array.from({length: 40}).map(...)` loop. The total component is ~20 lines of code. That's the right complexity for a hero teaser — production dashboards need something heavier (animated, interactive, accessible), but for a marketing-page mock the hand-rolled gauge is **perfectly weighted**.

### The dashboard cards

Each card is `bg-white rounded-2xl p-5` with subtle internal structure. The three card types:

**Card 1 (metric + gauge):**
```
[ Clicks (orange title) ] [ This Month (caption) ]
[ 6,896 (28px, weight 600) ] [ -3,382 (33%) red pill ]
[ Compared to yesterday ]

[ Month Target achieved (centered) ]
[ Gauge at 92% with 389K/425K labels ]

[ Toggle pill: Impressions (active) / Clicks (inactive) ]
```

**Card 2 (form / settings):**
```
[ Show figures for [This month ▾] ]
[ Compare period by [Month-to-date (MTD) ▾] ]
[ Ste targets (This month) [# 10] ]
[ Ste targets (This year) [# 100] ]

[ Save (orange) ] [ Cancel (underlined) ] [ ... X (right) ]
```

**Card 3 (smaller metric + gauge):**
```
[ Video Starts (orange title) ] [ today (caption) ]
[ 0 (28px) ] [ +0 (neutral pill, TrendingUp) ]
[ Compared to yesterday ]

[ Gauge at 68% in gray, no labels ]

[ Toggle pill: Video Clicks (active) / Video Starts (inactive) ]
```

The toggle pills at the bottom of Cards 1 and 3 use the **standard segmented-control pattern**: `bg-neutral-100 rounded-full p-1 flex` outer container; active segment is `bg-white shadow-sm` (lifted white card); inactive segment is just text. This is the same pattern as iOS segmented controls and Radix Tabs in their pill variant.

**Realistic data details:**
- "Clicks 6,896" with "-3,382 (33%)" — 3,382/6,896 = 49% would be *halving*, but the spec says 33%. That means **the trend is computed against a different baseline** — likely "this month vs same period last month" where the previous period had a higher total. If previous was 10,278 and current is 6,896, the delta is 3,382 down, which is 33% of 10,278. The math holds if you interpret 33% as *of the prior period total*.
- "Month Target achieved" gauge at 92% with "389K / 425K" — 389/425 = 91.5%, rounds to 92%. The numbers tell a coherent story.
- "Video Starts 0 today" with gauge at 68% inactive gray — implies *the metric value is at 0 but the time-progress through the month is at 68%* (i.e., 68% through the month, you have 0 video starts — a "no data yet" or "underperforming month" signal).

This is **dashboard realism done with care** — the same level as Aurora (#28) and Foundation (#30). The fictional product's metrics are *internally consistent enough that a careful viewer can audit them and feel the design is from a real product*.

---

## Information architecture

The page is **one viewport, four hierarchical zones**:

1. **Navbar (top)** — Brand mark + 4 nav links + 2 right-cluster actions. Wayfinding only.
2. **Headline zone** — Badge + 2-line headline + subtitle + CTA. *The promise.*
3. **Dashboard tray (clipped at bottom)** — 3 cards showing product preview. *The proof.*
4. **Implicit "more below"** — The clipped bottom of the dashboard signals there's more to scroll into.

The visitor's eye journey:
- Lands on the logo (orange, top-left, smallest element but highest chroma)
- Scans the navbar (left-to-right)
- Drops into the centered headline (largest type)
- Reads "Shaping *Agencies* of tomorrow" — *Agencies* serif italic pulls attention
- Reads the subtitle
- Sees the dark CTA "Get Started"
- Continues *down past the CTA* into the dashboard tray
- Sees three realistic-looking product cards
- Notices the bottom of the cards is being clipped
- *Scrolls to see more* (or doesn't — but the clipping is the prompt)

The design **doesn't need a Hero CTA + a "Learn more" secondary CTA**. It has one CTA ("Get Started") and one structural prompt (the bleed). That's *cleaner* than the typical SaaS-hero double-CTA pattern.

---

## Copy & voice

- **H1: "Shaping Agencies of tomorrow"** — five words, with *Agencies* italic. "Shaping" is doing strong work: it's *active* (the product *shapes*, doesn't *enable*), *creative* (shapers are artists, not engineers), and *forward* (you shape something into a future form). "Agencies of tomorrow" is the **noun phrase positioning** — Convix isn't a tool for today's agencies, it's the platform that turns *today's agencies into tomorrow's agencies*.
- **Subtitle: "The All-In-One Software Powering the Future of PR Agencies"** — keyword-dense for SEO and direct-answer (it explicitly names the category "PR Agencies" and the positioning "All-In-One"). The phrase "Future of PR Agencies" maps to the headline's "Agencies of tomorrow" — same idea, different angle.
- **Badge: "Convix Software"** — the brand name as a calm sub-label, with the orange dot doing the visual ID work. Note "Software" not "Suite" or "Platform" — humble word choice.
- **CTA: "Get Started"** — generic, neutral. Could be "Start your trial," "Book a demo," or "Get early access" (which is the navbar CTA). The mismatch between hero "Get Started" and nav "Early access" suggests the product is **in pre-launch / waitlist mode** — early-access pill in the nav for collecting emails; "Get Started" hero CTA might lead to the same waitlist or to a more direct trial flow.
- **Nav: "Home / Features / About / Pages"** — generic SaaS nav with one tell: "Pages" (a noun, plural) suggests the product is a **page-builder or template marketplace** for PR agencies (e.g., landing pages for client campaigns). The orange highlight on "Pages" implies that's the most active or most-promoted section of the product.

Card 1 microcopy: "Clicks / This Month / 6,896 / -3,382 (33%) / Compared to yesterday / Month Target achieved / 389K / 425K / Impressions / Clicks." Card 3: "Video Starts / today / 0 / +0 / Compared to yesterday / Video Clicks / Video Starts." Card 2: "Show figures for / Compare period by / Ste targets (This month) / Ste targets (This year) / Save / Cancel."

The word **"Ste"** in "Ste targets" is the **only spelling oddity in the spec**. Either it's "Set targets" with a typo (likely), an abbreviation, or a non-English language artifact. In production this would be "Set targets (This month)" — almost certainly a typo in the brief, not an intentional brand word.

The voice across the dashboard is **mid-mature SaaS** — comfortable with technical labels ("Month-to-date (MTD)"), neutral on tone (no exclamation marks, no "Awesome!"), confident in metric framing ("Compared to yesterday" is precise and not hedged).

---

## Tech signals

- **React + Tailwind + lucide-react** — canonical stack. Same as ~80% of the batch.
- **No motion library** — explicit zero-animation policy. No Framer Motion, no GSAP.
- **Google Fonts via `/src/styles/fonts.css`** — Inter 400/500/600/700 + Instrument Serif Regular + Italic. CSS-import path, not Next.js `next/font`. Probably Vite or Astro.
- **CloudFront video URL** — same `d8j0ntlcm91z4.cloudfront.net` provider as Halo (#44), Stellar.ai (#46), Mindloop (#26), Nexora (#40). All from `user_38xzZboKViGWJOttwIXH07lWA1P` directory, dated `20260424`. The motionsites lineage is unmistakable.
- **`disableRemotePlayback`, `webkit-playsinline`, `x5-playsinline`** — production-grade cross-platform video attributes. Includes Chinese in-app browser support (Tencent X5).
- **Inline `style={{ fontFamily, fontStyle, fontWeight }}`** for the Instrument Serif italic span — the rest of the type uses Tailwind class utilities.
- **Inline `style={{ fontSize: 'clamp(36px, 8vw, 72px)', lineHeight: 1.05, letterSpacing: '-0.02em' }}`** for the headline — clamp() can't be expressed in Tailwind classes, so inline-style.
- **Tailwind arbitrary values heavily used** — `bg-[#ededed]`, `bg-[#d9d9d9]`, `bg-[#f5f2ee]`, `bg-[#ef4d23]`, `bg-[#0b0f1a]`, `max-w-[760px]`, `max-w-[880px]`, `h-[calc(100vh-24px)]`, `h-[calc(100vh-32px)]`, `bg-white/10`, `bg-white/15`. Mixed token-and-arbitrary pattern characteristic of Tailwind v3 usage.
- **No CSS variables / `@theme`** — no Tailwind v4 token system specified. Pure hex-and-arbitrary throughout.
- **No accessibility specifications** — no `aria-label` on the gauge, no `prefers-reduced-motion`, no `:focus-visible` states for the form inputs.
- **`useState('open')` only** — single state for the hamburger menu. No other state, no useEffect, no useRef.

---

## What's reusable

### 1. The clip-and-bleed dashboard

```jsx
<div className="relative overflow-hidden rounded-2xl bg-[#d9d9d9] h-[calc(100vh-24px)]">
  <video className="absolute inset-0 w-full h-full object-cover" />
  <div className="absolute inset-0 bg-white/10" />
  <div className="relative z-10 flex flex-col">
    {/* nav */}
    {/* hero text */}
    {/* dashboard tray that extends past the viewport bottom */}
  </div>
</div>
```

Use when you want the hero to feel "shorter than the page" — the dashboard's intentional clipping signals "scroll for more" without any explicit indicator. The trick is the **fixed `calc(100vh - X)` height + `overflow-hidden`** combo. Any content child taller than the parent gets clipped at the rounded edge.

Use for: SaaS hero with product preview; any layout that wants to imply more-below without arrows or copy.

### 2. The 8-petal flower SVG logo (geometric brand mark)

```jsx
<svg viewBox="0 0 32 32">
  {Array.from({length: 8}).map((_, i) => {
    const angle = (i / 8) * 2 * Math.PI;
    return <circle
      cx={16 + 10 * Math.cos(angle)}
      cy={16 + 10 * Math.sin(angle)}
      r={3.5}
      fill="#ef4d23"
    />;
  })}
  <circle cx={16} cy={16} r={3.5} fill="#ef4d23" />
</svg>
```

Use when a brand needs a distinctive geometric mark that's *neither* a generic letterform nor a generic crypto-coin circle. The 8-petal flower has natural radial symmetry, suggests *spread / compass / blossom*, and renders cleanly at any size from 16×16 to 256×256.

Use for: organic / creative-industry SaaS, PR agencies, agencies broadly, wellness-adjacent brands, brands wanting a non-corporate mark.

### 3. The reusable Gauge SVG component (40 ticks, semicircular, state-driven color)

```jsx
function Gauge({ value, color = "#ef4d23", showLabels, min, max }) {
  // ... 40 ticks spanning π → 2π, active count = round(value/100 × 40)
  // strokeWidth 2.5, strokeLinecap "round"
  // center text fontSize 22 weight 600
  // optional showLabels flex row below
}
```

Use when you need a custom progress / metric visualization that doesn't warrant a charting library. The 40-tick segmentation gives the gauge a *segmented digital-readout* feel; the per-instance color prop lets the same component serve as brand-orange-on (active) or gray (inactive/zero-state).

Use for: dashboard tiles, metric cards, KPI displays in marketing previews, anywhere a progress percentage needs to feel *constructed*, not *bar-charted*.

### 4. The 3-tier light surface system (cool → cool → warm)

`#ededed` (page) → `#d9d9d9` (hero card) → `#f5f2ee` (dashboard tray). Three values all in the high-light range, with the third stepping *warmer* in hue rather than just darker in value.

Use when you want hierarchy among multiple light surfaces without resorting to darker shades. The temperature step creates *material differentiation* (paper vs metal vs aluminum) without breaking the bright/airy mood.

Use for: light-mode SaaS designs that need 3+ surface layers; anywhere "white-on-white" is the brief but you want chromatic interest.

### 5. The italic Instrument Serif mid-headline emphasis

```jsx
<h1>
  Shaping{" "}
  <span style={{ fontFamily: "'Instrument Serif', serif", fontStyle: "italic", fontWeight: 400 }}>
    Agencies
  </span>
  <br />
  of tomorrow
</h1>
```

Use when the headline has one *noun* that should carry editorial weight beyond bold or color. The italic serif slows reading at the noun, creates a typographic anchor, and signals editorial sophistication without changing color or weight.

Use for: marketing headlines aimed at *creative-services* audiences (agencies, design, fashion, media), any brand that wants editorial-press credibility, designs where color-emphasis would compete with the brand accent.

### 6. The `clamp(36px, 8vw, 72px)` aggressive-slope headline

8vw is steeper than the conventional 4–6vw for marketing headlines. The aggressive scaling hits the cap (72px) at a relatively modest viewport (~900px), keeping desktop headlines from over-scaling on wide screens.

Use when the design has a `max-w` constraint on the headline (`max-w-4xl` here) and you don't want the type to overflow on 1920px+ displays.

### 7. The two-color disc pill CTA (`pl-6 pr-2`, white/15 inset)

```jsx
<button className="bg-[#0b0f1a] text-white rounded-full pl-6 pr-2 py-2.5">
  Get Started
  <div className="w-6 h-6 rounded-full bg-white/15 flex items-center justify-center">
    <ChevronRight className="w-4 h-4" />
  </div>
</button>
```

Use when pill CTAs need more visual identity than a flat pill — the inset disc creates a "physical button" feel where the disc reads as the *target* and the pill is the *chrome*.

### 8. The bright-orange + cool-near-black complementary palette

`#ef4d23` (warm hot orange) + `#0b0f1a` (cool near-black with blue tilt) creates a **complementary chromatic tension** without using a full second brand color. The orange advances, the near-black recedes; together they feel *charged*.

Use when the brand wants energy without overheating — orange-only would feel hot; orange + black grounds it.

### 9. Production-grade cross-platform video autoplay attributes

`autoPlay loop muted playsInline preload="auto" disableRemotePlayback webkit-playsinline="true" x5-playsinline="true"`

Use whenever a video must autoplay reliably across iOS Safari, Android Chrome, in-app browsers (WeChat X5 kernel), and desktop browsers. The `x5-playsinline` inclusion is the Chinese-market signal — production-grade for global reach.

### 10. The fintech-realism dashboard preview

Card metrics that **internally math out** (3,382 down from 10,278 is 33%; 389K/425K is 92%; 0/100 with 68% time-elapsed). Pair with **semantic state coloring** (orange = brand, red = negative trend, gray = inactive/zero) and **realistic toggle pills** (Impressions/Clicks segmented control).

Use when the hero needs a product preview that survives careful scrutiny — investors, designers, and competitors will look at the numbers.

---

## What's NOT working

1. **The "Ste targets" typo** — almost certainly meant to be "Set targets." A 4-character fix that would otherwise leave a noticeable copy bug in a hero preview.

2. **No motion at all** — even a single 0.4s fade-up cascade on (badge → headline → subtitle → CTA → dashboard) would lift the perceived production value without breaking the calm voice. The current spec produces "static screenshot with one video."

3. **No gauge animation on mount** — the Gauge renders at 92% / 68% instantly. The component is *begging* for a 1000ms `active count = 0 → target` animation with `ease-out-cubic`. Without it, the gauge looks like a still frame.

4. **The 92% gauge with end labels 389K/425K is the loudest single element** — the orange ticks at high density + the centered "92%" + the brand-color match creates a visual hot-spot that competes with the headline. On a 1080p viewport, the gauge might draw more eye than the H1 — which inverts the intended hierarchy.

5. **No mobile-specific layout for the dashboard tray** — at `grid-cols-1` on mobile, the three cards stack vertically inside the cream tray, but the tray is still child of the `overflow-hidden` outer card. On a 375px viewport with stacked cards, only the first card (Clicks) will be visible above the fold; cards 2 and 3 will be entirely clipped. The "scroll prompt" effect breaks at mobile because there's nothing partially clipped — it's just a single card with no bleed.

6. **The toggle pills inside Cards 1 and 3 are not connected to data** — they say "Impressions / Clicks" and "Video Clicks / Video Starts" but only one configuration is shown. Are they interactive in the live design? The spec doesn't say. If they're not interactive, they're noise; if they are, the spec needs state handling.

7. **The form card's "X" icon at right (`ml-auto`)** is ambiguous — is it a close-modal-style dismiss? A clear-form action? The semantic meaning isn't specified. In a real product this would either be "close this card" (which doesn't make sense in a static preview) or "clear/reset" (which conflicts with "Cancel").

8. **No focus-visible states** — keyboard users will see default browser focus rings on the orange CTAs and the dark CTA, which clashes with the design system.

9. **The Instrument Serif italic "Agencies" — only one word in italic serif** in the entire design. The brief commits to loading Instrument Serif Regular + Italic but only uses Italic, for one word. If the design later needs a serif moment elsewhere (a section header, a pull quote), the font is loaded. If not, you're loading 30KB+ for one word — questionable cost-per-byte unless the brand uses italic serif elsewhere on the broader site.

10. **The dashboard's "Month Target achieved" label at 92%** — semantically off. "Achieved" implies *complete* (100%), but the gauge shows 92%. Should be "Month Target progress" or "Toward target" or "92% of monthly target." The current label promises completion that the gauge contradicts.

11. **The page has no footer in the brief** — the design stops at the dashboard tray. A real PR-agency SaaS landing needs sections below: pricing, testimonials, integrations (the agency tooling ecosystem), team/about, legal. The hero-only scope is fine for a brief but flags the *bleed* as performing a job (scroll prompt) for content that doesn't exist yet.

12. **The "Pages" navbar link colored orange is mildly confusing** — without context, a visitor doesn't know why one nav link is the brand color. Is it "you are here"? Is it a primary section? Is it new? The orange demands explanation that the design doesn't provide.

13. **The flower logo is symmetrical at 8 petals — but rotated 22.5° from "0° at top"** — the loop starts at `i=0, angle=0`, which puts the first petal at the **right edge** of the canvas (3 o'clock position). The flower is symmetric so it doesn't matter mathematically, but it does mean the visible "first petal" alignment depends on browser rendering. A more conventional starting point would be `angle = (i / 8) * 2π - π/2`, placing the first petal at the top (12 o'clock). Whether this matters depends on how strict the brand is about logo orientation.

---

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **Clip-and-bleed dashboard preview** | SaaS hero with product mock | When you want "scroll for more" without an arrow indicator |
| **8-petal geometric flower logo** | Creative-services / agencies / wellness brands | When generic letterforms feel corporate |
| **Reusable 40-tick semicircular Gauge** | Dashboard tiles, KPI cards, progress metrics | When chart libraries are overkill but bars/numbers feel flat |
| **3-tier light surface system (cool → cool → warm)** | Light-mode designs with 3+ surface layers | When you want layer hierarchy without dark mode |
| **Italic Instrument Serif mid-headline noun** | Marketing headlines aimed at creative audiences | When you want editorial emphasis without color or bold |
| **`clamp(36px, 8vw, 72px)` aggressive headline** | Marketing heroes with `max-w-4xl` headlines | When 8vw at desktop would otherwise overflow |
| **Two-color disc pill CTA (asymmetric padding)** | Primary CTAs anywhere | When flat pills feel insufficient for the moment |
| **Bright orange `#ef4d23` + cool near-black `#0b0f1a`** | Brands needing complementary tension | When a single accent would feel underweighted |
| **Production cross-platform video attributes** | Any autoplaying hero video | When the site needs global reach including in-app browsers |
| **Fintech-realism dashboard data** | Hero product previews | When investors / designers / critics will scrutinize numbers |
| **Floating pill navbar with brand-color "current section" link** | Marketing sites with section-based IA | When you want IA cue without breadcrumbs |
| **Hard-coded `<br>` after the italicized word** | Two-line headlines with brand-specific line breaks | When dynamic wrapping might land the emphasis word wrong |
| **Corner-radius hierarchy: `rounded-3xl` tray > `rounded-2xl` cards** | Nested card systems | When inner elements need to feel "inside" without value contrast |
| **Tight `gap-3 sm:gap-4` dashboard grid** | Internal product preview grids | When cards should feel "snug" inside a tray, not spread out |
| **`bg-white/10` overlay on hero video** | Any text-over-video hero | When the video has variable brightness across frames |

---

## Open questions

1. **Is the gauge animated on mount?** The spec says "no custom animations," but a gauge that doesn't tick up from 0 reads as a static graphic, not a live metric. Is the static delivery deliberate (visual stillness) or an oversight (animation forgotten)?

2. **What happens below the clipped dashboard?** The bleed *promises* more content. Real production would need pricing, testimonials, integrations, agency-tooling sections, footer. Are those in scope, or is Convix a hero-only spec?

3. **Are the dashboard toggle pills interactive?** "Impressions / Clicks" and "Video Clicks / Video Starts" both show one configuration. Are they live segmented controls in the production build? If so, what data swaps?

4. **What's the actual content of the looping video?** CloudFront URL points to `hf_20260424_064411_...mp4`. The video is the dominant visual of the entire hero — abstract motion? Office b-roll? Brand atmospheric? Without knowing, the `bg-white/10` overlay's effectiveness is unknowable.

5. **Why is the navbar's "Pages" link orange?** Is it the current section, a flagship feature, or just brand-color sprinkling? The lack of explanation for the orange highlight makes it feel arbitrary.

6. **Is "Ste targets" a typo for "Set targets"?** Almost certainly yes. A production design pass would catch and correct this.

7. **How does the navbar's ShoppingCart icon fit a PR-agency SaaS?** PR agencies aren't typically e-commerce. Is this a placeholder icon, an e-commerce integration (selling templates / assets), or a leftover from a copied template?

8. **What's the dark mode story?** Every surface is light. Convix has no dark variant in scope. For a 2026 SaaS, that's a notable gap — even brands that ship light-default usually have dark in roadmap.

9. **Are the "Get early access" navbar CTA and "Get Started" hero CTA pointing to different flows?** Or is it the same waitlist with two labels?

10. **What's the desktop max-viewport behavior?** The dashboard tray's `max-w-[880px]` caps at 880px. On a 2560px display, the tray sits centered with large empty space on either side. Does the design address this, or accept the centered-narrow look on ultrawide displays?

11. **What's the Gauge component's accessibility story?** No `role="meter"`, no `aria-valuenow`, no text alternative. Screen-reader users can't understand the gauge from the SVG alone.

12. **Does the 8-petal flower logo have an animated variant?** Hover spin? Loading rotation? Brand sites often have a kinetic logo for moments of attention. The static-only spec doesn't address whether the brand has an animated treatment elsewhere.

---

## Cross-references to other batch designs

- **Card-as-hero + video bg + `bg-white/10` overlay paradigm** — RIVR (#24), Foundation (#30), Halo (#44), Convix (#48). Four designs now using the same outer pattern with different content treatments.
- **3-tier surface hierarchy** — Foundation (#30) uses 2 surfaces + 1 dark accent; Convix uses 3 light surfaces with temperature shift. Adjacent but distinct approaches.
- **Floating pill navbar** — Foundation (#30) and Convix (#48). Both `max-w-[760px]`-ish, both with shadow + border + rounded-full.
- **Italic Instrument Serif emphasis** — Viktor Oddy (#27), Aurora Sign-up (#28), Nexora-adjacent (#40), Convix (#48). The italic-serif-mid-sans pattern is a batch signature.
- **Near-black CTA with white-inset disc** — VaultShield (#11), RIVR (#24), Halo (#44), Convix (#48). The disc-pill CTA is a batch canonical move.
- **CloudFront `d8j0ntlcm91z4.cloudfront.net` videos from `user_38xzZboKViGWJOttwIXH07lWA1P`** — Halo (#44), Stellar.ai (#46), Mindloop (#26), Nexora (#40), Convix (#48). Confirmed motionsites template lineage.
- **Fintech-realism dashboard data** — Aurora (#28), Foundation (#30), Convix (#48). Three designs with carefully-mathed metric previews.
- **PR-agency category** — **Convix is the first PR/marketing-agency SaaS in the batch**. Prior SaaS designs have covered fintech, DeFi, AI-tools, design-tools, project management, but no marketing/PR-agency-specific product.

---
*Analyzer: design-analyzer (max-depth)*
