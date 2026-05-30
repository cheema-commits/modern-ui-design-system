# TOONHUB — Design Extraction

**Source:** User paste, batch 1, item 2 of 56
**Captured:** 2026-05-28
**Category:** Hero / 3D figurine carousel / E-commerce-adjacent
**One-line essence:** Saturated character carousel where bg, scale, blur, and position crossfade as one.

## First impression

A loud, saturated, full-bleed hero where a giant ghost word "3D SHAPE" sits behind a hero character figurine that grows out of the bottom edge, flanked by two smaller blurred siblings and one tiny "back" duplicate. The whole canvas — background color, character scales, blurs, and horizontal positions — recomposes in a single 650ms motion when you tap an arrow. It reads less like a website and more like a toy display case: each click swaps the merchandise color story, top to bottom, in one breath.

## Layout & composition

- Single `h-100vh` hero, **no grid system** — everything is absolute-positioned by role.
- Four character images are placed by *role* (center / left / right / back), and the same DOM nodes simply re-target their styles when `activeIndex` rotates. The DOM order is stable; only the role mapping moves.
- Giant text behind characters anchored at `top: 18%`, horizontally centered via `inset-x-0 flex items-center justify-center`.
- Brand label pinned `absolute top-6 left-4 sm:left-8` (z 60).
- Title block + nav buttons pinned `absolute bottom-6 left-4 sm:bottom-20 sm:left-24`, `maxWidth: 320px` (z 60).
- "DISCOVER IT" link pinned `absolute bottom-6 right-4 sm:bottom-20 sm:right-10` (z 60).
- Z-order is the composition's spine: grain 50 → UI chrome 60 → center character 20 → left/right 10 → back 5 → ghost text 2. The center figurine sits *in front of* the ghost text while the back duplicate sits behind it, creating a faint depth illusion without 3D.
- Container queries: none. Viewport-driven via `isMobile = window.innerWidth < 640`, recomputed on resize. The mobile layout reflows the roles down (`bottom: 22%` for center vs `0` desktop) and shrinks all scales.

The composition is **role-driven, not grid-driven** — this is the whole trick. The "carousel" never literally moves; the four slots stay, and the *identity* assigned to each slot rotates.

## Typography

- **Display:** Anton — used for the giant ghost "3D SHAPE" at `clamp(90px, 28vw, 380px)`, weight 900, `letterSpacing: -0.02em`, lineHeight 1, uppercase, white. This is the load-bearing typographic moment.
- **Display secondary:** Anton again for the bottom-right "DISCOVER IT" at `clamp(20px, 4vw, 56px)`, weight 400 (much lighter cut), `letterSpacing: -0.02em`. Same family, two roles — display ghost and display CTA.
- **Body:** Inter, weights 400 / 500 / 600 / 700, loaded via Google Fonts in `index.html`.
- **Brand label:** Inter `text-xs font-semibold uppercase`, `letterSpacing 0.18em` — standard caps-with-extra-tracking treatment from the foundations file.
- **Section title:** Inter `text-base sm:text-[22px]`, bold uppercase, `letterSpacing 0.02em`.
- **Body paragraph:** Inter `text-xs sm:text-sm`, opacity 0.85, lineHeight 1.6.
- Display ghost text uses Anton-900 — Anton is already condensed and aggressive at regular weight, so 900 is pushed past where most designers stop. Anton + giant size + `-0.02em` tracking + white-on-saturated is the entire poster-art reference.

Anton is the unusual choice — it's a condensed display sans typically associated with editorial / poster work, not product UI. Pairing it with Inter (humanist, balanced) lets Anton carry 100% of the personality while Inter does the legible work.

## Color

- Background color is **driven by the active image's `bg` field**, not a static brand color. The four backgrounds:
  - `#F4845F` — warm coral / orange
  - `#6BBF7A` — soft green
  - `#E882B4` — pink
  - `#6EB5FF` — sky blue
- Each image also ships a `panel` color (`#F79B7F`, `#85CC92`, `#ED9DC4`, `#8DC4FF`) — these aren't used by the hero spec but exist on the data object, hinting at downstream sections.
- Transition: `background-color 650ms cubic-bezier(0.4, 0, 0.2, 1)` — Material's standard ease-in-out curve.
- All four bgs share a similar perceptual lightness (around L≈70 OKLCH) — that's why white text holds up across all four without re-tinting. This is a hidden discipline: the palette was picked so the type system doesn't need to react.
- Every text and chrome element is **white** (with opacity modulations: 0.85 body, 0.9 brand label, 0.95 title and CTA, 1 ghost text). No semantic colors, no accent — the saturated bg *is* the accent.
- Grain overlay: SVG `fractalNoise`, `baseFrequency=0.9`, `numOctaves=4`, internal opacity 0.08, container opacity 0.4, tiled `200px 200px`. This is straight out of the foundations playbook for "warm up flat color and kill banding."

The whole color system is: 4 hues + white + grain. No dark mode, no semantic ramps. The brief inverts the "one brand color held religiously" principle by having **four equally-weighted brand colors** the user steps through.

## Motion

The 650ms simultaneous crossfade is the entire interaction model.

- **Curve:** `cubic-bezier(0.4, 0, 0.2, 1)` everywhere — background-color, transform, filter, opacity, left. Material standard ease-in-out, no spring. Consistent curve = consistent personality.
- **Duration:** 650ms is on the slow end of UI motion (foundations says 150–400ms for UI). This is deliberate — the transition is **narrative**, not stateful. The viewer needs time to track all four characters reassigning roles at once.
- **Animated properties per image:**
  - `transform`: `translateX(-50%) scale(<role>)` — center 1.68 desktop / 1.25 mobile, others 1.0
  - `filter: blur(<role>)` — center 0, left/right 2px, back 4px
  - `opacity` — center 1, left/right 0.85, back 1 (back is fully opaque but small + blurred)
  - `left` — center 50%, left 30% (desktop) / 20% (mobile), right 70%/80%, back 50%
- **Lock:** `isAnimating` boolean prevents click spam. Set to `true` on navigate, released via `setTimeout` after 650ms. Standard pattern, but critically it's a boolean lock and not a queue — extra clicks during animation are **dropped**, not buffered. This trades responsiveness for predictability.
- **GPU hints:** `willChange: transform, filter, opacity` on every image. Foundations explicitly warn against `will-change` on idle elements — here it's always on, which is a tradeoff for animation smoothness over memory.
- **No reduced-motion fallback** in the brief. Notable omission — at 650ms with blur and scale transitions, vestibular-sensitive users would want this.
- **No spring physics, no overshoot, no stagger.** Every property animates on the same curve over the same duration starting at the same moment. The visual effect is that all four characters and the background **breathe as one body**.

## Interaction patterns

- Two circular nav buttons (`w-12 h-12` mobile / `w-16 h-16` desktop), 2px white border, transparent background, white icon.
- Icons: `ArrowLeft` / `ArrowRight` from `lucide-react`, size 26, strokeWidth 2.25 (thicker than default 2 — reads more confident at this scale).
- Hover: `scale 1.08` + background `rgba(255, 255, 255, 0.12)`. 1.08 is on the louder end of foundation guidance (1.02–1.05 typical) but appropriate for a playful brand.
- Transitions: `transform 150ms, background-color 150ms` — fast, snappy, no easing specified (defaults to ease).
- Click handlers call `navigate('prev')` / `navigate('next')`, which advance `activeIndex` modulo 4. Wraps in both directions.
- No keyboard nav specified (arrow keys would be obvious), no touch swipe gesture, no auto-advance. The carousel is **strictly click-driven**.
- "DISCOVER IT" link: opacity `0.95 → 1` on hover over 200ms. Subtle. The arrow next to it doesn't independently animate.

## Information architecture

A single section with five content zones:

1. Top-left: brand label "TOONHUB" (caps, tracked)
2. Center (background): giant ghost "3D SHAPE"
3. Center (foreground): the four character figurines
4. Bottom-left: section title + testimonial paragraph + two nav buttons (vertical stack)
5. Bottom-right: "DISCOVER IT" CTA link

There's no nav, no logo mark, no search, no cart icon — extraordinary minimalism for something positioned as e-commerce-adjacent. The component is explicitly **just the hero**; whatever comes below (product grid, cart, checkout) is out of scope.

## Copy & voice

- **Brand label:** "TOONHUB" — single word, no tagline.
- **Background ghost text:** "3D SHAPE" — two words, generic and descriptive, exists mostly as visual mass not as message.
- **Section title:** "TOONHUB FIGURINES" — descriptive, capitalized.
- **Testimonial body:** *"The artwork is stunning, shipped fully prepared. The finish is a vision, the 3D craft is flawless. Many thanks! Wishing you the win. Order now."*
- **CTA:** "DISCOVER IT" — the verb "discover" is loose for what's almost certainly a product browse; it gestures at curation.

Tone: bold, playful, slightly broken English in the testimonial ("Wishing you the win"). The voice is closer to a Shopify drop store than a SaaS marketing page — direct, exclamatory, low pretense.

**3 best lines verbatim:**
1. "The 3D craft is flawless. Many thanks!"
2. "Wishing you the win. Order now."
3. "DISCOVER IT"

## Tech signals

- **Stack:** React 18 + TypeScript + Vite + Tailwind CSS + `lucide-react`.
- **Fonts:** Google Fonts CDN via `<link>` in `index.html` (Anton + Inter weights 400/500/600/700). No subsetting, no self-hosting — foundations would push back here for LCP.
- **Images:** Hosted on figma.site CDN (`fifth-gentle-45902158.figma.site/_components/...`). Hashed asset paths suggest static-export from Figma's site export feature. PNG format (not AVIF/WebP) — another perf trade-off.
- **Preloading:** `new Image()` for all 4 on mount. Inline JS preload, not `<link rel="preload">` — works but doesn't participate in the resource priority queue.
- **Grain:** Inline SVG data URI with `fractalNoise` filter. Cheap, dependency-free, scales infinitely.
- **State management:** Pure `useState` — `activeIndex`, `isAnimating`, `isMobile`. No external store, no reducer. Right-sized for the surface area.
- **Responsive:** `window.innerWidth < 640` boolean breakpoint computed in JS and stored in state, with a `resize` listener. Foundations would prefer CSS media queries / container queries here, but the role-based styles need JS-driven values (scale, height, bottom in different units) so this is justified.
- **CSS approach:** Tailwind utility classes for chrome, inline `style={}` objects for the role-driven animated properties. Pragmatic split — animation values that need to come from JS state shouldn't be Tailwind.

## What's reusable

1. **Role-based carousel pattern** — keep N stable DOM nodes, rotate a `role` mapping (`center/left/right/back`) derived from `activeIndex`. Animate the per-role style block, not a transform on a track. Beats traditional translateX-on-a-strip for asymmetric stages.
2. **Background-color-as-content** — store a `bg` color on each data item and animate `background-color` on the shell along with the content. Cheap and impactful for product carousels, theme switchers, season pickers.
3. **isAnimating boolean lock** with `setTimeout` matching the transition duration — drop-don't-queue rapid input handling. Three lines of code, prevents an entire class of broken states.
4. **Anton + Inter pairing** for "poster-meets-product" — Anton-900 ghost text behind subject, Inter for everything else. Two-family system with extreme weight contrast.
5. **Ghost text behind subject** — display text at `clamp(90px, 28vw, 380px)` positioned absolutely, lower z-index than the subject, full opacity (not faded). It's not a watermark; it's a stage backdrop.
6. **fractalNoise grain at `baseFrequency=0.9, numOctaves=4`, container opacity 0.4** — reusable plug-and-play grain layer that works on any saturated bg.
7. **White-only chrome on saturated bg** — when the bg system is several equally-weighted hues, lock typography to white and modulate via opacity (0.85 / 0.9 / 0.95 / 1) instead of switching colors per state.
8. **Same-curve choreography** — animate all properties (`transform`, `filter`, `opacity`, `left`, `background-color`) on the same `cubic-bezier(0.4, 0, 0.2, 1)` over the same `650ms`. Removes the "different things ending at different times" anxiety that wrecks most multi-property animations.
9. **Mobile/desktop role styles co-located via a JS `isMobile` boolean** — keeps each role's complete style declaration in one place instead of duplicating media queries across `transform`, `height`, `bottom`, etc.
10. **strokeWidth 2.25 on lucide icons** — a quarter-step bolder than default. Small detail, but at large circle-button sizes the default 2 reads slightly thin.

## What's NOT working

1. **No reduced-motion fallback.** 650ms simultaneous scale + blur + position change is exactly the kind of motion that triggers vestibular discomfort. The brief doesn't mention `prefers-reduced-motion`. Trivial to add — crossfade only when reduced motion is set.
2. **`willChange` permanently set on all four images.** Foundations explicitly warn against this — `will-change` is meant to be applied just-in-time. Always-on `will-change: transform, filter, opacity` on four large PNGs is a sustained memory cost for an animation that fires only on click.
3. **No keyboard navigation, no touch swipe, no auto-advance, no progress indicators.** Click-only on two buttons is fine for desktop demo but ungenerous on mobile. Foundations would push for at least a swipe gesture and dot indicators showing position 1/4.

## Steal-list for future builds

- **Hero recipe (role-based carousel):** stable DOM, rotating role mapping, role-driven styles, modulo wrap.
- **Color choreography recipe:** ship a `bg` color with every data item; animate `background-color` on the shell with the same curve as everything else; pick bgs at similar perceptual lightness so chrome can stay one color.
- **Motion recipe (simultaneous multi-property crossfade):** same curve, same duration, same start moment across `transform`, `filter`, `opacity`, `left`, and shell `background-color`. Add `isAnimating` boolean lock matching the duration.
- **Type recipe (giant ghost text behind subject):** Anton-900 at `clamp(90px, 28vw, 380px)`, white, `-0.02em` tracking, anchored at `top: 18%`, lower z-index than subject, no blur or fade — full opacity behind a foreground that occludes it.
- **Bonus — quad-palette discipline:** if your brand has multiple equal hues (campaign-driven brands, kids' / playful brands, season-based product), pick them at matched perceptual lightness so one chrome color works on all.

## Open questions

- What's below the fold? The `panel` color on each item suggests a swatch / product strip somewhere downstream. Is the next section a per-product detail that uses `panel` as a card bg?
- Why no swipe gesture on mobile when this is screaming for one? Resource constraint or deliberate choice?
- The testimonial copy reads machine-translated ("Wishing you the win"). Is this localization showing through or stylistic choice?
- Why Anton-900 for ghost and Anton-400 for the CTA? Two cuts of the same family is unusual — was the CTA's lighter weight a legibility decision against the saturated bg?
- No price, no SKU, no "Add to cart" — at what point in the funnel does this hero actually live? Top of homepage? Or a transitional splash before a product listing?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
