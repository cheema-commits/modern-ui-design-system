# Design #51 — AI Website Builder (Build Faster — Dark HLS Hero)

**Source:** User paste, batch 1, item 51 of 55 (originally numbered #53)
**Captured:** 2026-05-29
**Category:** AI-product hero / website-builder marketing — dark cinematic HLS-video hero with two-tier titling
**Spec ref:** `knowledge/designs/_staging/51-ai-website-builder.md`
**One-line essence:** A pure-black AI-website-builder hero where a small italic Instrument Serif eyebrow ("Design at the speed of thought") sits above a massive 136px Instrument Sans "Build Faster" headline gradient-clipped from white to lavender `#b4c0ff`, layered over a Mux HLS background stream darkened by `bg-black/60 + backdrop-blur-[2px]` with two `mix-blend-screen` blue/indigo gradient blobs glowing at corners, and the primary CTA is a white pill with a `40x40` `#3054ff` blue arrow disc embedded at its right edge.

---

## First impression

The page opens **pure black** — `#000000`, the most committed near-black possible — and the eye immediately fills with a **paused photographic moment**. A Mux HLS stream loops behind everything at 60% opacity, dimmed further by a `bg-black/60` overlay plus a `backdrop-blur-[2px]` haze. The combined effect: the video is *present but submerged*, like a film still suspended in deep water. After the batch's parade of Mindloop (#26) and CodeNest (#29) HLS-Mux dark heroes, this design's overlay is **the most aggressively suppressed** — bg-black/60 + backdrop-blur is two layers of dampening, where most batch designs commit to opacity alone. The video is *atmosphere*, not *content*.

What lands next is the **two-tier titling**. A small italic line in **Instrument Serif** reads *"Design at the speed of thought"* — sentence-case, no caps, slightly elegant. Below it, an enormous **136px Instrument Sans** display reads **"Build Faster"** with `leading-[0.9]` and `tracking-tighter`, gradient-clipped vertically from `white` through `white` to `#b4c0ff` (a soft lavender). The pre-headline is the **poetic register**; the headline is the **functional command**. Two voices, one moment. This is the **pre-headline + headline pattern** — eyebrow-as-prose, headline-as-imperative — and Build Faster lands it with maximum scale separation: the eyebrow at `~48px`, the headline at `136px`, a `2.83x` size ratio that makes the eyebrow read as *whispered context* and the headline as *announcement*.

Below the title block, a `max-w-xl` subhead in Instrument Sans (`text-[20px]`, `opacity-70`, `leading-[1.65]`) explains the product in one sentence: *"Create fully functional, SEO-optimized websites in seconds with our advanced AI engine."* Below that, two CTAs in a `flex-col sm:flex-row` row — the primary a white pill with `pl-6 pr-2 py-2` asymmetric padding and a **40x40 `#3054ff` blue circle** at its right edge containing a white `ArrowRight` icon; the secondary a text link with a translating arrow ("See Examples → ").

The atmosphere is held by **two blurred gradient blobs at opposite corners**: a 600x600 `bg-blue-900/20` at `top-[-20%] left-[20%]`, a 500x500 `bg-indigo-900/20` at `bottom-[-10%] right-[20%]`, both with `blur-[120px]` and `mix-blend-screen`. Neither commits to a full background gradient; both bleed soft colored light into the black canvas, with `mix-blend-screen` ensuring the colors *add* to the underlying video rather than *replacing* it. The vibe is **AI-native premium product launch** — Linear/Vercel territory, but warmer than either, with the Instrument foundry's editorial poise borrowed for a tech context.

---

## Layout & composition

### The pure-black canvas with submerged HLS video

```jsx
<section className="relative w-full min-h-screen bg-black text-white overflow-hidden">
  <video ref={videoRef} muted loop playsInline
         className="absolute inset-0 w-full h-full object-cover opacity-60"
         poster="https://images.unsplash.com/photo-1647356191320-d7a1f80ca777" />
  <div className="absolute inset-0 bg-black/60 backdrop-blur-[2px]" />
  {/* gradient blobs */}
  {/* content container */}
</section>
```

The structural stack is **four layers deep**:
1. `bg-black` — the base, `#000000`, pure
2. **Video** — Mux HLS stream at `opacity: 60%`, `object-cover`
3. **Dimming overlay** — `bg-black/60 backdrop-blur-[2px]` (60% black + 2px backdrop blur)
4. **Gradient blobs + content** — sitting at `z-10`

The `bg-black/60 + backdrop-blur-[2px]` overlay is **the design's distinctive video treatment**. Most batch HLS heroes (Asme v1 #06, Mindloop #26, CodeNest #29, Generic HLS hero #35) commit to **opacity reduction alone** — they drop the video to 40-60% opacity and let the black bg show through. Build Faster **dampens twice**: first the video itself is at 60% opacity, then a *second* 60%-black overlay sits on top of it, AND that overlay carries a `backdrop-blur-[2px]` filter that subtly softens whatever sharp detail makes it through. The cumulative effect is that the video is **~24% of its original visual energy** (0.60 × 0.40 visible-through-overlay), AND any remaining edges are softened by 2px of blur.

This **belt-and-suspenders dimming** is appropriate when the video might have sharp graphic content that would otherwise compete with the headline. The 2px backdrop blur is the **distinguishing detail** — most overlays use opacity alone, but `backdrop-blur` is the post-2023 modern toolset for *defocusing the layer beneath*. 2px is **minimal blur** — just enough to soften without erasing.

The `overflow-hidden` on the section is **non-negotiable** — the gradient blobs use negative positioning (`top-[-20%]`, `bottom-[-10%]`) that would otherwise spill outside the section.

### The two corner gradient blobs

```jsx
<div className="absolute top-[-20%] left-[20%] w-[600px] h-[600px] 
                bg-blue-900/20 blur-[120px] mix-blend-screen rounded-full" />
<div className="absolute bottom-[-10%] right-[20%] w-[500px] h-[500px] 
                bg-indigo-900/20 blur-[120px] mix-blend-screen rounded-full" />
```

The two blobs are **the atmospheric color signature**. Their parameters:

| Property | Top-left blob | Bottom-right blob |
|---|---|---|
| Position | top-[-20%] left-[20%] | bottom-[-10%] right-[20%] |
| Size | 600x600px | 500x500px |
| Color | bg-blue-900/20 (`oklch(28% 0.15 264 / 0.2)`) | bg-indigo-900/20 (`oklch(28% 0.16 277 / 0.2)`) |
| Blur | 120px | 120px |
| Blend | mix-blend-screen | mix-blend-screen |

The **20% alpha** is the first restraint — these blobs are *barely there*, not dominant gradient washes. The **120px blur** is the second restraint — at that radius, the 600px source diameter becomes an ~840px-effective halo, so soft that the edges are imperceptible. The blobs are **defined by their center, undefined at their edges**.

The **mix-blend-screen** is the critical compositing choice. Screen blending **adds** light values together — black underneath stays black, but anything else gets *brighter and shifted toward the blob's hue*. This means the blue and indigo blobs don't *paint over* the video; they *additively color* whatever's already there. The video's already-dim greys take on subtle blue/indigo tints; pure-black areas stay pure-black. The effect is **atmospheric depth without committing to a gradient background**.

The blobs are also **asymmetric**: 600x600 top-left, 500x500 bottom-right. The smaller bottom-right blob is *quieter* than the larger top-left — establishing a slight diagonal weight bias from top-left to bottom-right that mirrors the eye's natural reading direction on Western pages. The 20% size differential is **subtle composition** — the eye doesn't consciously register it, but the page reads as *intentionally weighted*, not *symmetrically balanced*.

The hue choice — `blue-900` (cool blue, ~264°) + `indigo-900` (slightly warmer blue, ~277°) — keeps both blobs in the **cool-blue family**, adjacent on the color wheel. This is **not a complementary contrast** (which would be blue + orange) and not an analogous wash (which would be both the same hue). It's an **adjacent-hue pair** — close enough to read as harmonious, distinct enough to register as *two separate light sources*.

### The centered content container

```jsx
<div className="relative z-10 max-w-5xl mx-auto mt-20 px-6 
                flex flex-col items-center text-center space-y-12">
  {/* pre-headline, headline, subhead, CTAs */}
</div>
```

The container is **textbook-centered SaaS hero structure**: `max-w-5xl` (1024px), `mx-auto`, `items-center`, `text-center`, `space-y-12` (48px vertical rhythm). The `mt-20` (80px top margin) gives the navbar room to breathe and pulls the content slightly below the vertical center of the viewport — a *visual* center, not a *mathematical* center, because dark heroes feel best with content slightly below the optical center.

The `space-y-12` (48px gap between children) is **the design's vertical rhythm unit**. With 4 child blocks (eyebrow, headline, subhead, CTAs), the total vertical content height is roughly: 48 (eyebrow) + 48 (gap) + 245 (headline, two lines at 136px × 0.9 leading) + 48 (gap) + 80 (subhead, two lines at 20px × 1.65) + 48 (gap) + 52 (CTAs) = **~570px** of content stack. On a 1080p viewport with `min-h-screen` and `mt-20`, the content sits comfortably between the navbar and the bottom of the fold.

The `text-center` commitment is **the centered-hero canonical** — appropriate for a *product launch announcement* where the headline IS the message. (Compare to left-aligned heroes that read as *editorial article-start*; the centered hero reads as *manifesto*.) Build Faster's centered hero aligns with Linear's marketing pages, Cursor's hero, Vercel's product launch announcements.

### The transparent fixed navbar

```jsx
<nav className="fixed top-0 left-0 right-0 z-50 px-6 py-4 
                flex items-center justify-between bg-transparent">
  <SunburstIcon className="w-6 h-6 text-white" />
  <div className="hidden md:flex gap-8 text-sm font-medium text-white/80">
    <button className="flex items-center gap-1">
      Products <ChevronDown size={16} />
    </button>
    <a>Customer Stories</a>
    <a>Resources</a>
    <a>Pricing</a>
  </div>
  <div className="flex items-center gap-4">
    <a className="hidden sm:block text-sm text-white/80">Book A Demo</a>
    <button className="bg-white text-black rounded-full px-5 py-2.5 
                       text-sm font-semibold">Get Started</button>
  </div>
</nav>
```

The navbar is **fully transparent** (no `bg-black/X`, no `backdrop-blur` on the nav itself) — it sits **directly on the video + overlay + blobs**, contributing zero opacity of its own. This is the **most aggressive transparency** in the batch's nav patterns. Most fixed dark navs use either a `bg-black/40` for legibility, a `backdrop-blur` for separation, or scroll-driven opacity (transparent at top, solid on scroll). Build Faster uses **none of these** — the nav lives on the same canvas as the hero text, distinguished only by position.

The trade-off: the nav reads cleanly at the top of a dark hero, but **fails on lighter sections below**. If the page scrolls to a white section, the white nav items become invisible. Production needs `scroll-driven opacity` or **section-aware nav theming** to handle the transition.

The nav's three sections (logo / center links / right CTA pair) follow **standard SaaS topbar anatomy**. The "Products" link with `ChevronDown` signals a **mega-menu or dropdown** on click — the only nav item with an affordance beyond text. The right side pairs **"Book A Demo"** (low-commitment, text-link, `hidden sm:block`) with **"Get Started"** (high-commitment, white-bg pill button). The classic *secondary text link + primary pill* pattern.

The **Sunburst icon** as logo is the design's first surprise — a sunburst (radial rays from a center) is uncommon as a brand mark. Most software-product logos default to abstract geometric shapes (squares, hexagons, custom monograms). A sunburst evokes **emergence, illumination, fast-growth** — fitting metaphors for an AI website builder that promises *thoughts becoming sites in seconds*. The choice is **emblematic, not generic**.

---

## Typography

### Instrument Sans + Instrument Serif — both from one foundry

```css
@import url('https://fonts.googleapis.com/css2?family=Instrument+Sans:ital,wght@0,400..700;1,400..700&family=Instrument+Serif:ital@0;1&display=swap');
```

Build Faster pairs **Instrument Sans** (display + body) with **Instrument Serif** (eyebrow only). Both come from **Instrument**, a design studio / type foundry known for tightly-crafted commercial faces. The pairing is **single-foundry discipline** — both fonts are drawn by the same hand, sharing a consistent character proportion, x-height, and design philosophy. This is the typographic equivalent of buying a sofa and a chair from the same furniture designer's collection: the pieces *feel related* in ways that mixing Inter + Reckless or Geist + Editorial New cannot replicate.

This is also **the first Instrument Sans appearance in the batch**. Prior batch designs have used Instrument *Serif* (Prisma #03, MicroVisuals #14) as an italic display accent paired with a different sans body. Build Faster **flips the pair** — Instrument Sans is the *primary*, Instrument Serif is the *italic accent*. The flip changes the design's voice: Instrument Sans as primary reads as **AI-product confident**; Instrument Serif as accent reads as **poetic eyebrow**.

Instrument Sans is a **neo-grotesque-leaning humanist sans**. Its capital letters have **subtle aperture openness** (the `e`, `c`, `s` apertures are slightly more open than a strict grotesque), its terminals are **mostly horizontal** (not angled humanist), and its variable-weight range supports `400..700`. At 136px display, the character proportions read as **techy-but-warm** — closer to Inter Display's neo-grotesque cool than Söhne's humanist warmth, but with more personality than Geist's geometric precision.

Instrument Serif is a **transitional serif with italic emphasis**. Its italic style is **calligraphic, almost cursive** — the lowercase `g`, `f`, and `y` have flowing descenders, the lowercase `e` has a swooping aperture, the overall character is **lyrical, not mechanical**. It's the right serif for **eyebrow-as-poetry** — its italic immediately reads as *editorial italic*, not *technical italic*.

### The pre-headline + headline two-tier pattern

```jsx
<motion.p 
  className="text-3xl sm:text-5xl lg:text-[48px] leading-[1.1] italic"
  style={{ fontFamily: 'Instrument Serif' }}
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.6 }}>
  Design at the speed of thought
</motion.p>

<motion.h1 
  className="text-6xl sm:text-8xl lg:text-[136px] leading-[0.9] tracking-tighter 
             font-semibold bg-gradient-to-b from-white via-white to-[#b4c0ff] 
             bg-clip-text text-transparent"
  style={{ fontFamily: 'Instrument Sans' }}
  initial={{ opacity: 0, scale: 0.9 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ delay: 0.2, duration: 0.6 }}>
  Build Faster
</motion.h1>
```

The **two-tier titling** is the design's distinctive opening rhythm. Most heroes lead with either:
- **Single dominant headline** (Linear: "Plan and build"; Cursor: "The AI Code Editor")
- **Eyebrow + headline + subhead** stack where eyebrow is a label/badge ("NEW", "INTRODUCING", "v2.0 →")

Build Faster's eyebrow is **neither label nor badge** — it's a *full poetic sentence in italic serif*. "Design at the speed of thought" is **8 words of literary aspiration** that frames the functional headline. The reader's eye journey:
1. Reads "Design at the speed of thought" → enters in *poetic-aspiration register*
2. Drops to "Build Faster" → meets the *functional command*
3. The two together compose: *"We're going to help you design at the speed of thought; here's what we call it: Build Faster."*

This is **the editorial pre-headline pattern**, borrowed from print journalism. A New Yorker article frequently opens with an italic Latin pull-quote, then drops into a Roman headline. A Vogue feature opens with a poetic standfirst, then commits to a brand-name title. Build Faster lifts this convention into a SaaS hero — *eyebrow as standfirst, headline as title*.

The **size differential** is dramatic. At `lg` breakpoint:
- Eyebrow: `48px` (Instrument Serif italic)
- Headline: `136px` (Instrument Sans semibold)

Ratio: `136 / 48 = 2.83x`. The headline is nearly three times the eyebrow's size — large enough that the eyebrow reads as *whispered context*, the headline reads as *amplified announcement*. (Compare to a more modest 1.5x ratio that would feel *equally-weighted*, or a 4x+ ratio that would feel *shouting headline ignoring whispered subtitle*.)

### The 136px gradient-clipped headline

```css
font-family: 'Instrument Sans';
font-size: 136px;       /* lg breakpoint */
font-weight: 600;       /* semibold */
line-height: 0.9;       /* leading-[0.9] */
letter-spacing: -0.05em; /* tracking-tighter, approx */
background: linear-gradient(to bottom, white 0%, white 60%, #b4c0ff 100%);
background-clip: text;
color: transparent;
```

The **136px** is one of the largest headlines in the entire batch. For comparison:
- Behind the Lens (#50): 64px (magazine masthead)
- Foundation (#30): clamp(42px, 56px) (Outfit)
- Mindloop (#26): ~100px (HLS hero)
- Linear marketing: ~120px on their "Linear Method" page

Build Faster at 136px sits **above Linear** in absolute scale. The decision matrix for *should the headline be 136px*:
- ✅ The headline is **2 words, 11 characters** — short enough that even at 136px, it fits on one line on `lg` (~1024px) viewports
- ✅ The headline is **the entire visual centerpiece** — no competing product screenshot, no hero illustration
- ✅ The design's brand voice is **AI-native confident** — large display matches the voice
- ⚠️ The headline at 136px **leaves less room for the eyebrow + subhead** in the vertical fold

The `leading-[0.9]` is **aggressive negative leading** — line height is *less than* the font's natural body height. Lines will visually overlap if the headline wraps. For a 2-word headline that fits on one line at desktop, this is **fine**; for the mobile breakpoint where the headline might wrap to "Build" / "Faster" on separate lines, the 0.9 leading produces **tight, dramatic line-stacking** — the kind of compressed typographic moment you see on print posters and editorial covers.

The `tracking-tighter` (Tailwind: `-0.05em`) at 136px translates to approximately `-7px` of letter-spacing compression. The foundations recommend `-0.06em` at 128px — Build Faster's `-0.05em` at 136px is **slightly conservative** for the size, but still aggressive. The character forms in Instrument Sans at 136px with -0.05em tracking will **visibly tighten** — the "B" in "Build" will sit close to the "u", the "F" in "Faster" will sit close to the "a". The compression reads as **deliberate display weight**, not *accidentally jammed*.

The **vertical gradient clip** is the headline's most distinctive feature:

```css
background: linear-gradient(to bottom, white, white, #b4c0ff);
background-clip: text;
color: transparent;
```

The gradient runs **white at the top, white at the middle, lavender (`#b4c0ff`) at the bottom**. The triple-stop (white / white / lavender) is important — it means the gradient is **white for the top 60-70%** of the headline's height, then transitions to lavender only in the bottom third. This **biases the gradient downward** — most of the headline reads as pure white, only the lower portion takes on the lavender tint. The effect is **subtle*, like the bottom edge of each letter is *catching light from below* (or, alternatively, *the type is falling into a soft purple shadow*).

`#b4c0ff` is a **light lavender-periwinkle** — `oklch(80% 0.06 270)`-ish, low chroma, high lightness, blue-violet hue. It's **chromatically related to the indigo-900 corner blob** (`oklch(28% 0.16 277)`), but **dramatically lighter and less saturated**. The relationship is *the headline picks up a tint of the same hue family as the blob*, suggesting that the headline is *being illuminated by the same blue/indigo light source* that creates the corner blob atmosphere. This is **chromatic continuity** — color choices that feel related across components.

`bg-clip-text + color: transparent` is the **canonical CSS gradient-text trick** since the property landed broadly in 2019+. Browser support is universal (with `-webkit-` prefix for older WebKit). The technique allows any CSS background — gradients, images, patterns, animated backgrounds — to be clipped to the text's shape.

### The 20px Instrument Sans subhead at 70% opacity

```jsx
<motion.p
  className="text-lg sm:text-[20px] leading-[1.65] text-white opacity-70 max-w-xl"
  style={{ fontFamily: 'Instrument Sans' }}
  initial={{ opacity: 0 }}
  animate={{ opacity: 0.7 }}
  transition={{ delay: 0.4, duration: 0.6 }}>
  Create fully functional, SEO-optimized websites in seconds with our advanced AI engine.
</motion.p>
```

The subhead is **20px Instrument Sans regular** at **70% opacity** on white text. The 70% opacity on white-over-dark **drops the effective text color** to ~`rgba(255,255,255,0.7)` ≈ perceived color around `oklch(78% 0 0)` — a soft white with grey-ish undertone. The foundations recommend body type at 15–18px; Build Faster's 20px is **above the body range, at the upper edge of subheadline scale**. Appropriate for a *centered hero subhead* that needs to read clearly at a glance.

`leading-[1.65]` is **on the generous side** — the foundations specify 1.5 as default for body, 1.6 for long-form. The 1.65 leading gives the subhead **breathing room** — the reader's eye drops easily from one line to the next without re-scanning. At 20px × 1.65 = 33px line height, the two-line subhead spans 66px vertically.

`max-w-xl` (576px) caps the line length — at 20px font with average character width ~10-12px, that's roughly **48-58 characters per line**. The subhead at 96 characters ("Create fully functional, SEO-optimized websites in seconds with our advanced AI engine.") will wrap to approximately 2 lines. This **2-line cap** is the canonical SaaS hero subhead length — long enough to elaborate the headline, short enough to read without skim-bouncing.

### The complete type hierarchy

| Element | Family | Size (lg) | Weight | Tracking | Color/Opacity | Notes |
|---|---|---|---|---|---|---|
| Eyebrow | Instrument Serif italic | 48px | 400 | normal | white | Poetic standfirst |
| Headline | Instrument Sans | 136px | 600 | tracking-tighter (~-0.05em) | gradient white→lavender | Functional command |
| Subhead | Instrument Sans | 20px | 400 | normal | white, opacity 70% | Product description |
| Primary CTA | Instrument Sans | 18px | 500 | normal | #0a0400 (near-black) | "Start Building Free" |
| Secondary CTA | Instrument Sans | ~14px | 400 | normal | white/70 → white | "See Examples" |
| Nav links | Instrument Sans | 14px | 500 | normal | white/80 → white | Menu items |
| Nav primary CTA | Instrument Sans | 14px | 600 | normal | black on white | "Get Started" |

That's **5 distinct sizes** across 2 families and 3 weights — restrained for a hero. The hierarchy is **dramatically dominant headline + supporting context** — the 136px headline takes ~70% of the visual weight, everything else functions as supporting matter.

---

## Color

### The committed-black + minimal-blue accent palette

```
Background:        #000000 (pure black)
Primary text:      white
Secondary text:    white/80, white/70
Headline gradient: white → white → #b4c0ff (lavender)
Primary CTA bg:    white
Primary CTA text:  #0a0400 (near-black, not pure)
Primary CTA accent: #3054ff (saturated cobalt blue)
Primary CTA hover: #2040e0 (darker cobalt)
Blob colors:       blue-900/20 (#1e3a8a/20), indigo-900/20 (#312e81/20)
```

The color system has **three distinct color zones**:

1. **The achromatic base** — `#000000` background, `#ffffff` text, white-with-opacity for hierarchy. No grey in between; opacity simulates grey.
2. **The lavender atmospheric tint** — `#b4c0ff` on the headline lower edge, blue/indigo blobs in corners. All cool-blue hues, all desaturated to *atmospheric* levels.
3. **The saturated CTA accent** — `#3054ff` on the primary CTA arrow disc. *The only fully-saturated color in the design.*

The discipline is **monochrome-plus-one-accent** applied to a dark theme. The accent (`#3054ff`) is **not the brand color** in the diffuse atmospheric sense — it's specifically the **action color**. Other blues in the design (the lavender headline gradient, the blue-900 blob) are *atmospheric*; only the CTA arrow disc is *saturated*. This is **strict semantic color separation**: blue means *click here to do the primary action*, all other blues are *mood*.

The `#0a0400` for the primary CTA text is **almost-black with a near-imperceptible warm tint**. The decimal `R=10 G=4 B=0` indicates the designer chose **not pure black** for the text-on-white contrast. The reasoning: pure black on white can read as *harsh, computer-default* on high-DPI displays; near-black with slight warmth reads as *premium, intentional*. The 4-unit reduction in lightness is **negligible mathematically**, but the choice **signals intent** at the file-spec level.

### The `#b4c0ff` lavender — chromatic continuity with the blobs

```
#b4c0ff = oklch(80% 0.06 270)  approx — light, low-chroma, blue-violet hue
blue-900/20 = oklch(28% 0.15 264) — dark, mid-chroma, blue hue
indigo-900/20 = oklch(28% 0.16 277) — dark, mid-chroma, indigo hue
#3054ff = oklch(50% 0.27 269) — mid lightness, high chroma, blue
```

All four blues sit within a **~13° hue arc (264°-277°)** on the OKLCH color wheel. They differ wildly in **lightness** (28% / 50% / 80%) and **chroma** (0.06 / 0.15 / 0.16 / 0.27), but their **hue is consistent**. This means **every blue in the design feels like the same blue**, despite varying lightness and saturation. The result is **chromatic coherence** — the design doesn't look like "blue + indigo + lavender + cobalt" (four hues), it looks like "one blue family at four different lightness/saturation levels."

This is **OKLCH-aware palette construction** even though the spec is written in hex/Tailwind tokens. The designer has implicitly thought in *hue family* terms, not *hex color* terms. The foundations call out OKLCH as the 2026 modern default; Build Faster's palette is **palette-as-hue-family**, which is exactly the OKLCH thinking pattern.

### The `#3054ff` arrow disc — the design's one saturated moment

`#3054ff` ≈ `oklch(50% 0.27 269)`. At chroma 0.27, this is **near-maximum saturation** for the OKLCH gamut. The blue is **vivid, almost neon-electric**. On the 40x40 disc inside the white pill, it functions as **the page's single chromatic punch** — every other surface is achromatic black/white/grey, every other blue is desaturated to *atmospheric*, and then *this one 40x40 disc* delivers the saturated brand moment.

The semantic message: **the brand color exists, but it's contained**. It only emerges where action is invited. This is **Vercel's discipline applied with even more restraint** — Vercel uses `#0070f3` blue on links, buttons, accents, focus rings, hover states, gradients, even in product UI; Build Faster confines the saturated blue to **a single CTA disc**. Maximum restraint.

The `hover:bg-[#2040e0]` is the **canonical hover-darken** — the same hue at lower lightness (`oklch(43% 0.25 268)` approximately). The transition is **darker, slightly less saturated, slightly cooler** — the standard *button pressed* visual treatment.

### What's absent

- **No mid-grey** — every grey is `white/X` (opacity-based). The design uses no `gray-3`, `slate-7`, or named neutral tokens. This is **opacity-as-greyscale**, which works on the pure-black background but would fail on lighter sections.
- **No semantic state colors** — no success-green, no error-red, no warn-amber. Appropriate for a hero, but the design system would need to be extended for product UI.
- **No gradient on backgrounds** — only on the headline. The corner blobs are *solid color at low alpha*, not gradients. The video is *footage*, not a gradient. The black is *pure*.
- **No tertiary accent** — there's no purple, no pink, no green anywhere. The discipline is **one hue family**.
- **No "light mode" support** — the design commits to dark-mode-only. Inverting to light mode would require redesigning the gradient, the blobs, the video opacity, the CTA color — basically a full redesign. The dark mode is *the* design, not *one of two themes*.

---

## Motion

### The 4-step staggered entrance choreography

```jsx
// Eyebrow
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 0.6 }}

// Headline
initial={{ opacity: 0, scale: 0.9 }}
animate={{ opacity: 1, scale: 1 }}
transition={{ delay: 0.2, duration: 0.6 }}

// Subhead
initial={{ opacity: 0 }}
animate={{ opacity: 0.7 }}
transition={{ delay: 0.4, duration: 0.6 }}

// CTAs
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ delay: 0.6, duration: 0.5 }}
```

The entrance is **a 4-step stagger at 0.0 / 0.2 / 0.4 / 0.6 second offsets**, each step taking 0.5-0.6 seconds. Total choreography duration: **~1.1 seconds** from page load to all elements settled.

The **per-element motion type varies**:
- **Eyebrow**: fade + Y translate (subtle upward rise from 20px below) — `entrance from below`
- **Headline**: fade + scale (grows from 0.9 to 1.0) — `entrance through scaling`
- **Subhead**: fade only (opacity 0 → 0.7) — `entrance through fade`
- **CTAs**: fade + Y translate (rise from 20px below) — `entrance from below`

The **mix of entrance types** is **deliberate variation**. If all 4 elements used `fade + Y translate`, the entrance would feel **monotonous**. By varying the headline's motion (scale instead of translate), the headline reads as **the centerpiece** — its motion is *different*, marking it as the focal element. The subhead's *fade-only* (no transform) marks it as **less important** — it slides in passively, not actively.

The **0.2s offset between steps** is the foundations' canonical stagger rhythm — fast enough that the page reads as *one coordinated entrance*, slow enough that each element has a perceptible solo moment. Compare to a 0.1s offset (would feel rushed) or a 0.4s offset (would feel sequential, each element waiting for the previous to finish).

The **0.5-0.6s per-element duration** sits at the **upper end of UI motion** (foundations recommend 150-400ms for UI). Build Faster opts for the **slower end** because:
- The hero is **cinematic, not utility** — slower motions read as *considered* rather than *snappy*
- The headline scaling from 0.9 → 1.0 needs **enough duration** for the eye to perceive the scale change, not just register the final state
- The total stagger (1.1s) is **within attention budget** — the eye is willing to wait *just over a second* for a hero to settle

### The hover scale on the primary CTA

```css
.primary-cta {
  transition: all 0.2s;
}
.primary-cta:hover {
  transform: scale(1.05);
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
}
.primary-cta .arrow-disc {
  background: #3054ff;
  transition: background-color 0.2s;
}
.primary-cta:hover .arrow-disc {
  background: #2040e0;
}
```

The hover composite is **three simultaneous effects**:
1. **Pill scale 1.0 → 1.05** (5% scale-up — slightly above the foundations' canonical 1.02)
2. **Glow shadow** `shadow-[0_0_20px_rgba(255,255,255,0.3)]` — a 20px-blur white glow at 30% alpha
3. **Arrow disc darken** `#3054ff → #2040e0`

The **5% scale-up** is *slightly more aggressive* than the foundations' default 2-3%. It reads as **more confident hover**, suitable for the primary CTA. (Compare to a secondary text-link hover, which uses no scale at all, only color shift.)

The **glow shadow** is the design's most distinctive hover treatment. A white pill on a black background, hovered, *grows a soft white halo*. The `rgba(255, 255, 255, 0.3)` at 20px blur radius produces a **soft glow that extends ~40-50px** beyond the pill edge on all sides. The visual metaphor: *the pill is energized when you approach it; it lights up from within*.

This is **a backlit-glow effect**, the dark-mode equivalent of a **shadow-elevation lift** in light mode. In light mode, elevation is signaled by *shadows growing downward*; in dark mode, elevation is signaled by *light glowing outward*. The foundations' color section calls this out — "In dark mode, elevation = lighter tint (shadows don't work on dark bg)." Build Faster lands the dark-mode hover-elevation perfectly.

The **arrow disc darken** is a **secondary hover signal** — the blue disc inside the pill responds to the pill's hover by *shifting darker*. This is **nested hover state propagation** — the whole pill is the hover target, but the disc participates in the response. The reader sees: *pill grows, glow appears, blue disc darkens* — all in 200ms.

### The secondary CTA's arrow translate

```jsx
<a className="text-white/70 hover:text-white backdrop-blur-sm hover:bg-white/5 
              px-4 py-2 rounded-lg group transition-colors">
  See Examples
  <ArrowRight className="ml-2 inline w-4 h-4 group-hover:translate-x-1 transition-transform" />
</a>
```

The secondary CTA's hover is **simpler, less cinematic**:
1. **Text color shift** `white/70 → white`
2. **Background tint** `hover:bg-white/5` (5% white background)
3. **Arrow icon translates right** `group-hover:translate-x-1` (4px rightward shift)

The **arrow translate-x** is the **canonical microinteraction** for "this link goes somewhere" — the arrow *leans toward the destination*. Used everywhere from Apple to Linear to Vercel. The 4px translation is **subtle but perceptible** — the arrow moves about half a character-width.

The contrast between primary and secondary CTAs' hover responses is the design's **interaction hierarchy**:
- **Primary**: cinematic (scale + glow + disc-darken)
- **Secondary**: utilitarian (color + bg-tint + arrow-translate)

The reader **feels the hierarchy** through interaction physics — the primary CTA is *the dramatic moment*; the secondary CTA is *the supporting alternative*.

### What's absent

- **No `prefers-reduced-motion` guard** — the entrance choreography and hover effects play regardless. Production must wrap in `@media (prefers-reduced-motion: reduce) { .motion-element { transition: none } }`.
- **No scroll-driven motion** — the hero is one moment; nothing animates as the user scrolls down. Below the hero, the design hasn't specified how the rest of the page composes.
- **No exit animations** — if the user navigates away (or this is part of a route transition), the elements would *pop out* rather than reverse-animate. Acceptable for hero loads, suboptimal for SPA route transitions.
- **No video pause control** — the video loops indefinitely; no user control to pause/resume. For a hero atmosphere video this is fine; for a video with semantic content it would be a problem.

---

## Components

### The white pill with embedded blue arrow disc (primary CTA)

```jsx
<button className="group bg-white text-[#0a0400] pl-6 pr-2 py-2 rounded-full 
                   flex items-center gap-3 font-medium text-lg
                   hover:shadow-[0_0_20px_rgba(255,255,255,0.3)] hover:scale-105
                   transition-all duration-200">
  <span style={{ fontFamily: 'Instrument Sans' }}>Start Building Free</span>
  <span className="w-10 h-10 bg-[#3054ff] hover:bg-[#2040e0] 
                   rounded-full flex items-center justify-center transition-colors">
    <ArrowRight size={20} className="text-white" />
  </span>
</button>
```

The CTA is the **design's most reusable signature component**. Anatomy:

| Property | Value | Why |
|---|---|---|
| Outer container | white bg, rounded-full | Reads as primary action, contrasts with black bg |
| Padding | pl-6 pr-2 py-2 | Asymmetric — left pads text, right hugs the disc |
| Layout | flex items-center gap-3 | Text + disc as horizontal pair with 12px gap |
| Text | "Start Building Free", `font-medium text-lg`, `#0a0400` | Confident but not bold; near-black for warmth |
| Disc | 40x40 (`w-10 h-10`), `bg-[#3054ff]`, `rounded-full` | Saturated blue circle, perfect circle |
| Disc icon | `ArrowRight` 20px white | 50% icon-to-disc ratio; clean white on saturated blue |
| Disc hover | `hover:bg-[#2040e0]` | Darker blue on hover |
| Pill hover | `hover:scale-105 hover:shadow-[0_0_20px_rgba(255,255,255,0.3)]` | Subtle scale + white glow |

The **asymmetric padding** (`pl-6 pr-2`) is the geometric trick. The text needs *generous left padding* to feel comfortable inside the pill; the disc on the right needs *minimal right padding* so it hugs the pill's edge as a *contained element*. The `pr-2` (8px right padding) on a `w-10 h-10` (40px) disc means there's **8px of pill-bg visible to the right of the disc** — just enough breathing room that the disc reads as *contained, not bleeding off*, but tight enough that the disc reads as *part of the pill's anatomy*.

The **40x40 disc** at `rounded-full` (50%) is a perfect circle inside a pill — `pill (rounded-full) + circle (rounded-full) = nested pills`. The visual harmony comes from **shape repetition** — both elements use the same rounding strategy, so the eye reads them as a coherent family.

The **CTA-as-stage** pattern is **the design's most copy-worthy reusable**. The pill is the *stage*, the disc is the *spotlight* on the right side of the stage. The text occupies the left of the stage; the action affordance (the arrow in the disc) occupies the right. The reader's eye flows: *read text → scan to disc → click the arrow*. Even though the entire pill is the click target, the disc *visually concentrates* the click affordance.

This pattern works as a reusable component because it scales:
- Pill text changes → "Start Building Free", "Get Started", "Try Free", "Sign Up"
- Disc color changes → blue, green, purple, orange (use the brand accent)
- Disc icon changes → ArrowRight, Plus, Play, Sparkles, Send

The **scale-105 + glow** hover is the design's premium hover signature. Most batch CTAs use either scale OR color shift OR shadow — Build Faster uses **scale + glow + nested-color-shift**, making the primary CTA's hover feel **maximally responsive**.

### The text-link secondary CTA with backdrop-blur

```jsx
<a className="group inline-flex items-center text-white/70 hover:text-white
              backdrop-blur-sm hover:bg-white/5 
              px-4 py-2 rounded-lg
              text-sm transition-all">
  See Examples
  <ArrowRight size={16} className="ml-2 group-hover:translate-x-1 transition-transform" />
</a>
```

The secondary CTA is **a text link wrapped in a subtle rounded container**. The `backdrop-blur-sm` (4px blur) creates a **slight defocus of whatever's behind the link** — over the video + dark overlay, this reads as **a barely-perceptible softening** around the link's bounding box. Not a visible shape, just a subtle *region of attention*.

The `hover:bg-white/5` adds a **5% white background tint on hover** — barely visible as a color, but enough to *register as a hover-affordance-region*. Combined with the `backdrop-blur-sm`, the hover creates a **soft frosted card** around the link text.

The `text-white/70 → text-white` color shift is the **canonical inactive-to-active text state**. The arrow `translate-x-1` (4px right) on `group-hover` is the **canonical "going somewhere" affordance**.

This secondary CTA pattern is **less visually loud than the primary**, appropriate for the *alternative path* role. The visual hierarchy is preserved through visual weight: white-pill primary >> text-link secondary.

### The transparent fixed navbar with Sunburst logo

The navbar component composes:

- **Sunburst icon** (24x24 SVG, white) — first sunburst-as-logo in the batch. The sunburst evokes *radiating energy*, *emergence*, *AI-as-light-source*.
- **Center nav links** (Products with ChevronDown, Customer Stories, Resources, Pricing) — 4-link standard SaaS nav. The ChevronDown on "Products" signals a megamenu/dropdown.
- **Right CTA pair** — "Book A Demo" text link (low commitment) + "Get Started" white-pill button (high commitment). Standard SaaS nav-right pattern.

The navbar's most notable feature is **total transparency** — no bg color, no backdrop blur, no scroll-driven theming. This is *aggressive* — the nav has to compete visually with the hero content for legibility. The decision works because the hero content is centered (`text-center max-w-5xl`), leaving the top of the viewport (where the nav sits) relatively unoccupied. If the hero content were left-aligned or top-aligned, the nav would conflict.

---

## Information architecture

The hero is **one moment, three calls to attention**:

1. **Eyebrow + Headline + Subhead** — the *what* and *why*. The eyebrow ("Design at the speed of thought") sets aspiration; the headline ("Build Faster") names the product positioning; the subhead ("Create fully functional, SEO-optimized websites in seconds with our advanced AI engine") spells out the *what*.

2. **Primary CTA "Start Building Free"** — the *how to begin*. The word "Free" is critical — it removes the friction of *do I have to pay first?* The CTA invites the reader to *try*, not to *commit*.

3. **Secondary CTA "See Examples"** — the *show me proof first*. The alternative path for visitors who want *evidence before action*. "See Examples" implies *we have built sites with this; here's what they look like* — social proof + product demonstration in one click.

The IA is **single-CTA-with-escape-hatch**, the canonical SaaS hero IA. The primary path is *start using the product*; the secondary path is *see what it can do first*.

The navbar gives **four secondary IA paths**: Products (dropdown to specific product offerings), Customer Stories (case studies), Resources (docs, blog, learning), Pricing (commercial details). All four are *exit ramps* from the hero — for visitors who aren't ready to engage with the primary or secondary CTAs.

The hero **doesn't include a logo strip**, **no testimonial**, **no "as featured in" badges**. These would compete with the headline for attention. The fold is **strictly the message + two CTAs + atmospheric video** — maximum focus, zero distraction.

---

## Copy & voice

- **Eyebrow: "Design at the speed of thought"** — six words, sentence-case, italic serif. The voice is **literary, aspirational, almost philosophical**. The phrase invokes the gap between idea and execution (*you have a thought; can you build at its speed?*) and offers a resolution (*yes, with us*). "Design at the speed of thought" is the kind of phrase that would appear as the *standfirst* on a New Yorker tech profile.

- **Headline: "Build Faster"** — two words, sentence-case-ish (both capitalized, suggesting *title case for emphasis*). The voice is **imperative, urgent, unambiguous**. "Build" is a verb — *the user does the building*. "Faster" is a comparative — *faster than what you do now*. The headline doesn't say *we build*; it says *you build (faster, with us)*. Agency is preserved with the reader.

- **Subhead: "Create fully functional, SEO-optimized websites in seconds with our advanced AI engine."** — one sentence, declarative. Three claims compressed: *fully functional* (not just landing pages — actual functional sites), *SEO-optimized* (search-visible from day one), *in seconds* (the speed promise made concrete). The phrase "advanced AI engine" is **marketing-default** — every AI product describes their AI as *advanced*. (Compare to Linear's "for the next 10 years of software," Cursor's "the AI Code Editor" — both sharper than "advanced AI engine.")

- **Primary CTA: "Start Building Free"** — three words, no punctuation. "Start" is action-initiating. "Building" is the verb the user wants to do. "Free" removes purchase friction. This is the **canonical SaaS primary CTA copy** for a freemium product.

- **Secondary CTA: "See Examples"** — two words. "See" is passive (less commitment than "Read" or "Explore"). "Examples" promises *concrete proof*. Together: *we'll show you what's been built*. Less commitment than "Watch Demo" (which implies time investment) or "View Case Studies" (which implies long reading).

- **Nav links: "Products" / "Customer Stories" / "Resources" / "Pricing"** — standard SaaS nav vocabulary. "Customer Stories" is slightly warmer than "Case Studies" (more narrative, less corporate). "Resources" is generic (could mean docs, blog, templates, learning). "Pricing" is direct (some sites use "Plans" or "Subscribe").

The overall voice is **AI-product confident with literary eyebrows**. The eyebrow + subhead carry the *poetic-aspirational* voice; the headline + CTAs carry the *imperative-functional* voice. The mix is **a New York Times tech section article meeting a Y Combinator launch page** — both registers are present, both are well-executed.

---

## Tech signals

- **React + TypeScript + Vite + Tailwind** — implied by the spec's Tailwind class usage and React-specific syntax (`useRef`, `useEffect`). No SSR framework specified; client-side rendering.

- **HLS.js video streaming** — `hls.js` v1.6.15+ for cross-browser HLS support. The Mux URL (`stream.mux.com/...m3u8`) is the **third batch design to use Mux** (Asme v1 #06, CodeNest #29, Mindloop #26's CTA). The HLS.js pattern is canonical: check `Hls.isSupported()` first (Chrome/Firefox/Edge), fallback to native `canPlayType('application/vnd.apple.mpegurl')` for Safari. The cleanup `hls.destroy()` on unmount is **important** — without it, the HLS instance leaks memory on route changes.

- **Mux stream URL** — `https://stream.mux.com/T6oQJQ02cQ6N01TR6iHwZkKFkbepS34dkkIc9iukgy400g.m3u8`. This is **outside the motionsites CloudFront paradigm** that dominates the batch (`d8j0ntlcm91z4.cloudfront.net/...`). Mux is **a different lineage** — a premium video infrastructure provider used by tech-product brands (Buffer, Patreon, Robinhood). The choice of Mux over CloudFront suggests this design originates from a **different template family** than the bulk of the batch.

- **Motion (formerly Framer Motion)** — v12.23.24+ for the entrance choreography. Standard React-first motion library. Each element wraps in `<motion.p>` / `<motion.h1>` with `initial`, `animate`, `transition` props. The library is well-known for React projects but is **the heaviest motion option** — for a hero with 4 simple stagger animations, **CSS keyframes or Motion One would be lighter**.

- **lucide-react icons** — v0.487.0+ for `ChevronDown`, `ArrowRight`. The icon library de-facto-standard for modern React apps. Tree-shakeable, customizable stroke weights.

- **Instrument Sans + Instrument Serif from Google Fonts** — single `@import` URL fetches both faces. The Instrument foundry's open-source releases (typically only Instrument Serif was previously on Google Fonts; Instrument Sans is a newer addition). Self-hosting would be production-preferred but Google Fonts is acceptable for prototyping.

- **Unsplash poster image fallback** — the `<video poster>` attribute uses an Unsplash URL while the HLS stream loads. This prevents the **first-paint blank video** problem. The chosen Unsplash image (`photo-1647356191320-d7a1f80ca777`) should be **visually consistent with the video content** — a still that could plausibly be a frame from the video.

- **No SSR / SSG** — client-side React. For a marketing hero, this is **suboptimal for SEO and first-paint** — search engines render the page without the entrance animations playing, but the page should still serve content-first HTML. Production should migrate to Next.js / Astro / Remix for SSR.

- **No `prefers-reduced-motion` guard** — entrance animations and hover effects will play regardless of the user's OS setting. Production must add the media query.

- **No mobile-data video handling** — the HLS stream will autoplay on cellular connections, potentially burning user data. Mux supports adaptive bitrate (the `.m3u8` manifest contains multiple resolution tiers) which mitigates this somewhat, but on slow connections the video will still load. Production might add a connection-aware fallback (e.g., Save-Data header detection).

- **No video accessibility** — no `<track>` for captions, no fallback for users who can't or won't watch video. The video is *decorative*, so semantic value is low — but the `aria-hidden="true"` should be set explicitly to mark it as decorative for screen readers.

---

## What's reusable

### 1. The pre-headline + headline two-tier pattern

```jsx
<motion.p className="text-5xl italic" style={{ fontFamily: 'serif-display' }}>
  {eyebrowProse}
</motion.p>
<motion.h1 className="text-[136px] leading-[0.9] tracking-tighter font-semibold
                       bg-gradient-to-b from-white via-white to-[brand-tint]
                       bg-clip-text text-transparent">
  {headlineCommand}
</motion.h1>
```

Use when a hero needs **both poetic-aspirational voice AND functional-imperative voice** without compromising either. The italic-serif eyebrow carries the prose; the massive sans headline carries the command. Editorial pre-headline pattern lifted into SaaS hero context.

Use for: AI products, premium SaaS, brand-launch heroes, product manifestos.

### 2. The vertical gradient-clipped headline (white → brand tint)

```css
background: linear-gradient(to bottom, white 0%, white 60%, var(--brand-tint) 100%);
background-clip: text;
color: transparent;
```

Use when the headline needs **subtle chromatic personality** without committing to a full color treatment. The triple-stop with `white via white to tint` biases the gradient to the bottom third — most of the headline reads as pure white, only the lower edge picks up the brand tint. Chromatic personality without sacrificing legibility.

Use for: dark heroes where the headline should feel premium and color-coordinated with the rest of the design's atmospheric palette.

### 3. The white CTA pill with embedded brand-color arrow disc

```jsx
<button className="bg-white text-near-black pl-6 pr-2 py-2 rounded-full 
                   flex items-center gap-3 font-medium text-lg
                   hover:shadow-[0_0_20px_rgba(255,255,255,0.3)] hover:scale-105">
  <span>{ctaText}</span>
  <span className="w-10 h-10 bg-[brand-accent] rounded-full 
                   flex items-center justify-center">
    <ArrowRight size={20} className="text-white" />
  </span>
</button>
```

Use when a primary CTA needs to be **the design's chromatic moment** without coloring the entire button. The white pill is the *neutral stage*; the brand-color disc on the right is the *spotlight*. CTA-as-stage with embedded action affordance.

Use for: dark heroes where one brand color punctuates the primary action; product-launch CTAs; freemium "Start Free" buttons.

### 4. The `mix-blend-screen` gradient blob atmospheric color

```css
.atmospheric-blob {
  position: absolute;
  width: 600px; height: 600px;
  background: var(--brand-blue-900);
  opacity: 0.2;
  border-radius: 50%;
  filter: blur(120px);
  mix-blend-mode: screen;
}
```

Use when a dark canvas needs **subtle atmospheric color** without committing to a full background gradient. The `mix-blend-screen` ensures the color *adds* to whatever's underneath (video, image, gradient) without replacing it. The `blur-[120px]` makes the blob *defined by center, undefined at edges*.

Use for: dark heroes with video/image backgrounds that need a soft color wash; AI-product atmospheres; premium product launches.

### 5. The `bg-black/60 + backdrop-blur-[2px]` double-dimming video overlay

```jsx
<video opacity-60 />
<div className="absolute inset-0 bg-black/60 backdrop-blur-[2px]" />
```

Use when a background video has too much detail or contrast to sit comfortably under hero text. The double-dimming (video opacity + black overlay) plus the 2px backdrop blur creates a *defocused, suppressed* video that reads as *atmosphere* not *content*.

Use for: hero videos that need to be deeply backgrounded; dark cinematic heroes where the video is mood, not message.

### 6. The Instrument Sans + Instrument Serif single-foundry pair

`Instrument Sans (400/500/600/700)` for display + body, `Instrument Serif italic` for eyebrow. Single foundry, paired by the same hand, mutually-coherent design language.

Use for: editorial-tech crossover designs that want both *functional sans* and *literary serif italic* without the visual incoherence of pairing two unrelated foundries' faces.

### 7. The 4-step entrance choreography with mixed motion types

```js
// 0.0s — eyebrow: fade + Y translate
// 0.2s — headline: fade + scale (DIFFERENT motion to mark as focal)
// 0.4s — subhead: fade only (PASSIVE motion to mark as supporting)
// 0.6s — CTAs: fade + Y translate (matching eyebrow rhythm)
```

Use when a hero needs **a clear motion hierarchy in the entrance**. Vary the headline's motion type from the rest to mark it as focal. Vary the subhead's motion to mark it as supporting. The cumulative 1.1s choreography reads as *one coordinated entrance*, not *four separate entrances*.

Use for: any centered hero with eyebrow + headline + subhead + CTAs that needs a deliberate entrance pacing.

### 8. The white-glow hover-elevation (dark-mode elevation pattern)

```css
.primary-cta:hover {
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
  transform: scale(1.05);
}
```

Use when a dark-mode interactive element needs **elevation feedback** on hover. White-glow shadows are the dark-mode equivalent of dark-shadow drop in light mode — dark shadows don't work on dark backgrounds, but white glows *radiate outward* and read as *lift*.

Use for: dark-mode CTAs, dark-mode card hovers, dark-mode interactive components that need lift/elevation feedback.

### 9. The chromatic-continuity blue palette (one hue family at four lightness levels)

```
Atmospheric:  blue-900/20 (dark, mid-chroma)  
Atmospheric:  indigo-900/20 (dark, mid-chroma, ~13° hue shift)
Accent disc:  #3054ff (mid, high-chroma) 
Headline tint: #b4c0ff (light, low-chroma)
```

Use when a design uses **multiple blues** but wants them to **read as one blue family**. Keep all hues within a 15-30° arc on the color wheel; vary only lightness and chroma. Chromatic coherence through hue discipline.

Use for: any design with multiple uses of the same hue family (corner blobs + accent + tint), AI/tech brands committed to a hue.

### 10. The HLS.js + Mux video player setup pattern

```ts
useEffect(() => {
  const video = videoRef.current; if (!video) return;
  if (Hls.isSupported()) {
    const hls = new Hls();
    hls.loadSource(videoSrc);
    hls.attachMedia(video);
    hls.on(Hls.Events.MANIFEST_PARSED, () => video.play());
    return () => hls.destroy();
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    video.src = videoSrc;
    video.addEventListener('loadedmetadata', () => video.play());
  }
}, []);
```

Use when serving HLS streams to web browsers. The `Hls.isSupported()` + Safari native fallback is canonical. The `hls.destroy()` cleanup prevents memory leaks on unmount.

Use for: any production React app serving HLS video; Mux/Cloudflare Stream/Vimeo integrations.

---

## What's NOT working

1. **No `prefers-reduced-motion` guard** — the 4-step entrance choreography and the hover scale + glow will play for users who've set reduced-motion preference. Production must wrap motion in the media query.

2. **The transparent navbar fails on light scroll sections** — the nav has no `bg-` or `backdrop-blur` of its own. When the user scrolls to a light section below (not specified, but inevitable in production), the nav becomes invisible. Production needs scroll-driven nav theming.

3. **Cellular-data video autoplay** — the HLS stream autoplays on mobile, potentially burning user data. Production should detect `navigator.connection.saveData` or `navigator.connection.effectiveType === '2g'` and fall back to the poster image.

4. **No SSR / first-paint content** — client-side React means the page renders empty, fetches the JS bundle, runs the entrance animations, then settles. For SEO and first-paint, this is suboptimal. Production should SSR the static text content while the animations layer in client-side.

5. **The `text-[48px]` eyebrow only at `lg`** — at smaller breakpoints, the eyebrow scales down to `text-5xl` (48px) and `text-3xl` (30px). The mobile size differential between eyebrow (30px) and headline (60px at `text-6xl`) is **only 2x ratio** vs the desktop 2.83x. The mobile hero loses some of the dramatic two-tier feeling.

6. **The 136px headline may overflow on narrow desktops** — at `lg:text-[136px]` and the headline "Build Faster" (11 characters), the headline width is approximately 800-900px. On a 1024px laptop (the `lg` breakpoint), with `px-6` (24px) padding on either side, the available width is 976px. The headline fits, but barely. Production should test at exact-1024px width.

7. **`text-[#0a0400]` is functionally equivalent to `black`** — the spec specifies near-black with `RGB(10, 4, 0)`. The 4-unit warmth shift is **imperceptible to most viewers**. Either commit to pure `#000` (simpler) or push the warm tint further to be perceptible (e.g., `#1a0a00` or `#15090a`).

8. **No fallback for HLS.js failure** — if both `Hls.isSupported()` returns false AND `canPlayType('application/vnd.apple.mpegurl')` returns falsy (very rare, but possible on legacy browsers or restricted environments), the video element shows the poster image indefinitely. The poster *is* a fallback, but the spec doesn't explicitly handle the failure case.

9. **The arrow disc `hover:bg-[#2040e0]` happens only on the parent pill's hover** — if a touch-screen user taps the disc directly (instead of the pill body), the hover state doesn't trigger on touch devices. Production should add `:active` styles for touch.

10. **The `font-weight: 600` Instrument Sans semibold at 136px** — semibold (600) is the design's chosen weight. At 136px, **bold (700)** would feel too aggressive, **medium (500)** would feel too light, **600 is the right balance**. But the spec doesn't specify variable-axis tuning — if Instrument Sans is variable, a value like `font-weight: 580` (between Medium 500 and Semibold 600) might land even better at 136px.

11. **No video preload strategy** — the spec implies `preload="auto"` (default), which eagerly loads the HLS stream. For a hero, this is acceptable — the video is above-fold and critical to the design. For below-fold video, lazy-loading would be appropriate. The spec should be explicit.

12. **The Sunburst logo is undefined** — the spec mentions "Sunburst icon (24x24px SVG)" but doesn't provide the SVG. Production must create the icon. A sunburst is a *radial-rays-from-center* shape — 8-16 rays of varying length, typically symmetric. The exact ray count, spacing, and weight is up to the designer.

13. **No mobile menu** — the navbar's center links are `hidden md:flex`. On mobile, there's no hamburger menu, no alternative nav. Users on mobile can't access Products / Customer Stories / Resources / Pricing. Production must add a mobile menu.

14. **The `space-y-12` on the content container is generous** — 48px between every child is loose for tight viewports. At small breakpoints, this creates a lot of vertical scroll. Production might use `space-y-8 md:space-y-12` for responsive spacing.

15. **The "Book A Demo" link in nav is undecorated** — it's just text. No background, no border, no underline. It risks being overlooked next to the prominent "Get Started" pill. Production might add a `hover:text-white` color shift and a `hover:bg-white/5 px-3 py-2 rounded-md` interactive treatment.

---

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **Pre-headline + headline two-tier titling** | AI/SaaS heroes, product launches | When poetic-aspirational AND functional-imperative voices need to coexist |
| **136px gradient-clipped headline** | Premium product heroes | When the headline IS the design centerpiece |
| **White → brand-tint vertical gradient on display** | Dark-mode headlines | When chromatic personality should feel atmospheric, not loud |
| **White pill CTA with embedded brand-color arrow disc** | Primary CTAs on dark backgrounds | When the CTA needs to be the design's single chromatic moment |
| **`mix-blend-screen` gradient blobs at corners** | Dark hero atmospheres | When you need soft colored light without committing to gradient backgrounds |
| **Double-dimming video overlay (`opacity-60` + `bg-black/60` + `backdrop-blur-[2px]`)** | Dark cinematic heroes | When background video has too much detail and needs to read as atmosphere |
| **Instrument Sans + Instrument Serif single-foundry pair** | Editorial-tech crossover designs | When you want both functional sans and literary serif italic with built-in coherence |
| **4-step entrance choreography with mixed motion types** | Centered marketing heroes | When the entrance needs hierarchy (focal vs supporting elements) |
| **White-glow `shadow-[0_0_20px_rgba(255,255,255,0.3)]` hover elevation** | Dark-mode interactive components | When dark elements need lift feedback on hover (light shadows don't work on dark bg) |
| **Chromatic continuity through hue discipline** | Brands committed to a single hue | When multiple uses of "blue" should feel like one blue family |
| **HLS.js + Safari native fallback player** | Production React HLS video | When serving HLS streams cross-browser |
| **Mux-stream URL structure** | Premium video infrastructure | When CloudFront isn't enough and you need ABR / analytics |
| **Asymmetric `pl-6 pr-2` pill padding** | Pills with embedded right-edge elements | When the pill has both text and a contained right-side action |
| **40x40 nested rounded-full disc inside rounded-full pill** | CTA-as-stage compositions | When the CTA needs both text label and isolated action affordance |
| **Sunburst-icon-as-AI-brand** | AI products | When the brand wants to evoke emergence/illumination/AI-as-light |
| **Transparent fixed navbar on dark hero** | Heroes where centered content doesn't conflict with nav | When the hero composition leaves the top edge breathing |
| **Italic serif eyebrow as poetic standfirst** | Editorial-tech heroes | When the hero should open with literary aspiration before functional positioning |
| **Triple-stop `from-X via-X to-Y` gradient biasing** | Subtle gradient effects on type or surfaces | When you want most of the gradient to be one color, with the tint appearing only at one edge |

---

## Open questions

1. **What's below the hero?** The spec covers only the hero; the rest of the page is unspecified. A 136px hero of this gravity demands a strong second section to maintain trust. Bento? Feature deep-dive? Video demo? The hero earns ~5 seconds; the next section needs to deliver.

2. **Is the Mux video bespoke or stock?** The Mux stream ID (`T6oQJQ02cQ6N01TR6iHwZkKFkbepS34dkkIc9iukgy400g`) is unique to this design. Is it a custom video for this product, or a generic atmospheric stock loop? The voice "Design at the speed of thought" suggests bespoke content; the abstract atmospheric treatment suggests generic.

3. **What's the Sunburst logo's actual SVG?** The spec names the icon but doesn't provide the path data. Production needs to design or source it. The choice of *sunburst* shapes the brand identity — is it 8-rays, 12-rays, 16-rays? Symmetric or asymmetric? Sharp or soft?

4. **What's the click-through for "Start Building Free"?** Sign-up flow? Pricing page with free-tier highlighted? In-browser preview/playground? The CTA implies *immediate action* but the destination matters.

5. **What's the dark/light mode story?** The design is dark-only. Is there a light mode variant for users who prefer it, or is dark mode the brand commitment?

6. **Is the `text-[136px]` headline negotiable?** At extreme widths or for accessibility reasons, the headline might need to scale. Should it become 100px? 80px? The spec commits to 136px at `lg`; production might want a `clamp(72px, 12vw, 136px)` for fluid scaling.

7. **What happens to the entrance animation on revisits?** Should the choreography play every page load, or only the first time per session? Repeat visitors might find the 1.1s wait tedious; first-time visitors might appreciate the cinematic intro.

8. **What's the `prefers-reduced-motion` fallback?** Production should specify: instant-on (all elements `opacity: 1` from the start, no motion), or shortened (0.1s instead of 0.6s)?

9. **How does the gradient blob render across browsers?** `mix-blend-screen` + `blur(120px)` + `opacity 0.2` is **CSS-intensive** — modern browsers handle it well, but older mobile devices may drop frames during scroll or window resize. Production should test on lower-end devices.

10. **What's the SEO meta?** No `<title>`, no `meta description`, no `og:image` specified. For a website-builder marketing page, social-share and search-snippet metadata are critical.

11. **Is "Build Faster" the actual product name, or a tagline?** The headline functions ambiguously — is the product called "Build Faster," or does the product *help* you build faster? The eyebrow ("Design at the speed of thought") + headline ("Build Faster") leaves the brand identity unclear.

12. **What's the connection to the "AI engine"?** The subhead mentions "advanced AI engine" but the hero shows no AI affordances (chat box, prompt input, AI status indicator). The Mindloop (#26) hero, by contrast, made AI explicit with its CTA. Build Faster keeps AI abstract — appropriate for marketing-first messaging, but loses the *AI-native demo* moment.

13. **What's the accessibility plan?** No `aria-hidden` on decorative video, no `<noscript>` fallback for JS-off users, no skip-to-content link, no focus-visible specs. Production needs the full accessibility pass.

14. **Why Mux instead of CloudFront?** The rest of the batch uses CloudFront for video. Mux is a different (premium) provider. Is this design from a different template lineage, or a deliberate upgrade for AI-product perceived quality?

---

## Cross-references to other batch designs

- **HLS Mux stream paradigm** — shared with Asme v1 (#06), CodeNest (#29), Mindloop (#26)'s CTA. **First batch design with Mux for the *primary hero video*** (Asme used Mux for hero, CodeNest also for hero, Mindloop only on CTA). Build Faster is the **third Mux hero**, but the **first one** outside the motionsites CloudFront paradigm — suggesting a different template lineage.
- **Instrument foundry typography** — Instrument *Serif* was used in Prisma (#03) and MicroVisuals (#14). Build Faster is the **first time seeing Instrument *Sans* in the batch**. Pairing both faces from one foundry is a new pattern.
- **Pre-headline + headline pattern** — Prisma (#03) used a similar italic-serif eyebrow + sans-headline pair, but with a smaller scale differential. Build Faster pushes the differential to 2.83x, more dramatic.
- **Gradient-clipped headline text** — Aura (#22) used a *horizontal* gradient ("shiny gradient + noise SVG"); Stellar.ai (#46) used ShinyText for a sweep effect; Build Faster uses a *vertical* gradient with subtle lavender tint at the bottom. The vertical gradient is **the most restrained gradient-text treatment** in the batch.
- **`mix-blend-screen` gradient blobs** — Animated Gradient CTA (#23) used `@property` blobs at higher saturation; Build Faster's blobs are **far quieter** (20% opacity, 120px blur). Atmospheric, not decorative.
- **Pure black background** — shared with Mindloop (#26), CodeNest (#29), SENTINEL AI (#31, #37). Build Faster is the **darkest of the dark heroes** because the video is dimmed 2x and there's no bright glow anywhere except the small CTA disc.
- **Centered-text hero composition** — shared with most batch heroes. Build Faster's centered composition is **closest to Linear's marketing pages** in spirit and proportions.
- **White-pill CTA with brand-color element inside** — new variation. Most batch CTAs are either *solid brand color* (Convix #48 orange, VaultShield #11 purple) or *white with arrow icon*. Build Faster's *white pill with embedded saturated disc* is **a new CTA architecture** in the batch.
- **Sunburst icon logo** — first sunburst in the batch. Previous logo treatments: abstract geometric (most), wordmark (Vize #36, Halo #44), camera-frame brackets (Behind the Lens #50). Sunburst is **a new visual category**.
- **Two-tier titling at extreme scale differential** — 2.83x size ratio between eyebrow and headline. Most batch designs use smaller ratios (1.5-2x). Build Faster commits to the most dramatic scale split.
- **`bg-black/60 + backdrop-blur-[2px]` double-dimming overlay** — first explicit `backdrop-blur` on a video overlay in the batch. Most batch designs use opacity alone. The 2px blur is **subtle but distinctive** — establishes a new precedent for hero-video treatment.

---
*Analyzer: design-analyzer (max-depth)*
