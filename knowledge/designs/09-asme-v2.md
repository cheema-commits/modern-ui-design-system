# Design 09 — Asme (v2, "Built for the curious")

**Source brief:** `knowledge/designs/_staging/09-asme-v2.md`
**Batch position:** 9 of 56
**Related siblings:** #06 Asme (v1, HLS/hls.js variant). Same brand, divergent design choices.
**One-line:** A cinematic video-hero waitlist page where the entire UI is a stack of liquid-glass pills floating over a deliberately mis-framed loop.

---

## First impression

This is a "video does the work, type does the talking" page. Three deliberate choices set the tone: the looping background video is **cropped from the top** (translate-y-[17%]), the hero block is **pulled above center** (translate-y-[-20%]), and the entire interactive surface is made of **liquid-glass pills** floating in a column. The eye reads: nav pill → serif headline → email pill → subtitle → manifesto button → three social pills. It's almost a poem of horizontal capsules, balanced by a single tall video.

The mood is closer to a perfume brand or an indie publication than a SaaS waitlist. Instrument Serif + glass + black background does heavy lifting; the rest is restraint.

Where it differs from #06 (v1 Asme): v1 invests in a typewriter email-form transition and a gradient-clipped headline. v2 spends its budget on a custom JS fade-loop video system and a *static, confident* serif. Two different bets from the same brand.

---

## Layout & composition

**Container shell:** `min-h-screen bg-black overflow-hidden`, single full-viewport stage. Everything stacks via flex column with z-index layers (video at base, content at z-10, nav at z-20).

**Vertical structure:**
1. Nav pill (`relative z-20`, padded `pl-6 pr-6 py-6`)
2. Hero content (flex-1, centered, pulled up 20%)
3. Social icon footer (`pb-12`, three pills)

**Three deliberate transforms:**
- Video `translate-y-[17%]` — crops the top of the video, content of interest sits in the lower frame
- Hero `-translate-y-[20%]` — pulls the headline + form above optical center, leaves breathing room beneath for the social footer
- Net result: the *composition is bottom-weighted* but the *content is top-weighted* — a productive tension

**Nav container:** `rounded-full px-6 py-3 flex items-center justify-between max-w-5xl mx-auto`. This is the entire nav rendered as a single floating pill — a 2025/2026 staple (Linear, Vercel ship pages, many indie portfolios).

**Hero stack:** `max-w-xl w-full space-y-4` — the email input, subtitle, and manifesto button all live in one 576px-wide column. Small, intimate, magazine-like.

**Social footer:** three `liquid-glass rounded-full p-4` icon buttons in a `gap-4` row. The same pill vocabulary as the nav and email — the page reads as a *system of pills*, not as ad-hoc components.

**Layout grade:** Disciplined. The pill-stack idea is held religiously from top to bottom. No element breaks the visual language.

---

## Typography

| Role | Face | Size | Weight | Notes |
|---|---|---|---|---|
| Headline | Instrument Serif | `text-5xl md:text-6xl lg:text-7xl` | regular | `tracking-tight whitespace-nowrap`, `mb-8` |
| Nav logo | (system sans / default) | `text-lg` | semibold | `gap-2` with Globe icon |
| Nav links | (system sans) | `text-sm` | medium | `text-white/80 hover:text-white` |
| Email input | (system sans) | `text-base` | regular | `placeholder:text-white/40` |
| Subtitle | (system sans) | `text-sm` | regular | `leading-relaxed px-4` |
| Manifesto button | (system sans) | `text-sm` | medium | inside glass pill |

**Key call:** Instrument Serif is loaded via Google Fonts `@import` and applied via *inline style* on the heading only (`fontFamily: "'Instrument Serif', serif"`). Everything else falls back to Tailwind's default sans stack. This is intentional — the serif is *the* design moment.

**Why Instrument Serif works here:** It's a free, character-rich display serif with the slight quirkiness of letterpress. Pairs the cinematic video well — feels editorial, not corporate. "Built for the curious" set in Instrument Serif at 4–5rem on a dark cinematic background is the entire emotional argument.

**`whitespace-nowrap` on the headline** locks "Built for the curious" to one line. The fluid `5xl → 6xl → 7xl` scale ensures it fits across breakpoints without wrapping. This is a deliberate brand choice — the headline as a single confident line, not a poetic stack.

**No mono accent**, no second display face. One serif moment, sans for everything else. Strict.

---

## Color

**Palette:** Almost monochrome. The video is the color story.

| Token | Value | Use |
|---|---|---|
| Background | `#000` (`bg-black`) | Page shell |
| Text high | `#fff` (`text-white`) | Headline, nav logo, button text |
| Text mid | `rgba(255,255,255,0.8)` (`text-white/80`) | Nav links, social icons |
| Text low | `rgba(255,255,255,0.4)` (`placeholder:text-white/40`) | Input placeholder |
| Glass surface bg | `rgba(255,255,255,0.01)` | `.liquid-glass` base |
| Glass hover bg | `rgba(255,255,255,0.05)` (`hover:bg-white/5`) | Hover state on glass pills |
| Submit button | `#fff` solid (`bg-white`) | The one moment of pure white solid |
| Submit icon | `#000` (`text-black`) | Inversion against white circle |

**Color discipline:** The page operates on a single axis — *white opacity*. Everything is white at some alpha, on black, with a video for chroma. The lone exception is the **white submit button with black icon** — the brightest, most assertive moment on the page. It's the only place the page commits to solid color, and that's exactly why it reads as the primary CTA.

**No accent hue.** No brand blue, no warm tint, nothing. This is monochrome-plus-no-accent — the video is asked to carry all warmth, mood, and energy. Premium move when the video genuinely earns it; risky if the video is generic.

---

## Motion

**The headline act:** A custom JavaScript fade-loop for the background video. This is the **exact same pattern as design 04 Aethera** (worth flagging for the playbook).

**Mechanics:**
- 500ms requestAnimationFrame-based fade-in on load and on each loop restart
- 500ms fade-out triggered when `0.55s` remain before video ends (uses `timeUpdate` event)
- `fadingOutRef` boolean prevents re-triggering fade-out from repeated timeUpdate fires
- On `ended` event: opacity → 0, then after `100ms` setTimeout the video resets `currentTime = 0`, calls `play()`, fades back in
- Each new fade cancels the previous animation frame (`cancelAnimationFrame`) to prevent competing animations
- Fades resume from *current* opacity, not snapping back to 0 or 1 — this is the difference between a hand-tuned loop and an amateur one

**Why this matters:** Native HTML5 video looping has a 1–3 frame hiccup at the seam — most users sense it as a "stutter" without naming it. The fade-out → reset → fade-in pattern hides the seam by making the brain expect a brief darkening. The 0.55s lead time gives the fade-out room without eating user attention.

**Trade-off vs design 06 (v1):** v1 uses HLS streaming via hls.js + Mux. HLS provides genuinely gapless loops because the chunked stream can be re-requested from frame 0 without a player reset. But it costs an entire library (~30kb) and a streaming pipeline. v2's custom fade is ~30 lines of JS and runs on plain MP4 via CloudFront. Cheaper, slightly less elegant, almost indistinguishable to a casual viewer.

**Other motion:** All standard Tailwind `transition-colors` and `transition-all` hover transitions on the glass pills and nav links. Duration unspecified — defaults to 150ms. No scroll animations, no entrance choreography, no kinetic type. **The fade-loop carries all motion responsibility.**

---

## Interaction patterns

**Liquid-glass surfaces (catalog of every instance):**
1. Nav pill outer container
2. Login button (top right)
3. Email input pill
4. Manifesto button (centered below subtitle)
5. Instagram icon button (footer)
6. Twitter icon button (footer)
7. Globe icon button (footer)

**That's 7 glass surfaces on one screen.** This is a heavy commitment — glass is doing the work of every UI affordance. Justified by: (a) the dark video background that glass genuinely needs to read against, and (b) the visual consistency it creates. The page would fall apart if any one of these were a solid button.

**The .liquid-glass pattern:**
- Base: `rgba(255,255,255,0.01)` background — barely-there
- `background-blend-mode: luminosity` — preserves underlying color, only mixes lightness
- `backdrop-filter: blur(4px)` — light blur, not a heavy frost
- Inset `box-shadow` for inner glow
- `::before` pseudo-element with gradient border via `mask-composite` trick (gradient stops 0.45 / 0.15 / 0 / 0 / 0.15 / 0.45 — symmetric darker edges, transparent middle, simulates light refraction at the edge of glass)

**The recurring white-circle submit button:**
- `bg-white rounded-full p-3 text-black` with an ArrowRight (size 20) icon
- This appears across multiple designs in this batch — flag as a *brand pattern* for the playbook
- Why it works: maximum contrast inversion on a glass surface, instantly reads as "go," needs no label

**Sign Up vs Login asymmetry:** "Sign Up" is plain white text, "Login" is a glass pill. The visual weight goes to login — odd for a waitlist page where presumably no one has an account yet. Likely a deliberate inversion to make Sign Up read as the "casual" entry point and Login as the "members area," but it does suggest the audience already has accounts. Worth questioning.

---

## Information architecture

Effectively a single-screen IA:
- **Nav:** Features / Pricing / About (hidden below `md:`) — these may or may not link anywhere; on a waitlist page they often don't
- **Account:** Sign Up / Login (top right)
- **Primary action:** Email capture
- **Secondary action:** Manifesto button (probably opens a modal or scrolls to a section that doesn't exist on this page)
- **Social:** Instagram / Twitter / Globe — the Globe is likely "personal site" or "blog"

This is the *pre-product page IA*. There is no product to navigate yet. The nav exists for visual completeness, not function.

---

## Copy & voice

**Headline:** "Built for the curious" — five words, single line. Echoes the indie maker / Stripe-adjacent voice. No subject, no claim, just an audience. Confident.

**Subtitle:** "Stay updated with the latest news and insights. Subscribe to our newsletter today and never miss out on exciting updates." — This is the weak link. Two sentences of newsletter boilerplate. Reads like a generic placeholder, not a brand voice. Compare to v1's positioning and the gap is visible.

**Manifesto button:** Label not specified in the brief, but the *existence* of a "manifesto" CTA on a waitlist page signals seriousness — the brand wants to publish its philosophy before its product. Common move for AI-native and indie SaaS.

**Voice grade:** Headline A, subtitle D. The subtitle should be one short, specific sentence that hints at what subscribers will actually get.

---

## Tech signals

- **Stack:** Vite + React 18 + TypeScript, Tailwind CSS 3, lucide-react
- **No additional libraries.** No hls.js (unlike v1), no Motion/Framer Motion, no Radix. Stripped down.
- **Video:** Plain MP4 over CloudFront, fade-loop in custom JS. Reasonable choice — MP4 is universally supported, CloudFront handles range requests for fast seek, and the custom fade adds ~30 lines.
- **Fonts:** Instrument Serif via Google Fonts `@import` — not optimal for performance (CSS round-trip + extra DNS lookup), but acceptable for a single hero-only face. Could be improved with `next/font` or self-hosted woff2 + preload.
- **Default Tailwind config, no extensions.** Genuinely standard — no custom colors, no font extension, no plugins. The serif is applied via inline style precisely to avoid a tailwind.config.js edit.
- **Accessibility:**
  - `aria-label` on the three social icon buttons (good)
  - `prefers-reduced-motion` not mentioned in the brief — the fade-loop is decorative but the video itself is the bigger motion concern. This is a gap.
  - Glass surfaces on a dark cinematic video need a contrast audit — the white/40 placeholder is likely below APCA fluent reading thresholds.

---

## What's reusable

**The reusable kernel:**

1. **Pill-stack hero pattern** — every interactive surface as a glass pill in a vertical stack. Holds together when the entire page commits.

2. **Custom JS fade-loop for video** — ~30 lines, matches Aethera (#04) exactly. Worth extracting as a hook (`useVideoFadeLoop`) with config `{ fadeDurationMs: 500, leadTimeS: 0.55, resetDelayMs: 100 }`. Pattern appears in at least 2 designs so far.

3. **The white-circle ArrowRight submit button** — `bg-white rounded-full p-3 text-black` with `<ArrowRight size={20}>`. Recurring CTA pattern in this batch.

4. **Liquid-glass class** — the rgba(255,255,255,0.01) + blur(4px) + mask-composite gradient border. Reused 7 times on this page alone; should be a tokenized class in any glass-heavy system.

5. **The two-axis translate trick** — video shifted `translate-y-[17%]` to crop, hero shifted `-translate-y-[20%]` to recenter content. A small but high-leverage move for video-hero compositions.

6. **Instrument Serif as the sole display moment** — strict mono-face discipline + one premium serif for the headline alone.

---

## What's NOT working

1. **Subtitle copy is filler.** Newsletter boilerplate. The headline writes a check the subtitle can't cash. Replace with one specific sentence (what readers actually get).

2. **Sign Up as plain text, Login as the pill** is backwards for a pre-launch waitlist. Either flip them or make both plain text with the email pill as the only CTA.

3. **No `prefers-reduced-motion` story for the looping video.** Should have a `poster` fallback + `<video>` paused on first frame for reduced-motion users.

4. **Google Fonts `@import` round-trip** adds 100–300ms to first paint. For a serif that's the brand's emotional core, self-host or preload.

5. **Nav links to "Features / Pricing / About"** on a waitlist page where there is no product. Either drop them or be honest about destinations.

6. **Manifesto button has no label specified** in the brief — and the button is centered alone below the subtitle, which is structurally odd. Suggests "Read the manifesto" or "Our philosophy" — but as-written it's a mystery surface.

7. **Glass-on-video contrast** likely fails APCA fluent thresholds at the placeholder text. Needs a tested-on-real-video audit.

8. **whitespace-nowrap headline** assumes "Built for the curious" stays this exact length forever. Any copy edit (e.g., "Built for the deeply curious") breaks the layout.

---

## Steal-list

Patterns worth lifting verbatim:

- The `useVideoFadeLoop` hook (500/0.55/100ms config) — works for any hero video, hides loop seams
- `.liquid-glass` class as a tokenized utility — pairs with any dark video/gradient hero
- The pill-stack hero composition — nav pill + email pill + glass button + social pills as a unified vocabulary
- The white-circle ArrowRight submit button — universal "go" button on dark glassy surfaces
- The `translate-y-[17%]` video + `-translate-y-[20%]` content trick for video-hero balance
- Instrument Serif as a single, restrained display moment (free, character-rich, available on Google Fonts)

---

## Open questions

1. Where does the "Manifesto" button go? Modal? Separate page? Anchor? The brief doesn't say.
2. Why are Login/Sign Up both present on what reads as a pre-launch waitlist?
3. What happens after email submit — confirmation toast? Page swap? Inline success state?
4. Mobile behavior of the headline (`whitespace-nowrap` + `text-5xl`) on 320px screens — does it overflow?
5. Reduced-motion fallback for the video loop — is there a poster frame, or does the video simply pause?
6. Are the three nav links real or visual?
7. Why CloudFront MP4 (#09) vs Mux HLS (#06) when the brand is the same? Different teams? Different budgets? An A/B test of streaming-cost vs perceived smoothness?

---

## Cross-design notes

**Asme appears as #06 (v1) and #09 (v2)** — two distinct page designs from the same brand. Per the brief, a 3rd Asme variant is expected at #16.

**Divergence summary (v1 → v2):**

| Dimension | #06 Asme v1 | #09 Asme v2 |
|---|---|---|
| Video pipeline | HLS via hls.js + Mux | MP4 via CloudFront + custom JS fade-loop |
| Headline | "A new way to think and create with computers" | "Built for the curious" |
| Headline treatment | gradient-clipped white/70 | solid white, Instrument Serif |
| Email capture | Collapsing button → form with typewriter placeholder | Static 3-pill stack (email + subtitle + manifesto) |
| Social footer | None | Three glass icon pills |
| Tech weight | Heavier (hls.js library) | Lighter (custom JS only) |

The two designs share: brand name, Globe logo, nav structure (Features / Pricing / About), dark cinematic aesthetic, liquid-glass vocabulary. They diverge on: streaming tech, headline philosophy, form interaction model, footer presence.

This is a useful natural experiment — same brand identity expressed through two different *interaction philosophies*. v1 is choreographed (typewriter, transitions); v2 is static-confident (one serif moment, ambient video loop).
