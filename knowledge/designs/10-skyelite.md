# SkyElite — Design Extraction

**Source:** User paste, batch 1, item 10 of 56
**Captured:** 2026-05-29
**Category:** Premium service / Private aviation hero
**One-line essence:** Light-theme private jet hero where two display words overlap vertically, light-gray "Premium." sitting behind dark "Accessible." to make depth out of color, not size.

## First impression

The page opens to a video that's been re-cast as a light-mode backdrop — no overlay, no liquid-glass, no dim. White-ish gray (`bg-gray-50`) frames the viewport at the page level; inside, the looping flight footage carries the middle. The headline is the moment: two words on two lines, but Line 2 ("Accessible.") has been hauled up by 12 pixels so its cap-height kisses the descender zone of Line 1 ("Premium."). Light gray sits behind dark navy; the brain reads "Premium" as recessed, "Accessible" as forward, and the brand promise resolves as a single layered word-pair. The hero block is dragged up by an aggressive `-mt-80` — content lives *above* the optical center, not in it, which leaves the lower half of the viewport breathing with motion alone. Two CTAs sit centered below: a quiet gray pill and a dark-navy pill. The whole thing reads "luxury without theater" — no glass, no gradients, no decoration.

## Layout & composition

- Outer shell `min-h-screen, bg-gray-50` — so even before the hero loads, the page resolves to a near-white field. This is a deliberate **light-canvas-with-video** pattern, distinct from the dark-background-with-liquid-glass dominant in this batch (designs 04, 05, 06, 09 etc.).
- Hero is `relative, h-screen, overflow-hidden` — full viewport, single section. As with most early items in this batch, **no scroll story below**: this is an anti-hero brand statement.
- Content wrapper: `relative, h-full, flex flex-col` — vertical stack with the navbar on top, content area filling the rest.
- Main content: `flex-1, flex items-center justify-center` would normally center on both axes, but the content uses `-mt-80` (`margin-top: -20rem` = `-320px`) to drag the block well above center. Combined with a flex-centered parent, this lands the hero copy in roughly the upper third of the viewport, leaving a large empty lower band over which the video continues to play.
- Nav frame: `max-w-7xl, centered, px-8 py-6` — 1280px content rail, 32px horizontal padding, 24px vertical. Same gutter cascades down to the hero content.
- Composition: **two-axis-aligned column** — small uppercase label, overlapping H1, subhead, CTA row, all centered. No grid, no asymmetry. The interest comes from the heading-overlap mechanic, not from the layout.
- Reading pattern: Z-pattern on the navbar (logo → menu items), then central drop into the heading pair, scan the subhead, finish on the CTA row. Simple. Disciplined.

## Typography

- **Inter only.** Loaded from Google Fonts at weights `400, 500, 600, 700`. Applied to the entire body via CSS. No serif display, no mono. Single-typeface discipline — matches the Vex Ventures (#08) approach but with one extra weight loaded (700).
- **Eyebrow label:** `text-sm, font-semibold (600), text-gray-600, tracking-wider, mb-4` — uppercase "PRIVATE JETS". Foundations recommends `+0.05em to +0.1em` for caps; `tracking-wider` in Tailwind is `+0.05em`, on the lower end of that range. Read as a small caps subhead rather than a label.
- **Headline (Line 1, "Premium."):** `text-6xl md:text-7xl lg:text-8xl` — 60px → 72px → 96px Tailwind sizes, `font-normal` (400), `text-gray-500`, `leading-none` (1.0), `tracking-tighter` (`-0.05em`). The 400 weight is striking — most premium hero heads push to 500–600. Holding at 400 with the serif-like restraint of negative tracking lets the *position* and *color* do the impact work.
- **Headline (Line 2, "Accessible."):** same size, same weight, same tracking, but color `#202A36` (deep navy-charcoal) and a critical `style={{ marginTop: '-12px' }}` inline. That -12px is the entire visual mechanic. At `text-8xl` (96px) with `leading-none` (96px line box), a -12px overlap consumes roughly 12% of the line box, which is enough that the descender of "P" in "Premium." crashes into the cap-height of "A" in "Accessible." — but only at the larger breakpoints. At mobile `text-6xl` (60px), 12px is a fifth of the line box, the overlap is more aggressive. The fixed pixel value means the overlap is **deliberately disproportionate across breakpoints** — most extreme on mobile, less on lg.
- **Color hierarchy as depth:** light gray `text-gray-500` behind dark `#202A36`. The eye reads light = recessed, dark = forward, which produces a 2.5D layering without z-index or shadow. Foundations: "color is a hierarchy tool stronger than size." SkyElite turns that into a visual depth cue.
- **Subhead:** `text-lg md:text-xl, gray-600, mb-6, max-w-2xl`. 18 → 20px Inter, restrained max-width to keep line length under ~70ch. `text-gray-600` is two steps below the heading color — clear demotion without going light.
- **CTAs:** `font-medium` (500) — matches foundations' "500 for emphasis, not bold-only" body-emphasis rule.
- Tracking math: foundations call for -0.02em at 32px → -0.04em at 64px → -0.06em at 128px. SkyElite uses Tailwind's `tracking-tighter` = `-0.05em` flat across all heading breakpoints. At lg `text-8xl` (96px) that's right on the curve; at mobile `text-6xl` (60px) it's slightly aggressive but works for the editorial intent.

Single most reusable typographic move: **two-line headline where Line 2 is pulled up with a fixed negative margin to overlap Line 1, plus a color split (light gray behind / dark navy front) so the overlap reads as depth rather than collision.**

## Color

- **Background:** `bg-gray-50` — Tailwind's near-white (`#F9FAFB`), warm enough to read as off-white, not surgical white. Distinct from the pure `#FFFFFF` an Aethera (#04) would use.
- **Primary text:** `text-gray-900` — Tailwind's near-black for the brand wordmark, nav links, button text on the gray button.
- **Hero accent:** `#202A36` — a deep navy-charcoal, used both for the "Accessible." heading and the primary CTA fill. This is the **single brand hue** of the page. It's not the off-the-shelf Tailwind navy — it's hand-picked, slightly cooler and deeper. Read as "aerospace nav-board navy."
- **Hover variant:** `#1a2229` — same hue, ~6% darker. Hand-picked hover state for the primary CTA, paired against the base `#202A36`.
- **Secondary text:** `text-gray-600` (eyebrow, subhead) and `text-gray-500` (Line 1 of heading) — the heading uses the same gray-500 the eye would normally read as secondary, which is exactly why "Accessible." pops forward.
- **Secondary CTA:** `bg-gray-300, text-gray-800, hover:bg-gray-400` — gray-on-gray pill, the quieter button. Note the **inversion of the usual CTA hierarchy**: in most light-mode designs the primary action is dark, the secondary is *outlined* or *transparent*. Here the secondary is a *solid gray fill*, which is heavier than a ghost button. The hierarchy is established by hue (gray vs navy), not by fill-vs-stroke.
- **No accent color.** No purple, no orange, no green. The whole palette is gray + navy. Restraint as identity.
- **Mobile menu surface:** `white/95 opacity, backdrop-blur, rounded corners, shadow` — the only `backdrop-filter` use on the page, and only in the mobile menu. Not a hero element.

Palette in three numbers: `#F9FAFB` (bg), `#202A36` (brand), `#6B7280` (gray-500 for the soft headline tier). Add `#1a2229` for hover. Four values cover the entire surface.

## Motion

Almost entirely **passive motion** — the video loops, nothing on the page enters with stagger.

- **Video:** `autoplay, muted, loop, playsInline, object-cover, h-screen` — the four-attribute standard for inline ambient video. **No JS crossfade-loop scripting** like designs 04 (Aethera) or 05 (Velorah) or 09 (Asme v2). The MP4 simply loops natively. This is a deliberate budget call: the brief specifies a single CloudFront MP4 (`hf_20260328_091828_e240eb17-6edc-4129-ad9d-98678e3fd238.mp4`) and trusts the browser's seamless loop. Acceptable if the source video's first and last frames match cleanly; risky otherwise (visible seam every cycle).
- **Hover states:** `hover:text-gray-700` on nav links, `hover:bg-gray-400` on the gray button, `hover:bg-[#1a2229]` on the navy button. All routed through `transition-colors` — color-only transitions, no scale, no translate. ~150ms is the Tailwind default.
- **No entrance choreography.** No fade-up on the heading, no stagger on the CTA row. The page lands fully rendered. This is unusual for the batch — most other items have at least a 200–1500ms entrance ladder. SkyElite trusts the static composition.
- **Mobile menu:** `useState` toggle, swaps Menu icon ↔ X icon from lucide-react. Dropdown appears with `white/95 + backdrop-blur + rounded + shadow`. No specified open/close animation — likely an instant show/hide, which is a small gap; a 200ms opacity+translateY would be standard polish.
- **`prefers-reduced-motion`:** unspecified. The only continuous motion is the looping video, so the gap is small but still worth a `@media (prefers-reduced-motion: reduce) { video { display: none } }` fallback (or pause the video) for motion-sensitive users.

## Interaction patterns

- **Two CTAs, opposite weights, no decoration.** "Discover" (secondary, gray pill) and "Book Now" (primary, navy pill). No icons, no arrow glyphs, no loading state specified. The CTA pair is the modern minimum: one explore-style action, one commit-style action.
- **Primary CTA color choice (inverted from typical light-mode):** in light-mode SaaS, the primary button is usually a vivid brand hue (blue, purple, green) on white. SkyElite uses a near-black navy `#202A36` as primary — this signals "luxury / premium service" more than "tech SaaS." (Compare Vex Ventures #08 which also uses white-bg + black-fill but in dark mode.) This is the **luxury / hospitality CTA convention**: solid dark navy or near-black on light backgrounds reads as Concorde-era aviation, premium cards, hotel reservations. SaaS-blue would have undermined the brand position.
- **Rounded-full pills.** Both buttons. Pill shape signals friendly + premium, distinct from the more SaaS-coded `rounded-lg`/`rounded-xl`. Matches the hospitality / lifestyle register.
- **Nav: 5 items** — Start, Story, Rates, Benefits, FAQ. Within the 3–5 modern minimum, but on the higher end. "Rates" is the giveaway that this is a service business (jet charter pricing), not a SaaS product.
- **Mobile menu** — a fully functional hamburger, Menu/X icon swap via lucide-react, dropdown with `white/95 + backdrop-blur + rounded + shadow`. This is **not** common in the early batch; most have desktop-only nav with no mobile fallback specified. SkyElite is one of the few briefs that explicitly calls out the mobile menu behavior. Premium-service brands tend to be more mobile-conscious because their bookings happen on phones.
- **No focus states specified** — gap. Any real build needs `:focus-visible` rings on nav links and both CTAs, especially given the mobile menu is keyboard-reachable.

## Information architecture

- **Single page hero.** Nav points to 5 sections (Start, Story, Rates, Benefits, FAQ) — likely anchor links on a longer scroll page, but the brief covers only the hero.
- **"Rates" in nav** is unusually direct for a luxury brand (most say "Pricing" or hide it behind "Membership"). Either a brand-voice choice (transparent / unpretentious luxury) or a junior copywriter signal.
- **"Start" as first nav item** instead of "Home" — modern, conversion-oriented. Reads as a verb cue more than a label.
- **5-item nav is the upper boundary** of the foundations recommendation (3–5 items). Tight but legal.

## Copy & voice

- **Headline:** `"Premium. / Accessible."` — two words, two periods. Declarative, antithetical, brand-positioning. The visual overlap reinforces the verbal antithesis: *premium and accessible at the same time*. The grammar of the punctuation matters — these aren't a single sentence joined by "and" or "yet"; they're two distinct claims that the design forces into the same word-pair.
- **Eyebrow:** "PRIVATE JETS" — uppercase, dispassionate, segment label. No marketing language ("LUXURY EXPERIENCE", "PREMIER CHARTER") — just the category.
- **Subhead:** "Your dedication deserves recognition." — this is the **brand voice tell**. The product is private jets, but the copy doesn't talk about the planes — it talks about *the customer's life*. "Your dedication" implies the reader has worked hard; "deserves recognition" reframes the jet purchase as ethically earned. This is a luxury-brand specific copy move: position the product as a *just reward*, not an indulgence.
- **CTAs:** "Discover" (exploratory) + "Book Now" (transactional). "Discover" is gentler than "Learn More" or "Explore"; "Book Now" is direct and operational (vs. "Get Started" or "Contact Us"). The transactional CTA being so direct means the business has high confidence in conversion from this surface — i.e., this is for warm traffic, not cold ads.

**Three best lines verbatim:**
1. "Premium. / Accessible." (two lines, the entire brand position)
2. "Your dedication deserves recognition."
3. "Discover" / "Book Now" (CTA pairing — soft + direct)

## Tech signals

- **Stack:** React + TypeScript + Tailwind + lucide-react. Same craft baseline as the rest of this batch.
- **Inter via Google Fonts `<link>`** with weights 400/500/600/700. The 700 is loaded but, looking at the brief, no element actually uses `font-bold` — the heaviest weight specified is `font-semibold` (600) on the eyebrow and brand wordmark. **700 is dead weight in the payload** — a small but real perf gap.
- **`useState` for mobile menu** — vanilla React, no headless UI library or Radix Menu. Fine for this scope.
- **lucide-react** for Menu / X icons only — the rest of the page has no icons.
- **No animation library.** No Framer Motion, no Motion One. Pure CSS `transition-colors`. Same restraint as Vex Ventures (#08).
- **`-mt-80` is `margin-top: -20rem`** (-320px in Tailwind's default scale). This is an aggressive negative-margin pattern that breaks the flow centering. A more "correct" approach would be `flex items-start pt-[some-value]` or absolute positioning — but `-mt-80` is the shorter Tailwind expression and shipping. Fine on desktop; **on shorter mobile viewports (~640px tall iPhone landscape), -320px may push content off the top of the screen**. Should be conditional (`-mt-20 md:-mt-40 lg:-mt-80`).
- **Inline style for the -12px overlap.** The brief uses inline `style={{ marginTop: '-12px' }}` rather than an arbitrary Tailwind value (`-mt-[12px]`). Functionally identical; the inline style is just the more readable form for a precisely-tuned optical adjustment.
- **Video poster** — not specified. Should be set to a still frame of the first video frame, both for LCP and for users on slow connections / browsers blocking autoplay.
- **No `prefers-reduced-motion` branch** — gap, as noted.

## What's reusable

1. **Light-canvas + video pattern.** `bg-gray-50` page shell + a `<video>` element that covers the hero viewport, no liquid-glass, no overlay. Pair the video with **dark-navy or charcoal text** (not gray-on-white) so contrast survives whatever frame is playing. This is a meaningfully different recipe than the dark-bg-with-liquid-glass dominant in this batch.
2. **Two-line overlap headline.** `font-normal` (400) Inter at `text-6xl/7xl/8xl`, `leading-none`, `tracking-tighter`. Line 2 gets `marginTop: -12px` inline. Light-gray ↔ dark-navy color split to make the overlap read as depth, not collision. Works wherever a two-word antithesis is the brand position ("Premium / Accessible," "Bold / Quiet," "Fast / Considered").
3. **Color-as-depth hierarchy.** Instead of using shadow or z-index for layering, use a `gray-500` → `#202A36` light-to-dark color step on overlapping elements. Cheap to implement, expensive-looking.
4. **`-mt-80` pull-up hero.** Drastic negative top margin to lift content above optical center — leaves the lower viewport as a breathing band for the background. Use when the background carries the lower half (video, gradient, image).
5. **Luxury-coded CTA stack.** `rounded-full` pill + solid dark navy `#202A36` fill + white text for primary; `rounded-full` + `bg-gray-300` for secondary. The dark fill (not blue, not branded color) is the luxury / hospitality / aviation signal.
6. **Functional mobile hamburger** with `useState` + lucide Menu/X swap + `white/95 backdrop-blur rounded shadow` dropdown. Tiny pattern; should be the default in any real-world build but is **rare in this batch**.
7. **5-weight Inter as the entire type system.** 400 (heading + body), 500 (CTAs), 600 (eyebrow + wordmark), 700 (loaded but unused — strip it). One face, three weights, four sizes. The whole hero.
8. **Color split on a single word-pair as the brand statement.** When the headline is short (≤4 words), use color hierarchy *within* the headline rather than between heading and subhead. The headline becomes a self-contained visual.
9. **Native MP4 loop, no JS crossfade.** When the source video's first/last frames already match (or are close enough), skip the dual-`<video>` crossfade scripting. Trust the browser. Lighter, simpler.

## What's NOT working

1. **`-mt-80` is unsafe on short viewports.** -320px is fine on desktop but on a 600px mobile landscape it pushes content off the top. Should be `-mt-20 md:-mt-40 lg:-mt-80`.
2. **No `prefers-reduced-motion` fallback for the looping video.** Should pause or hide the video for motion-sensitive users.
3. **Inter weight 700 loaded but unused** — strip it from the Google Fonts `<link>`. ~25KB+ of payload for nothing.
4. **No video poster image** — slow connections and autoplay-blocking browsers will show a blank gray frame.
5. **No focus-visible states** — keyboard users have no visible focus indicator.
6. **The `-12px` overlap is breakpoint-coarse.** At mobile `text-6xl` (60px), -12px is a 20% overlap; at lg `text-8xl` (96px), it's 12.5%. The overlap reads differently across sizes. A `clamp(-8px, -1.5vw, -16px)` would scale proportionally. Hand-tuned at one breakpoint, less considered at others.
7. **No mobile menu open/close animation specified.** An instant show/hide breaks the otherwise-considered motion vocabulary (color transitions everywhere else). 200ms opacity + 8px translateY would be standard.
8. **Native video loop seam risk.** Without explicit JS handling, the loop point is whatever the source MP4 happens to be. Most encoded MP4s have a tiny gap at the loop point. The brief doesn't note that the source has been edited for seamless looping.
9. **`text-gray-500` "Premium." may have insufficient contrast against `bg-gray-50` for accessibility.** Tailwind `gray-500` (`#6B7280`) on `gray-50` (`#F9FAFB`) is roughly 4.6:1 — passes WCAG AA for large text (3:1), passes for body (4.5:1) but only just. At smaller breakpoints (mobile, where Line 1 is `text-6xl` = 60px), still large-text territory, so fine. But Line 1 plays the role of secondary, not tertiary, text — it deserves slightly more contrast or to lean into being deliberately faded.

## Steal-list for future builds

- **Light + video hero recipe:** `bg-gray-50` page, full-viewport `<video>` (autoplay/muted/loop/playsInline/object-cover), no liquid-glass, dark navy text (`#202A36`) for primary, gray-500 for soft secondary. Mobile hamburger with Menu/X.
- **Color-depth headline:** two display words on two lines, light gray (gray-500) on Line 1, dark navy (`#202A36`) on Line 2, Line 2 pulled up with `style={{ marginTop: '-12px' }}`. Same size, same weight (font-normal 400), `tracking-tighter`. Works for any two-word antithetical brand position.
- **Luxury CTA convention:** primary = `rounded-full bg-[#202A36] text-white hover:bg-[#1a2229]`; secondary = `rounded-full bg-gray-300 text-gray-800 hover:bg-gray-400`. Both `px-4 py-2 font-medium`. Avoid blue, avoid branded color — dark navy reads luxury.
- **Aggressive content-lift:** `-mt-80` (or its safe-mobile sibling `-mt-20 md:-mt-40 lg:-mt-80`) to land hero content in upper third, leaving lower half to breathe with the background.
- **Single-typeface, four-weight Inter system:** 400/500/600 are actually used; load only what you use.
- **Native video loop:** if the source MP4 is seamless, skip the dual-video JS crossfade. Trust the browser.

## Subcategory note (for synthesizer)

This is the **first "light + video" hero in this batch**. Designs 01, 05, 06, 07, 08, 09 are all dark-themed with liquid-glass surfaces over video. Design 04 (Aethera) is light-themed but uses video as an *inset accent* (with `top: 300px` so the video doesn't cover the full hero) — not as a full backdrop. SkyElite is light-themed *and* uses the video as full backdrop, with no liquid-glass anywhere. This combination — light canvas + full-bleed video + no glass — is a distinct subcategory worth flagging:

**Subcategory: "Light + Video, No Glass"** (vs. "Dark + Video + Liquid-Glass" which is the batch's dominant pattern). Likely candidates for this subcategory as analysis continues: hospitality, luxury service, aviation, hotels, automotive. The luxury / service vertical seems to lean light + restrained where the tech / venture vertical leans dark + glass.

## Open questions

- Is the source video edited for seamless looping, or will there be a visible cut every 8–15 seconds?
- Does the page scroll to additional sections (Story, Rates, Benefits, FAQ are nav targets) or do those open as separate pages?
- Is "Book Now" wired to a real booking system (Schedaero, FlyEasy, custom) or does it open a contact form?
- What's the mobile-viewport math — does `-mt-80` get conditionally adjusted, or is the design accepting clipping on short screens?
- Is `text-gray-500` the right color for Line 1 of the heading, or would `gray-400` make the depth effect more dramatic? (Trade-off against contrast.)
- Why load Inter weight 700 if nothing uses it? Trim, or is there a use elsewhere on the site not shown in this brief?
- Is there a "light mode / dark mode" toggle planned, or is SkyElite committed to light-only?

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
