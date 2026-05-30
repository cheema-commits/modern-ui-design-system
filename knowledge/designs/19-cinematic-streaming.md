# Cinematic Streaming — Design Extraction

**Source:** User paste, batch 1, item 19 of 56
**Captured:** 2026-05-29
**Category:** Movie/Streaming hero / Entertainment landing
**One-line essence:** Netflix-style hero with cinematic blur-fade-up cascade over live video.

## First impression (2-3 sentences)

A full-bleed, full-viewport hero that behaves like a Netflix or Apple TV+ landing card — autoplay video as canvas, glass chrome layered on top, content anchored to the bottom edge. The signature move is the cascading `blurFadeUp` entrance — eleven elements de-fog and rise in lockstep from 0ms to 900ms, giving the page a single, choreographed "load" moment instead of a series of fades. The bottom-only `mask-image` blur is the other quiet flex: legibility for the text without crushing the video to gray.

## Layout & composition

This is a single-screen design with **no scroll** — the entire experience fits in `100vh`. Three z-layers stacked deliberately:

- **z-0:** fixed `position` background video, `object-cover`, fills viewport
- **z-1:** fixed full-screen `backdrop-blur-xl` overlay masked to bottom only, `pointer-events-none`
- **z-10:** hero content (metadata, title, CTAs, prev/next)
- **z-40:** mobile menu dropdown when open
- **z-50:** navbar, relative-positioned

Top-to-bottom rhythm is unusual: **navbar → empty space → bottom-aligned hero block**. The hero uses `flex-1 flex flex-col justify-end` to push everything to the floor of the viewport, leaving the video's "good third" (top 55%) free of content. That negative space is the design.

The hero block itself is a `flex-col md:flex-row items-end` split: copy and CTAs on the left (taking `flex-1`), prev/next nav arrows on the right. Two pieces of content, four buttons, one row. Dense for a hero, justified by the carousel framing.

Container padding scales generously: `px-4 sm:px-6 md:px-12` and `pb-8 md:pb-16`. The 12px outer step at md+ feels editorial, not boxed-in.

## Typography (cite sizes/weights/leading/tracking)

Inter (Google Fonts, weights 300–700), applied at the body. Single family, no display variant, no mono — the photography and motion do the work.

- **Title:** `text-3xl sm:text-5xl md:text-6xl lg:text-7xl font-normal`, `letter-spacing: -0.04em`, `mb-4 md:mb-6`. The `font-normal` (400) at 6xl/7xl is deliberate restraint — Netflix and Apple TV+ both ship at 400–500 weight for marquee titles. The `-0.04em` tracking is exactly the foundations recipe ("64px → -0.04em").
- **Description:** `text-base sm:text-lg md:text-xl`, `text-gray-400`, `max-w-2xl`. No explicit leading cited — default `1.5` from Tailwind base is the assumption.
- **Metadata row:** `text-xs sm:text-sm`, `font-medium` on the IMDB score only, plain otherwise.
- **Nav links:** `text-sm` with `hover:text-gray-300`.
- **Logo:** sized by height (`h-8 md:h-10`), implying a wordmark image — text logo styled as fixed-height block.
- **Buttons:** `font-medium` (500), pill-shaped.

Hierarchy is built on **size + color** (gray-400 vs white), not weight. Only one weight delta in the whole page (medium on metadata score, medium on buttons; otherwise regular).

## Color (cite exact hex)

Pure black backdrop with a near-monochrome chrome layer:

- **Background:** `bg-black` (`#000000`) — the actual body fill behind the video, visible during video buffering
- **Text high:** white (`#ffffff`)
- **Text low:** `text-gray-400` (Tailwind v3 — `#9ca3af`; v4 — `oklch(70.7% 0.022 261.325)`)
- **Mobile menu surface:** `bg-gray-900/95` (`#111827` at 95% alpha)
- **Mobile menu borders:** `border-gray-800` (`#1f2937`)
- **Mobile menu hover:** `bg-gray-800/50`
- **Watch Now button:** `bg-white text-black`, `hover:bg-gray-200` (`#e5e7eb`)
- **Liquid-glass surfaces:** `rgba(255,255,255,0.01)` with `backdrop-filter: blur(4px)`, luminosity blend, inset shadow, `::before` mask-composited gradient border

This is the **monochrome-plus-zero-accent** variant — even more restrained than mono-plus-one. The video provides all the chroma; the UI is purely white/black/gray scaffolding so it never competes with the imagery. Smart for a streaming hero where the "brand color" is whatever the current movie poster is.

## Motion (cite exact durations/easings)

The motion identity is one keyframe, eleven delays. Single animation, single curve, single duration, sequenced via `animation-delay`.

**`@keyframes blurFadeUp`:**
- From: `opacity: 0; filter: blur(20px); transform: translateY(40px)`
- To: `opacity: 1; filter: blur(0); transform: translateY(0)`
- Applied as `animation: blurFadeUp 1s ease-out forwards`

The three-property keyframe is the signature: opacity + filter blur + translateY in one move. A standard fade-rise is opacity + translateY. Adding `filter: blur(20px) → 0` makes it cinematic — content "focuses in" while it rises, mimicking a camera rack-focus or a depth-of-field shift. The 20px starting blur is heavy; lighter would look like a thumbprint, heavier would feel slow.

**Stagger ladder (11 elements, 0ms → 900ms):**

| Element | Delay |
|---|---|
| Logo | 0ms |
| Nav link 1 ("Movies") | 100ms |
| Nav link 2 ("TV Series") | 150ms |
| Nav link 3 ("Editor's Pick") | 200ms |
| Nav link 4 ("Interviews") | 250ms |
| Nav link 5 ("User Reviews") | 300ms |
| Metadata row | 300ms (parallel with nav 5) |
| Search button | 350ms |
| User button / hamburger | 400ms |
| Title | 400ms (parallel with user) |
| Description | 500ms |
| Watch Now | 600ms |
| Learn More | 700ms |
| Previous | 800ms |
| Next | 900ms |

Two ladders running in parallel — top nav cascades 0→400ms, hero content cascades 300→900ms. They overlap deliberately so the page doesn't feel like two separate loads. **Total choreography window: 1.9s** (900ms last start + 1000ms animation).

**Mobile menu transitions:**
- Open: `translate-y-0 opacity-100`
- Closed: `-translate-y-4 opacity-0 pointer-events-none`
- Duration: `duration-500 ease-out`
- 500ms is unusually long for a menu open — most are 200–300ms. Length here probably matches the page's cinematic pace.

**Hamburger icon morph:**
- `Menu ↔ X` with `rotate-180`, opacity, `scale-50`
- `duration-500 ease-out`

**Hover states:** `transition-colors` on nav links, `hover:bg-gray-200` on Watch Now. No durations cited — uses Tailwind defaults (150ms).

## Interaction patterns

- **Carousel implied, not delivered.** Prev/Next chevrons live in the hero but the brief doesn't describe what they advance through. Standard streaming pattern: clicking either swaps the title, metadata, description, and (presumably) the background video. The blurFadeUp would replay on each swap — that's the unspoken payoff.
- **Two primary actions** (Watch Now, Learn More) + **two navigation actions** (Prev, Next) + **one utility** (Search) + **one identity** (User). Six actions in a hero, organized into three zones (top-right utility, bottom-left primary, bottom-right nav).
- **No scroll.** This is a destination page, not a marketing page — kills the scroll-discovery expectation. Whatever you do here is everything.
- **Mobile menu** uses `translate-y` (drops from top), which is rarer than the slide-in-from-right pattern most app menus use. Choice fits because the dropdown is anchored to the navbar, not the viewport edge.

## Information architecture

Surprisingly minimal. The whole page is one node in an implied content tree:

```
Site
├── Movies          ← nav
├── TV Series       ← nav
├── Editor's Pick   ← nav
├── Interviews      ← nav
└── User Reviews    ← nav
    └── [current title — this view]
        ├── Watch Now → player
        ├── Learn More → detail page
        ├── Previous → adjacent featured title
        └── Next → adjacent featured title
```

Metadata vocabulary is the streaming standard trio: **rating (Star + IMDB score) + duration (Clock + minutes) + release (Calendar + date)**. Brief drops the "dot separator" pattern but the visual gap (`gap-3 sm:gap-6`) does the same work. This is the most reusable IA atom in the entire design.

## Copy & voice (3 best lines verbatim)

1. **"Step Through. Work Smarter."** — Title. Two short imperative sentences, period-separated. Not actually movie copy — reads like a SaaS tagline that got dropped into a movie template. Honest critique: the words don't match the format.
2. **"A voyage through forgotten realms, where past and future intertwine."** — Description. This one's on-brand: fantasy-streaming voice, slightly purple, doesn't oversell.
3. **"8.7/10 IMDB"** — Metadata. The "/10" is the move. "8.7 IMDB" would read as a phone number; "8.7/10" anchors it.

Voice mismatch between title and description is the weakest link in the brief.

## Tech signals

- **React + Tailwind CSS + Lucide React** — standard 2026 stack
- **Pure CSS keyframe + inline `animationDelay`** — no Framer Motion, no GSAP, no IntersectionObserver. The whole stagger is `style={{ animationDelay: '300ms' }}` on each child. Counter-cultural to the rest of the batch.
- **`mask-image: linear-gradient(to top, black 0%, transparent 45%)`** with `-webkit-` prefix — the foundation move
- **`backdrop-filter: blur(...)` in two places** — the overlay (`xl`, ~24px) and `.liquid-glass` (`4px`)
- **`background-blend-mode: luminosity`** on liquid-glass — uncommon, lets the glass tint shift with what's behind it
- **`mask-composite`** for the gradient border on liquid-glass — the modern way to do an "outline that's a gradient" without a wrapper div
- **Google Fonts via link**, Inter 300–700 — could be lighter (only 400/500/700 are used)
- **No mention of `prefers-reduced-motion`** — gap. With an 11-element blur cascade, this matters.
- **No mention of `<video>` `playsInline`, `muted`, `loop`** attributes individually — implied by "muted, autoplaying, loop"

## What's reusable (5-10 SPECIFIC patterns with values)

1. **`blurFadeUp` keyframe** — opacity 0→1, `filter: blur(20px) → blur(0)`, `transform: translateY(40px) → 0`, `1s ease-out forwards`. Drop-in for any cinematic page intro. The 20px starting blur is the magic number; 10px feels timid, 30px feels broken.

2. **Bottom-only blur via `mask-image`** — `backdrop-filter: blur(24px)` on a fixed full-screen div, masked with `linear-gradient(to top, black 0%, transparent 45%)`. **No darkening, only blur.** Reusable anywhere text needs to sit over imagery without resorting to a gradient scrim.

3. **Two-ladder parallel stagger** — top zone 0–400ms, bottom zone 300–900ms, overlapping by 100ms. Feels like one event instead of two.

4. **Streaming metadata row atom** — `flex flex-wrap gap-3 sm:gap-6 text-xs sm:text-sm` containing `[icon size=16] [value]` triplets: Star+score, Clock+duration, Calendar+date. Lift wholesale for any media card.

5. **Inline `animationDelay` system** — no Framer Motion needed. `style={{ animationDelay: \`${index * 50 + 100}ms\` }}` for staggered children. Keeps bundle small, no client component cost.

6. **Liquid-glass pill nav buttons** — `rounded-full px-4 md:px-6 py-2` with `rgba(255,255,255,0.01)` + `backdrop-filter: blur(4px)` + luminosity blend + `::before` gradient border via `mask-composite`. The "barely there" 0.01 alpha is what makes it work — bumping to 0.05 looks plasticky.

7. **40×40 circular icon button** — `w-10 h-10 rounded-full` liquid-glass with `Lucide` icon size 18 centered. Use for: user, search-collapsed, hamburger, any single-action utility.

8. **Hamburger ↔ X morph** — `rotate-180 + opacity + scale-50`, `duration-500 ease-out`. Slower than typical (most are 200ms), works because it matches the page's cinematic pace.

9. **Bottom-anchored hero content** — `flex-1 flex flex-col justify-end` on the hero container, `pb-8 md:pb-16`. Lets the visual breathe in the top 55%, content lives in the bottom 35%.

10. **2+2 button hero** — primary CTA pair on the left (Watch Now solid + Learn More glass), navigation pair on the right (Prev + Next glass). Pattern fits any "current item in a featured set" page.

## What's NOT working (1-3 honest critiques)

1. **Title voice mismatch.** "Step Through. Work Smarter." is productivity-SaaS copy in a movie hero shell. The description is correctly fantasy-flavored; the title needs to match ("Through Forgotten Realms" or similar). Easy fix, but the brief ships the mismatch.
2. **No `prefers-reduced-motion` strategy.** An 11-element cascade with 20px blur is exactly the kind of motion that should respect the OS toggle. Brief omits this — production implementation needs to add `@media (prefers-reduced-motion: reduce) { .animate-blur-fade-up { animation: none; opacity: 1; filter: none; transform: none; } }`.
3. **No focus states described.** Pill buttons over video need *high-contrast* focus rings — the typical 2px ring at brand color will get eaten by the video. Should be 2px white ring with 2px black offset, or similar dual-stroke.

## Steal-list for future builds

### Hero
- Bottom-anchored content with `justify-end` and `pb-16`, top 55% reserved for media
- 2+2 button row: primary actions left, contextual nav right
- Streaming metadata atom (Star+score / Clock+min / Calendar+date) above the title
- Title at `text-7xl font-normal letter-spacing -0.04em` for cinematic restraint
- Liquid-glass on every UI surface that overlays media; solid only for the primary CTA

### Section rhythm
- N/A — single-screen design. Steal the *idea* of "destination view = no scroll" for app-shell pages, login screens, and "now playing" cards.

### Motion
- **`blurFadeUp`** as page-load identity; one keyframe, eleven delays
- Parallel staggers across zones (nav vs hero) overlapping by ~100ms
- `1s ease-out` is the duration; resist shortening to 600ms unless you also reduce the blur amount
- Pure-CSS + `style={{ animationDelay }}` over Framer Motion when the choreography is one-shot

### Type
- Inter at 300–700 (subset to 400/500/700 in production)
- Display weight 400 at 6xl/7xl — restraint reads premium
- `-0.04em` tracking on display, default tracking on body
- Single family, no mono, no display variant

### Color recipes
- **Monochrome-plus-zero-accent** when imagery carries the chroma
- Video as background → `bg-black` body for buffer-state safety
- `text-gray-400` (`#9ca3af`) for low-emphasis copy over video
- `rgba(255,255,255,0.01) + backdrop-blur(4px) + luminosity blend` for glass UI
- White-on-black solid pill for *the* action; everything else is glass

### Readability over imagery
- **Bottom-only backdrop-blur via `mask-image`** instead of a gradient scrim
- 45% transparency point on the mask is the right number — covers the bottom third strongly, fades by the middle, leaves the top untouched

## Open questions

1. What does Previous/Next actually do? Swaps movie? Replays the blurFadeUp on each transition? If yes, that's the reusable interaction — currently undocumented.
2. Is there a "page 2" for Learn More, or is this a one-pager promo? Affects whether the design needs link styles, breadcrumbs, etc.
3. Does the background video have a poster image for the LCP window? With autoplay+muted, browsers may still delay first frame — a poster prevents a black flash.
4. How does the design degrade on `prefers-reduced-motion`? Brief is silent. Strong recommendation: instant `opacity: 1, filter: none, transform: none` — keep the layout, drop the choreography.
5. Is the IMDB score real or placeholder? If real, this implies an API integration — surface where the data lives.
6. What's the strategy for video on slow connections? `<video preload="metadata">` + poster image, or static fallback after N seconds of failed autoplay?
7. Logo treatment is "text logo styled as h-8" — implies a wordmark image, but the placeholder is the brand name in text. Which is it in production?

---
*Analyzer: design-analyzer (max-depth)*
