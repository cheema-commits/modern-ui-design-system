# Design #45 — Taskly (Light-Theme Liquid Glass with Hue-Rotated Orb)

**Source:** User paste, batch 1, item 45 of 55 (originally numbered #48b — second half of mashed entry)
**Captured:** 2026-05-29
**Category:** Task-management SaaS landing — light-theme liquid glass with repurposed video orb
**Spec ref:** `knowledge/designs/_staging/45-taskly-glassy-orb.md`
**One-line essence:** A pure-white hero where a third-party purple WEBM orb is alchemized into an electric-blue brand asset through `hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)`, blended via `mix-blend-screen`, with a "Strong Liquid Glass" navbar tuned specifically for the white background.

---

## First impression

Taskly opens with what looks impossible: a fully transparent purple glass orb rendered as electric brand-blue against pure white, glowing as if back-lit by atmospheric `#60B1FF`/`#319AFF` blurred ellipses in the upper-left. The trick is two stacked filters — `mix-blend-screen` to drop the WEBM's black background through the white canvas, then a `hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)` filter chain to rotate the source's purple chroma into a saturated electric blue that matches the CTA's `rgba(0,132,255,0.8)`. The asset was never authored for Taskly — it's borrowed from `future.co/images/homepage/glassy-orb/orb-purple.webm` — but after the filter alchemy you'd never know.

The navbar sits sticky at `top-[30px]`, centered, `w-fit`, with `backdrop-blur-[50px]` (not the usual 4–12px), `rgba(255,255,255,0.3)` fill, `rounded-[16px]`, a `1px solid rgba(0,0,0,0.1)` outer stroke, and an `inset 0px 4px 4px 0px rgba(255,255,255,0.25)` inner highlight that creates a "light-from-above" material physics. This is **Liquid Glass tuned for a white background** — the inverse of the standard "glass on dark gradient" recipe. Where most glassmorphism falls apart on a flat white page (foundations doctrine: "glass on a flat white background — pointless"), Taskly redeems it by making the *blur radius itself* (50px) so wide that the glass picks up the blurred ellipses behind it and refracts them, then reinforcing the surface with the inner highlight + 0.1-alpha black stroke so the material has weight even where there's nothing colorful behind it.

The headline — "Work smarter, achieve faster" set in **Fustat** at 75px, `-2px` tracking, `1.05` line-height — anchors the left column at maximum confidence. Fustat appeared previously in Logoipsum #42, marking its **second appearance in the batch** and signaling a small emerging trend in modern open-source display sans (Fustat is a free Egyptian-designed humanist Latin/Arabic family that reads similar to Söhne but with more pronounced humanist warmth). The whole hero composition is a dual-column hero of the most classical kind — type-and-CTA left, hero visual right — except the hero visual is a borrowed orb wearing a custom-grade filter, and the type-and-CTA left is set inside a near-empty white expanse where the only chromatic events are the orange `#FF801E` rating stars, the blue CTA, and the atmospheric ellipses bleeding in from the top-left.

The vibe is **light-theme premium SaaS with hidden craft**. Most of the batch lives in dark themes with video backgrounds; Taskly inverts the entire formula. The video still exists, but blended through white via `mix-blend-screen`, hue-rotated to match the CTA, scaled `scale-125` to bleed off the right edge. It's the rare design where 80% of the canvas is white but the page still reads as "designed," because the 20% that isn't white is doing extraordinarily specific work.

## Layout & composition

### The 1600px max-width with dual-column hero

The hero container is `max-w-[1600px]` — **wider than Halo's `max-w-[88rem]` (1408px)** but narrower than RIVR's `max-w-[1536px]` page-as-card. 1600px is a deliberate "feels-spacious-on-modern-monitors" choice — at 1920px viewport it leaves 160px of side gutter, at 1440px viewport it nearly fills (with overflow handled by responsive padding). It reads as **expansive SaaS** without crossing into "editorial agency" territory.

The composition is classical 50/50 split (the foundations call this "split hero — 50/50 or 60/40 — type on one side, visual on the other"), but each side is doing very different work:

- **Left column:** social-proof badge → 75px headline → 18px subhead → primary CTA. Linear top-down stack with generous spacing. Pure text and one button.
- **Right column:** glassy orb scaled 1.25× to bleed off the right edge. Single visual element, no surrounding chrome, no caption.

The asymmetry of *content density* across a symmetric *spatial* split is what makes this hero work. The left side is type-and-button-stacked; the right side is one massive radial visual. The eye reads the headline first (largest type), then the badge (color attention from orange stars), then the CTA (saturated blue against white), and only then registers the orb as ambient atmosphere. This is the **Z-pattern reading flow** the foundations describe for sparse pages with one CTA.

### The atmospheric background system

Behind everything sits a **layered glow** in the upper-left: blurred ellipses in `#60B1FF` and `#319AFF`. These are not gradients across the page — they're discrete, intentionally-placed soft circles that contribute atmospheric light without committing to a hero-spanning mesh gradient. The foundations note: "Stripe and Linear are reference points for mesh gradients" — Taskly chooses the more restrained option, **"atmospheric light, no gradient commitment."**

The two-color stack (`#60B1FF` over `#319AFF`) is doing what a single blurred ellipse can't: the lighter `#60B1FF` (a softer sky-blue) sits as the larger outer halo, and the deeper `#319AFF` (a more saturated mid-blue) sits as a smaller core, creating a perceived light-source with a hotspot. The hues are deliberately close to the orb's after-filter color (`rgba(0,132,255,0.8)` ≈ saturated blue) and the CTA color, so all three chromatic events on the page — ellipses, orb, CTA — share a tonal family. This is **color cohesion through hue triangulation**: pick a hue, then place 3+ tinted variants of it across the page so the eye reads them as "the brand color in different lighting conditions."

The background sits in a relative wrapper (`relative` outer div containing the gradient layer + a `z-10` content container). This is the structural pattern: atmospheric base layer (z-0), content layer (z-10), nav layer (z-20 sticky). Clean separation of concerns.

### The Liquid Glass navbar geometry

The navbar's positioning — `sticky top-[30px] w-fit` centered — is a **floating pill** pattern, not a top-edge bar. The `30px` offset from the viewport top creates a clear "navbar floats above the page" effect, which combined with the `rounded-[16px]` (16px corners) reads as a pill-shaped surface hovering over the hero. This is the same pattern as Family.co's floating nav and the post-2024 generation of "nav-as-floating-element" sites.

The `w-fit` is critical: the navbar shrinks to its content (logo + 4 nav links + SignUp button) rather than spanning full-width. On a 1920px viewport, the floating nav might be 600–800px wide, sitting centered, with massive whitespace on either side. This creates **deliberate negative space** around the nav, making the floating pill feel like a single object the user could reach out and touch.

Items in the navbar:
- Logo "Taskly" (Fustat, presumably 18–20px medium weight)
- Nav links: Home, Features, Company, Pricing (Inter, 14–15px)
- Glassy "SignUp" button with an arrow icon (same backdrop-blur treatment, slightly smaller pill)

The fidelity stack on the navbar is the design's most exacting recipe:
- `backdrop-blur-[50px]` — blur radius nearly an order of magnitude wider than the standard 4–8px glass treatment. At 50px, the blur is so strong that *anything* behind it (including the blurred ellipses) gets smeared into a smooth tinted wash.
- Background `rgba(255,255,255,0.3)` — 30% white, allowing significant blur-bleed through. Standard glass uses `rgba(255,255,255,0.05–0.15)`; 0.3 is a much more committed white tint, balancing transparency against the need for the nav text to be legible.
- `rounded-[16px]` — soft pill, not full pill (`rounded-full` would be 9999px). 16px reads as "card with rounded corners" rather than "tablet shape."
- `1px solid rgba(0,0,0,0.1)` — a 10% black stroke. This is **the critical detail that lets glass work on white**. Without the stroke, the 30%-white-on-white navbar would visually disappear. The 0.1-alpha black gives it a hairline edge that defines the surface boundary.
- `inset 0px 4px 4px 0px rgba(255,255,255,0.25)` — an inner highlight at the top, simulating light hitting the top edge of a translucent material. This is the **light-from-above material physics** signature.

This is **Apple Liquid Glass adapted for a flat-white page**. The standard Apple recipe assumes a colorful background that the glass can refract; Taskly's recipe adds the stroke + inner highlight to give the glass material identity even where the background is pure white. The recipe is reusable beyond navbars — any floating UI element on a light background can adopt the same stack.

### The hero content stack (left column)

Top-down within the left column:

1. **Social proof badge** — "Rated 4.9/5 by 2700+ customers" with five orange `#FF801E` stars. Sits above the headline as a pre-CTA confidence cue. The orange stars are the only warm-color event on the page (everything else is blue/white/black), making them visually striking despite their small size.

2. **Hero Headline** — "Work smarter, achieve faster" at **75px, 1.05 line-height, -2px tracking**, in Fustat Bold. Set at the maximum confidence level the design can reach. The `-2px` absolute tracking value (not `em`-based) at 75px size translates to roughly `-0.027em` — looser than Halo's `-0.04em` at 60px, but still firmly in the "large + tight" display category. The `1.05` line-height is tighter than Halo's `leading-tight` (~1.25), meaning even tighter vertical compression for the multi-line wrap.

3. **Subheadline** — "Effortlessly manage your projects, collaborate with your team, and achieve your goals with our intuitive task management tool." at 18px Inter, `-1px` tracking. The `-1px` tracking at 18px is ~`-0.055em`, which is aggressive for body sizing — usually body tracking sits at 0 to `-0.005em`. Taskly's choice signals "this paragraph is part of the display moment, not yet body type."

4. **Primary CTA** — "Get Started Now" button with the matching glass treatment (see Components below).

The vertical spacing between these elements is unspecified but implied generous — likely 24–32px between badge and headline, 16–24px between headline and subhead, 32–48px between subhead and CTA. The result is a hero-left stack that breathes, never feels cramped, and gives the orb on the right enough visual quiet to do its work.

## Typography

### Fustat: the second appearance in the batch

Fustat is a relatively new free font (released ~2023) by Mohamed Gaber, a Latin/Arabic humanist sans designed in Cairo. It's positioned as an open-source alternative to commercial humanist sans like Söhne or ABC Diatype, with:
- **Humanist warmth** — open apertures, a two-story `a`, slight stroke contrast
- **Variable axis** — weight 200–800 in a single file
- **Latin + Arabic** — full bilingual support, unusual for open-source families

Its **second appearance in the batch** (Logoipsum #42 was first) marks a small but real trend: open-source humanist sans for display use, replacing the older default of Inter Display. Where Inter Display has a slightly more "system UI" feel, Fustat reads warmer and more editorial.

At 75px with `-2px` tracking and Bold weight (likely 700 in variable), Fustat sits in the same display register as Söhne Mittelschrift or ABC Diatype Bold. The character of the typeface — humanist apertures, slightly geometric proportions — gives the headline "Work smarter, achieve faster" a friendly-but-confident feel. Not as corporate as Geist, not as editorial as Tobias, but in the middle.

### Inter for body, Fustat for display — the classical pairing

The spec is explicit: **Fustat (Bold) for headlines & brand**; **Inter (Normal/Medium) for body & UI**. This is the **Fustat-display + Inter-body pairing** — same pattern as the foundations describe for "Reckless display + Inter body" or "Tobias display + Söhne body," but with both faces being sans. The pairing rules from foundations:

- Never two display-grade serifs together → satisfied (both are sans)
- One contrast axis at a time → satisfied (the axis is face — Fustat vs Inter)
- Test at the actual sizes you'll use → presumably tested

What's notable: **Fustat is used for the brand mark ("Taskly" in the navbar) and the headline only**. Everything else — nav links, subhead, CTA text, badge text, footer logos copy — is Inter. This is **strict display-face containment**: the display font only appears in 2 places, never bleeds into body roles. Compare to Halo, where TT Norms Pro Regular is used for both display and body (with one Inter escape hatch); Taskly's split is cleaner.

### Tracking and leading discipline

The headline values — **75px, -2px tracking, 1.05 line-height** — follow the foundations rule "tracking: -0.02em at 32px → -0.04em at 64px → -0.06em at 128px." At 75px, the brief's `-2px` ≈ `-0.027em` is on the looser side of the curve (would expect closer to `-0.045em`), but combined with Fustat's already-wide proportions, the looser tracking lets the headline breathe slightly more than Halo's tighter setup would.

The `1.05 line-height` is **the tightest leading on the page**. Foundations specify "display: leading 0.95–1.1 (large type wants tighter leading)." 1.05 is exactly in the middle of that range — not aggressively tight (0.95 would be), not loose (1.1 would lean toward body comfort). For a two-line headline at 75px, 1.05 means each line sits ~79px tall, creating a tight stacked block.

The subhead's `-1px` tracking at 18px (~`-0.055em`) is unusually aggressive — this isn't body type, it's "display-adjacent body." Foundations recommend "Body: 0 to -0.005em (just slightly tighter than normal)." Taskly's choice signals: *this paragraph wants to be read as visually connected to the headline's tight tracking*, not as a standard reading paragraph. It's a pre-CTA flourish, not a long-form body.

### What's absent

- **No third weight on the page** — Fustat Bold + Inter Normal/Medium = 2 weight roles total. No light, no black, no italics specified.
- **No mono accent** — unlike Linear (Berkeley Mono) or Vercel (Geist Mono), Taskly skips the mono entirely. This is appropriate for a task-management product (mono would signal "developer tool," which Taskly isn't).
- **No oversized hero numbers or stats** — the social proof "4.9/5" and "2700+" are at small badge size, not display size. The page resists the temptation to call out metrics in 80px type.

## Color

### The light-theme color stack

The palette is intentionally narrow:

- **Page background:** pure white (no warm-grey, no off-white). This is `#FFFFFF` discipline — even though Halo's `#F5F5F5` "concrete" is a more premium look, Taskly chooses pure white deliberately to maximize the orb's `mix-blend-screen` effect (any tint in the page would mute the blend).
- **Atmospheric ellipses:** `#60B1FF` (lighter sky-blue) layered over `#319AFF` (deeper mid-blue). Blurred to a large radius so they read as soft halos, not crisp circles.
- **Brand blue (CTA):** `rgba(0,132,255,0.8)` — saturated electric blue at 80% opacity. The 0.8 alpha matters: it lets the white background bleed through slightly, softening the button against the white page.
- **Orb (after filter):** the original purple WEBM transformed via `hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)`. After the filter chain, the orb's chroma sits in the same blue family as the CTA — they appear color-coordinated even though one is a video and one is a CSS background.
- **Text:** black (`#000` or near-black) for headlines, dark gray for body (likely `#374151` or similar), unspecified gray for nav links.
- **Star accents:** `#FF801E` orange — the only warm color on the page. Used at small scale for the rating stars only.
- **Footer logos:** grayscale SVGs at low opacity — visually quiet, deferential to the hero.

### The chromatic triangulation

The most premium move in the color system: **three different "blue events" that the eye reads as one brand color**:

1. The atmospheric ellipses (`#60B1FF` + `#319AFF`)
2. The hue-rotated orb (electric blue from the filter chain)
3. The CTA (`rgba(0,132,255,0.8)`)

None of these are the same hex. The ellipses are pre-rendered CSS backgrounds; the orb is a filtered video; the CTA is a flat fill. But because they sit in the same hue range (200–220° on the color wheel, roughly), the eye merges them into "Taskly's brand color in different lighting and material conditions." This is **brand color expressed through chromatic family rather than literal repetition** — far more sophisticated than picking `#0084FF` and using it identically everywhere.

The `rgba(0,132,255,0.8)` CTA is the **anchor**. Everything else is tuned to feel like a variation on this color. The orb's hue rotation (`-55deg`) was chosen specifically to land the rotated purple inside this blue range. The ellipses' two hexes (`#60B1FF` ≈ `oklch(75% 0.13 240)`, `#319AFF` ≈ `oklch(68% 0.18 240)`) sit at the same hue (~240) but different lightness/chroma, creating a stack of "same color, different depth."

### The hue-rotate(-55deg) chemistry

The filter chain on the orb video is the design's most inventive technical move:

```css
filter: hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1);
```

Breaking this down:
- **`hue-rotate(-55deg)`** — rotates every pixel's hue counterclockwise by 55°. The source orb is purple (hue ≈ 270–280°); after `-55deg` rotation, it lands at hue ≈ 215–225°, which is electric blue.
- **`saturate(250%)`** — boosts chroma by 2.5×. The source video's purple is already saturated, but after hue-rotate the saturation drops slightly (filters interact), so this re-saturates aggressively. Result: the blue reads as vivid, not washed-out.
- **`brightness(1.2)`** — lifts every channel by 20%. Compensates for the saturation increase (which can darken a color); also makes the orb feel more "glowing" against the white background.
- **`contrast(1.1)`** — increases contrast by 10%. Sharpens the edges of the orb's internal gradients, making the refractive interior feel crisper.

The order of operations matters: `hue-rotate` first (gets the color right), then `saturate` (intensifies the new color), then `brightness` (lifts the value), then `contrast` (sharpens). Reversing the order would produce a different result because each filter operates on the output of the previous.

This is **asset alchemy**: taking a freely-available video designed for someone else's brand (future.co's purple orb) and chemically transforming it into your brand's asset via a four-step filter chain. Zero new assets created; one CSS property line. The technique is reusable for any color-shift on borrowed video/image assets — anytime you want to repurpose a glassy/abstract video and recolor it to brand.

### The mix-blend-screen + filter combo

Stacked on top of the filter is `mix-blend-screen`. Screen blending mode: `result = 1 - (1 - bg) × (1 - fg)`. In practice, *anywhere the source pixel is black, the result is the background unchanged; anywhere the source pixel is white, the result is white*. For a glassy orb with a black background, screen mode **drops the black background entirely**, leaving only the orb visible against the white page.

The combination of `mix-blend-screen` + `filter: hue-rotate(...)` is the design's two-step magic:
1. `mix-blend-screen` removes the unwanted black background from the WEBM
2. `filter` recolors the remaining orb pixels to brand blue

Both effects work because the orb's *interior* is non-black (highlights, refractions, glassy interior gradients) so it survives screen mode, while the *exterior* is black and gets dropped. If the orb's interior were also dark, screen mode would crush it entirely.

### The `inset 0px 4px 4px 0px rgba(255,255,255,0.25)` highlight

This shadow appears on **both the navbar AND the CTA button**, creating consistency in material physics across the page. The breakdown:
- **`inset`** — shadow lives inside the box, not outside
- **`0px 4px`** — no horizontal offset, 4px down from the top
- **`4px`** — 4px blur radius
- **`0px`** — no spread
- **`rgba(255,255,255,0.25)`** — 25% white

What this produces: a soft white glow along the top inner edge of the element, simulating light hitting it from above. It's the same physics as the highlight on glossy plastic or glass under overhead light. The navbar's version is at 0.25 alpha; the CTA's version is at 0.35 alpha (a bit brighter, since the CTA is a colored fill and needs more highlight to register).

The deliberate matching of this shadow on multiple elements is **material consistency** — every glassy surface in the design follows the same light direction and intensity. This is a small detail that separates "themed" from "designed."

## Motion

The motion vocabulary is intentionally restrained:

1. **Looping orb video** — `autoPlay loop muted playsInline` on the WEBM. Continuous motion in the orb's interior gradients gives the page ambient life without requiring scroll-triggered choreography.

2. **CTA scale on hover** — "Scale 1.02 on hover with a smooth transition." This is **the most restrained hover motion in the foundations catalog**. The motion foundations describe hover scale as "1.0 → 1.02" with "120–200ms duration." Taskly's 1.02 matches the foundation's recommended subtle scale exactly. No 1.05, no 1.1 (which the foundations call "clownish").

3. **Navbar — no specified scroll-driven behavior** — the sticky navbar at `top-[30px]` stays visible on scroll, but the spec doesn't describe a background change or scroll-position-triggered fill. Possibly stays exactly as is throughout the page; possibly needs a production-time fill change once the user scrolls past the hero.

### Missing motion

- **No entrance animations** — no fade-up on the headline, no stagger on the CTA appearance. Same as Halo, the design relies on static composition + ambient video motion.
- **No `prefers-reduced-motion` guard** for the orb video — accessibility gap.
- **No scroll-driven animations** — the page doesn't have a long enough scroll specified to need them, but if extended below the hero, would need IntersectionObserver triggers.
- **No focus-visible spec** — keyboard users get default browser focus rings.

The decision to keep motion to just "video loop + button hover" is **coherent for the design's vibe**: the orb is the motion. Adding more motion would compete with it. The hero feels alive because the orb breathes; everything else stays still.

## Components

### The "Strong Liquid Glass" navbar

Full recipe:

```css
.navbar {
  position: sticky;
  top: 30px;
  width: fit-content;
  margin: 0 auto;
  z-index: 20;
  backdrop-filter: blur(50px);
  background: rgba(255, 255, 255, 0.3);
  border-radius: 16px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  box-shadow: inset 0px 4px 4px 0px rgba(255, 255, 255, 0.25);
}
```

The full stack: position + sizing + glass material + edge definition + inner highlight. Six rules, each load-bearing. Removing any one degrades the effect.

The Sign-Up button inside the navbar uses the same material but at smaller scale — a "mini-glass" treatment that signals it's part of the navbar's surface, not a separate floating element.

### The Primary CTA

```css
.cta {
  background: rgba(0, 132, 255, 0.8);
  backdrop-filter: blur(2px);
  border-radius: 16px;
  color: white;
  box-shadow: inset 0px 4px 4px 0px rgba(255, 255, 255, 0.35);
  /* + transition: transform 200ms; */
  /* + :hover { transform: scale(1.02); } */
}
```

The CTA mirrors the navbar's recipe but tuned for a colored fill:
- The `rgba(0,132,255,0.8)` lets the background bleed through slightly, softening the button
- The `backdrop-blur-[2px]` is a much smaller blur than the navbar's 50px — just enough to slightly soften whatever's directly behind the button
- The inner highlight at `0.35` alpha (vs nav's `0.25`) is brighter, because the colored fill demands more highlight to register
- The icon — "a white circular arrow icon" — sits inside the button, presumably on the right side following the standard "label + arrow" convention

The CTA is **visually distinct from the navbar** (saturated blue vs transparent white) but **materially consistent** (same border-radius, same inner highlight pattern). This creates a coherent "Taskly material language" — every clickable surface uses the same physics.

### The social proof badge

"Rated 4.9/5 by 2700+ customers" with five `#FF801E` orange stars. Unspecified layout — could be:
- Stars inline before the text
- Stars on top, text below
- Stars on left, text wrapping right

Most likely: a flex row with five star SVGs and the text, sitting in a small pill or unstyled. The orange `#FF801E` is the only warm color on the page, so the stars carry significant visual weight despite their small size.

### The footer logos strip

"Trusted by Top-tier product companies" with 5 grayscale SVG logos at `gap-[100px]`. The 100px gap is unusually large — typical logo strips use 24–48px gaps. 100px makes the logos feel deliberately spaced, almost gallery-like, signaling "these are real partners, not stock-logo filler." The grayscale treatment (all logos desaturated) keeps them visually quiet relative to the hero.

This is **the foundations' "logos — social proof (small, gray, not distracting)"** pattern — held religiously.

## Tech signals

- **WEBM video format** — modern, well-compressed, supports alpha. Pulled from `future.co/images/homepage/glassy-orb/orb-purple.webm`. **Loaded from a third-party CDN** — meaning the production version has either a CORS arrangement with future.co, or (more likely) the asset was downloaded and self-hosted. The brief lists the future.co URL as the source, which is either a credit/attribution or a literal pointer to where the asset lives.
- **`autoPlay loop muted playsInline`** — the canonical video attributes for autoplay-without-user-action. `playsInline` is iOS-specific (otherwise iOS would force fullscreen on autoplay).
- **CSS `filter` chain** — `hue-rotate`, `saturate`, `brightness`, `contrast` are all hardware-accelerated CSS filters. Composited on the GPU.
- **`mix-blend-mode: screen`** — also GPU-composited via compositor layers in modern browsers. Performance is excellent for a single video element.
- **`backdrop-filter: blur(50px)`** — heavy but performant on modern browsers. Safari and Chromium both handle 50px blur fine. May cause minor performance hits on older mobile devices.
- **`-webkit-font-smoothing: antialiased`** — applied for sharper typography. Foundations note this is "the canonical move for premium-feel typography on macOS / iOS WebKit."
- **No specified animation library** — pure CSS for the hover transition. Same minimalism as Halo.

## Interaction patterns

The interaction surface is narrow:

1. **Navbar links** — Home, Features, Company, Pricing. Presumably standard hover state (color shift or underline).
2. **Sign-Up button** — glass-treatment, likely same hover as the primary CTA (scale 1.02).
3. **Primary CTA** — scale 1.02 on hover, smooth transition.
4. **Footer logos** — unspecified; could be static or have a subtle hover (e.g. desaturation removal on hover).

The total interactive surface count is ~7 elements (4 nav links + Sign-Up + CTA + logos). For a hero-only landing, this is appropriately narrow. A production version with the rest of the page would add: secondary CTAs, feature cards, pricing toggles, etc.

## What's reusable

### 1. The `hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)` filter chain

Apply to any borrowed/free video or image asset whose hue you want to shift to brand. The four-filter chain is the **complete recipe for asset alchemy**:
- `hue-rotate` to rotate the hue to brand
- `saturate(250%)` to intensify (filters reduce saturation)
- `brightness(1.2)` to compensate for darkening
- `contrast(1.1)` to sharpen the result

Use when: a third-party asset is visually perfect except for color, and you want to retain its motion/composition while shifting its chroma.

### 2. The `mix-blend-screen` over white for dropping dark video backgrounds

Apply `mix-blend-mode: screen` to a video element with a black/dark background placed over a white parent. The dark background drops out; the lighter foreground content remains. Works best when:
- The video's background is uniformly dark (close to black)
- The video's foreground content is non-dark (highlights, glassy interior, particles)
- The parent background is light (white or near-white)

Use when: integrating dark-background video into a light theme without re-encoding the video with an alpha channel.

### 3. The "Strong Liquid Glass" navbar recipe (light-theme glass)

The six-rule stack:
- `backdrop-filter: blur(50px)` — wider blur than standard
- `background: rgba(255,255,255,0.3)` — committed white tint
- `border-radius: 16px` — soft pill (not full)
- `border: 1px solid rgba(0,0,0,0.1)` — hairline edge for definition
- `box-shadow: inset 0 4px 4px rgba(255,255,255,0.25)` — light-from-above highlight
- `position: sticky; top: 30px; width: fit-content; margin: auto` — floating pill positioning

Use when: a glassmorphic UI element needs to sit on a flat white page and still feel like a defined surface.

### 4. The atmospheric two-ellipse glow

Two blurred ellipses (`#60B1FF` over `#319AFF`) layered to create a soft halo with depth. The lighter outer + deeper inner combo produces a perceived light source with a hotspot, more sophisticated than a single gradient.

Use when: a section needs atmospheric color without committing to a hero-spanning gradient.

### 5. The chromatic triangulation (3+ tinted variants of brand hue)

Place 3+ events in the same hue family across the page (ellipses, asset, CTA) at different lightness/chroma. The eye reads them as "brand color in different conditions" rather than "three different colors."

Use when: the brand color should feel pervasive without being literal-repetition pervasive.

### 6. The inner highlight shadow on glass surfaces

`inset 0px 4px 4px 0px rgba(255,255,255,0.25–0.35)` on every glassy surface in the design. Apply at 0.25 for transparent surfaces, 0.35 for colored fills. Creates consistent "light from above" material physics across the page.

Use when: multiple glassy surfaces need to feel materially consistent (same light direction, same physics).

### 7. The Fustat + Inter display/body pairing

Free open-source humanist sans Fustat for display only (headlines + brand mark), Inter for body and UI everywhere else. Strict containment — display face never appears in body roles.

Use when: the brand wants humanist warmth at display but conventional legibility at body, and the budget excludes commercial faces like Söhne or ABC Diatype.

### 8. The 75px / -2px / 1.05 headline configuration

Large + aggressively-tight tracking + tight leading. Sits at the "confident SaaS" register — bigger than Halo's 60px but smaller than Linear's 120px+ display moments.

Use when: the headline needs to feel confident but the page isn't editorial-display tier.

### 9. The `rgba(0,132,255,0.8)` CTA over white

Saturated electric blue at 80% opacity. The 0.8 alpha lets the white page bleed through slightly, softening the button against pure-white surroundings. Combined with `backdrop-blur-[2px]`, the button feels like a translucent material rather than a flat fill.

Use when: a primary CTA on a white page needs to feel less harsh than a 100%-opacity saturated fill.

### 10. The `rounded-[16px]` non-pill soft button

16px corner radius (not `rounded-full`, not `rounded-[8px]`) on both the navbar and the CTA. Reads as "soft card" rather than "tablet pill." A specific corner radius that signals "considered button shape, not default."

Use when: pill buttons feel too rounded but rectangular feels too harsh.

### 11. The `gap-[100px]` logo strip

Logos spaced at 100px gaps — far wider than typical 24–48px logo strips. Reads as deliberate, gallery-like, "real partners."

Use when: logos should feel like a curated selection rather than a stock-logo wall.

### 12. The scale-125 + bleed-off-edge for hero visuals

Hero asset scaled `scale-125` (1.25×) so it bleeds slightly off the right edge of its container. Creates visual mass without containment.

Use when: a hero visual should feel "too big for its frame" — assertive presence.

## What's NOT working

1. **No `prefers-reduced-motion` for the orb video** — accessibility gap. Users with vestibular sensitivities should be able to pause the continuous orb motion.

2. **No focus-visible states specified** — keyboard users get default browser focus rings on the glass surfaces, which will look broken against the carefully-tuned glass material.

3. **No mobile-specific spec for the orb** — `scale-125` on desktop is great; on mobile (320–375px viewports), the orb may completely overflow or become too dominant. The brief mentions "single-column mobile view" but doesn't specify the orb's mobile sizing.

4. **The future.co video URL as the source** — if the asset is literally loaded from `future.co/images/homepage/glassy-orb/orb-purple.webm` in production, this is **a cross-origin asset dependency on a third-party site**. If future.co changes the URL, removes the asset, or blocks hotlinking, Taskly's hero breaks. Production needs to self-host the asset (with attribution if required by future.co's license).

5. **The `mix-blend-screen` + `hue-rotate` combo is fragile** — it works because the source video has specific properties (black background, glassy interior, specific source hue). If future.co updates the orb to a different design (e.g., one with a dark blue interior), the filter chain stops working. Self-hosting + freezing the version of the asset is essential.

6. **No scroll-driven nav state** — the floating glass navbar stays glass forever. If the user scrolls below the hero into denser content, the glass effect may compete with content. Production likely needs a `bg-white/90 backdrop-blur` once scrolled past the hero.

7. **The `-1px` tracking on the 18px subhead is aggressive** — at `~-0.055em`, this is significantly tighter than the foundations recommend for body type (0 to `-0.005em`). It may look fine in the hero (where the subhead is hero-adjacent), but if reused for body copy elsewhere on the page, the reading experience will suffer.

8. **Pure white page background is exposed** — no warm-grey, no off-white. On modern OLED displays this looks intentional and crisp, but on cheaper screens with poor white-point calibration, pure white can look harsh. A `#FAFAFA` or `#F8F8F8` would soften this slightly without compromising the orb's blend.

9. **No copy for the SignUp button vs Get Started CTA differentiation** — both are CTAs but with different copy. Real users may not know whether to click "SignUp" (in the nav) or "Get Started Now" (in the hero). Production needs clearer differentiation (e.g., "Login" vs "Get Started") or one of them removed.

10. **No specified content beyond the hero** — the brief stops at the footer logos strip. Real production needs at minimum: a features section, a pricing section, a testimonial section, an actual footer with nav, legal, social. The hero alone is not a marketing page.

11. **The dark-mode story is absent** — none of the color values (`#FFFFFF`, `#60B1FF`, `#319AFF`, `rgba(0,132,255,0.8)`, glass-on-white navbar) translate to a dark theme. The `mix-blend-screen` orb specifically requires a light background; on dark backgrounds it would need different blend math.

12. **The Inter loading strategy is unspecified** — is Inter loaded via `next/font/google`, self-hosted, or Google Fonts CSS? Critical for FOIT/FOUT prevention on the hero text.

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **`hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1)`** | Borrowed video/image assets needing color shift | When a free asset is visually perfect but wrong color |
| **`mix-blend-screen` over white for dark-bg video** | Light-theme pages with dark-background video assets | When integrating dark video into a light theme |
| **"Strong Liquid Glass" 6-rule recipe** | Floating glass UI on white pages | When standard glass disappears against the background |
| **Atmospheric two-ellipse glow** | Section backgrounds needing soft color | When a gradient feels like too much commitment |
| **Chromatic triangulation (3+ hue events)** | Brand color expression across a page | When literal-repetition feels boring |
| **`inset 0px 4px 4px 0px rgba(255,255,255,0.25)` highlight** | Glassy surfaces needing light-from-above physics | When glass needs material identity |
| **Fustat + Inter display/body pairing** | Open-source brand systems with humanist warmth | When budget excludes commercial display faces |
| **75px / -2px / 1.05 headline config** | Confident SaaS without editorial-display ambition | When 60px feels timid and 120px feels overdone |
| **`rgba(0,132,255,0.8)` CTA over white** | Primary CTAs on pure-white pages | When solid fills feel too harsh |
| **`rounded-[16px]` non-pill softness** | Buttons and floating surfaces | When pill feels too round and 8px feels too sharp |
| **`gap-[100px]` logo strip** | Curated partner displays | When logo walls feel like stock |
| **`scale-125` bleed-off hero visual** | Assertive hero visuals | When containment feels too polite |
| **`backdrop-blur-[50px]`** | Glass surfaces needing strong refraction | When standard blur radii feel weak |
| **Borrowed-asset alchemy via filter chain** | Marketing pages with tight asset budgets | When commissioning bespoke video is out of scope |
| **Sticky `top-[30px] w-fit` floating pill nav** | Light-theme premium SaaS | When edge-bound navbars feel dated |

## Open questions

1. **Where is the orb video actually hosted in production?** Loaded from future.co directly, self-hosted, or both? Future.co's license/terms of use don't obviously permit hot-linking — production needs clarity.

2. **What happens to the orb at smaller viewports?** `scale-125` plus mobile single-column means the orb either becomes the entire mobile hero (too dominant) or shrinks proportionally (losing the bleed-off effect). The brief doesn't specify.

3. **What's the scroll story past the hero?** The brief stops at the footer logos strip. What comes after — features section, pricing, testimonials? Does the navbar's glass effect persist or transition to a solid fill?

4. **Why `hue-rotate(-55deg)` specifically?** The exact rotation that lands the source purple at brand blue. Was this picked by trial-and-error, or calculated from the source hue and target hue? (Source ≈ 270°, target ≈ 215°, delta ≈ -55°. So: calculated.)

5. **Does the 18px subhead at `-1px` tracking break at smaller sizes?** On mobile (where the subhead may render at 14–16px), `-1px` becomes `~-0.07em` — too tight. The brief doesn't specify mobile tracking.

6. **What's the dark mode story?** None of the design's signature techniques (mix-blend-screen, white-tinted glass, atmospheric blue ellipses) work in dark mode. Is dark mode out of scope or does Taskly have an entirely different dark variant?

7. **Where does the Sign-Up button go vs Get Started Now?** Both are CTAs. Both presumably link to sign-up/signup-related routes. Are they redundant, or do they have different post-click flows (e.g. Sign-Up → free tier, Get Started Now → demo)?

8. **What's the focus state for the glassy buttons?** Default browser focus rings clash with the design system. Production needs a custom focus-visible style — probably a 2–3px blue ring or an outline that complements the glass.

9. **Does the orb video have a poster fallback?** While loading, the page shows nothing where the orb should be. A poster image (a frozen frame of the orb, also filtered) would prevent the load-jank.

10. **What's the meta-narrative of the hero?** "Work smarter, achieve faster" + glassy orb + Taskly branding. Is the orb meant to symbolize Taskly itself (the product is a singular, polished, glassy thing)? Or is it ambient brand atmosphere with no semantic link? The brief doesn't say.

11. **What's the actual hover state of the navbar links?** Color shift? Underline? Background tint inside the glass? Critical for the floating nav to feel interactive.

12. **What does the 4-link nav (Home, Features, Company, Pricing) suggest about the product?** "Company" is a top-level nav item — unusual for a task-management SaaS (typically it'd be under a sub-menu or in the footer). Either the company is positioning itself prominently, or "Company" is a placeholder for a real product area.

---
*Analyzer: design-analyzer (max-depth)*
