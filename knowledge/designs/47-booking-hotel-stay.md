# Design #47 — Hotel Booking Site (Four-Font Purple-Brand Hospitality Hero)

**Batch position:** 47 of 55 (originally numbered #49b — second half of mashed entry)
**Captured:** 2026-05-29
**Category:** Hotel / travel booking landing — full-screen video hero with role-specialized typography stack
**Spec ref:** `knowledge/designs/_staging/47-booking-hotel-stay.md`
**Stack inferred:** React + Tailwind CSS, HTML5 ambient autoplay video, custom SVG logo (Future shape), 4-font Google-Fonts loading
**Background medium:** CloudFront MP4 — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260210_031346_d87182fb-b0af-4273-84d1-c6fd17d6bf0f.mp4` (same provider + user-key + `hf_` prefix as Mindloop #26, Nexora #40, DesignPro #38, Stellar.ai #46)
**Brand colors:** Vivid purple `#7b39fc` (primary) + Dark purple `#2b2344` (secondary) — two-tone full-purple commitment
**One-line essence:** A hospitality hero that commits four typefaces to four discrete roles, paints a 96px Instrument Serif headline ("Book your perfect stay *and* hassle-free") in white across a CloudFront video, and tints its glassmorphism pill in purple-on-purple so the brand color reads even through the blur.

---

## First impression

The page loads with a CloudFront video covering the entire viewport — opaque, no overlay, no scrim. A thin transparent navbar sits across the top with a small custom-SVG Future-logo shape on the left in white, four nav links (`Home`, `Services` with a ChevronDown, `Reviews`, `Contact us`) in Manrope Medium 14px white, and a pair of action buttons on the right — a white `Sign In` with a thin `#d4d4d4` border and a vivid-purple `#7b39fc` `Get Started` pill in Manrope Semibold. The whole navbar reads as *transparent SaaS chrome with one purple committed touchpoint* — the same restraint as Stellar.ai's monochrome nav, but tinted with the brand's signal color in exactly one slot.

Below the nav, the hero stack is centered both horizontally and vertically (`flex-col items-center text-center`, `mt-32` for top breathing room). First a **tagline pill** appears: a glassmorphism capsule at `bg-[rgba(85,80,110,0.4)]` with `backdrop-blur` and a border at `rgba(164,132,215,0.5)`, 38px tall, `rounded-[10px]`, containing a tiny inner `#7b39fc bg` badge labeled "New" in `rounded-[6px]` followed by the copy "Say Hello to Datacore v3.2" in Cabin Medium 14px white. **The tagline copy is a template mismatch** — "Datacore v3.2" is SaaS-product-release vocabulary inside a hotel booking site, a giveaway that this design was adapted from a generic SaaS template and the placeholder copy wasn't fully rewritten. The visual recipe is the work; the words inside are still in template draft.

Then the headline drops at **96px on desktop** (`text-5xl` on mobile escalating up), Instrument Serif weight default, white on the video, line-height `1.1`: "Book your perfect stay *and* hassle-free" where the word **"and"** is italicized with specific spacing. The italic-emphasis-on-conjunction pattern is the *same trick* used by Mindloop #26 ("Get **Inspired** with Us"), Nexora #40 ("The Future of **Smarter** Automation"), dot. #43 ("Short notes. Daily calm.") and the dark-AI-website-builder #52. By design #47 this is **the batch's signature kinetic-type move** — single Instrument Serif italic word among Inter/Manrope sans surroundings, doing the entire kinetic-emphasis job without animation.

Below the headline, the subtext sits in Inter Normal 18px at `text-white/70` (70% opacity white) capped at `max-w-[662px]`: "Discover handpicked hotels, resorts, and stays across your favorite destinations. Enjoy exclusive deals, fast booking, and 24/7 support." Two consecutive CTA buttons follow in a row — `Book a Free Demo` in vivid-purple `#7b39fc` and `Get Started Now` in dark-purple `#2b2344` with off-white `#f6f7f9` text — both at `rounded-[10px]`, both labeled in Cabin Medium 16px.

The vibe is **hospitality-meets-SaaS-template**: a hotel booking promise wearing a SaaS hero's clothing. The video is meant to be footage of hotels/resorts/destinations (the brief doesn't specify), the headline promises hospitality, but the tagline pill betrays SaaS heritage. This is the **first hospitality vertical in the batch** — none of the prior 46 designs sit in travel/hotel/booking — and the unfinished copy is the tell that the visual system traveled across verticals while the words lagged behind.

---

## Layout & composition

### Full-bleed video + centered hero stack

The page is a single hero zone — no scroll-below specified — built in standard z-stacked layers:

| Layer | Class | Purpose |
|---|---|---|
| Video | `absolute inset-0 min-h-screen object-cover` (no overlay) | Full-viewport ambient backdrop |
| Navbar | `z-20 relative` | Top overlay, transparent bg |
| Hero content | `z-10 relative` | Centered text + CTAs above video |

The deliberate choice to ship **no overlay** on the video is bold. Most batch heroes with video backgrounds (Mindloop, Aura, Nexora) apply some scrim — a `bg-background/45` overlay (Mindloop's CTA section), a `mix-blend` treatment (Taskly #46), or a bottom gradient fade. Design #47 trusts the video frame to be naturally calm enough that white text reads cleanly without scrim help. This is the same risk Bold Vision #18 took with black-on-video, but inverted: here it's *white-on-video*, which is more forgiving (white survives more frame variations than black does), but still requires a video whose frames stay dark or mid-tone throughout the loop.

### Navbar geometry

`Full width, transparent background, z-20 relative`, padded `px-6` (mobile) escalating to `px-[120px]` (desktop), `py-[16px]` vertical. The desktop padding of **120px** is *very generous* — Mindloop's `px-8 md:px-28` (~7rem = 112px) was already wide; Design #47 pushes to 120px. This wide-padding posture signals **premium hospitality** — like a hotel lobby where the front desk sits with significant negative space around it, not crammed against the wall.

The navbar content splits into three groups: logo (left), nav links (center-left, desktop only), action buttons (right, desktop only). Mobile collapses links + buttons into a single white hamburger Menu icon that toggles a full-screen black overlay menu. The decision to ship a *full-screen black overlay* mobile menu (rather than the floating-pill or drawer-from-side patterns) is the most committed pattern for the touch experience — it gives the mobile menu its own space, decoupled from the hero's purple identity.

### Hero content stack

Within the centered hero container (`mt-32`, `z-10 relative`), the vertical stack is:

```
[Tagline pill — glass + inner badge]   ← brand identifier
[Headline 96px Instrument Serif]        ← protagonist
[Subtext 18px Inter, 70% opacity]      ← supporting
[2-button CTA row]                      ← conversion
```

No explicit gaps specified between elements, but the layout is the canonical **badge → headline → subtext → CTA** SaaS-hero formula — the same vertical rhythm as Nexora #40, Logoipsum #42, Stellar.ai #46. The hospitality re-skin doesn't break the formula; it just substitutes hotel-booking copy for SaaS copy.

The CTA row is **two buttons side by side**, not a primary + secondary text-link arrangement. Both are full pill-buttons with equal visual weight by shape — the differentiation is *only color*: vivid purple `#7b39fc` (primary "Book a Free Demo") vs dark purple `#2b2344` (secondary "Get Started Now"). This is **two-tone CTA pairing** — same hue, two lightness levels, both with same border-radius and same Cabin label face. The hierarchy is read through color saturation and lightness alone, not button-shape vs link-shape.

Notably, the CTA copy is also template-mismatched: "**Book a Free Demo**" is SaaS demo-booking language ("demo" implies a product walkthrough, not a hotel reservation), but the headline promises "Book your perfect stay." A hotel doesn't have "free demos" — it has free room previews, or sample stays. The CTA wording is another tell that the SaaS template's button copy wasn't rewritten for the hospitality re-skin. Production needs to swap to "Book a Free Stay" or "Explore Hotels" to match the headline's promise.

---

## Typography — four faces, four roles

This is the design's **most distinctive feature**: a strict four-font role-assignment system, the most font roles in any single design across the batch.

| Face | Role | Where it appears | Weight | Size |
|---|---|---|---|---|
| **Manrope** | UI / Nav | Nav links, both nav action buttons | Medium 14px (links), Semibold 14px (CTAs) | 14px |
| **Cabin** | Buttons / Tags | Tagline pill copy, both hero CTAs | Medium | 14px (pill), 16px (CTAs) |
| **Instrument Serif** | Headlines | Hero headline only | Default (regular) | 5xl mobile → 96px desktop |
| **Inter** | Body text | Subtext paragraph | Normal | 18px |

This is the **role-assignment system at its most committed**. Each typeface is constrained to a single function: Manrope handles only nav-and-chrome, Cabin handles only buttons-and-pills, Instrument Serif handles only the hero headline, Inter handles only body copy. None of them bleed across roles.

From the typography foundation: *"Most sites use 2 weights total. Body regular + body medium (for emphasis) + display semibold = three uses, two weights."* And: *"Three or more typefaces on one site (display + body + mono is already the limit)."* Design #47 *exceeds* the foundation's recommended ceiling by one face — using four typefaces instead of the canonical three. The foundation calls this an anti-pattern, but the *strict role-confinement* makes it work: as long as each face stays in its own swimlane, the eye reads "different functions" rather than "scattered design choices."

### Why this works (and why it usually doesn't)

**It works because of the role discipline.** A reader scanning the navbar sees Manrope only. A reader hovering over a button sees Cabin only. A reader processing the headline sees Instrument Serif only. A reader reading body copy sees Inter only. Because the typefaces never *meet* on the same line — no Cabin word next to a Manrope word, no Instrument Serif next to Inter — the eye can't compare them, and the multiplicity reads as *system* rather than *chaos*.

**It usually doesn't work** when sites just throw extra fonts at extra needs (a third face for "the testimonial pull-quote", a fourth for "the FAQ accordion") without strict role boundaries. The line between *role-assignment system* and *font sprawl* is whether each face has a single, defended function or whether it appears in scattered ad-hoc moments. Design #47 has the former.

### Compare to other four-face designs in the batch

- **dot. #43** also runs four faces — Instrument Serif (display) + Inter (UI) + Nokia Cellphone FC Small (LCD pixel) + monospace (fallback). But Nokia FC is a *single-purpose* product-mechanic font (it appears only inside the typed phone messages), not a general-purpose face. dot.'s real working count is closer to two general-purpose faces plus one product-mechanic font.
- **Design #47** is the only batch design where *all four faces* are general-purpose web faces, each carrying a meaningful general role across multiple elements of the page.

This is the **most font roles assigned in a single design across the 47 analyzed so far**.

### Specific face character

**Manrope** is a free open-source geometric sans by Mikhail Sharanda — released 2018, variable-font support in v2+. It sits between Inter (humanist) and Geist (geometric) — slightly more geometric than humanist, with slightly tighter spacing than Inter. At 14px Medium, Manrope reads as *clean SaaS chrome* — slightly warmer than Geist, slightly more geometric than Inter. It's a *competent choice* for nav text, not a *distinctive choice*. Choosing Manrope (vs the default of Inter) implies a small craft decision: "we want the nav to feel slightly more geometric than the body."

**Cabin** is a free Google Font by Pablo Impallari — a geometric-humanist hybrid with rounded terminals and friendly proportions. **This is the first Cabin appearance in the batch.** It's typically used for friendly consumer-app branding (e.g., children's products, casual lifestyle brands). At Medium 14–16px, Cabin reads as *approachable and warm* — softer than Manrope's geometric edges, friendlier than Inter's neutrality. The choice of Cabin for buttons and tags signals "the button-pressing feels warm" — appropriate for hospitality, less appropriate for, say, a fintech CTA.

**Instrument Serif** is Google's free editorial display revival by Rodrigo Fuenzalida — narrow proportions, calligraphic italics, descenders that drop dramatically. By design #47, this is its **sixth appearance in the batch** (Mindloop #26, Microvisuals #14, Nexora #40, dot. #43, Dark AI builder #52, and now Design #47). It is the **dominant display-italic face in the motionsites batch** — the go-to whenever a sans-dominated page wants to inject editorial gravitas. At 96px on a video background, Instrument Serif's slim weight and narrow proportions read as *elegant editorial restraint* — not shouty, not bold, just *legible at scale* with a hint of magazine-cover-y refinement.

**Inter** is Rasmus Andersson's humanist sans — the workhorse of 2020s web typography. Used at Normal 18px for the subtext, Inter does what Inter always does: *neutral, legible body type* that doesn't compete with the headline's editorial flourish. It's the *least distinctive* of the four faces, which is exactly why it carries the body role — body type should disappear so the reader processes the words, not the letterforms.

### Headline tracking and leading

The brief specifies **line-height 1.1** on the headline at 96px desktop. From the typography foundation: *"Display: leading 0.95–1.1 (large type wants tighter leading)."* 1.1 sits at the **loose end** of the recommended range. For a single-line-on-desktop headline ("Book your perfect stay and hassle-free"), 1.1 gives 105.6px between line baselines — generous enough that if the line wraps on smaller breakpoints, the lines breathe distinctly. On a video background where contrast might be inconsistent, slightly looser leading helps each line settle separately rather than clumping into a dense block.

The brief specifies the word "and" is italicized "with specific spacing." This implies *additional letter-spacing* around or within the italic word — likely something like `letter-spacing: 0.02em` or a small `margin: 0 0.1em` flanking the italic span — to give the italic word visual *air* against the surrounding non-italic words. The foundation calls this **optical adjustment** — when an italic word lives in a non-italic line, it usually needs slightly more horizontal breathing room than uniform tracking provides, because the italic glyphs have different sidebearings than the upright glyphs.

---

## Color — the full-purple-brand commitment

The palette is built around **two purples** and disciplined use of supporting neutrals.

### Brand purples

| Token | Value | Use |
|---|---|---|
| `purple.primary` | `#7b39fc` | Primary CTA bg, `Get Started` nav button bg, "New" tagline inner badge bg |
| `purple.dark` | `#2b2344` | Secondary CTA bg |
| `purple.glass.fill` | `rgba(85,80,110,0.4)` | Tagline pill background (purple-tinted glass) |
| `purple.glass.border` | `rgba(164,132,215,0.5)` | Tagline pill border (purple-tinted hairline) |

The choice of `#7b39fc` is **OKLCH ≈ `oklch(50% 0.27 290)`** — high chroma, moderate lightness. It's *brighter and more vivid* than Bold Vision #18's `#5E0ED7` (deeper, darker) or Linear's `#5e6ad2` (more muted). The `#7b39fc` sits in the same hue family as both but with significantly more saturation and lift — it's the *electric* end of the purple spectrum, signaling youth and energy.

The choice of `#2b2344` is **OKLCH ≈ `oklch(22% 0.06 280)`** — very low lightness, low chroma. It's a *deep aubergine* almost-but-not-quite-black, with just enough purple hue identity that the eye reads it as "dark purple, same family as the primary" rather than "near-black." This is the **secondary CTA's clever trick**: it reads as dimmer-than-primary without breaking the brand-color discipline — the eye understands the secondary action is the same brand, just quieter.

### The brand-tinted glass

The tagline pill's glass treatment is the design's **most distinctive color move**: instead of the standard `rgba(255,255,255,0.x)` white-tinted glass, the brief specifies `rgba(85,80,110,0.4)` — which is a **dark-purple-tinted glass**. Breaking down:
- `rgb(85, 80, 110)` — OKLCH ≈ `oklch(36% 0.04 280)` — low chroma, low lightness, slight purple bias
- `0.4` alpha — 40% opaque, allowing significant backdrop bleed-through

Layered over a video background, this produces a glass surface that is *purple-tinted everywhere it's visible*, not white-tinted-and-purple-because-of-blur-bleed. The video's frame colors get *combined* with the purple tint, producing a consistent dark-purple-glass appearance regardless of what frame is currently behind the pill.

The border at `rgba(164,132,215,0.5)` is even more pointed: a *lighter purple* (OKLCH ≈ `oklch(64% 0.13 290)`) at 50% opacity, hairlined around the pill edge. This is **lighter-purple-on-darker-purple-glass** — a chromatic mini-ramp where the pill's own border is a brighter sibling of its fill. The effect: the pill *has internal color identity* even before you read its text content.

Compare to Taskly #46's glass navbar at `rgba(255,255,255,0.3)` with `rgba(0,0,0,0.1)` border — pure white tinted glass with black border, neutral material. Design #47 inverts the formula: *colored* glass with *colored* border, all in the brand hue family. This is **color-cohesive glassmorphism** — the glass itself is branded, not just the elements inside it. Reusable for any brand that wants its surface materials to carry brand identity rather than acting as neutral chrome.

### Supporting neutrals

| Token | Value | Use |
|---|---|---|
| `text.white` | `#fff` / `white` | Headline, nav links, tagline copy, subtext (at 70% opacity) |
| `text.off-white` | `#f6f7f9` | Secondary CTA label |
| `text.dark` | `#171717` | Sign In button text |
| `text.subtle` | `#fafafa` | Get Started nav CTA text |
| `border.subtle` | `#d4d4d4` | Sign In button border |

The `#f6f7f9` off-white for the secondary CTA label is a small craft detail. Pure white on dark purple `#2b2344` reads slightly harsh; `#f6f7f9` (very faint cool gray) softens the contrast just enough that the label looks "designed" rather than "default." The same restraint shows up in the Get Started nav CTA's `#fafafa` (slightly warmer near-white) — *deliberately not pure white*. From the color foundation: *"Using #000 and #fff for text — too harsh."* Design #47 holds the line.

### Why "full-purple-brand commitment" matters

Most batch designs commit one accent color while leaving everything else neutral (Logoipsum's green, Nexora's indigo, Stellar.ai's mono). Design #47 chooses to commit **everywhere there's a clickable or brand-marked element** to purple:
- Primary CTA → vivid purple
- Secondary CTA → dark purple
- Nav CTA → vivid purple
- Inner "New" badge → vivid purple
- Tagline pill glass → purple-tinted
- Tagline pill border → purple-tinted

The only non-purple branded elements are the logo (white SVG) and the Sign In button (white with `#d4d4d4` border). Six out of eight brand touchpoints are purple. This is **brand-color saturation at the strictest** — the antithesis of Linear's "one accent used sparingly." Design #47's purple is *everywhere* it could be, restrained only by leaving body text white.

The strategic implication: this brand wants you to *remember the purple*. Not associate-with-purple, but *remember*. Six purple events across the visible viewport means the eye registers purple as the dominant chromatic note, with the white headline reading as "purple brand's product story" rather than "white text on a video."

---

## Components

### Tagline pill — brand-tinted glass with inner badge

The recipe:

```css
.tagline {
  background: rgba(85, 80, 110, 0.4);
  backdrop-filter: blur(/* unspecified, likely 12-20px */);
  border: 1px solid rgba(164, 132, 215, 0.5);
  border-radius: 10px;
  height: 38px;
  /* horizontal padding implied; not specified */
}

.tagline__badge {
  background: #7b39fc;
  border-radius: 6px;
  /* small inner padding */
  /* contains: text "New" */
}
```

Two notable choices:
1. **`rounded-[10px]` outer**, **`rounded-[6px]` inner** — the inner badge has 4px tighter radius than the outer pill. This is the **concentric-radius-discipline** trick: when you nest a rounded shape inside another rounded shape, the inner radius should be smaller than the outer minus the inner's padding. At 4px padding inside the pill, 10px outer - 4px padding = 6px inner. The math is correct.
2. **38px pill height** — slightly compact, fits the badge + tagline text comfortably without feeling oversized. Compare to typical SaaS announcement pills at 40-44px; 38px reads as *deliberately compact*.

### Headline italic word with specific spacing

The brief: "The word 'and' should be italicized with specific spacing."

Implementation likely:

```jsx
<h1 className="text-5xl md:text-[96px] leading-[1.1] font-serif text-white">
  Book your perfect stay
  <span className="italic px-[0.1em]">and</span>
  hassle-free
</h1>
```

The `px-[0.1em]` (or `mx-[0.1em]`) adds horizontal breathing room around the italic span. The italic glyphs have different sidebearings — their natural left-edge sits slightly inside the bounding box vs upright glyphs, which can make the italic word *appear* to crowd into the surrounding words. The deliberate spacing compensates optically.

### Primary CTA — Book a Free Demo

```css
.cta-primary {
  background: #7b39fc;
  border-radius: 10px;
  color: white;
  font-family: 'Cabin', sans-serif;
  font-weight: 500;
  font-size: 16px;
  /* padding implied; not specified */
}
.cta-primary:hover {
  background: /* slightly lighter purple */;
}
```

### Secondary CTA — Get Started Now

```css
.cta-secondary {
  background: #2b2344;
  border-radius: 10px;
  color: #f6f7f9;
  font-family: 'Cabin', sans-serif;
  font-weight: 500;
  font-size: 16px;
}
.cta-secondary:hover {
  background: /* slightly lighter dark-purple */;
}
```

Both CTAs share `rounded-[10px]` corners. The same 10px radius shows up on the tagline pill — design #47's **corner-radius fingerprint** is consistently 10px on hero-level surfaces, 6px on nested inner elements, and 8px on nav-level buttons (the Sign In and Get Started nav buttons use `rounded-[8px]`). Three distinct radii (6, 8, 10) used at three nesting levels. From the modern-web foundation: *"Edges and corners are a fingerprint. Are corners 4px, 8px, 12px, or pill? Consistency here separates 'designed' from 'themed.'"* Design #47 holds the discipline.

### Future logo SVG

The brief provides a specific SVG path filled white. Path begins `M1.04356 6.35771L13.6437 0.666504...` — this is a geometric mark from the "Future" brand library (the open-source SVG icon collection used by several modern brands). The logo is *abstract geometric*, not a wordmark — meaning the brand identity is carried by the *shape*, not the *name*. Production should verify the logo's licensing.

---

## Motion

The brief specifies minimal motion:

1. **Video looping autoplay** — `autoplay loop muted playsInline`, `min-h-screen object-cover`. Standard ambient-video setup.
2. **Nav link hover** — `opacity-80` (8 of 10 opacity on hover). The foundation suggests 120-200ms duration; the brief doesn't specify transition timing, so it'll use Tailwind's default `transition-all` (150ms) if applied.
3. **CTA hover** — "Slightly lighten backgrounds on hover" for both CTAs. Implementation likely `hover:bg-purple-500` or hand-tuned hex variants.

### Missing motion

- **No entrance animations** — no stagger, no fade-up on the hero stack. The page relies on static composition + ambient video for life.
- **No `prefers-reduced-motion` guard** for the video — accessibility gap. Same gap as Mindloop, Nexora, Stellar.ai, and the rest of the CloudFront-video cohort.
- **No tagline-pill animation** — many SaaS heroes animate the announcement pill (Logoipsum #42 had a slight shine; Stellar.ai #46 had a stagger). Design #47's pill is static.
- **No CTA focus-visible states** — keyboard users get default browser focus rings.
- **No mobile menu transition** — the brief says the hamburger "toggles a full-screen black overlay menu" but doesn't specify the open/close transition (slide-in, fade-in, scale-from-center). Production gap.

The decision to ship minimal motion is **coherent with the hospitality vibe** — hotels don't want their websites jumping around. Quiet entrance, calm video, restrained hovers. The motion budget gets spent on the video's own ambient motion (whatever it shows — likely panning hotel imagery or aspirational travel footage); nothing else competes.

---

## Tech signals

- **React + Tailwind CSS** stack — same as ~80% of the batch.
- **Four Google Fonts via standard loading** — Manrope, Cabin, Instrument Serif, Inter. From the typography foundation: *"Avoid Google Fonts CSS roundtrip — copy the woff2 and serve from same origin."* Production should migrate to `next/font/google` for auto-self-hosting four faces in a single optimized bundle.
- **HTML5 video** with `autoplay loop muted playsInline` — canonical ambient-video attributes.
- **CloudFront CDN** — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260210_031346_d87182fb-b0af-4273-84d1-c6fd17d6bf0f.mp4`. **Same provider, same user-key, same `hf_` prefix as Mindloop #26, Nexora #40, DesignPro #38, Stellar.ai #46.** Confirms membership in the motionsites batch — one author's portfolio or one team's template family. The Feb 2026 generation timestamp (`20260210`) places this *earlier* than several other batch designs (March/April 2026), suggesting Design #47's video was generated before Mindloop's and Stellar.ai's. The hospitality theme may be the *earlier template* in the motionsites set, with SaaS variations layered on top later.
- **Custom SVG logo** — Future logo path provided inline. Reusable across many designs in the Future logo library.
- **No backdrop-filter polyfill specified** for the glass pill — modern browsers handle it; older mobile Safari may not. Production should verify or accept the graceful degradation (a solid `rgba(85,80,110,0.4)` background without blur is still acceptable).

---

## What's reusable

1. **The four-font role-assignment system: Manrope (nav) + Cabin (buttons) + Instrument Serif (headlines) + Inter (body).** Each face confined to a single role across multiple elements. Works when role discipline is held religiously. Reusable as a template for any product wanting typographic variety without chaos — pick one face per role, never let them bleed across roles.

2. **Brand-tinted glass — `rgba(85,80,110,0.4)` purple-tinted fill + `rgba(164,132,215,0.5)` lighter-purple border.** Instead of neutral white glass, the glass itself is colored in the brand hue. Reusable for any brand that wants its surface materials to carry color identity. Pick a darker tone for fill, a lighter tone for border, both in the brand hue family.

3. **Two-tone CTA pair — vivid `#7b39fc` primary + dark `#2b2344` secondary, both rounded-[10px], both same shape.** Hierarchy by lightness, not by shape (no link-vs-button distinction). Reusable for any brand wanting *equal visual presence* in both CTAs while still signaling priority through color saturation.

4. **96px Instrument Serif headline on full-bleed video, no overlay.** Editorial display scale + serif italic on ambient video. Trust the video frame to support white text without scrim. Reusable for any premium product (hospitality, fashion, automotive) where the video frame can stay calm enough that scrim isn't needed.

5. **Italic-conjunction emphasis pattern** — italicize the word "and" mid-headline. Same pattern as Mindloop, Nexora, dot., Dark AI builder. The italic conjunction creates a *visual pause* in the middle of the headline — the reader's eye registers the italic-word as a *gear-shift* between two clauses, even without animation. Reusable for any multi-clause headline where you want kinetic-type emphasis without actual motion.

6. **Concentric-radius discipline: 10px outer pill, 6px inner badge.** Outer minus inner-padding = inner radius. Math is correct. Reusable for any nested rounded UI where the inner shape's radius needs to feel "inside" the outer's.

7. **Three-radius corner system: 6px (inner badges), 8px (nav buttons), 10px (hero CTAs + tagline pill).** Three distinct radii at three nesting levels. Each level has its own radius, consistently applied. Reusable as a template for component-radii systems.

8. **Hospitality + SaaS-template hybrid** — a hospitality booking site built from a SaaS template chassis. The recipe transfers any SaaS template (nav + tagline pill + headline + subtext + dual-CTA) to a new vertical by changing copy and color, keeping the structural composition intact. Reusable for any vertical-skin of a SaaS template (real estate, automotive, healthcare, etc.).

9. **Full-bleed video hero with no scrim** — trust the video to support text without overlay. Risky but powerful when the video's frame mood holds steady throughout the loop. Reusable for premium product launches where atmosphere is paramount.

10. **`text-white/70` (70% opacity white) subtext on video.** Slightly muted body copy that sits in subordinate visual register below the white headline. Reusable for any video-bg hero where the subtext should defer to the headline.

11. **120px desktop horizontal nav padding** — extra-generous side breathing room. Signals premium-product confidence. Reusable for hospitality, luxury goods, and any vertical where the brand wants to feel *spacious* rather than *efficient*.

12. **`#2b2344` deep-aubergine-near-black as secondary CTA bg.** Reads as "darker version of the primary purple" rather than "neutral dark." Carries brand identity even in subordinate role. Reusable for any product wanting to extend the primary brand color into a dim variant without falling to neutral gray-9.

13. **Manrope as nav-only typeface choice.** Slightly more geometric than Inter, slightly more humanist than Geist. Specifically chosen for the chrome-of-the-page role. Reusable when the nav should feel *slightly more designed* than the body type.

14. **Cabin as button-only typeface choice.** Soft, warm, geometric-humanist. Reusable for consumer brands where button-pressing should feel *approachable* rather than *technical*.

15. **CloudFront ambient video** — same provider as Mindloop, Nexora, DesignPro, Stellar.ai. Motionsites batch infrastructure. Reusable for any motionsites-tier project.

---

## What's NOT working

1. **Template-copy mismatch in the tagline pill.** "Say Hello to Datacore v3.2" is SaaS product-version vocabulary inside a hotel booking site. A hotel doesn't ship product versions. Production must rewrite to hospitality-appropriate copy ("Now Welcoming Summer Guests", "Featured Resort: Tulum", etc.) or remove the tagline pill entirely if there's no announcement to make.

2. **CTA copy mismatch — "Book a Free Demo."** A hotel doesn't have demos. The CTA should be "Book a Free Stay," "Explore Hotels," "Find Your Resort," or similar hospitality-appropriate language. The fact that the primary CTA reads as SaaS-template-default ("Book a Free Demo") rather than vertical-appropriate ("Book Your Stay") is a copy-strategy gap.

3. **No `prefers-reduced-motion` for the autoplay video.** Same accessibility gap as Mindloop, Nexora, Stellar.ai. Production needs a media query that pauses the video or falls back to a poster frame when the user prefers reduced motion.

4. **No overlay on the video.** Risky — videos with bright frames can crush white text legibility. Production should verify the entire 60-90 second loop maintains a dark/mid-tone frame palette, or add a subtle `bg-black/15` overlay as insurance.

5. **No focus-visible states specified.** All four interactive surfaces (nav links, both nav buttons, both hero CTAs) need explicit `:focus-visible` outlines. Default browser focus rings will look broken against the carefully-tuned purple palette.

6. **No mobile-specific layout for the hero stack.** Headline at `text-5xl` (48px) on mobile is appropriate, but the *line breaks* aren't specified — does the headline wrap into 3 lines? 4 lines? Where does the italic "and" break? Production needs explicit mobile typography testing.

7. **No mobile-specific behavior for the tagline pill.** At 38px tall with "Say Hello to Datacore v3.2" inside, the pill may overflow a 320px mobile viewport. Production should test or specify abbreviated mobile copy.

8. **No specified backdrop-filter blur value for the tagline pill.** The pill needs a blur radius (12-20px is standard for tagline pills); the brief omits this. Production must pick a value.

9. **No specified horizontal padding on the tagline pill.** The pill is 38px tall but its width is content-driven; the inner padding (left/right of content) isn't specified.

10. **No gap specification between the tagline pill, headline, subtext, and CTA row.** Production must pick gap values. Likely 24-32px between major elements, but the brief leaves it open.

11. **Google Fonts CSS roundtrip.** Four faces loaded via Google Fonts is a notable network cost. Production should migrate to `next/font/google` for auto-self-hosting + critical-css inlining.

12. **The dark mode story is absent.** None of the values translate cleanly to dark mode (the page is already dark-themed via the video). But if the design ever needs to inverse to a light theme for a related page (pricing, account dashboard), the purple values need re-tuning for light backgrounds.

13. **The "Sign In" button has black text (#171717) on white background, while the rest of the page is white-text-on-video.** The button breaks the page's color-mode commitment — it's a tiny light-mode element in an otherwise dark-themed hero. Acceptable for nav chrome, but a subtle inconsistency.

14. **The mobile hamburger menu — "full-screen black overlay" — has no specified content.** What appears inside the overlay? The four nav links + Sign In + Get Started, presumably, but the brief doesn't specify font sizes, vertical positioning, or close-button design.

15. **No content below the fold specified.** The brief stops at the hero. Real production needs at minimum: a hotel grid section, a search-and-filter UI, a featured destinations block, a footer with legal/contact. The hero alone isn't a hotel booking site.

16. **The Future logo's licensing is unspecified.** The geometric Future-logo SVG may or may not be free to use commercially. Production needs to verify or replace with a custom mark.

17. **No commitment to the hospitality vertical beyond copy.** The visual system (purple brand, dual CTAs, glass pill, large editorial headline) reads as *generic premium SaaS* with hotel copy laid over it. A truly hospitality-native design might use: warmer color palette (terracotta/sage greens), specific destination imagery, room-availability widgets, date-pickers in the hero. Design #47's hospitality identity is *thin* — it's a SaaS template with the word "stay" in the headline.

---

## Steal-list

| Pattern | Where to use | Trigger |
|---|---|---|
| **Four-font role-assignment system** (Manrope / Cabin / Instrument Serif / Inter) | Brand systems wanting typographic variety with strict role discipline | When 2-3 faces feel constraining but font sprawl scares you |
| **Brand-tinted glass** (`rgba(85,80,110,0.4)` fill + `rgba(164,132,215,0.5)` border) | Floating UI surfaces that should carry brand color | When neutral white glass feels too generic |
| **Two-tone CTA pair** (vivid + dark of same hue, same shape, same radius) | Equal-visual-weight conversion pairs | When primary/secondary text-link feels too small for secondary |
| **96px Instrument Serif headline on full-bleed video, no scrim** | Hospitality, luxury, automotive — verticals with cinematic backdrop | When video frames are calm enough to support white text directly |
| **Italic-conjunction emphasis** (italicize "and" mid-headline) | Multi-clause headlines wanting kinetic-style typographic emphasis without animation | When the headline reads as two thoughts joined by a connective |
| **Concentric-radius discipline** (10px outer pill / 6px inner badge) | Nested rounded UI components | When inner shapes should feel "contained" by outer |
| **Three-radius system** (6 / 8 / 10) | Component systems with multiple nesting levels | When you want corner-radius variety with mathematical logic |
| **Full-purple-brand commitment** (all branded elements in same hue family) | Brand systems wanting maximum color memorability | When restraint feels too quiet for the brand's positioning |
| **Cabin for button typography** | Consumer/lifestyle products wanting warm button feel | When Inter/Geist feel too technical for buttons |
| **Manrope for nav typography** | SaaS chrome wanting slightly more geometric than Inter | When the nav should feel "designed" without dominating |
| **CloudFront `d8j0ntlcm91z4` ambient video** | Motionsites-tier projects | When you need batch-consistent backdrop infrastructure |
| **120px desktop nav padding** | Premium-feel verticals | When efficiency feels less important than spaciousness |
| **`#2b2344` dark-purple as secondary CTA bg** | Brand-extension into dim variants | When secondary CTAs shouldn't fall to neutral gray |
| **Template-as-chassis approach** (SaaS skeleton + vertical-specific re-skin) | Cross-vertical template families | When porting a design system to a new market without rebuilding |

---

## Open questions

1. **What's in the video?** Likely panning hotel/resort/destination footage, but the brief doesn't specify. Is it abstract ambient (like the other motionsites batch videos) or vertical-specific (hotel exteriors, beaches, room interiors)? The hospitality identity rises or falls on whether the video shows hotels or generic atmosphere.

2. **Will the tagline pill copy be rewritten?** "Say Hello to Datacore v3.2" cannot ship to a hotel booking site. Production needs a replacement: announcement, featured property, seasonal promotion, or remove the pill entirely.

3. **Will the CTA copy be rewritten?** "Book a Free Demo" needs replacement with hospitality-appropriate language.

4. **What's the rest of the site?** Hero alone isn't a booking site. Production needs hotel listings, search/filter UI, date pickers, room types, pricing, booking flow, account/login, legal/contact. Is this design just the marketing landing page (with the actual booking flow on a separate route), or is the full site supposed to be built around this hero's chrome?

5. **How does the mobile menu overlay work?** Full-screen black overlay specified, but content + transitions are unspecified.

6. **What's the hospitality vertical-specific UI?** A hotel booking hero typically includes: a search bar with destination + dates + guests, featured properties, a price filter. Design #47 omits all of these. Is this an "above-the-fold marketing" page, separate from the actual booking interface?

7. **Why "Datacore v3.2" specifically?** Is the template author's "main product" called Datacore? Are there sibling designs in the batch that legitimately announce Datacore versions? Worth grepping the inventory.

8. **Why purple for a hotel?** Most hospitality brands use warmer colors (terracotta, sand, sage, deep blue). Purple is unusual for hotels — typically signals tech/SaaS/fintech. The choice suggests this brand is positioning as *tech-forward hospitality* (Airbnb-tier, not Marriott-tier) — a digital-first booking platform rather than a heritage hotel chain.

9. **Where does the Sign In button send users?** Implied separate auth route — but is there an account system spec elsewhere?

10. **What's the loading strategy for the four fonts?** Production needs `next/font/google` or manual self-hosting with `font-display: swap` and preload tags for at least Instrument Serif (the headline face, most visually critical).

11. **Does the design support i18n?** The headline "Book your perfect stay and hassle-free" — what happens in German (longer compound nouns), Arabic (RTL), Japanese (CJK characters won't render in Instrument Serif)? The four-font stack may need locale-specific overrides.

12. **What's the dark/light mode story for related pages?** The hero is video-dark. Related pages (account settings, booking confirmation, pricing detail) may need light-theme variants — does the purple translate?

13. **Are there hover states beyond opacity-80 for nav links?** The brief specifies opacity, but no underline, no color shift. For a premium brand, hover states usually carry more character.

14. **What's the keyboard-navigation order through the hero?** Logo → nav links → Sign In → Get Started → Book a Free Demo → Get Started Now. Tab order is implicit but should be verified.

15. **The CloudFront video's Feb 2026 timestamp predates several other batch videos.** Was the hospitality template the *original* motionsites design, with SaaS variants built later? Worth investigating in the final synthesis.

---
*Analyzer: design-analyzer (max-depth)*
