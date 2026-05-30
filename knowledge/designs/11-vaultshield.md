# Design #11 — VaultShield (Password Manager Hero)

**Source brief:** `knowledge/designs/_staging/11-vaultshield.md`
**Category:** Consumer security / password manager
**Hero archetype:** Big-type editorial over full-bleed video, with inline-icon glyphs in headline
**Theme:** **LIGHT** (second light-theme in the batch, following #10 SkyElite)
**Lineage:** Same fadeUp curve `[0.22, 1, 0.36, 1]` + `delay i * 0.15` + `duration 0.6` as designs 03 (Prisma), 05 (Velorah), 12 (next) — clear template family

---

## First impression

A premium consumer-facing security pitch that looks like it could ship for a fintech-adjacent challenger brand. The use of **Helvetica Now Display Bold** (a grotesque licensed face, not a Google free font) and a single saturated purple `#7342E2` immediately signals "designed, not themed." The headline trick — *Lucide icons sitting inline as text glyphs* between the words — is the only thing about this hero you'd remember a week later. Everything else is competent template work; that one move is the design.

The deep-navy text `#192837` on full-bleed video and a generous cream/taupe accent `#F2F2EE` for the secondary button creates a **three-color palette discipline** (navy / cream / purple) that pulls the whole composition toward warm sophistication rather than the default cold-tech-blue you'd expect from a password manager.

## Layout

- **Container model:** `relative w-full min-h-screen` — single full-viewport hero, no scroll content beyond it
- **Content frame:** 1280px max-width centered, both for navbar and hero block
- **Hero content cap:** `max-width: 560px` — narrow text column over a full-bleed video. This asymmetry (560 of 1280) leaves ~720px of breathing room on the right where the video can perform
- **Top spacing:** `paddingTop: clamp(40px, 8vw, 72px)` — fluid vertical rhythm tied to viewport width, not just breakpoints
- **Navbar grid:** 3-zone flex (logo / nav / CTA pair), `px-5 sm:px-8 py-4 sm:py-5`
- **Z-stack:** Video at base (`absolute inset-0`), nav and content at z-10, mobile sheet/backdrop above that

**Reusable pattern:** the fluid `clamp(40px, 8vw, 72px)` top-padding formula is a clean way to handle "hero entrance" spacing without breakpoint clutter.

## Typography

- **Heading:** `Helvetica Now Display Bold`, `clamp(1.65rem, 5vw, 3rem)`, line-height `1.05`, letter-spacing `-0.01em`
- **Body:** `Inter` 300–900 weights, sub-hero at `clamp(0.9rem, 2.5vw, 1.1rem)`, line-height `1.65`, opacity `0.8`
- **CTA label:** `var(--font-body)`, semibold, `clamp(0.9rem, 2vw, 1rem)`
- **Nav links:** `text-sm`, font-medium

Notable choices:

1. **Helvetica Now Display Bold from onlinewebfonts.com**, not Google Fonts. This is a *deliberate departure* from the Geist/Inter-by-default ecosystem most React landing pages live in. The face brings genuine grotesque authority — different vibe from Inter-Display-bold or Geist-bold. Tradeoff: legality of the onlinewebfonts.com source is dubious for production, FOUT risk on initial paint.
2. **`clamp(1.65rem, 5vw, 3rem)`** — heading caps at only **3rem (~48px)**. Modest by 2025/2026 standards (most marketing heroes push 80–128px). The smaller display sits comfortably alongside the inline icons (24px) without making them look like asterisks.
3. **Line-height 1.05** — tight, almost flush. Combined with `-0.01em` tracking (modest, not aggressive), the headline reads disciplined rather than dramatic.
4. **Body line-height 1.65** — pleasantly long for marketing subtext (1.5 would be tighter). The 0.8 opacity softens it further; the navy `#192837` plus opacity = perceived dark gray.

## Color

```css
--color-text: #192837;       /* deep warm navy */
--color-accent: #7342E2;     /* brand purple */
--color-login-bg: #F2F2EE;   /* cream/off-white */
```

**Palette analysis:**

- `#192837` — Not pure black `#000`. Warm navy with a touch of blue + lots of darkness. Pairs well with both the purple accent and cream secondary. Hue ≈ 207°, very low chroma. Same "warmer-than-black" choice you see in family.co and arc.net.
- `#7342E2` — Saturated mid-violet. **First non-greyscale, non-green branded color in the 11-design batch** (prior brands: blue, magenta-pink, terminal green, white/black). Sits in the Linear/Stripe purple zone but distinctly its own — slightly redder than Linear's `#5e6ad2`, slightly bluer than Stripe's `#635bff`.
- `#F2F2EE` — Slightly warm off-white. Used as the *Sign In* button background and the variable name `--color-login-bg` confirms its semantic role. Provides the third palette pole.
- **Mobile sheet bg:** `#CFC8C5` — taupe/warm-grey. *Different* from the cream — darker, more saturated. This is a one-off in the mobile sheet that doesn't recur anywhere else. Makes the sheet feel materially distinct from the page surface.

**Colored shadow:** `box-shadow: 0 4px 24px rgba(115,66,226,0.28)` on the CTA — **the shadow is tinted with the brand purple at 28% alpha**, not a generic grey shadow. This is a small but textbook "designed shadow" move: the CTA glows in its own color rather than casting a neutral drop. Worth stealing for any branded primary button.

**Backdrop tint:** mobile menu backdrop is `rgba(25,40,55,0.35)` — derived from the navy text color, not a neutral grey. Consistency in even the dim layer.

## Motion

Variant `fadeUp`:
```js
hidden:  { opacity: 0, y: 28 }
visible: { opacity: 1, y: 0, transition: { delay: i * 0.15, duration: 0.6, ease: [0.22, 1, 0.36, 1] } }
```

- **Stagger order:** heading (i=0) → subtext (i=1, 150ms) → CTA (i=2, 300ms). Three beats, 600ms entrance window — neither rushed nor sluggish.
- **Easing curve:** `cubic-bezier(0.22, 1, 0.36, 1)` — the "decisive arrival" out-expo-like curve that the foundations file flags as the modern default. **Same curve appears in designs 03, 05, 11, 12** → confirmed template-family lineage.
- **CTA gestures:**
  - `whileHover`: `scale(1.04)` + `brightness(1.1)` — restrained but multi-property (scale + filter combo is richer than scale-only)
  - `whileTap`: `scale(0.96)` — proper press feedback, not just hover-revert
- **Mobile sheet animation:** `x: '100%' → 0`, ease `[0.22, 1, 0.36, 1]`, duration `0.45s` — same curve as fadeUp but longer for the larger physical movement
- **Nav-link stagger inside sheet:** `delay: 0.18 + i * 0.07` — links cascade after the sheet itself is mostly open. 70ms per link is a fast cascade (vs the 150ms hero stagger), appropriate for items the user already expected to see

What's missing in the brief: no explicit `prefers-reduced-motion` fallback. Worth flagging — Framer Motion respects it only if you wire `useReducedMotion()` or set per-variant alternatives.

## Interaction patterns

1. **Inline-icon headline glyphs.** Lucide `Zap`, `LockKeyhole`, `Fingerprint` rendered at 24px and `top: -2px` (optical adjustment for x-height baseline alignment), sitting *between words* not beside them. The 24px size relative to the ~48px heading is roughly 0.5× cap-height — small enough to read as a glyph, large enough to be recognizable as an icon. **This is the signature move of the design.**

2. **Right-side slide-in mobile sheet.** Width `min(88vw, 360px)`, full `100dvh` (correct unit choice — `100vh` would jump on mobile Safari URL-bar changes). Backdrop blur `4px` plus tint. Dramatic shadow `-12px 0 48px rgba(25,40,55,0.18)` — the negative X-offset throws shadow leftward as the sheet enters from the right. Considered.

3. **Two-CTA discipline.** Primary "Start For Free" (purple, white text) + secondary "Sign In" (cream, dark text). Same pill shape (`rounded-full`), same padding (`px-5 py-2.5`). Discipline: only color and contrast differentiate them; geometry stays consistent.

4. **CTA composition.** "Get It Free" with `ArrowRightCircle` icon (20px) — `flex` with `space-between, gap 32px`, `min-width: 210px`. The fixed min-width + space-between keeps the icon hugging the right edge regardless of text length. Premium detail.

5. **Hover semantics on nav links:** "opacity hover effect" — opacity dim/lift rather than color change. Restrained, matches the editorial mood.

## Information architecture

For a single-screen hero, IA is minimal:
- 5 nav items: `Vault / Plans / Install / News / Help` — clear product mental model (Vault=app, Plans=pricing, Install=acquisition, News=updates, Help=support)
- 2 trust CTAs in nav (Start Free + Sign In) plus 1 primary in hero (Get It Free) — three calls-to-action total but properly stratified
- Single value-prop sentence + headline + CTA. Nothing else competes.

**No social proof above the fold.** No logo strip, no rating badge, no install count. The hero relies entirely on visual confidence to earn trust.

## Copy and voice

- **Headline:** "Lock Down Your Passwords with Ironclad Security" — direct, slightly aggressive verb ("lock down"), the noun "Ironclad" is the only character beat. With three inline icons reinforcing the verbs/nouns, the headline reads more visually than literally. *Workmanlike, not memorable in copy.*
- **Subtext:** "Zero stress, total control. VaultShield keeps you covered with unbreakable storage, one-tap access, and pro-grade tools for your non-stop world." — Tries to do too much in one sentence (three benefits + audience descriptor). "Non-stop world" is a thin descriptor; the rest is competent.
- **CTAs:** "Start For Free" (nav), "Get It Free" (hero), "Sign In" — appropriately direct. The hero CTA's "It" is a touch weird (refers to the product implicitly).
- **Voice register:** Confident-consumer. Not "trust us, we're enterprise" (Stripe, 1Password tone). Not "vibes-only" (Family). Splits the difference toward consumer fintech challengers.

## Tech signals

- **Stack:** React + TypeScript + Tailwind + Framer Motion + lucide-react. Standard 2026 marketing-page stack.
- **CSS variable strategy:** `--font-heading`, `--font-body`, `--color-text`, `--color-accent`, `--color-login-bg` — five tokens, semantic naming (`--color-text` not `--color-navy-12`). Clean enough to extend but not a full design system.
- **Font loading:** Heading via `<link>` to `db.onlinewebfonts.com` (a redistribution host of dubious licensing). Body via Google Fonts `display=swap`. **No preload, no subsetting, no `font-display` directive on the heading face** — likely FOUT on first paint.
- **Video:** CloudFront-hosted MP4, `autoPlay muted loop playsInline` — correct attribute set for iOS Safari. `object-cover` with `absolute inset-0`. No `<picture>` fallback, no poster image.
- **Units:** `min-h-screen`, `100dvh` for the mobile sheet (dynamic viewport — modern, correct).
- **Icons:** `lucide-react` — 6 icons used (`ArrowRightCircle, Zap, LockKeyhole, Fingerprint, Menu, X`). Tree-shakable per-icon imports.
- **No CSP, no responsive video sources, no LQIP behind the video** — minor performance concerns for a real ship.

## What's reusable

1. **Inline-icon-as-glyph headline.** The Zap/LockKeyhole/Fingerprint rendered at ~0.5× cap-height, `top: -2px` optical adjustment, `vertical-align: middle`, inline with text. Reusable for any heading that needs visual rhythm without illustration. Works because the icons are *semantically tied* to the words around them, not decoration.
2. **Brand-tinted CTA shadow.** `box-shadow: 0 4px 24px rgba(115,66,226,0.28)` — colored shadow at ~25% alpha of the brand color. Drop into any primary button on any brand.
3. **Staggered fadeUp template.** `i * 0.15` delay + 0.6s duration + `[0.22, 1, 0.36, 1]` ease — the repeated curve across the batch. Reusable as a base hero entrance.
4. **Three-CTA hierarchy without dilution.** Same pill geometry, different colors (purple > cream > nav-link). Two-button nav + one-button hero, never competing.
5. **`100dvh` on mobile sheet.** Correct unit for full-height drawers on mobile Safari.
6. **Brand-tinted backdrop.** `rgba(25,40,55,0.35)` derived from text color, not generic grey. Small touch, cohesive feel.
7. **`min(88vw, 360px)` sheet width.** Plays with viewport size for tiny phones but caps at 360px on tablet/larger — better than fixed `width: 360px`.
8. **Cream/taupe secondary button on white-ish hero.** `#F2F2EE` background as a "warm gray" alternative to true-neutral secondary buttons.

## What's NOT working

1. **Onlinewebfonts.com font source.** Legally questionable redistribution host. Will likely 404 or rate-limit in production. Use a properly licensed Helvetica Now (Monotype) or a near-equivalent free face (e.g., PP Neue Montreal) instead.
2. **No `prefers-reduced-motion` handling specified.** Stagger entrance + scale-on-hover would benefit from a reduced fallback.
3. **Heading caps at 48px** — for a hero this composition could afford more. The 560px content cap could comfortably hold 56–64px headline without overflow.
4. **The mobile sheet bg `#CFC8C5`** isn't grounded in the rest of the palette. It introduces a new neutral that doesn't recur — feels like a designer-mood call, not a system call. Defensible as a "warm wood" surface but slightly orphaned.
5. **CTA min-width 210px** — fine, but combined with `padding 17px 24px` and `gap 32px`, the button gets visually heavy for a single-line label. Could lose 4–6px of vertical padding.
6. **No video poster / fallback** — first paint shows nothing where the video will be, hurting LCP.
7. **Headline copy** does its job but contributes nothing memorable beyond the icon glyphs. A more confident brand voice would lean into the icon trick with shorter words ("Lock. Unlock. Live.").
8. **Single-screen hero** — no scroll content. Fine for a brief, but means the design lives or dies entirely on the hero.

## Steal-list

In priority order, things to lift into the playbooks:

1. **Inline-Lucide-as-text-glyph technique** — codify the 0.5× cap-height + 2px optical-top + `vertical-align: middle` recipe. New entry in **interaction patterns** playbook.
2. **Brand-tinted shadow on primary CTA** — `0 4px 24px rgba(<brand-rgb>, 0.28)`. Add to **color systems** playbook under "shadows belong to the brand."
3. **Brand-tinted backdrop alpha** — derive from text color, not generic black. Add same playbook note.
4. **`clamp(40px, 8vw, 72px)` fluid top-padding formula** — generalize as "fluid section spacing pattern." Layout playbook.
5. **Three-pole palette (text / accent / cream)** — record as a reusable light-theme palette skeleton: deep-warm-anchor + saturated-brand + warm-off-white. Color playbook.
6. **`min(88vw, 360px)` for slide-in sheet width** — record as the sheet/drawer width formula in motion + layout playbooks.
7. **Cubic bezier `[0.22, 1, 0.36, 1]`** — now appears in designs 03/05/11/12. Promote to "house entrance curve" in motion playbook.
8. **`100dvh` on mobile sheets** — explicit reminder in mobile/layout playbook.
9. **Staggered nav-link reveal with `0.18 + i * 0.07`** — record as "post-container element cascade" pattern in motion playbook (different rhythm from hero `i * 0.15`).

## Open questions

1. **Is Helvetica Now licensed properly elsewhere in the broader project?** Or is onlinewebfonts.com the production source? (If so, plan a swap.)
2. **What's below the fold?** Is the design genuinely single-screen, or did the brief crop a longer page?
3. **Why `#CFC8C5` for mobile sheet bg specifically?** Is it sampled from a known surface (wood, paper, leather), or arbitrary? Worth knowing if we generalize.
4. **Why purple specifically for a password manager?** Is it positioning against 1Password (blue), Bitwarden (blue), Dashlane (green)? Or vibes-only?
5. **`--color-login-bg` is an odd variable name** — implies a login form somewhere not in this hero. Is there one downstream?
6. **No reduced-motion behavior described** — what should the brief specify?
7. **No focus states** described for nav links or CTAs. What's the focus-ring color on the purple? (Probably needs to be navy or cream to maintain 3:1 against the violet.)
8. **Hero subtext opacity 0.8 at `#192837` on a video background** — has anyone measured WCAG contrast against the lightest frame of the video?

---

*Extracted: 2026-05-29 | Light-theme #2 in batch | Template family: 03 / 05 / 11 / 12*
