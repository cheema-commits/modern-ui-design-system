# Design #30 — Foundation of New Digital Epoch

**Source:** Batch 1, items 31+32 (deduped, identical pastes)
**Stack:** React + TypeScript + Tailwind v4 + Motion + lucide-react + clsx + tailwind-merge
**Category:** Web3/infrastructure landing — hero + logo marquee
**Spec ref:** `knowledge/designs/_staging/30-foundation-digital-epoch.md`

---

## First impression

This is the first design in the batch where the **page itself doesn't full-bleed**. The hero is a discrete rounded-[48px] card floating inside a `max-w-[1400px]` container, with the lightest shadow imaginable — `0_40px_100px_-20px_rgba(0,0,0,0.03)`. The body background is `#f9fafb` (warm off-white, slate-50 territory), and the card sits on it like a polaroid on a desk. Same paradigm as RIVR #24 and Axion #15.

What lands first: an autoplaying ambient video filling the entire card, with a `scale-105` transform pushing its edges off-frame so the rounded corners never reveal a hard video edge. On top of it: an editorial headline in Outfit display ("Foundation of the / new digital epoch") in nearly-black `#0a1b33`. Below, suspended at `absolute bottom-10`, a pill-shaped floating navbar with backdrop-blur — the convention-inverting move that defines the whole design.

The vibe is **enterprise-grade Web3** — sober palette, geometric typography, ambient video instead of mesh gradients, marquee of recognizable brand logos as social proof. Not crypto-bro, not Stripe-clone. Closer to Toly Studio or a16z crypto in tone, with the polish of Linear.

## Layout

### The "page as card" paradigm

Three nested layers:
1. **Page bg** — `#f9fafb`, full viewport
2. **Card frame** — `max-w-[1400px] mx-auto rounded-[48px] bg-white border-slate-200/50 shadow-[0_40px_100px_-20px_rgba(0,0,0,0.03)] overflow-hidden h-[600px]`
3. **Content/video** — inside the card, video at `z-0` absolute, content at `z-20`, navbar at `z-30`

This breaks the dominant 2025/2026 hero pattern of full-bleed gradients. Implications:
- The card has a **definite ceiling** (`h-[600px]` fixed) — no fluid `100vh` hero. You see it whole on any 13"+ screen.
- The shadow is so light (0.03 alpha at 100px blur) it reads as **physical presence**, not drop shadow. The card "is" rather than "floats."
- Border `slate-200/50` is the faintest possible edge — visible at the corner where shadow ends, invisible where shadow takes over.

### Internal hero composition

Within the 600px card:
- Top-left content cluster, padded `px-8 md:px-16 pt-12 md:pt-16`. Items aligned `items-start` (not centered) — this is the "editorial corner" composition.
- Headline + subhead + CTA stack in the upper-left third.
- Bottom-center floats the nav at `absolute bottom-10 left-1/2 -translate-x-1/2`.
- The remaining ~70% is breathing room dominated by the ambient video.

This is a **negative-space composition**: the message lives in one corner, the brand atmosphere fills the rest. It's the inverse of centered hero conventions.

### Marquee below

The marquee sits at `mt-10` below the card — it does NOT live inside the card. This intentional placement means:
- Card = "the message"
- Marquee = "the proof"
- The seam between them is a 40px gap, no divider

Logo cards are `h-24 w-40` (96 × 160px) pill-shaped containers. The masking gradient on the marquee container fades edges to transparent — a standard but well-executed touch.

## Typography

### The Outfit appearance

**Outfit** is the first appearance of this face in the batch. It's a geometric display sans by Smartsheet — modern, slightly humanized geometric, free on Google Fonts. Think: Manrope's geometric cousin, or what Gilroy would be if it weren't behind a paywall.

Why Outfit and not Inter Display here? Outfit has:
- **Tighter apertures** than Inter Display — more contemporary, less "default tech"
- **Slightly condensed proportions** on caps — reads more "editorial newspaper" than "SaaS dashboard"
- **A confident `g`** (single-story) — gives display headlines character without going full Tasa Orbiter

This is significant: the batch has used Inter Display, Geist, Söhne, Sohne-likes. Outfit signals **the team wanted a quieter, less-tech-y display face**. It's a Web3 design that doesn't want to look like a Web3 design.

### Type scale

| Element | Size (mobile) | Size (desktop) | Weight | Family | Color |
|---|---|---|---|---|---|
| Headline | `text-[42px]` | `text-[56px]` | medium (500) | Outfit display | `#0a1b33` |
| Subhead | `text-[14px]` | `text-[15px]` | 400 | Inter sans | `#64748b` (slate-500) |
| Nav text | `text-[12px]` | `text-[12px]` | 600 (semibold) | Inter sans | `text-slate-500` → `#0a1b33` |
| CTA | `text-[12px]` | `text-[12px]` | 600 | Inter sans | white on `#0a152d` |

Note the **42→56px display jump** is modest. This isn't a 120px Linear-style display moment — the headline is restrained because the *card itself* is the visual hierarchy. Big type would compete with the card's quiet authority.

### Tailwind v4 token discipline

The CSS uses `--font-sans` (Inter) and `--font-display` (Outfit) as Tailwind v4 theme tokens. Same v4 cluster as #13, #24, #28. The Google Fonts import is a single line:

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Outfit:wght@400;500;600&display=swap');
```

Important: only **3 Outfit weights** (400/500/600) — display rarely needs more. Inter has 4 (400/500/600/700) because it's doing body + UI weights.

## Color

### Palette breakdown

- **Page bg:** `#f9fafb` — slate-50, warm-cool neutral
- **Card bg:** `#ffffff` — pure white, max contrast against page
- **Card border:** `slate-200/50` — `#e2e8f0` at 50% alpha = ~`#f0f2f6`
- **Card shadow:** `rgba(0,0,0,0.03)` — barely-there, 100px blur
- **Headline ink:** `#0a1b33` — deep navy, NOT black. Has a blue tint at high zoom.
- **Body ink:** `#64748b` (slate-500) — standard secondary text
- **CTA bg:** `#0a152d` — slightly darker than headline ink, deeper navy
- **Nav glass:** `bg-white/90 backdrop-blur-2xl` — 90% opaque white with 40px blur

### Why "near-navy" instead of black

`#0a1b33` has hue ≈ 220° in OKLCH — a faint blue cast. Pure `#000` on a near-white page reads harsh and synthetic. The navy ink:
- Pairs naturally with the cool slate-50 page bg
- Reads "professional infrastructure" rather than "loud headline"
- Gives the video background room to set the mood (videos with neutral content layer naturally under deep navy without clashing)

### Per-logo brand gradients — the smart move

Each marquee logo gets ITS OWN brand-colored gradient that reveals on hover:
- Procure → blue gradient
- Shopify → yellow gradient
- Blender → blue gradient
- Figma → purple gradient
- Spotify → pink/red gradient
- Lottielab → yellow/green
- Google Cloud → light blue
- Bing → cyan/teal

This is **not** a generic "lift on hover" — the gradient *is* the brand's identity made manifest. When you hover Spotify, you see Spotify-green-pink. When you hover Figma, you see Figma's purple-blue. The hover *recognizes the logo it lives behind*.

Combined with the `group-hover:brightness-0 group-hover:invert` move on the SVG itself, the effect is:
- Resting: gray-tinted logo, white pill, slate border
- Hover: logo flips to pure black, behind it the brand's gradient fills the pill
- Result: maximum logo legibility (black > gray) PLUS brand color reveal

That's a four-layer animation (border, gradient scale, gradient opacity, image filter) that fires in one transition. Sophisticated.

## Motion

### Three motion tiers

**Tier 1 — Atmosphere (constant, slow)**
- Video plays continuously at `autoPlay loop muted playsInline`
- `scale-105 transition-transform duration-1000` — the 1000ms transform suggests the scale is a settling-in animation on mount, not a hover effect (no `:hover` is mentioned). The video arrives at 105% scale gently.
- Marquee scrolls infinitely via CSS `@keyframes` — `translateX(0) → translateX(-50%)`, paused on hover

**Tier 2 — Entrance (one-time, choreographed)**
- `motion.div` on text — fade in + slide up (default Motion init)
- `motion.nav` on navbar — fade + slide up, **delayed** after the text. Classic staggered entrance.
- These run once on mount. The order communicates hierarchy: message → navigation.

**Tier 3 — Interaction (micro)**
- Contact CTA: `motion.button` with hover scale animation
- Nav buttons: text color transition `text-slate-500 → text-[#0a1b33]`
- Marquee cards: border darkens `slate-200/60 → slate-300`, image inverts, gradient reveals

### The CSS-keyframe marquee detail

Spec is explicit: **pure CSS keyframes**, not JS-driven scroll. This is the correct call:
- Marquee animations don't need state; they're decorative
- CSS is GPU-composited transform animations — won't drop frames
- `animation-play-state: paused` on hover is a one-line freeze

Render the list **twice inline** for the seamless loop. Translate by `-50%` (half the doubled list's width = the original list's width). Classic technique, no library needed.

### The `scale-105` on video — what it actually does

The 5% upscale pushes the video's edges OUTSIDE the visible card area. If you didn't upscale, you'd see:
- Possible video edge artifacts at the card's rounded corners
- Black bars if the video aspect doesn't match the card aspect

With `scale-105` and `object-cover`, the video over-fills, the rounded mask `overflow-hidden` clips the excess, and you NEVER see an edge. Practical engineering disguised as motion.

## Interaction patterns

### Nav placement inversion

The biggest pattern statement: **the nav lives at the BOTTOM of the hero, not the top of the page**.

```
absolute bottom-10 left-1/2 -translate-x-1/2 z-30
```

Implications:
1. **No global nav above the card.** The page chrome is the card. Nav is inside it.
2. **Reading order is inverted** — message first (top-left), navigation last (bottom-center)
3. **Hierarchy is asserted**: the headline owns the attention, the nav is "available when you're ready"

This is a **brand confidence move**. Only works when:
- The page is short enough that nav isn't urgently needed
- The headline communicates the product clearly (or there's no product yet — i.e., a foundation/protocol page)
- There's no mega-menu or multi-product nav requirement

For an infrastructure/foundation page (the product is "the foundation"), this is brilliant. For a SaaS product page with 5 features, this would be wrong.

### Floating glass nav

```
bg-white/90 backdrop-blur-2xl px-1.5 py-1.5 rounded-full
shadow-[0_12px_40px_rgba(0,0,0,0.08)] border border-slate-200/40
```

Three layers:
- 90% white over the video — readable but tinted by what's behind
- `backdrop-blur-2xl` (40px blur) — kills video detail behind the nav for legibility
- Thicker shadow than the card (`0_12px_40px_rgba(0,0,0,0.08)`) — the nav is lifted relative to the card

The internal nav structure:
- **Left:** circular "logo" placeholder, `w-9 h-9`, with the star "✦" character — a placeholder, but presented like a real brand mark
- **Middle:** "Products" + "Docs" text links, 12px semibold, slate-500
- **Right:** "Get in touch" pill button — `bg-white px-5 py-2 rounded-full` with a lucide `ChevronRight` — same styling as the marquee logo cards (intentional consistency)

The "Get in touch" pill matches the marquee card styling **exactly**. That's a deliberate signal: the nav CTA and the brand cards are siblings in the design system.

### Logo card hover choreography

```
group relative h-24 w-40 shrink-0 flex items-center justify-center
rounded-full bg-white border border-slate-200/60 shadow-sm
hover:border-slate-300 transition-all overflow-hidden
```

Resting state:
- White pill, faint slate-200 border, subtle `shadow-sm`
- Logo SVG centered, natural color but muted by being on white

Hover state (group-hover):
- Border darkens to slate-300
- Inner gradient div: `scale-150 opacity-0 → scale-100 opacity-100` (i.e., shrinks IN as it appears)
- Logo SVG: `brightness-0 invert` — combined, this turns any-color SVG to pure black
- Result: black logo on brand-color gradient on darker-border pill

The `scale-150 → 100` direction is unusual. Most hover gradients scale UP (expand to fill). This one **contracts in from outside the pill** — the gradient is initially too big and invisible, then snaps to fit and reveals. More energetic than a fade.

## IA

### Single section, two zones

This design is one section split into:
1. **Card zone** (hero) — message + nav
2. **Marquee zone** (proof) — 8 logos infinite loop

No "below the fold" content is implied. This is a teaser-style page or the top of a longer one. The IA assumption: anything else lives below this fixture and is not part of this design's scope.

### Nav hierarchy

- "Products" — what we make
- "Docs" — how to use it
- "Get in touch" — primary contact CTA, visual weight (white pill with chevron)

Three items. No login, no pricing, no blog. Foundation-style brand presentation — content is sparse, intent is clear.

## Copy & voice

### Headline reading

> "Foundation of the / new digital epoch"

- **"Foundation"** — establishes the noun. A foundation is infrastructural, not a product.
- **"new digital epoch"** — capitalized "new" lowercase signals serif-editorial restraint, not corporate caps
- Forced line break after "the" — visually centers "new digital epoch" on its own line, gives it dignity
- "Epoch" — chosen over "era" or "age" because it has more weight. An era is a long time. An epoch is a *transition* — Web2 to Web3.

### Subhead

> "Designing products, powering ecosystems and laying the foundation of a decentralized web for enterprises, builders and communities alike."

Three-verb opening ("Designing, powering, laying") — anaphora that signals breadth without specifics. Then "decentralized web" — first explicit Web3 reference. Then "for enterprises, builders and communities alike" — covers all three target audiences.

Voice: confident, infrastructural, slightly aspirational. Not jokey, not corporate-stiff. The "...alike" softens the enterprise tone.

### Microcopy

- "Contact Us" (CTA, card) vs "Get in touch" (CTA, nav) — variation, not duplication
- "Products", "Docs" — flat nouns, no decoration
- No headline tagline before the H1 (no "Building the future of finance" eyebrow)

## Tech signals

- **Tailwind v4** with `@theme` tokens for `--font-sans` and `--font-display`
- **Motion** library (formerly Framer Motion) — `motion/react` imports
- **lucide-react** — `ChevronRight` icon
- **clsx + tailwind-merge** — modern utility-merging pattern. `clsx` for conditional class composition, `tailwind-merge` to dedupe conflicting Tailwind classes. Standard 2025/2026 React app convention; almost always seen together (often via `cn()` helper from shadcn-ui).
- **svgl.app** — public SVG logo registry. Provides clean, optimized brand SVGs for logo clouds. Recent (2024+) resource, increasingly common.
- **CSS `@keyframes`** for marquee — no library needed, GPU-composited transform animation
- **`maskImage` linear-gradient** edge fade — modern CSS, well-supported, no JS

The tech stack is the **current 2026 React-marketing default**.

## What's reusable

### 1. The "page as card" frame

```tsx
<main className="min-h-screen bg-[#f9fafb] py-10">
  <section className="relative w-full max-w-[1400px] mx-auto
    rounded-[48px] bg-white border border-slate-200/50
    shadow-[0_40px_100px_-20px_rgba(0,0,0,0.03)]
    overflow-hidden h-[600px] flex flex-col">
    {/* content */}
  </section>
</main>
```

This is portable to any hero. The shadow values, radius, max-width are the formula.

### 2. Floating bottom nav

A reusable pattern for foundation/teaser pages. The full prescription:
- `absolute bottom-10 left-1/2 -translate-x-1/2 z-30`
- `bg-white/90 backdrop-blur-2xl`
- `rounded-full px-1.5 py-1.5`
- `shadow-[0_12px_40px_rgba(0,0,0,0.08)] border border-slate-200/40`

### 3. Per-brand hover gradient on logo marquee

The structural pattern:
```tsx
{logos.map((logo) => (
  <div className="group relative h-24 w-40 ... overflow-hidden">
    <div className={`absolute inset-0 ${logo.gradient}
      scale-150 opacity-0
      group-hover:scale-100 group-hover:opacity-100
      transition-all duration-500`} />
    <img className="group-hover:brightness-0 group-hover:invert
      transition-all duration-500" src={logo.src} />
  </div>
))}
```

Reusable for any logo wall where you want logos to feel "alive."

### 4. CSS-keyframe marquee with edge mask

```css
@keyframes marquee {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
.marquee {
  animation: marquee 40s linear infinite;
  mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent);
}
.marquee:hover { animation-play-state: paused; }
```

### 5. Scale-105 video over rounded mask

Whenever a video lives inside a rounded container, the `scale-105` trick avoids edge artifacts. Memorize this.

## What's NOT working

- **Fixed `h-[600px]` card** — won't adapt gracefully to very tall viewports. A 1440×900 laptop gets 600px of card with 300px of empty page below. A 3840×2160 monitor gets a comically small card. Should probably scale or use `min-h` + intrinsic content.
- **No mobile spec for the marquee card sizes** — `h-24 w-40` on a 360px mobile shows ~2 cards per viewport. Probably fine, but no breakpoint guidance.
- **`backdrop-blur-2xl` on the nav over video** — performance varies. On low-end devices, 40px blur over animated video can drop frames. Consider `backdrop-blur-xl` (24px) as a fallback.
- **No `prefers-reduced-motion` mention** anywhere — video, marquee, entrance animations. Spec should add `motion-reduce:` variants.
- **"✦" star as logo placeholder** — fine for a design exercise, never for production. The real brand mark needs to be specified.
- **Subhead at `text-[14px]`** on mobile is below ideal body size. 15px minimum is the modern floor. Even on the bigger breakpoint it's only 15px — restrained, but borderline.
- **Marquee logo card dimensions (`h-24 w-40`)** — 96px tall pills with logos centered in them have a LOT of empty space. Some logos (Spotify wordmark) won't read at this aspect.

## Steal-list

1. **Page-as-card paradigm** — `max-w-[1400px] rounded-[48px]` floating on `#f9fafb` with a 0.03-alpha shadow. The most premium quiet move in the batch.
2. **`scale-105 transition-transform duration-1000` on video inside rounded mask** — solves edge artifacts AND gives a slow settling animation in one trick.
3. **Floating bottom-center nav** — `absolute bottom-10 left-1/2 -translate-x-1/2` with glass styling. Inverts navbar convention; works for foundation pages.
4. **Per-logo brand-color hover gradient** — each logo reveals its own brand color. Logo + ITS brand, not generic.
5. **`group-hover:brightness-0 group-hover:invert` on SVG logos** — universal trick to turn any-color SVG to pure black on hover. Pairs with the gradient reveal.
6. **CSS-only infinite marquee** with `mask-image` edge fade and `:hover { animation-play-state: paused }`. No JS library.
7. **Twice-rendered marquee items** for seamless loop at `translateX(-50%)`.
8. **Outfit + Inter pairing** — Outfit display (free, Google Fonts) as a less-tech alternative to Inter Display. Quiet, geometric.
9. **`#0a1b33` deep navy ink** instead of `#000` for headlines on white. Pairs with slate-50 page bg.
10. **Tailwind v4 `--font-sans` + `--font-display` tokens** — clean type theme architecture.
11. **clsx + tailwind-merge as a paired dependency** — modern `cn()` helper convention.
12. **svgl.app as a logo source** — public SVG registry, easy logo wall assembly.
13. **Match the nav CTA pill to the marquee card pill exactly** — the design system cohesion move.
14. **Headline forced linebreak** to control display rhythm ("Foundation of the / new digital epoch").
15. **Three-tier motion layering** — atmospheric (video, marquee), entrance (Motion fades), interaction (hovers). Each tier respects the others.

## Open questions

1. **Is the video file size budgeted?** Ambient video at 1400px wide and 600px tall is heavy. AV1 or HEVC?
2. **What's the responsive collapse for mobile?** The 56px headline becomes 42px, but the card itself — does it stay `rounded-[48px]` on a 360px viewport, or does it collapse to a fluid full-bleed?
3. **What happens to the bottom nav on tablet?** 768px viewport — does the nav stay inside the card or move to a different position?
4. **Marquee speed not specified.** What's the duration? 30s? 60s? Slower = more readable, faster = more energy.
5. **Are the logos clickable?** If yes, where do they link? If no, why pill cards (which signal "clickable")?
6. **`prefers-reduced-motion` strategy?** Pause video? Pause marquee? Skip entrance animations?
7. **Does this design have a footer?** The spec is hero + marquee only. The full page architecture isn't shown.
8. **Why the specific 8 logos?** Procure, Shopify, Blender, Figma, Spotify, Lottielab, Google Cloud, Bing — eclectic. Real partners or design-time placeholders?
9. **The "Contact Us" CTA in the card vs the "Get in touch" CTA in the nav** — are these the same destination? If yes, why two? If no, what's the difference?
10. **`overflow-hidden` on the card + `select-none` on the video layer** — the spec explicitly disables text selection on the video container. Why? Accessibility tradeoff worth noting.
