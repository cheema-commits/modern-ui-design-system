# Asme (v1, no-code AI app) — Design Extraction

**Source:** User paste, batch 1, item 6 of 56
**Captured:** 2026-05-29
**Category:** SaaS landing / AI-native interface
**One-line essence:** Single-screen AI-native hero with collapsing email capture over HLS video.

## First impression

This is the "Apple keynote stillness" applied to a no-code AI app — a fullscreen dark canvas, a serif-display headline that fades up, and one button that morphs into an email field. The signal that distinguishes this Asme variant from the other branded siblings in the batch is the **HLS Mux stream** (not CloudFront) feeding a fullscreen background video, combined with a **distinct `glass-pill` class** that's separate from the generic `liquid-glass` pattern. The third signature is a **typewriter placeholder** that re-types after submit and auto-resets after 4 seconds — a small loop that gives the hero a heartbeat even when the visitor is idle.

## Layout & composition

- **Single h-screen w-screen page, no scroll** — explicit `overflow-hidden` on `<main>`, no scroll narrative, no sections below the fold. Hero earns 100% of the surface.
- **Flex column with `BackgroundVideo`, `Navbar`, `Hero` rendered in order** — the video sits absolutely positioned underneath; flex children stack vertically with `flex-1` on Hero to push it to vertical center.
- **`max-w-5xl` content wrapper centered** — both the navbar inner container and the hero content cap at the same width (~64rem), so vertical alignment is consistent.
- **Glass-pill navbar floating at top** — `rounded-full` container, `px-6 py-3`, not edge-pinned. Sits inside an outer `px-6 py-6` shell, giving breathing room from the viewport edge.
- **Gap rhythm in hero:** `gap-12` between tagline/headline/CTA stack at the container level; explicit `mb-4`, `mb-6`, `mt-2` overrides for fine-tuning. Vertical rhythm leans on flex gap rather than margin discipline.
- **Z-stack:** video at the floor, navbar at `z-20`, hero content at `z-10`. No middle layer for gradient overlays — the dark stream itself sells the contrast.

## Typography

- **Display:** Instrument Serif via **inline `fontFamily`** on `motion.h1` (not Tailwind utility). The choice is deliberate — Instrument Serif is Google-hosted, free, and gives the same "Apple keynote serif" feel as Editorial New or Tobias without paid licensing.
- **Body:** Inter (weights 300, 400, 500, 600) via Tailwind `--font-sans` token set in `@theme`. Tailwind v4 syntax — not the legacy `tailwind.config.js`.
- **Headline gradient text:** `bg-gradient-to-b from-white via-white/95 to-white/70 bg-clip-text text-transparent` — a top-to-bottom fade from pure white to 70% white. Subtle enough that on a screenshot it reads as solid white; in motion it gives the headline a hint of dimensionality.
- **Tagline tracking:** `tracking-[0.2em] uppercase` at `text-[10px] md:text-[11px]` — textbook cap-treatment (foundations call for +0.05em to +0.1em on caps; this site doubles that to make the tagline read as a label, not a sentence).
- **Body letter-spacing:** `-0.01em` set globally on `body` — matches the foundations recommendation of "0 to -0.005em" but slightly tighter. Reads as a deliberate typographic stance.
- **Headline sizing:** `text-4xl md:text-[64px]` with `tracking-[-0.01em] leading-[1.1]` — at 64px, foundations would call for -0.02em to -0.04em tracking. This headline runs slightly looser than ideal for the size, but the serif character widths compensate.
- **CTA copy sizing:** `text-[14px]` for button + form, `text-[13px]` for "Play Video Demo" — a tight micro-scale that signals UI text vs marketing copy.

## Color

- **Background:** pure `#000` via `--background` CSS variable. Foundations warn against true black for body text but bless it for OLED-friendly hero canvases — this is the latter.
- **Foreground:** pure `#fff` via `--foreground`, then graded down through `white/95 → white/70` in the headline gradient and `white/80 → white/45` in body/placeholder copy.
- **Selection:** `selection:bg-white selection:text-black` — the intentional inverse. Tiny detail that signals "we thought about everything." This is the kind of fingerprint Emil Kowalski-tier sites bake in.
- **liquid-glass for nav + login button** — the shared workhorse glass treatment.
- **`glass-pill` class is distinct from `liquid-glass`:** `rgba(255,255,255,0.04)` background + `backdrop-filter: blur(16px) saturate(180%)` + `border-radius: 9999px` + `box-shadow: none !important`. The `!important` and the saturate(180%) are the giveaways — this class is specifically tuned to sit on top of a video background where shadows would muddy the edges and where saturation boost compensates for the heavy backdrop blur softening the underlying frame.
- **No accent color whatsoever.** Pure mono. The "color accent" is the video itself shimmering through the glass.

## Motion

- **Framer Motion imported from `motion/react`, not `framer-motion`** — this is the 2025+ rebrand of the library. The package is now `motion` on npm. The site is on the current edition.
- **Navbar entry:** `y: -20 opacity: 0 → y: 0 opacity: 1` — slides down from above the viewport. No transition spec given (uses Motion defaults: ~0.3s ease-out).
- **Tagline:** `opacity: 0 y: 10 → opacity: 1 y: 0`, `delay: 0.1` — small 10px translate, the smallest in the cascade.
- **Heading:** `opacity: 0 y: 20 → opacity: 1 y: 0`, `duration: 1, ease: [0.16, 1, 0.3, 1]` — the "decisive arrival" curve from the motion foundations. 1-second duration is on the long edge but appropriate for a hero centerpiece.
- **CTA area:** `delay: 0.4` — sits after the headline lands.
- **"Play Video Demo":** `delay: 0.8` — the final beat of the entry cascade. The delay ladder is **0.1 → (0.4 = headline + 0.3 implicit gap) → 0.4 (CTA) → 0.8 (footer link)** — a deliberate staircase.
- **AnimatePresence `mode="wait"`** toggles between button and email form, 0.2s scale 0.95→1. The `mode="wait"` choice (vs `popLayout` or default) means the exiting element fully animates out before the new one animates in — cleaner for state swaps where layout might shift.
- **Submit icon swap:** ArrowRight → Check via the same AnimatePresence pattern inside the form.
- **Typewriter placeholder:** 60ms per character. Two states: pre-submit ("Enter Your Email Here For Early Access") and post-submit ("You Will Receive Notifications By Email"). 4-second auto-reset back to the button state. This is a **hand-coded** typewriter (`useEffect` + `setInterval`), not a library — the 60ms cadence and two-string switching are too specific for off-the-shelf hooks.

## Interaction patterns

- **Email capture as collapsing button** — the primary CTA *is* the email field. No separate "Sign up here" link, no modal. Click "Get early access" → button morphs into a pill-shaped form → submit → checkmark → 4s → back to button. This is the single most studyable pattern on the page.
- **Typewriter placeholder gives the empty form a heartbeat** — without it, an idle email field reads as a dead input. The typewriter says "this is alive and ready for you."
- **Submit toggles ArrowRight → Check icon** — micro-feedback that the submit succeeded.
- **4s auto-reset** is unusual. Most sites leave the success state up indefinitely. The reset implies the site expects this to be the *only* CTA — if the user doesn't capture, the loop invites them to try again. It's also a small confession that the form is a demo, not a real backend hookup.
- **No hover lift on the CTA button** — only `hover:border-white/30 hover:bg-white/[0.02]`. The bg shift is so subtle (2% white) it's practically invisible. Restraint over advertised polish.

## Information architecture

- **Single page** — no nav targets actually go anywhere (Features, Pricing, About are unlinked anchors).
- **Primary nav (hidden on mobile):** Features, Pricing, About — three items, no dropdowns, no command palette, no search.
- **Right side:** Sign Up (plain text) + Login (glass-pill button). Sign Up has lower visual weight than Login, which is unusual — typically Sign Up is the conversion target. Here, the *real* conversion is the hero email capture; Login is for existing users.
- **No footer**, no logo strip, no social proof, no testimonial, no scroll. The page is exactly what it claims to be.

## Copy & voice

- **Tagline:** `"BUILD A NO-CODE AI APP IN MINUTES"` — direct, specific, sets the value prop in five capitalized words.
- **Headline:** `"A new way to think and create with computers"` — Apple cadence. "A new way to..." is the construction Apple has used for product launches since the original Mac campaign. Confident enough to borrow it; vague enough to mean almost anything.
- **CTA:** `"Get early access"` — soft commitment, not "Sign up" or "Try free." Implies the product is gated, which makes the form feel exclusive.
- **Form success:** `"You Will Receive Notifications By Email"` — slightly stilted Title Case, but the typewriter rendering makes it feel deliberate.
- **Secondary CTA:** `"Play Video Demo"` — utility label, no flourish.
- **Tone:** AI-native, confident, calm. The page never says "AI-powered" or "revolutionary" — the restraint *is* the AI-native signal.

**Three best lines verbatim:**
1. "A new way to think and create with computers"
2. "BUILD A NO-CODE AI APP IN MINUTES"
3. "Enter Your Email Here For Early Access"

## Tech signals

- **Vite + React + TS + Tailwind CSS v4** — current 2025/2026 stack. `@theme` syntax confirms Tailwind v4 (the new theme-as-CSS-variable approach, replacing `tailwind.config.js`).
- **Motion** from `motion/react` (the 2024+ rebrand of framer-motion).
- **lucide-react** for icons — Globe, ArrowRight, Check. Lightweight, tree-shakeable, current default for craft-tier sites.
- **hls.js** — the giveaway for non-CloudFront video. The conditional `video.canPlayType("application/vnd.apple.mpegurl")` check + Hls.js fallback is the standard recipe.
- **HLS Mux stream** (`stream.mux.com/...m3u8`) — Mux is the developer-focused video host. Choosing Mux over CloudFront or self-hosted MP4 signals adaptive bitrate (mobile vs desktop) and probably analytics.
- **`@tailwindcss/vite` plugin** — current Vite + Tailwind v4 integration. No PostCSS pipeline.

## What's reusable

1. **Collapsing-CTA email capture pattern** — button → form → submit → checkmark → reset. Drop-in for any landing page where the goal is a single email capture.
2. **Typewriter placeholder hook** — `useState` + `useEffect` + `setInterval` at 60ms, two-string state machine. Reusable as a generic "alive empty state" utility.
3. **Glass-pill vs liquid-glass class distinction** — the practice of having a *second* glass treatment specifically for floating pills on video backgrounds (with saturate(180%) and shadow:none) is a pattern worth lifting wholesale.
4. **Inline `fontFamily` for a single display element** — avoiding a custom Tailwind extension just to use one serif. Tradeoff is reusability, but for a one-off display heading it's cleaner.
5. **Gradient-clipped headline (`bg-clip-text text-transparent`)** — `from-white via-white/95 to-white/70` for a subtle "screen reflection" feel on pure white text over video.
6. **HLS Mux + hls.js setup pattern** — the canPlayType fallback recipe is exactly 12 lines and works everywhere.
7. **Selection styling as fingerprint** — `selection:bg-white selection:text-black` on `<main>` as a single tasteful detail.
8. **AnimatePresence `mode="wait"`** for state-swap inside a fixed-position container — cleaner than crossfade for button-to-form transitions.
9. **Delay ladder pattern (0.1 → 0.4 → 0.8)** — a reusable cascade for any hero entry animation.
10. **`max-w-5xl` shared between nav and hero** — gives the page invisible alignment between the floating nav and the centered content.

## What's NOT working

1. **Headline tracking is slightly loose for 64px serif.** Foundations recommend -0.02em to -0.04em at this size; the site uses -0.01em. The serif character widths absorb some of this, but a tighter setting would read more "designed."
2. **No `prefers-reduced-motion` handling visible in the brief.** The typewriter, the long 1s headline entry, and the AnimatePresence state swaps all need reduced-motion fallbacks. Motion-sensitive users will see a busy hero.
3. **The 4s auto-reset on the success state is opinionated bordering on confusing.** A user who just submitted their email and looks away for 4 seconds will return to find the form reset — they might wonder if it submitted at all. Better: persistent checkmark + small "We'll be in touch" copy.

## Steal-list for future builds

- **Hero recipe:** gradient text + AI tagline (uppercase, 0.2em tracked) + collapsing email form + secondary "Play demo" link, all stacked with `gap-12` inside a `max-w-5xl` flex column.
- **Motion recipe:** delay ladder 0.1 / 0.4 / 0.8 + AnimatePresence `mode="wait"` + the `[0.16, 1, 0.3, 1]` arrival curve for the centerpiece.
- **Email-capture pattern:** button → form → submit → 4s auto-reset, with typewriter placeholder driving the empty state.
- **Type recipe:** gradient-clipped Instrument Serif heading + Inter body + cap-tracked label.
- **Color recipe:** pure black + glass-pill vs liquid-glass distinction + inverse selection styling.
- **Video recipe:** HLS Mux stream + hls.js conditional shim + absolutely-positioned full-cover video with `pointer-events-none`.

## Open questions

- Is the headline gradient (white → white/70) actually perceptible in production, or is it a Figma-level detail invisible at runtime? Worth screenshot-testing.
- Does the typewriter respect `prefers-reduced-motion`? Brief doesn't say.
- Is the 4s reset configurable, or hard-coded? For a real product, this should be event-driven (e.g., reset on input focus), not timer-driven.
- Why pick Mux over CloudFront here? The bandwidth bill on a hero video on a landing page can run thousands/month at scale — Mux's adaptive bitrate is the likely reason, but the brief doesn't justify it.
- The nav links (Features / Pricing / About) appear non-functional. Is this a v1 placeholder, or is the page genuinely single-screen-forever?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
