# Design 37 — HAUL! (Truck Parallax Footer Page)

A page-as-footer experiment: the footer is the protagonist, and the brand's signature object — a haul truck — drives upward into frame as you scroll. The card itself enters from the top (against convention), letting the truck and the spacer above it carry the entire emotional arc of the scroll.

---

## First impression

You land on a near-white empty plane. Tiny `tracking-[0.5em]` caps say "View Below" in `text-gray-300`. The page is mostly silence — a `50vh`/`30vh` `#FDFDFD` slab whose sole job is to make you *want* to scroll. Beneath, a haul truck framed against open sky, and on top of all of it, a footer card that has dropped down from above like a cargo hatch slid into position. The first impression is "this is the *end* of a website, presented as the *whole* of a website." It's the inverse of the genre — a footer-first page — and the parallax-rising truck is the show.

This is one of the only designs in batch 1 where the brand voice (industrial, masculine, freight-coded) is conveyed entirely through composition and a single orange square. No marketing copy, no hero headline — just type discipline, an SVG mark, and a vehicle being shipped up from the bottom of the viewport.

## Layout

Three vertical zones stacked on a `#f8f9fa` page:

1. **The spacer** (`50vh` mobile / `30vh` md). Solid `#FDFDFD`. Centered low-contrast caps. Its only content is the scroll cue.
2. **The parallax theater** (`h-screen`, `overflow-hidden`, `relative`). A `bg-cover bg-center` background image fills the container; the truck PNG lives in its own `absolute inset-x-0 bottom-0 h-full` layer that scrolls at a different rate.
3. **The footer card** — and this is the key inversion — pinned to `absolute top-0 w-full` *inside* the parallax theater, with `pt-12` (mobile/lg) / `pt-24` (tablet) so it floats off the top edge rather than sitting flush. Inner container is `max-w-7xl mx-auto`, the standard Tailwind comfort width.

The card's content uses a `flex-col md:flex-row` layout with `justify-between`, putting the HAUL! logo + brand on the left and three link columns (`Company`, `Mobile`, `Contracts`) on the right. A bottom bar with copyright on the left and four social icons on the right closes the card.

What's structurally interesting is that the footer card overlaps the hero. It's not "footer at the bottom of the document" — it's "footer card lives inside the same z-stack as the truck." When you arrive, the card is approximately where a *nav* would be. As you scroll, the truck rises into the frame while the card stays where it is. The card becomes the proscenium; the truck is the actor walking onto the stage.

The `pt-12`/`pt-24` asymmetry (mobile gets *less* top padding than tablet, but lg goes back to `pt-12`) is unusual — it suggests the designer hand-tuned where the card should sit relative to the truck's silhouette at each breakpoint. This is breakpoint-art, not breakpoint-science.

The grid foundations doc treats max-width discipline as a craft signal — `max-w-7xl mx-auto` (1280px) is the comfort default for SaaS marketing. The page respects it inside the card while letting the parallax theater bleed full-bleed.

## Typography

Inter at 400/500/600/700 — the open default. The site lives entirely inside Inter's range; no display companion, no mono accent.

The type hierarchy across the page is unusually small for a hero-ish page:
- **"View Below"** — `text-sm`, bold, uppercase, `tracking-[0.5em]`, `text-gray-300`. The widest tracking on the page by an order of magnitude. The `0.5em` letter-spacing turns a five-letter phrase into nearly-horizontal punctuation.
- **"HAUL!"** — `text-2xl md:text-3xl`, `font-bold`, `tracking-tighter`, `text-gray-900`. This is the loudest type on the page and it's still only ~30px on desktop. The exclamation mark does what a larger size would have done.
- **Section headers** ("Company", "Mobile", "Contracts") — `text-sm`, bold, uppercase, `tracking-widest`. Caps + wider tracking + size demotion is the textbook caps treatment from the typography foundations.
- **Link items** — `text-gray-500`, `font-medium`, default size. Hover transitions to `text-orange-600`.
- **Copyright** — `text-sm`, `text-gray-500`, `font-medium`.

Two tracking moves anchor the design: `tracking-[0.5em]` for the spacer cue (a "scroll-to-continue" decoration) and `tracking-tighter` on HAUL! (display tightening). Caps wear extra space; the brand mark wears less. This is the typography doc's `+0.05–0.1em on caps, -0.02 to -0.06em on display` rule applied with discipline.

No display font, no mono. The restraint is the statement.

## Color

A 3-tier near-white surface system with one strict accent:

- **Page** — `#f8f9fa` (Tailwind's `slate-50`-adjacent)
- **Spacer** — `#FDFDFD` (one step warmer than the page)
- **Card** — `bg-white/95` with `backdrop-blur-sm`, then `bg-white` for the bottom bar

The 95% opacity on the card is the key tell. With `backdrop-blur-sm` underneath, you get a near-glass surface that lets the parallax background bleed through subtly. The card looks solid until the truck slides up far enough that you can detect the soft hue shift behind the cardstock. This is the "Glass / depth / surface" movement applied with restraint — there's a strong background image (the parallax theater) for the glass to rest on, which is exactly the condition the modern-web-design foundations cite for glass to work.

**Orange #f97316** (Tailwind `orange-500`) is the entire saturated palette of the page. Three touchpoints, no more:

1. The 40×40/48×48 `bg-orange-500` `rounded-lg` `shadow-inner` square that holds the SVG mark.
2. The link hover state (`orange-600`, one step darker — proper Radix-style hover-step discipline).
3. The social icon hover state, which switches a `border-gray-100` circle to `bg-orange-500` + `text-white` + `border-orange-500` simultaneously.

This is exactly the "monochrome-plus-one-accent" pattern from the color systems doc — grayscale UI with one saturated hue used only where the user can act. The discipline is what makes it read premium; the moment a second accent crept in (a green tag, a blue link), the spell would break.

Text uses `gray-900` for the brand mark, `gray-500` for link text and copyright, `gray-300` for the spacer cue, `gray-100` for borders. Five grays. No more.

## Motion

Three motion events, each with a different role:

**1. The spacer fade.** Plain `opacity: 0 → 1` on the "View Below" caps. No translate, no easing curve specified — just a fade. This is loading punctuation, not narrative motion.

**2. The card slide-down entrance.** `initial={{ opacity: 0, y: -20 }}` → `animate={{ opacity: 1, y: 0 }}`, `duration: 0.8s`, `easeOut`. The card enters from above. 0.8s sits at the upper end of the motion foundations' "150–400ms for UI" range — this is *narrative* duration, not UI duration. The combination of the long-ish duration + the top-down direction + the easeOut signals "this object is settling into place, like a cargo container being lowered." The motion *means* something: it tells you the card belongs above, not below — that you arrived at the bottom of a story, and the bottom is where everything resolves.

**3. The parallax truck.** `useScroll` targeted to the parallax container, `useTransform(scrollYProgress, [0, 1], [-50, 150])` mapped to the truck's `y`. Standard Motion vocabulary. The truck moves on a 200px range as you scroll through the container's full height, lagging the background and entering the frame as you arrive.

The parallax is the only piece of "decorative" motion, and even it's not really decorative — it's the entire reason the page exists. The truck is the proof that this is a freight company, not just a logo and four links.

The modern-web-design foundations call out parallax-on-every-section as a dated/declining pattern. This design dodges that by having *one* parallax moment that *is* the page. Parallax used as a singular event survives the critique; parallax used as ambient decoration doesn't.

No `prefers-reduced-motion` handling in the brief — that's a gap, since both the card entrance and the parallax should disable for users who request it.

## Interaction patterns

- **Link hover:** `gray-500 → orange-600`, `transition` (duration unspecified). Color-only hover.
- **Social icon hover:** the whole circle inverts — `border-gray-100` becomes `border-orange-500`, transparent background becomes `bg-orange-500`, icon becomes white. `transition-all duration-300`. Three properties shift in one beat. This is the loudest interaction on the page and it's still under 300ms.
- **No focus states specified.** Another gap.
- **No tap/active states specified.** The mobile experience leans on the default browser tap-highlight, which is fine for a footer but not premium.

The social icon hover is the most considered microinteraction here. Inverting a circle is a small, decisive gesture — it announces orange as the brand color without making the whole page orange.

## Information architecture

The footer carries three columns:
- **Company** — Founding, Platform, Testify
- **Mobile** — Get Apple App, Get Google App
- **Contracts** — Private Data, User Consent

This is barely an IA — seven links total, organized into three thematic buckets. The labels themselves are unconventional: "Founding" instead of "About," "Testify" instead of "Testimonials," "Contracts" instead of "Legal." Either the brand voice is loose / chaotic by design, or the copy is placeholder. (See *Copy & voice* below.)

The page itself has no nav, no hero, no sections — just the spacer and the parallax theater holding the footer. This is the entire site, in one viewport-and-a-half. As an IA, it's "we are HAUL!, here are seven things you can do, look at the truck."

## Copy & voice

The copy is the strangest part of this design and worth lingering on.

- **"View Below"** instead of "Scroll" or "↓" or "Scroll down" — slightly off in a way that reads either ESL-charming or intentionally industrial.
- **"Founding"** instead of "About" or "Our Story" — possibly meant as "Founding Story" but cropped.
- **"Testify"** instead of "Testimonials" — verb where you'd expect a noun. Almost biblical.
- **"Contracts"** as a category for "Private Data" and "User Consent" — these are usually under "Legal" or "Privacy."
- **"Get Apple App" / "Get Google App"** instead of "Download for iOS / Android" — first-person-imperative, like a label on a vending machine.
- **"HAUL!"** with the exclamation mark — punctuation as branding. The mark is part of the wordmark.

It either reads as deliberately rough / freight-industry-vernacular, or as AI-generated placeholder that wasn't tightened. The exclamation mark in the brand name suggests intentionality — this is a brand that wants you to *say* the name with energy. If so, the copy across the page is meant to feel direct, terse, industrial. If not, the copy is the weakest part of the design.

## Tech signals

- **Tailwind CSS** (mobile-first breakpoints, arbitrary values like `tracking-[0.5em]`)
- **Motion / Framer Motion** (`useScroll`, `useTransform`, `motion.div` with `initial`/`animate`)
- **lucide-react** for the four social icons
- **Inter from Google Fonts** at 400/500/600/700
- **Higgs.ai image proxy** — `images.higgs.ai/?default=1&output=webp&url=<cloudfront-url>&w=1280&q=85`. A WebP-converting CDN wrapper around a CloudFront-hosted PNG. First batch design using this proxy — worth flagging as a pattern that will likely repeat.
- **Two-tier asset hosting** — the background image comes through higgs.ai (proxied / optimized), the truck PNG comes raw from `roof-wish-40038865.figma.site/_components/v2/<hash>/truck_1.<hash>.png`. The figma.site CDN is what Figma Sites serves; the higgs.ai wrap is a separate Cursor-style preview/inference platform's image service. Mixing the two suggests this design was assembled in an AI design tool that ingested a Figma export.
- **No prefers-reduced-motion** branch (gap)
- **No focus-visible** styles (gap)
- **Hand-tuned breakpoint scale on the truck** — `scale-[1.5] sm:scale-110 md:scale-[2.0] lg:scale-105`. The non-monotonic progression (down at sm, way up at md, back down at lg) is a tell that the truck PNG's aspect ratio interacts badly with the container at certain widths, and the designer eyeballed each one.

## What's reusable

- **The top-aligned overlapping footer pattern.** `absolute top-0 w-full` with `pt-12/pt-24` inside a `relative` parallax container. This is a strong pattern for any page where you want the footer to *be* the page — about pages, brand campaign landings, conference micro-sites, post-launch thank-you pages.
- **The 3-tier near-white surface system.** `#f8f9fa` page + `#FDFDFD` spacer + `bg-white/95 backdrop-blur-sm` card. A quiet way to create depth without committing to dark mode or strong color. Especially useful when there's a single hero image and you want the surrounding chrome to recede.
- **The disciplined 3-touchpoint accent rule.** Logo background, link hover, social icon hover. That's it. This is the cleanest example in batch 1 of the monochrome-plus-one-accent foundation done right.
- **The `tracking-[0.5em]` scroll cue.** A typographic substitute for an arrow icon. Reads as more intentional than ↓ and ages better than animated chevrons.
- **The `bg-white/95 backdrop-blur-sm` card on parallax background.** Lets the parallax peek through without the card feeling translucent. This is the glassmorphism foundation applied with restraint — there's a real background for the glass to rest on.
- **The single-parallax-event model.** One parallax moment is the entire page. Avoids the "parallax-on-every-section" anti-pattern by making the parallax *be* the section.
- **`useTransform(scrollYProgress, [0, 1], [-50, 150])` with `useScroll` targeted to a specific container.** Cleanest way to scope scroll math to a section rather than the document. Reusable for any "stage" section where one element should drift relative to the surround.

## What's NOT working

- **The truck scale progression is a code smell.** `scale-[1.5] sm:scale-110 md:scale-[2.0] lg:scale-105` going up-down-up-down across breakpoints means the image and the container don't have a consistent relationship. The right fix is to crop/composit the truck PNG so its aspect ratio matches the container's at any viewport, not to band-aid with scale.
- **The copy reads like placeholder.** "Founding," "Testify," "Contracts" — either commit to the deliberately-rough industrial voice (and make it consistent across the whole page) or rewrite to standard footer labels. The current copy sits in an uncanny valley.
- **No `prefers-reduced-motion` branch.** Both the card slide-down and the parallax should disable for reduced-motion users.
- **No focus-visible styles.** Social icons, especially, will be unreachable for keyboard users without focus rings.
- **The 0.8s card entrance is long for an entrance.** Per the motion foundations, 150–400ms is the UI band; 800ms reads as narrative. Justified here because the card is the entire page, but tighten to 600ms and the same idea reads more decisive.
- **HAUL! at `text-2xl md:text-3xl` is small.** This is a footer-as-hero page; the brand mark could go to `text-4xl md:text-5xl` without overwhelming the card.
- **The "View Below" spacer is uncomfortable on lg.** At `50vh` on large laptops, the spacer becomes more space than information. A `clamp(20vh, 30vh, 50vh)` fluid value would handle this more gracefully.
- **No dark mode.** The 3-tier near-white system has no dark-mode counterpart. For a page this minimal, dark would be a worthwhile parallel exercise.

## Steal-list (rank-ordered)

1. **The footer-as-page concept** — for thank-you pages, post-conversion confirmations, brand micro-sites, "we hauled away your stuff" e-receipts.
2. **3-touchpoint accent discipline** — apply to any monochrome page where you want exactly one color to carry brand identity.
3. **3-tier near-white surface system** (`#f8f9fa` + `#FDFDFD` + `bg-white/95`) — for design systems that want depth without dark mode.
4. **Top-aligned overlapping card** inside a parallax container — reusable for any page where the foreground UI should feel pinned while a background object enters from below.
5. **`tracking-[0.5em]` caps as scroll cue** — a typographic alternative to chevrons / arrows.
6. **Single-parallax-event pattern** — one parallax moment as the *entire* page's animation budget.
7. **Scoped `useScroll` target** — `useScroll({ target: ref })` mapped to a specific container, not the document.
8. **`bg-white/95 backdrop-blur-sm` card** for translucent UI on an imagery background.
9. **Card slide-down entrance** for any "this is the resolution" moment — pricing, signup confirmations, results panels.

## Open questions

- Is the copy intentional or placeholder? "Testify" and "Founding" are either brand-defining or bugs.
- What sits above the spacer? In a real site, this would be the bottom of a longer page — what does the rest of HAUL! look like?
- Is the truck image a render or a photo? The PNG's transparency suggests a render; if so, scaling it across breakpoints by `scale-[]` is wasteful when a fluid SVG could do the same job.
- Does the parallax target the parallax container or the spacer? The brief says "Set up a Framer Motion `useScroll` target on this container" referring to the main parallax section — so the scroll progress is measured *within* the container, meaning the truck starts moving as you enter the container, not before. Worth confirming in the implementation.
- Why `pt-12` on lg if `pt-24` on md? The non-monotonic spacing scale is unusual — possibly a deliberate composition choice (lg viewports get more truck visible above the card) but worth understanding.
- Is HAUL! the brand, or is "HAUL!" the campaign and the brand is something else? The single-word brand + exclamation mark is unusual enough to ask.
