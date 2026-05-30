# MicroVisuals — Design Extraction

**Source:** User paste, batch 1, item 14 of 56
**Captured:** 2026-05-29
**Category:** AI image-generation product, hero-only page, cinematic-cursor-parallax variant
**One-line essence:** A pure-black AI-image-gen hero that resurrects the Boomerang frame-capture technique from LinkFlow (#12), wraps it in a fixed-position GSAP mouse parallax layer, and stacks a `clamp(96px, 18vw, 280px)` Instrument Serif italic wordmark over a CloudFront video — the biggest display type in the batch so far, anchored at the top rather than the center.

## First impression

The page opens on black with a 1.08x-scaled video filling the entire viewport, and the moment the cursor moves the whole video drifts subtly in the opposite direction — like the world is tethered to the mouse with 20-pixel slack. Floating over it: a top-center liquid-glass pill nav, a near-top-anchored "MicroVisuals" wordmark in italic serif that nearly fills the screen width (the brief's `clamp(96px, 18vw, 280px)` puts the rendered size at ~230-280px on a desktop), and a triangulated bottom row — left tagline, two centered glass CTAs, right tagline. The aesthetic is **brand-cinematic-AI** — the same liquid-glass + Instrument Serif + CloudFront video stack from design 01 (Cinematic Space-Travel), but here paired with the canvas-rebuilt boomerang loop from design 12 LinkFlow AND a GSAP-driven mouse parallax on the fixed video background. **This is the third design in the batch to use this Instrument Serif + Barlow + liquid-glass + 9999px-pill stack** — by now it's a recognizable batch dialect, not a one-off. The novelty here is the combination: Boomerang (engineering-as-loop) + GSAP parallax (cursor-as-world) + the biggest hero type the batch has seen.

## Layout & composition

- **Grid system:** No formal grid. The hero is a single full-viewport canvas with four pinned layers — `z-0` video background, `z-20` hero title block, `z-20` bottom row, `z-50` nav. Everything else is absent below the fold.
- **Outer container:** `<div className="min-h-screen bg-black text-white font-body overflow-x-hidden">` — single viewport hero, `overflow-x-hidden` to guard against the 1.08x video scale + parallax x-offset pushing pixels past the viewport edge.
- **Video background layer:** `fixed top-0 left-0 w-full h-full z-0 scale-[1.08] origin-center`. Fixed (not absolute) — meaning if the page ever scrolls, the video stays pinned to the viewport. The 1.08x scale gives the parallax (`strength: 20`) 20px of bleed on each side to translate into without revealing the page background underneath.
- **Hero title position:** fixed at `top: 126px` — deliberately near-top, not centered. The brief notes this is "not centered, deliberately offset" and that's the most distinctive composition decision on the page. Most "huge type hero" patterns center the title (design 01, design 10). MicroVisuals shifts the heading up to leave the middle of the viewport open for the video to dominate, and reserves the bottom 12vh band for the supporting copy + CTAs.
- **Bottom row:** fixed at `bottom-12` (48px from bottom), `left-0 right-0 px-10`, `flex items-end justify-between z-20`. Three-zone layout:
  - **Left:** tagline paragraph, `max-w-[220px]`, `leading-relaxed`, `text-sm font-body font-light text-white/75`. Aligned left.
  - **Center:** two CTAs, absolutely positioned at `left-1/2 -translate-x-1/2 bottom-0`, `flex items-center gap-3`. Primary white pill ("Start generating") + secondary liquid-glass pill ("See templates").
  - **Right:** tagline paragraph, same classes as left + `text-right`. Aligned right.
- **Nav position:** `fixed top-5 left-1/2 -translate-x-1/2 z-50 whitespace-nowrap`. 20px down from the top, horizontally centered. Same pattern as design 01 — the nav floats inset from the top edge rather than flush. `z-50` puts it above everything including the hero title.
- **Reading pattern:** **Anti-Z, anchored-by-corners.** Eye lands on the massive serif wordmark near the top, drops to the centered CTAs at the bottom, then catches the two-line tagline pair flanking the CTAs. The middle band is left empty for the video to occupy uninterrupted. Same bottom-edge-content-distribution philosophy as LinkFlow (#12), but with a CTA cluster swapped in for the dual-corner content blocks.
- **Above-the-fold inventory:** 1 logo mark + 5 nav links + 1 sign-in link + 1 "Try it free" CTA + 1 massive title + 2 bottom CTAs + 2 taglines = 13 UI surfaces. Mid-density for a "cinematic" hero, low for an AI-product page.

## Typography

- **Display:** **Instrument Serif italic** via Google Fonts (`?family=Instrument+Serif:ital@0;1`). Third batch appearance (designs 01, 13, 14). The brief calls out: "Same Instrument Serif family appearing AGAIN" — this is now a confirmed **batch-default editorial-serif-display** when paired with a black + video stack. Loaded with both `0` and `1` italic axes; only italic (`font-style: italic`) is actually used.
- **Hero title sizing:** `font-size: clamp(96px, 18vw, 280px)`. **The biggest hero size in the batch so far.** Brief explicitly flags this. At a 1920px viewport, `18vw = 345.6px`, capped by the max at `280px`. At a 1440px viewport, `18vw = 259.2px` — under the cap, so the actual rendered size is 259.2px. At a 1024px viewport, `18vw = 184.32px`. At 540px (the breakpoint where the min kicks in), `18vw = 97.2px`, just barely above the `96px` floor. The `clamp()` is doing real work across the full viewport range — not just a token gesture.
  - Compare to design 01 hero: `text-6xl md:text-7xl lg:text-[5.5rem]` (88px max). MicroVisuals is ~3.2× larger at the cap.
  - Compare to design 12 LinkFlow hero: `xl:text-[5.25rem]` (84px max). MicroVisuals is ~3.3× larger.
  - Compare to design 10 SkyElite hero: `text-7xl md:text-8xl xl:text-[7.5rem]` (120px max). MicroVisuals is ~2.3× larger.
- **Hero title styling:** `font-style: italic`, `line-height: 0.92`, `letter-spacing: -0.02em`, `color: white`, `text-align: center`. Leading 0.92 is *slightly* less tight than design 01's `leading-[0.8]` (which crushed the leading to overlap) — at 280px the lines almost touch but don't quite overlap. The `-0.02em` tracking is **looser** than the foundations recipe (`-0.06em at 128px`) — Instrument Serif's italic has naturally tight metrics and the brief deliberately under-tightens, trusting the face to do the work. This matches the foundations rule "Instrument Serif and similar editorial serifs already ship with tight italic metrics — don't over-tighten."
- **Body:** **Barlow** weights 300/400/500/600. Same Barlow as design 01 — humanist grotesque, slightly condensed. Body stack: `'Barlow', sans-serif`. The Instrument Serif + Barlow pairing is now a confirmed batch motif (designs 01, 13, 14).
- **Dirtyline (latent font):** `@font-face` loaded from `https://fonts.cdnfonts.com/s/15011/Dirtyline36DaysofType.woff` with `font-display: swap`, registered in Tailwind config as `dirtyline: ['Dirtyline', 'sans-serif']`, but **never used in the markup shown**. The brief explicitly flags this as latent — "loaded but unused — flag this latent font." Three possibilities: (1) shipped from a template that scaffolded it in; (2) reserved for a future section / animated word-mark / mobile drawer that the brief doesn't include; (3) dead payload that needs stripping. Dirtyline 36 Days of Type is a chunky display face — its absence from the markup is **wasted bandwidth** (~30-60KB woff). Same anti-pattern as LinkFlow (#12) which loaded Inter 300-700 but never rendered it. Recurring batch issue: fonts loaded "just in case."
- **Sizes outside the hero:**
  - Nav links: `text-sm font-body font-light` (14px, weight 300).
  - "Sign in" link: same as nav links.
  - "Try it free" CTA: `text-sm font-body font-medium` (14px, weight 500).
  - Bottom taglines: `text-sm font-body font-light text-white/75 leading-relaxed`.
  - Bottom CTAs: `text-sm font-body font-medium` (14px, weight 500).
- **Hierarchy mechanism:** Pure face contrast (italic serif vs. sans grotesque) carries 90% of the hierarchy work. Weight is barely used — body is `font-light` (300) by default, `font-medium` (500) on CTAs only. No `font-bold` anywhere. Color hierarchy is opacity-tiered (`text-white`, `text-white/70`, `text-white/75`) on a pure-black background — same opacity-tier system as design 01.

Single most reusable typographic move: **`clamp(96px, 18vw, 280px)` for a fluid hero word-mark that scales smoothly from mobile to desktop without breakpoint discontinuities.** A single CSS rule replaces what would otherwise be a five-step Tailwind breakpoint ramp (sm/md/lg/xl/2xl). Pair with `line-height: 0.92` and `letter-spacing: -0.02em` for an Instrument Serif italic word-mark.

## Color

- **Background:** Pure black `#000` (body-level). Confirmed by the brief: "Body font: 'Barlow', sans-serif, background `#000`."
- **Text:** Pure white `#fff` for hero title + primary CTA text (which is on a white pill, so it's `text-black`). Opacity-tiered whites for everything else:
  - `text-white` — hero title, "Try it free" CTA label, secondary CTA label.
  - `text-white/70` — nav links default state, "Sign in" link default state.
  - `text-white/75` — bottom taglines.
  - `text-white` on hover (for nav links: `hover:text-white`).
- **Primary CTA (Start generating):** `bg-white text-black`. Solid white pill — the **only opaque non-glass surface on the page besides the hero title text and the LogoMark white rects**. Same one-solid-white-CTA discipline as design 01.
- **Secondary CTA (See templates):** `liquid-glass` (4px blur variant) with `text-white`.
- **No accent hue. No gradient. No tint.** Pure binary black + white + opacity tiers. The video provides 100% of the chromatic interest — same approach as LinkFlow (#12) where "the video provides the visual texture that a flat palette would otherwise lack." MicroVisuals takes this further by going to true black (LinkFlow was light-green-tinted) — the video is literally the only color on the page.

### Liquid glass system (two variants — same pair as design 01)

| Variant | Backdrop blur | Border gradient stops | Shadow | Used on |
|---|---|---|---|---|
| `.liquid-glass` | `blur(4px)` | 0.45 / 0.15 / 0 / 0 / 0.15 / 0.45 | `inset 0 1px 1px rgba(255,255,255,0.1)` | Nav pill, secondary CTA "See templates" |
| `.liquid-glass-strong` | `blur(50px)` | 0.5 / 0.2 / 0 / 0 / 0.2 / 0.5 | `4px 4px 4px rgba(0,0,0,0.05)`, `inset 0 1px 1px rgba(255,255,255,0.15)` | Nav-embedded "Try it free" CTA |

Both variants use:
- `background: rgba(255,255,255,0.01)` — 1% white tint (barely visible, but enough to make the blur catch).
- `background-blend-mode: luminosity` — blend with the video underneath in luminosity mode, which preserves the video's hue/saturation but maps its lightness onto the white tint. Subtle premium-glass trick.
- A masked `::before` pseudo-element with a six-stop linear gradient as a **rim light** — the gradient runs `0.45 → 0.15 → 0 → 0 → 0.15 → 0.45` from top to bottom, which means the top and bottom edges are bright (light leaks in from above and below) and the middle is fully transparent. Combined with `mask-composite: exclude`, this creates a ring of light around the pill's border that simulates how real glass catches light at its edges. The `liquid-glass-strong` variant has slightly brighter stops (0.5 instead of 0.45 at the corners, 0.2 instead of 0.15 mid-shoulder) for a more presence-y rim.
- `padding: 1.4px` on the `::before` — that's the actual border thickness of the rim. Sub-pixel for crispness at retina densities.

**This is the exact same `.liquid-glass` + `.liquid-glass-strong` pair as design 01 Cinematic Space-Travel.** Brief flags: "Same pair as design 01." The pseudo-element rim-light gradient values are byte-for-byte identical. This is now a confirmed **batch-shared utility pair** — likely lifted from a shared snippet across the motionsites.ai batch.

### Border radius — the 9999px default override

```js
borderRadius: { DEFAULT: '9999px' }
```

Tailwind's default border-radius is overridden to full pill. **Every `rounded` class in the markup becomes `border-radius: 9999px`.** Same config as design 01. The brief flags this as a "strong batch signature."

Affected surfaces:
- Nav pill: `rounded` → pill.
- "Try it free" CTA: `rounded` → pill.
- Primary CTA "Start generating": `rounded` → pill.
- Secondary CTA "See templates": `rounded` → pill.

Aggressive choice — commits the design to a single corner language where everything that isn't a video or text is a pill. No squircles, no cards with soft corners. The visual language is **glass pills floating on video**, full stop.

## Motion

This is where MicroVisuals fundamentally diverges from LinkFlow (#12) — it takes LinkFlow's Boomerang as a base and **adds a GSAP mouse-parallax layer on top.**

### Layer 1 — The Boomerang technique (reused from LinkFlow #12)

The brief calls out direct lineage: "REUSES the Boomerang technique from design 12 LinkFlow — same MAX_WIDTH 960 frame capture, same 30fps render loop, same requestVideoFrameCallback fallback. Direct lineage between these two designs."

**Phase 1 — Capture (one play-through):**
1. The `<video>` element plays once with `crossOrigin="anonymous"`, `muted`, `playsInline`, `preload="auto"`.
2. Every frame is captured into an `HTMLCanvasElement` (max-width 960px, aspect ratio preserved via `scale = Math.min(1, 960 / videoWidth)`) and pushed into `framesRef.current: HTMLCanvasElement[]`.
3. Frame timing uses `requestVideoFrameCallback` when available, with `requestAnimationFrame` fallback.
4. Deduplication: `if (video.currentTime === lastTime) return;` — skip writes from the same `video.currentTime`.
5. On `ended`: `capturing = false`, store frames in `framesRef.current`, `setFramesReady(true)`.
6. `readyState >= 1` short-circuit invokes `onLoaded()` immediately to start capture without waiting for `loadedmetadata`.

**Phase 2 — Playback (30fps, ping-pong, infinite):**
1. The `<video>` is hidden (`display: none`), the `<canvas>` shown (`display: block`).
2. `requestAnimationFrame` loop walks an index 0 → length-1 → 0 → length-1 at 30fps (`interval = 1000/30 ≈ 33.3ms`).
3. At each boundary, `direction` flips: `index >= frames.length - 1 → direction = -1`, `index <= 0 → direction = 1`.
4. Canvas draws `frames[index]` — no interpolation.

**This is the exact same pattern as LinkFlow (#12).** Same MAX_WIDTH (960), same 30fps cap, same dedup guard, same `requestVideoFrameCallback` + rAF fallback, same ping-pong index walker. The brief flags: "Direct lineage between these two designs. Suggests a shared component pattern across the motionsites.ai batch."

**This is now a confirmed batch-level pattern signature.** Two designs in this batch (#12, #14) share an identical Boomerang implementation. Memory cost analysis from LinkFlow extraction applies verbatim: a 30s × 540p × 30fps source = ~300MB of canvas memory. The MAX_WIDTH 960 cap is the budget knob.

### Layer 2 — GSAP mouse parallax (new on top of the Boomerang)

This is the **novel addition over LinkFlow**: a fixed-position parallax that translates the video background based on cursor position.

- **Strength:** 20 (pixels of max translation in either direction from center).
- **Lerp factor:** 0.06 (smoothing — each frame, `currentX += (targetX - currentX) * 0.06`).
- **Update mechanism:** `gsap.set(videoBgRef.current, { x: currentX, y: currentY })` inside an internal rAF tick.
- **Trigger:** `mousemove` listener computes `targetX = ((clientX - cx) / cx) * strength`, same for Y, where `cx`/`cy` are the viewport center.

**What this feels like:** the mouse at viewport center → video at rest. Mouse at the right edge → video drifts 20px to the right (delayed by the 0.06 lerp, so it takes ~17 frames at 60Hz to converge — about 280ms). The effect is **slow, subtle, slightly delayed** — the video drifts toward the cursor like it's tethered with elastic. The `scale-[1.08]` (1.08x) of the underlying video element gives 8% bleed (≈ 154px on a 1920px wide viewport) on each side to translate into, so the 20px max parallax never reveals the page background.

**Why GSAP?** The brief specifies `gsap.set()`, which is GSAP's instantaneous property setter (no tweening). The actual smoothing is the manual lerp in the rAF loop. So GSAP is being used as a **performant transform setter**, not a tween engine. Could have been done with raw `style.transform = ...`, but `gsap.set()` has internal optimizations for CSS transform matrix updates (cached transform state, no layout thrash). This is a **deliberate use of GSAP for its transform performance**, not for its animation features. A subtle tech taste signal.

**Why lerp 0.06?** That's a moderately-slow lerp — fast lerps (0.2+) feel jittery and snap to cursor; slow lerps (<0.04) feel laggy. 0.06 hits the sweet spot where the video feels like it's responding but not chasing.

**Subcategory established:** **"Boomerang-plus-Parallax"** — boomerang video background with a fixed-position GSAP transform tied to mouse position. A novel motion vocabulary that combines two distinct techniques. This is the first instance in the batch.

### Layer 3 — Mount-fade-in entrance

- `mounted` state flips `true` in a mount effect.
- Hero title fades in via `transition-all duration-1000` toggling `opacity-100 translate-y-0` (mounted) vs `opacity-0 translate-y-6` (initial). 1 second duration, 24px of upward travel.
- Bottom row fades in via the same pattern with `delay-300` — 300ms after the hero title starts. Total entry takes ~1.3 seconds.

**This is a deliberate slower-than-SaaS entrance** — closer to design 01's 2-second cinematic delay ladder than to a typical 400-600ms SaaS reveal. Sets brand-cinematic pacing.

### Layer 4 — Hover/active microinteractions on CTAs

The brief is explicit about the hover/active states on both CTAs and the nav's embedded "Try it free" button. These are the **most distinctive microinteractions on the page** because they introduce **colored-less glow** — shadows without color, just luminance.

**Primary CTA "Start generating":**
- Base: `bg-white text-black`, `rounded` pill, `shadow-[0_0_0_0_rgba(255,255,255,0)]` (a zero-radius zero-spread transparent shadow — the base state of a transition).
- Hover: `shadow-[0_0_24px_4px_rgba(255,255,255,0.25)]`, `scale-[1.03]`. A 24px-blurred, 4px-spread white glow at 25% opacity. The "glow without color" pattern.
- Active: `scale-[0.97]`.
- Gradient overlay: `<span className="absolute inset-0 bg-gradient-to-b from-white to-white/85 opacity-0 group-hover:opacity-100 transition-opacity duration-200" />` — on hover, a top-bright to bottom-slightly-dim gradient appears over the white pill. Subtle but adds **dimensionality** to the otherwise flat white surface.
- Duration: `transition-all duration-200`.

**Secondary CTA "See templates":**
- Base: `.liquid-glass` + `text-white` + `rounded` pill.
- Hover: `shadow-[inset_0_1px_1px_rgba(255,255,255,0.2),0_0_20px_2px_rgba(255,255,255,0.07)]`, `scale-[1.03]`. **Two shadows stacked**: a brighter inset highlight (replacing the base 0.1 inset with a 0.2 inset) + an outer white glow at 7% opacity, 20px blur, 2px spread.
- Active: `scale-[0.97]`.
- Duration: `transition-all duration-200`.

**Nav-embedded "Try it free" CTA:**
- Base: `.liquid-glass-strong` + `text-white`.
- Hover: `scale-[1.04]`, `shadow-[0_0_16px_2px_rgba(255,255,255,0.12)]`. Slightly stronger scale (1.04 vs 1.03), slightly less-bright glow (12% vs 25%).
- Active: `scale-[0.97]`.

**Pattern:** all three CTAs share the same `active:scale-[0.97]` and `hover:scale-[1.03]` or `1.04`. The glow color is **always white** (no brand color glow). The glow intensity varies: 25% on primary, 12% on the nav CTA, 7% on the secondary. The hierarchy is **glow brightness as visual weight** — the brightest glow goes to the primary action.

The brief flags this distinctively: "Glow shadows on hover — primary CTA: hover:shadow-[0_0_24px_4px_rgba(255,255,255,0.25)]; secondary: hover:shadow-[inset_0_1px_1px_rgba(255,255,255,0.2),0_0_20px_2px_rgba(255,255,255,0.07)]. Glow without color."

### Layer 5 — Nav link color hover

- Nav links: `text-white/70 hover:text-white transition-colors duration-200`. Standard 200ms color fade from 70% white to 100%. No translation, no scale — color only.

### Motion that's missing

- **No `prefers-reduced-motion` fallback.** Same gap as LinkFlow (#12) and design 01. The Boomerang is continuous ambient motion; the parallax tracks cursor; the entrance is a 1-second fade. Motion-sensitive users get a permanent ping-pong + cursor-tied drift + delayed-content reveal. Critical accessibility omission.
- **No `:focus-visible` rings** specified on nav links or any CTA. Keyboard users get default focus rings (browser-styled, which look bad on this design).
- **No video poster.** Slow connections see a black field until the video buffers enough for capture to begin.

## Interaction patterns

- **Triangulated bottom row** — three zones: tagline-left, CTAs-center, tagline-right. Sits below the massive hero title. The CTAs are absolutely positioned to `bottom-0` and `left-1/2 -translate-x-1/2`, so they sit slightly lower than the taglines (which sit on the natural `items-end` baseline). The brief structures this as a `flex items-end justify-between` parent with a centered absolute overlay — a clean pattern for "two corner items + one centered cluster."
- **Dual CTA pattern** — primary (white pill, "Start generating") + secondary (liquid-glass pill, "See templates"). The brief flags this explicitly as a recurring pattern: "Dual CTA pattern — primary white pill + secondary liquid-glass." Same hierarchy as design 01's "Claim a Spot" + "Watch teaser." This is the **batch's default CTA pair**.
- **Nav-embedded CTA** — the "Try it free" button sits inside the nav pill, separated from the nav links by a `gap-3 ml-4` cluster on the right. Same pattern as design 01 (where the white CTA pill is nested inside the glass nav pill) and LinkFlow (#12 with its asymmetric `pl-6 pr-1` pill). Treating the nav as a container with an embedded CTA is now a confirmed batch convention.
- **Logo + nav links inline** — the LogoMark sits at the left of the same pill, followed by 5 nav links in `flex items-center gap-5`, then the right cluster (`flex items-center gap-3 ml-4`) with "Sign in" + "Try it free." The pill contains everything; there's no separate left logo/right CTA split as in standard nav.
- **Cursor parallax as ambient interaction** — the video drifts in response to mouse position, even without any deliberate hover or click. This is a **passive ambient interaction**, not triggered by a target element. Distinct from the explicit hover-scale CTAs. The user might not consciously notice the parallax for several seconds, then realize the video is following the cursor.
- **No mobile nav pattern specified.** The nav pill is `whitespace-nowrap` which guards against text wrapping but does nothing for narrow viewports. On a 360px screen, the pill (LogoMark + 5 nav links + 2 right-cluster items) would overflow horizontally and either truncate or push content offscreen. Same gap as design 01.

## Information architecture

- **Single-page hero, no scroll story below.** `min-h-screen` not `h-screen` — meaning the viewport is the minimum, but content can extend further. Since the brief specifies only hero content, the page is effectively a one-screen brand statement.
- **Nav links:** Gallery, Styles, API, Pricing, Blog. Five items. The vocabulary is **AI-product positioning**:
  - "Gallery" — examples / showcase.
  - "Styles" — preset categories (suggests the product can generate in multiple visual styles, e.g., photoreal, illustration, painting).
  - "API" — developer access, programmatic generation.
  - "Pricing" — paid tier.
  - "Blog" — content marketing / SEO.
- **Implied product:** an AI image generation tool with a gallery of examples, multiple style presets, an API for developers, and a freemium model ("Try it free"). The bottom tagline mentions "Forma's AI" — suggesting the product is named "Forma" internally even though the wordmark says "MicroVisuals" (the brand name). This is a slight IA inconsistency — possibly intentional (product = MicroVisuals, AI engine = Forma) or possibly a leftover from a template.
- **Tagline structure:**
  - Left tagline: "Forma's AI understands context, composition, and style like a creative director would."
  - Right tagline: "Describe what you see in your head — get images that actually match."
- The two taglines play **complementary positioning roles**: left = capability ("understands context, composition, style"), right = outcome ("get images that actually match"). Reads as a deliberate split between **product intelligence** and **product result**, each shown briefly at the page edges.

## Copy & voice

- **Wordmark:** "MicroVisuals" — compound noun, no space, italicized serif. "Micro" + "Visuals" reads as "small visuals" / "fine-detail imagery" / "precise visual generation." Lowercase-italic implies craft, not corporate. Compare to typical AI brand names (Midjourney, Runway, Stable Diffusion) — MicroVisuals positions as **precision-craft**, not magic / cinema / open-source.
- **Brand name vs. AI name discrepancy:** The wordmark is "MicroVisuals" but the bottom tagline references "Forma's AI" — so the brand is MicroVisuals and the AI engine is named Forma. Either (1) intentional (product/engine bifurcation, same as LinkFlow™/FluxEngine™) or (2) a copy inconsistency carried over from a template. The brief doesn't resolve this. **Likely intentional** given the LinkFlow pattern.
- **Left tagline:** "Forma's AI understands context, composition, and style like a creative director would." — three nouns ("context, composition, style") followed by a simile ("like a creative director"). The simile is the move: positioning the AI not as a "tool" or "model" but as a **collaborator with taste**. Creative-director framing is the premium move (vs. "designer," "artist," "assistant").
- **Right tagline:** "Describe what you see in your head — get images that actually match." — em-dash separates premise from outcome. "Actually match" is the differentiator-claim: implicitly accusing competitors of *not* matching what users describe. This is a 2025-2026 trope in AI-image marketing (prompt-faithfulness is the new benchmark battleground; "actually match" is a hit-and-run at Midjourney + DALL-E's reputation for liberal interpretation).
- **Primary CTA:** "Start generating" — imperative verb-only ("Start"), no object, no "free trial" qualifier. Confident: the user knows what they're starting.
- **Secondary CTA:** "See templates" — softer imperative, lower-stakes ("See" not "Try"). Suggests pre-made starting points for users who don't have a prompt yet.
- **Nav CTAs:** "Sign in" (existing user) + "Try it free" (new user) — clean SaaS standard. The "Try it free" wording is more inviting than "Sign up" — emphasis on no-commitment trial.

**Brand voice tell:** the writing is **light, confident, slightly literary** (em-dash, "creative director" simile, "actually match" as a sly accusation). Not casual-bro ("Make AI art!"), not corporate ("Generative AI image platform"), not raw-functional ("Text-to-image generator"). This is the **paco.me / family.co tone** — premium SaaS that respects the reader's intelligence.

**Three best lines verbatim:**
1. "Forma's AI understands context, composition, and style like a creative director would." — capability + simile.
2. "Describe what you see in your head — get images that actually match." — premise + outcome, with the sly "actually."
3. "Start generating" — confident CTA, no qualifiers.

## Tech signals

- **Stack:** Vite + React + TypeScript + Tailwind CSS + GSAP + lucide-react. **GSAP is the only animation library** — no Motion, no Motion One, no Framer Motion. The brief is explicit: "No other UI libraries." GSAP is here specifically for `gsap.set()` as a transform setter, not for its tween engine.
- **`requestVideoFrameCallback` + rAF fallback** — same feature-detect pattern as LinkFlow (#12). Reuses the modern correct API for frame-accurate capture. Same caveats: Chrome 83+, Safari 15.4+, Firefox behind flag.
- **`crossOrigin="anonymous"`** on the video — required for `ctx.drawImage(video, ...)` to avoid canvas tainting. **CloudFront origin must serve `Access-Control-Allow-Origin: *`** for this to work; otherwise the canvas taints silently and the boomerang stops rendering.
- **CloudFront-hosted MP4** (`d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`). Same CloudFront origin as design 01 + the rest of the motionsites.ai batch. **Confirms MicroVisuals is in the motionsites.ai batch family**. Design 13 NHM used Cloudinary; design 14 returns to CloudFront. The brief notes: "back to motionsites.ai batch family (after NHM was Cloudinary)."
- **MAX_WIDTH 960** — same memory budget knob as LinkFlow (#12). 960px × 540px × 4 bytes = ~2MB per frame. At 30fps × 30s source = ~300MB canvas memory. Same trade-off.
- **30fps render loop** — `interval = 1000/30 ≈ 33.3ms`. Same playback cap as LinkFlow.
- **Fixed video bg with `scale-[1.08]`** — the 1.08x scale gives the parallax `strength: 20` enough bleed room to translate without revealing the page background underneath. Math: 1920 × 1.08 = 2073.6, so 76.8px of extra width centered, or 38.4px each side. The 20px max parallax translation never escapes this bleed zone. (For Y: 1080 × 1.08 = 1166.4, 43.2px each side — also safe.)
- **`origin-center` on the video bg** — the scale transform origins from center, so the 1.08x scale grows equally in all four directions.
- **Two-canvas-ref pattern** — `videoRef` (HTMLVideoElement), `videoBgRef` (HTMLDivElement, the parallax target), `displayCanvasRef` (HTMLCanvasElement). Three refs, three responsibilities: source, parallax wrapper, output canvas. Cleaner than LinkFlow's two-ref setup because the parallax target needs its own ref (the wrapper div, not the canvas or video).
- **Mount effect for `framesReady` switch** — same display-toggle pattern as LinkFlow: `style={{ display: framesReady ? 'none' : 'block' }}` on video, opposite on canvas. The brief notes: "The video element stays mounted (hidden once `framesReady`) so the canvas keeps drawing snapshots." This is important — the source video element must stay in the DOM so the canvas-from-video pipeline keeps a valid frame source if needed (though in this implementation, frames are already captured to memory, so the video could technically be unmounted; keeping it mounted is defensive).
- **`gsap.set()` instead of `gsap.to()`** — instantaneous setter, no tween. The manual lerp in the rAF loop is the smoothing. Using GSAP this way is a **slight overkill** (could be `el.style.transform = ...`), but GSAP's transform cache + matrix update is more efficient than naive style manipulation in tight rAF loops.
- **Inline `style={{ top: '126px' }}`** for the hero title — not a Tailwind class. The brief uses inline style to specify the exact pixel offset. 126px puts the hero title's top edge just below the nav pill (which starts at top-5 = 20px and has a height of roughly 50-60px including padding, so the bottom edge is ~70-80px; 126px gives ~50px of breathing room below the nav). This is **deliberate visual rhythm**, not arbitrary.
- **Dirtyline font @font-face loaded but never used** — dead payload, ~30-60KB. Same anti-pattern as LinkFlow's Inter weights.

## What's reusable

1. **The Boomerang + GSAP-parallax compound technique.** Lift both layers together: the BoomerangVideoBg from LinkFlow (#12) + a fixed-position wrapper with `scale-[1.08]` + a `mousemove → gsap.set()` parallax with lerp 0.06 and strength 20. Works wherever the video is the focal element and you want subtle ambient response to cursor without scroll. The compound effect feels markedly more "alive" than the boomerang alone.
2. **`clamp(96px, 18vw, 280px)` as a fluid hero word-mark size.** Replaces a 5-step Tailwind breakpoint ramp with a single CSS rule. Min/preferred/max calibrated so it scales smoothly from mobile (96px floor) to ultra-wide (280px cap). Pair with `line-height: 0.92` and `letter-spacing: -0.02em` for Instrument Serif italic.
3. **The two-variant liquid-glass utility pair** — `.liquid-glass` (blur 4px, rim 0.45/0.15) for chrome + `.liquid-glass-strong` (blur 50px, rim 0.5/0.2 + outer shadow) for emphasis CTAs. **Byte-for-byte identical to design 01.** This is the batch-shared utility — copy the CSS into any new project as a starting point.
4. **9999px default border-radius override.** `borderRadius: { DEFAULT: '9999px' }` in `tailwind.config.js`. Every `rounded` class becomes pill. Aggressive but commits the design to a single corner language. Batch signature.
5. **Glow-without-color hover shadows.** `hover:shadow-[0_0_24px_4px_rgba(255,255,255,0.25)]` (primary), `hover:shadow-[inset_0_1px_1px_rgba(255,255,255,0.2),0_0_20px_2px_rgba(255,255,255,0.07)]` (secondary). White luminance glow at varying opacity (25% / 12% / 7%) as visual hierarchy. Avoids the cliché of "add a brand-color glow on hover" and reads cleaner.
6. **Dual CTA pattern** — primary white pill + secondary liquid-glass pill, with shared `hover:scale-[1.03]` + `active:scale-[0.97]`. Now confirmed across design 01, design 12 (less explicit), and design 14. **Batch default CTA pair.**
7. **Nav-embedded CTA inside the pill.** Treat the nav as a container; the right-edge CTA is part of the container, not a separate floating button. Pattern shared with design 01 and design 12.
8. **Triangulated bottom row** — `flex items-end justify-between` with a `left-1/2 -translate-x-1/2 absolute` centered overlay. Three zones: left tagline + center CTA cluster + right tagline. Reusable wherever you have two corner annotations and one centered action.
9. **Fixed `top: 126px` hero title (anchored, not centered).** Breaks the convention of centering the hero word-mark. Frees the middle of the viewport for the background to dominate. Combine with a bottom-anchored CTA row for a top-and-bottom-bracketed layout.
10. **Opacity-tier text color on pure black** — `text-white / text-white/70 / text-white/75 / text-white/90` instead of a gray ramp. Works because the video underneath varies in tone, so opacity gives different reads on different frames. No gray colors to maintain.
11. **GSAP as a transform setter, not a tween engine.** When you need cached, performant transform updates in a tight rAF loop, `gsap.set()` is faster than naive `style.transform = ...` and lighter than `gsap.to()`. Lerp the values yourself in JS; let GSAP just write the matrix.
12. **`requestVideoFrameCallback` + rAF fallback** as a feature-detect pattern. Same as LinkFlow's catalogue, but now confirmed reusable across two batch designs.

## What's NOT working

1. **No `prefers-reduced-motion` fallback.** Three motion layers — Boomerang, parallax, mount-fade — all run unconditionally. Motion-sensitive users get a permanent ping-pong video + cursor-tied drift + 1-second content reveal. The Boomerang should freeze on a poster frame; the parallax should disable entirely; the mount-fade should skip to the final state.
2. **No `:focus-visible` rings** specified on any nav link or CTA. Keyboard users get default browser focus rings (which look bad on a black background with white CTAs).
3. **Memory cost of Boomerang.** Same as LinkFlow — a 30s × 540p × 30fps source = ~300MB of canvas memory. On low-end devices (4GB Chromebook, older iPad), tab eviction risk. Needs a max-frames cap.
4. **No video poster.** Slow connections see a black field until the video buffers enough for capture to begin. Should set a poster matching the first frame for LCP and `prefers-reduced-motion` fallback.
5. **CORS dependency.** If the CloudFront origin loses its `Access-Control-Allow-Origin` header, the canvas taints and the boomerang stops rendering — but the user just sees the (already-played-once) source video frozen on its last frame. Silent failure. Needs an error fallback.
6. **Boomerang only works for direction-agnostic content.** Same caveat as LinkFlow — directional motion (walking, water, smoke) looks wrong reversed. The source video has to be chosen for this constraint. The brief doesn't show the actual video content, so we can't verify.
7. **Dirtyline font loaded but unused** — ~30-60KB of dead payload. Either use it (in a future section / animated word-mark) or strip the `@font-face`. Same anti-pattern as LinkFlow's unused Inter.
8. **No mobile nav pattern.** The desktop pill nav contains LogoMark + 5 nav links + 2 right-cluster items, with `whitespace-nowrap`. On a 360px viewport, this overflows. The brief doesn't include a mobile drawer or hamburger pattern.
9. **Brand-name inconsistency.** Wordmark says "MicroVisuals" but bottom tagline says "Forma's AI." Could be intentional (parent + engine) but not resolved in the brief.
10. **GSAP is loaded just for `gsap.set()`.** Adds ~60KB minified to the bundle for what could be done with raw `style.transform = ...`. Trade-off: GSAP's transform cache is faster in tight rAF loops, but the bundle cost is real. For a hero-only page, it might not be worth it — a `lerp` + `requestAnimationFrame` + manual style update is ~20 lines of code.
11. **Hero title at `top: 126px` is an inline style, not a Tailwind class.** Could be `top-[126px]` or extracted to a CSS variable. Inline styles are harder to override in responsive scenarios; brief doesn't show what happens at narrow viewports (where 126px might be too low or too high).
12. **Boomerang initial play-through is full-quality video, then switches to canvas raster at MAX_WIDTH 960.** If the source video is higher resolution than 960px, there's a quality drop at the switch — same caveat as LinkFlow. The brief doesn't specify source resolution; if it's 1080p, the drop is visible on retina displays.
13. **No `aria-label` on the LogoMark SVG.** Screen readers will read it as "image" or skip it. Should have `<svg role="img" aria-label="MicroVisuals logo">`.

## Steal-list for future builds

- **The Boomerang + GSAP-parallax compound hero** — full recipe: fixed video bg at `scale-[1.08]`, BoomerangVideoBg with MAX_WIDTH 960 + 30fps + `requestVideoFrameCallback` capture, GSAP mouse parallax with strength 20 + lerp 0.06 + `gsap.set()` updates. Subcategory: "Boomerang-plus-Parallax."
- **`clamp(96px, 18vw, 280px)` fluid word-mark sizing** — one CSS rule covers the full viewport range with an Instrument Serif italic word-mark.
- **Liquid-glass `.liquid-glass` + `.liquid-glass-strong` pair** — copy the CSS verbatim. Batch-shared utility.
- **9999px default border-radius override in Tailwind config.** Commits the design to pill corners.
- **Glow-without-color hover shadows** — white luminance glow at varying intensity (25% / 12% / 7%) as CTA hierarchy. No brand-color glows.
- **Dual CTA pattern** — primary white pill + secondary liquid-glass pill, both with `hover:scale-[1.03]` + `active:scale-[0.97]`.
- **Nav-embedded CTA inside the pill** — treat the nav container as the parent of an inline CTA.
- **Top-anchored fixed hero title (`top: 126px`)** + bottom-anchored content row. Top + bottom bracketing, middle for the video.
- **Triangulated bottom row** — left tagline + center CTAs + right tagline.
- **Instrument Serif italic + Barlow** pairing — confirmed batch motif (designs 01, 13, 14).
- **Opacity-tier whites on black** — no gray ramp needed when the background is a video.
- **GSAP as a transform setter** — `gsap.set()` for tight rAF loops where you've already done the lerp.

## Subcategory notes (for synthesizer)

**Subcategory: "Boomerang-plus-Parallax video background"** — direct evolution of LinkFlow (#12)'s Boomerang technique with a GSAP mouse parallax layer on top. The boomerang handles the loop; the parallax handles the ambient response to cursor. Together they create an effect that feels markedly more "alive" than either alone. **First instance in the batch.** Likely indicates the motionsites.ai batch is iterating on shared components, layering new techniques onto established ones.

**Confirmed batch dialect:** The combination of (a) Instrument Serif italic display + Barlow body, (b) `.liquid-glass` + `.liquid-glass-strong` pair, (c) 9999px default border-radius, (d) CloudFront-hosted video, (e) dual CTA pattern (primary white + secondary glass) is now confirmed across **at least designs 01 and 14** with strong overlap. This is no longer a coincidence — it's a recognizable **motionsites.ai design system**. Future designs in this batch should be checked against this dialect.

**Confirmed batch pattern:** **The Boomerang technique (canvas-rebuilt video, 30fps ping-pong, `requestVideoFrameCallback` capture, MAX_WIDTH 960)** is shared across designs 12 and 14 — same implementation, same constants, same caveats. **This is a batch-level pattern signature.** A shared component is likely being lifted between projects. Future designs in this batch that include a video background should be checked for this same implementation.

**Subcategory: "Latent font" anti-pattern** — fonts loaded but unused. Both LinkFlow (Inter weights 300-700) and MicroVisuals (Dirtyline 36 Days of Type) ship a webfont in the page payload but never render it. Either templated scaffolding or future-reserved. Either way: bandwidth waste. Recurring issue across the batch.

**Subcategory: "Top-anchored hero title"** — breaks the centered-word-mark convention by fixing the title at `top: 126px` rather than the vertical center. Frees the middle of the viewport for video / background to dominate. Pair with a bottom-anchored content row for top-and-bottom bracketing. Distinct from design 01 (centered hero stack) and LinkFlow (centered hero copy with bottom-edge CTAs).

## Open questions

- **Source video duration and frame count?** Needed for memory cost math. At 30fps × 30s = ~300MB; at 5s = ~50MB.
- **Source video content?** Boomerang only works for direction-agnostic content. Is this abstract / ambient (compatible) or directional (incompatible)?
- **Is the CloudFront origin configured for `Access-Control-Allow-Origin: *`?** If not, the canvas taints and the boomerang fails silently.
- **What's the relationship between "MicroVisuals" (wordmark) and "Forma" (mentioned in tagline)?** Brand + AI engine bifurcation (LinkFlow™ + FluxEngine™ pattern), or copy inconsistency from a template?
- **Is Dirtyline reserved for a future surface?** A mobile drawer, a "Gallery" section, an animated secondary word-mark? Or is it dead payload?
- **What's the mobile nav pattern?** The pill `whitespace-nowrap` overflows below ~640px. No drawer/hamburger spec.
- **`prefers-reduced-motion` fallback** for all three motion layers (Boomerang, parallax, mount-fade) — what's the static state?
- **Memory ceiling?** Same question as LinkFlow — should there be a frame-count cap?
- **What happens on click of the nav links** (Gallery / Styles / API / Pricing / Blog)? Hero-only page implies these route elsewhere — to separate pages? Anchors? The brief stops at the hero.
- **What happens on click of "Start generating"?** Auth flow? Generator UI? Modal? The brief doesn't extend past the CTA.
- **Is the GSAP dependency justified for just `gsap.set()`?** Could be replaced with ~20 lines of raw JS. Trade-off worth examining.
- **Hero title `top: 126px` — does this hold at narrow viewports?** Below ~768px, 126px might be too low (cramped against the bottom row) or too high (gap between nav and title too tight).

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
