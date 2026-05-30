# LinkFlow — Design Extraction

**Source:** User paste, batch 1, item 12 of 56
**Captured:** 2026-05-29
**Category:** Signal-routing / AI-integration product, hero-only page
**One-line essence:** A light + sage-green hero where the looping background video is rebuilt out of canvas-captured frames played forward-then-backward at 30fps — a seamless loop achieved by reversing, not restarting, with no JS animation library in sight.

## First impression

The page opens to ambient green motion behind a brand-pill nav and a centered two-tone headline — "Close the rift" in saturated dark green, "linking signals and action" in muted sage. The video is the protagonist of the surface, but its real trick is invisible: nothing ever loops. After one play-through, the source `<video>` is hidden, every frame becomes an `HTMLCanvasElement` in memory, and a 30fps render loop walks an index forward to the last frame and back to the first, ping-pong, indefinitely. There is no cut, no fade, no double-buffered crossfade — the loop seam has been engineered out of existence by replacing "restart at frame 0" with "reverse direction." Around this, the page sits in restraint: light cream-green canvas, Neue Haas Grotesk (not the batch-default Inter, not the batch's recurring Instrument Serif), all-CSS transitions, and a bottom-edge content distribution — a small `FluxEngine™` CTA block bottom-left, a `Play / How we build? / 1:35` cluster bottom-right. The fingerprint is engineering hidden inside a calm surface.

## Layout & composition

- Outer section: `relative w-full min-h-screen sm:h-screen overflow-hidden` — single viewport hero, no scroll story below. `min-h-screen` on mobile guards against the iOS safe-area collapse; `sm:h-screen` locks to viewport from `sm` up. Same recipe as SkyElite (#10) and Aethera (#04).
- Background: `BoomerangVideoBg` rendered as `absolute inset-0 w-full h-full` — covers the entire section. The video element and the canvas element occupy the same absolute layer, with one `display: none`-d depending on which phase of the boomerang lifecycle the component is in.
- Navbar: `absolute top-0`, padding `px-4 sm:px-6 md:px-10 py-4 sm:py-6`. Three-zone bar — left brand wordmark "LinkFlow™", center pill nav (desktop), right login/CTA cluster. The center pill is the visual interest: `bg-white/70 backdrop-blur-md rounded-full pl-6 pr-1 py-1 shadow-sm border border-white/60` — a partially-transparent rounded glass pill that floats on the video. This is the **only** glass surface on the page; everything else is opaque.
- Hero copy: centered, top-aligned with `pt-24 sm:pt-28 md:pt-32` (96px → 112px → 128px from the top). The headline is set with `text-[2rem] sm:text-4xl md:text-5xl lg:text-[4.75rem] xl:text-[5.25rem]`, `leading-[0.95]`, `letterSpacing: '-0.035em'` — a fluid type ramp from 32px on mobile to 84px on `xl`. The leading is set tighter than `leading-none` (which is 1.0 in Tailwind) at 0.95, which means lines slightly overlap their own line-box rather than just kissing — a stronger editorial tightness. Tracking is `-0.035em`, fixed flat across breakpoints (vs. the foundations recipe of `-0.02em at 32px → -0.04em at 64px → -0.06em at 128px`). On mobile this reads neutral; on `xl` this is slightly looser than the foundations curve.
- Bottom-edge content distribution: nothing in the lower-middle. Instead, an absolute bottom-left block (CTA, max-w-sm, z-10) and an absolute bottom-right cluster (`hidden sm:flex`, Play button + "How we build?" + "1:35" timestamp). Reading pattern: Z-traversal — eye lands on headline center, drops to bottom-left CTA, ends on bottom-right "watch the video" affordance.
- Reading pattern: anti-Z — header → centered heading → bottom corners. The middle band stays open to let the boomerang motion breathe.

## Typography

- **Neue Haas Grotesk** is the protagonist. First appearance of this face in the batch — designs 01-11 have all used Inter, Geist, Instrument Serif, or Plus Jakarta Sans. The brief loads two cuts: `Neue Haas Grotesk Display Pro 55 Roman` (display) and `Neue Haas Grotesk Text Pro` (text). The body stack falls through `Helvetica Neue → Helvetica → Arial → sans-serif`, so even if the webfont fails the metrics stay close.
- Why Neue Haas Grotesk matters here: it's a Christian Schwartz redesign of original Haas Grotesk (the ancestor of Helvetica). It signals **deliberate, expensive, design-engineer-grade typeface decision** — not "we'll use Inter and ship." The face is loaded via `db.onlinewebfonts.com` (a rehost service, not the official Linotype/Monotype delivery) — that's a licensing-gray-area choice for production but a fine prototype move.
- Headline: `text-[2rem]` (32px) → `sm:text-4xl` (36px) → `md:text-5xl` (48px) → `lg:text-[4.75rem]` (76px) → `xl:text-[5.25rem]` (84px). Five-step fluid ramp via Tailwind breakpoints rather than `clamp()`. `leading-[0.95]` and `letterSpacing: '-0.035em'`. Weight: implied default for Neue Haas Display Pro 55 Roman (≈ Regular / 400). Holding at Regular weight on a 84px display is restrained — most batch designs push to 500–600 for display. The face does the work without bolding.
- **Two-tone heading split:** "Close the rift" in `#336443` (saturated dark green, the "primary" heading tier), "linking signals and action" in `#85AB8B` (muted sage, the "secondary" heading tier). Same size, same weight, same tracking, same leading — only color separates them. The eye reads first phrase as the **claim** and second phrase as the **completion** because saturated text reads forward, desaturated reads back. This is the **same depth-by-color trick** SkyElite (#10) uses on its "Premium. / Accessible." headline, except SkyElite uses a lightness step (gray-500 → near-black navy) and LinkFlow uses a saturation step (dark green → muted sage). Two flavors of the same pattern; LinkFlow's flavor is **brand-specific** (you can only do it if your brand color has a saturation ramp that holds together), SkyElite's flavor is **always available** (gray-on-dark works on any palette).
- Body / CTA text: `font-family: Neue Haas Grotesk Display Pro 55 Roman, Neue Haas Grotesk Text Pro, Helvetica Neue, Helvetica, Arial, sans-serif`. The `Display Pro 55 Roman` cut is named first even for body — slightly unusual (Display cuts are tuned for ≥28pt). At 16px body this means the Display cut is being used out-of-spec; in practice with modern OpenType most users won't notice, but a stricter brand build would route body through `Text Pro` first and Display only for the headline.
- The `Inter` weights 300/400/500/600/700 are also loaded in `index.html` but never used in the brief. Either historical baggage from a scaffolded template, or a fallback hedge if Neue Haas fails to load. Either way: **dead payload** if not actually rendered.

Single most reusable typographic move: **two-tone headline split by saturation rather than by lightness** — `#336443` saturated dark green for the claim, `#85AB8B` muted sage for the completion. Cheap, on-brand, requires no second face or weight, communicates depth without using lightness contrast.

## Color

**First "light theme + green palette" hero in this batch.** Designs 04 (Aethera) and 05 (Velorah) were dark with cool/warm palettes. Design 10 (SkyElite) was light but pure greyscale + navy. Design 11 (VaultShield) was light + purple. LinkFlow is light + green — and not a saturated AI-tech green (CodeNest, SENTINEL-style #00FF7F-ish), but a **calmed, designer-green palette** with the saturated values pushed darker and the light values pushed greyer.

| Token | Hex | Role |
|---|---|---|
| Dark green text/buttons | `#1f2a1d` | Primary text on light surfaces; bottom-right button fill |
| Medium dark green | `#2d3a2a` | Body emphasis / secondary fill |
| Button hover | `#2a3827` | Hover state on dark-green CTAs |
| Body text green | `#4b5b47` | Body copy under headline |
| Heading primary (saturated) | `#336443` | "Close the rift" |
| Heading accent (muted) | `#85AB8B` | "linking signals and action" |
| Bottom-left text | `#3d5638` | FluxEngine CTA block body |
| Bottom-left button bg | `#3d5638` (hover `#2d4228`) | Try it Live button |

- **No pure white anywhere.** Even the pill nav uses `bg-white/70 backdrop-blur-md`, which lets the green video tint through. The brand stays in-key throughout the surface.
- **Five distinct greens in the brand palette.** That sounds like a lot, but they all share the same hue range (~95–135° in HSL, ~140–150° in OKLCH) — they're a single ramp, not five accents. Functions as a 5-step OKLCH-like ladder: `#85AB8B` (light tier) → `#3d5638` / `#336443` (mid) → `#4b5b47` (body) → `#2d3a2a` / `#1f2a1d` (dark tier). The Radix 12-step model would chart this neatly; LinkFlow has compressed it to 5 functional positions.
- **No accent.** No red, no orange, no warning yellow. The entire palette is greens-and-greens-and-the-video-frame. Restraint as identity — matches the foundations principle "one brand color held religiously."
- **The video provides the visual texture** that a flat palette would otherwise lack. Without the boomerang behind it, the page would read monotonous. The video is doing the work of a gradient mesh.
- **Glass surface:** only the desktop nav pill (`white/70 backdrop-blur-md`). Everything else is opaque. Glass discipline higher than VaultShield (#11) which uses glass on multiple cards.

Palette in three numbers: `#336443` (claim), `#85AB8B` (completion), `#1f2a1d` (text). The other five greens are derivative of this triangle.

## Motion

This is the **most distinctive motion entry in the batch so far.** Every other design in this batch uses either native MP4 loop (#10), JS crossfade-loop (#04, #09), or a static hero (#08). LinkFlow invents a third: **boomerang frame capture**.

### The Boomerang technique (signature finding)

**Phase 1 — Capture (one play-through):**
1. `<video>` element plays once, hidden behind `display: block` initially.
2. Every frame is captured into an `HTMLCanvasElement` (max-width 960px, with aspect ratio preserved) and pushed into `framesRef.current: HTMLCanvasElement[]`.
3. Frame timing uses `requestVideoFrameCallback` when available (Chrome, Safari ≥15.4, Firefox behind flag), with a `requestAnimationFrame` fallback for unsupported browsers. This is the **modern correct API for frame capture** — `requestVideoFrameCallback` fires once per decoded video frame, so you capture exactly what the user would see, no over- or under-sampling. The rAF fallback is best-effort (it'll capture at the display refresh rate, which may double-capture some frames at 60Hz / undersample at 30Hz video).
4. Deduplication: `if (video.currentTime === lastTime) return;` — skip duplicate frame writes from the same `video.currentTime`. Important for the rAF path which can fire faster than the video frame rate.
5. Capture stops on the `ended` event. The frames array is sealed into `framesRef.current` and `setFramesReady(true)` flips the component into the playback phase.

**Phase 2 — Playback (30fps, forward+backward, infinite):**
1. The `<video>` is hidden (`display: none`), the `<canvas>` is shown (`display: block`).
2. A `requestAnimationFrame` loop walks an index from 0 → length-1 → 0 → length-1 → ... at 30fps (gated by `if (now - last >= 1000/30)`).
3. At each boundary, the `direction` variable flips: `index >= frames.length - 1 → direction = -1`, `index <= 0 → direction = 1`.
4. The canvas just draws `frames[index]` — no interpolation, no blending. Each frame is a pre-rendered raster.

**Why this is fundamentally different from the batch's other loop solutions:**
- Aethera (#04) and Asme v2 (#09) hide the seam by **fading two video elements** — they crossfade from playback A to playback B at near-end-of-loop. The seam is masked behind opacity.
- SkyElite (#10) trusts the **native MP4 loop**. The seam is whatever the source video happens to be.
- LinkFlow **never reaches the seam.** When the last frame is hit, instead of restarting at frame 0, playback reverses to frame N-2, then N-3, etc. The transition from "going forward" to "going backward" is two consecutive frames that look almost identical (the video's last frame, replayed once), so the eye never notices the direction reversal. This is the **palindrome trick from Instagram Boomerang**, applied to a hero video background.

**Trade-offs:**
- **Memory cost:** 960px × (height) × 4 bytes per pixel × (frames). At 540p × 30s × 30fps = 900 frames × ~2MB = ~1.8GB of canvas memory worst case. The MAX_WIDTH 960 cap is the budget knob. A 5-second source video at 540p × 30fps = 150 frames × ~2MB = ~300MB — still heavy, but acceptable.
- **Initial pause:** the boomerang doesn't start until the video has finished playing once. So the user sees a normal video play-through first, then it switches to the boomerang. The switch is invisible if the canvas's first frame matches the video's last frame.
- **Direction-reversal "smoothness":** content with directional motion (walking, water flowing) looks weird in reverse. Brief implies LinkFlow's source video is abstract/ambient enough that reversal isn't perceptible. This pattern doesn't generalize to all sources — picking the source video for boomerang-friendliness is a design constraint.
- **No JS animation library required.** This is a 200-line component using only `useEffect`, `useRef`, `useState`, and the Canvas API. No GSAP, no Motion. Lighter than the framer-motion-driven crossfades in #04 / #09.

### CSS-only choreography (the rest of the page)

| Element | Property | Values |
|---|---|---|
| Hamburger Menu/X swap | `transition-all duration-300` | Open: Menu icon `opacity-0 rotate-90 scale-50`, X icon `opacity-100 rotate-0 scale-100`. Closed: reverse. |
| Mobile overlay backdrop | `transition-opacity duration-300` | Open: `opacity-100 pointer-events-auto`. Closed: `opacity-0 pointer-events-none`. |
| Mobile drawer slide | `transition-transform duration-500 ease-[cubic-bezier(0.22,1,0.36,1)]` | Open: `translate-x-0`. Closed: `translate-x-full`. Slide-in from the right. |
| Mobile nav links stagger | `transition-all duration-500` | Open: `translate-x-0 opacity-100`, delay per link: `150ms + i * 70ms`. Closed: `translate-x-8 opacity-0`, delay `0ms`. |
| Mobile CTA group | `transition-all duration-500` | Open: `translate-x-0 opacity-100`, delay `400ms`. Closed: `translate-x-8 opacity-0`, delay `0ms`. |

- **No Framer Motion. No Motion One.** Every animation above is a Tailwind `transition-*` class on an opened/closed boolean. This is a **deliberate counter-pattern** in this batch — designs 04 (Aethera) and 09 (Asme v2) used Framer Motion `<AnimatePresence>` for their crossfade-loops; LinkFlow proves the mobile-drawer-stagger pattern works in pure CSS by using `delay: ${150 + i * 70}ms` inline-style per item.
- **Easing curve:** `cubic-bezier(0.22, 1, 0.36, 1)` — the "ease-out-quart" or "decisive arrival" curve. Foundations recommend `cubic-bezier(0.16, 1, 0.3, 1)` (out-expo-ish) for hover and `cubic-bezier(0.32, 0.72, 0, 1)` (Emil's drawer curve) for sheets. LinkFlow's `0.22, 1, 0.36, 1` sits between them — softer overshoot than out-expo, more aggressive ease-out than the drawer curve. Good choice for a 500ms drawer.
- **Mobile menu drawer pattern is borrowed from VaultShield (#11)** — same slide-in-from-right structure, same stagger delays. The difference: VaultShield uses Framer's `AnimatePresence`, LinkFlow uses raw CSS classes toggled by the `open` boolean. Two implementations of the same UX pattern, one with a library, one without.
- **`prefers-reduced-motion`:** unspecified in the brief. The boomerang is ambient continuous motion; without a fallback, motion-sensitive users get a permanent ping-pong video. The component should respect the media query and freeze on a poster frame.

## Interaction patterns

- **Bottom-edge content distribution.** Bottom-left holds the CTA block, bottom-right holds the video preview affordance. No content in the lower-middle. This is the **opposite of the centered single-CTA convention** (Aethera, SkyElite, VaultShield) — content is at the corners, leaving the middle for the boomerang motion to dominate. Functions like a magazine spread: middle is the image, edges are the captions.
- **Bottom-left CTA block** (`max-w-sm`, z-10): Sparkles icon + "FluxEngine™" wordmark + 1-sentence description + "Try it Live" filled button (`bg-[#3d5638]`, hover `bg-[#2d4228]`) + "Know More." text-link. This is a **product-inside-the-hero** pattern: FluxEngine™ is a sub-product of LinkFlow, gated by a Sparkles icon (the standard AI-feature affordance in 2025-2026). Reads as "here's the headline product (LinkFlow), and here's the AI feature inside it (FluxEngine), and here's how you try it." The ™ on both LinkFlow and FluxEngine is doing a lot of work — it signals "we're a real product with trademarks" rather than "we're a single landing page."
- **Bottom-right affordance** (`hidden sm:flex`, desktop only): Play icon button + "How we build?" headline + "1:35" timestamp. The 1:35 is critical: it tells the user there's a 1m35s video here, and the Play button implies clicking expands it into a player. The brief stops at the affordance, but the implication is that clicking opens a modal or transitions into a centered video player. **The boomerang video is ambient; the 1:35 video is the explanation.** Two distinct video roles on one surface.
- **Desktop pill nav** with `bg-white/70 backdrop-blur-md rounded-full pl-6 pr-1 py-1 shadow-sm border border-white/60`. The asymmetric padding (`pl-6 pr-1`) is intentional: the right edge of the pill is hugging an embedded "Sign Up" or "Login" button at the right — that button has its own padding, so the pill's `pr-1` keeps the button visually tight to the pill's edge. This is a recurring pattern (Linear, Vercel, Family.co) where the nav itself is a container with a CTA welded onto its end.
- **Mobile menu = right-side drawer**, slide-in via `translate-x-full → 0`, 500ms with the `cubic-bezier(0.22, 1, 0.36, 1)` curve. Same drawer behavior as VaultShield (#11). Stagger delays on each nav link: `150 + i * 70ms`, meaning link 1 enters at 150ms, link 2 at 220ms, link 3 at 290ms, etc. CTA group enters at 400ms after open. The total entry choreography is ~700ms — long, but pleasant for the once-per-session reveal.
- **No `:focus-visible` rings specified** anywhere — same gap as most of the batch. Real build would need them on nav links, both CTAs, the Play button, and the hamburger toggle.

## Information architecture

- Single-page hero, no scroll story below (the `sm:h-screen` is the explicit hard ceiling).
- Nav links not enumerated in the brief — likely 4-5 standard items (Features / Pricing / Docs / Company), but the implementation focuses on the desktop pill and the mobile drawer mechanics rather than the link set.
- "FluxEngine™" sub-product naming inside the hero is a deliberate IA choice: the page is selling LinkFlow but featuring FluxEngine. This is the **bento-without-bento** pattern: instead of laying out features as tiles, name the headline feature inside the hero and let the user click into it. Cheaper than a bento, less complete, more focused.
- "How we build?" + "1:35" implies a secondary content surface (the video) that lives off the hero. Standard "watch the founders explain it" affordance — but the 1:35 timestamp is unusual: most designs hide duration, LinkFlow shows it. Suggests confidence that the video isn't too long to watch.

## Copy & voice

- **Headline:** "Close the rift linking signals and action." — six words, no period, no comma between the two phrases. The split is purely typographic (color change), not punctuational. "Rift" is unusual word choice (vs. "gap", "divide", "distance") — slightly mythic, slightly tense. "Signals and action" is the **product positioning compressed**: signals = data, events, inputs; action = decisions, automations, outputs. This is a routing/integration product (Zapier, n8n, Make.com category) selling itself in poetic terms.
- **Sub-product wordmark:** "FluxEngine™" — `Flux` evokes movement, change; `Engine` evokes the powering-thing-inside; the ™ asserts ownership. Three syllables, hard consonants, easy to brand.
- **CTAs:** "Try it Live" (FluxEngine block primary) — direct, low-friction, implies an interactive demo not a sign-up. "Know More." (FluxEngine block secondary, period included) — gentler than "Learn More", deliberately archaic. The period turns it into a sentence, not a label.
- **"How we build?"** — question form for the video CTA. Question CTAs are rare (most CTAs are imperative: "Watch", "Discover", "See how"); the question implies a more conversational, founder-led video.
- **Brand voice tell:** small caps and ™ symbols make this read as **product-engineering branding**, not marketing-copy branding. Reminiscent of Vercel, Linear, Family — software-as-product, not software-as-service.

**Three best lines verbatim:**
1. "Close the rift" / "linking signals and action" — the two-tone headline
2. "Try it Live" — interactive demo signal, not a sign-up CTA
3. "How we build? 1:35" — question + timestamp, the explanatory-video affordance

## Tech signals

- **Stack:** Vite + React 18 + TypeScript + Tailwind 3.4 + lucide-react. **No Motion library** (the deliberate omission is itself a tech signal — they could have shipped Framer Motion in 60 seconds; they didn't).
- **`requestVideoFrameCallback`** — the modern API for frame-accurate video timing. Browser support: Chrome 83+, Safari 15.4+, Firefox behind `media.rvfc.enabled` flag (default off until ~2024-2025). The rAF fallback covers the holdouts. The typed-cast pattern `const vfcVideo = video as VFCVideo` with a feature-test (`typeof vfcVideo.requestVideoFrameCallback === 'function'`) is the correct progressive-enhancement shape.
- **`crossOrigin="anonymous"`** on the video element — required to allow `ctx.drawImage(video, ...)` to write to a canvas without tainting it. CloudFront-hosted MP4 must be served with CORS headers (`Access-Control-Allow-Origin: *`) for this to work; otherwise the canvas turns into a tainted canvas that throws on read. This is the **single most overlooked detail** in canvas-from-video pipelines, and the brief gets it right.
- **`MAX_WIDTH = 960`** — the capture-resolution cap. 960px is a common "good-enough for hero" width; halves the memory cost vs. 1920px capture (4× pixels). Aspect ratio is preserved via `scale = Math.min(1, MAX_WIDTH / vw)`, so a 1920×1080 source becomes 960×540 in the canvas array.
- **Frame rate: 30fps** in the playback render loop (`interval = 1000 / 30 ≈ 33.3ms`). Even though the capture might be 60fps via `requestVideoFrameCallback` on a 60fps source, playback is locked to 30fps. This is a budget call: 30fps is the threshold of "feels smooth" for ambient motion, and halving the playback rate halves CPU/GPU per second.
- **Two-canvas-ref pattern:** `videoRef` for the source, `displayCanvasRef` for the boomerang output, both rendered in the same `<div>` container. `display: none` toggle hides the spent video element after capture completes. Clean, no DOM churn.
- **Cleanup:** the `useEffect` returns `() => { capturing = false; cancelAnimationFrame(rafId); ... }` — correct teardown. If `src` changes, the effect cleans up and re-runs. Good React hygiene.
- **Inline `style` for transition delays:** `style={{ transitionDelay: open ? \`${150 + i * 70}ms\` : '0ms' }}` — this is how the mobile menu stagger is implemented without a JS animation library. The delay is computed per-item at render time and applied via inline style; the CSS transition handles the rest. **This is the recipe for pure-CSS stagger** without `@keyframes` or external libs.
- **`onlinewebfonts.com` for Neue Haas Grotesk** — a font-rehost service, not the official Linotype delivery. The webfont is unlicensed for production use this way (Neue Haas Grotesk is a Christian Schwartz / Commercial Type face, licensing is per-domain). For prototype / portfolio / internal demos this is fine; for a real launch the brand would need to license through Commercial Type or use a sibling open-source face (e.g., Inter, ABC Diatype).
- **No video poster** — should be set to the first frame for LCP and for users on slow connections (and as a `prefers-reduced-motion` fallback).
- **`Inter` weights 300-700 loaded but unused** — dead payload, ~80-100KB. Strip or remove from `index.html`.

## What's reusable

1. **BoomerangVideoBg component.** Lift the entire `BoomerangVideoBg.tsx` as a drop-in: pass a `src` (CORS-enabled MP4 URL), get back a canvas-rendered, seam-free, palindrome-looping video. Tunables: `MAX_WIDTH` (memory budget), playback fps (smoothness vs. CPU), capture API (`requestVideoFrameCallback` with rAF fallback). Works for any abstract / ambient video source where direction reversal is imperceptible.
2. **Two-tone saturated/desaturated headline split.** Same size, same weight, same tracking, only color changes. Saturated tone for the claim, desaturated tone for the completion. The depth-by-saturation flavor (LinkFlow) vs depth-by-lightness flavor (SkyElite) — pick based on whether your brand color has a saturation ramp or only a lightness ramp.
3. **Pure-CSS staggered mobile menu drawer.** Boolean `open` state + `translate-x-full → translate-x-0` for the drawer + per-item inline `style={{ transitionDelay: \`${base + i * step}ms\` }}` for the stagger. No `AnimatePresence`, no Motion library. Reusable wherever you'd reach for Framer Motion just for a menu.
4. **Light + green palette** as a 5-step single-hue ramp. `#85AB8B / #4b5b47 / #3d5638 / #336443 / #2d3a2a / #1f2a1d` — six values, one hue, covers nav, body, headline, CTA, hover. Demonstrates that "one brand color held religiously" can still feel rich if the ramp has enough steps.
5. **Bottom-edge content distribution.** Hero copy centered top, CTA block bottom-left, video affordance bottom-right, nothing in the middle. Works wherever the background carries the visual interest (boomerang video, mesh gradient, hero illustration).
6. **Sub-product naming inside hero.** "LinkFlow™ / FluxEngine™ with Sparkles icon" — the brand has a parent product and a featured sub-product, both named in the hero. Cheaper than a full Features section, more specific than a generic CTA.
7. **`Play / How we build? / 1:35`** explanatory-video affordance. Cluster of icon + question-CTA + duration. Shows duration as a confidence flex.
8. **Desktop pill nav with asymmetric padding** for an embedded CTA. `pl-6 pr-1` on the pill, with a separate-styled button hugging the right edge.
9. **`requestVideoFrameCallback` + rAF fallback** as a feature-detect pattern for any "do something on every video frame" use case. Generalizable to scrubbing, captioning, frame extraction, custom video effects.
10. **Neue Haas Grotesk as the brand-distinctive face.** When the batch defaults to Inter, picking Neue Haas Grotesk reads as a deliberate "we have taste" signal. (Requires licensing for production.)

## What's NOT working

1. **Memory cost of frame capture.** A 30s source at 540p × 30fps = ~300MB of canvas memory. On low-end devices (4GB Chromebook, older iPad), this risks tab eviction. Should have a max-frames cap (`if (frames.length > 600) onEnded()`) and a poster-fallback path.
2. **No `prefers-reduced-motion` fallback.** Continuous ping-pong video for motion-sensitive users — should freeze on the first frame or skip the boomerang lifecycle entirely.
3. **CORS dependency.** If the CloudFront origin loses its `Access-Control-Allow-Origin` header, the canvas taints and the entire boomerang breaks silently. Should have an error fallback that falls back to a native looping video.
4. **Boomerang only works for direction-agnostic content.** Walking, water flow, smoke (one-directional motion) look wrong reversed. The source video has to be chosen for "looks the same forward and backward" — an explicit constraint on the asset pipeline.
5. **Initial play-through is full-quality video, then switches to canvas raster.** The transition might be visible if the canvas resolution (≤960px) is lower than the video native resolution. Should match capture resolution to the displayed size.
6. **Inter weights loaded but unused.** ~80-100KB of dead payload. Remove from `index.html`.
7. **Neue Haas Grotesk from `onlinewebfonts.com`** — licensing-gray-area for production. Real launch should license through Commercial Type or switch to a sibling face.
8. **Bottom-left CTA block and bottom-right affordance can collide on narrow viewports.** The bottom-right is `hidden sm:flex` (so it's off at mobile), but the bottom-left at `max-w-sm` plus a small viewport could overflow. Should test at 360px width.
9. **No `:focus-visible` rings** — accessibility gap, same as the rest of the batch.
10. **No video poster** — slow connections see a blank green field until the first capture-and-render cycle completes.
11. **Display Pro 55 Roman used for body** out-of-spec. Body should route through Text Pro first.
12. **The "1:35" timestamp** is shown but the brief doesn't specify what happens on click. The Play button implies a video player but the implementation isn't included.

## Steal-list for future builds

- **The Boomerang Video Background** — full component, MAX_WIDTH 960, 30fps playback, `requestVideoFrameCallback` capture with rAF fallback, `crossOrigin="anonymous"` on the source video, ping-pong index walker. The signature pattern.
- **Two-tone saturation headline** — `#336443` saturated + `#85AB8B` muted, same size/weight/tracking. Depth-by-saturation.
- **Pure-CSS stagger** for drawer menus — inline `style={{ transitionDelay: \`${base + i * step}ms\` }}` on each item, boolean `open` toggles classes that flip `translate-x-0 / opacity-100` vs `translate-x-8 / opacity-0`.
- **Light + green 5-step palette** — single-hue ramp `#85AB8B / #4b5b47 / #3d5638 / #336443 / #2d3a2a / #1f2a1d`, no accent.
- **Bottom-edge content distribution** — center-top heading + bottom-left CTA + bottom-right video affordance; let the background dominate the middle.
- **Sub-product naming inside hero** — Parent™ + Feature™ + Sparkles icon for AI affordances.
- **Neue Haas Grotesk as brand-distinctive face** (license properly).
- **`cubic-bezier(0.22, 1, 0.36, 1)`** as the drawer-curve when Emil's `(0.32, 0.72, 0, 1)` feels too snappy.

## Subcategory note (for synthesizer)

This is the **first "light + green + canvas-rebuilt video" hero** in the batch. It defines a new subcategory worth flagging:

**Subcategory: "Canvas-Rebuilt Video Background"** — a step beyond "Native MP4 Loop" (SkyElite, #10) and "Dual-Video Crossfade Loop" (Aethera #04, Asme v2 #09). Captures frames into memory, then renders them with custom playback logic (boomerang, slow-motion, reverse, hold-on-frame, etc.). Unlocks effects that no native `<video>` attribute can do.

Also defines a palette subcategory:

**Subcategory: "Light + Single-Hue Green Ramp"** — `bg` near-white-with-green-tint, 5-step single-hue ramp for everything else, no accent. Distinct from the dark-tech-greens (CodeNest, SENTINEL category) and the light-greyscale-plus-navy (SkyElite). Likely candidates for this subcategory: sustainability / climate / botanical / wellness / fintech-with-an-environmental-angle.

And a tech-philosophy subcategory:

**Subcategory: "Pure-CSS Motion Discipline"** — no Framer Motion, no Motion One, no GSAP. Everything is `transition-*` classes + inline `transitionDelay` for staggers. Counter-pattern to designs 04 / 09 / 11 which lean on AnimatePresence. Useful for performance-strict builds (sub-30KB JS budget).

## Open questions

- Source video duration? Frame count? At 30s × 30fps the memory budget is ~300MB; at 5s × 30fps it's ~50MB. The number matters.
- Does the source video have directional motion (walking, water, smoke) that would look wrong reversed, or is it abstract/ambient enough that boomerang is imperceptible?
- Is the CloudFront origin configured for `Access-Control-Allow-Origin: *`? If not, the canvas taints and the entire pattern breaks.
- What happens when "Play" + "How we build?" is clicked? Modal? Page transition? Inline player expansion?
- Are the nav links (Features / Pricing / Docs / Company / etc.) defined elsewhere? The brief shows the pill container and the mobile drawer mechanics, but not the link set.
- Is Neue Haas Grotesk licensed for production, or is this a prototype?
- Is there a "FluxEngine™" deeper page or only the inline "Try it Live" affordance?
- `prefers-reduced-motion` fallback for the boomerang — freeze on first frame, or skip the lifecycle and show a static green field?
- Memory ceiling — should there be a frame-count cap to protect low-RAM devices?
- Does the bottom-left CTA block ever migrate to mobile (currently visible at all breakpoints, but the bottom-right is `hidden sm:flex`)?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
