# Design #29 — CodeNest (Coding Education Platform)

**Source:** User paste, batch 1, item 29 of 56 (originally numbered #30)
**Category:** Dark-themed video hero / education platform / one-accent discipline
**Date analyzed:** 2026-05-29

---

## First impression

The page resolves like a film title card. A dark, near-black wash; behind it, an HLS-streamed Mux video at 60% opacity carries quiet motion — enough to register as "alive" without competing with the type. Three pencil-thin vertical lines slice the viewport at 25%, 50%, and 75%, declaring "this page was *built* on a grid" before you've read a single word. A 200x200 liquid-glass card floats above the headline like a label on a museum plinth, and below it, a wide, all-caps Inter Extra Bold headline anchors the composition — "LAUNCH YOUR CODING CAREER." — with one detail doing oversized work: the final period is vivid green `#5ed29c`. That period is the entire brand strategy in a single character.

What separates this from generic dark-hero pastiche is the **restraint of color**. The whole composition is grayscale-on-video except for four uses of one green: the eyebrow tag, the terminating period, the CTA background, and the link hover. Four uses, total. Everything else is white, dark green-black `#070b0a`, and the video's natural tones diluted by overlay. This is the **mono-plus-one-accent** doctrine practiced with a metronome.

The other tell is the punctuation choice. Coloring a *period* — not the noun, not a verb, not even the word "CODING" — signals a designer who knows that the cheapest hierarchy moves are scale and color, and who deliberately chose the most surprising target available. The eye lands on a green dot at the end of the sentence, and your brain re-reads the whole headline to figure out why.

## Layout

The composition is built on a visible 4-column structural skeleton — **three vertical grid lines at 25/50/75% at `white/10` opacity**. This is a borrowed move from Linear, Vercel, and the indie-portfolio set: the grid is usually invisible-but-felt; here, it's invisible-but-faintly-seen. The 10% white opacity is the sweet spot — present enough to register as architecture, dim enough to never compete with content. Below ~10% it disappears on AMOLED; above ~15% it starts to bracket the type.

Vertical flow stacks five elements through the center channel:

1. **Sticky/absolute header** (logo + nav)
2. **Floating liquid-glass card** (200×200, shifted `translate-y-[-50px]`)
3. **Eyebrow** ('Career-Ready Curriculum' in `#5ed29c`)
4. **Display headline** ('LAUNCH YOUR CODING CAREER.' — 40px mobile → 72px desktop)
5. **Description + CTA**

The headline scale ratio (40→72) is roughly 1.8x mobile-to-desktop, which sits at the upper end of fluid type's "comfortable" range. Reading the brief, this is hand-tuned at breakpoints rather than a true `clamp()` — likely `text-[40px] md:text-[56px] lg:text-[72px]`. A `clamp(2.5rem, 6vw, 4.5rem)` would express the same intent more elegantly but coexist with what's spec'd here.

The floating card is the layout's most interesting move. **`translate-y-[-50px]`** above the headline creates **content hierarchy through depth, not size**. In most heroes, the eyebrow handles framing. Here, an additional layer floats *forward* (the glass card), then the eyebrow sits in-plane, then the headline anchors. Three depth layers in a single hero is rare; four if you count the video background. It's the closest a flat layout gets to spatial composition.

The 1px hairline border on the card — built via the `::before` pseudo-element with `padding: 1.4px`, a 180-degree white linear gradient, and `mask-composite: exclude` — is the hardest detail to get right. This is the **liquid-glass border trick**: you can't simply set `border: 1px solid white` on a glass surface because the border picks up the blur. The masked gradient produces a sharp, anti-aliased hairline that survives any background, including the video. It's the same technique Apple uses in Liquid Glass cards on iOS 26+.

## Typography

**Three typefaces.** This is the design's most aggressive choice, and it's the first instance of Plus Jakarta Sans in the batch.

- **Inter** (body + headline) — humanist sans, neutral workhorse, 14px body / 40–72px display
- **Plus Jakarta Sans** (eyebrow only) — slightly more humanist than Inter, more open apertures, used at 11px bold for the 'Career-Ready Curriculum' tag
- **Instrument Serif italic** (single word accent) — italic serif used *only* on the word "Industry" inside the floating card's headline 'Taught by **Industry** Professionals'

The conventional wisdom (see typography.md) is that three typefaces is the upper limit and only when each has a distinct job. CodeNest passes the test:

- **Inter** carries 90% of the reading load — every body block, every nav link, the display headline
- **Plus Jakarta Sans** carries one micro-element — the eyebrow at 11px bold uppercase. Why not Inter? Because at 11px bold uppercase, Plus Jakarta Sans's slightly looser apertures and warmer humanist proportions read more like a label and less like UI text. Inter at 11px bold uppercase reads like a status badge; PJS reads like editorial small-caps.
- **Instrument Serif italic** is the accent move. One word. Italic. Serif. Inside a small glass card. The contrast against the surrounding Inter is enormous — it's the typographic equivalent of an em-dash. The Reckless / Editorial New / Instrument Serif italic accent is a 2024–2026 staple, but most sites overuse it (every other headline). CodeNest uses it exactly **once**, in a 200×200 card no one will read on first scroll. That restraint is the point.

The headline treatment is textbook tracking-tight Inter Extra Bold all-caps: `tracking-tight` in Tailwind (≈-0.025em). At 72px, the brief implies it could push tighter — `-0.04em` is the foundations-recommended display tracking — but tracking-tight is the safe default that won't break at any breakpoint. The all-caps decision shifts the headline into "title card" territory rather than "headline" territory; combined with Extra Bold weight (700), it's the loudest possible Inter treatment without going Black (900).

**The green period.** Coloring `LAUNCH YOUR CODING CAREER.` with one green character — the final `.` — is **punctuation-as-branding**. The accessibility implication is benign (the period carries no semantic information; screen readers ignore it). The visual implication is profound: it's the visual equivalent of a logo lockup. The eye treats the green dot as a sigil. Other designers will recognize it as a signature move.

## Color

- **Background:** `#070b0a` — a very-near-black with a faint green tint (more chartreuse than blue). This is unusual; most premium dark sites use `#0a0a0a` (neutral), `#0d0d10` (cool), or Apple's `#0a0a0e` (slight blue). The green tint pre-conditions the eye to read `#5ed29c` as harmonious rather than discordant.
- **Brand accent:** `#5ed29c` — a vivid mint/sea-green. In OKLCH approximately `oklch(78% 0.16 158)` — high-chroma, well above mid-lightness, on the cool side of green. Glows on dark backgrounds without becoming uncomfortable.
- **Text high:** white at 100%
- **Text low:** white at 70% opacity (per spec: description copy)
- **Grid lines:** white at 10%
- **Video opacity:** 60%, with a left-to-right gradient from `#070b0a` to transparent for readability, plus a bottom-up gradient for the CTA area

The discipline here is **strict accent**. The brief specifies green appears in exactly these places:

1. Eyebrow text ('Career-Ready Curriculum')
2. Terminating period of the headline
3. CTA background fill
4. Link hover state

Four uses. No green hover on the logo, no green tint on the glass card, no green underline anywhere, no green stroke on icons. This is the **monochrome-plus-one-accent** pattern from `modern-web-design.md` § 7 executed without compromise. The most common failure mode is "almost mono" — half-committed. CodeNest commits fully. Every gray is gray; every white is white; green is the one color, and it appears four times.

The central SVG ellipse glow deserves separate analysis. A large horizontal ellipse with cyan/dark-green hue, placed center-top, with a **25px Gaussian blur**. Critically, this is an **SVG filter, not a CSS filter on the video**. The distinction matters: CSS `filter: blur()` on the video would blur the entire video element (poor performance, kills the video's detail). The SVG ellipse with `<feGaussianBlur stdDeviation="25">` is a layered element — sharp video underneath, soft chromatic glow on top. This gives the section a "scene lit by something off-screen" quality without sacrificing the video's clarity.

## Motion

The motion vocabulary here is intentionally quiet:

- **Background video** — autoplays, loops, no scrub. The brief specifies 60% opacity with overlay gradients, which dampens the visual energy. The Mux HLS stream means adaptive bitrate (the player chooses 720p / 1080p / etc. based on bandwidth)
- **Hover states** — links transition to `#5ed29c`. No spec on duration; a 150–200ms ease-out is the foundations-recommended default
- **CTA hover** — not explicitly spec'd, but the convention is brightness shift or scale 1.0→1.02
- **Mobile menu toggle** — full-screen overlay transition (not detailed, but a fade + slight translate is the standard)

What's *absent* is as revealing as what's present. No scroll-driven animations, no kinetic type, no parallax, no fade-in-on-enter chains. The hero is meant to feel like a film still that happens to breathe. The motion is the video and the user's cursor — that's it.

The `enableWorker: false` flag on hls.js is a technical/motion crossover detail. By default hls.js uses a Web Worker for stream parsing (better performance). Disabling the worker trades a small perf hit for **stability in sandboxed environments** like StackBlitz, CodeSandbox, or Claude artifacts. This tells us the design likely shipped as a sandbox demo — a portfolio piece a developer can fork and run immediately. It's a tiny detail that signals the audience: this design lives where designers learn from each other.

## Interaction patterns

- **Sticky/absolute header** with logo + 4 nav links + mobile hamburger
- **Desktop links** — PROJECTS / BLOG / ABOUT / RESUME in Inter 16px, hover `#5ed29c`
- **Mobile menu** — functional hamburger toggling a full-screen dark overlay with the same links
- **Primary CTA** — 'Get Started' rounded-full pill, `#5ed29c` background, `#070b0a` text, ArrowRight icon, uppercase bold

The CTA's inversion is worth noting — the brand color is the *background*, the near-black is the *text*. This is the opposite of what most CTAs do (dark fill, white text). It forces the green to read as a *surface*, not a stroke. Combined with the rounded-full pill geometry, the CTA is the loudest object in the composition — exactly as it should be.

## IA & content structure

This is a single hero section, not a full page, but the IA signals are clear:

- **Audience:** prospective coding-bootcamp students. The eyebrow 'Career-Ready Curriculum' targets job-seekers, not hobbyists.
- **Promise:** "LAUNCH YOUR CODING CAREER." — outcome-focused, not feature-focused
- **Proof:** the floating card '[ 2025 ]' + 'Taught by **Industry** Professionals' — a year tag for currency, an authority claim for credibility
- **Nav:** PROJECTS / BLOG / ABOUT / RESUME is portfolio-flavored nav, not bootcamp-flavored. This is interesting — it suggests CodeNest is positioned as a *personal portfolio for a coding instructor*, not a corporate bootcamp. The RESUME link confirms this read.

## Copy & voice

The copy is brief but tonal:

- 'Career-Ready Curriculum' — outcome word ('Career-Ready'), generic noun ('Curriculum')
- 'LAUNCH YOUR CODING CAREER.' — action verb (LAUNCH), possessive (YOUR), goal noun (CODING CAREER). The period — both literal and figurative — closes the promise.
- '[ 2025 ]' — bracketed year, terminal-flavored, signals "current"
- 'Taught by *Industry* Professionals' — emphasis-italic on 'Industry' implies the differentiator (not academic, not theoretical — practitioner-led)
- 'Get Started' — generic CTA. The brief doesn't push for cleverness here, which is itself a tasteful choice.

## Tech signals

- **React + Tailwind** — standard modern stack
- **hls.js with `enableWorker: false`** — sandbox-friendly HLS streaming
- **Mux** for video hosting (`stream.mux.com/...m3u8`) — premium developer-facing video infrastructure, not CloudFront, not Vimeo. Mux is the choice when you care about adaptive bitrate without the YouTube/Vimeo UI footprint.
- **lucide-react** for icons (ArrowRight, Menu, X) — the default open icon set in 2025-26, replacing Heroicons in many stacks
- **Self-hosted fonts** — Inter, Plus Jakarta Sans, Instrument Serif italic — implied via the React import pattern
- **SVG ellipse with Gaussian blur filter** — composited as a layer above the video, beneath the content

The Mux URL is a fingerprint. `stream.mux.com/tLkHO1qZoaaQOUeVWo8hEBeGQfySP02EPS02BmnNFyXys.m3u8` is a specific playback ID. Anyone who clones this site clones that asset — which means the designer either owns the Mux account or borrowed an asset they expect to remain live.

## What's reusable

1. **The masked liquid-glass border** — the `::before` pseudo with `padding: 1.4px`, 180deg white linear gradient, and `mask-composite: exclude`. This is the gold-standard liquid-glass border recipe; it survives any background and reads sharper than any `border:` declaration.
2. **The floating-card-above-headline pattern** with `translate-y-[-50px]`. Adds a depth layer without restructuring the hero.
3. **Three-line grid skeleton at 25/50/75%, white/10**. Signals "designed on a grid" without competing with content. Works on any dark-mode hero.
4. **Punctuation-as-accent** — coloring the terminating period of a headline. Cheap, recognizable, copyable to any single-headline hero.
5. **HLS Mux video with `enableWorker: false`** — the sandbox-safe streaming pattern. Means your design can ship as a CodeSandbox or Claude artifact.
6. **SVG ellipse glow with `<feGaussianBlur stdDeviation="25">`** layered above the video — atmospheric color without filtering the video element itself.
7. **Strict-accent palette (4 uses of brand)** — codifiable as a design rule: "brand color is allowed in these N places only."

## What's NOT working

1. **Three typefaces is the upper limit.** It works here because each has a distinct job and Instrument Serif is used exactly once, but the system has zero headroom. If someone adds a fourth element that needs typography love, the design starts to feel collage-y.
2. **`tracking-tight` on a 72px headline is conservative.** Foundations recommend `-0.04em` to `-0.06em` at display sizes. The current setting (≈-0.025em) reads correctly but doesn't push the typographic confidence as hard as it could.
3. **The Mux URL is a hard dependency.** If the asset gets deleted, the entire hero collapses to a 60%-opacity black rectangle. A poster frame fallback (`<video poster="...">` or a Mux thumbnail URL) would protect against asset loss.
4. **No `prefers-reduced-motion` fallback** is mentioned. The brief doesn't specify behavior when motion is reduced. Best practice: pause the video, hold the first frame, or substitute a static gradient.
5. **CTA hover state isn't fully spec'd.** The brief says hover changes link color to green, but doesn't define what happens to the already-green CTA. A brightness shift (`hover:brightness-110`) or a slight scale (1.0→1.02) is the conventional move.
6. **The Plus Jakarta Sans choice is unjustified at 11px.** At that size, Inter would render almost identically and save a font request. The PJS specification reads more like "I wanted three typefaces" than "I needed three typefaces." Defensible, but inspectable.

## Steal-list (verbatim moves)

- 200×200 liquid-glass card with `translate-y-[-50px]`, masked 1.4px gradient border
- Three vertical grid lines at 25/50/75%, white/10
- `enableWorker: false` HLS Mux video pattern for sandbox demos
- SVG ellipse glow with 25px Gaussian blur, layered above the video
- Colored period at the end of an uppercase headline
- Strict-accent rule: brand color in exactly N (here, 4) places
- Inverted CTA: brand color as background, near-black as text
- 60% video opacity + left-to-right dark gradient + bottom-up dark gradient as the readability stack

## Open questions

1. Does the design have additional sections below the hero, or does it terminate at the fold? The brief covers only the hero.
2. Is there a poster frame for the video, or does the section render black until the HLS manifest loads?
3. What's the focus-visible state on the green links and CTA? At `#5ed29c` on `#070b0a`, contrast is ~10:1 for AA Large — strong — but the focus ring needs its own contrast.
4. Does the design scale to ultra-wide (≥1920px)? The 25/50/75% grid lines may stretch the composition uncomfortably wide without a max-width clamp.
5. Is the floating card clickable? At 200×200 with 'Taught by Industry Professionals' content, it reads like a callout, not a CTA. Clarifying its affordance would help.
