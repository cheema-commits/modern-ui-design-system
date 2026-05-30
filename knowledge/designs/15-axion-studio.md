# Design #15 — Axion Studio

**Source:** Batch 1, item 15 of 56. Built by motionsites batch infrastructure (CloudFront video URLs confirm the lineage) but represents a STUDIO-FOCUSED variant rather than the product-SaaS template that dominates the batch. Tech: React 18 + TypeScript + Vite, Tailwind 3.4, `shaders` npm package for hero, `lucide-react` for icons, system font.

---

## First impression

A pale gray hero with a slowly churning shader cloud — warm white bleed, orange chromatic refraction, a faint fluted-glass distortion sliding across it, and a 5% film-grain overlay sitting on top of everything. The shader does the work that an Instrument Serif headline would do in a sibling design: it claims atmosphere. The type sinks to the bottom of the viewport, the nav floats as a single white pill, and a small line in the corner says "Taking on projects for Q1 2026" next to live London time. Within two seconds the reader knows: this is a real studio, currently open, located somewhere with a clock.

That combination — procedurally-generated background + system font + booking-window microcopy + live clock — is the entire pitch. Every other design in the batch leads with a serif wordmark or a video card. Axion leads with weather and an open calendar.

## Layout

**Container.** Max content width `1440px`, centered with `mx-auto`. Horizontal padding ramps `px-5 sm:px-8 lg:px-12`. This is wider than the typical 1200–1280 SaaS container — it lets the case-study grid breathe and reinforces the editorial agency feel.

**Hero (Section 1).** Full viewport height with flex column. A `flex-1` spacer pushes content to the bottom, then `pb-14 sm:pb-16 lg:pb-20` lifts the headline off the fold. Hero content is z-20 above the shader stack (z-10) which is `position: absolute`, `inset-0`, `pointer-events-none`. The headline sits in a comfortable left-aligned column without a defined max-width — the line breaks (`<br className="hidden sm:block" />` with space fallback) do the wrapping work manually.

**About (Section 2).** White background, generous `pt-16 sm:pt-20 lg:pt-32` / `pb-12 sm:pb-16 lg:pb-24`. Two layout modes:
- Mobile/tablet: stacked — paragraph → button → small image (`sm:w-[45%]`) → large image (`sm:w-[55%]`) at `aspect-[438/346]` and `aspect-[900/600]`.
- Desktop (`lg:`+): a deliberately asymmetric three-column grid `grid-cols-[26%_1fr_48%]` with `items-end`. Small image self-end on the left, paragraph block self-START in the middle column (`flex justify-end`), large image self-end on the right. The center column's vertical offset against the flanking images creates a magazine-style stagger.

**Case Studies (Section 3).** `bg-[#F5F5F5]` (the third surface tone after #EFEFEF hero and #FFF about — three light grays as deliberate elevation). `grid grid-cols-1 md:grid-cols-2 gap-5 sm:gap-6 lg:gap-7`. The two cards have different aspect ratios (`aspect-[329/246]` landscape vs `aspect-square`) — equal columns but unequal heights. The page ends here; no footer, no second CTA section.

**Rhythm.** Three sections only. Hero is dense (shader + nav + content). About breathes (huge `lg:mb-28` between heading and content). Case studies tighten back up. The whole page is a sparse → breathe → tighten arc — short and confident.

## Typography

**Font: system default.** No `@font-face`, no `next/font`, no Inter, no Geist. This is the deliberate choice. In a batch dominated by Instrument Serif and Editorial New, Axion's system stack reads as restraint — it's the brutalist-revival move done quietly. macOS visitors see SF Pro, Windows sees Segoe UI, Android sees Roboto. Each looks native, none look "designed."

**Scale.**
- Hero h1: `clamp(1.75rem, 7vw, 4.2rem)` mobile / `clamp(2.5rem, 5vw, 4.2rem)` sm+. `font-medium`, `leading-[1.08]`, `tracking-[-0.03em]`. Three lines, hand-broken with `<br>` at sm+.
- Section 2 h2 ("Strategy-led creatives..."): `clamp(1.5rem, 4vw, 3.2rem)`, `font-medium`, `leading-[1.12]`, `tracking-[-0.02em]`.
- Section 3 h2 ("Our projects"): reuses the hero clamp — `clamp(1.75rem, 7vw, 4.2rem)`. Treating the case-study heading at hero scale signals "this is the work, not a sub-page."
- Body paragraph (about): `15px/17px` mobile, `16px/18px` desktop, `leading-[1.6]`/`[1.65]`, `font-medium` (note: medium body weight, not regular — a small craft choice that compensates for system font weights varying across OSes).
- Nav links: 14px text-gray-900.
- Microcopy (booking + clock): 13px text-gray-600.
- Card descriptions: 13px/14px text-gray-600, `leading-relaxed`. Card titles: 14px/15px `font-semibold`.
- Numbered badge digits: 11px/12px `font-semibold`. Pill labels: 12px/13px `font-medium`.

**Tracking discipline.** Display sits at `-0.03em` and `-0.02em` — appropriate negative tracking for the medium weight at clamp sizes. Small label "Axion Studio" uses `tracking-wide` for the opposite reason — caps-style legibility at 13px.

## Color

A three-tone neutral spine plus one accent:

| Token | Hex | Use |
|---|---|---|
| `bg.hero` | `#EFEFEF` | Hero base behind shader |
| `bg.white` | `#FFFFFF` | About section, nav pill, partner badge, hover-pill text |
| `bg.subtle` | `#F5F5F5` | Case studies section |
| `text.primary` | `gray-900` | Headlines, body |
| `text.muted` | `gray-600` | Microcopy, card descriptions |
| `border.subtle` | `gray-200` / `gray-300` | Pill label borders |
| `accent.brand` | `#F26522` | Primary CTA fill — orange |
| `accent.brand-hover` | `#e05a1a` | CTA hover state |
| `accent.dark` | `gray-900` | Nav CTA, dark hover pill on Luminar card |
| `card.video-1` | `#1a1d2e` | Narrativ video bg fallback |
| `card.video-2` | `#6b6b6b` | Luminar video bg fallback |

**Three light grays as elevation.** #EFEFEF (hero, slightly cool) → #FFFFFF (about, lift) → #F5F5F5 (case studies, settle). Inverted from typical "lighter as you scroll" — Axion goes lift-and-back-down, framing the white About as the centerpiece.

**Orange #F26522.** First orange in the batch. Sat at high chroma, leans red — closer to construction-cone safety than tangerine, gives the studio a working-class energy that pairs well with system fonts. Used on exactly two surfaces: hero primary CTA and About section CTA. Section 3 doesn't use orange at all — case study hover pills are white-on-image and dark-on-image instead. That restraint is what makes the orange land.

**Shader chromatics.** ChromaFlow's four directional colors all set to `#ff5f03` (a cousin of the brand orange) with `#ffffff` base. This means the shader bleeds the brand color into the hero atmosphere without the type itself ever being orange — the connection is subliminal.

## Motion

**Easing.** The page-wide motion curve is `cubic-bezier(0.25,0.1,0.25,1)` at `duration-500`. This is roughly `ease` standard with slightly sharper deceleration — calm, not springy, not snappy. The studio's pace, not the product's pace. Mobile sheet uses `cubic-bezier(0.32,0.72,0,1)` — Emil Kowalski's drawer curve, the de facto sheet-slide standard.

**Shader stack.** Four layered shaders run continuously on the GPU:
- `Swirl` — slow noise field, `detail: 1.7`
- `ChromaFlow` — radial chromatic aberration, `momentum: 13`, `radius: 3.5`
- `FlutedGlass` — refractive distortion, `speed: 0.15`, `refraction: 4`, `aberration: 0.61`
- `FilmGrain` — `strength: 0.05`

The slow `speed: 0.15` on the FlutedGlass is what makes the hero feel atmospheric instead of busy. Faster shader speeds read as screensavers; this reads as weather.

**Text-roll hover.** The hero CTA, nav CTA, and About CTA all use the same pattern: text duplicated in a `flex-col` parent with `overflow-hidden h-[20px]`. On `group-hover` the inner stack translates `-50%` on Y, swapping the visible copy with its identical twin (or near-twin). Looks like the word is rolling. Duration 500ms, the cubic-bezier above. This is the agency-portfolio version of a button hover — more deliberate than a color shift, less aggressive than a scale.

**Hover-expanding pill (the signature card interaction).** Case-study cards have an absolute-positioned circle at `bottom-4 left-4`: `h-9 w-9` rounded. On group-hover the parent transitions width to `w-[148px]` (Narrativ) or `w-[168px]` (Luminar) at `duration-300 ease-in-out`. The inner text fades from `opacity-0` to `opacity-100` with `delay-100` so the width animation leads. An icon (chain link for Narrativ, ArrowRight for Luminar) rotates from `-rotate-45` to `rotate-0` simultaneously. The unrotation is the same gesture as the hero CTA's arrow circle — internal visual rhyme.

**Arrow circle rotation.** Every primary CTA in the design has a small light circle holding an icon that's `-rotate-45` at rest and `rotate-0` on hover. The diagonal-resting arrow is the design's most repeated motif.

**Mobile menu sheet.** Slides up from the bottom — `translate-y-full` to `translate-y-0`, 500ms, drawer curve. Rounded `rounded-2xl`, margin `mx-3 mb-3` so it's an inset bottom-sheet, not a full-edge takeover. 28px/32px nav text — large enough to feel intentional, not a desktop-link-resize.

**Live clock.** Refreshes every second, formats `HH:MM` in `Europe/London` timezone. Quiet, unanimated — the credibility comes from the fact that it's right, not that it animates.

## Interaction patterns

- **Nav pill.** A single white `bg-white rounded-full` floating element holding everything. Logo (dark circle "AX") + nav links + status row + CTA. The pill itself doesn't change on scroll — no sticky-blur transition, no shrink. It just sits there. Combined with the shader background, it reads as a permanent floating element.
- **CTA hierarchy.** Hero has two CTAs side-by-side: orange "Start a project" (action) + white partner badge "Certified Partner / Featured" (proof). The proof reads as a CTA peer in weight — same height, same pill shape — but its hover is just a shadow lift (`shadow-[0_2px_8px_rgba(0,0,0,0.08)]` → `shadow-[0_4px_16px_rgba(0,0,0,0.12)]`).
- **No scroll choreography.** This is striking. No fade-up on entry, no parallax, no scroll-pinned section. The shader animates continuously; everything else is static until hovered. For a studio site this absence is the statement — restraint as confidence.
- **Cursor-pointer on cards.** `cursor: pointer` on the video container says "this is interactive" without needing a visible "play" affordance. The hover pill expansion is the click target.
- **Mobile menu CTA still has the text-roll.** "Start a project" with arrow even at mobile size — the brand vocabulary doesn't degrade.

## Information architecture

**Three sections, no footer, no nav-driven sub-pages.** The nav links ("Projects", "Studio", "Journal", "Connect") are present but the page only embodies the first two. The IA is implied, not built — typical for a studio one-pager that's the front of a larger Webflow or Framer site.

**Section labels are numbered.** Section 2 = `1` + "Introducing Axion". Section 3 = `2` + "Featured client work". Hero gets no number (it's the entry, not a chapter). Numbering signals "this is the studio's pitch in order" without forcing an editorial layout.

**Booking window in nav.** "Taking on projects for Q1 2026" is the IA's most important node — it gates everything else. A visitor who lands here learns the studio's availability before they learn the work. That's a credibility play: confident studios advertise their pipeline.

**Time-as-location.** The clock is not just decorative. It tells visitors where the team is (London) and that the site is alive (live update). Studios that work async-with-clients often hide their location; Axion announces it.

## Copy & voice

- **Headline:** "We craft digital experiences for brands ready to dominate their category online." Long, declarative, no hedging. "Brands ready to dominate" is a confident filter — it's saying who the studio doesn't work with.
- **Section 2 heading:** "Strategy-led creatives, delivering results in digital and beyond." Two-clause structure, "and beyond" the only soft tail.
- **Section 3 heading:** "Our projects." Two words. After the dense headlines this minimalism reads as confidence — they don't need to over-sell the case studies.
- **Microcopy:** "Taking on projects for Q1 2026" — present-progressive, low-pressure. "Book a strategy call" — specific, not generic "Get in touch."
- **Card descriptions are outcome-led.** "Winner of Site of the Month 2025" leads Narrativ — proof first, then context. Luminar: "Transforming a dated platform into a conversion-focused brand experience" — verb-led, benefit-led, no "we did this for them."

**Voice signature.** First-person plural ("We craft..."), confident verbs ("dominate", "delivering", "transforming"), zero exclamation points, zero hedge words, zero "passionate about." Reads like a studio that bills £150k+.

## Tech signals

- **Framework:** React 18 + TypeScript + Vite. Same stack as the rest of the batch.
- **Shader library:** `shaders` from npm — procedural WebGL components (`Swirl`, `ChromaFlow`, `FlutedGlass`, `FilmGrain` imported from `shaders/react`). This is the first batch entry using procedural backgrounds instead of recorded video. Trade-off: no file weight (the shader is ~20KB of JS+WGSL) but constant GPU usage.
- **Icons:** `lucide-react` (ArrowRight, Clock, Menu, X). Standard.
- **Tailwind 3.4 default config, no theme extensions.** Arbitrary values used for the specific custom hexes (`#F26522`, `#1a1d2e`, `#F5F5F5`) and for grid columns (`grid-cols-[26%_1fr_48%]`).
- **No `@font-face`.** System font stack — measurable LCP improvement vs serif-loaded batch siblings.
- **Live clock:** `setInterval(1000)` with `toLocaleTimeString('en-GB', { timeZone: 'Europe/London', hour: '2-digit', minute: '2-digit' })`. Standard.
- **CloudFront video URLs (`d8j0ntlcm91z4.cloudfront.net`).** Identical CDN prefix to the rest of the motionsites batch — same generation pipeline despite the divergent aesthetic.
- **Defined-but-unused CSS:** `.liquid-glass` (rgba(255,255,255,0.01), backdrop-filter blur(4px), pseudo-element gradient border with `mask-composite`) and `.liquid-glass-strong` (blur(50px)) are in `index.css` but never referenced in the markup. **Boilerplate inherited from the batch template.** Flag for cleanup: the design's restraint argument is undermined by 60 lines of dead CSS.

## What's reusable

1. **Procedural shader stack as hero background.** The four-shader recipe (Swirl + ChromaFlow + FlutedGlass + FilmGrain at low strength) is a portable atmosphere pattern. Swap colors and you have a different mood: brand orange becomes brand violet, etc. Replaces video heroes with no file weight.
2. **Text-roll button hover.** Universal across portfolio/agency sites. The duplicated-text-in-overflow-hidden + group-hover translate-Y is a one-component utility.
3. **Hover-expanding pill CTA on cards.** `h-9 w-9` → `w-[148px]/w-[168px]` width transition with delayed text opacity. Space-efficient action affordance for card grids. Great on portfolio thumbnails.
4. **Numbered badge + pill label section headers.** Dark numbered circle + bordered pill label. Cleaner than h3 eyebrows, more deliberate than "01 / Section." Drop-in section opener.
5. **Booking-window microcopy + live clock as nav status row.** Two pieces of unanimated text that do more credibility work than a 30-second testimonial section. Steal for any service business site.
6. **Asymmetric `grid-cols-[26%_1fr_48%]` with mixed self-end/self-start.** Magazine-style stagger that escapes the 12-column ghetto.
7. **System font as deliberate restraint.** When everyone else loads Editorial New, the design that uses Segoe UI feels intentionally calmer. Best paired with low-density layouts.
8. **Three-tone light surface elevation** (#EFEFEF / #FFFFFF / #F5F5F5). Reverses typical lighten-as-you-scroll — uses white as a centerpiece lift.

## What's NOT working

- **Liquid-glass dead CSS.** 60+ lines of `.liquid-glass` and `.liquid-glass-strong` rules defined but never applied. Bloat the design's restraint contradicts.
- **`whitespace-nowrap` on the desktop paragraph.** Forces the copywriter into a fixed character count that breaks under a font swap or a 10% browser zoom. Brittle.
- **Three CTAs all rotate an arrow by -45deg on hover.** The motif is internally consistent but loses distinction — every interactive element does the same gesture. One could be a slide-and-fade, another could be a slide-and-rotate.
- **No focus styles documented.** System font + `:focus-visible` rings aren't called out — keyboard users probably get default browser outlines, which may not pass WCAG 3:1 against the pale gray backgrounds.
- **Shader continuously runs.** No `prefers-reduced-motion` toggle in the spec — accessibility miss. The four-shader stack is also a real GPU cost on integrated graphics.
- **Three sections then nothing.** No services list, no team, no contact section, no footer. For a studio promising Q1 2026 availability, the absence of a contact form/email is a leak — the only CTA is "Book a strategy call" which presumably opens Cal.com.
- **Card 1 description has a typo-adjacent dash.** "Winner of Site of the Month 2025 - an interactive 3D showcase" uses a hyphen where an em dash or colon belongs.
- **Two CTAs with text-roll inside the same hero CTA row.** When the orange button and partner badge both invite hover, the text-roll vocabulary loses uniqueness — it stops being "the CTA gesture."

## Steal-list (8 patterns to extract)

1. **`shaders/react` hero recipe** — Swirl + ChromaFlow + FlutedGlass + FilmGrain layered with low `speed: 0.15`, 5% grain. Portable atmosphere.
2. **Text-roll button** (`overflow-hidden h-[20px]` + duplicated text + `group-hover:-translate-y-1/2`).
3. **Hover-expanding pill on card** (`h-9 w-9` → `w-[148-168px]`, text opacity delayed).
4. **Booking-window microcopy + live timezone clock** in nav status row.
5. **Numbered badge + bordered pill label** section opener.
6. **Asymmetric `grid-cols-[26%_1fr_48%]` with self-end / self-start mixing.**
7. **Three-tone neutral elevation** with white as the lift, not the base.
8. **System-font-as-statement** when the batch context defaults to a loaded serif.

## Open questions

- How does the shader stack perform on integrated GPUs and Safari iOS? Frame budget unstated.
- Does the live clock have an SSR fallback, or does it flash 00:00 on first paint?
- What does the "Projects" route actually navigate to — is this part of a larger Webflow site, or is the studio routing-less?
- Why is the orange `#F26522` slightly different from the shader's `#ff5f03`? Intentional warmth contrast or oversight?
- Does keyboard tab order include the hover-pill CTAs, or are they orphaned (only reachable by mouse)?
- The partner badge with starburst SVG — is this a real industry certification or a designed-on signal? If real, it should link out.
- Should the `liquid-glass` classes be deleted from `index.css` or retained for future use? Either fix the restraint argument.
- For studios using a one-page-no-footer pattern: where does GDPR/privacy/imprint live? Common European studio liability.
