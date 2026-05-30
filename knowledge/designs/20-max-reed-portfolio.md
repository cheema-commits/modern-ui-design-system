# Max Reed Portfolio — Design Extraction

**Source:** User paste, batch 1, item 20 of 56
**Captured:** 2026-05-29
**Category:** Personal portfolio / Designer features section
**One-line essence:** Mixed-media bento where each cell picks its own material.

## First impression

The first read is a confident, considered grid — three columns of self-contained mini-stories sitting on a deep `#0a0a0a` field. The page doesn't shout. The headline is sized down (peaks at `text-[44px]`) so the cards can carry the weight, which inverts the now-tired "big editorial hero" instinct. The eye lands on the bento because the type defers — a deliberate choice that says "look at the work, not the wrapper."

What stops the scroll is the *material variety*: a video card with timeline overlay, a teal noise-textured quote card, a centered "10M+" billboard, two opposite-direction icon marquees, and a contact card. Five distinct surface treatments inside one grid, all unified by a single corner radius (`rounded-2xl`) and a shared liquid-glass language. This is the first design in the batch where bento feels *material-aware* — every cell has chosen its own substrate (video, noise-on-teal, plain black, marquee). It reads like a small magazine spread rather than a feature wall.

The teal `#324444` is the surprise. It's a dusty, drained teal — sits between charcoal and forest, no obvious mid-2020s reference. Paired with the noise overlay at opacity 0.55 soft-light, it gets a film-grain warmth that pure CSS color never has. That single decision (pick an unusual surface hue, then run grain over it) is the whole craft moment.

## Layout & composition

The structural backbone is a `grid-cols-1 md:grid-cols-2 lg:grid-cols-3` with `gap-4 md:gap-5`, sitting inside a section padded `px-4 sm:px-6 md:px-10 lg:px-14 py-6 sm:py-8 md:py-10` and constrained to `lg:h-screen`. The viewport-height constraint is unusual — most bento sections grow as tall as their content needs. Here the designer has committed to "fit in one screen on desktop," which forces a discipline: every card has to earn its slot, no padding-out with filler.

Header is asymmetric: a `max-w-3xl` left block (heading + paragraph) and a single right-aligned liquid-glass CTA pill. This is a 70/30 visual split rather than 50/50, and it works because the CTA is the *destination* not the partner — your eye reads the intro then drops to the cards.

The bento itself is a careful asymmetric composition:

- **Column 1** holds a single full-height card (the Background/Timeline card). This is the "anchor" — biggest single canvas, holds the most narrative content (the career story).
- **Column 2** is a 2-row stack with `md:grid-rows-[auto_1fr]` — the Client Voice card on top (auto-sized to fit the quote) and the 10M+ billboard below (taking remaining space). This is the *softest* column visually: one teal-textured cell, one centered display number.
- **Column 3** is also a 2-row stack — Daily Software (with the two marquees) on top, Reach Me contact card on bottom.

What's clever here is that the 1-2-2 cell distribution (1 tall card + 4 stacked cards) creates a magazine feel without resorting to true varied tile sizes. Column 1's single card is your "feature article," columns 2 and 3 are your "sidebar items." This is a poor-man's modular bento that's *easier to build* than true varied tiles but reads with the same rhythm.

The career timeline inside Column 1 uses `grid-template-columns: [auto_auto_1fr_auto]`, which is the standout grid trick of this design. Four columns — Year (auto), Sparkle separator (auto), Role (1fr — eats remaining space), Company (auto) — laid out in a single grid so years align vertically, sparkles align vertically, companies right-align. This is more efficient than four separate flex rows, and the `1fr` on the Role column means longer titles wrap gracefully without breaking alignment. Reusable pattern for any timeline/log/history list.

## Typography

Inter throughout, with system fallback. Single family, weight as the only differentiator — Emil's "two weights total" principle held.

- **Section heading** ("Hi, I'm Max Reed!"): `text-[28px] sm:text-3xl md:text-4xl lg:text-[44px]`, `leading-[1.15]`, `font-normal`, `tracking-tight`. Notably *not* bold. Personal portfolios usually push to font-bold or font-semibold at this size — keeping it `font-normal` with negative tracking gives a quieter, more editorial voice. The `tracking-tight` is doing the work that weight would otherwise do.
- **Body paragraph**: `text-sm md:text-[15px]`, `leading-[1.6]`, `text-white/60`, `max-w-3xl`. Standard humanist body. The 60% opacity (not 70 or 80) is the precise call — pushes the body into secondary visual weight without making it unreadable.
- **Section labels** ("BACKGROUND", "CLIENT VOICE", "DAILY SOFTWARE", "REACH ME"): uppercase, `tracking-[0.22em]`, `text-[11px]`, `text-white/70`. This is high-tracking, low-size, all-caps — the classic editorial "kicker" pattern. The Sparkle icons flanking each label give them a delicate emblem quality. `0.22em` tracking is on the wider end of the +0.05–0.10em recommendation, which works because the labels are so short (one or two words).
- **10M+ billboard**: `text-5xl sm:text-6xl md:text-7xl lg:text-[88px]`, `font-light`, `tracking-tight`, `drop-shadow`. This is the loudest type on the page, and again *font-light* not bold. The drop-shadow lifts it off the video background. Restraint where excess would be obvious.
- **Quote**: `text-[13px] sm:text-[13.5px]`, `leading-[1.6]`, `text-white/85`. Tight body size with comfortable leading and high contrast (85% opacity). Attribution sits at 60–70% opacity below.

The discipline is "everything is Inter; let weight, size, and opacity do hierarchy." Three opacity values (60%, 70%, 85%) and two weights (normal, light) cover the whole page.

## Color

This is the strongest palette in the batch so far because it's *restrained but specific*.

- **Background**: `#0a0a0a` — modern cool near-black. Not true `#000`; allows the cards to register as elevated.
- **Surface — neutral cards**: `bg-black` (`#000`). Counter-intuitively, the cards go to true black while the page background is `#0a0a0a`. This *inverts* the conventional "elevated = lighter" rule. The cards read as elevated because they hold video, and their darker edge against the lighter ground creates a depth-by-recession effect — the cards feel like cutouts into a darker space.
- **Surface — accent cards**: `#324444` (teal/slate-blue) on the Client Voice and Reach Me cards. In OKLCH this lands around `oklch(28% 0.02 200)` — very low chroma, mid-lightness, sitting at the cyan/teal boundary. It's an *unusual* color choice: not the default Linear-purple, Vercel-blue, or Stripe-gradient — and not a brown/beige warm neutral either. It's a *muted retro-industrial* hue that gives the design a specific personality.
- **Type**: white with opacity steps (`/85`, `/70`, `/60`) — the modern "no real white, no real gray" approach. Avoids the harsh of pure `#fff` on near-black.
- **Iconography**: lucide-react at `strokeWidth 1.5` (the contemporary default — `2` is too heavy, `1` is too fragile).

The crucial decision: teal `#324444` cards are not random splashes of color, they're *paired by function*. The two teal cards are both "communication" cards (a client quote, contact details). The other cards (career history, stat, software stack) sit on video or black. Color carries semantic weight — accent surface = "interaction with people."

The noise overlay (opacity 0.55, mix-blend-mode soft-light) on teal cards is the polish moment. Pure `#324444` reads flat and slightly cheap. Noise at 0.55 soft-light shifts it into a film-grain, paper-like material. This is the texture trick that separates a designer portfolio from a Tailwind template.

## Motion

The motion budget is small, focused, and *legible*.

- **Two marquees** in the Daily Software card. Row 1 scrolls left at `22s` linear infinite (`marquee-left` keyframe). Row 2 scrolls right at `26s` linear infinite (`marquee-right`). The 4-second speed difference is the key choice — same-speed marquees feel mechanical and stop being interesting after 3 seconds. Different speeds give continuous novelty: tile pairings shift, the rows feel alive. 22s and 26s are both slow enough to read individual tiles (not a blur), fast enough to feel motion (not a slideshow).
- **Translate by `-50%`** on the marquee container, with content duplicated for seamless loop. This is the right approach — `translateX(0)` to `translateX(-50%)` over a duplicated list creates an infinite scroll with no jump. GPU-composited via transform only.
- **Edge fade mask**: `[mask-image:linear-gradient(to_right,transparent,black_8%,black_92%,transparent)]`. The marquee content fades out at 8% on the left and 92% on the right — softens the hard cut at the card edge, makes the scroll feel like it's "coming from" and "going to" off-screen rather than appearing/disappearing at the boundary. This is a textbook craft detail; without it the marquee feels cheap.
- **Background videos** in three cards (Column 1, 10M+ card, Daily Software card) — `autoPlay loop muted playsInline`, `absolute inset-0 object-cover`. Ambient motion, not narrative. The videos are decorative texture, not focal content.

No hover states are specified in the brief, which is a gap (see Open Questions). No scroll-driven reveal. No entrance animation. The motion is *ambient* — it lives in the page, you don't trigger it. This is the right call for a designer portfolio: the work should feel "always-on," not waiting for the user to perform.

`prefers-reduced-motion` is not addressed in the CSS — three autoplay videos and two marquees would all need fallbacks. This is the one accessibility gap.

## Interaction patterns

- **Liquid-glass CTA button** ("Let's Team Up Today"). The `.liquid-glass` class uses a stack of techniques: `background: rgba(255,255,255,0.01)` (near-transparent fill), `backdrop-filter: blur(4px)` (sample what's behind), `box-shadow: inset 0 1px 1px rgba(255,255,255,0.1)` (top highlight), and a `::before` pseudo-element with a *gradient mask* that paints a 1.4px bright border only on the top and bottom edges (180deg gradient, brighter at 0% and 100%, transparent in middle). This last bit is the modern "highlight reflection" trick — borders are not uniform width, they fade in/out to mimic light catching the rim of a glass tile.
- **Mask-composite XOR** on the liquid-glass border: `-webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); mask-composite: exclude`. This carves a 1.4px ring out of the gradient fill — the gradient only shows in the *padding* area, leaving the inner content untouched. This is how you get "gradient border with regular fill" without SVG.
- **Software icon tiles** also use `.liquid-glass`. They're `h-14 w-14 md:h-16 md:w-16 rounded-xl` — small square chips floating in the marquee. The same border-highlight effect applies, scaled down. Using the icon library (lucide-react) *as decorative tiles* rather than as labels/links is the inventive move.
- **ArrowUpRight icon button** (top-right of Reach Me card) — `h-9 w-9 rounded-full`. Standard "this is a link" affordance.
- The header CTA and the email/phone fields are presumed clickable but the brief doesn't specify hover/focus styles.

The page is mostly a *display* of work rather than an interactive surface — appropriate for a portfolio features section.

## Information architecture

The bento tells a complete designer story in one viewport:

1. **Who** (header) — name, tagline, location, decade-of-experience claim, CTA to engage
2. **Background** (Column 1) — career timeline as proof
3. **Voice** (Column 2 top) — third-party validation via client quote
4. **Scale** (Column 2 bottom) — quantified impact ("10M+ raised for startups")
5. **Tools** (Column 3 top) — daily software stack as personality signal
6. **Contact** (Column 3 bottom) — direct lines for engagement

This is the *complete designer pitch* in a single screen: identity, history, validation, scale, taste, reachability. Each cell does one job. The cards have semantic labels ("BACKGROUND", "CLIENT VOICE", "DAILY SOFTWARE", "REACH ME") that act as a navigation/scanning system within the bento — a visitor can read just the labels and understand the structure.

The 10M+ card is the *only* metric, sitting in the soft visual center of the layout. If you had three metrics you'd dilute it; one metric becomes a *headline within the bento*. Restraint as signal.

The career timeline uses three rows: 2023-Now / 2020-2023 / 2017-2020. Three is the right number — enough to show a decade of progression, few enough to read in one glance. A longer CV doesn't belong in a features section.

## Copy & voice

The voice is *quietly confident, slightly literary*. No emojis, no exclamation marks except the one in "Hi, I'm Max Reed!" (which softens the entry).

- "A London-based independent creator shaping sharp visual systems, web-ready products, and story-first campaigns. With a decade of craft behind me, I help ideas move with focus and intention." — Notice the verbs: *shaping*, *help ideas move*. Active but not aggressive. "Story-first campaigns" is the most "designer-portfolio" phrase, but balanced by the plainer "web-ready products." The closing "with focus and intention" is the designer-poet tone.
- "Let's Team Up Today" — CTA copy. "Team Up" is warmer than "Hire me" or "Contact." "Today" gives gentle urgency without screaming.
- "Max reshaped our image with a degree of finesse and vision that surpassed what we'd hoped for. The process felt graceful, and the outcomes speak for themselves." — Client quote. Word choices like *finesse*, *graceful*, *surpassed* are doing the heavy lifting. This is the language of premium service work, not SaaS.
- "Raised for startups" — Plain caption under the 10M+ stat. Single phrase, no claim about *what kind* of raised (funds? attention?), which is a slight ambiguity but plausibly intentional.
- "Freelance Creative · Solo Studio", "Head of Brand Design · Rove Studio", "Visual Stylist · Ember Works" — role/company pairs. Roles trend toward *creative direction* nouns (Stylist, Designer, Creative) rather than IC labels.

The voice consistency across cells is strong. Every line could be read aloud at a dinner party.

## Tech signals

Identifies the stack confidently:

- **React + TypeScript + Tailwind CSS** — the modern marketing/portfolio baseline
- **lucide-react** for icons — the open-source contemporary default (replaced heroicons for many teams)
- **Inter** via system fallback — open-source humanist sans
- **Custom CSS in index.css** for the bespoke effects (liquid-glass, marquee, noise-overlay) — Tailwind for layout, hand-written CSS for the texture moments. Correct division of labor.
- **CloudFront-hosted MP4s** for video backgrounds — three different videos, all from the same user bucket, suggesting these are generated/curated assets specific to this portfolio
- **Inline SVG via data URI** for the noise filter — no `/noise.svg` asset, no PNG, no `<svg>` element in the DOM. The SVG is base64-free, URL-encoded, embedded right inside `background-image: url("data:image/svg+xml;utf8,...")`. This is a self-contained CSS file with zero external asset dependencies for the texture layer.
- **`feTurbulence` + `feColorMatrix`** in the inline SVG. `baseFrequency='0.85'` is high-frequency noise (small grain particles). `numOctaves='3'` adds layered detail without becoming chaotic. `stitchTiles='stitch'` makes the noise tile cleanly when the 240×240px element repeats. The `feColorMatrix` with `0 0 0 0 1` rows pushes all output to white, and the final `0 0 0 1 0` row passes alpha through — so the SVG renders as white-on-transparent noise, which then blends via `mix-blend-mode: soft-light` over the teal card to produce film grain.
- **CSS `@keyframes` + `animation` declarations** for marquees — no JS scroll handler, browser-native infinite animation.
- **CSS mask-image** for both the marquee edge fade and the liquid-glass border carve — `mask-composite: exclude`/`xor` is broadly supported now (Safari with `-webkit-mask-composite: xor` prefix included).

This is a *no-build-tool-required* effects layer. Everything except the videos lives in CSS and SVG. A designer working in vanilla HTML could lift this CSS file directly.

## What's reusable

1. **Inline SVG fractalNoise via data URI** — the killer reusable pattern of this design. One CSS rule (`.noise-overlay::after`) gives any card a 0.55 soft-light grain texture. No asset, no build step, works in every browser. Drop into any project. Vary `opacity` (0.3 for subtle, 0.6 for heavy), vary `baseFrequency` (0.6 for chunkier grain, 1.2 for finer), vary `mix-blend-mode` (`soft-light` for warmth, `overlay` for contrast, `multiply` for darker).
2. **Two opposite-direction marquees with edge fade** — `animate-marquee-left 22s` + `animate-marquee-right 26s` + the `mask-image` linear gradient. The speed *delta* is what gives it life. Reusable for logo walls, tag clouds, feature ribbons, anything that wants ambient motion.
3. **Liquid-glass border via gradient + mask-composite XOR** — `.liquid-glass` with the `::before` pseudo carved by `mask-composite: exclude`. Gradient-border-with-regular-fill without SVG. Use anywhere a glass tile needs a "light catching the rim" effect.
4. **Career timeline as `[auto_auto_1fr_auto]` 4-col grid** — vertically aligned year/separator/role/company list. Reusable for any history, log, or changelog.
5. **Sparkle-flanked section label** — `[Sparkle] LABEL [Sparkle]` with tracking-[0.22em] and text-white/70. Mini-emblem pattern for sectioning a single card.
6. **Bento-card-as-billboard** — one cell of a grid is entirely occupied by a centered display number with a one-line caption. Use when you have one metric that deserves all the attention.
7. **Mixed-media bento** — some cells use video bg, some use noise-on-color, some plain. Material variety inside a unified grid. The unifier is the corner radius and the section-label pattern; the variety is the surface treatment.
8. **Lucide icons as marquee content** — icon library as decorative tiles instead of inline labels. Works because the icons are recognizable to the target audience (designers know Figma/Framer/Palette).

## What's NOT working

- **No `prefers-reduced-motion` fallback** on the marquees or the autoplay videos. Three autoplay video backgrounds will trigger motion-sensitive users. The marquees are the entire content of the Daily Software card — if motion is paused, that card needs a static fallback (a grid of icons, perhaps).
- **Three autoplay video backgrounds in one viewport** is heavy. Three CloudFront MP4s loading simultaneously will hurt LCP and TTI. There's no `poster` attribute mentioned, no lazy-loading strategy, no `preload="none"` fallback. On a slower connection this section could feel broken before any video starts playing.
- **No hover states specified**. The CTA, the icon button, the email/phone lines, the software tiles — none have interaction states in the brief. A portfolio that doesn't communicate "you can hover/click this" feels flat.
- **No focus-visible states** mentioned. The CTA is the only obviously focusable element, but its focus ring isn't defined. Accessibility risk.
- **Section label tracking at `0.22em` is wide** — at `text-[11px]` it's borderline (the recommendation is `+0.05em` to `+0.1em` for caps). For two-word labels like "DAILY SOFTWARE" this might break the word into individual letter-clusters that hurt scanning. Worth testing.
- **The 10M+ caption is ambiguous**. "Raised for startups" — raised funds? raised brand awareness? raised eyebrows? In a designer portfolio context this is plausibly creative-budget raised, but a designer who *raised funds* is unusual. A more specific caption (e.g., "Brand value raised for startup clients") would clarify.
- **The whole section is locked to one viewport (`lg:h-screen`)** which only works if the screen is tall enough. On a 13" laptop at 1366×768, the bento will be compressed; on a 32" 4K display, the cards will have awkward empty space. Viewport-height-locked bentos are tricky.
- **The teal `#324444` color isn't documented as a token** — it's hardcoded as `bg-[#324444]` twice. Should be a `--surface-accent` variable or a Tailwind config color.

## Steal-list for future builds

1. The `.noise-overlay::after` inline-SVG-data-URI technique — verbatim copy into any project that needs texture.
2. The dual-marquee pattern with speed delta and edge-fade mask — change icons/content, keep the structure.
3. The `[auto_auto_1fr_auto]` grid for any year/separator/role/company-style record list.
4. The "bento-card-as-billboard" stat pattern (one big number, centered, font-light, drop-shadow on video bg) — perfect for hero stat callouts.
5. The teal-plus-noise surface texture as an "accent material" — instead of an accent color, use an accent *material*.
6. The `font-light` (not `font-bold`) approach to display numbers — quieter, more sophisticated. Pairs with `tracking-tight`.
7. The liquid-glass gradient-border via `mask-composite: exclude` — bring this into any glass-tile language.
8. Lucide icons used as decorative content rather than only as labels — icon library as visual ambient layer.
9. Card-level material choice within a bento — let each cell pick video / noise-on-color / plain / glass, unified by corner radius and label treatment.
10. The 70/30 header split (intro text left, single CTA right) — confident asymmetric default.

## Open questions

1. What does each card *do* on hover? The brief is silent on interaction states. Are software tiles linkable? Does the 10M+ card animate the number on scroll into view? Does the client quote rotate to a second quote on a timer?
2. Is the email/phone in the Reach Me card clickable (`mailto:`, `tel:`)? The ArrowUpRight icon suggests yes, but it isn't specified.
3. What's the `prefers-reduced-motion` fallback for the marquees and videos? Static poster images for videos, paused marquees with a 4-column grid?
4. Is the `lg:h-screen` constraint intentional, or is the section supposed to flex when the bento needs more height? On tall screens this may leave dead space.
5. Are the three CloudFront video URLs the *final* assets, or placeholders? Their generated-looking filenames suggest they might be temporary.
6. What does this section look like on mobile (`grid-cols-1`)? Does the 10M+ card still fit, or does the billboard text shrink awkwardly?
7. Is there an "About" or "Work" section above/below this on the full portfolio page? A features section without context (a top hero, a project grid below) reads as a fragment.
8. Does the noise pattern shift on scroll or stay static? Static is correct for the brief but worth confirming.
9. Are the lucide icons in the marquees meant to be *the actual software Max uses* or a curated subset? Some are software-specific (Figma, Framer) but others (Palette, PenTool, Layers, Wand2) are generic design icons. The mix might dilute the "this is my actual stack" signal.
10. The career timeline shows roles ending in 2017 — what about 2013–2017 if Max has "a decade of craft"? Either the timeline is selective (fine) or there's a gap (worth surfacing).

---
*Analyzer: design-analyzer (max-depth)*
