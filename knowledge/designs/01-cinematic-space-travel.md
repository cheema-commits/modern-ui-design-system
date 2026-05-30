# Cinematic Space-Travel (Mars Voyage) — Design Extraction

**Source:** User paste, batch 1, item 1 of 56
**Captured:** 2026-05-28
**Category:** Brand cinematic
**One-line essence:** Liquid-glass nav floats over looping space video, serif headlines blur in.

## First impression

This is a brand-cinematic landing in the lineage of Apple product pages and luxury automotive sites — the video does 80% of the storytelling and the UI is reduced to glass chrome floating on top. The serif-italic display + liquid-glass pill nav + manually-loop-faded MP4s read as a 2025/2026 take on "premium cinematic" that consciously rejects the AI-mesh-gradient default. Two screens, no scroll narrative, motion is the message.

## Layout & composition

- **Grid system:** No formal multi-column grid in the hero. Content stack is centered with `max-w-2xl` on copy blocks. Capabilities section uses `grid grid-cols-1 md:grid-cols-3 gap-6` with `px-8 md:px-16 lg:px-20` horizontal padding (no fixed max-width — full-bleed responsive padding scales the rhythm).
- **Hero pattern:** "Video-anchored centered stack" — full-viewport looping background video at 120% scale (top-anchored, `object-top`) with a vertically-justified content column. Above-the-fold reads: fixed navbar (top-4) → centered hero stack (badge → headline → subhead → CTA pair → 2 stat cards) → partner row pinned to bottom (`pb-8`).
- **Section rhythm:** Two full-height sections only. Hero is sparse-centered; Capabilities is sparse-header + dense-bento (3-card row). Density gradient: 6 stacked elements in hero (max one per row) → header + 3 horizontal cards in section 2.
- **Above-the-fold inventory:** Logo, 5-item pill nav, "Claim a Spot" CTA, badge, ~85px headline, subhead, two CTAs, two stat cards, partner chip + 5 partner names. 11 distinct UI surfaces above the fold — surprisingly dense for a "cinematic" page, held together by the glass material making everything feel like one stratum.
- **Footer pattern:** No footer in spec. The Capabilities section ends with `pb-10` and the 3 cards — site terminates on density.
- **Asymmetry/symmetry:** Hero is symmetric (everything center-aligned). Navbar is symmetric (48×48 logo balanced by 48×48 invisible spacer — explicit symmetry hack). Cards are asymmetric inside (icon top-left, tag cluster top-right `justify-end`, title-and-body bottom-left). The card-internal asymmetry is the only break from the otherwise rigid center axis.

## Typography

- **Display:** Instrument Serif italic (Google Fonts, `ital@0;1`). Used for headlines, stat numbers, partner names, card titles. Responsive sizes: hero `text-6xl md:text-7xl lg:text-[5.5rem]`, Capabilities heading `text-6xl md:text-7xl lg:text-[6rem]`, stat numbers `text-4xl`, card titles `text-3xl md:text-4xl`, partner names `text-2xl md:text-3xl`. Tracking is aggressive: `tracking-[-4px]` on hero headline, `tracking-[-3px]` on Capabilities heading, `tracking-[-1px]` on stat numbers and card titles. Leading is collapsed: `leading-[0.8]` on hero, `leading-[0.9]` on Capabilities heading, `leading-none` on stat numbers. The italic-serif + crushed leading + negative tracking is a deliberate editorial flex — closest reference is paco.me's PP Editorial New treatment.
- **Body:** Barlow (Google Fonts, weights 300, 400, 500, 600). Used for nav links (`text-sm font-medium`), subhead (`font-light leading-tight`), tag chips (`text-[11px]`), card body (`text-sm font-light leading-snug max-w-[32ch]`), kicker (`text-sm`). Barlow is a slightly condensed humanist grotesque — pairs with Instrument Serif by sitting *narrower* than typical sans body, leaving the serif as the wide/expressive sibling.
- **Hierarchy mechanism:** Pure face contrast (italic serif vs sans grotesque) does almost all the hierarchy work. Weight is barely used as a hierarchy tool — body is `font-light`/`font-medium` only. Size carries the rest. Color is binary (white + white/90 + white/80) — opacity tiers, not gray ramp. The "// Capabilities" kicker uses ASCII-comment markup as a visual demarcator, which is a small but distinctive choice.

## Color

- Pure black background `bg: #000` confirmed (body-level). White text throughout (`text-white`, `text-white/90`, `text-white/80`). No accent hue. No gradients in the chrome (gradients exist only inside `.liquid-glass::before` borders as the 6-stop white-alpha shimmer).
- **Liquid-glass treatments as the only chrome.** Two variants: `.liquid-glass` (1% white bg, blur 4px, inset top-light shadow) and `.liquid-glass-strong` (blur 50px, deeper shadow, brighter border-shimmer stops 0.5/0.2). The `::before` pseudo-element with masked linear gradient creates a "rim light" effect that simulates light wrapping around glass edges — this is the closest thing in the design to a true accent: shimmering white-on-white border treatment.
- **The CTA color hierarchy** is inverted from convention: secondary CTA is bare text + icon (no chrome), primary CTA is heavier blur + shadow on the same near-transparent material, and the one *truly* solid surface on the page is the "Claim a Spot" pill (`bg-white text-black`) and the "New" chip inside the badge. Solid white is reserved for two micro-touches — that's the discipline.

## Motion

- **BlurText word-by-word:** 3-step keyframes from `{filter: blur(10px), opacity: 0, y: 50}` through `{filter: blur(5px), opacity: 0.5, y: -5}` to `{filter: blur(0px), opacity: 1, y: 0}`, total duration 0.7s, `ease: easeOut`, `times: [0, 0.5, 1]`. Stagger is `(i * 100) / 1000` seconds — 100ms per word. The mid-state overshoot (`y: -5`) is the cinematic touch: words "settle down" rather than slide up — physics inversion that reads like dust settling.
- **Framer Motion entry ladder:** every hero element gets `initial: {filter: blur(10px), opacity: 0, y: 20}` + `ease: easeOut`. Delays: badge 0.4s, headline (BlurText, starts immediately on visibility), subhead 0.8s, CTAs 1.1s, stats 1.3s, partners 1.4s. The 0.4s gap before the first element is the cinematic dead-air — the page lets the video establish before content appears. Total reveal takes ~2s; longer than typical SaaS (~600ms) — this is theater pacing.
- **Custom rAF FadingVideo:** `FADE_MS = 500`, `FADE_OUT_LEAD = 0.55s`. The crossfade is fully JS-driven via `requestAnimationFrame`, reads current opacity from `video.style.opacity` so consecutive fades resume from wherever the last interrupted. `loop` attribute is intentionally OFF — looping is reimplemented via `ended` event with a 100ms `setTimeout` to reset `currentTime`. The `timeupdate` listener flips a `fadingOutRef` when `duration - currentTime <= 0.55` to start the outro fade BEFORE the video ends — preempting the cut so the visual fade aligns with the implicit narrative beat, not the technical end-of-file.
- **Notable:** All motion is JS-driven, no CSS transitions on the videos. This is unusual and deliberate — gives precise control over the fade curve and crucially allows the `cancelAnimationFrame` interrupt pattern that lets fades "merge" mid-flight. Standard CSS transition wouldn't survive a re-trigger cleanly.

## Interaction patterns

- **Sticky navbar:** `fixed top-4 px-8 lg:px-16 z-50`. The nav floats inset from the top edge rather than flush — small but distinctive (Apple did this on iOS Liquid Glass; web nav usually flushes to 0).
- **Liquid-glass pill nav (center, desktop-only):** `px-1.5 py-1.5` outer pill containing 5 text links (`px-3 py-2 text-sm font-medium text-white/90`) ending in a solid white CTA pill (`bg-white text-black`) + `ArrowUpRight` icon. The white CTA pill nested inside the glass pill is the only structural color contrast on the page.
- **48×48 logo circle + invisible 48×48 spacer:** explicit symmetry hack — rather than `flex justify-between` letting the center pill drift, the brief uses an invisible right-side spacer of the same dimensions as the logo so the center pill is *truly* centered. Tells you the designer cared about the optical center, not just the layout balance.
- **Default border-radius override `9999px`:** Tailwind config sets `rounded` → pill. Every "rounded" without an explicit size becomes a pill. This is a brand-level decision that propagates everywhere — combined with the few explicit `rounded-[1.25rem]` (cards) and `rounded-[0.75rem]` (nested icon squares), the corner language is: round pills for chrome, soft squircles for content.
- **CTA hierarchy:** Primary uses `liquid-glass-strong` (heavier blur, more presence) + `rounded-full`; secondary is bare text + filled play icon. No third option. The pattern echoes Apple's "Buy / Learn more" but in a glass material instead of a solid color.

## Information architecture

- **2 sections total:** Hero + Capabilities. Almost a single-screen brand statement with a "what we do" follow-up. Closer to a film poster + producer credits than a typical SaaS landing.
- **Primary nav:** Home, Voyages, Worlds, Innovation, Plan Launch. The verbs are storytelling words ("Voyages" not "Trips", "Worlds" not "Destinations", "Innovation" not "Tech", "Plan Launch" not "Book Now"). Vocabulary is part of the design — Mission Control language layered onto a marketing site.
- **Density gradient:** sparse hero (6 vertical elements with white space between) → header + dense 3-card bento (each card holds 1 icon + 4 tag chips + title + body = 7 information units × 3 cards = 21 units in the second screen). Classic sparse→dense rhythm but compressed into 2 sections.
- **Stat cards in hero:** Two glass cards (`p-5 w-[220px] rounded-[1.25rem]`) with a clock and globe icon + Instrument-Serif numbers ("34.5 Min", "2.8B+") + Barlow labels. Slightly tongue-in-cheek labels ("Average Videos Watch Time", "Users Across the Globe") — these stats are about a media platform, not a space company. Reveals the actual product underneath the cinematic costume.

## Copy & voice

- **Headline pattern:** declarative + cosmic ("Venture Past Our Sky Across the Universe"). No verb-as-CTA — it's a poetic imperative, not a marketing imperative.
- **Tone (3 adjectives):** cinematic, premium, aspirational.
- **3 best lines verbatim:**
  1. "Venture Past Our Sky Across the Universe" — the headline. Hero stacks all the weight on "Sky" and "Universe" as the conceptual poles.
  2. "Discover the universe in ways once unimaginable. Our pioneering vessels and breakthrough engineering bring deep-space exploration within reach—secure and extraordinary." — em-dash, the word "vessels", and the "secure and extraordinary" closer all sound written, not generated.
  3. "Collaborating with top aerospace pioneers globally" — partner chip line. Quietly assertive, no superlatives, doesn't oversell.

## Tech signals

- **React 18.3.1 + Tailwind + Framer Motion 11.11.17 via CDN only (no build).** `window.Motion = window.FramerMotion`. No bundler, no TS, no Vite — entire app is `<script type="text/babel">` blocks with `window.X = X` exports.
- **Babel standalone 7.29.0** for in-browser JSX. Acceptable for a portfolio/marketing demo; would be a dealbreaker in production.
- **CloudFront-hosted MP4 videos** (paths under `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`). Likely AI-generated (`hf_` prefix + timestamps suggests Hugging Face or similar generative video).
- **Material Icons used as raw SVG paths, not the icon font.** Three Material paths inlined (image, movie, lightbulb) at `h-6 w-6` with `currentColor` fill. Avoids loading the Material font entirely.
- **Default Tailwind border-radius override** (`DEFAULT: "9999px"`) is a config-level signal — the design has a strong corner philosophy.

## What's reusable

1. **The two-variant liquid-glass utility pair.** `.liquid-glass` for chrome (nav, chips, cards) at blur(4px) and `.liquid-glass-strong` for the primary CTA at blur(50px). The masked-pseudo-element rim light is the secret sauce — gives glass edges directional light without needing a real lit environment.
2. **The 48×48 logo + invisible spacer trick** for centering a pill nav cleanly. Explicit symmetry beats `justify-between` for hero nav.
3. **BlurText word-by-word reveal with mid-state overshoot.** The 3-keyframe `y: 50 → -5 → 0` is the move — words appear to overshoot and settle rather than slide up cleanly. Reusable as a "premium headline reveal" primitive.
4. **The cinematic delay ladder** (0.4 / 0.8 / 1.1 / 1.3 / 1.4s) for hero entrance. ~2-second total reveal — far longer than SaaS standard. Steal for brand-cinematic moments.
5. **The FadingVideo rAF crossfade pattern.** Manually disable HTML5 `loop`, use `ended` + `setTimeout(100)` + `currentTime = 0` to reset, and use `timeupdate` to start the outro fade 0.55s before end. Continuous-shot feel from a 30-second clip.
6. **The "// Capabilities" kicker pattern.** ASCII-comment markup as section label. Cheap, distinctive, signals technical/editorial.
7. **The opacity-tier text color system** (`text-white` / `text-white/90` / `text-white/80`) instead of a gray ramp on black. Works because backgrounds vary — opacity gives different reads on different video frames.
8. **Card composition rule:** icon top-left (44×44 nested glass square `rounded-[0.75rem]`) + tag chips top-right (`justify-end` flex-wrap), title and body bottom. Asymmetric internal layout in a symmetric grid — repeatable formula for "premium feature card."
9. **The pill-default border-radius config.** `rounded` → 9999px by default. Aggressive, but commits the design to a corner language.
10. **The video preempt fade** — `duration - currentTime <= 0.55` triggers outro fade *before* the video technically ends, hiding the cut. Reusable for any seamless-loop video background.

## What's NOT working

1. **CDN-only React + Babel-in-browser is fragile in production.** No subresource integrity beyond the CDN, no version pinning recovery if unpkg has an incident, Babel standalone parses on every page load (visible delay before JSX-mounted UI renders). Fine for a demo, dangerous for a brand site that needs LCP < 1.5s.
2. **No `prefers-reduced-motion` fallback specified.** The entire site is motion — videos autoplay, words blur in, fades chain. Users with reduced-motion preference get a broken experience or get content that never fades in. Critical omission for a brand site.
3. **Two heavy videos with no poster fallback, no preload prioritization, no `data-saver` consideration.** `preload="auto"` on both means both clips download eagerly on cellular. The cinematic pacing falls apart on a 4G connection where the first fade-in waits for the network.
4. **Accessibility of the nav is unclear** — the center pill is "desktop only" with no mobile-nav pattern specified. The 5 text links inside the glass pill might fail WCAG contrast on a bright video frame (white/90 on white-ish water-frame in some clips).
5. **Stat labels ("Average Videos Watch Time") betray the "space voyage" cosmetic** — these are media-platform metrics dressed in a Mars-mission costume. Either the brief is conflating two products, or the cinematic costume is undermining the actual product story.

## Steal-list for future builds

- **Hero recipe:** Full-viewport rAF-crossfaded background video at 120% scale + top-anchored + no overlay + glass chrome floating above. Vertical stack: nav (top-4 inset) → badge → blur-in serif italic headline → light-weight sans subhead → glass-CTA + bare-text-CTA pair → two stat glass cards → partner row pinned bottom. Total reveal animation: ~2 seconds with delay ladder.
- **Section rhythm recipe:** 2 sections only. Section 1 = centered sparse cinematic. Section 2 = `// Comment-kicker` + 2-line italic-serif heading + 3-card glass bento. Each card: icon top-left + tag-chip cluster top-right + title-and-body bottom.
- **Motion recipe:** Every entrance starts at `{filter: blur(10px), opacity: 0, y: 20}` + `easeOut` + delay ladder (0.4 / 0.8 / 1.1 / 1.3 / 1.4s). For headlines, BlurText: split by words, motion.span each, 3-keyframe with mid-state overshoot at `y: -5`, 100ms stagger, 0.7s duration. Videos via rAF crossfade, manual loop, preempt outro fade 0.55s before end.
- **Type recipe:** Instrument Serif italic display only, aggressive negative tracking (-4px hero, -3px section, -1px small), crushed leading (0.8 hero, 0.9 section, none on numbers). Barlow body weights 300/400/500/600 — `font-light` for body, `font-medium` for nav. Two faces, opacity-tier color, no weight contrast for hierarchy.
- **Color recipe:** Pure black bg `#000`. White text in three opacity tiers (white / white/90 / white/80). Zero accent hue. Liquid-glass with masked rim-light gradient is the only chrome treatment. Solid white (`bg-white text-black`) reserved for two micro-CTAs only.

## Open questions

- Does the brief intend a mobile pattern for the center pill nav? `lg:` desktop-only is specified but no mobile fallback exists.
- Is the "media platform inside space costume" intentional, or is this a portfolio piece where the copy was swapped late?
- The two videos appear AI-generated (`hf_` prefix); is the brand willing to ship that, or are these placeholders for licensed footage?
- No third section / footer / contact / pricing — is the site really meant to terminate on the Capabilities bento, or is this an excerpt?
- `prefers-reduced-motion` strategy is undefined. For a motion-first brand, what's the static-poster fallback?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
