# Aethera — Design Extraction

**Source:** User paste, batch 1, item 4 of 56
**Captured:** 2026-05-28
**Category:** Brand / Studio / Editorial
**One-line essence:** White-on-white anti-hero where a video crops in as accent, not backdrop.

## First impression

A near-empty white canvas with a serif headline floating in calm symmetry, a single black pill below it, and — strangely — a video tucked *into the lower portion* of the screen rather than spanning behind everything. The page reads not as a website but as a printed editorial title page that happens to breathe. The restraint is the message: the brand is so confident in its voice that it shows you almost nothing, and what little it shows (one sentence, one button, one rectangle of motion) is calibrated so that removing any element would collapse the composition.

## Layout & composition

- Single full-viewport hero, `relative min-h-screen w-full overflow-hidden` — **no other sections**. This is the whole page.
- Video is **not** full-bleed: `position: absolute` with `top: '300px'` and `inset: 'auto 0 0 0'`. That means the video starts 300px down from the top of the container and extends to the bottom — i.e. it's a *floor* of motion, not a background wash. The top 300px of the canvas remains pure white.
- Hero content is centered (`flex flex-col items-center justify-center text-center`) inside `px-6`, with `paddingTop: 'calc(8rem - 75px)'` and `pb-40`. That `calc()` is the load-bearing tell: 8rem = 128px nominal top padding, minus 75px, lands at 53px — meaning the designer dialed in the headline's vertical placement against the navbar height (~75px) precisely so it sits where it sits, not on the spacing scale.
- Nav: `max-w-7xl mx-auto`, `flex justify-between`, `px-8 py-6` — standard editorial nav frame at 1280px container.
- Z-layering, in order: video (z-0) → gradient overlay (absolute inset-0 over the video) → nav (z-10) → hero content (z-10). The hero text sits in front of the video and the gradient erases the video at its edges.
- Gradient overlay: `bg-gradient-to-b from-background via-transparent to-background` — fades the video into white at both top and bottom. Because the bg variable is white, this creates a vignette-of-light effect where the video's middle is fully visible and its edges dissolve into the page color. The video doesn't sit on the page; it's *inset* into the page.
- No grid. No columns. The composition is **one centered text block + one centered button + one centered video rectangle**, all axis-aligned to the page center, all governed by the navbar above and the page bottom below.

This is one of the few layouts in the catalog where calling it a "layout" almost overstates the case — it's three vertical zones (nav, hero text, video) on one axis. The choreography is achieved entirely through what's left out.

## Typography

- **Display:** Instrument Serif — Google Fonts' open-source homage to the Times-style editorial workhorse. Used for the logo "Aethera®" (`text-3xl`, `tracking-tight`) and the headline.
- **Body:** Inter, used for nav menu items (`text-sm`), description body (`text-base sm:text-lg`), and CTA labels.
- **Headline scale:** `text-5xl sm:text-7xl md:text-8xl` — 48px → 72px → 96px Tailwind defaults, but with custom `line-height: 0.95` and `letter-spacing: -2.46px`. The -2.46px tracking is unusually specific; foundations recommends -0.04em to -0.06em at 64px+ (which at 96px would land at ~-4 to -6px). -2.46px is *looser* than foundations baseline — Instrument Serif's already-tight default letterforms don't need as much negative tracking as a geometric sans, and -2.46px is a value tuned to this face's optical density at this size.
- **Headline weight:** `font-normal` (400). Most display moments push to 500–600; staying at 400 leans into the elegance of the serif. The headline is meant to feel **read**, not **shouted**.
- **Headline color trick:** main words `#000000`, the italic phrases ("silence," and "the eternal.") are `#6F6F6F`. This is the typographic centerpiece — **italic emphasis colored gray instead of black** inverts the standard "italic = more emphasis" relationship. Here italics are *quieter*, more contemplative, set into the sentence like a held breath. Foundations notes "use weight on the noun, color on the noun, or italic where appropriate" — Aethera uses **color + italic together** as a single quieting move.
- **Description:** `text-base sm:text-lg` (16px → 18px), `max-w-2xl`, `mt-8`, `leading-relaxed` (1.625). Color `#6F6F6F`. The description never reaches black — it's permanently a secondary voice.
- **Nav menu items:** `text-sm` (14px) Inter, "Home" is `#000000` (current page), the other four (`Studio, About, Journal, Reach Us`) are `#6F6F6F`. Same color logic as the headline — current state in black, everything else in mid-gray.
- The "®" on the wordmark is set as superscript, which is the kind of detail that says *brand-considered* without saying anything else. It also reads as restraint — most modern wordmarks drop the ® entirely; keeping it as superscript references mid-century corporate identity (Helvetica-era trademarks).

Single most reusable typographic move: **gray italic for emphasis as a softening device** (not the loud "look at me" of bold).

## Color

- Background: white `#FFFFFF`
- Headlines / logo / CTAs (filled): black `#000000`
- Descriptions / menu items / italic emphasis: gray `#6F6F6F`
- Button text (on black): white `#FFFFFF`
- That's it. **Three colors. The entire site.**

`#6F6F6F` deserves a paragraph. Foundations' 12-step model would place this around step 9–10 of a neutral ramp (~44% luminance). It's intentionally chosen above the typical "secondary text" range (step 11, ~30% luminance) — Aethera's gray is **lighter than safe contrast advice** for body text. 6F6F6F on FFFFFF measures roughly 4.6:1 — barely passing WCAG AA for normal text. At the headline display size it's fine (>3:1 for large text); for the description at 16–18px it sneaks past 4.5:1 only because the description text is *also* at the larger-text threshold (18px+ regular). This is deliberate — the gray is calibrated to feel *light* and *secondary*, even at risk of accessibility marginality.

Foundations' "monochrome-plus-one-accent" pattern is here *without* the accent. It's mono-without-accent — black, white, gray. The button is black; there is no brand hue. That's a confidence move: most brands wouldn't trust their voice enough to omit the accent entirely.

No dark mode implied or supported. The brand identity is white. Inverting would destroy it.

No gradients beyond the video-fade overlay. No grain. No tints. Hard edges, hard colors, three values.

## Motion

Two motion systems coexist: **CSS keyframe entrance** and **JS-driven video fade loop**.

**Entrance choreography (CSS):**

- Keyframe: `fade-rise` — opacity 0→1, translateY 20px→0, duration 0.8s ease-out.
- Three classes apply the same keyframe at staggered delays:
  - `animate-fade-rise` — delay 0s — headline
  - `animate-fade-rise-delay` — delay 0.2s — description
  - `animate-fade-rise-delay-2` — delay 0.4s — CTA button
- Cumulative reveal window: 1.2s from page-ready to last element settled.
- 0.8s is on the slow end of foundations' 150–400ms UI guidance — appropriate here because the motion is **narrative** (curtain-up), not stateful. The visitor is meant to register the page assembling itself.
- 20px translate is foundations-aligned ("30–60px for reveal on enter" is the upper bound; 20px is restrained, matching the brand voice).
- ease-out is the right curve for entrance — content arrives and settles, doesn't bounce.

**Video fade loop (JS via useEffect + useRef + requestAnimationFrame):**

- A rAF loop continuously reads `video.currentTime` and `video.duration`.
- If `currentTime < 0.5s` → opacity = `currentTime / 0.5` (fades in over first half-second).
- If `currentTime > duration - 0.5s` → opacity = `(duration - currentTime) / 0.5` (fades out over last half-second).
- Otherwise: opacity 1.
- On the `ended` event: set opacity to 0, wait 100ms, reset `currentTime = 0`, call `.play()`. This creates a **manual loop with a 100ms invisible cut** rather than using the native `loop` attribute (which would jump-cut).
- The result is that the video appears to be a continuous, gently breathing motion field with no visible loop point. Most users will never notice it's looping.
- The gradient overlay (`from-background via-transparent to-background`) further hides any visual seam by softening the video's top and bottom edges into white at all times.

**Hover motion:**

- CTA buttons (both nav and hero): `scale 1.03` on hover. Foundations recommends 1.0 → 1.02 — 1.03 is one tick louder, appropriate for the only interactive elements on a single-page site that needs to register interactivity at all.
- No specified duration on the hover scale — defaults to whatever Tailwind's `transition-transform` resolves to (~150ms ease).

**No spring, no overshoot, no parallax, no scroll-driven anything.** There's nothing to scroll to. The motion design is intentionally finite — three reveals, one continuous video breath, hover feedback. That's the whole vocabulary.

**No reduced-motion fallback** specified in the brief. Both the fade-rise stagger (mild, would be acceptable to keep) and the video fade (genuinely should be replaced with `poster` or a static frame for reduced-motion users) need explicit `@media (prefers-reduced-motion: reduce)` handling.

## Interaction patterns

- **Nav** is non-interactive in any meaningful way — five menu items linked to (presumably) other pages that don't exist in the brief. Hover state isn't specified for menu items.
- **CTA appears twice**: nav CTA "Begin Journey" (`rounded-full`, `px-6 py-2.5`, `text-sm`, black bg, white text) and hero CTA "Begin Journey" (`rounded-full`, `px-14 py-5`, `text-base`, same colors). Same label, same action, two sizes — the nav CTA is the consolation prize for visitors who don't see the hero CTA (because they scrolled past, or the page didn't load it yet).
- The same-label-twice pattern is **deliberate redundancy**: the nav CTA also serves as a "sticky" version of the hero CTA without actually being sticky.
- The button shape (pill, `rounded-full`) is foundations-canonical for premium brand sites. The 14px horizontal padding × 5px vertical padding on the hero CTA gives an unusually wide-but-short pill — calibrated to read as *generous* (lots of white space inside) without towering.

## Information architecture

- **Single page. Single section.** This is the entire IA.
- Top-level nav: Home / Studio / About / Journal / Reach Us — implies five other pages exist (or are planned) but the brief renders only this one.
- The labels are interesting: "Journal" (not "Blog"), "Reach Us" (not "Contact") — both signal the brand voice. "Journal" implies infrequent, written-with-care posts. "Reach Us" implies relational, not transactional.
- "Studio" first after "Home" implies the brand thinks of itself as a creative practice (architecture / design / craft) rather than a product company.
- No search, no theme toggle, no language switcher, no cart, no sign-in. The site is a brochure with one action ("Begin Journey") that almost certainly opens a contact form or scheduling tool — the funnel is one step long.

## Copy & voice

- **Headline:** *"Beyond silence, we build the eternal."*
- **Description:** *"Building platforms for brilliant minds, fearless makers, and thoughtful souls. Through the noise, we craft digital havens for deep work and pure flows."*
- **CTA:** *"Begin Journey"* — capital-B, capital-J, two words. "Journey" is overused in brand voice but here it sits comfortably because nothing else in the copy is overwritten.

The voice is **contemplative, brand-considered, post-hype** — the language a high-end architecture firm, monastic-inspired studio, or premium creative agency would use. The headline pairs two abstracts ("silence" and "eternal") with one verb ("build"); the italic-gray treatment on "silence" and "the eternal" makes those nouns feel like quoted concepts, not just emphasis. It's the typographic equivalent of saying "we build the so-called eternal" — a kind of self-aware reverence.

**3 best lines verbatim:**
1. "Beyond silence, we build the eternal."
2. "Through the noise, we craft digital havens for deep work and pure flows."
3. "Begin Journey"

Tone risks: "brilliant minds, fearless makers, and thoughtful souls" is precariously close to mantra-speak — the kind of triple-noun chain that ad copy reaches for when the brand can't say what it does. The line works because of what surrounds it (restraint elsewhere), not because the line itself is sharp.

## Tech signals

- **Stack:** React + Vite + TypeScript + Tailwind CSS. Modern but unremarkable.
- **Font loading:** Imports in `/src/styles/fonts.css` (no specifics on woff2 / preload / display strategy in the brief). Foundations would push for self-hosted woff2 with `font-display: swap` and a `<link rel="preload">` on the critical Instrument Serif file (since the headline is the LCP element).
- **CSS organization:** `/src/styles/fonts.css` + `/src/styles/theme.css` split. Clean separation — fonts in one file, animation keyframes in theme. The brief explicitly names `theme.css` as where `fade-rise` lives.
- **Video:** CloudFront-hosted MP4 (`d8j0ntlcm91z4.cloudfront.net/...`). No webm fallback, no `<source>` alternatives. Single-codec delivery is a trade-off — modern browser support is fine, but file size and bandwidth aren't optimized.
- **Custom video loop:** rAF + useEffect + useRef is the right shape. Using `requestAnimationFrame` to monitor `currentTime` is slightly heavy (rAF fires ~60 times/sec just to check video time) — could be IntervalRef or `timeupdate` event listener for less CPU, but rAF gives smooth opacity ramps so the trade is justified.
- **Z-layering** is explicit and clean — `z-0` for video, `z-10` for nav and hero. No deep stacks, no z-index inflation.
- **Container:** `relative min-h-screen w-full overflow-hidden` is the right hero shell. `overflow-hidden` matters here because the video starts at `top: 300px` and extends past the bottom of the viewport on shorter screens.

No SSR, no view transitions, no analytics specified. This is a presentation, not a product.

## What's reusable

1. **Anti-hero recipe:** white background, serif headline, no media-as-backdrop. Just type, button, and one accent rectangle of motion or media. Foundations calls this pattern "anti-hero — Just text" — Aethera adds the inset video as a single accent that doesn't violate the restraint.
2. **Video as inset accent, not background:** `position: absolute; top: 300px; inset: auto 0 0 0` keeps the top of the page pure and lets the video sit *in* the layout rather than *behind* it. Far more sophisticated than the standard "video bg with text on top" pattern.
3. **Gradient overlay for video edge dissolve:** `bg-gradient-to-b from-background via-transparent to-background` reads the page bg via CSS var, fades video edges into it. Works on any bg color — change `--background` and the dissolve follows.
4. **Manual video loop with fade transitions:** rAF-driven opacity ramps at start/end + `ended` event handler with 100ms blackout + `currentTime = 0` reset = seamless loop better than `loop` attribute. The 100ms dead zone is the trick.
5. **Three-class fade-rise stagger:** one keyframe + three CSS classes (`animate-fade-rise`, `-delay`, `-delay-2`) with delays 0 / 0.2 / 0.4s. Reusable for any hero with a stack of 3 elements (headline → sub → CTA).
6. **Calc-based vertical alignment:** `paddingTop: calc(8rem - 75px)` admits the navbar height into the math instead of guessing. Pattern is reusable any time hero content needs to sit relative to a navbar without measuring at runtime.
7. **Gray italic for soft emphasis:** italic phrases set in a lighter color than the main text — inverts the conventional "italic = louder" relationship to make italics *quieter*. Works for editorial / contemplative voices.
8. **Three-color discipline (black / white / `#6F6F6F`):** no accent hue. Foundations' "monochrome-plus-one-accent" without the accent. Works only if the brand is confident enough to omit color and let type carry meaning.
9. **CTA in nav + hero, same label, two sizes:** redundant in a deliberate way. The nav CTA is the always-available shortcut; the hero CTA is the main moment. Same words, same action, different visual weight.
10. **Superscript ®:** mid-century brand-identity reference. Adds maturity in one glyph. Reusable on wordmarks where you want to signal *brand-considered*.

## What's NOT working

1. **A single-section page may not justify the brand investment.** Foundations notes that the hero earns the rest. Here there *is* no rest — Aethera spends an entire page on what amounts to a teaser. If the brand is genuinely a studio with a body of work (which "Studio" and "Journal" in the nav imply), withholding all of it on the homepage is a confidence move that risks reading as *under-construction*. The page needs at least a "Featured Work" or "Recent Journal" section below to discharge the promise the headline makes.
2. **`#6F6F6F` on `#FFFFFF` is borderline for body text.** 4.6:1 ratio sneaks past WCAG AA for the larger description text but lands close to the floor. Bumping to `#6A6A6A` (5:1+) would be invisible aesthetically and safer for low-vision users. The italic-gray phrases inside the headline are fine — large text threshold — but the description is on the edge.
3. **No reduced-motion fallback.** Both the fade-rise stagger (mild, low priority) and the video fade loop (the bigger issue — a slow opacity breathe on a quarter of the screen) need a `@media (prefers-reduced-motion: reduce)` branch that replaces the video with a static poster frame. Trivial to add, currently missing.

## Steal-list for future builds

- **Hero recipe (anti-hero with video accent):** white background, serif headline, gray italic emphasis, single black pill, video inset starting at ~300px from top with gradient edge-fade. Three colors total.
- **Motion recipe (3-class fade-rise stagger):** one keyframe (`opacity 0→1, translateY 20px→0, 0.8s ease-out`), three CSS classes for delays `0 / 0.2s / 0.4s`. Apply to headline, description, CTA in order.
- **Motion recipe (manual video loop with fade):** rAF loop reading `currentTime`/`duration` → opacity ramps 0.5s in / 0.5s out → `ended` event sets opacity 0, waits 100ms, resets time, calls play(). Gradient overlay hides edges.
- **Type recipe (Instrument Serif display + Inter body):** display at `font-normal`, custom `line-height: 0.95`, custom `letter-spacing: -2.46px` (tuned to face). Body Inter at 16–18px `leading-relaxed`. Italic phrases in gray, not black, for soft emphasis.
- **Color recipe (3-color mono):** white bg, black for primary text and filled CTA, `#6F6F6F` for secondary text and italic phrases. No accent hue. Black pill CTA pairs with all of it.
- **Calc-based vertical placement:** `paddingTop: calc(<scale value> - <navbar height>px)` to dial in hero text position relative to navbar without measuring at runtime.

## Open questions

- Why does the video start at `top: 300px` specifically? Is 300px tuned to a specific framing of the video content (where the focal subject sits below 300px from top), or is it just "below the headline"? If it's tuned to the video, the design breaks for any other video clip.
- What's behind the five nav links? Studio / About / Journal / Reach Us all imply substantial subpages — does the design extend to those, or is the homepage the only page that gets this level of restraint?
- Is `#6F6F6F` really the right gray, or would `#6A6A6A` or `#707070` be equivalent visually with better contrast? The -2.46px tracking and `8rem - 75px` calc suggest deep optical tuning — was the gray tuned with the same rigor?
- Does "Begin Journey" go to a contact form, a Calendly, a manifesto page, or onboarding? The single CTA's destination defines whether this is a brochure (manifesto) or a funnel (form/booking).
- Why italic on "silence," and "the eternal." but not on "Beyond" or "we build"? The grammatical units chosen for italicization are nouns + adverbial phrase — the verbs and pronouns stay roman. That's an editorial choice with a specific intent; what is it?
- Is there a dark-mode plan? The brand identity is so committed to white that inverting feels wrong, but a `prefers-color-scheme: dark` user gets no consideration. Does the brand opt out of dark mode entirely, or is it just out of scope?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
