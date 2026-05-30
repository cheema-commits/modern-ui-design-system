# Animated Gradient CTA + FAQ + Footer — Design Extraction

**Source:** User paste, batch 1, item 23 of 56
**Captured:** 2026-05-29
**Category:** Marketing section (CTA card + FAQ + footer)
**One-line essence:** Rainbow @property gradient as headliner beside calm FAQ.

## First impression

This design lands in the batch with unusual chromatic temperature. After 22 prior entries that have been overwhelmingly mono-plus-accent, near-black, or muted-neutral, design 23 opens a window to a different aesthetic register entirely: a fully saturated multi-hue gradient card sitting beside a quiet white FAQ. The CTA card is a rectangular fragment of nebula — five overlapping radial blobs in `#fff1aa` (cream), `#ff4b2b` (vermillion), `#8aff8a` (acid green), `#ffd000` (golden yellow), and `#ff1493` (deep pink) on a `#ff8e53` (peach-orange) base — all in motion, drifting and pulsing on independent timing loops. It reads consumer, friendly, almost editorial in the way a Spotify Wrapped or a fintech app might use color to signal "this is for humans, not enterprises."

The asymmetry of the `[1.6fr_1fr]` grid — CTA wider than FAQ — does something subtle but important: it grants the gradient card *the* visual seat at the table, while letting the FAQ play a supporting role on the right. The FAQ doesn't try to compete; it surrenders the spectacle and offers utility. This is a smart hierarchy choice. A 50/50 split would force the FAQ to perform; a 70/30 split would orphan it. At 1.6:1, the FAQ has room to breathe but knows its place.

Below this hero-section pairing is a serene `#fafafa` footer with four columns (`[2fr_1fr_1fr_2fr]`) — logo + description, two link columns, and a newsletter inline form. The footer's most jarring detail is the Subscribe button's `0 12px 24px rgba(0,0,0,0.4)` shadow, which is roughly 4x heavier than typical marketing-footer button shadows. This is either a deliberate hierarchy statement or a calibration miss — covered later.

## Layout & composition

The container math: `max-w-[1100px] w-full mx-auto px-5`. That 1100px ceiling is notable. It's narrower than the SaaS default of 1200–1280px and meaningfully tighter than the editorial 1400–1440px. It signals "we are not trying to fill your monitor" — a deliberate restraint that gives the page editorial composure on large screens. The 20px (`px-5`) inner gutter is a touch tight for the 1100px max — most premium marketing uses 24–32px — but it's defensible and keeps the gradient card visually large within the frame.

Vertical rhythm: `py-20` (80px) on the main and `pt-20 pb-5` on the footer. The footer's 80px top padding mirrors the main's 80px, creating a clean section seam without a divider rule. The `max-[900px]:py-[60px]` collapses both sections by 20px on mobile — a typical breathing-room concession.

The two-column inner grid uses `gap-[30px]` and `items-stretch`. The `items-stretch` is doing real work here: it forces the FAQ column to match the CTA card's height. Without it, the FAQ would settle at its content height and leave the gradient card looking orphaned. With `items-stretch` + `justify-center gap-3` on the FAQ container, the FAQ items sit centered vertically — visually anchored, not top-aligned.

The CTA card itself: `rounded-[24px] py-20 px-10`. 80px vertical padding + 40px horizontal padding inside a card that's already inside a section with 80px top padding — that's a lot of vertical air. The card breathes. The 24px corner radius is on the upper end of "soft modern" (compared to the 12–16px Linear/Vercel default) — it signals consumer warmth, matching the gradient palette.

The footer grid `[2fr_1fr_1fr_2fr]` is rhythmically interesting. The 2-1-1-2 weights give the logo column and newsletter column the wide bookends, with two narrow link columns sandwiched between. This is a clean way to balance the visual mass of a long-form newsletter signup against a long-form brand statement — and it's structurally tidier than a 4-equal-column layout, which always feels government-form.

Mobile collapse: `max-[900px]:grid-cols-1` for the main grid, `max-[900px]:grid-cols-2` then `max-[480px]:grid-cols-1` for the footer. Two-stage collapse for the footer is correct — going straight from 4 columns to 1 would create a 12-row link mountain.

## Typography

Inter, loaded via Google Fonts. The headline `<h2>` carries `font-normal leading-[1.1] mb-[15px]` with inline `fontSize: '3.5rem', letterSpacing: '-0.03em'`. 3.5rem = 56px. Font weight 400 at 56px is a deliberate choice — most marketing CTAs reach for 600–700 weight at display sizes. The decision to keep weight at 400 with -0.03em tracking and 1.1 leading produces a softer, more editorial display register. Combined with the `<br/>` line break ("Ready to Transfer / Without Borders?"), the headline reads as a two-line poetic couplet rather than a punchy command.

The subhead is `text-[0.9rem] mb-[30px] font-normal opacity-85`. 0.9rem = 14.4px. That's small for marketing — and combined with `opacity-85` it sits as a whisper beneath the headline. This is consistent with the "let the gradient do the heavy lifting" intent.

The CTA button at `text-[0.95rem]` (15.2px) is one click smaller than the typical 16px button. The Subscribe button at `text-[0.9rem]` is even smaller. Both use `font-semibold`, so the weight contrast (semibold on the button vs. regular on body) does the work that size doesn't.

FAQ questions: `text-[0.9rem] text-neutral-900 font-normal`. Answers: `text-[0.9rem] text-[#666] leading-[1.6]`. Note the question/answer use the same size but different colors. This is exactly the foundations advice "color is a hierarchy tool stronger than size" — gray-12 neutral-900 question vs. gray-9 #666 answer creates a clear primary/secondary read without altering the type size.

Footer typography: `text-[0.85rem]` (13.6px) throughout for links and copy, with section headers at `text-[0.95rem] font-semibold`. The footer is consciously quieter than the main content — body sizes drop one click smaller, which is the right move.

The single missing piece: there is no display/body weight contrast in the headline itself. Inter at 56px / 400 weight is competent but not protagonist. A more confident design would have pushed to Inter Display at 500 or used a tighter `-0.04em` tracking. The headline plays second fiddle to the gradient on purpose; the type is the supporting character.

## Color

The palette has two distinct regions that almost don't speak to each other.

**Region 1 — The animated gradient:**
- Base: `#ff8e53` (peach-orange, ~oklch(73% 0.16 45))
- Blob 1: `#fff1aa` (pale cream, top-left drifter)
- Blob 2: `#ff4b2b` (vermillion red, top-right drifter)
- Blob 3: `#8aff8a` (acid green, bottom-left drifter)
- Blob 4: `#ffd000` (saturated yellow, bottom-right drifter)
- Blob 5: `#ff1493` (deep pink, center drifter)

This is a six-hue saturated palette in a batch that has been heavily disciplined toward one-or-two-hue restraint. The hues span ~270° of the color wheel — pink (310°) through red (10°) through orange (30°) through yellow (60°) through green (120°) — with only blue/purple/cyan absent. The blue gap is part of why the palette reads "warm" overall: it's a sunset palette without sky, all sun.

The colors are also intentionally NOT in OKLCH. These are sRGB hex values, and they're saturated enough to push at the edges of the sRGB gamut. On a P3-capable display, they'd render brighter; on cheap LCDs, banding might appear at the soft blob edges (though the noise inherent in multiple overlapping radial-gradients masks this).

**Region 2 — Everything else:**
- Body background: `#ffffff` (white)
- Footer background: `#fafafa` (off-white)
- Text high: `text-neutral-900` (Tailwind ~#171717)
- Text low: `#666` and `#888`
- Borders: `#eaeaea` and `#f0f0f0`
- Card shadow: `0 10px 30px rgba(0,0,0,0.05)`

This is a competent, restrained grayscale system. The two-step gray for text (neutral-900 for primary, #666/#888 for secondary) is clean. The two-step gray for borders (#eaeaea active, #f0f0f0 inactive) is a subtle hierarchy cue inside the FAQ accordion.

What makes the *combination* of the two regions interesting is that the gradient card acts as the brand expression — saturated, alive — while everything around it is corporate-neutral. This is actually a sophisticated move: the brand color *is the gradient*, not a hex code. You can't bottle this palette in a static `--brand` token; you have to render it. This makes the gradient itself a brand asset, almost a logo.

The CTA button inside the gradient is `bg-neutral-900` — black against the rainbow. This contrast inversion (dark CTA on saturated gradient) is the strongest visual hierarchy moment on the page. The eye, which has been swimming through the gradient blobs, finds the black button as a clear anchor. This is the right call.

## Motion

This is the section that defines the design. Five blob position animations + five blob size animations = ten simultaneous keyframe animations on one element. All powered by CSS `@property` declarations — fifteen of them (5 x-positions, 5 y-positions, 5 sizes).

The reason `@property` matters: by default, CSS custom properties are typed as `<string>`, which means the browser doesn't know how to interpolate between values. Animating a `var(--x)` from `10%` to `45%` traditionally jumps — no smooth transition. With `@property { syntax: '<percentage>' }`, the browser now knows the variable carries a percentage and can interpolate it frame-by-frame. This is the foundational primitive that unlocked CSS-only animated gradients in 2023–2024.

The choreography:
- `c5-blob1`: 5s cycle, four keyframes (0/25/50/75/100%), wide diagonal traversal
- `c5-blob2`: 6s cycle, three keyframes (0/33/66/100%), prime-number offset
- `c5-blob3`: 5.5s cycle, three keyframes (0/40/70/100%), asymmetric pacing
- `c5-blob4`: 6.5s cycle, three keyframes (0/30/60/100%)
- `c5-blob5`: 4s cycle, four keyframes, fastest mover
- Size animations: 3s / 3.5s / 3.8s / 4.2s / 4.6s — all different primes

The fact that no two durations share a common multiple is critical. If two blobs both cycled at 4s, the eye would catch the synchronicity within seconds and the organic feel would collapse into mechanical loop-spotting. By spacing durations at irregular intervals (3.0, 3.5, 3.8, 4.0, 4.2, 4.6, 5.0, 5.5, 6.0, 6.5 seconds), the visual "phase alignment" of all ten animations doesn't occur for many minutes — the gradient appears endlessly varied.

The easing on every animation is `ease-in-out`. This is the right call for blob-drift motion — `ease-in-out` produces a gentle slow-fast-slow rhythm that mimics fluid dynamics. Linear easing would feel mechanical; spring physics would be inappropriate for ambient motion.

`prefers-reduced-motion` is respected via `@media (prefers-reduced-motion: reduce) { .c5-animated-gradient { animation: none; } }`. This is correctly implemented but it's a *blunt* fallback — the gradient simply freezes at its initial state. A more thoughtful fallback would still show all five blobs at their initial-value positions, which it does because `animation: none` reverts to the at-rest custom property values. The result: reduced-motion users see a static rainbow card. That's the right behavior.

The button hover: `hover:-translate-y-0.5` (2px upward) on both CTA and Subscribe buttons, with `transition-all duration-200`. The CTA also escalates its shadow on hover (`0 10px 20px → 0 14px 30px rgba(0,0,0,0.4)`) via React state. This shadow escalation is the right pattern — it reads as "the button lifted off the surface a touch more" — but the React-driven shadow swap is slightly heavier than necessary; CSS-only with a `box-shadow` transition would have worked.

There is no scroll-driven animation, no IntersectionObserver, no JS animation library. The entire motion vocabulary of this design is `@property` interpolation plus two `hover:` utility classes plus a React `onMouseEnter` for the shadow boost. That's a deliberately small motion surface area for such a visually-active design.

## Interaction patterns

**FAQ accordion:** Classic state-controlled accordion. `activeIndex: number | null`, initialized to `0` (first item open by default). Toggle function checks `activeIndex === index ? null : index`. Only one item open at a time — a single-open accordion, not a multi-open one. This is the right pattern for a marketing FAQ where the goal is to focus attention on one question at a time.

The visual state changes between active and inactive items:
- Border: `#eaeaea` (active) vs `#f0f0f0` (inactive) — both very pale, a 14-unit RGB difference, almost imperceptible until you look for it
- Shadow: `0 4px 12px rgba(0,0,0,0.04)` (active) vs `0 2px 8px rgba(0,0,0,0.02)` (inactive) — doubled both depth and opacity
- Chevron: `ChevronUp` vs `ChevronDown` from lucide-react, size 20
- Below the row: when active, `mt-3 text-[0.9rem] text-[#666] leading-[1.6]` answer block appears

There is no transition animation on the accordion expand. The answer block appears/disappears via conditional rendering. This is a missed opportunity — a `grid-template-rows: 0fr → 1fr` height transition (or even a simple opacity+translate fade) would polish this significantly. The chevron flip is also abrupt — swapping component identity rather than rotating the same SVG. A rotation `transform: rotate(180deg)` with `transition: transform 200ms` is the canonical approach.

**Button hovers:** -2px translate + shadow boost. Standard, well-tuned. The 200ms duration with the default ease falls into the modern "fast, decisive" hover register.

**Newsletter input focus:** `focus:border-[#ccc]` swap from `border-[#f0f0f0]`. Subtle but valid. The `outline-none` removes the default focus ring, which is risky for accessibility — there's no replacement focus indicator. A focused user with keyboard navigation might lose track of where they are. This is a defect that should be flagged.

**Footer links:** `text-[#888] hover:text-neutral-900` with `transition-colors duration-200`. Standard. The color shift from gray-9 to gray-12 is sufficient hover feedback for text links.

## Information architecture

The section is hybrid-purpose. It does three jobs at once:
1. **Conversion CTA** — "Get Started Today" button as the primary action
2. **Objection handling** — FAQ next to the CTA, intercepting common reasons not to convert
3. **Site navigation closure** — footer with full sitemap, newsletter, legal

This is a thoughtful pairing because CTA + FAQ in adjacent columns is a classic "sales objection" layout from landing-page tradition: the conversion target sits beside the answers to "why I shouldn't click." The five FAQ items are well-chosen for a money-transfer service:
1. Transfer limits (regulatory/trust)
2. Recipient requirements (friction)
3. Mobile app (convenience)
4. Cancellation (risk)
5. Currency coverage (capability)

Three are trust/risk questions, two are convenience/capability. The order privileges trust first — "what is the maximum amount I can send" is the highest-anxiety question for first-time users. Smart sequencing.

The footer's four-column structure follows a standard pattern: brand identity (logo + tagline), site navigation, secondary pages, conversion (newsletter). The newsletter being the rightmost column is the natural reading endpoint for left-to-right languages — the last thing the eye lands on before the bottom bar.

## Copy & voice

The headline "Ready to Transfer Without Borders?" is a strong question-form CTA. "Without borders" carries metaphorical weight (no geographic limits) and tone (frictionless). The subhead "Send Money Worldwide at the Best Rates" is functional but generic — every money-transfer service claims best rates. The voice is consumer-friendly fintech with no specific personality.

FAQ copy is informational, polite, not chatty. "Your recipient doesn't need an account" answers the question directly. "Yes, our mobile app is available on both iOS and Android" includes the platform specificity that builds confidence. The voice is competent customer-service English — neither warm nor cold.

The newsletter pitch "Join our newsletter and get notified" is generic. The foundations document specifically calls out "Get one email a month" as a better pattern. This is a missed opportunity.

The footer's "Reliable transfers that always reach their destination on time" leans on two confidence claims (reliability, punctuality). It's earnest but unmemorable.

## Tech signals

- **React + TypeScript + Vite + Tailwind** — modern frontend baseline
- **`useState<number | null>(0)`** — TypeScript-typed accordion state
- **lucide-react icons** (`ChevronDown`, `ChevronUp`) — modern open-source icon set
- **Tailwind arbitrary breakpoints** `max-[900px]:` and `max-[480px]:` — escaping the default sm/md/lg ladder for content-specific breakpoints. Modern Tailwind practice.
- **CSS `@property` declarations** — browser support: Chromium-based since 85, Firefox since 128 (mid-2024), Safari since 16.4 (March 2023). Safe to use in 2026, but the design must not break entirely without it (it doesn't — the gradient just becomes static, which is acceptable).
- **Cloudflare R2 CDN** — `pub-f170a2592d2c4a1485466404c36807be.r2.dev` for the logoipsum SVG. First R2 appearance in this batch. R2 is Cloudflare's S3-compatible object storage with no egress fees.
- **`filter: 'brightness(0)'`** on the SVG logo — a clever trick to render any colored SVG as pure black without modifying the source asset.
- **No `framer-motion`, no `gsap`, no `lottie`** — the entire animation is platform-native CSS.

## What's reusable

1. **The `@property` animated gradient pattern.** This is the single most extractable piece. The fifteen-property declaration block + ten keyframe animations is a copy-paste-tune asset. Strip the colors, swap the hue palette, retune the durations, and you have a brand-different gradient card. The pattern itself — N blobs each with independent position + size animations on irregular durations — is the formula.

2. **The `[1.6fr_1fr]` asymmetric grid for CTA + FAQ.** Pairing a conversion target with an objection-handling list in adjacent columns at 1.6:1 weighting is a refined sales-landing pattern that works for any product with a non-trivial purchase decision.

3. **Color-as-hierarchy in the FAQ.** `text-neutral-900` question + `text-[#666]` answer at the same `text-[0.9rem]` size demonstrates "color > size for hierarchy" cleanly. Reusable for any Q&A, definition list, or label-value pair.

4. **The contrast inversion CTA-on-gradient.** Black button on rainbow gradient is the strongest hierarchy moment. The pattern (saturated busy background + neutral button) is reusable any time a CTA needs to punch through a visually-active container.

5. **`items-stretch` on a 2-column grid with content-asymmetric children.** Stretches the shorter child to match the taller child's height — keeps the visual balance even when content lengths differ.

6. **`filter: brightness(0)`** on colored SVGs to coerce them to pure black. Lightweight and asset-agnostic.

7. **Four-column footer with `[2fr_1fr_1fr_2fr]`** — bookend-weighted footer grid that balances brand and conversion against navigation density.

## What's NOT working

1. **No transition on the accordion expand.** The answer block pops in/out abruptly. Should be a height transition or at minimum a fade.

2. **Chevron swap instead of rotation.** Replacing `ChevronDown` with `ChevronUp` swaps the SVG entirely. A single chevron with `transform: rotate(180deg)` and a transition would be smoother and lighter.

3. **`outline-none` on the email input with no replacement focus indicator.** Accessibility regression. Keyboard users lose focus visibility.

4. **`0 12px 24px rgba(0,0,0,0.4)` on the Subscribe button is too heavy.** 0.4 alpha at 12px offset is more shadow than the visual hierarchy of a footer newsletter button warrants. It competes with the primary CTA inside the gradient card. Should be approximately half the weight — `0 6px 16px rgba(0,0,0,0.15)` or similar.

5. **Headline at 56px / weight 400 is undercommitted.** Either go bigger (72px+) or go heavier (500–600 weight). At 56px/400, the headline doesn't punch the way the gradient deserves.

6. **Subhead at 14.4px is too small for a hero-CTA card.** Should be 16–18px to read as part of the headline group.

7. **Border color contrast in FAQ is imperceptible** (#eaeaea vs #f0f0f0 is a 14-unit RGB difference). The active/inactive distinction relies almost entirely on the shadow change. Either widen the contrast or rely on color-shift on the entire item (e.g., active item gets a slight tint).

8. **No focus-visible ring on the FAQ accordion items.** They're clickable divs without keyboard affordance. Should be `<button>` elements or have appropriate ARIA + focus management.

9. **The gradient card has no noise/grain overlay** — modern animated gradients often pair with a 1–3% noise SVG to reduce banding on cheap displays and add analog warmth. The current implementation may band visibly on some monitors.

10. **The 1100px max-width and 20px gutter feel tight at the upper bound.** 24–32px gutter would breathe better.

## Steal-list for future builds

- `@property` declarations + multi-blob radial gradients + irregular-duration keyframes = the modern animated gradient recipe. Save the 15-property + 10-keyframe block as a reference snippet.
- Pair animated brand-color card with neutral utility component in `[1.6fr_1fr]` grid for any "expressive CTA + functional siblings" layout (CTA + FAQ, CTA + pricing summary, CTA + testimonial card).
- For FAQ accordions: prefer single-open (`activeIndex: number | null`) over multi-open for marketing contexts; use multi-open only for documentation where users compare answers.
- For SVG logos that need to match the surrounding color: `filter: brightness(0)` to force-black, `filter: invert(1)` to force-white.
- Footer column weights `[2fr_1fr_1fr_2fr]` is a tidier balance than `[1fr_1fr_1fr_1fr]` when brand identity and newsletter need the wide bookend columns.
- For motion sites where all animation is CSS-only, `prefers-reduced-motion: reduce { animation: none }` is the minimum acceptable fallback — but consider freezing at a more visually balanced state if the initial-value layout is unflattering.
- Use Tailwind's arbitrary-breakpoint syntax `max-[900px]:` when the design's natural break point doesn't align with the default md/lg ladder. Cleaner than custom config.

## Open questions

1. Will the five-blob gradient feel busy or alive over a 30-second dwell? Should be tested with real users; some may find it distracting while reading the adjacent FAQ.
2. The palette spans 270° of hue without blue — what if the brand wants blue? Does swapping any one blob color break the harmony, or is the formula tolerant?
3. Is there a performance budget impact when ten simultaneous CSS animations run on a page? Particularly on mobile? Worth profiling.
4. Should the gradient card pause its animation when offscreen (IntersectionObserver-driven `animation-play-state: paused`)? Could halve idle GPU/CPU usage on long pages.
5. Does the FAQ-next-to-CTA pattern outperform CTA-then-FAQ stacked? Conversion test would tell.
6. Is the lack of accordion transition a deliberate brutalist choice or a missed polish opportunity?
7. Could the newsletter subscribe button shadow be tied to a "high-emphasis CTA" token reused only on primary actions, rather than reapplied here?
8. What does this design look like with a noise overlay at 2% opacity over the gradient? Likely a meaningful polish improvement.

---
*Analyzer: design-analyzer (max-depth)*
