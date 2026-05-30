# Design #50 — Behind the Lens (Photography Blog Grid)

**Source:** User paste, batch 1, item 50 of 55 (originally numbered #52)
**Captured:** 2026-05-29
**Category:** Photography blog / editorial-content vertical — magazine-grid blog index with cinematic video tiles
**Spec ref:** `knowledge/designs/_staging/50-behind-the-lens-photography.md`
**One-line essence:** A white-canvas magazine-style photography blog index where a 64px Outfit "Behind the lens" headline anchors a 2-column featured-post + 3-column secondary-grid layout, every video tile framed by four 12px L-shaped corner brackets and hover-revealing a 70px "+" expand affordance, with each post owning its own deeply-saturated category color (wine / forest / rust / navy).

---

## First impression

Behind the Lens opens on **pure white** — no card-on-mat framing, no `#ededed` outer gutter, no dark-mode-by-default. The page is a `max-width: 1200px` centered column with `60px` vertical and `20px` horizontal padding, sitting on raw `#ffffff`. After the batch's preceding parade of `#d9d9d9` hero cards (Convix #48), warm-cream dashboard trays (#48), and dark cinematic backgrounds (#19, #26, #44, #46), Behind the Lens is **the first explicitly bright editorial canvas** in this batch — and the first design where the page itself is the background, not a held element on a held surface.

What lands first is the **type**. A small grey `#f4f4f4` "Blog" badge with `8px border-radius` sits at the top — a quiet category marker, not a brand badge. Below it, a `64px Outfit weight 500` headline reads **"Behind the lens"** with `letter-spacing: -2.5px` — premium magazine-scale tracking, aggressive enough that the letterforms touch in places. To the right of the headline (or below on mobile), a `480px max-width #666` subtitle in `18px weight 500 opacity 0.8` introduces the editorial voice ("Thoughts, insights, and stories from my photography journey"), and a black `40px border-radius` pill button "View all posts" sits flush against it. The header block is a **two-row composition**: badge + heading on row one, subtitle + CTA on row two. Print-magazine pacing.

What comes next is the **content engine**: a single featured-post card spanning the full 1200px container, then a 3-card grid below it. Each card is a **video tile** (autoplaying, looped, muted), and every video tile carries the design's signature framing — four white L-shaped corner brackets at 15px inset, declaring **photographic-frame aesthetic** without ambiguity. Hover any tile and four things happen simultaneously: the video scales to `1.08`, a `rgba(0,0,0,0.25)` overlay fades in, a `70px` translucent circle with a centered `+` icon scales from `0.7` to `1.0`, and the corner brackets remain visible — a **4-effect cinematic hover** that converts a static grid into a viewfinder gallery.

The vibe is **print-magazine-meets-photography-portfolio**, executed as a SaaS-grade React + Supabase content stack. The L-brackets evoke camera-viewfinder reticles. The Outfit display at 64px evokes Kinfolk, Cereal, Wallpaper* — the editorial-coffee-table-mag scale. The per-post category colors (Gear #7d1a4a wine, Lighting #2c4c34 forest, Editing #a63e2d rust, Business #1a2b8c navy) are **deeply saturated, low-lightness, magazine-print palette** — not SaaS-bright, not Web3-glowing. The whole composition could be the inside spread of a 2018-era boutique print magazine, lifted into the browser at full fidelity.

---

## Layout & composition

### The 1200px max-width editorial container

```jsx
<section className="max-w-[1200px] mx-auto px-5 py-15">
  {/* 60px vertical, 20px horizontal — explicit print-margin pacing */}
</section>
```

The `max-width: 1200px` is **narrower than the Convix (#48) full-bleed paradigm** and slightly tighter than the typical `max-w-[1280px]` SaaS container. 1200px is the **classic magazine spread width** — wide enough to accommodate a 2-column featured layout (each column ~580px after the gap), narrow enough to never feel sprawling on ultrawide displays. The `60px` vertical / `20px` horizontal padding is asymmetric in a deliberate way: the top and bottom of the section breathe (60px = ~3.75rem), the left and right hug the viewport edge until the container kicks in (20px = 1.25rem gutter on mobile).

This is **counter to the batch's prevailing card-on-mat paradigm**. RIVR (#24), Foundation (#30), Halo (#44), Convix (#48) all sit *inside* an outer page mat with a contrasting bg. Behind the Lens **is the page** — there's no outer mat, no held card, no rounded outer container. The white canvas extends to the viewport edges; the content sits on it with a centered max-width constraint. This makes Behind the Lens **structurally closest to a blog index template** (Ghost, Substack publication, Medium-era editorial), not a SaaS marketing hero.

### The two-row header composition

The header block is **not the typical SaaS centered-stack**. Instead:

```
Row 1: [Blog badge]
Row 2: [Behind the lens — 64px]
Row 3: [subtitle paragraph — 480px max-w] · · · [View all posts pill →]
```

The `subtitle ↔ CTA` pairing on the same row is the editorial signature. The subtitle takes the left side, capped at `max-width: 480px` so it wraps to ~3 lines and doesn't dominate. The CTA pushes to the right with `margin-left: auto` (or `justify-content: space-between` on the wrapper). This **horizontal split** keeps the subtitle's literary voice ("creative process and recent projects") in conversation with the CTA's action affordance — they're spatial neighbors, not stacked dependents.

The header is **two visual tiers**: the headline owns row 2 with maximum scale; the subtitle/CTA share row 3 as supporting matter. The `Blog` badge on row 1 is the **quietest element** — `bg: #f4f4f4`, `8px border-radius`, small grey caption pill. Its job is **categorical anchoring** (this is the Blog section), not branding.

On mobile (`@768px`), the row 3 horizontal split collapses to vertical stacking — subtitle on top, CTA below. The 64px headline drops to `48px` (still magazine-scale on mobile; many designs would drop to 32–36px). The pacing stays editorial even when columns collapse.

### The featured post: 2-column 1fr 1fr editorial split

```jsx
<article style={{
  display: 'grid',
  gridTemplateColumns: '1fr 1fr',
  borderRadius: '20px',
  border: '1px solid #f0f0f0',
  background: '#fcfcfc',
  minHeight: '520px',
  overflow: 'hidden'
}}>
  <div className="video-frame"> {/* left: full-bleed video */} </div>
  <div style={{ padding: '60px' }}> {/* right: editorial copy */} </div>
</article>
```

The `1fr 1fr` split is **textbook editorial** — equal weight to image and copy. The Convix (#48) hero put visual first with a video bg and overlaid text; the Foundation (#30) hero centered everything; Behind the Lens **horizontally divides the visual hierarchy** — eye-left for the photograph, eye-right for the words. This is **how Sunday-supplement newspapers and high-end print magazines compose their lead feature**: a half-page image, a half-page article-opening with headline + standfirst + byline.

The 60px padding on the right copy column is **generous magazine-margin** — comparable to a 1cm-2cm gutter on a printed page. Inside that padding:

| Element | Style | Notes |
|---|---|---|
| Pill badge | Black bg, white text, `20px border-radius`, `12px font` | "Must Read" — editorial canonical marker |
| Title | Outfit 48px weight 500, `letter-spacing: -1.5px` | "Full-Frame vs. Crop Sensor: Which for Photography?" |
| Description | `#666`, 17px | The standfirst paragraph |
| Footer (pushed to bottom via `margin-top: auto`) | Author + category badge | "By August Renner (c)" + Gear #7d1a4a pill |

The `margin-top: auto` on the footer is the **flex-column anchor pattern** — title and description sit at the top of the right column, the author/category footer is pinned to the bottom, and the empty space between **breathes**. This produces a visual rhythm where the headline introduces, the description elaborates, then a generous gap separates the editorial-body from the *byline-and-credit* footer. It's how magazine layouts handle articles whose copy doesn't fill the column — the gap is **intentional vertical breath**, not a layout failure.

The `border: 1px solid #f0f0f0` is a hairline — barely visible on the white page. Its job isn't to *contain* the card visually (the contrast is too low); it's to **separate the `bg: #fcfcfc` interior from the `#ffffff` page** by 4 units of lightness. The card reads as a *very slightly* recessed surface against the page — almost a non-elevation, just enough to register that the featured post is *one composed piece* rather than two stacked halves.

`min-height: 520px` is the **portrait-aspect lock** for the left video. At 1200px container width with a 1fr 1fr split, each column is ~580px wide. A 580×520 video aspect is roughly 10:9 — close to square, slightly landscape. This is **portrait-photography territory** (vs the 16/9 widescreen of the secondary grid below). The aspect signals *this is the cover image of a magazine feature*, not a YouTube thumbnail.

### The 3-card secondary grid: 16/10 aspect, 25px gap

Below the featured post sits a `grid-template-columns: repeat(3, 1fr)` grid with `25px` gap. Each card is **identical in structure**:

```jsx
<article>
  <div className="video-frame" style={{ aspectRatio: '16/10', borderRadius: '20px' }}>
    <video autoPlay loop muted playsInline />
    {/* corner brackets + hover overlays */}
  </div>
  <header style={{ display: 'flex', justifyContent: 'space-between', marginTop: '12px' }}>
    <h3>{title}</h3>
    <CategoryBadge color={color}>{category}</CategoryBadge>
  </header>
</article>
```

The `16/10` aspect (1.6:1) is **wider than 16/9** (1.78:1) — closer to **cinematic widescreen** or **35mm photography frame**. It signals *landscape composition* and gives the videos more vertical real estate per row than a strict 16/9. At ~383px per card (after subtracting two 25px gaps from 1200px and dividing by 3), each video is ~383×239px. That's small enough to act as a thumbnail, large enough to read motion at a glance.

The title-and-badge footer of each card uses **flex justify-between**: title on the left, colored category badge pushed to the right. Title is `Outfit 17px weight 600` — *bolder than the body subtitle's `Inter 500`*, because the title is doing both **content-summary AND clickable-affordance** work. The 17px size is intentionally smaller than the featured post's 48px (a `0.354x` size ratio) — the secondary grid is **clearly subordinate** to the featured post.

At `@1024px`, the grid drops to 2 columns. At `@768px`, it drops to 1 column. The **featured post** also collapses from 2-column to single-column at `@1024px` (video stacks above copy), and the copy padding drops from 60px to 40px. By `@768px`, the headline shrinks to 48px, the featured title drops to 32px, and the header-bottom (subtitle + CTA) stacks vertically. The mobile experience reads as a **vertically-stacked editorial feed** — every post takes a full column, the corner brackets stay visible, the hover effects become non-applicable but the static frame aesthetic carries.

---

## Typography

### Outfit + Inter — the magazine sans pair

The font stack is **Outfit at 500/600/700** for display headings and titles, **Inter at 400/500/600** for body and supporting copy. This is the **same pairing as Foundation (#30)** — a deliberate batch signature. Foundation introduced Outfit as a *quieter, less-tech-y* display sans (geometric humanist, free on Google Fonts, designed by Smartsheet). Behind the Lens **doubles down** on the pair, but in a different role: where Foundation used Outfit for a Web3 brand that wanted to *not look Web3*, Behind the Lens uses Outfit for a **photography blog that wants to look print-editorial**.

Outfit's character at 64px display is **geometric-but-warm**. The terminals are subtly humanist (slight angle on the `e` aperture, soft `g` descender), the counters are open (good legibility at small sizes), and the medium weight 500 reads as *confident-but-not-shouting*. Compared to Inter Display at 64px (which would feel more grotesque, slightly cooler) or Geist at 64px (which would feel more techy, more Vercel), Outfit at 64px feels **magazine-editorial**. It's the right call for the photography vertical.

Inter as body is the 2026 default — humanist sans, 4 weights, ubiquitous on Google Fonts, paired well with most display faces. Behind the Lens uses Inter 500 for the subtitle (not 400, which would read too light), 600 for the card titles (not 700, which would compete with Outfit), and 400 for the article descriptions (the standard reading weight).

### The `64px / -2.5px` letter-spacing headline

```css
.heading {
  font-family: 'Outfit', sans-serif;
  font-size: 64px;
  font-weight: 500;
  letter-spacing: -2.5px;
}
```

`64px` is **smaller than the typical SaaS hero headline** (which often hits 80–120px). But for a *blog index page*, 64px is **above-average premium scale** — most blog indices use 36–48px H1s. Behind the Lens treats the page heading as a *magazine masthead*, not a *secondary index header*. The `letter-spacing: -2.5px` translates to roughly `-0.04em` at 64px — which sits at the **upper end of the foundations' display tracking range** (`-0.02em at 32px → -0.04em at 64px → -0.06em at 128px`). It's **aggressive tracking** — the letterforms will visibly tighten, the word "Behind" will read as a single typographic unit, and the optical letter-spacing will feel **deliberately compressed** rather than naturally tracked.

This compressed tracking is the **print-magazine display signature**. Vogue, Wallpaper*, Cereal, Kinfolk — all use aggressively-negative tracking on display headlines (-50 to -75 units of 1000-em tracking, which is `-0.05em` to `-0.075em`). Behind the Lens lands at `-0.039em` (the 2.5/64 ratio), conservative-aggressive — assertive enough to read as editorial, conservative enough to not break legibility for unfamiliar readers.

Foundation (#30)'s Outfit headline used `clamp(42px, 56px)` — Behind the Lens commits to a **fixed 64px** (with mobile fallback to 48px). The fixed scale is **a publication's commitment to its own type system** — magazine mastheads don't fluidly scale; they sit at a chosen size and let the layout breathe around them.

### The 48px featured-post title with `-1.5px` tracking

The featured post's title uses **Outfit 48px weight 500, letter-spacing -1.5px**. At 48px the tracking ratio is `-1.5/48 = -0.031em` — slightly looser than the page heading's `-0.039em`. This is **deliberate optical tuning**: smaller display sizes need slightly less negative tracking to maintain legibility. The 64px headline can compress to `-2.5px` and stay readable; the 48px title needs the loosened `-1.5px` to avoid jamming.

The progression — `64px / -2.5px` → `48px / -1.5px` → `17px / 0` (titles) → `15px / 0` (body Inter) — is a **3-step display hierarchy** where size *and* tracking *both* scale together. This is foundations-correct typographic reasoning: tracking shouldn't be a constant; it should scale inversely with size.

### The `Inter 18px weight 500 opacity 0.8` subtitle

The subtitle is `color: #666` at `18px Inter weight 500` with `opacity: 0.8`. The `#666` already establishes mid-grey; the `0.8` opacity on top **drops the effective lightness** by another ~20%, producing a final perceived color around `#888-ish` on white. This **double-attenuation** (color + opacity) is unusual — most designs commit to one method. The likely reason: `#666` was the design system token, and the additional opacity is a **per-component lightening** that doesn't pollute the global color scale.

`weight 500` for the subtitle (not 400) is **deliberate**. At 18px on a high-resolution display, Inter 400 reads slightly anemic on white; Inter 500 holds the line. The 500 weight on a `#888-equivalent` color is the **mid-grey-mid-weight equilibrium** — neither bold-loud nor light-faded.

### Magazine-restraint type hierarchy

The complete type system:

| Element | Family | Size | Weight | Tracking | Color |
|---|---|---|---|---|---|
| Page heading | Outfit | 64px | 500 | -2.5px (-0.039em) | Black |
| Featured title | Outfit | 48px | 500 | -1.5px (-0.031em) | Black |
| Card title | Outfit | 17px | 600 | 0 | Black |
| Subtitle | Inter | 18px | 500 (opacity 0.8) | 0 | #666 |
| Description | Inter | 17px | 400 | 0 | #666 |
| Pill badges | Inter | 11–14px | 600 | 0 (capitalized) | White on color |
| Author | Inter | 14px | 400 | 0 | Black |
| Blog badge | Inter | 12px | 500 | 0 | Grey on #f4f4f4 |

That's **7 distinct sizes** across 2 families and 4 weights — appropriate for an editorial page that needs to differentiate page heading from feature title from card title from body. The restraint is in **never doubling up** — there's no second display face, no italic emphasis, no all-caps display moment. The Outfit-and-Inter pair carries the entire system.

---

## Color

### The white-canvas + black-text editorial palette

The base palette is **#ffffff page, near-black text, #666 secondary text, #f4f4f4 quiet badge**. No brand accent color at the page level. No gradient anywhere. No glass. No shadow. The entire visual identity of the page itself is **black-on-white print discipline**.

This is **counter to the batch's prevailing chromatic energy**. Convix (#48) committed to `#ef4d23` orange on every interactive element. Foundation (#30) committed to `#0a1b33` near-black with editorial accents. Behind the Lens **commits to no brand color at all** — the page is chromatically neutral; the *content* (each blog post) brings its own color.

This is the design's **first major philosophical decision**: the publication has no brand color, only **a category color system where each post is identified by its taxonomy**. Wine for Gear. Forest for Lighting. Rust for Editing. Navy for Business. The reader learns the system across posts; the page itself remains a chromatically-quiet canvas.

### The 4-category color palette (deep magazine print)

```
Gear:     #7d1a4a  (wine / deep magenta — H≈325°, S≈65%, L≈30%)
Lighting: #2c4c34  (forest green — H≈135°, S≈27%, L≈24%)
Editing:  #a63e2d  (rust / brick — H≈9°, S≈58%, L≈41%)
Business: #1a2b8c  (navy / royal blue — H≈230°, S≈68%, L≈33%)
```

In OKLCH terms:
- Gear `#7d1a4a` ≈ `oklch(35% 0.13 0)` — low lightness, mid chroma, magenta hue
- Lighting `#2c4c34` ≈ `oklch(33% 0.05 145)` — low lightness, low chroma, green
- Editing `#a63e2d` ≈ `oklch(46% 0.14 30)` — mid lightness, mid chroma, red-orange
- Business `#1a2b8c` ≈ `oklch(31% 0.16 270)` — low lightness, mid-high chroma, blue

These are **printer-CMYK palette colors**, not screen-RGB palette colors. They cluster around 30–46% lightness with 5–16% chroma. They're **dark enough to print rich on coated stock**, **chromatically restrained enough to read as editorial-mature rather than candy-bright**, and **distinct enough from each other** (the four hues are roughly 90° apart on the color wheel) that the category system is **instantly learnable**.

The choice of **wine for Gear** is the most expressive editorial decision. Gear (cameras, lenses, accessories) is the most technical category — a SaaS designer would default to a cool blue or industrial grey. Behind the Lens uses **wine red-magenta** — *premium, expensive, indulgent*. The connotation: *photography gear is an art-collector's pursuit, not a consumer-electronics purchase*. The wine color frames Gear as **luxury craft**, aligning with the editorial-magazine-print positioning of the broader design.

**Forest green for Lighting** is the natural mapping (green = light/nature/outdoor). **Rust for Editing** evokes *darkroom chemistry* (rust orange recalls developer fluid, safelights, the warm cast of analog photography labs). **Navy for Business** is the **business-news classic** (WSJ navy, Financial Times salmon-pink near-cousin, Economist red-and-black) — establishment, finance, serious topics.

This is **category color as semantic editorial signaling**. Each color isn't just *differentiation*; it's *meaning*. The reader who knows the system can scan a grid and read the editorial mix at a glance — "this issue is heavy on Gear and Business, light on Lighting." No labels needed beyond the pill text.

### Per-post badge implementation

```jsx
<span style={{
  background: post.category_color, // e.g., #7d1a4a
  color: 'white',
  fontSize: '11px',
  fontWeight: 600,
  padding: '4px 12px',
  borderRadius: '20px',
  textTransform: 'capitalize'
}}>
  {post.category}
</span>
```

The pill is **deliberately small** — 11px text, 4px/12px padding. It sits **adjacent to the card title** in the footer, never in a hero position. The pill is a **bibliographic annotation**, not a navigational button. It tells the reader *this article is about X* without demanding tap. (The whole card is the clickable target; the pill is a passive label.)

`text-transform: capitalize` is the **magazine convention** — categories in editorial publications are nearly always Title Case, not lowercase or ALL CAPS. "Gear" not "GEAR" or "gear". The Capitalize transform handles the case where data comes from Supabase in lowercase ("gear") and gets surfaced as "Gear" at render time.

### What's absent

- **No brand color** — no accent, no logo color, no theme. The publication is *chromatically anonymous* at the system level.
- **No dark mode** — the page is white-only. (Dark mode for a photography blog would invert the print-editorial metaphor; the choice to be white-only is appropriate.)
- **No gradient** — every fill is solid. No gradient buttons, no gradient hero, no gradient backgrounds.
- **No semantic color system** — no success-green, no danger-red, no warning-amber. The only colors on the page are *category colors*, and they're *content*, not *state*.
- **No backdrop-filter / glass** — the design predates the post-Liquid-Glass aesthetic and stays in flat-and-bright territory.

---

## Motion

### The 4-effect simultaneous hover

The signature motion is the **video-tile hover composite**. On hover (or focus), four properties animate in parallel:

```css
.video-frame {
  transition:
    transform 0.5s cubic-bezier(0.33, 1, 0.68, 1);
}
.video-frame:hover .video {
  transform: scale(1.08);
}
.video-frame:hover .overlay {
  opacity: 1;  /* from 0, 0.4s transition */
  background: rgba(0, 0, 0, 0.25);
}
.video-frame:hover .plus-icon-circle {
  transform: scale(1.0);  /* from 0.7, 0.3s transition */
}
/* corner brackets are always-visible static */
```

**Effect 1 — Video scale 1.0 → 1.08, 0.5s, cubic-bezier(0.33, 1, 0.68, 1).** The scale is **modest** — 1.08 is 8% growth, comparable to a gentle zoom. The duration (500ms) is **longer than the foundations' default UI hover (120–200ms)** — Behind the Lens deliberately *slows* the hover, giving it a **cinematic-zoom quality**. The easing `cubic-bezier(0.33, 1, 0.68, 1)` is an **ease-out-cubic** family — fast start, slow finish, with a subtle near-overshoot. This is the same family as Material's "decelerated" curve, slightly less aggressive than the foundations' `cubic-bezier(0.16, 1, 0.3, 1)` "decisive arrival." The 0.68 final control point means the curve **decelerates more gradually than the foundations' default**, giving the scale a *settled* feel at the end.

**Effect 2 — Dark overlay opacity 0 → 1, 0.4s.** A `rgba(0,0,0,0.25)` (25% black) overlay fades in across the entire video surface. The overlay's purpose is **content-emphasis through darkening** — by darkening the photographic content, the hover state pushes attention from the photograph (which the reader was looking at) onto the *interactive overlay UI* (the + icon, the implied click target). This is **standard photo-thumbnail hover treatment** in editorial CMSs and photo-gallery platforms (Squarespace, SmugMug, Format).

**Effect 3 — Plus-icon circle scale 0.7 → 1.0, 0.3s.** A 70px circle with `rgba(255, 255, 255, 0.2)` background and a centered `+` icon scales from 0.7 (490px² visible area) to 1.0 (4900px² visible area). The 0.7 starting scale means **the circle is already partially present** when not hovered — it has to be, because pure 0-scale would create a *pop-in* feel on hover. Starting at 0.7 means the transformation reads as *unfurling*, not *appearing*. (However, the spec implies the circle is *only visible on hover* — likely combined with `opacity: 0 → 1` transition; the scale 0.7 → 1.0 is the secondary motion alongside the fade-in.)

The 70px circle is **large** — at 70px diameter on a ~383px-wide secondary card, the circle occupies ~18% of the card's width. It's a **deliberate gesture**, not a subtle hint. The reader can't miss it when hovering. The `rgba(255, 255, 255, 0.2)` background is a **subtle frosted-glass-on-dark-overlay** — the white at 20% reads as a *highlight* against the dark overlay, not as a solid disc.

The `+` icon itself is the **universal "expand / enlarge / view more"** affordance. It's not a chevron (which would suggest *navigation forward*), not an arrow (which would suggest *transition to detail*), not a play button (which would suggest *video play* and risk semantic confusion with the autoplaying loop). The `+` is **specifically the photo-gallery "click to view full size"** convention — it tells the reader *this opens the post*, where they'll get the full image, the article text, and the related context.

**Effect 4 — Corner brackets remain visible.** The 4 L-shaped white brackets at 15px inset are **always present**, on hover and off. They're not motion; they're **persistent framing**. But they participate in the hover composite by *staying* — they're the photographic-frame metaphor that holds across states. When the video scales to 1.08, the brackets stay anchored at 15px from the *frame edge*, not the *video edge* — the video grows *inside* the frame, the brackets don't grow with it.

### The composite hover effect's narrative

The four effects together compose a **single coherent gesture**: *the reader hovers, the video zooms (Effect 1, slowest, most cinematic), the photograph darkens to recede (Effect 2, mid-duration), and the click-to-expand affordance unfurls (Effect 3, fastest, most direct), all inside the persistent photographic frame (Effect 4)*. The narrative reads as **"you can click here to see this full-size."** The 0.5s / 0.4s / 0.3s duration stack creates a **layered timeline** — the slowest, most ambient motion (video scale) sets the cinematic tone; the mid-speed motion (overlay) provides the *context shift*; the fastest motion (icon unfurl) provides the *call to action*.

This is **motion-as-narrative composition** — the foundations' principle that "motion communicates causality, hierarchy, and state" applied to a single hover. The four staggered durations make the hover feel **deliberate and choreographed**, not **simultaneous and chaotic**.

### The CTA button: `scale(1.02)` on hover

The "View all posts" pill button uses a much simpler hover — `transform: scale(1.02)` over the implicit transition duration. 1.02 is the foundations' canonical **subtle scale** (`1.0 → 1.02, 120–200ms`). The button is **functional, not cinematic** — it's the secondary CTA, not the primary interaction target. The reserved hover (subtle scale only, no overlay, no icon) is appropriate.

### What's absent

- **No entrance animations** — the page doesn't fade-up on load, doesn't stagger sections, doesn't animate the headline into view. The page **paints and settles**, then waits for interaction.
- **No scroll-driven motion** — no parallax, no scroll-tied transforms, no reveal-on-scroll.
- **No `prefers-reduced-motion` guard mentioned** — the spec doesn't specify a reduced-motion fallback for the hover composite. Production should add `@media (prefers-reduced-motion: reduce) { .video-frame { transition: none } }`.
- **No video controls or pause-on-hover** — the videos autoplay and loop. The hover effect *enlarges* them but doesn't *pause* them. (Pause-on-hover would actually be **more usable for a photography blog** — the reader hovers because they want to look closely; freezing the frame would help. But the spec keeps the videos looping under the overlay.)

---

## Components

### The L-shaped corner bracket — `12px length, 1.5px border, 15px inset`

The signature visual component. Four brackets per video frame, one at each corner:

```jsx
<div className="video-frame" style={{ position: 'relative' }}>
  <video />
  {/* top-left bracket */}
  <span style={{
    position: 'absolute', top: '15px', left: '15px',
    width: '12px', height: '12px',
    borderTop: '1.5px solid white',
    borderLeft: '1.5px solid white'
  }} />
  {/* top-right: top + right borders, right: 15px */}
  {/* bottom-left: bottom + left borders, bottom: 15px */}
  {/* bottom-right: bottom + right borders */}
</div>
```

The geometry:
- **12px arm length** — each bracket arm is 12 CSS pixels long. At typical viewing distance on a 1080p display, that's roughly the width of a capital letter "M" in 12px Inter. Small enough to read as a *photographic-viewfinder reticle*, large enough to be visible on small thumbnails.
- **1.5px border width** — between hairline (1px) and standard UI border (2px). The 1.5px is **the cinematic-reticle weight** — it reads as *intentional graphic mark*, not *accidental hairline*. The half-pixel asks for **subpixel rendering** which most modern browsers handle correctly (the browser may render as 1.5px on retina displays, 1px on standard-DPI displays — both readable).
- **15px inset from edges** — the brackets sit 15px in from the video frame's outer edge. On a 383px-wide secondary card with 20px border-radius, the 15px inset places the brackets *inside* the rounded-corner curve but *outside* the safe content area. The 15px inset is **generous enough to read as deliberate margin**, not *crammed against the edge*.
- **White color** — pure white, no opacity. The brackets need to read against any video content — bright skies, dark interiors, midtone foliage. White at full opacity is the **most universally-legible bracket color** for arbitrary photographic backgrounds.

The brackets are **the design's photographic-frame signifier**. They evoke:
1. **Camera viewfinder reticles** — most DSLR and mirrorless viewfinders show four L-brackets framing the active focus area
2. **Crop marks on print proofs** — the marks printers use to indicate where to trim
3. **Cinema frame indicators** — film and digital cinema cameras often display L-brackets to indicate aspect-ratio safe areas
4. **Photo-album corner mounts** — the adhesive triangles that hold photos in old-school albums

All four references are **photographic-craft adjacent**. None are SaaS-product adjacent. This single visual choice — four L-brackets per video — *announces the design's category* before any text is read. A reader who knows photography sees the brackets and immediately understands: *this is a photography publication*.

The brackets are **the design's single most reusable signature**. They can wrap any image, video, or content tile to **instantly editorialize it as photographic content**.

### The `+` icon circle hover affordance

```jsx
<div className="plus-icon-circle" style={{
  position: 'absolute',
  top: '50%', left: '50%',
  transform: 'translate(-50%, -50%) scale(0.7)',
  width: '70px', height: '70px',
  borderRadius: '50%',
  background: 'rgba(255, 255, 255, 0.2)',
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',
  opacity: 0,
  transition: 'transform 0.3s, opacity 0.3s'
}}>
  <Plus size={24} strokeWidth={1.5} color="white" />
</div>
```

The 70px diameter circle is **proportioned for medium-card visibility** — large enough to read on the ~383px secondary card, large enough to dominate when scaled to 1.0 on hover. The `rgba(255, 255, 255, 0.2)` translucent-white background reads as **frosted-glass-on-darkened-video** — the dark overlay underneath the circle gives the white-20% backing enough contrast to register as a discrete disc.

The `+` icon inside is **24px stroke-width 1.5** — proportionally small relative to the 70px circle (~34% of the circle's diameter). The slim stroke is **gallery-canonical** — heavy stroke icons would feel UI-app-utility, slim stroke icons feel *photographic-art-print*. The icon color is white, matching the brackets and the circle's accent color.

The component is **purely-presentational** — no actual click handler is shown on the icon (the entire card is the click target, the icon is the *visual affordance*). This is correct semantically — having the icon be its own click target would be redundant.

### The "Must Read" pill badge (featured post)

```jsx
<span style={{
  display: 'inline-block',
  background: '#000',
  color: 'white',
  fontSize: '12px',
  fontWeight: 600,
  padding: '4px 12px',
  borderRadius: '20px',
  textTransform: 'capitalize'
}}>
  Must Read
</span>
```

The "Must Read" pill is the **featured-post anointment marker**. It uses pure black (not the category wine `#7d1a4a`) — because *Must Read* is a **publication-level distinction**, not a category-level one. The publication is saying "we (the editors) chose this one as the lead."

The pattern (black pill, white text, small font, capitalized) is the **canonical editorial pull-quote / pull-marker** convention. The Economist's "Leader" markers, the New Yorker's "Tables for Two" headers, NYT's "Editor's Pick" — all use a similar small-dark-pill treatment. Behind the Lens uses the same vocabulary, applied to a digital photography blog.

### The "View all posts" pill CTA

```jsx
<button style={{
  background: 'black',
  color: 'white',
  borderRadius: '40px',
  fontSize: '14px',
  fontWeight: 600,
  padding: '12px 24px', // approx
  transition: 'transform 0.2s',
}}>
  View all posts
</button>
```

The `40px border-radius` is **deeply rounded** — larger than typical SaaS pills (16–24px) but smaller than fully-rounded capsules (which would use `border-radius: 9999px` or a value larger than half the button height). At a guess of ~44px button height, the 40px radius is *just under* fully-pill — leaving a tiny flat region at the top and bottom edges. This is **deliberate visual softness** — not aggressive sharp pill, not perfect oval.

The button has no inset disc, no chevron, no asymmetric padding. It's the **simplest possible pill CTA** — black, white text, equal padding. This restraint is appropriate for a **secondary CTA** (the primary engagement is clicking individual posts; "View all posts" is the *index navigation* fallback).

The `scale(1.02)` hover is **the foundations' canonical subtle scale**. No other state changes — no color shift, no shadow lift.

### The Supabase data integration

The spec specifies a Supabase `blog_posts` table as the data source:

```sql
create table blog_posts (
  id uuid primary key default gen_random_uuid(),
  type text, -- 'featured' or 'standard'
  badge text, -- 'Must Read' or null
  title text,
  description text,
  author text,
  category text, -- 'Gear', 'Lighting', 'Editing', 'Business'
  category_color text, -- '#7d1a4a' etc.
  image_url text, -- video URL
  display_order int
);
alter table blog_posts enable row level security;
create policy "public read" on blog_posts for select using (true);
```

The fetch:
```ts
const { data: posts } = await supabase
  .from('blog_posts')
  .select('*')
  .order('display_order', { ascending: true });
```

This is **the first batch design with explicit Supabase content-fetching**. Aura (#22) included Supabase but only used it for auth/session; Behind the Lens **uses Supabase as the content CMS**. The implications:

1. **The blog content is editable without code changes** — an admin can add a new post in Supabase Studio, set `display_order`, and the grid re-renders on next fetch.
2. **The category_color is stored as a hex string in the row** — not as a foreign key to a categories table. This is **denormalized for read-simplicity** — at the cost of inconsistency risk (different posts could have slightly different "Gear" colors), the benefit is *one query, one render*. Appropriate for a small-scale publication.
3. **RLS with public read access** — anonymous visitors can read the posts table. This is **standard public-blog CMS pattern**, but requires Supabase RLS policy enabling. The spec calls this out explicitly.
4. **No write policy specified** — the admin write workflow happens outside the public site, via Supabase Studio or a separate admin UI. The frontend is read-only.

This is a **content-CMS pattern, not a SaaS-product-data pattern**. Behind the Lens treats Supabase the way a Ghost or Sanity install would be treated — as a headless backend for editorial content. The lack of auth complexity, write paths, or real-time subscriptions is appropriate; this is *a blog index*, not *an interactive app*.

### Featured-vs-standard post type discrimination

The Supabase `type` field (`'featured'` vs `'standard'`) is **the layout-routing signal**. At render time:

```tsx
const featured = posts.filter(p => p.type === 'featured')[0];
const standard = posts.filter(p => p.type === 'standard');

return (
  <section>
    <FeaturedPost {...featured} />
    <div className="grid grid-cols-3 gap-[25px]">
      {standard.map(post => <StandardCard key={post.id} {...post} />)}
    </div>
  </section>
);
```

The pattern allows **a single table to drive two visual treatments** — there's no separate `featured_posts` table, no joining, no schema complexity. The type field is **publication-editorial state** ("this post is the lead this issue").

---

## Information architecture

The page is **a blog index, not a marketing landing**. The IA is **content-first, navigation-secondary**:

1. **Header** — Blog category badge + heading + subtitle + "View all posts" CTA. Sets the publication's voice.
2. **Featured post** — One large 2-column card. The current lead article. The visitor's first content target.
3. **Secondary grid** — 3 standard cards in a row. The "what else is in this issue" reading menu.
4. **(implicit) Footer or pagination** — Not specified, but a real production blog index would need pagination, archive links, RSS, social, footer.

The visitor's eye journey:
- Reads "Blog" badge → understands this is the blog section of a larger site
- Reads "Behind the lens" headline → understands the publication name/voice
- Scans the subtitle → confirms editorial intent (personal photography, behind-the-scenes)
- Sees the "View all posts" CTA → knows there's more than what's shown
- Drops into the featured post card → reads the title, the description, sees the wine pill (Gear)
- Skims the 3 secondary cards → reads titles, sees the forest/rust/navy pills (Lighting, Editing, Business)
- *Clicks the most relevant post for them* → enters the individual article

The IA assumes **the visitor is browsing, not searching**. There's no search bar, no filter UI, no tag cloud. The visitor either reads what's featured or clicks "View all posts" to see the full archive. This is **publication-flow IA, not product-search IA** — appropriate for an editorial blog.

The category colors do **passive filtering work**. A visitor interested only in Gear can spot the wine pills and click those; a visitor interested in Business can spot the navy pills. The colors **encode a filter dimension that the IA doesn't have a UI for**. It's *implicit categorical scanning* via color, not *explicit filtering* via clickable category links.

---

## Copy & voice

- **Heading: "Behind the lens"** — three words, sentence-case, no caps. The voice is **personal-essayist** ("behind" suggests insight, "the lens" makes the photographer's-perspective metaphor literal). Compare to alternatives like "The Blog" (institutional), "Photography Insights" (formal), "Field Notes" (overused-2010s-startup). "Behind the lens" is *intimate*, *craft-aware*, *publication-as-private-letter*.
- **Subtitle: "Thoughts, insights, and stories from my photography journey. Take a peek into my creative process and recent projects."** — two sentences, conversational. The first-person pronoun ("my photography journey", "my creative process") establishes this as a **personal photographer's blog**, not a corporate publication. "Take a peek" is informal and inviting — *not* "Explore" or "Discover" or "Read more."
- **Featured title: "Full-Frame vs. Crop Sensor: Which for Photography?"** — colon-formatted SEO-friendly title. The "Which for Photography?" is grammatically informal (a full sentence would be "Which Should You Use for Photography?" or "Which Is Right for Photography?"). The compressed phrasing reads as **headline-shorthand**, appropriate for a card display.
- **Featured description: "An honest look at the real-world differences between these camera systems to help you choose what's actually right for your photography needs."** — the words "**honest**" and "**actually**" are voice signals. "Honest" promises *not-marketing*, *not-sponsored*, *not-listicle*. "Actually" promises *real-recommendation*, not *manufacturer-recommended*. This is the **gear-blog truth-teller voice** — the photographer-author positions herself as *not aligned with manufacturers*, *speaking to readers' real concerns*. (Compare to a stock-marketing voice: "Discover the difference between full-frame and crop sensor cameras with our comprehensive guide.")
- **Author: "By August Renner (c)"** — "(c)" presumably means "copyright" or could be a colophon-style annotation. Unusual to include in a byline. Could also be the photographer's actual surname stylization (some photographers append marks).
- **Card titles** — "Finding Natural Light in Unexpected Places" (Lighting), "My Approach to Editing: Creating a Consistent Photography Style" (Editing), "Pricing Your Photography: Strategies That Work" (Business). All title-case, all featuring the photographer's first-person voice ("My Approach"), all topic-clear. The mix spans **technical craft (Lighting, Editing) + business pragmatics (Pricing) + gear consumer-decisions (Full-Frame vs. Crop)** — a typical professional photographer's blog content range.
- **CTA: "View all posts"** — neutral, action-clear. The word "View" is more passive than "Read" or "Browse" — appropriate for a *gallery-like grid* where the visitor will *visually scan* before *reading*.

The overall voice is **personal-photographer-blog**, not **media-publication**. The publication is *one photographer's perspective*, not *a magazine's editorial team*. The first-person possessive ("my journey", "my approach") makes this **explicitly singular-authored** — which the layout's *single byline on every card* corroborates.

---

## Tech signals

- **React + TypeScript + Vite + Tailwind (resets only)** — the spec specifies Tailwind for base resets but **custom CSS for the blog styles**. This is the "Tailwind-as-foundation-only" pattern — less common in the batch, more common in **design-engineer indie portfolios** where the designer wants tight control over CSS without Tailwind's atomic-class proliferation. The result: a `styles.css` file with hand-written classes like `.video-frame`, `.featured-post`, `.category-badge`.
- **Supabase JS client** — `@supabase/supabase-js` for data fetching. `createClient(url, anonKey)`, then `.from('blog_posts').select('*').order('display_order')`.
- **Inter + Outfit via Google Fonts** — `@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Outfit:wght@500;600;700&display=swap')`. Same import pattern as Foundation (#30). No `next/font` (not Next.js); CSS-import via Vite.
- **CloudFront videos** — all 4 videos from `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`. Same provider lineage as Halo (#44), Stellar.ai (#46), Convix (#48). Dated `20260506–20260508` — *2-3 days before this batch's capture date 20260529*, suggesting **recent content production**, not template assets.
- **Video attributes: `autoPlay loop muted playsInline`** — the standard mobile-safe autoplay quad. Does **not** include the production-grade extras from Convix (`disableRemotePlayback`, `webkit-playsinline`, `x5-playsinline`). Behind the Lens is **less paranoid about cross-platform compat** — appropriate for a *photographer's personal blog* with primarily Western desktop audience.
- **No SSR / SSG specified** — the spec implies client-side fetch (Vite SPA). For a public blog index, this is **a performance regression** — the page will render with no content, fetch from Supabase, then render with content. Production-grade would use SSG with a build-time Supabase fetch, or migrate to Next.js / Astro for SSR.
- **No image optimization** — videos are served from CloudFront, not from a Next.js Image / responsive `<picture>` pipeline. Each video is its full size regardless of card display dimensions. Acceptable for a 4-card demo, suboptimal for a 100-post archive.
- **No accessibility specifications** — no `aria-label` on the videos, no `alt` text equivalents, no skip-to-content, no focus-visible styles. The `+` icon hover is **mouse-only** unless paired with `:focus-visible` for keyboard navigation (the spec doesn't specify).
- **No `prefers-reduced-motion` guard** — the 4-effect hover composite should be wrapped in a reduced-motion media query for users who've set the OS preference.

---

## What's reusable

### 1. The L-shaped corner bracket photographic frame

```jsx
function PhotoFrame({ children, inset = 15, length = 12, weight = 1.5, color = 'white' }) {
  const corner = (top, left, bot, right, borderTop, borderLeft, borderBot, borderRight) => ({
    position: 'absolute',
    top, left, bot, right,
    width: `${length}px`, height: `${length}px`,
    borderTop: borderTop && `${weight}px solid ${color}`,
    borderLeft: borderLeft && `${weight}px solid ${color}`,
    borderBottom: borderBot && `${weight}px solid ${color}`,
    borderRight: borderRight && `${weight}px solid ${color}`,
  });
  return (
    <div style={{ position: 'relative' }}>
      {children}
      <span style={corner(inset, inset, null, null, true, true, false, false)} />
      <span style={corner(inset, null, null, inset, true, false, false, true)} />
      <span style={corner(null, inset, inset, null, false, true, true, false)} />
      <span style={corner(null, null, inset, inset, false, false, true, true)} />
    </div>
  );
}
```

Use when any image, video, or media tile should signal **photographic / cinematic content category**. The L-brackets transform a generic media tile into a *photographic frame* without requiring any custom illustration or chrome.

Use for: photography blogs, video galleries, film publications, art catalogs, design portfolios, anywhere "this is visual content, not UI" needs to be signaled.

### 2. The 4-effect simultaneous hover composite (video tile)

```css
.video-frame {
  position: relative;
  overflow: hidden;
  border-radius: 20px;
}
.video-frame video {
  transition: transform 0.5s cubic-bezier(0.33, 1, 0.68, 1);
}
.video-frame:hover video { transform: scale(1.08); }
.video-frame .overlay {
  position: absolute; inset: 0;
  background: rgba(0, 0, 0, 0.25);
  opacity: 0;
  transition: opacity 0.4s cubic-bezier(0.33, 1, 0.68, 1);
}
.video-frame:hover .overlay { opacity: 1; }
.video-frame .plus-circle {
  position: absolute; inset: 50%;
  transform: translate(-50%, -50%) scale(0.7);
  width: 70px; height: 70px; border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  opacity: 0;
  transition: transform 0.3s, opacity 0.3s;
}
.video-frame:hover .plus-circle {
  transform: translate(-50%, -50%) scale(1.0);
  opacity: 1;
}
```

Use when a media-tile hover needs to be **cinematic, not merely interactive**. The 4-effect stack (scale + overlay + icon + persistent brackets) reads as **"click here to expand"** with more narrative weight than a single hover style.

Use for: photo galleries, video tiles, content cards in publications, any clickable image where the click target needs editorial gravitas.

### 3. The Outfit + Inter editorial type pair (continued from #30)

`Outfit (500/600/700)` for display + Inter (400/500/600) for body. Outfit at 48px+ in 500 weight with negative tracking reads as **magazine-editorial**, not SaaS-display. Inter at 17–18px as body provides the **readable workhorse** support.

Use for: publication-style designs, editorial blogs, content-first sites that want display character without the SaaS-cool of Inter Display or the techy-cool of Geist.

### 4. The per-category color system (4-color magazine palette)

`#7d1a4a` (wine, Gear) + `#2c4c34` (forest, Lighting) + `#a63e2d` (rust, Editing) + `#1a2b8c` (navy, Business). Four deeply-saturated, low-lightness, printer-CMYK colors that map to content taxonomy.

Use when a publication needs **categorical color identity** without a dominant brand color. Each category owns its color; the publication itself is chromatically anonymous.

Use for: blog indices with 3-6 categories; magazine sections; tagged content systems where readers benefit from color-coded scanning.

### 5. The 2-column featured-post + 3-column secondary-grid editorial layout

```jsx
<div className="featured" style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', minHeight: '520px' }}>
  <Visual /> <Copy />
</div>
<div className="grid" style={{ display: 'grid', gridTemplateColumns: 'repeat(3, 1fr)', gap: '25px' }}>
  <Card1 /> <Card2 /> <Card3 />
</div>
```

Use when a content index has **a clear lead + 3 supporting items**. The 1fr 1fr lead + 1:1:1 secondary is the **classic magazine spread anatomy** — applicable to blog indices, portfolio sections, case-study collections, product launch pages with one hero + 3 related items.

Use for: editorial publications, portfolios, content-first marketing pages, knowledge bases with featured + recent splits.

### 6. The Supabase content-CMS pattern (RLS public read)

```ts
create table blog_posts (
  type, badge, title, description, author,
  category, category_color, image_url, display_order
);
alter table enable row level security;
create policy "public read" for select using (true);
```

Single denormalized table, public read RLS, `display_order` for ordering, `type` field for layout routing (featured vs standard). The simplest possible content-CMS that supports an editable blog index without code changes.

Use for: small editorial blogs, portfolio sites with admin-editable content, marketing pages where content needs admin-edit access, MVPs that need CMS-like content without paying for a CMS.

### 7. The `64px / -2.5px letter-spacing` magazine-masthead display

`Outfit weight 500, font-size 64px, letter-spacing -2.5px (-0.039em)`. A fixed-scale (no clamp) display headline that reads as **publication masthead**, not SaaS hero.

Use for: editorial pages where the heading needs to commit to a specific scale (not fluid), publications wanting print-magazine display weight, blog indices that need *publication-name presence*.

### 8. The 4-step proportional tracking scale

`64px / -2.5px (-0.039em)` → `48px / -1.5px (-0.031em)` → `17px / 0` → `15px / 0`. As display size shrinks, tracking loosens proportionally — heading at -0.039em, sub-heading at -0.031em, titles at 0, body at 0.

Use anywhere a multi-size display hierarchy needs **optically-tuned tracking that scales with size**. The shrinking-negative-tracking pattern keeps every size readable while preserving display compression.

### 9. The horizontal subtitle-CTA split header

```jsx
<header style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
  <p style={{ maxWidth: '480px' }}>{subtitle}</p>
  <button>View all posts</button>
</header>
```

Use when a header has both **literary supporting copy** and a **secondary CTA**. The horizontal split avoids the SaaS-default of *stacking subtitle below heading and CTA below subtitle* — instead pairing subtitle + CTA on one editorial row.

### 10. The "Must Read" pure-black editorial pill

A small black-bg, white-text, capitalized pill marking publication-level distinction (lead article, editor's pick, etc.). Distinct from category color pills — the publication speaks here, not the taxonomy.

Use for: editorial publications, content platforms with curated lead items, anywhere "the editors chose this" needs visual marking.

---

## What's NOT working

1. **No `prefers-reduced-motion` guard on the 4-effect hover** — users with motion sensitivity will get the full scale + overlay + icon-grow composite. Production must wrap the hover transitions in `@media (prefers-reduced-motion: no-preference)` or set `transition: none` under the reduce query.

2. **No SSR / SSG strategy** — the Supabase fetch is client-side, meaning the page renders empty, fetches, then re-renders. For a *blog index* (the use-case most likely to be indexed by search, the use-case where social-share unfurl matters most), this is **suboptimal**. The page should be SSG-built with a build-time Supabase fetch, or migrated to Astro / Next.js SSR.

3. **No keyboard / focus-visible support** — the hover composite is mouse-only as specified. Keyboard users tabbing through cards won't see the `+` icon or overlay. Production should add `.video-frame:focus-within` mirroring the `:hover` rules, plus `:focus-visible` styles on the wrapping `<a>` link.

4. **The 1.5px bracket border may render inconsistently** — on standard-DPI (96 DPI) displays, browsers may round 1.5px to 1px or 2px depending on the rendering engine. Production should consider 1px (universally crisp) or 2px (slightly heavier but consistent) for production reliability.

5. **No video poster fallback specified** — while the videos load, the frame shows the page background (`#fcfcfc`). A `poster` attribute pointing to a still-frame thumbnail (or the first frame of the video) would prevent the brief flash of empty space.

6. **No video preload strategy** — `preload="auto"` would force eager loading of all 4 videos on page paint, hammering bandwidth. `preload="metadata"` would load only metadata (size, duration, first frame) — appropriate for above-fold videos. Below-fold videos should ideally use lazy-load (`<video loading="lazy">` or IntersectionObserver-driven).

7. **No fallback for failed Supabase fetch** — if the Supabase query fails (network error, RLS misconfiguration, table missing), the page shows an empty grid with no message. Production needs a loading state, an error state ("Posts couldn't be loaded; refresh to try again"), and an empty state ("No posts yet — check back soon").

8. **The featured post's `min-height: 520px` is fixed regardless of content** — if a long description is provided, the right column will overflow or push the min-height. The featured card needs flex-grow handling, not just min-height.

9. **No archive / pagination affordance beyond "View all posts" CTA** — the page shows 4 posts. The "View all posts" CTA presumably links to an archive page. But there's no indication of *how many posts exist*, *what categories are most-populated*, *what's the publication's posting cadence*. A small "12 posts this month" or "Browse 47 posts by category" line would help.

10. **The Supabase `image_url` field is labeled image but holds video URLs** — schema-naming inconsistency. Should be `media_url` or `video_url`, or the schema should support both image and video posts with a `media_type` discriminator.

11. **No social-share preview metadata specified** — the spec doesn't include `og:image`, `og:title`, `twitter:card` etc. For a blog whose primary traffic source is likely social/search, the OG/Twitter cards are critical and missing.

12. **No dark mode** — every surface is white. For a *photography blog* whose readers often view in low-light environments (evening, mobile-in-bed), a dark variant would be appropriate. The white-only commitment is justifiable as *print-magazine fidelity* but trades off reader comfort.

13. **The "(c)" in "By August Renner (c)"** — likely a copyright marker, but unusual to include in a byline. Either a typo, a stylization choice, or a CMS-data quirk. Production should clarify and either remove or render correctly as `©` or "Copyright".

14. **The 4-effect hover may be performance-heavy on lower-end devices** — animating transform, opacity, and scale on multiple layers simultaneously, for 4 cards visible at once, with autoplay video underneath, can drop frames on entry-level laptops or older mobile devices. Production should measure on actual target devices.

15. **No empty state design** — if a category has no posts, or if the publication is brand-new and only has 1 post, the layout requires at least 4 posts (1 featured + 3 standard) to look correct. The IA needs graceful handling for 0, 1, 2, 3 posts before reaching the full 4.

---

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **L-shaped corner brackets framing media tiles** | Photo galleries, video grids, film publications | When "this is photographic/cinematic content" needs to be signaled instantly |
| **4-effect simultaneous hover (scale + overlay + icon + brackets)** | Clickable media tiles | When media-tile hover needs cinematic narrative gravitas |
| **70px `+` icon circle hover-reveal (0.7 → 1.0 scale)** | Photo gallery thumbnails | When "click to expand/view full" is the implied action |
| **Outfit + Inter editorial type pair** | Magazine-style publications, editorial blogs | When you want display character without SaaS-cool or techy-cool |
| **64px / -2.5px tracking magazine masthead** | Publication name displays | When the heading needs print-magazine display weight |
| **Proportional tracking scale (-2.5/-1.5/0/0 across 64/48/17/15)** | Multi-size display hierarchies | When optical tracking should scale inversely with size |
| **4-color magazine print category palette (wine/forest/rust/navy)** | Editorial taxonomies | When content needs color-coded categorical scanning |
| **Per-category color owned at post level (denormalized)** | CMS-driven blogs with taxonomy | When read-simplicity beats write-normalization |
| **2-col featured + 3-col secondary editorial layout** | Content indices with lead + supporting | When you need magazine-spread anatomy in a web grid |
| **`min-height + margin-top: auto` flex-bottom anchor** | Editorial copy columns | When title sits top, footer sits bottom, gap breathes |
| **Pure black "Must Read" editorial pill** | Curated content marking | When the publication's voice (not the taxonomy's voice) needs to mark a lead |
| **Capitalized category pills with denormalized color** | Tagged content systems | When taxonomy display is decorative, not navigational |
| **Supabase `type` field as layout-routing discriminator** | Single-table multi-treatment content | When you want 1 table to drive multiple visual layouts |
| **RLS public-read CMS pattern** | Small editorial sites | When you need CMS-like content without paying for a CMS |
| **Horizontal subtitle + CTA header split** | Editorial page headers | When subtitle and CTA need to share a row, not stack |
| **White-canvas no-brand-color publication** | Editorial sites where content owns the color | When the publication should be chromatically anonymous |
| **CloudFront video-as-photo paradigm (looped autoplay muted)** | Photography blogs, motion-photo galleries | When still photos would be too quiet but full video would be too loud |
| **`cubic-bezier(0.33, 1, 0.68, 1)` ease-out-cubic for cinematic hover** | Slow, considered media hovers | When hover motion should feel deliberate, not snappy |

---

## Open questions

1. **What's below the visible grid?** The page shows 4 posts (1 featured + 3 standard). Is "View all posts" a route to a paginated archive, an infinite-scroll continuation, or a different view (list vs grid)? The current scope ends at the 4-card row.

2. **Is the featured post fixed or rotating?** Does the publication manually toggle one post as `type='featured'`, or does the system auto-promote based on date / popularity / editorial schedule? The Supabase schema supports manual toggling; the IA doesn't clarify the workflow.

3. **What happens to videos on mobile data?** Auto-playing 4 looped videos on a 4G/5G connection is **bandwidth-aggressive**. Should mobile have a static-image fallback (using the video's first frame) with autoplay only on Wi-Fi / desktop?

4. **What's the click-through destination?** Each card needs to be a clickable link. The spec says "click to expand" via the `+` icon, but doesn't specify the destination — is it a modal, a route to `/blog/[slug]`, an external link? Without this, the design is *presentation-only*.

5. **Why CloudFront videos dated 20260506-20260508?** These videos were produced 2-3 weeks before this batch's capture. Are they bespoke for this blog, or pulled from a shared motionsites library? If shared, the same videos may appear in other batch designs — which would weaken the photographic-authenticity story.

6. **What's the photographer's actual name / brand?** The byline "August Renner (c)" suggests a real-or-fictional photographer, but there's no logo, no avatar, no `/about` link. The publication's first-person voice implies a singular author, but the design doesn't surface them.

7. **What's the dark-mode story?** The page is pure white. Is dark mode in scope for a future iteration, or is *print-fidelity-white* the brand commitment?

8. **Are the category colors fixed publication-wide, or per-post overridable?** The schema stores `category_color` per row, suggesting it's overridable. But if every "Gear" post must always be wine `#7d1a4a`, the per-post storage is **invitation to inconsistency**. A categories table with `(category_id, color)` would normalize this — at the cost of an extra query / join.

9. **How does the layout handle long titles?** A 64-character card title would wrap to 2-3 lines, pushing the category badge down. Does the design enforce a title length? Truncate with ellipsis? Allow wrap?

10. **Where do the dimensions for `min-height: 520px` and `gap: 25px` come from?** Neither is on the foundations' 4px or 8px grid (520 is divisible by 8 — fine; 25 is not — borderline). Is the spec deliberate, or unconcerned with grid-snap?

11. **What's the loading state during the Supabase fetch?** Skeleton cards? A spinner? A blank grid? The spec doesn't specify; production needs to fill this gap.

12. **What's the accessibility plan?** No `aria-label`, no `alt`-equivalent, no `prefers-reduced-motion`, no keyboard-focus styles. For a public blog index, these are not optional.

13. **Are the videos all from the same photographer?** If yes, they should match in style/exposure/grading. If no (i.e., stock-pulled CloudFront samples), the "personal photography journey" voice rings hollow.

14. **Is the publication monetized?** No ads, no sponsorships, no newsletter signup, no membership pitch. For a personal photography blog, this is *appropriately minimal*. For a professional editorial publication, this is *commercially incomplete*.

---

## Cross-references to other batch designs

- **First photography / editorial-content vertical in the batch.** Prior verticals have been: SaaS (Convix #48), AI agents (Stellar.ai #46), DeFi (Halo #44), enterprise software (Nexora #40), Web3 (Foundation #30), 3D-creator-tools (Jack #7), and various marketing landings. Behind the Lens **opens the editorial-content category**.
- **Outfit + Inter type pair** — shared with Foundation (#30). Foundation used Outfit for a Web3 brand wanting *not-Web3* signaling; Behind the Lens uses Outfit for a photography blog wanting *print-magazine* signaling. Same face, two different rationales.
- **Per-content-item color system** — first in the batch. Prior designs commit to a single brand color (#ef4d23 for Convix, #0a1b33 for Foundation, etc.). Behind the Lens is the first where **each piece of content owns its color** rather than the brand owning a color.
- **White-canvas no-card-on-mat layout** — counter to RIVR (#24), Foundation (#30), Halo (#44), Convix (#48), all of which use the card-on-mat outer paradigm. Behind the Lens **is the page, not a held card**.
- **CloudFront video sourcing** — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/` — same provider as Halo (#44), Stellar.ai (#46), Convix (#48), Foundation (#30). Confirms motionsites template lineage across the batch.
- **4-effect simultaneous hover** — most ambitious hover composite in the batch. Prior designs have at most 2-effect hovers (scale + shadow, or scale + color shift). Behind the Lens **triples down** with scale + overlay + icon-reveal + persistent brackets.
- **Supabase as content layer (first explicit usage)** — Aura (#22) included Supabase but for session/auth only. Behind the Lens is **the first batch design with Supabase driving the rendered content** via a public RLS-protected blog_posts table.
- **L-shaped corner brackets** — first occurrence in the batch. The bracket-as-photographic-frame is **a new signature pattern**, available for future photo/video grid designs.
- **`cubic-bezier(0.33, 1, 0.68, 1)` easing** — new easing curve for the batch (foundations canonical `cubic-bezier(0.16, 1, 0.3, 1)`). Behind the Lens uses a *slower-arriving* ease-out-cubic that feels more cinematic, less snappy.
- **Magazine-print color palette (wine/forest/rust/navy)** — new color family for the batch. Prior batch palettes have been bright (Convix orange, Halo stablecoin colors), tech-cool (Foundation editorial blacks), or warm-neutral (Foundation cream). The CMYK-print palette is **a new entrant**.

---
*Analyzer: design-analyzer (max-depth)*
