# Design #39 — Xero (Icon Pipeline with Beam Animation)

**Batch position:** 39 of 55
**Component scope:** Full landing hero — nav + dark rounded hero card with multi-stop gradient arc, animated three-node icon pipeline, gradient headline + sub + CTA, monochrome 5-brand logo strip
**Stack:** React + TypeScript + Vite + plain CSS in a global stylesheet (no Tailwind for the hero — counter-pattern in this batch)
**Single typeface:** Inter (Google Fonts, weights 300 / 400 / 500 / 600 / 700 / 800)
**Brand colors:** `#b04090` (pink-magenta) + `#c8a0e0` (lavender) on `#0a0a0f` (deep near-black) canvas
**The point:** A dark hero whose entire visual identity is concentrated in a **single sophisticated radial gradient arc at the top of the card**, beneath which a three-node icon pipeline runs a continuous **3.4-second beam animation** powered by an `rAF` state machine that mutates both an SVG `path d=` and a `linearGradient`'s `x1`/`x2`. The composition reads as "encryption-grade trust" through three deliberate craft moves: extreme gradient stop tuning (15 stops), neumorphic node extrusion (4-layer shadow), and direction-aware node glows.

---

## First impression

The page loads true near-black (`#0a0a0f`). A thin top nav with three center links and two pill buttons sits flush against the top. Just below, a rounded hero card (`border-radius: 20px`) extends to `max-width: 1600px`. At the top of the card, a luminous arc fades from the surrounding darkness through deep pink, then magenta, then a soft white halo — like the rim-lit edge of a planet seen from orbit. Underneath the arc, a faint 40px crosshatch grid appears *only inside* the bright region (the mask-image fades it where the gradient lives), giving the arc a "structural" feel without polluting the whole card with grid.

Below the gradient, a horizontal three-node pipeline materializes: a Lucide stacked-layers icon on the left, a 64×64 round center "X" node, a Lucide shield-check on the right, connected by 1px-tall gradient lines. Within a beat, an animated beam begins — a magenta-to-white-to-lavender highlight slides along the SVG path from the left node, into the center; on arrival a pink **splash** scales and fades out from `0.4` to `1.4`; the beam restarts toward the right node, lighting it with a purple side-glow; then 1 second of idle, and the cycle repeats. The total loop is **3.4 seconds** (800 + 800 + 800 + 1000 ms across four phases: `p1` / `splash` / `p2` / `idle`).

Beneath the pipeline, a two-line headline runs in Inter Light (`font-weight: 300`): line one in plain white ("The simple way"), line two in a **white-to-purple gradient text effect** ("encryption your data") — same trick as the arc above, applied at headline scale. A small sub-line, a white pill CTA, then a row of five hand-drawn brand logos in monochrome white-on-dark (Expedia, asana, zenefits, HubSpot, loom) closes the composition.

This design's nearest cousin in the batch is **DesignPro (#38)** — same impulse of "let one continuous animation carry the entire visual signal" — but where DesignPro chose a `backgroundPosition` shine on a single word, Xero chose an `rAF` state machine driving an SVG path morph plus a `linearGradient` translation, layered behind a structural radial gradient. Where DesignPro restrained itself to monochrome-plus-one-accent, Xero leans into a **gradient identity**: pink/magenta/lavender on near-black, with the gradient arc as the brand's *signature*, not its accent.

The third impression is the **discipline of the gradient stops**. There are 15 stops on the primary radial gradient. They are not linear interpolation. They are not OKLCH (the brief writes them as `rgba`). Each one is *hand-tuned* — opacity ramps from `0.03` → `0.08` → `0.16` → `0.28` → `0.40` → `0.52` → `0.64` → `0.74` → `0.82` → `0.92` → `0.88` → `0.92` → `0.98` → solid white. The progression is non-monotonic on opacity (note the dip from `0.92` → `0.88` at the magenta-to-pink handoff) precisely because the author was tuning *perceived* brightness, not mathematical opacity. That kind of stop-curve sculpting is the single most sophisticated gradient construction in the batch.

---

## Layout

The page is a single vertical column, three blocks tall.

**Body shell:**
```css
display: flex;
flex-direction: column;
align-items: center;
padding: 14px;
font-family: 'Inter', sans-serif;
background: #0a0a0f;
```

A 14px gutter all around the viewport — small enough that the hero card visually fills the screen, but large enough to read as a *card on a page* rather than a *full-bleed section*. This is the same compositional choice as Linear's home hero (rounded card, not full-bleed) — it tells the visitor: "the dark canvas is the page; the hero is a presented object."

**Three blocks, stacked centered:**

1. `<nav>` — top bar, not actually sticky, just at top
2. `<section class="hero-card">` — rounded `border-radius: 20px`, the full visual centerpiece
3. `<div class="brands">` — 5 monochrome logos in a flex row

**Hero card outer:**
- `max-width: 1600px` (wider than typical SaaS — feels editorial, almost cinematic)
- `border-radius: 20px` — large enough to register as "soft card," small enough to feel disciplined
- `border: 1px solid rgba(255,255,255,0.07)` — barely-there hairline; without it the card would lose its silhouette against the page bg
- `overflow: hidden` (critical for the gradient arc clipping)
- `background: #0d0b12` — *very slightly* warmer/purpler than the page bg `#0a0a0f`, creating a subtle 2-step elevation
- `padding: 80px 40px 70px` — generous top, generous bottom, tight horizontal
- `min-height: 640px` — guarantees the hero feels substantial on tall viewports
- `display: flex; flex-direction: column; align-items: center; text-align: center;`

The 80/70 vertical asymmetry (top heavier than bottom) is deliberate: it gives the gradient arc room to breathe at the top of the card while keeping the brand row close to the CTA below.

**Z-index stack (load-bearing):**

| z | layer |
|---|---|
| 0 | `::before` gradient arc + `.hero-grid` overlay |
| 1 | `.icon-pipeline` container, `.hero-content` text block |
| 2 | beam SVG, `.splash` element |
| 3 | all `.icon-node` elements |
| 4 | node side-light `::before` glows |
| 1000–1001 | mobile nav overlay + toggle |

Six stacking tiers across a single hero. This is more layered than most designs in the batch (DesignPro uses two: video + content). The reason is the **splash + beam + node** choreography needs the splash *in front of* the beam (so it visually "punches through"), the beam *behind* the nodes (so it terminates at the node edge), and the side-light glows *on top of the nodes* (so they appear to emit from the node surface). Every z-index value is earning its place.

**Navbar:**

A 3-column grid: `grid-template-columns: 1fr auto 1fr`. Logo left, links centered, actions right. The `.nav-menu` wrapper uses `display: contents` on desktop so the `<ul>` and the actions become *direct grid children* of the nav grid — a clean way to keep the markup semantically grouped (toggle + menu) while flattening it for layout. On mobile (≤ 768px) the grid is abandoned and `display: contents` is removed (the nav becomes a flex container with the menu absolutely positioned for the slide-in overlay).

**Pipeline container** (`.icon-pipeline`):
- `position: relative; display: flex; align-items: center; justify-content: center`
- `max-width: 700px; margin-bottom: 52px; z-index: 1`

700px is the container — narrow relative to the 1600px card. That deliberate width-contrast makes the pipeline read as a *focused object* inside the wide card rather than a banner-spanning element. The 52px bottom margin separates the pipeline from the headline below; not enough that the headline feels disconnected, not so little that they crowd.

**Responsive breakpoints:**
- ≤ 860px: pipeline gap 0; `.pipeline-line` 80px; bottom margin 40px (tightens horizontally)
- ≤ 768px: mobile hamburger; nodes 38×38 (down from 46×46); center 52×52 (down from 64×64); card padding `60px 20px 60px`
- ≤ 480px: hero-card border-radius 16px (down from 20px); brands gap 24px (down from 64px)

The proportional shrink across breakpoints is consistent: nodes ~82% on mobile, center ~81% on mobile, gaps ~62% at small mobile, border-radius 80%. The author scaled by a single ratio, then snapped to clean pixel values.

---

## Typography

**Single typeface: Inter, six weights loaded.** All UI text — nav, headline, sub, CTA, brand strip — uses Inter. No mono. No display serif. The six-weight payload (300 / 400 / 500 / 600 / 700 / 800) is heavy — most sites get away with three. The brief specifies it because:
- `300` — headline line 1 (the airy, restrained promise)
- `400` — headline line 2 strong (the gradient-text line)
- `500` — nav login button, nav links
- `600` — CTA, nav signup, brand-name wordmarks
- `700` — nav logo
- `800` — reserved (likely used in the brand SVG strip or reserved for emphasis elsewhere)

**Headline structure:**

```html
<h1 class="hero-heading">
  The simple way
  <strong>encryption your data</strong>
</h1>
```

- `.hero-heading`: `font-size: clamp(2.4rem, 5.5vw, 4rem)` → roughly **38px mobile → 64px desktop**
- `font-weight: 300` (Light!) for the outer h1
- `line-height: 1.1`
- `letter-spacing: -0.02em`

A `font-weight: 300` (Inter Light) headline at 64px is a *very deliberate restraint signal*. From the typography foundation: *"Display weight: 500–600 default for impact, 700+ for aggressive."* Xero goes below the floor — `300`. The justification is structural: the gradient arc above is doing the *announcing*; the headline doesn't need to shout. Light Inter at 64px reads as **calm, technical, premium** — exactly the tone an encryption product wants.

**`.hero-heading strong`** is the second line:
- `display: block` (forces a line break; visually stacks the two lines)
- `font-weight: 400` (Regular — one step heavier than line 1)
- `margin-top: 4px`
- `background: linear-gradient(to right, #ffffff, #a98597); -webkit-background-clip: text; -webkit-text-fill-color: transparent;`

The +4px margin-top is an *optical* nudge — the two lines would touch at line-height 1.1 without it, and the gradient line needs a tiny breathing gap to register as its own object. The weight-up from `300` to `400` is one step, just enough to signal "this line is the emphasis," not so much that it fights line 1.

The **white-to-purple gradient text** (`#ffffff → #a98597`) is the same gradient identity as the arc above. `#a98597` is a desaturated dusty mauve — *not* the same magenta as the arc (`#b04090`). The choice is deliberate: a saturated magenta text-fill at 64px would look like a brand mark, not body type. The desaturated mauve reads as "premium chrome text" — closer to Apple's gradient headline treatments than Stripe's brand-color text.

**Sub:** `.hero-sub` at 0.9rem (14.4px), `rgba(255,255,255,0.4)`, `max-width: 440px`, `margin: 0 auto 36px`. **40% opacity** is the design's body color — below the typical 60–80% but consistent with the "light" identity of the headline above. The 440px max-width keeps the sub to roughly 50–55 characters per line — well inside the readable 60–70ch range.

The sub uses an explicit `<br>` between the two lines: "Fully managed data encrypting service and annotation <br> platform for teams of all industries." Hand-broken line length — the author wanted the line break to land between "annotation" and "platform" rather than at a viewport-determined point. A small craft tell.

**Nav links:**
- `font-size: 0.85rem` (13.6px)
- Color `var(--text-muted)` = `#8888a8` (a cool gray-purple)
- `gap: 32px`
- Hover transitions to `var(--text)` = `#f0f0f5` over 0.2s

The muted color `#8888a8` is *purpler than typical neutral gray* — picking up a hint of the brand palette. This is a quiet but consistent move: every "neutral" on the page leans slightly toward the brand hue (the card bg `#0d0b12` is purpler than the page bg `#0a0a0f`; the muted text `#8888a8` is purpler than a true gray `#888888`). The page reads as monochrome at a glance but is *tinted-monochrome* on inspection.

**CTA pill (`.btn-cta`):** white background, black text (`#0a0a0f` — matching the page bg, *not* pure black, so the CTA bg-bleeds aesthetically), `padding: 12px 32px`, `border-radius: 999px`, `font-weight: 600`. Hover: `opacity: 0.9; translateY(-1px)`. The 1px lift is a tiny detail — most CTAs use 2–4px. 1px is restrained, the same calmness as the `font-weight: 300` headline.

---

## Color

**Palette (CSS custom properties on `:root`):**

| Token | Value | Purpose |
|---|---|---|
| `--bg` | `#0a0a0f` | Page canvas (true near-black with a purple tint) |
| `--surface` | `#111118` | Surface (used in nav, etc.) |
| `--text` | `#f0f0f5` | Foreground — near-white with cool tint |
| `--text-muted` | `#8888a8` | Body / nav muted — gray with purple lean |
| `--accent` | `#c8a0e0` | Lavender — secondary accent (used in beam gradient) |
| `--accent-pink` | `#b04090` | Magenta — primary brand color (used in arc + beam) |
| `--border` | `rgba(255, 255, 255, 0.08)` | Hairlines |

Every neutral leans purple: bg `#0a0a0f` (vs pure `#0a0a0a`), card bg `#0d0b12`, text `#f0f0f5` (vs pure `#fafafa`), muted `#8888a8` (vs gray `#888888`). This is a **tinted monochrome** — discipline of monochrome-plus-one but with the neutrals themselves quietly carrying brand DNA.

### The signature: 15-stop radial gradient arc

This is the single most sophisticated gradient construction in the batch. The `::before` of `.hero-card`:

```css
background:
  radial-gradient(circle at 50% -70%,
    transparent 60%,
    rgba(176,48,136,0.03) 63%,
    rgba(176,48,136,0.08) 65%,
    rgba(176,48,136,0.16) 67%,
    rgba(176,48,136,0.28) 69%,
    rgba(176,48,136,0.40) 71%,
    rgba(176,48,136,0.52) 73%,
    rgba(176,48,136,0.64) 75%,
    rgba(176,48,136,0.74) 77%,
    rgba(176,48,136,0.82) 79%,
    rgba(210,70,175,0.92) 85%,
    rgba(240,110,210,0.88) 87%,
    rgba(255,205,250,0.92) 91%,
    rgba(255,240,255,0.98) 93%,
    #ffffff 95%),
  radial-gradient(circle at 50% 35%, rgba(120,40,180,0.08) 0%, transparent 50%);
```

**Why this is exceptional:**

1. **Center positioned `at 50% -70%`** — the gradient origin is *above* the card. The visible arc on the card is the *outer rim* of a much larger conceptual circle. This is why the bright band reads as a *grazing rim-light* rather than a centered spotlight. The 70% offset gives the arc an almost-flat curvature on the card, like the horizon line on a planet.

2. **Stop spacing is non-uniform.** Stops at 60, 63, 65, 67, 69, 71, 73, 75, 77, 79, then jump to 85, 87, 91, 93, 95. The **dense band 60→79** (2% increments) handles the slow build from black to deep magenta. Then a **gap 79→85** lets the saturation/hue *shift* without changing opacity dramatically. Then **tight stops 85→95** (2–4% increments) handle the magenta→pink→white→solid-white peak. Variable density = controlled rate-of-change, which is impossible with CSS linear/conic gradients.

3. **Opacity curve has a deliberate dip.** From `0.92` (85%) → `0.88` (87%) → `0.92` (91%) → `0.98` (93%) → `1.0` (95%). The 87% stop drops *back down* in opacity. This is the perceptual move: at the magenta-to-pink hue handoff (`#b04090` → `(210,70,175)` → `(240,110,210)`), the human eye perceives the lighter-hue stop as *brighter even at lower opacity*, so the author compensated by dropping opacity at that stop to keep perceived brightness on a smooth curve. This is the same trick painters use when transitioning between hues — drop value at the transition, restore on the way up. RGB-linear opacity ramps cannot do this; OKLCH gradients struggle with it. Manual stop sculpting is the only tool that works.

4. **Hue progression:** `#b04090` (magenta, repeated through 0.03→0.82 opacity) → `rgb(210,70,175)` (lighter magenta) → `rgb(240,110,210)` (pink) → `rgb(255,205,250)` (light pink) → `rgb(255,240,255)` (off-white) → `#ffffff`. The hue rotates *toward warmth* as it brightens (magenta → pink → off-white) rather than going through gray. This is the same path Apple uses on iOS notification glows.

5. **Second gradient layer.** Underneath, a centered radial `circle at 50% 35%` with `rgba(120,40,180,0.08)` at 0% fading to transparent at 50%. This is a *purple body glow* — barely visible (8% opacity) but it tints the entire central reading area of the card with a soft purple. Without it, the area below the arc would feel flat; with it, the whole card feels lit from above.

### The crosshatch grid

```css
.hero-grid {
  background-image:
    linear-gradient(rgba(255,255,255,0.07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.07) 1px, transparent 1px);
  background-size: 40px 40px;
  mask-image: radial-gradient(circle at 50% -70%, transparent 60%, black 78%);
}
```

A 40px crosshatch at 7% white opacity, **masked by the same gradient geometry** as the arc — transparent up to 60% (where the arc begins), opaque from 78% (the bright band). The grid is *only visible inside the arc*. This is the single craft move that lifts the gradient from "pretty rim-light" to "structural identity." Without the grid, the arc would feel like atmosphere. With the grid, the arc reads as a *measured architectural element* — like the surface of a sphere with a wireframe overlay.

The 40px grid spacing is also visible (just barely) on the crosshatch pattern. 40px aligns with the 80px top padding of the card (80 = 2 × 40), so the grid lines coincide with the padding edges. Snap-to-grid at a structural level.

### The accent system

- `--accent` `#c8a0e0` — lavender. Used in the beam gradient's right half (after the white peak).
- `--accent-pink` `#b04090` — magenta. Used in the gradient arc, the beam gradient's left half, and the splash.

**Why two accents.** The beam needs to read as *directional*. If the beam were a single-color gradient, the eye wouldn't easily tell which direction it was flowing. By making the left side magenta and the right side lavender (with white peak in the middle), the beam encodes its **direction of travel** in its color — left node "emits" magenta, right node "receives" lavender. This is the same trick aircraft navigation lights use (red/green port/starboard).

The side-light glows reinforce this: the **left node glows on its right side** (toward the beam) in a near-white color `rgba(200,200,200,0.45)`, and the **right node glows on its left side** in purple `rgba(200,100,255,0.5)`. Direction is encoded *redundantly* in color, position, and timing.

---

## The beam animation

**Why this is the centerpiece.** The 3.4-second beam animation is the design's *only* animation but it's choreographed across multiple coordinated mutations:

1. SVG path `d` recomputed on mount + every resize (responsive to actual node positions).
2. SVG `linearGradient` `x1` and `x2` mutated per frame to slide the bright window along the beam.
3. `.active` class toggled on side nodes at specific percentages.
4. `.animate` class toggled on `.splash` to trigger the CSS keyframe.
5. `opacity` on the two beam paths toggled during the `splash` phase to hide the beam.

All driven from one `requestAnimationFrame` loop with a `lastStateChange` timestamp + a `state` enum.

**The state machine (timings load-bearing):**

| Phase | Duration | Beam state | Node state |
|---|---|---|---|
| **p1** | 800 ms | `p` 0 → 0.5 (gradient slides left → middle) | `node-stack` gets `.active` while `p < 0.4`, removed after |
| **splash** | 800 ms | beam paths set to `opacity: 0`; `.splash` gets `.animate` | (no side node) |
| **p2** | 800 ms | beam paths back to `opacity: 1`; `p` 0.5 → 1.0 | `node-shield` gets `.active` while `p > 0.6` |
| **idle** | 1000 ms | wait | none |

**Total: 3400 ms. Loop infinitely.**

Why those exact timings? From the motion foundation: *"Duration: 150–400ms for UI, longer for narrative."* The beam phases at 800ms each are firmly in **narrative motion** territory. 800ms is slow enough for the eye to track the beam's travel across the pipeline (a meaningful distance, given the 700px container), and short enough that the next phase begins before attention drifts. The 1000ms idle at the end is *critical*: without it, the loop would feel relentless. With it, the loop feels like a *deliberate breath* between cycles — the same reason heart rates have a refractory period.

**Why `userSpaceOnUse` on the linearGradient.** The brief specifies `gradientUnits="userSpaceOnUse"` — this means `x1`/`x2` are in absolute SVG coordinates, not normalized 0–1 to the stroked path's bounding box. With `userSpaceOnUse`, the author can slide the gradient *along the actual pipeline path* in pixel units, independent of how the path bends. Without it, the gradient would always span the bounding box of the path, which would distort the bright window during the diagonal segments.

**Path recompute on resize.** The mount and resize handlers measure all four `getBoundingClientRect()` values (pipeline container + 3 nodes), compute startX/startY/midX/midY/endX/endY relative to the pipeline container, and assemble a 3-point polyline: `M startX,startY L midX,midY L endX,endY`. The `L` (lineTo) operations mean this is a sharp two-segment polyline, not a curve. The fact that the beam doesn't *visibly* bend at the center node is because the center node is roughly co-linear with the side nodes — but the `L` is there to make the beam follow the path even if a future responsive breakpoint pushed the center up or down.

**Glow path + core path.** Two `<path>` elements with the same `d`. One has `stroke-width="2"` + `filter="url(#glow)"` + `opacity: 0.6`. The other has `stroke-width="0.8"` (no filter, full opacity). This is the standard two-layer trick: the wide-filtered stroke gives the beam its surrounding bloom, the thin sharp stroke gives the beam its definition. From the color foundation, this is the SVG analog of CSS `box-shadow` plus border — *atmosphere plus contour*.

**The splash.**

```css
@keyframes splash-anim {
  0%   { transform: scale(0.4); opacity: 0.8; }
  40%  { opacity: 0.6; }
  100% { transform: scale(1.4); opacity: 0; }
}
```

Triggered by adding `.animate` (0.8s ease-out forwards). The keyframe is 3 stops: starts at scale 0.4 / opacity 0.8, holds opacity at 0.6 through 40% of the duration (so the splash is *visible* through the first 40% before starting to fade), then scales to 1.4 and fades to 0 by the end. The 0.4 → 1.4 scale is a 3.5x growth — large enough to read as "burst," small enough to fit within the 100×100 absolutely-positioned container without clipping.

The splash is a **radial gradient itself**: `radial-gradient(circle, rgba(255,77,200,0.6) 0%, transparent 70%)`. Pink at center, transparent at 70%. Mirrors the arc's color identity: magenta-pink-to-transparent.

---

## The neumorphic nodes

```css
.icon-node {
  background: #1a1a24;
  box-shadow:
    6px 6px 12px rgba(0,0,0,0.4),       /* outer dark — bottom-right shadow */
    -4px -4px 10px rgba(255,255,255,0.03), /* outer light — top-left highlight */
    inset 1px 1px 1px rgba(255,255,255,0.05), /* inner light — top-left bevel */
    inset 4px 4px 8px rgba(0,0,0,0.4);  /* inner dark — bottom-right interior shadow */
}
```

**Four-layer shadow stack.** This is textbook neumorphism, executed with the right opacity values for a dark surface:

1. `6px 6px 12px rgba(0,0,0,0.4)` — outer dark drop-shadow, bottom-right. Lifts the node from the surrounding card.
2. `-4px -4px 10px rgba(255,255,255,0.03)` — outer light highlight, top-left. **3% white opacity** is the right value for a near-black surface (5% would already look bright). Suggests the node catches a soft top-left light.
3. `inset 1px 1px 1px rgba(255,255,255,0.05)` — 1px inset highlight along the top-left edge. Defines the node's *edge*, not its surface — like a bevel rim.
4. `inset 4px 4px 8px rgba(0,0,0,0.4)` — inner shadow from top-left, suggesting the node is *concave* / depressed from the top-left interior. Combined with #1, this creates a "puffed sphere" effect — the node appears extruded from the card surface and lit from above-left.

**Why this works on dark surfaces.** Most neumorphism fails on dark surfaces because authors use the same opacity values as on light surfaces — light-surface neumorphism uses `0.7+` opacity highlights, which on dark surfaces blow out to white halos. Xero uses `0.03` and `0.05` whites, which on a `#1a1a24` background register as subtle and warm rather than glaring. The dark shadows stay at `0.4` because dark-on-dark needs more punch to register.

**The dotted outer ring** via `::after`:

```css
.icon-node::after {
  content: '';
  position: absolute;
  inset: -7px;
  border: 1px dotted #1a1a24;
  border-radius: 50%;
}
```

A 1px dotted ring 7px outside the node, in the *same color* as the node background. Why visible at all? Because the dotted pattern breaks against the gradient/grid behind it, creating a faint outline ghost. On the dark card surface, this ring reads as a **decorative orbital ring** — like the orbit indicator on a planet diagram. The 7px offset is small enough that the ring reads as "attached to the node" rather than "floating around it." And critically, because the ring color matches the node, it's *not visible* against the node itself — only visible against the surrounding card. This is a one-shadow-line orbital, accomplished without an extra element.

**Direction-aware side glows:**

```css
.node-light-right::before {
  background: radial-gradient(circle at right, rgba(200,200,200,0.45) 0%, transparent 70%);
  opacity: 0;
  transition: opacity 300ms;
}
.node-light-right.active::before {
  opacity: 1;
}
```

The left node's glow comes from its right side (toward the beam destination), in near-white. The right node's glow comes from its left side (toward the beam origin), in purple. The 300ms transition on `opacity` means each node *fades in* its glow when the beam arrives — at 300ms it's gentle enough to read as *being lit* rather than *flashing*.

---

## The brand strip

Five hand-drawn brand logos: **Expedia / asana / zenefits / HubSpot / loom** — each as inline SVG + text. Not a logo library, not stock images, not iconfonts. Hand-built per brand. The strip uses `gap: 64px` desktop, `padding: 32px 24px 10px`, `flex-wrap: wrap; justify-content: center`. The 10px bottom padding is intentional — keeps the brand strip from feeling tacked-on by hugging it close to the page bottom.

**Why hand-built.** A logo library like SVGL or Worldvectorlogo would give cleaner geometry, but those logos are *full brand marks* (often colored). The brief wants a **monochrome white-on-dark** treatment that reads as "we work with these brands" without competing with the hero's color identity. Recoloring colored SVGs to white is fragile (gradients, masks, multi-color details break). Re-drawing the logos to be inherently monochrome is one-time labor that guarantees pixel-perfect monochrome forever. This is the same calculation Stripe and Linear make for their customer-logo rows.

---

## What separates this from generic

1. **15 hand-tuned gradient stops** with non-monotonic opacity curve. Generic gradient hero uses 3-5 stops. Premium uses 7-10. Xero uses 15, including a deliberate opacity dip to compensate for perceptual brightness at hue transitions.

2. **Mask-bounded crosshatch** — the grid only lives where the gradient lives. Most "grid overlay" sites apply the grid to the whole hero. Constraining it to the gradient zone makes the grid feel *structural* (part of the arc) rather than *decorative* (overlay everywhere).

3. **rAF state machine driving two different SVG mutations** (path `d` AND gradient `x1/x2`). Generic beam animations use a CSS `@keyframes` on `stroke-dashoffset`. Xero's choice means the bright window slides along the path *regardless of path shape*, and the state machine enables coordinated multi-element choreography (beam + splash + node lights) that a single CSS animation cannot express.

4. **Four-layer neumorphic shadow with dark-surface-tuned opacities.** Most neumorphism implementations use light-surface defaults that blow out on dark backgrounds. Xero uses `0.03 / 0.05 / 0.4 / 0.4` for the four layers — perception-tuned for dark.

5. **Direction-aware side lights** with hue encoding (white on left, purple on right) that reinforce beam travel direction redundantly with color, position, and timing.

6. **Tinted-monochrome neutrals.** Every "gray" leans purple: page bg `#0a0a0f`, card bg `#0d0b12`, text `#f0f0f5`, muted `#8888a8`. Reads as monochrome at a glance, carries brand DNA on inspection.

7. **Light-weight headline at display scale.** `font-weight: 300` at 64px is a deliberate restraint move — counter to most marketing sites that go medium-bold at hero scale. Works because the gradient arc above is already announcing the brand.

8. **`display: contents` on `.nav-menu`** — the markup stays semantically grouped (toggle + menu sibling) while the layout treats menu's children as direct grid children. Clean trick for responsive nav patterns.

9. **No Tailwind for the hero.** Most of the batch leans heavily on Tailwind utility classes. Xero writes plain CSS in a global stylesheet — necessary because the gradient, mask, neumorphic shadows, and state-driven classes are friendlier in cascade-style CSS than utility-class soup.

10. **3.4s total loop with 1s idle.** Not 3s, not 4s — 3.4s with an explicit 1000ms idle. The idle is the breath that prevents the loop from feeling mechanical.

---

## Anti-patterns this design avoids

- Linear-interpolation 3-stop gradient that creates a muddy middle (uses 15 stops with hand-tuned curve)
- Grid overlay everywhere (masks the grid to the gradient zone only)
- Spinning beam on a `stroke-dashoffset` keyframe (uses path + gradient state machine for richer choreography)
- Neumorphism with light-surface opacities on a dark surface (tunes opacities for the dark canvas)
- Bold headlines at display scale (uses `font-weight: 300` to let the gradient be the announcement)
- Cold/neutral grays that conflict with brand color (tints every neutral toward the brand purple)
- Static logo strip from a third-party library (hand-builds 5 SVGs for guaranteed monochrome)
- Endless infinite-loop animation (inserts a 1000ms idle as a deliberate breath)

---

## Replication checklist

- [ ] Inter font, weights 300–800 self-hosted
- [ ] CSS custom properties on `:root` for all 7 brand tokens
- [ ] `::before` on `.hero-card` with all 15 gradient stops in the exact order
- [ ] Secondary radial gradient layer at `50% 35%` for body glow
- [ ] `.hero-grid` overlay with crosshatch + mask-image clipping to gradient zone
- [ ] SVG `linearGradient` with `gradientUnits="userSpaceOnUse"` and 5 color stops
- [ ] Two beam paths (glow + core) with shared `d`, separate stroke-width and filter
- [ ] rAF state machine with 4 phases at 800/800/800/1000 ms
- [ ] Path recompute on mount AND on window resize
- [ ] `.active` class toggle on side nodes at correct percentages (0.4, 0.6)
- [ ] `.animate` class toggle on `.splash` with `splash-anim` keyframe
- [ ] Beam path opacity toggle during splash phase
- [ ] 4-layer neumorphic box-shadow on `.icon-node` (with correct opacity values for dark surface)
- [ ] `::after` dotted ring at `inset: -7px` in node-bg color
- [ ] Direction-aware `::before` glow on `.node-light-right` and `.node-light-left`
- [ ] 300ms `transition: opacity` on side glows
- [ ] `display: contents` on `.nav-menu` for desktop grid flatten
- [ ] Hamburger animation: two spans rotating to form X via translateY + rotate
- [ ] `prefers-reduced-motion` fallback — beam should still indicate state transitions without animating (e.g., static colored beam, or class-based on/off cycling at 3.4s intervals)
- [ ] All 3 responsive breakpoints: 860 / 768 / 480
