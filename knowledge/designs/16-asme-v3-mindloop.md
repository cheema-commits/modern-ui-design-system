# Design 16 — Asme (v3, "Know it then all" — full multi-section)

**Source brief:** `knowledge/designs/_staging/16-asme-v3-mindloop.md`
**Captured:** 2026-05-29
**Batch position:** 16 of 56
**Category:** Brand / studio landing, dark-mode multi-section editorial
**Related siblings:** #06 Asme v1 (HLS Mux + collapsing email form), #09 Asme v2 (CloudFront fade-loop + 3-pill stack). Third and most ambitious page from the same brand.
**One-line essence:** The Asme brand stretched from a single-screen waitlist into a five-section editorial, where the same hero pill-stack opens onto Velorah-style gray-italic emphasis paragraphs, a featured video card, an Innovation × Vision split, and a two-card services bento — all over the same liquid-glass + Instrument Serif language.

---

## First impression

This is the Asme brand finally given **room to breathe past the fold**. v1 and v2 both committed to one screen — a video, a serif headline, and an email pill — then ended. v3 keeps that exact hero (with a one-word headline swap, "Know it then all" instead of "Built for the curious"), then unfurls into four additional sections that together turn Asme from a waitlist into a *studio*. The expansion follows a clear rhythm: **hero → about → featured video → philosophy split → services bento**, each section breathing on the same `bg-black` canvas, each pulling from the same pill-stack vocabulary.

The most striking craft choice is **how the brand voice carries across all five sections without ever raising its volume**. Sections 2 and 4 use Instrument Serif italic + `text-white/40` to soften portions of their headlines — semantically present, visually quieted — which is the *dark-mode polarity* of Velorah's gray-italic-on-dark emphasis trick, but more deeply integrated (the muted phrase isn't a decorative aside, it's a structural part of the headline). And Section 5 directly **reuses the Velorah #05 hero video file** as one of two service cards, the smoking-gun evidence that this batch shares a video asset library across what otherwise look like unrelated brands.

Where v1 and v2 felt like single-frame poems, v3 feels like a magazine issue. Same materials, longer composition.

---

## Layout & composition

**Overall shell:** `bg-black` page, no light mode. Five top-level sections rendered as separate components (`Index.tsx` for hero, then `AboutSection.tsx`, `FeaturedVideoSection.tsx`, `PhilosophySection.tsx`, `ServicesSection.tsx`).

**Section rhythm (vertical):**

| Section | Padding | Max-width | Density |
|---|---|---|---|
| 1 — Hero | `min-h-screen` | none (full bleed) | Sparse |
| 2 — About | `pt-32 md:pt-44 pb-10 md:pb-14` | (implicit container) | Sparse |
| 3 — Featured Video | `pt-6 md:pt-10 pb-20 md:pb-32` | `max-w-6xl` | Medium (video + overlay card) |
| 4 — Philosophy | `py-28 md:py-40` | `max-w-6xl` | Medium (2-col split) |
| 5 — Services | `py-28 md:py-40` | `max-w-6xl` | Dense (2-card bento) |

The padding pattern is deliberate: tight `pt-6` between About and Featured Video (so the heading reads *into* the video) versus generous `py-28/40` everywhere else. The About section bottom-pads less than its top (`pt-44 → pb-14`) to push the video upward into its proximity. **Sections breathe asymmetrically**, with intentional couplings (About+Featured Video as a pair, Philosophy+Services as a pair).

**Hero composition (identical to #09 Asme v2 with minor edits):**
- Full-viewport `min-h-screen overflow-hidden relative flex flex-col`
- Background video `absolute inset-0 w-full h-full object-cover object-bottom`, custom JS fade-loop (same recipe as v2 — see Motion)
- Nav pill at `relative z-20 px-6 py-6` — liquid-glass `rounded-full` with `max-w-5xl mx-auto`
- Hero content at `relative z-10 flex-1 flex flex-col items-center justify-center -translate-y-[20%]` — the same hero-pulled-above-center trick as v2
- Social icons footer at `relative z-10 flex justify-center gap-4 pb-12` — Instagram, Twitter, Globe in three glass pills
- **The pull-up `-translate-y-[20%]` is held identical to v2** — the entire hero composition is a v2 copy

**Featured Video section (Section 3):**
- `max-w-6xl` container, single `rounded-3xl overflow-hidden aspect-video` video card
- **Bottom overlay** — `absolute bottom-0 left-0 right-0 p-6 md:p-10`, flex row desktop / column mobile
- Left of overlay: liquid-glass `rounded-2xl p-6 md:p-8 max-w-md` card with label + body copy
- Right of overlay: "Explore more" glass pill button
- Gradient overlay on video: `bg-gradient-to-t from-black/60 via-transparent to-transparent` — this is the **video-with-bottom-glass-card pattern** that recurs across the batch (Vex Ventures #08, NHM #13, MicroVisuals #14 all touch versions of it)

**Philosophy section (Section 4):**
- Two-column grid `grid-cols-1 md:grid-cols-2 gap-8 md:gap-12`
- Left: video in `rounded-3xl overflow-hidden aspect-[4/3]` — note the `4/3` not `16/9`, a more vertical proportion that *occupies* its column rather than spreading wide
- Right: two text blocks separated by a `w-full h-px bg-white/10` hairline divider — the divider is the only horizontal line in the page, and it does the work of a magazine column rule
- **Heading is full-width above the grid** at `text-5xl md:text-7xl lg:text-8xl` — sits on top of the split, anchors both columns to the same headline

**Services section (Section 5):**
- Header row: `flex between` "What we do" headline (left) + "Our services" label (right, hidden mobile)
- Two-card grid `grid-cols-1 md:grid-cols-2 gap-6 md:gap-8`
- Each card: liquid-glass `rounded-3xl overflow-hidden` with a `group` class
- Card video area: `aspect-video object-cover` with `group-hover:scale-105 transition-transform duration-700`
- Card body: `p-6 md:p-8`, tag label + ArrowUpRight icon in a glass-pill circle + title + description
- Cards stagger their entrance by `0.15s`

**Radial gradient overlays** (the "felt depth" trick):
- About section: `bg-[radial-gradient(ellipse_at_top,_rgba(255,255,255,0.03)_0%,_transparent_70%)]`
- Services section: `bg-[radial-gradient(ellipse_at_center,_rgba(255,255,255,0.02)_0%,_transparent_60%)]`

These are extremely subtle — 2–3% white at center, transparent at edge. On `bg-black` they're nearly invisible but **felt** as a soft luminance that prevents the long page from reading as a uniform void. Same principle as foundations' "grain overlay on dark mode" — analog warmth without committing to color. The fact that they're at *top* of the About section (right under the hero video) and at *center* of the Services section (last section before footer) suggests deliberate placement to anchor sections that could otherwise feel anchorless on pure black.

**Layout grade:** Disciplined. The transition from one-screen brand poem to five-section editorial is unusually clean — the brand vocabulary scales without breaking. Most multi-section dark-mode sites lose the spell by section 3 (the third section tends to be where templates show their seams). v3's third section, Featured Video, is in fact the *strongest* section after the hero — the bottom-overlay glass card pattern is exactly what the page needs at that moment.

---

## Typography

| Role | Face | Size | Weight | Notes |
|---|---|---|---|---|
| Hero headline | Instrument Serif | `text-7xl md:text-8xl lg:text-9xl` | regular | `tracking-tight whitespace-nowrap`; `<em>` on "all" |
| About headline | Instrument Serif (mixed) | `text-4xl md:text-6xl lg:text-7xl` | regular | Two-tone: regular white + italic `text-white/40` |
| Featured Video label | (system sans) | `text-xs` | regular | `tracking-widest uppercase`, `text-white/50` |
| Featured Video body | (system sans) | `text-sm md:text-base` | regular | `leading-relaxed`, white |
| Philosophy headline | Instrument Serif (mixed) | `text-5xl md:text-7xl lg:text-8xl` | regular | "Innovation × Vision" — × in italic `text-white/40` |
| Philosophy labels | (system sans) | `text-xs` | regular | `tracking-widest uppercase`, `text-white/40` |
| Philosophy body | (system sans) | `text-base md:text-lg` | regular | `leading-relaxed`, `text-white/70` |
| Services headline | (system sans?) | `text-3xl md:text-5xl` | regular | `tracking-tight`, white |
| Services right-label | (system sans) | `text-sm` | regular | `text-white/40` |
| Services card tag | (system sans) | `text-xs` | regular | `tracking-widest uppercase`, `text-white/40` |
| Services card title | (system sans) | `text-xl md:text-2xl` | regular | `tracking-tight`, white |
| Services card desc | (system sans) | `text-sm` | regular | `leading-relaxed`, `text-white/50` |
| Nav links | (system sans) | `text-sm` | medium | `text-white/80 hover:text-white` |

**The two-tone headline trick (Sections 2 and 4):**

Section 2's heading literally reads: *"Pioneering ideas for / minds that create, build, and inspire."* — but the brief specifies:
- "Pioneering then ideas" is Instrument Serif italic + `text-white/60`
- A line break (hidden on mobile)
- "minds that then create, build, and inspire." is Instrument Serif italic + `text-white/60`

Re-reading the brief carefully, the construction appears to be a **regular-white spine + italic-muted modifiers** woven into a single sentence. The visual result: the italicized + dimmed portions read as **soft architecture supporting the main word**, exactly like Velorah's "_dreams_ RISE _through the silence._" pattern but with a wider muted region.

Section 4's heading is the cleanest case: **"Innovation × Vision"** with the × (multiplication sign) in italic `text-white/40`. This is a **brand-equation pattern** — the × isn't punctuation, it's content. The italic-muted treatment makes the multiplication sign read as "and these multiply together" without saying so. It's typographically intelligent: an operator quieted to a whisper.

**The Velorah-Asme connection on the gray-italic trick:**
- Velorah (#05, dark-mode original): `<em className="not-italic text-muted-foreground">` — strips italic, keeps gray
- Asme v3 (#16, dark-mode evolution): explicit italic + `text-white/40` — keeps italic, adds gray

These are **inverse refinements of the same idea**. Velorah said "italic is unnecessary, gray is enough." Asme v3 says "italic + gray together pull the phrase further back than gray alone." On Asme's pure-black background with the smaller `text-white/40` (vs Velorah's `66%` lightness muted-foreground), the additional italic adds enough character distinction to keep the muted phrase legible. **Same emphasis-by-quieting principle, calibrated for different backgrounds.**

**Instrument Serif loading:** Same `@import url('https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&display=swap')` as #06 and #09. Both italic (`ital@1`) and regular (`ital@0`) axes are loaded because Section 2 and 4 use both within a single headline.

**Body type:** Default Tailwind sans stack throughout (system-ui). No mono accent, no second display face. **One serif moment per section** — and the serif's *italic* variant is the consistent fingerprint across all four sections that use display type.

**No `text-9xl` outside the hero** — the hero is the only place that uses the page's biggest size. About, Philosophy, and Services scale down progressively. Foundations' "hierarchy through scale" applied across sections, not just within them.

---

## Color

**Palette — strictly white-on-black with opacity layering:**

| Token | Value | Use |
|---|---|---|
| Page background | `#000` (`bg-black`) | All five sections |
| Text high | `#fff` (`text-white`) | Hero headline, nav logo, Section 5 card titles |
| Text 80 | `rgba(255,255,255,0.8)` | Nav links, social icons |
| Text 70 | `rgba(255,255,255,0.7)` | Section 4 body paragraphs |
| Text 60 | `rgba(255,255,255,0.6)` | Section 2 muted headline portions |
| Text 50 | `rgba(255,255,255,0.5)` | Section 5 card descriptions, Section 3 label |
| Text 40 | `rgba(255,255,255,0.4)` | Section labels, Section 4 muted spans, Section 5 right-label and tags |
| Text 10 (border) | `rgba(255,255,255,0.1)` | Section 4 hairline divider |
| Radial gradient subtle | `rgba(255,255,255,0.03)` and `rgba(255,255,255,0.02)` | Section 2 and 5 background ellipses |
| Glass surface | `rgba(255,255,255,0.01)` | Every `.liquid-glass` element |
| Glass hover | `rgba(255,255,255,0.05)` | Glass pill hover state |
| Submit button solid | `#fff` | Hero email submit circle |
| Submit icon | `#000` | ArrowRight inside the white circle |
| Video gradient overlay | `from-black/60 via-transparent to-transparent` | Section 3 bottom overlay |
| Card video overlay | `from-black/40 to-transparent` | Section 5 card video bottom fade |

**No accent hue. Anywhere. Across all five sections.** The Asme brand commits harder to monochrome-plus-no-accent than even v2 — and v2 was already strict. The page operates on **a single opacity ramp from `0.01` (glass surface) to `1.0` (text high)** with semantic associations:
- 0.4 = "structural metadata" (labels, captions, muted headline portions)
- 0.5–0.6 = "secondary copy" (descriptions, soft headline portions)
- 0.7–0.8 = "supporting copy" (body paragraphs)
- 1.0 = "primary surface" (headlines, button text, submit button)

This is **monochrome discipline at the level of a typography system**. The opacity ladder *is* the type hierarchy. Foundations' "color is a hierarchy tool stronger than size" applied to opacity-on-black.

**Three radial gradients** (Section 2 top, Section 5 center, plus the gradient-to-top video overlays in Section 3 and Section 5 card hover scales) are the **only non-flat color moments in the entire palette**. They're so subtle (`0.02` and `0.03` alpha at center) that they only register as "the page isn't quite uniform." Premium move.

**No dark-mode toggle.** This page exists only in dark. Inverting would destroy the entire mood (glass surfaces don't read on flat white, italic muted text loses its quieting effect, video gradient overlays become muddy).

---

## Motion

**The hero fade-loop (identical to #09 Asme v2):**
- 500ms requestAnimationFrame-based fade-in on `canplay`
- 500ms fade-out when `timeUpdate` reports remaining time `<= 0.55s`
- On `ended`: opacity → 0, 100ms `setTimeout`, then `currentTime = 0`, `play()`, fade back to 1
- Same exact recipe as v2; same as Aethera #04

This is now confirmed as a **batch-standard "useVideoFadeLoop" pattern** appearing in at least three designs (#04, #09, #16) — extract as a reusable hook.

**Section entrances (framer-motion `useInView` + `whileInView` patterns):**

| Section | Element | From | To | Duration | Delay |
|---|---|---|---|---|---|
| 2 About | "About Us" label | `opacity 0, y: 20` | `opacity 1, y: 0` | 0.6s | 0 |
| 2 About | Heading | `opacity 0, y: 40` | `opacity 1, y: 0` | 0.8s | 0.1s |
| 3 Featured Video | Video card | `opacity 0, y: 60` | `opacity 1, y: 0` | 0.9s | 0 |
| 4 Philosophy | Heading | `opacity 0, y: 40` | `opacity 1, y: 0` | 0.8s | 0 |
| 4 Philosophy | Video (left) | `opacity 0, x: -40` | `opacity 1, x: 0` | (default ~0.6s) | 0 |
| 4 Philosophy | Text (right) | `opacity 0, x: 40` | `opacity 1, x: 0` | (default ~0.6s) | 0 |
| 5 Services | Header row | `opacity 0, y: 30` | `opacity 1, y: 0` | 0.7s | 0 |
| 5 Services | Cards | `opacity 0, y: 50` | `opacity 1, y: 0` | 0.8s | staggered 0.15s |

**The Section 4 mixed-axis entrance** is the most distinctive motion moment on the page: left video slides in from `x: -40`, right text slides in from `x: 40`, meeting at the center as they fade up. This is a **classic split-screen reveal** — a directional cue that says "these two are coming together to make this point." Pairs perfectly with the section's content (Innovation × Vision — the × being the operator that joins the two columns).

**The Section 5 card hover:** `group-hover:scale-105 transition-transform duration-700` on the card video, combined with the static glass card body below. The 700ms duration is **deliberately slow** — much slower than a typical button hover (150ms). This signals "the card is alive" rather than "click me now." Same intuition as foundations' "spring physics for things that should feel alive" but achieved with a long ease curve.

**`useInView` with `{ once: true, margin: "-100px" }`** — sections animate in once, 100px before they actually enter the viewport. This gives the animation time to settle by the time the user has fully scrolled to the section, avoiding the "I scrolled past it before the animation finished" problem common with `whileInView` defaults.

**No exit animations, no scroll-driven scrubbing, no kinetic typography.** All motion is *one-shot entrance choreography*. Foundations' rule: motion communicates state, not decoration. Each section's entrance answers "this section just arrived," then the section sits still.

**Reduced-motion fallback** — not mentioned in the brief. This is a gap (same gap as v1 and v2). The Section 4 mixed-axis entrance and the Section 5 card scale-hover are the most motion-sensitive moments and need fallbacks under `prefers-reduced-motion: reduce`.

---

## Interaction patterns

**Liquid-glass surfaces — count across the page:**
1. Nav pill outer container
2. Login button (top right)
3. Email input pill (hero)
4. Manifesto button (hero, below subtitle)
5. Instagram social icon (hero footer)
6. Twitter social icon (hero footer)
7. Globe social icon (hero footer)
8. "Our Approach" card (Section 3 bottom overlay)
9. "Explore more" button (Section 3)
10. ArrowUpRight icon circle on Service Card 1 (Section 5)
11. ArrowUpRight icon circle on Service Card 2 (Section 5)
12. Service Card 1 outer container (Section 5, the whole card is a glass card)
13. Service Card 2 outer container (Section 5)

**Thirteen liquid-glass surfaces across the page.** This is heavy commitment — but the brand identity *is* this material, and v3 maintains the material vocabulary across every section. The 2-card service section in particular — each card being an entire glass surface with a video, a body, *and* a glass-pill icon-circle nested inside — is the most concentrated glass moment on the page.

**The white-circle ArrowRight submit button (hero email pill):** Same `bg-white rounded-full p-3 text-black` recipe as v2 and across the batch. Confirmed as a **brand-pattern** in the playbook.

**ArrowUpRight icon in a glass-pill circle (Section 5 cards):** New pattern not seen in v1/v2 — `liquid-glass rounded-full p-2` containing an ArrowUpRight icon. Signals "this is a link to elsewhere" without underlining the title. The arrow's diagonal direction is **the universal 2026 signal for "external link" or "more here"** — replaced the older underline-and-blue-text convention.

**Hover scale on the Service cards' video areas (`scale-105 duration-700`):** The slow scale is the section's most direct "this is interactive" cue. The glass card body below doesn't scale — only the video — which keeps the typography readable at hover (zooming text feels cheap; zooming media feels considered).

**Hover scale on the "Explore more" button:** `whileHover={{ scale: 1.05 }}, whileTap={{ scale: 0.95 }}` — framer-motion's standard hover/tap recipe. Combined with the slow card-scale hover above, this is **the only place the page uses explicit framer-motion gesture hooks** rather than Tailwind transitions. Suggests "Explore more" is the section's primary CTA, marked motion-richer than its neighbors.

**Nav link interaction:** `text-white/80 hover:text-white` with default `transition-colors` (150ms). Standard editorial dark-mode nav. No underline, no pill highlight.

---

## Information architecture

The page is structured as a **vertical narrative**, not a tabbed app:

1. **Hero (Section 1)** — sets intent: "Know it then all" + email capture + social
2. **About (Section 2)** — manifesto statement, who Asme is for
3. **Featured Video (Section 3)** — show-don't-tell about the work
4. **Philosophy (Section 4)** — Innovation × Vision, the brand thesis split into two text blocks ("Choose your space" / "Shape the future")
5. **Services (Section 5)** — What we do, two service cards (Research & Insight / Design & Execution)

**Reading pattern:** Linear scroll, F-pattern at the section level, modular at the card level (Section 5).

**Nav links (Features / Pricing / About)** appear in the hero but **don't anchor-link to in-page sections**. There's no "About Us" anchor in the hero nav even though Section 2 is literally About Us. The nav links exist for **visual completeness** — they're vestigial from v1/v2 where there was no below-the-fold content for them to link to. This is a missed opportunity in v3 — anchor-linking to the in-page sections would make the nav functional.

**No footer specified in the brief.** The page ends at Section 5. This is an unusual choice for a multi-section page — most editorial sites give the last impression to a footer (newsletter signup, secondary nav, social, legal). Asme v3 either leaves this to a separate component the brief doesn't mention, or the page literally ends abruptly. Either way: gap.

**No header repeat above sections 2–5.** The nav is hero-only. Once scrolled past, the nav disappears (no sticky behavior specified). This is a deliberate "magazine" decision — the reader is committed once they scroll, and the editorial sections speak without nav-as-anchor.

**No table of contents, no section indicator, no scroll-progress bar.** The reader navigates by scroll alone. For a five-section page this is acceptable; for ten sections it would be a usability problem.

---

## Copy & voice

**Section 1 headline:** *"Know it then all"* — with "all" italicized via `<em>`. The phrasing is deliberately strange. Reading it as "Know it, then all" = "first know it, then know everything" — a riff on curiosity and depth. Reading it as "Know it then-all" doesn't parse English-naturally. The strangeness is the point: it's a phrase that resists immediate comprehension and rewards re-reading. **Same headline architecture as v2's "Built for the curious"** — five words, single line, audience-oriented, no claim about the product.

**Section 1 subtitle:** *"Stay updated with the latest news and insights. Subscribe to our newsletter today and never miss out on exciting updates."* — **identical to v2's subtitle**. This is filler boilerplate carried verbatim from v2. Same critique as v2: the headline writes a check the subtitle can't cash. The fact that this exact filler is shared across two distinct designs suggests either template generation or shared neglect.

**Section 2 heading (reconstructed from brief):** *"Pioneering ideas for / minds that create, build, and inspire."* with portions in italic `text-white/40`. The mixed-treatment makes the heading feel **like a thought half-spoken** — a manifesto sketched rather than declared.

**Section 3 label + body:**
- Label: *"Our Approach"* (uppercase, tracked)
- Body: *"We believe in the power of curiosity-driven exploration. Every project starts with a question, and every answer opens a new door to innovation."*

This is the most concrete copy on the page. "Every project starts with a question, and every answer opens a new door" is **the verbal form of the brand thesis**, expressed through the structure of a recursive sentence (question → answer → door → next question implied).

**Section 4 heading:** *"Innovation × Vision"* — with × in italic muted. Reads as **brand-equation**. Same dimensional move as Aethera's "Beyond silence" or Velorah's "Where dreams rise through the silence." — a short phrase that pairs an abstraction with a verb or operator and trusts the reader to fill in the rest.

**Section 4 body (two blocks):**
- Block 1 (label "Choose your space"): *"Every meaningful breakthrough begins at the intersection of disciplined strategy and remarkable creative vision. We operate at that crossroads, turning bold thinking into tangible outcomes that move people and reshape industries."*
- Block 2 (label "Shape the future"): *"We believe that the best work emerges when curiosity meets conviction. Our process is designed to uncover hidden opportunities and translate them into experiences that resonate long after the first impression."*

These are **agency-manifesto paragraphs** — competent, restrained, but generic enough that they could be lifted onto any premium agency site without modification. "Disciplined strategy and remarkable creative vision," "bold thinking," "tangible outcomes," "uncover hidden opportunities" — the entire vocabulary is the agency-deck wordlist. Voice grade: B-. The copy is fine; it's not specific.

**Section 5 services:**
- Card 1: tag "Strategy", title "Research & Insight", description "We dig deep into data, culture, and human behavior to surface the insights that drive meaningful, lasting change."
- Card 2: tag "Craft", title "Design & Execution", description "From concept to launch, we obsess over every detail to deliver experiences that feel effortless and look extraordinary."

**These two cards together define the brand as a strategy+craft consultancy.** Same dual-vocabulary as countless agency sites (insight + execution, strategy + design, research + craft). The Card 2 description's "obsess over every detail" is the cliché flag — every agency claims to obsess; the proof would be in case studies, which the page doesn't show.

**Three best lines verbatim:**
1. *"Every project starts with a question, and every answer opens a new door to innovation."* (Section 3)
2. *"Know it then all"* (Section 1)
3. *"We believe that the best work emerges when curiosity meets conviction."* (Section 4 Block 2)

**Voice grade overall:** B+. The voice is consistent (contemplative, brand-considered, post-hype) across all five sections — that consistency is the win. The weakness is that no section's copy says specifically what Asme *does*. The page reads as a brand expressing a mood, not a service announcing capabilities. For a multi-section editorial, this is a missed opportunity: a "selected work" or "client list" section would turn mood into proof.

---

## Tech signals

- **Stack:** Vite + React + TypeScript + Tailwind CSS + framer-motion + lucide-react. **First Asme variant to use framer-motion** — v1 used framer-motion (`motion/react`), v2 dropped it. v3 brings it back for the multi-section entrance animations.
- **Components:** `Index.tsx` (hero) + four section components (`AboutSection.tsx`, `FeaturedVideoSection.tsx`, `PhilosophySection.tsx`, `ServicesSection.tsx`). Clean separation — each section is its own file.
- **No Tailwind config customization specified.** The brief implies standard Tailwind with the `liquid-glass` class added at `@layer components` in `index.css`. Same `.liquid-glass` recipe as v1/v2 — `rgba(255,255,255,0.01)` bg, `backdrop-filter blur(4px)`, inset box-shadow, `::before` mask-composite gradient border.
- **Video pipeline:** Pure CloudFront MP4 (same `d8j0ntlcm91z4.cloudfront.net` host as Aethera, Velorah, Asme v2, and others in the batch — confirmed shared video infrastructure). **No HLS, no Mux.** v1's Mux pipeline is dropped; v3 follows v2's CloudFront simplicity. The hero uses the custom JS fade-loop; sections 3, 4, and 5 use native `loop autoPlay` for their inline videos.
- **Asset URLs (all from `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`):**
  - Hero: `hf_20260405_074625_a81f018a-956b-43fb-9aee-4d1508e30e6a.mp4`
  - Featured Video: `hf_20260402_054547_9875cfc5-155a-4229-8ec8-b7ba7125cbf8.mp4`
  - Philosophy Section: `hf_20260307_083826_e938b29f-a43a-41ec-a153-3d4730578ab8.mp4`
  - Services Card 1: `hf_20260314_131748_f2ca2a28-fed7-44c8-b9a9-bd9acdd5ec31.mp4` — **identical URL to Velorah #05 hero video**
  - Services Card 2: `hf_20260324_151826_c7218672-6e92-402c-9e45-f1e0f454bdc4.mp4`
- **Fonts:** Instrument Serif via Google Fonts `@import` — same recipe as v1/v2/Velorah/Aethera. Both italic and regular axes loaded.
- **Lucide-react icons used:** Globe (nav + social), ArrowRight (hero submit), Instagram (social), Twitter (social), ArrowUpRight (Section 5 card link icons). Minimal icon vocabulary — five icons total.
- **Accessibility gaps:** No `prefers-reduced-motion` handling for the hero fade-loop or the section entrance animations. No `aria-label` mentioned on the social icons (v2 had them — possible regression). The `text-white/40` and `text-white/50` body text on pure black may fail APCA fluent reading thresholds at the smaller sizes; a contrast audit is needed.

---

## What's reusable

The reusable kernel — patterns to lift verbatim:

1. **The hero pill-stack carried into a multi-section page** — proves that the single-section Asme hero is a *modular* opening, not a single-screen-only pattern. Drop the same hero (translate-y[-20%], glass pill nav, email pill, manifesto button, social footer) at the top of any longer page.

2. **The two-tone Instrument Serif italic + `text-white/40` headline pattern (Sections 2 and 4)** — weave regular-white and italic-muted spans into a single sentence to create soft architectural emphasis. Same idea as Velorah's gray-italic on dark, but more deeply integrated as a structural element rather than a decorative aside. **Single most reusable typographic pattern in this design.**

3. **The brand-equation construction (`Innovation × Vision`)** — use a typographic operator (×, +, →) as the connector between two concepts, set the operator in italic-muted to signal "this is a conjunction, not the content." Generalizes to "Brand × Customer," "Strategy + Execution," "Question → Answer" etc.

4. **The mixed-axis split entrance (Section 4 left x: -40, right x: 40)** — left video slides in from negative x, right text slides in from positive x, meeting in the middle. Classic split-screen reveal, but executed with restraint (40px translate, no overshoot). Drop-in for any two-column section that pairs media + copy.

5. **Subtle radial gradient overlays at 2–3% white alpha** — `bg-[radial-gradient(ellipse_at_top,_rgba(255,255,255,0.03)_0%,_transparent_70%)]`. Invisible but felt depth on dark mode. Place at top of section if the section opens, at center if the section is the page's anchor. Same principle as foundations' "grain overlay on dark mode."

6. **The video card with bottom-overlay glass card pattern (Section 3)** — `aspect-video` rounded video + `bg-gradient-to-t from-black/60 via-transparent to-transparent` overlay + `absolute bottom-0 left-0 right-0 p-6 md:p-10` flex row containing a liquid-glass card on the left and a glass pill CTA on the right. Recurring across the batch (Vex Ventures, NHM, MicroVisuals all touch versions).

7. **The two-card services bento with group-hover video scale** — `liquid-glass rounded-3xl overflow-hidden group` containers, `aspect-video` video on top, `p-6 md:p-8` body below, `group-hover:scale-105 transition-transform duration-700` on the video only. The slow 700ms scale duration is the move — fast enough to feel responsive, slow enough to feel premium.

8. **The ArrowUpRight-in-glass-pill-circle as "see more" icon** — `liquid-glass rounded-full p-2` containing a small ArrowUpRight. The diagonal arrow is the 2026 universal signal for "more detail / external link" without underlining text. Reusable on any card-grid where titles need to read as links without underlines.

9. **The opacity ladder as the type hierarchy** — `text-white` (primary), `text-white/80` (nav), `text-white/70` (body), `text-white/60` (soft body), `text-white/50` (descriptions), `text-white/40` (metadata, muted accents). Six tiers of white-on-black, semantically associated with copy roles. Reusable as a tokenized scale on any monochrome-discipline site.

10. **The `useInView { once: true, margin: "-100px" }` pre-trigger** — start animations 100px before the section enters the viewport, so the animation has settled by the time the user is reading. Better than `whileInView` defaults for content-heavy sections.

---

## What's NOT working

1. **The subtitle in Section 1 is verbatim filler from v2.** "Stay updated with the latest news and insights. Subscribe to our newsletter today and never miss out on exciting updates." appeared in v2 and is recycled here. This is the weakest copy on the page and the most jarring carryover — v3's other four sections have considered (if generic) copy; the subtitle reads as un-edited from a template.

2. **No footer specified.** A multi-section page that ends at the services bento with no footer feels truncated. Either the brief is incomplete or the page genuinely ends — both are problems. A footer with newsletter, social, and minimal nav would discharge the editorial promise.

3. **Nav links don't anchor to in-page sections.** Features / Pricing / About all appear in the hero nav, but Section 2 *is* the About section, and there's no in-page anchoring. Trivially fixed by `href="#about"` etc., but as-written the nav is decorative.

4. **No sticky nav for the longer page.** Once the user scrolls past the hero, the nav disappears. For a five-section page this is unusual — most editorial sites give a sticky nav (often transparent-to-solid on scroll). Either a deliberate choice (commit to the magazine feel; once you're in, you're in) or an oversight.

5. **The Section 4 Block 1 + Block 2 copy is generic-agency.** "Disciplined strategy and remarkable creative vision," "bold thinking," "uncover hidden opportunities," "experiences that resonate long after the first impression" — this is the agency-deck wordlist. Voice is consistent with v1/v2's contemplative register, but the *specificity* is missing.

6. **The Services section needs case-study proof.** Two service cards with descriptions, no examples of work. For an agency page, this is the single biggest gap — visitors will scroll looking for "show me what you've made," find none, and bounce.

7. **No `prefers-reduced-motion` handling anywhere in the brief.** Same gap as v1 and v2. The hero fade-loop, the section entrance choreography, and the Section 5 card hover-scale all need reduced-motion fallbacks.

8. **Contrast audit needed for `text-white/40` and `text-white/50` body text.** On pure `bg-black` at the smaller `text-xs` and `text-sm` sizes, these may fail APCA fluent reading thresholds. The hierarchy works visually, but accessibility is unverified.

9. **The Section 5 video reuses Velorah's hero video file directly.** This is either deliberate asset library sharing across a generative-design pipeline, or a copy-paste oversight. For a *brand* page, reusing a competitor's (or sibling's) hero asset as a service-card video is a craft-tier red flag — the asset has prior meaning attached to a different brand identity.

10. **The hero is a v2 copy with one-word headline swap.** "Know it then all" vs "Built for the curious" — the *entire* hero (translate-y[-20%], pill stack, social footer, fade-loop, manifesto button) is identical to v2 with just the headline string changed. This is efficiency, but it's also recycle. A multi-section page deserves a hero tuned to its surroundings, not a verbatim copy of a single-page sibling.

---

## Steal-list for future builds

- **Multi-section editorial recipe (dark mode):** Hero (pill-stack) → About (two-tone serif headline) → Featured Video (video + bottom-overlay glass card) → Philosophy (mixed-axis split) → Services (two-card bento). Each section breathes on `bg-black`, each pulls from the same glass + Instrument Serif vocabulary.
- **Two-tone Instrument Serif italic + `text-white/40` headline** — weave regular-white and italic-muted spans into a single sentence. Most reusable craft move on the page.
- **Brand-equation × pattern** — `Concept × Concept` with the × in italic muted. Generalizes to typographic operators as content-bearing punctuation.
- **Mixed-axis split entrance** — left video x: -40, right text x: 40, both fade-up. Pair with two-column content for split-screen reveal.
- **Subtle radial gradients at 2–3% white** — invisible-but-felt depth on dark mode. Place at top of opening sections, at center of anchor sections.
- **Video card + bottom-overlay glass card** — `bg-gradient-to-t from-black/60` + `absolute bottom-0` glass card. Best pattern for "show the work + caption it" sections.
- **Two-card services bento + slow `group-hover:scale-105 duration-700`** — fast enough to feel responsive, slow enough to feel premium. Each card is a glass surface with video-on-top and body-below.
- **ArrowUpRight in glass-pill-circle** — the universal 2026 signal for "more here" without underlining.
- **`useInView { once: true, margin: "-100px" }`** — pre-trigger entrance animations 100px before viewport entry so they've settled when the user is reading.
- **Opacity ladder as type hierarchy** — six tiers of white-on-black (`100/80/70/60/50/40`), semantically associated with copy roles.

---

## Open questions

1. **Is the Velorah hero video asset reuse deliberate or an oversight?** The same file `hf_20260314_131748_f2ca2a28-fed7-44c8-b9a9-bd9acdd5ec31.mp4` is Velorah's hero AND Asme v3 Service Card 1. If deliberate: confirmed shared video library, brand identity matters less than the visual asset. If oversight: a generative pipeline copy-pasted between briefs without disambiguation.

2. **Why are there three Asme variants (#06, #09, #16) with completely different page scopes but the same brand?** v1 = single-section AI-app hero with HLS Mux. v2 = single-section waitlist with CloudFront fade-loop. v3 = five-section editorial with framer-motion entrance choreography. **Is this an A/B test of page scope, an evolution from MVP to launch, or three separate teams pitching the same brand?**

3. **Where does the page end?** No footer in the brief. Does the page literally stop at Section 5, or is a footer assumed but unspecified?

4. **Does the nav stay visible past the hero?** No sticky behavior specified, so the answer appears to be no — but for a five-section page that's an unusual UX choice. Deliberate magazine-style or oversight?

5. **What do the nav links actually link to?** Features / Pricing / About — none anchor to in-page sections in the brief. Live links to other pages? Anchor links to be added? Decorative placeholders?

6. **Why is the same v2 subtitle ("Stay updated with the latest news...") carried verbatim?** Brand voice consistency or un-edited template artifact?

7. **What's the Manifesto button's destination?** Same open question as v2 — modal, separate page, anchor to a manifesto section that doesn't exist on the page?

8. **Why is framer-motion brought back in v3 after being dropped in v2?** v1 had it (for the typewriter and the AnimatePresence form swap), v2 dropped it (custom JS only), v3 brings it back (for `useInView` + `whileInView`). Is this a learning loop within a single team, or different teams making different tech bets?

---

## Cross-design notes

**Confirmed: Asme is a 3-variant family in the batch.**
- #06 Asme v1 — single-screen, HLS Mux, collapsing email form, typewriter placeholder, "A new way to think and create with computers" (AI-app positioning)
- #09 Asme v2 — single-screen, CloudFront + custom JS fade-loop, 3-pill stack, "Built for the curious" (waitlist positioning)
- #16 Asme v3 — five-section editorial, CloudFront everywhere, framer-motion entrance choreography, "Know it then all" (studio positioning)

The three variants share: brand name "Asme," Globe icon wordmark, glass pill nav structure (Features / Pricing / About + Sign Up / Login), Instrument Serif as the sole display face, monochrome white-on-black + liquid-glass discipline. They diverge on: page scope (1 vs 1 vs 5 sections), video tech (Mux vs CloudFront), motion library (framer-motion / none / framer-motion), positioning (AI app / waitlist / studio).

**Confirmed: Asme v3 Service Card 1 directly reuses Velorah #05's hero video file** — `hf_20260314_131748_f2ca2a28-fed7-44c8-b9a9-bd9acdd5ec31.mp4`. This is the **first hard-confirmed cross-brand asset reuse** in the batch. Implications:
- The CloudFront bucket `user_38xzZboKViGWJOttwIXH07lWA1P` is a **shared video library**, not a brand-specific asset store.
- Multiple briefs in the batch likely cross-reuse the same video files (next analyzer wave should grep all video URLs against the corpus).
- The brand identity Velorah/Asme/Aethera/etc. is decorative; the asset infrastructure is unified.
- This is consistent with the earlier hypothesis that these designs are generated by an AI design tool with a shared asset pool, not authored by independent studios.

**The "gray-italic emphasis" pattern is now confirmed as a batch dialect**, with three variants:
- Aethera #04 (light mode original): italic gray phrases in serif headline
- Velorah #05 (dark mode inversion): `<em className="not-italic text-muted-foreground">` — strips italic, keeps gray
- Asme v3 #16 (dark mode evolution): italic + `text-white/40` — keeps both, weaves into structural headline

All three are emphasis-by-quieting (the figure-ground inversion of conventional bold-or-italic emphasis), tuned for their respective backgrounds.

**The hero pill-stack (translate-y[-20%] composition) is now a batch pattern**, appearing in #09 and #16 essentially verbatim. Should be promoted to the playbook as a reusable hero-recipe.

**framer-motion's `useInView` + `whileInView` is becoming the default for multi-section dark-mode editorial entrance animations** in this batch (appears in NHM #13, MicroVisuals #14 in parallax form, and now Asme v3 #16). Different from the CSS-keyframe fade-rise pattern that single-section designs (#04 Aethera, #05 Velorah) use — the batch is **stratified by page scope**: single-section sites use CSS keyframes; multi-section sites use framer-motion `useInView`.
