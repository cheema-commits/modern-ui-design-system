# Design #32 — Kresna Footer

**Brand:** Kresna (sales-automation SaaS)
**Component:** Single-file footer
**Deliverable shape:** One self-contained `.html` file with inline `<style>` and inline `<script>`
**Source:** `_staging/32-kresna-footer.md`

---

## First impression

The footer arrives like a postcard signing off a long page — two soft-cornered cards sitting on a wide white field, with a massive faded "Kresna" wordmark whispering from below. Before you can name any individual element, three things hit at once: the autoplaying video glowing in the left card, a tilted blue cube wearing a "K" hovering above the right card like a sticker someone slapped on, and the handwritten "Feeling lucky?" caption pointing at it with a hand-drawn arrow. The footer isn't decorating the page — it's auditioning to be the most memorable component on it.

What's unusual is that this lives entirely outside the React-and-Tailwind ecosystem the rest of this batch assumes. It's a vanilla HTML deliverable, which makes it a counter-pattern: a reminder that craft-tier UI doesn't require a build step. The page itself is generous (`body { background: #ffffff; padding: 48px 24px }`), so the footer sits as an isolated specimen on a near-blank canvas. That isolation is the whole point — the footer is the showpiece.

The hierarchy reads from bottom to top in cognitive order despite scanning top-to-bottom. The video card grounds you in the brand identity. The right card hands you the actual jobs: navigate, subscribe, see the legal date. The lucky badge is the punctuation — a wink. And then the watermark, sitting beneath everything at `rgba(0,0,0,0.04)`, anchors the whole composition like a serif drop cap at the end of a magazine article.

## Layout

The skeleton is a `.footer-wrapper` at `max-width: 1150px`, centered, with `grid-template-columns: 350px 1fr` and `gap: 16px`. That asymmetric split (roughly 1:2.3) is doing the editorial work foundations called for in `layout-and-composition.md` — it's the 8/4 or 9/3 split applied to a two-card composition. The left card is the narrow, vertical, brand-heavy column; the right card is the wide, content-rich column. `align-items: stretch` ensures both cards share a height despite carrying different content density.

Both cards round to `border-radius: 28px`. That radius is unusually large — past the 16px–24px premium-SaaS sweet spot — and it pushes the design toward the "page-as-card" paradigm. The cards feel like physical objects on the page rather than divisions of the page.

The left card carries `padding: 32px` and a `min-height: 340px` floor. It's a flex column with `justify-content: space-between`, which means the logo pins to the top, the social row pins to the bottom, and the tagline floats between via `margin-top: auto`. This is one of the cleanest uses of `space-between` in a card — three discrete elements, each anchored, with breathing room established by the flex algorithm itself rather than hand-tuned margins.

The right card uses `padding: 40px` (more generous than the left, because the right card holds more content) and crucially `overflow: visible`. That `overflow: visible` is non-negotiable — it's what lets the lucky badge break the top edge of the card.

The bottom row inside the right card uses `align-items: flex-end` so the copyright line and the multi-line CTA-mini block both pin to the bottom of their respective columns. This is the kind of alignment choice that registers subliminally — when you set `margin-top: 48px` on `.footer-bottom`, you're saying "this is a separate idea from the nav columns above."

The watermark sits *outside* `.footer-wrapper` but inside the section, with `margin: -60px auto 0`. Negative margin pulls it up underneath the wrapper, which sits at `z-index: 0` — the wrapper's cards have higher z-index by default flow, so the watermark slides beneath them while still being visible in the negative-space below. This is a tiny but elegant layering trick.

## Typography

Two families. DM Sans does the formal work (body, nav, buttons, headings, watermark — weights 400/500/600/700). Caveat does the handwritten accents (weights 500/600/700) in exactly three places: "Stay in touch!", "Feeling lucky?", and the column titles "Navigation" / "Company". That triplet of Caveat moments is what gives the footer its voice — three handwritten interruptions break the formal DM Sans grid in a deliberate cadence.

This pairing follows the foundations guideline of two display-grade choices working on different axes: DM Sans is a geometric humanist sans (the kind `typography.md` calls signal-neutral premium), and Caveat is a casual script. They're not competing — they're complementing. The site doesn't need a third face because mono isn't part of this brand's vocabulary, and the watermark uses the same DM Sans as body, just blown up to 320px.

Specific sizes inside the system:
- Logo wordmark: 22px / 700 / -0.02em tracking
- Tagline: 19px / 400 / line-height 1.45
- "Stay in touch!": 17px Caveat / 600 / +0.3px tracking (Caveat needs positive tracking at small sizes)
- Column titles: 24px Caveat / 600 / italic
- Nav link: 14px DM Sans / 600 — note the 600 weight on a 14px link is intentional. The foundations note that *weight is stronger than size at small scales*, and a 600 14px link reads more like a navigation element than a body run.
- Copyright: 12.5px / 500 — the half-pixel is a tell of an opinionated designer. Most systems snap to 12 or 13; 12.5 says "I tested both and this one looked right."
- CTA mini heading inner-strong: 19px / 700, the regular `<h4>` text 15px / 400. Block-level `<strong>` is doing real typographic work, not just bold emphasis.
- Lucky cube glyph: 42px DM Sans / 700 / -0.04em tracking. The negative tracking at display weight is exactly what the foundations recommend for large display type.
- Watermark: 320px / 700 / -0.03em tracking. Massive display tracking, also following the foundations curve.

The watermark at `rgba(0, 0, 0, 0.04)` is the masterstroke. At 4% black, the wordmark is barely visible — it reads as a texture, not as text. But because it's the brand name at scale, peripheral vision picks it up as identity. That's brand reinforcement without volume.

## Color

The system is two-card-with-accent. The left card is brand blue at full saturation (gradient `linear-gradient(135deg, #5b9ffb 0%, #1e5dd7 55%, #1448be 100%)` if you read the gradient on the lucky cube as the brand reference), with the video doing the heavy lifting on visual interest. The right card is light gray `#f0f1f5`, a neutral that lets content sit cleanly without competing with the left card's saturation.

Specific values:
- Left card fallback: `#1e4fc0`
- Left card shadow: `0 12px 40px rgba(21, 76, 189, 0.25)` — the shadow takes the brand hue, which is a small but rich detail. A neutral gray shadow would feel cheap. A brand-tinted shadow says "this card is on the page, and even its shadow remembers its color."
- Right card: `#f0f1f5` background, `0 4px 20px rgba(0,0,0,0.04)` shadow (much lighter — the right card is doing less visual work)
- Lucky cube outer shadow: `8px 14px 28px rgba(20,72,200,0.35)` — again, brand-tinted shadow
- Body text on light: `#111827` (gray-900 in Tailwind nomenclature)
- Muted text: `#9ca3af` (gray-400)
- Subscribe button: `#111214` background with shadow `0 6px 20px rgba(0,0,0,0.28), 0 2px 8px rgba(0,0,0,0.15)`
- Social icon background: `#0e1014` — note this is near-black with a slight blue tint, almost imperceptible but consistent with the cool-near-black guidance from `color-systems.md`

The discipline here is one accent (blue), one neutral system (gray ramp), and absolute restraint on additional hues. The video presumably provides motion-driven color shifts but the static palette never breaks. This is mono-plus-accent done in a footer context, exactly the pattern Linear and Plain use.

## Motion

The footer has *zero keyframe animations*. Every motion is hover-driven CSS transition. This is the unusual decision: in a batch where most components animate on load, this footer is static until you touch it.

The hover vocabulary:
- Social icon: `background 0.2s, transform 0.15s, box-shadow 0.2s`. On hover: background flips from `#0e1014` to `#000`, transform lifts `translateY(-2px)`, shadow deepens. Three properties, three slightly different durations.
- Subscribe button: `background 0.2s, box-shadow 0.2s, transform 0.15s`. Same pattern — background darker, shadow deeper, slight lift.
- Nav link: `color 0.2s`. Single-property transition; on hover the link goes from `#111827` to `#1f65d6` (the brand blue accent).

Notice the convention: visual properties (color, background, shadow) take 200ms; positional properties (transform) take 150ms. Position arrives slightly before the color settles, which is a tiny but felt asymmetry — the lift happens first, then the color confirms. Foundations guidance recommends 150–200ms for hover; this lands in the right range without spring physics, which fits a footer's quieter context.

The autoplay video on the left card is the only "always-on" motion. It loops, muted, playsinline, no controls — entirely ambient. The video is z-index: 0 inside the card, pointer-events: none, so it never intercepts clicks and never demands attention.

There's no scroll-driven animation, no IntersectionObserver reveals, no AnimatePresence. This is restraint, and it works because the static composition is already rich enough — the video, the watermark, the lucky badge, the soft shadows. Adding entrance animations would feel like protesting too much.

## Interaction patterns

- **Email subscribe**: input + button in a single pill (`width: 310px`, `border-radius: 12px`, `padding: 5px` on the container, `padding: 11px 14px` on the input, `padding: 11px 22px` on the button). The button has its own `border-radius: 8px`, nested inside the pill — a small radius contrast that gives the button its own object identity inside the container. Shadow on the button (`0 6px 20px rgba(0,0,0,0.28)`) lifts it above the container.
- **Social icons**: 36×36 with 9px radius. Square enough to feel like a system, soft enough to feel friendly. Inside, the official brand SVG path strings at 15×15 white, leaving generous breathing room around each glyph.
- **Nav links**: stacked vertically, 14px text, 14px bottom margin. Tight enough to be a list, loose enough to scan.
- **Lucky badge**: visual only — no link, no click target by default. It's a decorative interruption.

The patterns are conservative. There's no command palette, no inline form validation, no toast affordance, no menu. A footer doesn't need any of that — it needs to be discoverable, scannable, and reassuring. The interaction surface is exactly the size it should be.

## Information architecture

Two columns of nav, five and four links respectively. Column 1 ("Navigation"): How it works, Features, Pricing, Testimonials, FAQ. Column 2 ("Company"): Blog, About, Terms and Condition, Privacy Policy.

The split is editorially correct: "Navigation" is in-product wayfinding, "Company" is brand-adjacent. Legal lives under Company, which is the standard convention for SaaS. Pricing under Navigation is debatable (Stripe and Vercel often put it under Product) but works here because there's no "Product" column.

Below the columns, the bottom row carries copyright on the left and the CTA-mini block on the right. The CTA-mini block is the highest-conversion element in the footer, and putting it bottom-right is the standard placement for visual gravity — your eye finishes its read of the columns at the bottom, then naturally settles on the CTA.

There's no sitemap link, no language selector, no region/currency switcher. That's a hint about the product stage — a young SaaS that hasn't internationalized yet and isn't yet drowning in pages.

## Copy & voice

Three voice registers in one footer:

1. **Brand declaration** (DM Sans, formal): "Smarter sales automation, powered by AI." That `<span>` carrying "powered by AI" at 65% opacity demotes the AI mention typographically. The brand is sales automation; AI is the modifier. Subtle, deliberate.
2. **Handwritten asides** (Caveat, casual): "Stay in touch!", "Feeling lucky?", "Navigation", "Company". The Caveat moments are conversational — they read like notes from a designer who actually wants you to subscribe and click around.
3. **Conversion microcopy** (DM Sans, urgent): "AI moves fast. **Stay ahead with Kresna.**" The two-line construction with bold weight transition on "Stay ahead" is doing the kinetic-typography job statically. You read line 1 in regular weight, then line 2 lands harder because of the weight shift.

The copyright line "© 2025 Kresna. All rights reserved." is the most boilerplate moment in the design, but at 12.5px / 500 / `#9ca3af` it's deliberately quiet — it's there because it has to be, not because it earns space.

Notice the column title plurality: "Navigation" (singular concept) and "Company" (singular noun). They're not "Links" and "About Us." They're the categories you'd write on the dividers of a binder. The Caveat-italic styling reinforces the binder-divider feel.

## Tech signals

- **Vanilla single-file HTML/CSS/JS**. No build step. No React. No Tailwind. No PostCSS. This is the strongest tech signal — it says "this team understands that not every problem needs a framework."
- **Google Fonts** loaded in `<head>`: DM Sans (400/500/600/700) and Caveat (500/600/700). No subsetting mentioned, no preload hint, no font-display: swap — the brief omits these, which is a small gap but not unusual for a single-file demo.
- **CloudFront-hosted MP4** for the video. The URL pattern (`d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/...`) matches the motionsites batch convention. The video is autoplay/muted/loop/playsinline — the standard quartet of attributes for ambient hero video.
- **Hand-rolled inline SVG** for all four social icons (Discord, X, LinkedIn, GitHub) using official brand `d=` path strings. No lucide-react, no react-icons, no sprite sheet. This is brand-fidelity work — the icons match the real brands' guidelines because they're the actual paths.
- **Inline SVG arrow** for the lucky-badge arrow, drawn with three explicit subpaths: a curved Bezier (`M3 20 C 6 14, 10 9, 18 5`) and two arrowhead lines (`M18 5 L 12 5` and `M18 5 L 18 11`). The arrow feels hand-drawn because it *is* drawn — not generated from a math formula but composed from intentional control points.
- **JS-fit watermark via `getBBox()`**. The single piece of JavaScript in the entire deliverable does one thing: measure the rendered bounding box of the SVG text after fonts load, then update the SVG viewBox so the visible glyph edges sit flush against the container. The trigger is `document.fonts.ready.then(fitWatermark)` with a `window.addEventListener('resize', fitWatermark)` fallback for viewport changes. This solves the "watermark too narrow/too wide" problem with computed precision instead of fragile hand-tuned viewBox values.

The JS is the only programmatic moment in the entire file. The rest is declarative HTML and CSS. That's a satisfying ratio for a footer component — you pay for JavaScript only where DOM-measurement is genuinely required.

## What's reusable

1. **The `getBBox()` watermark-fit pattern.** This is the most generalizable piece in the file. Any time you have an SVG text element that needs to scale to its container without overflowing or being cut off, this exact pattern applies. The `document.fonts.ready` trigger plus the resize listener is the complete solution. Copy this for hero wordmarks, section dividers with text, oversize navigation labels.
2. **The two-card footer architecture** with one media-rich card and one content-rich card. The asymmetric grid (`350px 1fr`) extends the "page-as-card" paradigm down into the footer slot. Any product page that uses card-based hero composition can now use card-based footer composition.
3. **The floating badge that breaks a card's top edge.** Absolute positioning with `top: -36px`, parent `overflow: visible`, badge z-index 10. The interruption creates visual energy in an otherwise calm composition. Reusable for any card that wants to feel less rectangular without abandoning the card metaphor.
4. **Brand-tinted shadows.** `rgba(21, 76, 189, 0.25)` for the left card and `rgba(20, 72, 200, 0.35)` for the lucky cube. The shadows take the brand hue, which is the difference between a "designed" footer and a "themed" one.
5. **Caveat-as-accent typography pattern.** Three Caveat moments (label, sticker, column titles) against a formal DM Sans base. The ratio of 3 handwritten accents to 14+ formal text uses is the right cadence — enough to flavor the voice, not enough to look gimmicky.
6. **Hand-drawn SVG arrow with intentional control points.** The Bezier (`M3 20 C 6 14, 10 9, 18 5`) plus two arrowhead lines feels handcrafted. Reusable for any "see this thing →" callout where a generated arrow would feel sterile.
7. **The nested-radius button-in-pill pattern.** Outer pill 12px radius, inner button 8px radius. The radius contrast separates the button as an object inside the container. Use anywhere you have a clear primary action inside a structured input.

## What's NOT working

- **No `prefers-reduced-motion` handling for the autoplay video.** The video loops continuously, and the brief doesn't mention motion-reduce fallback. For visitors with vestibular sensitivity, the looping background is a real accessibility issue. A `@media (prefers-reduced-motion: reduce)` block should pause the video or hide it behind a static poster.
- **The lucky badge is decorative but non-interactive.** "Feeling lucky?" implies action, but there's no link, no random destination, no easter egg. The copy writes a check the interaction doesn't cash. Either remove the question or wire it to *something* (random feature page, random testimonial, random pricing tier).
- **The email input lacks validation feedback.** No client-side check, no `required` attribute mentioned, no error state, no success state. Production-ready footers need at least basic feedback states.
- **Watermark `rgba(0, 0, 0, 0.04)` may be below WCAG decorative-text guidance.** It's aria-hidden, so screen readers won't trip on it, but the contrast is so low it's near-invisible on bright displays. The intent is decorative, which is fine, but document that explicitly.
- **The `K` letter appears in three places** (logo mark, lucky cube, watermark). On a small footer this is reinforcement; if the rest of the page also uses the K motif heavily, it becomes monogram fatigue. Check the broader page context before deploying.
- **No focus-visible styling specified** for the nav links, social icons, or subscribe button. The brief covers hover but not focus, which is half the keyboard story.
- **Column 2 link text "Terms and Condition"** (singular Condition) is likely a typo for "Terms and Conditions" (plural). Copy bug to flag in QA.

## Steal-list

- `getBBox()` + `document.fonts.ready` watermark fitter (verbatim)
- Two-card footer with asymmetric grid `350px 1fr`
- Floating badge that overflows the parent card's top edge
- Brand-tinted shadow values (not neutral grays)
- Caveat-as-accent with 3 handwritten moments against formal sans body
- Hand-drawn SVG arrow with curved Bezier + two arrowhead lines
- Nested-radius button-in-pill (outer 12px, inner 8px)
- Rotated cube + counter-rotated glyph inside (cube `rotate(-10deg)`, glyph `rotate(10deg)`)
- 3-layer cube shadow (inset white highlight + inset black depth + outer drop shadow)
- Vanilla single-file HTML/CSS/JS as a deliverable (counter-pattern reminder)
- 320px wordmark at 4% black opacity as visual anchor
- "AI moves fast. Stay ahead." two-line CTA copy pattern with weight transition

## Open questions

1. What's the responsive behavior of the watermark below 860px? The brief doesn't specify whether the SVG scales fluidly or hides at small widths. The JS-fit pattern should still work on mobile, but the 320px font-size may produce awkward proportions when the wrapper is 320px wide.
2. Should the "Feeling lucky?" badge be an actual link? If yes, where does it go? A surprise-me destination would honor the copy and add a memorable interaction.
3. Is there a dark-mode variant planned? The right card's `#f0f1f5` background and the watermark's `rgba(0,0,0,0.04)` would both need rethinking for dark. The left card is already dark-ish and would translate cleanly.
4. Does the Caveat font load fast enough not to cause FOUT on the column titles? With Google Fonts there will be a brief moment where "Navigation" and "Company" render in DM Sans before swapping. Preload or font-display: optional might be warranted.
5. What's the click-target on the social icons at the smallest breakpoint? 36×36 is at the lower edge of WCAG 2.5.5 target size guidance (44×44 minimum). Below the 560px breakpoint they should arguably grow.
6. The K-cube appears at 96×96 on desktop and 72×72 below 560px. The glyph inside scales proportionally via the same `font-size: 42px` — should the glyph also shrink, or is the chunky-letter-in-small-cube ratio part of the look?
