# Brief — Services Landing (Book-a-Call)

**Date:** 2026-05-29
**Type:** New build (generic services template)
**Source:** Live `/build-site` intake via skill

## In one sentence

A calm, confident single-page landing for a professional services business that converts general-audience visitors into booked calls.

## The job to be done

A visitor lands cold, gets enough confidence in 30 seconds to consider the service, scrolls to verify (process, social proof, founder voice), and clicks "Book a call" with the explicit intent to schedule a conversation. The site is the entire sales funnel — there is no pricing page, no signup flow, no docs.

## Audience

**General consumer, no domain expertise assumed.** They've found the site via referral, ad, social, or search. They know the service exists in general terms but not specifically why this provider. They fear: wasting time on a sales call, being upsold, ambiguous pricing. They want: a quick sense of credibility, clarity about what happens after they click, and a feeling that the provider is competent without being aggressive.

## The single action

**Book a call.** Every section of the page serves this. Two CTAs minimum: hero CTA + final CTA section. Optional third CTA inline after the services grid. CTA text: "Book a call" (verbatim — descriptive, low-commitment).

## Voice & tone

3 adjectives: **calm · minimal · confident**
+ trust adjective: **professional / trustworthy**

Anti-adjective: **loud / pushy / salesy**

Implications:
- No "Get 50% off today!" urgency
- No fake countdown timers
- No glaring red CTAs
- No marketing-speak superlatives ("the best", "world-class")
- No stock-photo testimonials
- Italic-serif emphasis instead of bold/loud highlights

## Visual direction

**Reference style:** Mindloop #26 + Aethera #04 + Nexora #40 (the "calm-but-expressive" cluster).

- **Mood references** (cross-batch designs the user would recognize):
  - Mindloop #26 (single accent through italic-serif word emphasis on a strict monochrome page; scroll-driven word reveal on the mission section)
  - Aethera #04 (white-on-white restraint with gray italic emphasis)
  - Nexora #40 (light-mode hero + Instrument Serif italic accent word + clean badge above)
  - Plain.com (the published reference for this discipline tier)
- **Anti-references:** anything loud — Bold Vision #18, TOONHUB #02, Cinematic Streaming #19, Orbis NFT #17. Anything with cyan/neon accent.

### Recommended motion: **measured-leaning-expressive**
From `motion-vocabulary.md`:
- **fade-rise 3-class stagger** for hero (Aethera #04 pattern — 0s / 0.2s / 0.4s delays on H1 / subhead / CTA)
- **Scroll-driven word reveal** on the mission paragraph (Mindloop #26 pattern — words transition opacity 0.15→1 with color shift gray→white based on scroll progress)
- **Card-entrance stagger** for services grid (Prisma #03 pattern — scale 0.95→1, fade in, useInView once, 0.15s stagger)
- **Hover scale 1.02-1.03** on CTAs (universal batch pattern)
- **House easing curve:** `[0.16, 1, 0.3, 1]` (cinematic) for hero entrance and section reveals
- No parallax, no shader, no boomerang. Save motion budget for moments that earn it.

### Recommended palette feel: **strict-monochrome-plus-zero-accent**
From `color-systems.md`:
- Light mode: bg `#FAFAF9` (warm off-white), text `#0A0A0A` (near-black). Surfaces step up via subtle tint: `#F4F4F2` cards, `#FFFFFF` elevated.
- Dark mode: bg `#0A0A0A`, text `#FAFAFA`. Surfaces: `#161616` cards, `#1E1E1E` elevated.
- Opacity ramp for hierarchy (no second color): `text` (100%) / `text/70` (subtitles) / `text/50` (microcopy) / `text/30` (eyebrow labels)
- **Italic Instrument Serif emphasis is the ONLY accent.** No chromatic color anywhere on the page. This is the strongest single visual signature.
- Border-subtle: `border-foreground/10` (light) / `border-foreground/15` (dark)

### Recommended type pairing: **Inter + Instrument Serif (italic accent only)**
From `typography-systems.md`:
- Body: Inter (400, 500, 600)
- Italic accent only: Instrument Serif italic 400 — used for exactly ONE differentiating word per major heading (max 4-5 italic words on the entire page)
- Headline scale: clamp(3rem, 6vw, 5rem) for hero H1, leading-[0.95], tracking-[-0.02em]
- Subhead: clamp(1.125rem, 1.6vw, 1.5rem), text/70 opacity, leading-relaxed
- Microcopy: 12-14px, tracking-widest uppercase for section labels

### Recommended glass/surface treatment
Not core to this brief. Maybe one `liquid-glass`-class hover effect on a single CTA. Otherwise zero glass. Confidence comes from restraint, not material trickery.

## Information architecture

Single-page landing. Sections in this exact order (8 sections):

| # | Section | Job | Notes |
|---|---|---|---|
| 1 | **Nav** | Lightweight identity, single CTA | Brand wordmark + 3 nav links (Services / Process / About) + "Book a call" CTA |
| 2 | **Hero** | Build curiosity, prove this is for them, drive hero CTA | H1 with italic accent + 1-sentence subhead + primary CTA + secondary "See how" link |
| 3 | **Logo strip / proof bar** | Establish credibility instantly | "Trusted by" + 5 placeholder brand wordmarks at text/50 opacity |
| 4 | **Services grid** | Show what they buy (dense — 3 col) | 3 service cards: title + 1-sentence description + "Learn more" link. Card-entrance stagger. |
| 5 | **Process section** | Reassure about the experience | 4-step numbered process (calm voice). Inline italic accent on key step word. |
| 6 | **Mission / about** | Build trust via founder voice | Scroll-driven word-reveal paragraph (Mindloop #26 pattern). Founder photo placeholder + name + credentials. |
| 7 | **Testimonials** | Final social proof before close | 2 testimonials with avatar + name + role + company. Quote-style cards. |
| 8 | **Final CTA section** | Close | Big italic-emphasized line + "Book a call" + small secondary "Send a quick email" |
| 9 | **Footer** | Trust + nav | Brand + 3-col link grid (Sections / Connect / Legal) + © year |

## Stack & constraints

- **Framework:** React 18 + Vite 5 + TypeScript + Tailwind 3
- **Animations:** Framer Motion (`motion/react`)
- **Icons:** lucide-react (specifically: ArrowRight, ArrowUpRight, Check, Calendar, Mail)
- **Theme:** CSS variables + `class="dark"` toggle. Light is default. Theme toggle button in nav.
- **Booking integration:** placeholder href="#book-call" — replaced later
- **Hosting:** undecided — code targets static export (any host works)
- **Content:** generic placeholders throughout, clearly marked

## Playbook picks

- **Hero:** Big-type editorial hero (`hero-patterns.md`)
- **Section rhythm:** Sparse → dense → sparse → dense → sparse alternation (`section-rhythm.md`)
- **Navigation:** Floating-pill at top with brand+links+CTA (`navigation-patterns.md`)
- **Motion:** fade-rise stagger + scroll-driven word reveal + card entrance (`motion-vocabulary.md`)
- **Type:** Inter + Instrument Serif italic single-word accent (`typography-systems.md`)
- **Color:** Strict monochrome + zero chromatic accent + opacity ramp hierarchy (`color-systems.md`)
- **Microinteractions:** Hover scale 1.02-1.03 + smooth color transitions on links (`microinteractions.md`)
- **Footer:** Simple 3-column link grid (`footer-patterns.md`)

## Open risks

1. **Tension noted in Round 3** — "calm + minimal" + "expressive motion" + "dense product-proof" could pull in different directions. Resolution: Mindloop-style "monochrome restraint as the canvas, expressive motion as the punctuation, density confined to services grid." Watch the mockup for whether this lands or feels over-engineered.
2. **Theme toggle is a small but real complexity** — requires Tailwind dark mode config + theme persistence + animated icon swap. Adds ~30 lines.
3. **Italic-serif-emphasis-only accent** means the brand has no chromatic color — riskier than picking ANY single hue. Mitigant: dial up motion craft to compensate. Italic emphasis must be PURPOSEFUL (one word per heading, max).

## Next step

Drafting **full single-page React + Tailwind mockup** immediately (per Round 4 answer). Will save to `studio-services-landing.tsx`. After delivery, you can: (a) accept and customize content/branding, (b) request specific section rebuilds, (c) request a tweak round (different hero archetype, different color approach, etc.).
