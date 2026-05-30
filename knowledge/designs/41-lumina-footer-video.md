# Design #41 — LUMINA (Footer Over Full-Page Background Video)

**Batch position:** 41 of 55
**Component scope:** Single-page composition — fullbleed background video + immersive liquid-glass footer floating at the bottom of `min-h-[115vh]`
**Stack:** React + Tailwind CSS v4 + `motion/react` + `lucide-react`
**Typography:** Helvetica Regular only, loaded from `onlinewebfonts.com` (same source as RIVR #24)
**Brand mark:** Custom 256×256 SVG path — 4 quadrant-arches inscribed in the corners
**Video source:** CloudFront URL (`d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/...mp4`) — confirms motionsites batch lineage
**The point:** A footer that *is* the destination of the page. The hero (115vh of moving video) exists to make the footer feel earned when you finally scroll to it.

---

## First impression

The first thing the eye decodes is not the brand, not the copy, not the layout — it is the slow, looping CloudFront video filling the entire viewport. There is no hero card, no headline overlay framed against the moving frames, no "Watch the demo" pill — just an unobstructed, ambient `object-cover` plane behind everything. The page reads, for the first 60–80% of its scroll, like an undecorated cinema. Then `mt-32 md:mt-64` happens, and a single `rounded-3xl` liquid-glass slab fades in from below — `initial={{ opacity: 0, y: 40 }}` over 1 second with a 0.4-second delay — and the page reveals what it has been holding back: an editorial footer with three navigation columns, a 4-quadrant logo, and a curator credit. The footer doesn't decorate the video. The video decorates the wait until the footer arrives.

The second impression is the **inversion of the Kresna #32 paradigm**. Kresna put a video *inside* a card (left tile, card-bg ambient loop). Lumina puts the video *behind everything* (page-bg, full-bleed, fixed). Same primitive — autoplay/muted/loop/playsinline ambient mp4 — completely different layout grammar. Kresna's video is a tile within a composition. Lumina's video *is* the composition; everything else is content laid over it.

The third impression is the **footer's confidence**. `mt-32 md:mt-64` (128px mobile, 256px desktop) before the footer card means the footer doesn't compete with the video for primary attention. It arrives as the page's signature, not its centerpiece. Combined with `min-h-[115vh]` — the page is 15% taller than the viewport — the visitor must scroll a small but deliberate distance before the footer appears. This is the **scroll-to-reveal pattern**: the video earns the trust, the scroll earns the discovery, the footer rewards both.

Beyond those three: the 4-quadrant arch logo at 24×24px in the lockup (next to the LUMINA wordmark) is one of the more distinctive geometric primitives in the batch — neither initials nor abstract shape, but a literal inscribed-arch motif that reads like a compass rose drawn on a 256×256 grid. The five social icons including `Music2` quietly broadcast that Lumina is not just a publication — it has audio.

---

## Layout

The composition is two layers stacked on a single `<main>`:

**The video plane** sits at `fixed inset-0 w-full h-full object-cover z-[0]`. `fixed` is the load-bearing choice — not `absolute`. As the visitor scrolls the 115vh page, the video stays pinned to the viewport while the content scrolls over it. This is the standard cinematic technique: scroll the foreground, hold the background. The combination of `fixed inset-0`, `object-cover`, and `z-[0]` is a four-line recipe for the entire "video-behind-everything" pattern. The video carries `autoplay loop muted playsinline` — the canonical quartet of attributes for ambient hero video, required by every modern browser's autoplay policy.

**The content wrapper** is a `max-w-7xl` (`1280px`) container at `z-10`, holding (a) an upper CTA placeholder which the brief leaves implementation-open, and (b) the footer at the bottom. The wrapper uses flex column with the footer pushed down via `mt-32 md:mt-64`. The asymmetric mobile-to-desktop ramp (128px → 256px) is unusual — most spacing scales double exactly (e.g., `mt-16 md:mt-32`), but 32→64 is a 2× ramp at unusually generous magnitudes. The decision lets the desktop layout breathe two full Tailwind-spacing units before the footer arrives, while still keeping mobile readable.

**The page itself** is `relative w-full min-h-[115vh] overflow-x-hidden flex flex-col items-center font-sans selection:bg-white/20 selection:text-white`. Three details here:
1. `min-h-[115vh]` forces 15% additional scroll past the viewport. Not so much that the visitor feels lost, but enough that scrolling is a discovery action rather than a scan.
2. `overflow-x-hidden` (not `overflow-hidden`) — vertical scroll is wanted, horizontal is killed. This is the right pattern for a page that uses absolutely-fixed elements behind a scrolling foreground.
3. `selection:bg-white/20 selection:text-white` — when a visitor selects text on the page, the selection highlight is a 20%-opacity white with white text. This is a small but expensive-feeling detail. Most sites inherit the OS-default blue selection. Overriding to a tinted glass highlight tells the visitor "this site has been considered down to text selection."

**The footer** is `liquid-glass w-full rounded-3xl p-6 md:p-10 text-white/70`. The `rounded-3xl` (24px radius) is the standard premium-card radius, neither too restrained (16px feels like a default) nor too generous (32px+ feels like a chip). Padding ramps from 24px mobile to 40px desktop — this is the responsive padding curve most premium SaaS uses for primary content cards.

Inside the footer, the structure is a two-zone stack:

**Top grid** — 12-column on desktop, single-column on mobile (`grid-cols-1 md:grid-cols-12 gap-10 md:gap-12 mb-10`).
- `md:col-span-5` for the brand block (logo + wordmark + description)
- `md:col-span-7` for the link section, which itself becomes a 3-column subgrid

The 5/7 split is a deliberate departure from the typical 4/8 or 6/6 footer pattern. It gives brand content 41.7% of the width — more than a quarter (which would feel cramped) but less than half (which would feel competitive with the nav). It's the same editorial 5/7 split a magazine uses for hero text + image, applied to brand + sitemap.

**Bottom bar** — `pt-6 border-t border-white/10 flex flex-col md:flex-row items-center justify-between gap-6 md:gap-4`. The 10%-opacity white border is the visual seam separating "primary footer content" from "legal/social footer content." On mobile the bar stacks vertically with 24px gap; on desktop it spreads with `justify-between`. The two sides are the curator credit (left) and the social-icon row with label (right).

The internal link grid uses `text-xs space-y-2` for the link lists — tight vertical rhythm (8px between items) at 12px font size. This is appropriately quiet for footer navigation, where the visitor is scanning rather than reading.

---

## Typography

**Single typeface: Helvetica Regular.** Loaded via `@font-face` from the onlinewebfonts.com CDN with the legacy fallback chain (`eot → eot?#iefix → woff2 → woff → ttf → svg`). This is the same loading strategy as RIVR #24 — a deliberate "no-design design" signal that aligns Lumina with a Swiss-neutrality lineage rather than a geometric-sans (Geist) or humanist (Söhne) lineage.

The discipline is single-family across every typographic surface:
- **Logo wordmark "LUMINA"**: `text-xl font-medium` (20px / 500) — the only `font-medium` weight in the entire footer
- **Body description "Lumina provides premium clarity..."**: `text-sm leading-relaxed max-w-sm` (14px / 1.625 leading / clamped to ~384px width)
- **Column headers "Discover", "The Mission", "Concierge"**: `text-sm uppercase tracking-wider text-white font-medium mb-4` — 14px caps with wider tracking (`+0.05em` in Tailwind), 500 weight
- **Link items**: `text-xs space-y-2 hover:text-white transition-colors` — 12px regular
- **Curator credit "Curated by @GotInGeorgiG"**: `text-[10px] uppercase tracking-widest opacity-50` — 10px caps with `tracking-widest` (`+0.1em`), at 50% opacity
- **Social label "Join the Journey:"**: same `text-[10px] uppercase tracking-widest opacity-50`

The 10px-caps treatment for the bottom bar is a fingerprint detail. At 10px, regular case is hard to read, but uppercase with `tracking-widest` becomes a legible label, almost a small-caps substitute. Foundations typography guidance recommends `+0.05em to +0.1em` for all-caps; `tracking-widest` is `+0.1em`, the upper end of the recommendation. The 50% opacity demotes the line typographically without removing it — it reads as a quiet credit signature, exactly what curator attribution should feel like.

Notice the **weight discipline**: only two weights total are used (regular 400, medium 500). The medium is reserved for the wordmark, the column headers, and any place that needs to read as "label rather than body." Everything else is regular. This honors the foundations rule that *most sites use two weights total* — and lands closer to Helvetica's classical usage, where additional weights tend to read as "wrong Helvetica."

**The size cascade is unusually compressed**: 20 → 14 → 14 → 12 → 10. The ratio between adjacent steps stays around 0.7–0.85, well under the typical 1.125–1.25 modular scale. A compressed scale is appropriate here because the footer doesn't need editorial impact — it needs hierarchy via type style (caps, weight, color) more than type size.

---

## Color

The system is essentially **opacity-driven white on video**. There is no brand hue in the static palette. The video provides chromatic interest; the footer reads as a glass surface laid over it. Every text and UI color is white with an opacity multiplier.

The white-opacity ramp:
- `text-white` (100%) — logo wordmark, column headers
- `text-white/70` (70%) — default footer body color (set on the root `<footer>`)
- `text-white/100` on hover for links (transitions from inherited 70% → 100%)
- `border-white/10` (10%) — bottom-bar separator
- `opacity-70 hover:opacity-100` (70% → 100%) — social icon default and hover states
- `opacity-50` — curator credit, social section label
- `selection:bg-white/20` (20%) — text selection background
- `selection:text-white` (100%) — text inside a selection

That's a **6-stop opacity ramp on a single ink (white)**: 0.1 / 0.2 / 0.5 / 0.7 / 0.7→1.0 / 1.0. Functionally identical to RIVR #24's navy-alpha approach but inverted for a dark video background. The discipline is the same: no second hue introduced, hierarchy created entirely through opacity gradation.

The **liquid-glass surface** uses the standard pattern (`rgba(255,255,255,0.01)` base, `background-blend-mode: luminosity`, `backdrop-filter: blur(4px)`, inset box-shadow, `::before` pseudo-element gradient border via mask-composite). The 0.01 alpha is so close to transparent that the surface is effectively invisible — it exists primarily for the backdrop-filter and the inset-shadow lighting. This is the modern post-Liquid-Glass treatment: the glass is felt more than seen, the depth comes from the inset shadow's interior light and the gradient border's edge highlight, and the underlying video bleeds through almost untouched.

**Anti-pattern guard:** the foundations color document warns that "glass on a flat white background — pointless." The reverse is true: glass on a video background is glass at its most justified. There is a strong background (the video, mesh-grade complexity moving at the framerate) for the glass to rest on. This is one of the contexts where glassmorphism actually earns its credit.

---

## Motion

Motion in this composition lives at two scales: **ambient** (the video, always-on) and **discrete** (the footer reveal, fires once on mount).

**The video** carries `autoplay muted loop playsinline` — the same quartet as Kresna #32 and every ambient hero video in the batch. The video is presumably color-graded and pre-encoded for web (CloudFront delivery suggests CDN-optimized streaming). There is no `prefers-reduced-motion` fallback specified in the brief, which is a real accessibility gap (see *What's NOT working* below). Best-practice would be a `@media (prefers-reduced-motion: reduce) { video { display: none; } }` block or a poster-frame swap.

**The footer reveal** uses Framer Motion / `motion/react` with these exact props:
```
initial={{ opacity: 0, y: 40 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 1, delay: 0.4, ease: "easeOut" }}
```

The breakdown:
- `y: 40 → 0` (40px upward slide) is in the recommended 30–60px range from `motion-and-microinteractions.md` for reveal-on-enter
- `duration: 1s` is at the upper edge of the recommended UI duration band — most UI motion is 150–400ms, but reveal animations can go to 600–1000ms when they're meant to feel narrative rather than functional. 1s here is a deliberate "this is the curtain rising" choice
- `delay: 0.4s` is the load-hold beat. It lets the video settle into its first loop frame before the footer arrives. Without the delay the footer would compete with the video's initial moment for attention
- `ease: "easeOut"` (Motion's default `ease-out` is `cubic-bezier(0, 0, 0.58, 1)`) is correct for entries — slow start would feel ponderous, the "decisive arrival" curve lets the footer settle confidently into its final position

There is no scroll-driven choreography. The footer enters once on mount, then stays. This is restraint — a long page might have benefited from `useInView` triggers, but for a 115vh page where the footer is more or less always partly visible, mount-time entry is the right call.

**Hover transitions on links and social icons** are the only other motion vocabulary. `transition-colors` defaults to 150ms ease — modest, on-tone with the foundations guidance of 120–200ms for hover. There's no scale, no transform, no shadow lift — just a color tween from 70% to 100% opacity. The minimalism is appropriate; aggressive hover effects on footer links would feel desperate.

---

## Interaction patterns

The interaction surface in this footer is intentionally narrow:

- **Link hovers** — 12 footer links across 3 columns, each a color-only hover (`hover:text-white transition-colors`). No underline, no scale, no shadow.
- **Social icons** — five `lucide-react` icons (Music2, Facebook, Twitter, Youtube, Instagram) at size 16, wrapped in `<a>` tags with `opacity-70 hover:opacity-100 transition-colors hover:text-white`. Two simultaneous transitions: opacity 70→100, and text color (which lucide-react inherits as the icon's fill). The double-state hover is a small piece of interaction polish that registers without being obvious.
- **Selection highlight** — `bg-white/20 text-white` when text is selected. Not a click target, but an interaction state.

There is no email signup, no command palette, no language picker, no region/currency switch, no consent banner. The footer is editorial-publication grade, not transactional. This is consistent with Lumina's positioning as a "curated by @GotInGeorgiG" publication — the relationship is "read our work" not "buy our product."

The **absence of an email subscribe** is notable in comparison to Kresna #32, which made the subscribe pill its bottom-right anchor. Lumina presumes that interested visitors will follow on socials (Music2 implies they may have a podcast or playlists, Facebook/Twitter/Youtube/Instagram cover the major distribution surfaces). The CTA is implicit: follow, don't subscribe.

---

## Information architecture

Three link sections — **Discover / The Mission / Concierge** — five + four + four links respectively. This is editorial vocabulary, not SaaS vocabulary:

- **Discover** (in-product wayfinding analog): Labs & Workshops, Deep Dive Series, Global Circle, Resource Vault, Future Roadmap
- **The Mission** (brand/about analog): Origin Story, The Collective, Newsroom Hub, Join the Team
- **Concierge** (support/legal analog): Get in Touch, Legal Privacy, User Agreement, Report Concern

The naming convention is consistently noun-phrase, often two-word, almost always proper-noun-capitalized. "Labs & Workshops" not "Workshops." "Origin Story" not "About Us." "Newsroom Hub" not "Press." "Concierge" not "Support." Every label has been edited to feel like a publication's masthead rather than a SaaS dashboard.

The vocabulary tells you the brand archetype: Lumina is a *publication* with a *mission*, run by a *curator*, serving a *collective*. The customer-support analog is called "Concierge" — a hospitality term, suggesting a high-touch reader relationship. "Resource Vault" suggests gated archives or member content. "Global Circle" suggests community. "Deep Dive Series" suggests longform editorial cadence. Even "Future Roadmap" feels less product and more manifesto.

The IA also reveals what's *not* there: no Pricing, no Products, no Features, no Sign Up, no Login. Lumina either has no paid tier or hides it from the footer because the footer is for already-engaged readers. The closest things to commerce are "Resource Vault" (possibly gated) and "Join the Team" (recruiting, not selling).

The bottom row's right side carries the social-distribution funnel — the "Join the Journey" label sits as an explicit verb in front of the icon row. Combined with the curator credit on the left, the bottom bar reads as a closing signature: *here is who made this, here is where to find them.*

---

## Copy & voice

The brand description is the single most voice-heavy line:

> *"Lumina provides premium clarity on global events and cosmic wonders — shared with all for free."*

Three voice signals in one sentence:
1. **"Premium clarity"** — luxury positioning + intellectual product (clarity, not content, not news, not analysis)
2. **"Global events and cosmic wonders"** — the unusual pairing of geopolitics (global events) with astronomy/awe (cosmic wonders). This is unusual editorial range, suggesting Lumina covers both real-world news and existential/aspirational subject matter. The Music2 icon now reads as part of the same brand: an audio companion to the written work, perhaps a podcast or curated playlists for "cosmic wonder" content
3. **"Shared with all for free"** — the value proposition. The publication is premium in *quality* but free in *access*. This is the modern indie-publication economics — substack, ghost-hosted, patron-supported — where the work is high-craft but the gate is membership/donation/social capital, not paywall

The curator credit "Curated by @GotInGeorgiG" is the **first-person-curator attribution pattern**. Not "curated by the editorial team," not "from our newsroom." A single named handle — an explicit person — is the publisher. This is the substack/personal-publication model honest about its hand. It tells the visitor: this isn't institutional; it's edited by a human, and that human is on Twitter/X if you want to follow the source upstream.

The column titles avoid the standard "Resources / About / Support" vocabulary:
- **"Discover"** vs Resources — invites exploration, not retrieval
- **"The Mission"** vs About — positions the brand as a purpose, not an entity. The definite article ("The Mission" not "Mission") makes it singular and weighted
- **"Concierge"** vs Support — service framing, premium hospitality register

The bottom-bar microcopy is two clipped imperatives:
- "Curated by @GotInGeorgiG" — credit
- "Join the Journey:" — invitation

The colon at the end of "Join the Journey:" is doing typographic work — it's the punctuation equivalent of a pointer to the icon row that follows. A period would close the line; a colon opens it. Small, deliberate, effective.

---

## Tech signals

- **React + Vite + Tailwind v4** — confirmed by `motion/react` and the Tailwind class shorthand. The `liquid-glass` class is defined in CSS, not as Tailwind utilities, suggesting the project uses Tailwind v4's CSS-first config with custom CSS layered in
- **`motion/react`** — Framer Motion's new package name as of 2024+. The exact spelling matters for Tailwind v4 era projects
- **`lucide-react`** — the standard icon set in this batch. Five icons used: `Music2`, `Facebook`, `Twitter`, `Youtube`, `Instagram`. `Music2` is the variant icon (the alternative to `Music`), suggesting the team picked it deliberately for its visual weight
- **CloudFront video** — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260429_114316_1c7889ad-2885-410e-b493-98119fee0ddb.mp4`. The path pattern (`user_<id>/hf_<date>_<uuid>.mp4`) matches the motionsites batch convention seen in Kresna #32, RIVR #24, and others. The `hf_` prefix suggests "Hugging Face" — likely AI-generated video content, which is the dominant ambient-video pipeline in 2025–2026
- **onlinewebfonts.com font loading** — the same source as RIVR #24. Legacy fallback chain (eot/woff2/woff/ttf/svg) suggests the font ships from a CDN that produces all formats automatically. Modern best practice would use only woff2 (universal support), but the legacy chain is harmless and the file sizes are small
- **Custom inline SVG logo** — the 256×256 four-quadrant arch path is hand-authored, not lucide-react. It uses the `currentColor` fill, so it inherits whatever text color the parent has (white in this case). The path string composes four corner arcs from explicit cubic Bezier control points (`C 68.373 136 120 187.627 120 251.312`) — the math precisely inscribes a circle quadrant in each corner of the 256×256 viewBox

The single most architecturally interesting tech signal is the **logo path string**:

```
M 4.688 136 C 68.373 136 120 187.627 120 251.312 C 120 252.883 119.967 254.445 119.905 256 L 0 256 L 0 136.096 C 1.555 136.034 3.117 136 4.688 136 Z
M 251.312 136 C 252.883 136 254.445 136.034 256 136.096 L 256 256 L 136.095 256 C 136.032 254.438 136.001 252.875 136 251.312 C 136 187.627 187.627 136 251.312 136 Z
M 119.905 0 C 119.967 1.555 120 3.117 120 4.688 C 120 68.373 68.373 120 4.687 120 C 3.117 120 1.555 119.967 0 119.905 L 0 0 Z
M 256 119.905 C 254.445 119.967 252.883 120 251.312 120 C 187.627 120 136 68.373 136 4.687 C 136 3.117 136.033 1.555 136.095 0 L 256 0 Z
```

Four subpaths, one per corner. Each subpath is a quarter-circle inscribed into a corner, terminated with a `Z` close. The mathematics gives the impression of a "compass rose" or "abstract aperture" — four arches biting in from each corner, leaving a cross-shaped negative space in the center. This is a *primitive* logo (not a wordmark, not a literal icon) — it reads as geometric symbol first, brand mark second. It's the kind of mark that scales from a 16×16 favicon to a 256×256 monogram without losing legibility because there's nothing to lose; it's all hard geometric edges.

---

## What's reusable

1. **The fixed-video / scrolling-content pattern.** `<video fixed inset-0 w-full h-full object-cover z-[0]>` + `<content z-10>` is the four-line recipe for "video behind everything that scrolls." Pair with `min-h-[115vh]` (or any value > 100vh) to force discovery via scroll. Reusable for any cinematic page where the video is mood, not content.
2. **The `mt-32 md:mt-64` scroll-to-reveal offset.** Pushes a footer (or any culminating element) well below the initial viewport without using `position: absolute`. The visitor scrolls a deliberate distance before the element appears, which earns it. Reusable for "signature" elements at the end of a long page.
3. **The white-opacity ramp as a complete color system on a video background.** Six stops (0.1 / 0.2 / 0.5 / 0.7 / 0.7→1.0 / 1.0) with no brand hue introduced. The video provides color; white provides hierarchy. Reusable any time you have a moving or visually-busy background that needs UI to ride on top without competing.
4. **5/7 column footer split** (`md:col-span-5` brand / `md:col-span-7` links). Avoids the symmetric 6/6 or the standard 4/8. The 41.7%-brand / 58.3%-links balance gives brand-side identity room without dwarfing nav. Reusable for any footer where brand and links both need substantial weight.
5. **Editorial vocabulary for sitemap columns.** Discover / The Mission / Concierge — not Resources / About / Support. Reusable any time a SaaS or product wants to read as a publication or curated experience rather than a transactional service.
6. **The 10px uppercase `tracking-widest` opacity-50 microcopy treatment.** Curator credits, social labels, legal microcopy — anything that needs to read as quiet metadata. Combines all four levers (size down, caps, tracking up, opacity down) to demote text without removing it.
7. **First-person curator attribution.** "Curated by @[handle]" as bottom-left footer credit. Reusable for personal publications, indie podcasts, single-editor newsletters, and any publication brand that wants to be honest about the hand behind the work.
8. **`selection:` Tailwind utilities for branded text selection.** `selection:bg-white/20 selection:text-white` overrides the OS default blue highlight with a tinted glass-tone matching the brand surface. A tiny detail that signals systematic design care. Reusable on any dark or video-backed page where the default OS selection would clash.
9. **4-quadrant arch SVG logo construction.** Four corner-inscribed quarter-circles in a 256×256 viewBox. Reusable as a primitive logo template — change the cubic Bezier control points to adjust arch shape; change the corner subtraction to change which corners are filled. The construction is parametric.
10. **CloudFront video delivery with `playsinline autoplay muted loop`** — the canonical attribute quartet. Combined with CDN delivery for streaming, this is the production-ready recipe for ambient hero video. Reusable for any video-backed marketing page.
11. **Framer Motion footer reveal with 1s duration / 0.4s delay / easeOut.** The narrative-grade timing (longer than typical UI motion) makes the footer feel like a curtain rising rather than a UI element appearing. Reusable for any "this is the destination" element at the end of a page.

---

## What's NOT working

- **No `prefers-reduced-motion` handling for the background video.** The video autoplays and loops continuously. For visitors with vestibular sensitivity, this is a real accessibility issue. The brief should specify `@media (prefers-reduced-motion: reduce) { video { display: none; } }` or a static poster fallback.
- **No `poster` attribute on the video.** Before the video loads, the viewport is empty. A `poster="..."` attribute with a representative still frame would prevent the FOMC (Flash Of Missing Content) on first paint.
- **The brief leaves the upper CTA placeholder undefined.** "Upper CTA (placeholder)" is the brief's wording — there's no headline, no subhead, no actual hero copy specified above the footer. The page is, in practice, *just* a footer floating on video, which is conceptually clean but commercially light. In production this slot would need real content, and choices made there will significantly affect the footer's perceived role.
- **No focus-visible styling specified** for links, social icons, or any other interactive element. The brief covers `hover:` states but not `focus-visible:` — half the keyboard story. Add `focus-visible:outline-2 focus-visible:outline-white/50` or similar.
- **Link "Legal Privacy" is awkward**: should likely be "Privacy Policy" or "Legal & Privacy" or two separate links. The current phrasing reads as a copy-edit miss.
- **No `aria-label` mentioned on the logo SVG.** A geometric primitive without text needs a label for screen readers. `<svg aria-label="Lumina logo">` or `<svg role="img"><title>Lumina</title></svg>`.
- **No `aria-label` on the social icon links.** Each `<a>` wraps a lucide icon with no visible text; screen readers will read the URL or "link" without context. `aria-label="Follow Lumina on Twitter"` etc.
- **`min-h-[115vh]` is fragile on mobile.** Mobile browsers' viewport units (`vh`) are notoriously inconsistent due to address-bar collapse. The page may shift unexpectedly. Modern best practice would use `min-h-[115dvh]` (dynamic viewport height) for stable mobile behavior.
- **The `Music2` icon without context is ambiguous.** It could mean a podcast, a Spotify presence, an Apple Music link, or a SoundCloud account. The visitor must guess. A hover tooltip (`title="Spotify"` or similar) would clarify.
- **`text-white/70` on a video background may not meet WCAG contrast.** The video brightness varies frame-to-frame; some frames will give acceptable contrast, others won't. A solid dark overlay between video and footer (e.g., `bg-black/30`) would stabilize contrast without killing the video's atmosphere.

---

## Steal-list

- Four-line fixed-video + scrolling-content pattern (`<video fixed inset-0 z-0>` + `<content z-10>`)
- `min-h-[115vh]` + `mt-32 md:mt-64` scroll-to-reveal footer pattern
- Six-stop white-opacity ramp as complete UI color system on video
- 5/7 column footer split (`md:col-span-5` brand / `md:col-span-7` links)
- Editorial column vocabulary (Discover / The Mission / Concierge)
- 10px uppercase `tracking-widest opacity-50` for curator credits and metadata
- "Curated by @[handle]" first-person attribution pattern
- `selection:bg-white/20 selection:text-white` branded text-selection treatment
- 4-quadrant arch SVG logo construction (256×256 viewBox, four corner subpaths)
- Framer Motion 1s-duration narrative-grade footer reveal (`duration: 1, delay: 0.4, ease: easeOut`)
- `motion/react` import path (current Framer Motion naming as of 2024+)
- Music2 + Facebook + Twitter + Youtube + Instagram as the five-icon distribution set (with the explicit Music2 variant)
- Helvetica Regular onlinewebfonts.com loading chain
- liquid-glass utility class via the `rgba(255,255,255,0.01) + backdrop-filter blur(4px) + inset-shadow + ::before gradient border` standard pattern
- `rounded-3xl p-6 md:p-10` as the premium card sizing default for primary content surfaces

---

## Open questions

1. **What lives in the "upper CTA placeholder"?** The brief leaves it open. The choice here will determine whether the page is "ambient cinema + signature footer" or "marketing page with a great footer." A massive editorial headline at the top would shift the page toward Big-Type Editorial; a smaller subtle pill would keep the footer as the protagonist.
2. **Is the curator @GotInGeorgiG handle the same person as the brand owner, or a separate editor credit?** The implication is the former (one-person publication), but if it's the latter, the credit needs more context. Currently it could read as either.
3. **What does Music2 link to?** Spotify, Apple Music, a podcast, a SoundCloud, an internal Music page? Without a tooltip or label, this is ambiguous and likely needs disambiguation in the final delivery.
4. **Does Lumina have a paid tier?** "Shared with all for free" suggests no, but "Join the Team" and "Resource Vault" hint at member-only content. The pricing model is unclear from the footer alone.
5. **Does the video have a `prefers-reduced-motion` fallback?** Not mentioned in the brief; should be added.
6. **What's the responsive behavior of the footer below 480px?** The brief stops at `md:` breakpoint specifications. At narrow mobile widths, the 3-column link grid will stack to single-column, which is correct, but the bottom bar's flex behavior and the social-icon row's wrapping should be confirmed.
7. **Is the page dark-mode-only, or is there a light variant planned?** The current composition assumes a dark video; a light video (e.g., snow, white desert) would require rethinking the white-opacity ramp entirely. The footer is video-tied, not mode-tied.
8. **Why `mt-32 md:mt-64` and not a more standard `mt-24 md:mt-48`?** The 128→256 ramp is generous to the point of seeming arbitrary. Worth confirming whether this is a designed value or a placeholder.
