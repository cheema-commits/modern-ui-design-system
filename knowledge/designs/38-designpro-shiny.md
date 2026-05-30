# Design #38 — DesignPro (Shiny-Text Hero)

**Batch position:** 38 of 55
**Component scope:** Full-screen hero with video background, two-line headline, mixed plain/animated text treatment, single CTA
**Stack:** React + TypeScript + Vite + Tailwind CSS + Framer Motion + Lucide React
**Single-typeface system:** Inter (no display serif, no mono)
**Background medium:** Looping CloudFront MP4 (`d8j0ntlcm91z4.cloudfront.net/...mp4`)
**Brand color:** `#64CEFB` (light sky blue) — used exclusively as the base of the animated gradient
**The point:** A black-canvas hero whose entire visual signal is concentrated in a *single animated word* — "Product Leader." — rendered with a continuous gradient sweep, while the rest of the composition (logo, nav, social proof, CTA) is deliberately quiet so the moving word reads as the loudest object on the page.

---

## First impression

The page loads black. Within a frame, an ambient video starts playing behind a thin nav pill. The eye lands almost immediately on the centered headline — two lines, condensed to a single visual block by `line-height: 0.85` and `tracking-tighter`. The first line says "Become" in plain white, calm. The second line says "Product Leader." in a light blue that is *moving* — a white shine sweeps left-to-right across the glyphs every three seconds, continuously. That sweep is the moment the design *announces* itself.

This is the entire trick of the brief: a near-monochrome composition (black bg + white text + small social proof) anchored by a single high-saturation moving word. The shine is small in absolute pixel terms but enormous in attention terms, because nothing else on the page is moving (the video is ambient enough to read as texture, not motion). Aside from the headline sweep, every other interactive moment is restrained — the nav links are `white/80`, the CTA is a black-on-black pill with subtle hover, the social-proof line "8000+ Talented Designers Launched !" sits in the top corner as a quiet stat.

Compared to the rest of the batch, DesignPro's nearest cousin is Mindloop (#26) — both use a CloudFront video background, black canvas, and a concentric-circle logo primitive. Where Mindloop's brand work was an *italic serif word* breaking the type discipline, DesignPro's brand work is an *animated gradient word* breaking the color discipline. Same structural move, different toolkit. The two designs almost certainly come from the same author or the same template family (CloudFront URL pattern, identical logo primitive, same trick of "let one word do the heavy lifting").

The third impression is the headline scale. `text-9xl` at the xl breakpoint is roughly **128px** — top-end big-type-editorial territory, on a hero that is otherwise quiet. The aggressive `text-5xl → text-9xl` scaling (48px mobile → 128px desktop) means the headline grows by a factor of ~2.67 across breakpoints. That's intentional: on a phone the headline is bold but readable; on a desktop it dominates the viewport and the shine sweep covers more screen real estate per frame.

---

## Layout

The page is a single `h-screen` section. Layout discipline:

**Outer container:**
- `relative h-screen overflow-hidden bg-black` — fixed-viewport, no scroll, true-black canvas
- Video: `absolute inset-0 object-cover` (autoplay, loop, muted, playsInline) — fills the entire viewport behind everything
- Content layer: `relative z-10` — guaranteed to render above video regardless of stacking-context order

**Content max-width:** `max-w-7xl mx-auto` (1280px) — wider than the Vize footer's `max-w-6xl` (1152px), narrower than full-bleed. The 1280px feels SaaS-conventional rather than editorial.

**Vertical composition** (top to bottom of viewport):

```
[Nav row]                     ← Logo + pill nav + (mobile: hamburger)
[Two-column top-block]        ← Left: mission paragraph | Right: social proof
[Centered hero stack]         ← Eyebrow + Headline (2 lines) + CTA
```

Three horizontal bands. The eyebrow ("Seats for Next Program Opening Soon") sits *just above* the headline, the CTA sits *just below*. No huge gaps — the eye reads the whole hero stack as a single chunk.

**Nav row:**
- Left: concentric-circle logo + "DesignPro" wordmark
- Center (lg+): pill container with 7 nav links + arrow icon on "Contact us"
- Right: (presumably empty or a CTA mirror; brief doesn't specify a right-side action besides the hamburger)
- Mobile (sm/md): pill collapses, hamburger icon appears on `<lg`

The pill container itself is a `rounded-full border border-gray-700` block. The `gray-700` border (Tailwind `#374151`) is a *harder* edge than the liquid-glass treatment seen in #26, #28, #34 — DesignPro chooses solid hairline definition over translucent backdrop-blur. On a black background that hairline reads as a thin dark-grey ring containing the white links, exactly the way a "tab control" reads on a dark macOS window.

**Two-column top block:**
- Left column: "We deliver transformative programs that empower emerging product designers with cutting-edge expertise and vision to thrive globally." (white/80, text-sm mobile → text-base desktop)
- Right column (right-aligned on lg+): "8000+ Talented Designers Launched !" (same color, same scale)

This is the social-proof-in-hero pattern. Putting the stat ("8000+ Talented Designers Launched !") right next to the mission paragraph balances the page horizontally — left brick of copy on the left, right brick of stat on the right. Both feed the hero's authority without crowding it. The exclamation mark feels slightly off (modern restrained design rarely uses them), but it does match the "application-as-action" energy of the CTA below.

**Centered hero stack:**
- Eyebrow: `text-xs` mobile → `text-sm` desktop, tight tracking, uppercase, white/80 — "SEATS FOR NEXT PROGRAM OPENING SOON"
- Headline line 1: "Become" — `text-5xl → text-9xl`, font-medium, white, line-height 0.85, tracking-tighter
- Headline line 2: "Product Leader." — same scale, with `<ShinyText>` gradient sweep applied
- CTA below: "Apply for Next Enrollment" with right arrow

The eyebrow → headline → CTA stack is the classic above-the-fold trio from the layout foundations: small label, big promise, single action. DesignPro executes it exactly: caps-tracked eyebrow as the *category* signal ("there's a deadline pressure"), giant headline as the *aspiration* signal ("you will become a Product Leader"), single CTA as the *commitment* signal ("apply now").

**The two-line headline is the central composition choice.** Stacking "Become" and "Product Leader." vertically (rather than running them inline as "Become Product Leader.") creates two design opportunities:
1. Each line gets the full width of the centered column for its own type rhythm.
2. The treatment can differ per line — plain on top, animated on bottom — which is exactly what this design exploits.

A single-line "Become Product Leader." would have the same words but lose the *contrast between still and moving*. The vertical stack lets the still word breathe above and the moving word announce itself below. This is the same architectural reason editorial hero designers (Linear, Family.co) almost always stack their giant headlines across multiple lines rather than running them as a single horizontal sprawl.

**Mobile collapse:** the two-column top block stacks to single-column on mobile. The pill nav collapses to a hamburger. The headline scales down to text-5xl (~48px) but keeps the 0.85 leading and the tracking-tighter. The shine animation continues at full speed on mobile because the gradient is CSS-cheap (just `background-position` animation).

---

## Typography

**Single typeface: Inter.** No display serif, no mono. This is significant — the brief sits inside a batch where many designs use a 2-font system (Inter + Instrument Serif, Inter + Editorial New, etc.), and DesignPro deliberately doesn't. The reasoning is structural: when one word is going to be animated with a color gradient, *adding a face change as well* would over-complicate the visual emphasis. The gradient already breaks the type discipline; the face stays put.

**Type stack:**

| Element | Class | Computed size | Weight | Color | Purpose |
|---|---|---|---|---|---|
| Headline line 1 "Become" | `text-5xl md:text-7xl lg:text-8xl xl:text-9xl font-medium leading-[0.85] tracking-tighter` | 48 → 72 → 96 → 128px | 500 | `#FFFFFF` | Plain promise |
| Headline line 2 "Product Leader." | same as above + ShinyText | 48 → 128px | 500 | `#64CEFB` base + shine | Animated promise |
| Eyebrow "Seats for Next..." | `text-xs md:text-sm tracking-tight uppercase` | 12 → 14px | (default) | white/80 | Urgency label |
| Body top-block | `text-sm md:text-base` | 14 → 16px | 400 | white/80 | Mission + stat |
| Nav links | `text-sm` | 14px | (default 400) | white/80 → white hover | Top-level nav |
| CTA "Apply for Next Enrollment" | (implicit, button-typical text-sm or text-base) | 14–16px | 500-ish | white on black | Action |
| Brand wordmark "DesignPro" | (implicit, text-base-ish) | 16px | (default) | white | Identity |

**Scale progression on the headline: 48 → 72 → 96 → 128.** That's a roughly **1.5x ratio** between breakpoints — a Perfect Fifth modular scale. Aggressive. Most marketing sites use 1.25 (Major Third) for cross-breakpoint scaling; DesignPro pushes harder because the headline is the page's protagonist and the brief wants it to feel *huge* on desktop.

**`leading-[0.85]` on the headline.** From the typography foundation: *"Leading: 0.95–1.1 (large type wants tighter leading)."* DesignPro's 0.85 is **below** the recommended range — tighter than tight. The justification is the two-line construction: with 0.85 leading at 128px, the two lines stack as 109px-spaced — meaning "Become" and "Product Leader." nearly *kiss* vertically, reading as a single condensed visual block rather than two separate sentences. This is editorial display typography in the Vercel/Linear lineage — see Vercel's ship pages for the same trick.

**`tracking-tighter` on the headline.** Tailwind's `tracking-tighter` is `-0.05em`. At 128px that's a **6.4px** negative letter-spacing. From the type foundation: *"Tracking: -0.02em at 32px → -0.04em at 64px → -0.06em at 128px."* DesignPro is right in the recommended pocket at the top end (`-0.05em` ≈ slightly looser than -0.06em). The tight tracking lets the two words "Product Leader." sit as a single visual unit rather than as two spaced-out words — important because the gradient sweep needs an unbroken horizontal canvas to flow across.

**font-medium (500) for the headline.** Not bold, not black — medium. This is the modern restrained-display weight. Most premium sites avoid 700+ on giant headlines because the weight starts to fight the type's natural form. Inter at 500 retains the humanist character; at 700 it would feel commercial and heavy. The brief specifies medium, which is the correct call.

**Eyebrow tracking.** "Tight tracking" for an uppercase eyebrow is *unusual* — the typography foundation says: *"Caps / all-caps tracking: +0.05em to +0.1em (caps need spacing, not less)."* DesignPro's choice of `tracking-tight` on uppercase reads as a deliberate inversion — the eyebrow wants to feel like a *compressed badge* sitting just above the headline, not like an airy section label. This is a defensible call when the eyebrow is small (12–14px) and the headline below it is huge — the visual rhythm is "tight small thing → huge tight thing → button." Consistent tightness throughout.

**Body weight: 400.** Default. No bolding for emphasis in the body — emphasis is reserved for the headline gradient. The 80% white opacity (white/80 = `rgba(255,255,255,0.8)`) is the universal "supporting text on dark bg" value — softer than full white, still high-contrast enough to read at small sizes.

---

## Color

**The palette is monochrome-plus-one-accent**, executed at the strictest possible discipline.

| Token | Hex | Use |
|---|---|---|
| Background | `#000000` (true black) | Page canvas |
| Foreground | `#FFFFFF` | Headlines, nav hover, brand mark |
| Foreground muted | `rgba(255,255,255,0.8)` | Body, nav default, eyebrow |
| Brand accent | `#64CEFB` | ShinyText base color (gradient origin) |
| Shine | `#FFFFFF` | Sweeping highlight in gradient |
| Nav pill border | `#374151` (gray-700) | Pill container hairline |
| CTA background | `#000000` (true black) | Button surface |
| CTA hover | `#111827` (gray-900) | Hover state |

**True-black canvas.** From the color foundation: *"#000 (true black) — OLED-friendly, dramatic, but elevations need shadows or borders to register."* DesignPro chooses true black because (a) it lets the video gradient blend without a visible seam between video and bg, (b) it makes the `#64CEFB` light blue pop maximally, and (c) on OLED screens it gives the headline that "floating in space" feel that #0a0a0a never quite achieves. The trade-off is the gray-700 pill border becomes the *only* surface elevation cue on the page — every other separation is implied by spacing alone.

**The brand color `#64CEFB`.** A bright sky blue at the higher-saturation end of the cool spectrum. In OKLCH terms approximately `oklch(82% 0.11 235)` — high lightness, moderate-low chroma, mid-cyan-blue hue. This is a *softer* blue than the typical Vercel `#0070f3` (deeper) or Stripe `#635bff` (more purple). The choice of a high-lightness pastel-leaning blue is critical because the gradient *sweeps to white* — if the base were a darker blue (say `#0070f3`), the white shine would have to traverse a larger lightness delta and the sweep would look like a sudden flash. With `#64CEFB` as the base, the white shine is only ~18% lightness brighter, so the sweep reads as a *gradient* rather than a *flicker*.

**The shine `#FFFFFF`.** Pure white as the highlight. From the color foundation: *"Avoid muddy middles when blending complementary hues."* Blending light blue → white is along the same hue/lightness axis (just adding luminance), so there's no muddy gray middle to worry about. The transition stays clean.

**The 100° gradient spread.** A gradient angle of 100° (just past horizontal, with slight downward lean) gives a sweep that moves predominantly left-to-right but with a *slight downward diagonal*. This matches natural reading direction (latin scripts) and gives the shine a sense of velocity rather than a static horizontal stripe. 90° would feel mechanical; 100° feels like a *natural highlight rolling across* the glyphs.

**The animation: 3-second loop.** The `backgroundPosition` driven by Framer Motion animates from one extreme of the gradient to the other every 3 seconds, then resets (or reverses, depending on implementation). From the motion foundation: *"Loading states: Shimmer on skeleton — 1.5s loop, subtle gradient sweep."* DesignPro's 3-second loop is **twice as slow as a shimmer skeleton**, which is the right choice — a shimmer is an indicator of "loading", a 3-second sweep is "ambient prestige." If it were 1.5s it would feel like a loading indicator; at 3s it feels like a *quality finish*, a continuous polish.

**Color discipline is total.** There are no other hues anywhere — no semantic green/red/amber, no second brand color, no warm accent. Every visible color on the page is one of: pure black, pure white, 80% white, light-blue-with-white-shine, dark-grey hairline. This is the *strictest* possible mono-plus-one execution, even tighter than Vize's footer (which has 5 grayscale tints between page bg and brand mark). DesignPro has *one* gray (gray-700 pill border) and *one* gray-9 hover (CTA hover), and that's it.

**The CTA inversion.** Black background button on black page background, with a gray-700-implied border-or-shadow separation (brief doesn't specify the border explicitly but the visual logic requires it). This is unusual — most dark-mode pages put the *primary CTA* as the *brightest* element (white on black). DesignPro instead makes the headline the brightest element and the CTA quiet-ish, signalling: "the headline is the promise, the CTA is the agreement to follow through." Reverses the usual hierarchy intentionally.

---

## Motion

The motion design is **continuous and singular**: one looping animation, applied to one word, running forever.

**The ShinyText component:**

```tsx
<motion.span
  style={{
    backgroundImage: `linear-gradient(100deg, ${baseColor}, ${shineColor}, ${baseColor})`,
    backgroundSize: '200% 100%',
    backgroundClip: 'text',
    WebkitBackgroundClip: 'text',
    color: 'transparent',
    WebkitTextFillColor: 'transparent',
  }}
  animate={{ backgroundPosition: ['200% 0%', '-200% 0%'] }}
  transition={{ duration: 3, repeat: Infinity, ease: 'linear' }}
>
  {children}
</motion.span>
```

**Decomposed:**

1. **`backgroundImage: linear-gradient(100deg, blue, white, blue)`** — a three-stop gradient: blue → white → blue. The white in the middle is the shine.
2. **`backgroundSize: 200% 100%`** — the gradient is *twice as wide* as the element. This is critical: it means the gradient extends well beyond the visible text area on both sides, so the white shine can travel across the text and the user only sees the *crossing moment*, not the gradient's edges.
3. **`backgroundClip: text` + `color: transparent`** — the canonical CSS recipe for "fill text with a background image." The text is rendered transparent; the background image (gradient) shows through the glyph shapes.
4. **`animate={{ backgroundPosition: ['200% 0%', '-200% 0%'] }}`** — Framer Motion animates the position from one side to the other. The gradient *slides* across the text, and because the gradient is twice as wide as the text, the white shine band passes through the visible region once per cycle.
5. **`duration: 3, repeat: Infinity, ease: 'linear'`** — three-second cycle, infinite loop, linear easing. Linear is correct here (and one of the few correct uses of `linear` from the motion foundation's principle that "Easing is never linear for UI except progress bars"). A non-linear ease would make the shine accelerate/decelerate mid-traverse, which would feel unnatural — a real highlight rolls across a surface at constant speed.

**Why this works as a motion choice:** the shine is *background motion*, not *content motion*. The text doesn't move. The position of the gradient behind the text moves. From the motion foundation: *"if you removed this motion, would the user lose information?"* — yes, you'd lose the *signal that "Product Leader." is the value word*. The animation isn't decoration; it's a permanent visual differentiator for the brand-promise word.

**Why this works as a brand choice:** the shine is *continuous*, not triggered. Most modern sites animate on scroll, on hover, on viewport-enter — interaction-gated motion. DesignPro's choice to run continuously means *the page is always selling itself*. The shine is on whether the user has interacted or not. It's a low-cost, high-presence brand statement.

**Other motion on the page:**

- **CTA arrow translate on hover.** Standard `group-hover:translate-x-1` pattern with `transition-transform`. From the motion foundation: *"Hover: 120–200ms duration, subtle scale or translate."* The arrow shift is a textbook execution. ~150ms transition.
- **CTA background fade to gray-900 on hover.** Standard `transition-colors`. Default ~150ms.
- **Nav link opacity → 100% on hover.** Same default transition. Color/opacity only, no scale.
- **Video.** Continuously playing, but as ambient texture rather than narrative motion. Muted, looped, played inline.

**Total animations on the page: 4-5.** One continuous shine, one hover translate, one hover color, one nav opacity, one ambient video. The ratio of *one always-on signature motion : many small interaction-driven motions* is the same ratio Linear and Vercel use. The signature motion carries the brand; the small motions carry the affordance feedback.

**Reduced-motion handling:** Not specified in the brief. The continuous shine would be the first thing to disable for users with `prefers-reduced-motion: reduce` — it's a 3-second infinite loop, which is exactly the kind of repetitive motion that vestibular-sensitive users find disorienting. A production version should add `useReducedMotion()` from `motion/react` and either freeze the gradient at a fixed position, or replace the animated text with the static `#64CEFB` base color and no shine. The brief does not address this — major omission.

**`prefers-reduced-motion` fallback for video:** also unspecified. The looping CloudFront MP4 should have a `poster` image or freeze-frame fallback when motion is reduced. Modern best practice is to pause autoplay video entirely under reduce-motion. Brief silent on this.

---

## Interaction patterns

**Nav links.** White/80 default → full white on hover. No underline, no focus ring beyond browser default. The hover state happens via `transition-colors`. Standard Tailwind link behavior. **Production gap:** no `:focus-visible` ring styling — would need addressing for keyboard accessibility (3:1 contrast minimum per the color foundation).

**CTA button.**
- Black `bg-black` with hover `hover:bg-gray-900` — gray-900 = `#111827`, a barely-perceptible lift from true black. The hover is more *acknowledgement* than *highlight*.
- `rounded-full` (pill shape) — soft, friendly, modern. Matches the nav pill geometry.
- `px-6 md:px-8 py-3 md:py-4` — responsive padding, scaling up at md+. The increase from 24/12 to 32/16 makes the button feel more *important* on desktop without changing the text size.
- Right arrow (`lucide-react` Arrow icon) translates right on hover via `group-hover:translate-x-1` on the SVG. Group hover pattern.
- "Apply for Next Enrollment" is the label — *application-as-action* language. Notice it doesn't say "Sign up", "Get started", "Join now" — it says "Apply." That word implies *selectivity*. You don't apply to a thing that accepts everyone; you apply to a thing that might say no. This is voice-as-conversion: framing the CTA as competitive selection without making explicit scarcity claims ("limited spots!"). Subtle and effective.

**Concentric circle logo.** Same primitive as Mindloop #26: an outer circle with a white border (2px) containing a smaller filled white circle. SVG-cheap, no asset loading, infinitely scalable. The two-ring shape reads as a *target* or a *focus point* — appropriate for a brand called "DesignPro" that's selling clarity and skill. The same primitive recurring across two designs in the same batch suggests an in-house design system or template family.

**Pill nav container.** `rounded-full` with `border border-gray-700` and internal padding. Contains 7 nav items + one arrow icon ("Contact us →"). The arrow on "Contact us" is the affordance signal: "this one leads outward." All other links are presumed in-site navigation; "Contact us" is the external-action link. Subtle hierarchy.

**Mobile nav.** Hamburger icon visible below `lg` breakpoint. The pill collapses entirely. Brief doesn't specify the open-state UX (full-screen overlay vs dropdown), which is a brief gap.

**Video.** Looping MP4, autoplay, muted, playsInline. The `muted + autoplay + playsInline` triplet is the modern recipe for cross-browser ambient hero video — Safari iOS, Chrome, and Firefox all respect this combination. The CloudFront delivery means the video is geo-edge-cached for fast first-paint.

**Selection behavior.** Not specified. The headline should probably be `select-none` to prevent the user from accidentally drag-selecting "Product Leader." and breaking the gradient effect (selection highlight may obscure the text). Worth adding.

---

## IA

**Above-the-fold information architecture:**

1. **Brand identity** — logo + wordmark in top-left
2. **Navigation** — 7 destinations in centered pill (Home, About Us, Courses, Instructors, Testimonials, Blog, Contact us)
3. **Mission statement** — left column of top block, the *why* of the company
4. **Social proof** — right column of top block, the *what others did* signal
5. **Urgency frame** — eyebrow "Seats for Next Program Opening Soon"
6. **Aspirational promise** — headline "Become / Product Leader."
7. **Conversion action** — single CTA "Apply for Next Enrollment"

The IA flows from *who we are* (logo + nav) → *what we believe* (mission) → *who we've helped* (stat) → *what we're offering right now* (eyebrow urgency) → *what you'll become* (headline) → *how to start* (CTA).

That's a complete sales funnel compressed into a single viewport. From the layout foundation: *"Above the fold — what to include: logo + nav, headline, subhead, primary CTA, optional small social proof."* DesignPro hits every element, plus an eyebrow that adds time-bounded urgency. The composition is dense in *meaning* while remaining visually sparse.

**Nav items.** Seven destinations — Home, About Us, Courses, Instructors, Testimonials, Blog, Contact us. This is on the higher end of acceptable for a marketing nav (most modern sites use 4–6). The implied IA: there's a company story (About), a product (Courses), a teaching team (Instructors), validation (Testimonials), content (Blog), and an inbox (Contact). Standard education-platform sitemap.

**Notable absences:** no Pricing link, no Login link, no Apply link in the nav (despite Apply being the CTA). The CTA is therefore the *only* way into the application flow. This forces conversion through the hero — visitors who scroll past will eventually return to the hero or hit a duplicate CTA in a later section. Aggressive funnel design.

---

## Copy & voice

The copy is short and works hard.

**Mission paragraph:** *"We deliver transformative programs that empower emerging product designers with cutting-edge expertise and vision to thrive globally."*

This is bootcamp/educational-platform-speak, executed competently:
- *"transformative programs"* — claims outcome scale without specifying it
- *"empower emerging product designers"* — defines the target user precisely
- *"cutting-edge expertise and vision"* — claims relevance and ambition
- *"to thrive globally"* — outcome statement, geographic scope

It's exactly the right *length* (one breath-sentence) and the right *register* (corporate-confident, not personal-warm). Compare to a startup-bro voice: *"We help you crush it as a product designer."* Both communicate similar things; DesignPro's version positions toward established-buyer audiences (corporate L&D budgets, career-changers) rather than indie-developer audiences.

**Social proof line:** *"8000+ Talented Designers Launched !"*

The exclamation mark is the discordant note. Modern restraint generally avoids `!` in hero copy — it reads as breathless. The capitalization of "Talented Designers" reads as title-case marketing rather than sentence-case editorial. "Launched" is a strong verb choice (better than "Trained" or "Graduated" — implies the designers went on to do things). The whole line is *quantitative* (8000+) which gives it specificity weight that "thousands of designers" wouldn't have.

**Eyebrow:** *"Seats for Next Program Opening Soon"*

Time-pressure without false scarcity. "Opening Soon" creates anticipation; "Seats" implies finite capacity (a class, a cohort) rather than infinite SaaS-style availability. Together with "Apply for Next Enrollment," this is a *cohort-based education* voice — Lambda School, Reforge, ADPList — not a self-paced course platform.

**Headline:** *"Become / Product Leader."*

Two words, three syllables, fits in the viewport. "Become" is aspirational verb; "Product Leader" is the role-promise. The period after "Leader" is unusual — most modern hero headlines drop terminal punctuation. Here the period serves as a **finality marker**: the line *ends* with intention. "Become Product Leader" without the period would read as setup for the next line; "Become Product Leader." reads as a complete promise. Small detail, large effect.

**CTA:** *"Apply for Next Enrollment"*

Discussed above. Application-as-action language, selectivity-implied, no false scarcity. The "Next Enrollment" specifies that this is a *batch-based* program, not rolling — implying the user might miss the current cohort and need to wait. This reinforces the urgency of the eyebrow.

**Voice consistency.** Across all copy, the voice is *confident, slightly formal, future-oriented*. No first-person plural ("we") in the body copy (only in the mission). No second-person except implied ("Become" → you become). No casualness. This is the voice of a paid program, not a free product.

---

## Tech signals

**React + TypeScript + Vite + Tailwind CSS + Framer Motion + Lucide React.** Modern stack with no surprises. This is the same stack as #26, #28, #30, #34 — the Tailwind v4 + motion/react era of marketing-page deliverables.

**`motion/react` (Framer Motion).** Used for the ShinyText gradient animation. Strict implementation: `motion.span`, `animate={{ backgroundPosition: [...] }}`, `transition={{ duration, repeat: Infinity, ease: 'linear' }}`. No `whileInView`, no scroll-tied transforms, no spring physics — just a continuous keyframe-driven animation. Could arguably be done with pure CSS (`@keyframes` + `animation: ... infinite linear`), but Framer Motion gives you the values as props for theming.

**`lucide-react` for icons.** ArrowRight (CTA), arrow on "Contact us" link (also ArrowRight or similar), hamburger menu (Menu) on mobile. Standard.

**Tailwind v4 implied (not explicit in brief).** The class names use modern Tailwind (`text-9xl`, `tracking-tighter`, `bg-gray-900`, `rounded-full`). No v4-specific syntax shown in the brief but the stack and class vocabulary match the v4 batch.

**Inline Inter font.** Single typeface, presumably loaded via Google Fonts CDN or `@fontsource/inter`. Brief doesn't specify; production should self-host via `next/font/local` or equivalent, per the typography foundation.

**The CloudFront video URL.** `https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260328_105406_16f4600d-7a92-4292-b96e-b19156c7830a.mp4`. The path structure (`user_<hash>/hf_<timestamp>_<uuid>.mp4`) matches the Mindloop #26 URL pattern exactly — same provider, same generation pipeline. Almost certainly the same template family or the same source platform (possibly an AI-video tool given the `hf_` prefix, which sometimes denotes "HuggingFace" generated content). **The CloudFront video confirms the motionsites batch** — designs #26 and #38 share infrastructure.

**No image assets.** Logo is SVG primitives, CTA arrow is lucide, hamburger is lucide, all icons code-rendered. Only asset is the MP4. Page weight is therefore dominated by the video file — production should size-check the MP4 (compressed H.264 ~2-5MB at 1080p loop, AV1 would be ~half that).

**Performance considerations:**
- Video autoplay can be 30-100MB of bandwidth on a long visit. Should be capped via `Cache-Control` and `Range` requests via CloudFront.
- The gradient animation runs at GPU-composited level (just `backgroundPosition` on a single element) — basically free.
- The headline at 128px font-medium should render in <2ms on any device. Inter renders well at all sizes.
- LCP candidate: the headline. If Inter loads after the headline paints, FOUT will be visible. Preload Inter weight 500 specifically.

---

## What's reusable

1. **The ShinyText component itself.** Drop-in: `<ShinyText baseColor="#64CEFB" shineColor="#ffffff" duration={3} angle={100}>Product Leader.</ShinyText>`. Reusable for: hero brand words, CTA labels, premium feature names, footer signature wordmarks, "new" badges, anything where you want one word to feel *alive* without animating its position. Transferable across product categories — works equally well for SaaS, education, agency, indie.

2. **The two-line headline with mixed treatment.** Plain word on top + animated/colored word on bottom. The contrast between still and moving makes the animated word do all the work. Reusable for any value proposition that fits the "verb + noun-phrase" structure: "Build → Better Software.", "Create → Beautiful Things.", "Become → Anything.". Color-as-emphasis on the value word is a strong substitute for italic-as-emphasis (Mindloop's pattern).

3. **The `leading-[0.85] tracking-tighter text-9xl` editorial display formula.** Specifically: at 128px, use 0.85 leading and -0.05em tracking to create a condensed visual block. Transferable to any hero where the headline needs to feel monolithic rather than airy. Same formula used in Vercel ship pages and Linear marketing.

4. **The black-canvas + ambient video + single-accent-word composition.** Three layers: true-black background, looped MP4 for atmospheric texture, one bright accent for brand signal. Reusable for: education platforms, AI products, creative agencies, premium SaaS. The recipe is **deliberately quiet everywhere except one place** — the inverse of "loud everywhere."

5. **The pill-nav with gray-700 border.** Solid hairline as the alternative to liquid-glass nav containers. Useful when you want hard-edged definition over translucent depth. Pairs better with true-black bg than glass does (glass needs a background to refract; on true black there's nothing to refract).

6. **The 100° gradient angle + 3-second cycle for shine animation.** Specifically these values. Not 90° (mechanical), not 45° (overly diagonal). Not 1.5s (loading-shimmer territory), not 5s (sluggish). The 100°/3s combo is in the sweet spot of "obvious enough to notice, slow enough to feel premium."

7. **The eyebrow + headline + CTA stack with `tracking-tight` uppercase eyebrow.** Compresses the eyebrow into a tight badge rather than spreading it as caps-with-spacing. Defensible inversion when the headline below is huge and tracking-tight itself — visual consistency outweighs the typography rule.

8. **Application-as-action CTA language.** "Apply for Next Enrollment" instead of "Sign Up" / "Get Started." Communicates selectivity without false scarcity. Reusable for cohort-based products, premium services, anything where the buyer should feel they're *opting into something competitive*.

9. **The CloudFront video pattern for ambient hero motion.** Looped MP4 at edge-cached CDN, autoplay/loop/muted/playsInline. Compressed H.264, 1080p, sub-5MB. Reusable for: any hero that wants motion without committing to a complex animated illustration. Especially good when the *content* of the video is abstract texture rather than narrative.

10. **The concentric-circle logo primitive.** White outer ring + white inner dot. SVG-cheap, scales infinitely, reads as "focus" or "target." Reusable across template families when you need a placeholder brand mark that doesn't feel like a placeholder.

---

## What's NOT working

- **No `prefers-reduced-motion` fallback for the shine animation.** A 3-second infinite loop is exactly the kind of motion vestibular users want to disable. Production version must add `useReducedMotion()` check and freeze the gradient at a fixed position (or replace with the static `#64CEFB` base color).

- **No `prefers-reduced-motion` fallback for the autoplay video.** Same issue. Modern best practice is to pause autoplay videos entirely under reduced-motion.

- **The exclamation mark in "8000+ Talented Designers Launched !"** Modern restrained design avoids `!` in marketing copy — reads as breathless. Plus the space before `!` is non-standard (French typography convention, jarring in English). Drop the exclamation or rephrase.

- **`tracking-tight` on uppercase eyebrow violates the caps-spacing rule.** Caps need positive tracking to breathe. The brief's choice of `tracking-tight` on the uppercase eyebrow reads as a *deliberate* inversion (consistent tightness through the stack), but the eyebrow may look cramped at 12px. Worth A/B testing against `tracking-wide` (+0.05em) or `tracking-widest` (+0.1em).

- **The hamburger nav state is unspecified.** What does the mobile menu open into? Full-screen overlay? Slide-down dropdown? The brief leaves this as an implementation choice, but UX-wise it matters.

- **No focus-visible ring styles on any interactive element.** Nav links, CTA, social-proof links (if any) all rely on browser default focus rings. Production needs explicit ring styling per WCAG.

- **The CTA `hover:bg-gray-900` against `bg-black` is a 4-luminance-step difference.** Barely perceptible on cheap displays. Some users will not see the hover state at all. Either lift the hover (`bg-gray-800` = `#1F2937`) or add a secondary cue (subtle scale, border, ring).

- **No `select-none` on the headline.** A user who drag-selects "Product Leader." will see the selection highlight obscure the gradient sweep momentarily — a visual bug. Add `select-none` to the headline lines (sacrifices the ability to copy the text, which is probably fine for a hero promise).

- **The mission paragraph and social proof are equal in visual weight.** Both are `text-sm md:text-base` white/80. The social proof ("8000+ Talented Designers Launched !") arguably deserves more weight — a larger number or a slightly different treatment. As specified, the eye reads both equally and the *number* gets lost in the prose flow.

- **The CTA arrow on "Contact us" duplicates the CTA arrow pattern.** Both the nav "Contact us" and the primary CTA use a right-arrow icon. The signal is muddled — which arrow leads to the *real* action? Differentiate: CTA arrow could be larger or filled-style; Contact arrow could be a smaller external-link icon.

- **No section after the hero is specified.** The brief is hero-only. In context, this is a single-page deliverable, but if it's part of a larger marketing page, the second section needs to be designed *with the shine animation in mind* — a section that ignores the moving headline above will feel disconnected.

- **The video URL is hard-coded to a specific CloudFront asset.** Not a fault of the design, but production deployment needs to ensure the video survives CloudFront cache invalidations and isn't subject to URL expiration. Self-host the MP4 or use a signed-CDN setup.

- **Inter loaded but no preload directive specified.** The headline is the LCP candidate; if Inter weight 500 loads via Google Fonts CSS roundtrip, FOUT will flash the system font for ~100-300ms. Add `<link rel="preload" as="font" type="font/woff2" crossorigin>` for Inter 500.

- **`tracking-tighter` (-0.05em) may be slightly *less* aggressive than warranted at 128px.** From the typography foundation, the recommended tracking at 128px is `-0.06em`. The brief specifies `tracking-tighter`, which is Tailwind's `-0.05em`. A custom value `tracking-[-0.06em]` would be closer to the optimal display tracking.

---

## Steal-list

1. **The `<ShinyText>` component** — Framer Motion driven `backgroundPosition` on a `linear-gradient(100deg, base, shine, base)` with `background-clip: text`. Drop-in for any "premium accent word" need.
2. **Two-line headline with one line plain + one line animated.** "Become / Product Leader." Reusable structural pattern.
3. **`leading-[0.85] tracking-tighter font-medium` at huge sizes** for condensed editorial display.
4. **True-black canvas + ambient looped video + single accent word.** A complete minimal hero formula.
5. **3-second continuous loop, linear easing, 100° gradient angle** — the specific motion values that make shine read as premium rather than as loading-shimmer.
6. **Application-as-action CTA copy** — "Apply for Next Enrollment." Cohort-product voice.
7. **Pill nav with gray-700 hairline border** — hard-edged alternative to liquid-glass.
8. **Concentric-circle SVG logo primitive** — shared with Mindloop #26.
9. **Time-bounded eyebrow + aspirational headline + selective CTA** — the urgency-promise-commitment funnel in three lines.
10. **Same-stack delivery: React + TypeScript + Vite + Tailwind + motion/react + lucide-react** — modern marketing-deliverable baseline.

---

## Open questions

1. **What happens after the hero?** The brief specifies an `h-screen` section only. If this is page-one of a multi-section marketing site, sections two onwards need to design *around* the continuous shine animation — what visual rhythm follows?

2. **Mobile shine performance.** On low-end Android, does the continuous `backgroundPosition` animation drop frames at 60fps? The gradient is GPU-cheap in theory, but `background-clip: text` is occasionally slow on older devices. Worth measuring.

3. **Dark-mode is the only mode.** No light-mode is implied or specified. If the brand expands to need a light-mode variant, the shine animation would need rethinking — `#64CEFB` on white bg has poor contrast, and the white-shine becomes invisible.

4. **Why "Product Leader." and not "Product Designer."?** The brief is for a *product design* platform, but the value-word in the headline is *Leader*, not *Designer*. This is positioning language — the program promises career advancement, not just skill acquisition. Worth understanding the audience intent: are buyers existing designers seeking the next title, or beginners seeking the first title?

5. **The "Seats" framing.** Is this an actual cohort-based program with finite seats, or marketing-language scarcity? If genuine, the brief should add a `seats remaining: X` live counter somewhere. If false scarcity, modern audiences (especially designers) will see through it.

6. **What's in the seven nav links?** "Home, About Us, Courses, Instructors, Testimonials, Blog, Contact us" implies a fairly full site behind this hero. The hero is doing the work of a *gate* — most visitors should be funneled to "Apply" without exploring. Is the rest of the site designed for *committed* users who came back later, or for *exploring* users who weren't ready to apply yet?

7. **The CloudFront URL is user-keyed (`user_38xzZboKViGWJOttwIXH07lWA1P`).** That path suggests a generated/templated platform (Hugging Face? a no-code AI tool?). If the URL changes per deployment, the brief needs a video-asset versioning story.

8. **Why no logo strip / customer-trust signal?** Education platforms usually display "designers now at Google, Meta, Stripe" logos. The DesignPro hero relies entirely on the "8000+ Designers Launched" stat. Worth A/B testing a logo strip below the hero against the current single-stat treatment.

9. **What does the CTA destination look like?** "Apply for Next Enrollment" presumably goes to an application form. Does the form match the hero's restraint (single-question-per-step, generous spacing) or break it (long single-page form)? UX continuity matters.

10. **Why no second CTA?** Most hero compositions include a secondary CTA at lower visual weight ("Learn more," "View curriculum," "See instructors"). DesignPro has only "Apply." This is aggressive conversion design — appropriate for cohort-based products with high-intent traffic but risky for cold traffic. Worth understanding the visitor source.
