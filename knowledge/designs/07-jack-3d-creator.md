# Jack — 3D Creator — Design Extraction

**Source:** User paste, batch 1, item 7 of 56
**Captured:** 2026-05-29
**Category:** Portfolio / Personal site (multi-section)
**One-line essence:** Vibe-coded indie 3D portfolio with scroll-driven marquee and sticky-stacking cards.

## First impression

The page opens with a near-edge-to-edge "Hi, i'm jack" headline in a cool gray-to-light-blue gradient over a near-black canvas, with a portrait magnet-pulled into dead center — a confident, indie hero that immediately reads as "design engineer who codes their own portfolio." A few seconds later the page goes kinetic: a 21-image GIF marquee scrolls horizontally tied to vertical scroll, the About section pulses up character-by-character, and the lower half is a stack of rounded-top cards (white Services, dark Projects) that overlap into each other with negative margin and stick-and-stack as you scroll. The whole experience signals "individual craftsman, not agency" — the lowercase "i'm," the curly apostrophe, the magenta-orange CTA gradient — all sit just outside the conventions of corporate SaaS.

## Layout & composition

- **5 distinct sections** in linear scroll: Hero → Marquee → About → Services → Projects.
- The Services and Projects sections both use `rounded-t-[40px] sm:rounded-t-[50px] md:rounded-t-[60px]` corners + negative margin overlap (`-mt-10 sm:-mt-12 md:-mt-14`) on the Projects section — producing a "stacked card stack" page architecture where one section visually rests on top of the next.
- Hero is `h-screen` flex column with `overflowX: 'clip'` — locks the giant headline edges and gives the absolutely-positioned portrait a stable container.
- Hero portrait is `absolute left-1/2 -translate-x-1/2 z-10`, scaling `w-[280px] → 520px` across breakpoints, positioned bottom-aligned on `sm:` and up but centered on mobile via `top-1/2 -translate-y-1/2` → `sm:top-auto sm:bottom-0` — different stacking strategies per device.
- Marquee rows are tripled (11 + 10 images each, then ×3) so the perceived loop is seamless during scroll-driven translate.
- About is `min-h-screen` centered with four decorative 3D images in corners (moon, lego, 3D object, 3D group) — these are pure adornment, not informational.
- Services items use a horizontal layout with massive numerals (`clamp(3rem, 10vw, 140px)`) on the left and label + description stacked on the right, separated by 1px hairlines at `rgba(12,12,12,0.15)`.
- Projects cards are `sticky top-24 md:top-32` inside an `h-[85vh]` container per card — this is the load-bearing trick of the page.
- Clamp-based fluid typography throughout (`clamp(3rem, 12vw, 160px)` for h1s; `clamp(1rem, 2vw, 1.35rem)` for body in About).

## Typography

- **Display & body: Kanit** (Google Fonts, weights 300-900) — single family for everything. Kanit is a Thai/Latin geometric-leaning sans with display-friendly chunky weights at 800-900.
- The `.hero-heading` class uses `background: linear-gradient(180deg, #646973 0%, #BBCCD7 100%)` with `-webkit-background-clip: text` + `-webkit-text-fill-color: transparent` — a vertical cool-gray gradient that gives the headline metallic sheen against the dark bg.
- H1s are `font-black, uppercase, tracking-tight, leading-none, whitespace-nowrap`.
- Heavy use of `clamp()` for fluid sizes: hero headline `text-[14vw] sm:text-[15vw] md:text-[16vw] lg:text-[17.5vw]`; section headings `clamp(3rem, 12vw, 160px)`; service numbers `clamp(3rem, 10vw, 140px)`.
- Body text uses Kanit light/medium, uppercase, `tracking-wide` or `tracking-wider` — strong upper-case treatment throughout, no lowercase body except inside the headline.
- "i'm" is intentionally lowercase + curly apostrophe (`'`) — a vibe-coded gesture toward indie craft.
- Nav text: `text-sm md:text-lg lg:text-[1.4rem]`, font-medium, uppercase, tracking-wider.

## Color

- **Bg:** `#0C0C0C` (near-black, slightly warm — applied to html, body, #root, and main wrapper)
- **Primary text:** `#D7E2EA` (cool light, just shy of pure white — softer than `#FFFFFF` would be)
- **Headline gradient:** `linear-gradient(180deg, #646973 0%, #BBCCD7 100%)` — cool desaturated steel to light cool gray
- **White surface for Services section:** `#FFFFFF` flat — deliberate hard cut, no gradient
- **Services body text:** `#0C0C0C` (page bg color inverted onto the white card — same hue, opposite role)
- **Service item dividers:** `rgba(12, 12, 12, 0.15)` — 15% near-black on white
- **ContactButton gradient:** `linear-gradient(123deg, #18011F 7%, #B600A8 37%, #7621B0 72%, #BE4C00 100%)` — dark purple → magenta → violet → orange. Four stops, ~123° angle, traverses warm cool warm.
- **ContactButton inner shadows:** `0px 4px 4px rgba(181, 1, 167, 0.25)` outer drop + `4px 4px 12px #7721B1 inset` — magenta inner glow.
- **ContactButton outer outline:** white 2px outline at -3px offset (a faux double-border effect).
- **Project card borders:** `border-2 border-[#D7E2EA]` on dark cards.
- **LiveProjectButton hover bg:** `bg-[#D7E2EA]/10` — 10% tint of the light text color.

No semantic palette in the Radix 12-step sense — this is a 2-tone (bg/text) system with one saturated gradient accent reserved for the CTA. Refreshingly disciplined.

## Motion

- **FadeIn component:** Framer Motion `whileInView`, `viewport={{ once: true, margin: "50px", amount: 0 }}`. Params: `delay`, `duration` (default 0.7), `x` (default 0), `y` (default 30). Easing `[0.25, 0.1, 0.25, 1]` — a custom ease-in-out-cubic that's slightly slower-in than `ease`. Uses `motion.create()` for dynamic element types.
- **Hero FadeIn stagger:** navbar (delay 0, y -20), heading (0.15, y 40), left text (0.35, y 20), button (0.5, y 20), portrait (0.6, y 30) — five-step orchestration over ~600ms.
- **AnimatedText:** Char-by-char scroll-linked opacity 0.2 → 1 using `useScroll` with offset `['start 0.8', 'end 0.2']`. Implementation: invisible placeholder char + absolute-positioned animated span overlaid per character. The 0.2 floor (not 0) keeps the text legible before activation.
- **Magnet component:** Tracks mouse position vs element center via `mousemove`, computes distance, applies `translate3d(dx/strength, dy/strength, 0)` when cursor is within `padding` (150px) of the element edge. Settings: `padding: 150, strength: 3`. Transitions: `transform 0.3s ease-out` when active (catching up to mouse), `transform 0.6s ease-in-out` when releasing (returning to rest). Uses `willChange: 'transform'`.
- **Sticky-stacking project cards:** Uses `useScroll` + `useTransform`. Formula: `targetScale = 1 - (totalCards - 1 - index) * 0.03`. Each card has `top: ${index * 28}px` offset so they visibly stack with 28px peeks. Container is `h-[85vh]` per card so each pins for ~85vh of scroll. Pattern popularized by Active Theory / Tom Bogner.
- **Scroll-driven horizontal marquee:** Passive scroll listener computes `(window.scrollY - sectionTop + window.innerHeight) * 0.3` as offset. Row 1 applies `translateX(offset - 200)`; Row 2 applies `translateX(-(offset - 200))` — opposite directions. `willChange: 'transform'` for compositor hint. Listener is passive.
- **Hover transitions:** Nav links `opacity 70%` with `200ms`. ContactButton has no explicit hover state in the brief — the gradient does the heavy lifting visually.

## Interaction patterns

- **Magnet on portrait** — invites cursor, reinforces "I made this and you can play with it" indie vibe.
- **Scroll-driven marquee** — scroll velocity isn't computed; raw scrollY is used, so the marquee is deterministic per scroll position (scrub back and forth). Multiplied by 0.3 to keep speed approachable.
- **Sticky-stacking cards** — pure scroll storytelling. Each card gets its moment, then nests under the next.
- **Two ghost-vs-filled button vocabulary:**
  - `ContactButton` — gradient pill with inner shadow + outer outline (loud, primary)
  - `LiveProjectButton` — outlined pill, hover bg 10% tint (quiet, secondary)
- **Single hover effect language:** 200ms across nav links; `D7E2EA/10` tint on outline button.

## Information architecture

- **Nav:** 4 items — About, Price, Projects, Contact (note: "Price" not "Pricing" — single word, matches the uppercase tracking aesthetic).
- **5 linear sections** in scroll order: Hero → Marquee → About → Services → Projects.
- Each section is anchored to the deep-page via the rounded-top overlap trick (Services and Projects are visually "nested" into the page architecture).
- "Price" is a nav link but I see no Pricing section in the spec — likely intended as anchor to Services (or missing).
- The Marquee shows other website designs as social proof — implicitly "look at all the work" without verbal claim.

## Copy & voice

- **Headline:** "Hi, i'm jack" — intentional lowercase, curly apostrophe. Maximum informality.
- **Hero subhead:** "a 3d creator driven by crafting striking and unforgettable projects" — lowercase, uppercased visually via CSS, max-width 160-260px.
- **About paragraph:** "With more than five years of experience in design, i focus on branding, web design, and user experience, i truly enjoy working with businesses that aim to stand out and present their best image. Let's build something incredible together!" — comma splices, lowercase "i", exclamation at end. Vibe-coded.
- **Service names:** 3D Modeling, Rendering, Motion Design, Branding, Web Design — five offerings, broadest possible (this is the indie generalist signature).
- **CTA labels:** "Contact Me" (filled), "Live Project" (ghost) — both uppercase tracking-widest.

**3 best lines verbatim:**
1. "Hi, i'm jack"
2. "a 3d creator driven by crafting striking and unforgettable projects"
3. "Let's build something incredible together!"

Tone: confident-but-casual, indie, craft-driven. Borderline self-aware ("vibe-coded" register).

## Tech signals

- **Stack:** React 18.3.1 + TypeScript + Vite + Tailwind CSS 3.4.1 + framer-motion 12.38.0 + lucide-react 0.344.0
- **External assets:**
  - Portrait: `shrug-person-78902957.figma.site/_components/v2/...` — figma.site CDN (figma's deployed-design hosting). Hash-based asset URL suggests a Figma Sites export.
  - Marquee GIFs: 21 URLs from `motionsites.ai/assets/hero-*-preview-*.gif` — see flag below
  - Project images: AWS CloudFront URLs
- **Tailwind 3.4 not v4** — note this is the older OKLCH-less version.
- **Magnet, FadeIn, AnimatedText all hand-rolled** — no GSAP, no Lenis (uses native scroll).
- All hover transitions: 200ms. FadeIn ease: `[0.25, 0.1, 0.25, 1]`. Magnet: 0.3s in / 0.6s out. AnimatedText scroll offset: `['start 0.8', 'end 0.2']`.

**MAJOR BATCH-LEVEL INSIGHT — motionsites.ai connection:** The marquee GIFs reference site names that match OTHER designs in this same batch of 56: `codenest`, `asme` (= design 06!), `aethera` (= design 04!), `designpro`, `stellar-ai`, `terra`, `nexora`, `luminex`, `celestia`, etc. This is a strong signal that the entire batch of 56 designs originates from **motionsites.ai** — a single AI-driven site generator/template tool. The "Jack" portfolio is itself self-referential to the tool's other outputs (showing "Jack's work" as the marquee, while really showing the tool's catalog). This means:
1. All 56 designs share an underlying generator → similar Tailwind/Framer/Vite stack expected throughout.
2. Brief-to-brief conventions (font choices, color palettes, easing curves) likely cluster.
3. Reusable components seen here (Magnet, FadeIn, AnimatedText) will recur in other items.
4. The marquee here is essentially a "see other designs in this batch" pointer — useful for cross-referencing during synthesis.

## What's reusable

1. **Hero recipe (massive gradient text + centered Magnet portrait)** — directly transplantable to any portfolio: clamp-sized headline, gradient-clipped text, absolutely-positioned portrait/visual with mouse-magnet.
2. **`.hero-heading` gradient text utility class** — `linear-gradient(180deg, #646973 0%, #BBCCD7 100%)` + `background-clip: text` is a one-line drop-in for premium metallic headlines on dark.
3. **Section-stacking pattern** — `rounded-t-[40-60px]` + negative margin (`-mt-10/-12/-14`) creates an architectural "card stack" feel without component-level cards.
4. **Sticky-stacking project cards formula** — `scale = 1 - (total - 1 - index) * 0.03` + `top: index * 28px` + `h-[85vh]` container. Reusable as `<StickyStack>` component.
5. **Magnet component** — generic mouse-following hover; useful for hero portraits, primary CTAs, marquee items.
6. **AnimatedText (char-by-char scroll opacity)** — drop-in for any block of body copy that wants narrative reveal. The `start 0.8 → end 0.2` offset is a sensible default.
7. **FadeIn wrapper** — small abstraction over `motion.div whileInView` with sensible defaults; clean API.
8. **Two-button vocabulary** — ContactButton (gradient pill, dramatic) + LiveProjectButton (ghost outline, restrained) — works as a default pair for any portfolio CTA system.
9. **Scroll-driven horizontal marquee with passive listener** — `(scrollY - sectionTop + innerHeight) * 0.3` formula + opposite-direction rows. Easily ported.
10. **Services list pattern** — large left-aligned numeral + right-side label/desc with 1px hairlines — magazine-grade typographic list.
11. **Kanit + clamp recipe** — single-family display+body system; no mono needed for an indie portfolio.
12. **`overflowX: clip` on main wrapper** — important guardrail when using `whitespace-nowrap` on hero headline and absolutely-positioned magnet — prevents horizontal scroll without disabling vertical.

## What's NOT working

1. **21 GIFs in the marquee is a heavy payload.** GIFs are the wrong format in 2026 — each is likely 1-3MB; multiply by 21, tripled in DOM, and you're looking at 30-60MB of decorated motion that could be ~5MB as WebM/MP4. The brief says "lazy loaded" but `loading="lazy"` doesn't help GIFs that auto-play once decoded. Convert to looping silent videos with poster frames.
2. **"i'm" + curly apostrophe is a love-or-hate flex.** It signals indie craft to designers but reads as "lowercase typo" to half of regular visitors. Combined with comma splices in the About paragraph, the voice is consistently casual — but a client who wants formal polish would bounce.
3. **"Price" in nav with no Pricing section** — nav link appears to have no anchor target in the spec. Either rename to "Services" or add a pricing section.
4. **No `prefers-reduced-motion` handling mentioned anywhere.** The Magnet, AnimatedText, sticky-stacking, and marquee are all motion-heavy. A meaningful subset of users will not tolerate this.
5. **Headline uses `whitespace-nowrap` at 14-17.5vw** — at very narrow viewports the headline will demand the magnet portrait sit behind cropped text. The brief doesn't show how this behaves on `<375px` screens.

## Steal-list for future builds

- **Hero recipe:** Kanit-black `clamp()` headline + `.hero-heading` linear-gradient text-clip + absolutely-centered Magnet-wrapped portrait + 5-step FadeIn stagger (0, 0.15, 0.35, 0.5, 0.6).
- **Section rhythm recipe:** Alternate `bg #0C0C0C` ↔ `bg #FFFFFF` sections with `rounded-t-[40-60px]` + negative-margin overlap to stitch them visually.
- **Motion recipe — scroll marquee:** Passive scroll listener → `(scrollY - sectionTop + vh) * 0.3` → opposite-direction rows with `willChange: transform`.
- **Sticky-stacking cards recipe:** `scale = 1 - (n - 1 - i) * 0.03` + `top: i * 28px` + `h-[85vh]` per-card container + `sticky top-24 md:top-32`.
- **Magnet recipe:** `padding 150, strength 3, transform 0.3s ease-out (active), 0.6s ease-in-out (inactive), willChange: transform`.
- **Char-by-char scroll text recipe:** `useScroll` offset `['start 0.8', 'end 0.2']` + per-char opacity 0.2 → 1 + invisible placeholder + absolute-positioned animated span.
- **Type recipe:** Kanit black/medium/light + uppercase + tracking-tight on display, tracking-wide on body + `clamp(3rem, 12vw, 160px)` for h1s.
- **Button vocabulary:** Filled gradient pill (4-stop magenta-orange) with inner glow + faux double-border outline / Ghost pill with `bg-text/10` hover tint.
- **Color recipe (indie dark portfolio):** Bg `#0C0C0C` + text `#D7E2EA` + headline gradient `#646973 → #BBCCD7` + one CTA gradient (4-stop, ~123°). No other hues.

## Open questions

1. Does "Price" in the nav anchor anywhere? The spec doesn't define a Pricing section.
2. How does the magnet portrait behave on touch devices where there's no cursor? Brief doesn't specify a fallback.
3. Are the marquee GIFs the actual file format used, or did the source repository convert to WebM/MP4 with `.gif` URLs preserved as cache keys? Worth confirming if rebuilding.
4. What's the relationship between this site (`shrug-person-78902957.figma.site`) and motionsites.ai? Is one tool consuming another, or are both outputs of the same upstream generator?
5. Is there a real "Jack" or is this generator-generated personality? The marquee referencing other batch items strongly suggests synthetic.

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
