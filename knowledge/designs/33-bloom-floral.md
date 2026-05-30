# Design #33 — Bloom (AI Plant/Floral Design Platform)

**Stack signal:** Poppins + Source Serif 4 over CloudFront looping video, strict grayscale, two-tier liquid glass, 52/48 split panel, lucide-react icons.

---

## First impression

You expect glass-over-video to read "tech demo" — the genre is exhausted. Bloom flips that expectation in two moves. First, the split: instead of a centered hero floating in the middle of the canvas, the hero gets a 52% left panel with its own `liquid-glass-strong` shell (`absolute inset-4 lg:inset-6 rounded-3xl`), and the right 48% becomes a sidebar of stacked glass cards. You're not looking at a hero — you're looking at an editorial spread. The video still plays through it, but the surface has structure.

Second, the discipline: the entire surface is HSL `0 0% X%`. No purple, no warm wash, no botanical green even though the product is literally about plants. Every accent that wants to exist gets translated into opacity (`text-white`, `/80`, `/60`, `/50`). The result is a hero that looks like a typographer made it after watching the video on mute — the chrome doesn't compete with the moving image, it lets the image do the color work.

The italic "spirit" word does the most lifting in three syllables. Source Serif 4 inside a Poppins headline at `text-6xl lg:text-7xl, tracking-[-0.05em]` is the kind of micro-decision that separates a Dribbble screenshot from something that has been actually designed. Within two seconds you've registered: AI, premium, editorial, considered.

## Layout

**The split is the move.** `flex` row, `min-h-screen`, left `w-[52%]`, right `w-[48%]` (`hidden lg:flex`). The 4% asymmetry matters more than people credit — a 50/50 split reads ambivalent, but 52/48 commits to a primary side without abandoning the secondary. The left panel is the **stage**; the right panel is the **wings**.

**Left panel architecture.** A single `liquid-glass-strong` overlay at `absolute inset-4 lg:inset-6 rounded-3xl` defines the stage. Inside the stage there are three vertical zones:

1. **Top nav row** — logo + wordmark on the left (`/logo.png` 32×32, "bloom" semibold 2xl tracking-tighter white), "Menu" pill on the right.
2. **Hero center** (flex-1, vertically centered) — 80×80 logo, h1, CTA, three feature pills.
3. **Bottom attribution block** — "VISIONARY DESIGN" eyebrow, italic-mixed pull quote, "MARCUS AURELIO" with flanking horizontal lines.

Notice the rhythm: chrome → narrative → attribution. It reads like a poster — masthead at top, lead at middle, byline at bottom — and that's a deliberate choice. Bloom is selling **taste**, so the page presents itself as a designed artifact, not a SaaS landing.

**Right panel architecture.** This is where the design gets ambitious. Four stacked elements, top to bottom:

1. Social icon pill (Twitter / LinkedIn / Instagram + ArrowRight) + Account button (Sparkles icon).
2. Small Community card (`w-56`) — "Enter our ecosystem."
3. `mt-auto` pushes the next block to the bottom.
4. An **outer** `liquid-glass-strong` container at `rounded-[2.5rem]` holding **inner** glass cards: side-by-side "Processing" (Wand2) and "Growth Archive" (BookOpen), then a wide flower-thumbnail card with "Advanced Plant Sculpting" + a `+` button.

That outer-container-with-inner-cards is the secret weapon. You get **glass-on-glass-on-video** stacking — three depth tiers visible at once. Each level is `backdrop-filter: blur(...)` over the level below, so the eye gets explicit Z-axis hierarchy without a single shadow.

**Spacing language.** The brief says `--radius: 1rem` (16px) as the base token, but specific elements lift to `rounded-3xl` (24px) for cards and `rounded-[2.5rem]` (40px) for the outer right-panel container. Larger radius = higher tier. Pills stay `rounded-full`. Stage panel uses `rounded-3xl`. This is the kind of radius-as-hierarchy detail that reads "designed" not "themed" (per `modern-web-design.md` principle 9).

## Typography

**Two families, three voices.** Poppins for everything except the italic emphasis, Source Serif 4 for the italic emphasis only. The brief is explicit: Source Serif 4 is used **only** inside `<em>`, `<i>`, or `.italic` within h1–h3. That's a tight rule — no body serif, no caption serif, no footer serif. The serif appears for two words and disappears.

**Heading recipe.** h1 is `text-6xl lg:text-7xl` (60px → 72px), `tracking-[-0.05em]`, `font-weight: 500`. The 500-weight is unusually restrained for display — most heroes default to 600 or 700. Pulling it back to 500 plus tight tracking creates a "magazine cover" feel rather than a "marketing site" feel. Per `typography.md`, display tracking should be -0.04em at 64px → -0.06em at 128px; -0.05em at 72px lands exactly on the curve.

**The italic switch.** `"Innovating the / spirit of bloom AI"` — the line break is deliberate, and "spirit" (or "spirit of bloom AI" depending on which span gets the class) gets `font-serif text-white/80`. Same technique as Aethera #04, Velorah #05, Asme v3 #16, Mindloop #26 — but Bloom is the first to use **Source Serif 4** specifically. Source Serif 4 has more contrast and more old-style character than Reckless or Tobias, which makes the italic feel hand-set rather than digitally generated. It also has true-italic forms (not oblique), so the angled letters read as a deliberate voice change, not a tilt.

The white/80 opacity drop on the italic is a quiet hierarchy trick — the serif word becomes *less* present, not more. Counterintuitive. Italic usually emphasizes; here it whispers.

**Hierarchy via opacity ramps.** This is the master move. Instead of color tokens (`text-foreground`, `text-muted-foreground`), Bloom uses opacity steps on white:

- `text-white` — primary, headings, CTAs
- `text-white/80` — italic emphasis, secondary copy
- `text-white/60` — tertiary, supporting labels
- `text-white/50` — eyebrows, attribution metadata

That's a four-step ramp with zero color decisions. It maps cleanly to Radix's 12-step model (steps 8 / 11 / 12) but compressed into opacity space because there's a video behind everything. Color tokens would fight the video; opacity steps blend into it.

**Eyebrow + caps.** "VISIONARY DESIGN" sits at `text-xs tracking-widest uppercase text-white/50`. Per `typography.md`, caps need spacing (+0.05em to +0.1em). `tracking-widest` is Tailwind's 0.1em — at the strong end of the recommended range, which is right for the very small (xs ≈ 12px) size.

**Pill type.** The three feature pills (`text-xs text-white/80`) reuse the eyebrow size but drop the caps and tighten the tracking. So caps-xs-white/50 = metadata, lowercase-xs-white/80 = features. Same size, different roles, differentiated by color and case — exactly the hierarchy-without-size move from `layout-and-composition.md`.

## Color

There is no color. That is the system.

**HSL `0 0% X%` only.** The brief is unambiguous: all CSS variables are pure grayscale in HSL form (hue 0, saturation 0, lightness varies). No `oklch(0.6 0.04 270)` warm tints, no near-black-with-blue-tint Apple-style move. Pure value-only.

**Why it works.** Glass over video means the canvas already has saturation, hue, and motion. Adding a brand color would compete; adding a tint would muddy. The grayscale chrome becomes a **neutral mounting surface** that lets the video carry all the color. The page is colored — by the video — but the chrome is monochrome by discipline.

**Per `color-systems.md` "black-and-white-plus-one-accent" pattern**: Bloom takes it further and removes even the one accent. The accent is the video itself. The chrome holds the line.

**Light surface vs strong surface.** Two glass tiers double as a value system:
- `.liquid-glass`: `rgba(255,255,255,0.01)` background, `backdrop-filter: blur(4px)` — barely there, used for chips, social icons, pills.
- `.liquid-glass-strong`: same structure, `blur(50px)`, plus `4px 4px 4px rgba(0,0,0,0.05)` drop shadow — opaque material, used for hero panel, CTA, outer right-panel container.

12.5× the blur, plus a real shadow. The strong tier reads as "physical material"; the light tier reads as "label printed on the underlying material." That's a clean material hierarchy without ever picking up a color.

**Inset highlights.** Both tiers have `inset 0 1px 1px rgba(255,255,255,0.1)` (or `0.15` for strong) — the top-edge highlight that gives glass its "wet" look. This is the Apple Liquid Glass tell — the highlight implies overhead lighting, which implies dimensionality, which implies real surface.

## Motion

**Restrained, transform-only, GPU-safe.** Per `motion-and-microinteractions.md`'s rule (transform + opacity only), Bloom limits itself to:

- `hover:scale-105` on interactive elements (5% lift, "decisive" range per the foundations doc)
- `active:scale-95` on the CTA (compression-on-press feedback)
- `transition-transform` and `transition-colors` (the only two transition properties)
- Social icon links: `text-white hover:text-white/80 transition-colors` — a tiny opacity drop on hover

That's the entire JS motion budget. Everything else is the **video** doing the heavy lifting in the background, plus the inherent shimmer of `backdrop-filter` reacting to it. The chrome itself is nearly motionless — and that's correct, because motionless chrome is the contract that lets the video read as "the thing in motion."

**The video as ambient motion.** The CloudFront URL (`d8j0ntlcm91z4.cloudfront.net/...51473149-4350-4920-ae24-c8214286f323.mp4`) signals the motionsites batch — same delivery pattern as previous designs. Looping, muted, autoplay. The page never "introduces" itself with an entrance animation because the video already is the entrance.

**Implicit: `prefers-reduced-motion`.** The brief doesn't say it, but the implementation should pause the video for users with reduced-motion preferences (replace with a still frame). Not optional per foundations doc principle 5.

**What's missing from motion (intentional).** No scroll-driven reveals, no stagger entrances, no parallax. That's a feature, not a gap. The page is a single screen; scroll-driven motion would imply more page below, which there isn't (or shouldn't be — see Open Questions).

## Interaction patterns

- **Hover lifts.** `hover:scale-105` across pills, buttons, cards. Consistent character.
- **Active compression.** Only the CTA uses `active:scale-95`. The visible feedback distinguishes the primary action from secondary ones — pressing the CTA *feels* like pressing it.
- **Icon-in-circle.** Inside the CTA, the Download icon sits in a `w-7 h-7 rounded-full bg-white/15` circle. Reusable pattern: any icon meant to read as "tappable target" gets the white/15 circle. Compare to the social icon containers at `w-8 h-8 rounded-full bg-white/10` — same pattern, one size up, one opacity tier down.
- **Pill-as-tag.** The three feature pills aren't navigation, they're labels. No hover affordance beyond the global `hover:scale-105` — and that's right. If they were links you'd add `transition-colors`; since they're tags, the lift alone reads as "yes this is a real element" without promising a click destination.
- **Plus button as quiet CTA.** The `+` button on the "Advanced Plant Sculpting" card is a secondary action — explicit but not loud. It uses the same glass pill but no icon-in-circle, so it sits one tier below the main CTA.

## Information architecture

**Single-screen, multi-zone.** No scroll, no sections, no footer-as-designed-section. The entire IA happens in one viewport, organized by panel.

**Left panel = brand pitch.** Logo → headline → CTA → feature tags → quote-with-attribution. That's a complete narrative: who, what, why, how, who said. The Marcus Aurelio attribution makes the page feel curated, like there's a person with taste behind it.

**Right panel = product surface.** Social → community → product feature grid. This is where someone who's already sold scrolls their eyes to — proof that there's a real product with real surfaces, not just a marketing splash. The Wand2/BookOpen pair signals AI + library; the flower thumbnail anchors the product visually.

**Per `layout-and-composition.md`**: this is a **split hero**, but the right side isn't a single supporting visual — it's a mini-bento of glass cards. The result is "split hero + bento sidebar," which is rarer than either alone and reads more confidently than either.

## Copy & voice

- **Headline:** "Innovating the spirit of bloom AI" — not "AI-powered floral design platform." Poetic over functional. The italic on "spirit" lands the word in the reader's head as a value claim, not a feature.
- **CTA:** "Explore Now" — passive verb that fits the gallery framing. A SaaS would use "Get Started" or "Try Free." Bloom is selling browsing, not signup.
- **Feature pills:** "Artistic Gallery / AI Generation / 3D Structures" — three nouns, no verbs. Categories, not benefits.
- **Eyebrow:** "VISIONARY DESIGN" — borrows magazine vocabulary. Self-conscious, but consistent.
- **Quote:** "We imagined a realm with no ending." — italic-mixed pull quote. The "no ending" reads as "infinite generation" without saying it.
- **Author block:** "MARCUS AURELIO" flanked by horizontal lines. The lines are a print-attribution device (think editorial bylines). A web-native version would use a colon or a divider; Bloom uses two flanking rules, which immediately reads "printed."

Voice tone: museum wall text, not product marketing. That's defensible if the product delivers — but it raises the bar for what the next page has to look like.

## Tech signals

- **lucide-react icons.** `Sparkles, Download, Wand2, BookOpen, ArrowRight, Twitter, Linkedin, Instagram, Menu` — standard React stack.
- **Tailwind class composition.** Arbitrary values like `w-[52%]`, `text-[0.7rem]`, `tracking-[-0.05em]`, `rounded-[2.5rem]` — JIT-compiled Tailwind v3+ or v4.
- **`@layer components`.** Both glass classes defined in the components layer — reusable across the codebase, not one-off inline styles.
- **CSS `::before` for borders.** The gradient-border-via-pseudo trick (`-webkit-mask-composite: xor; mask-composite: exclude;`) is the modern way to get a non-uniform border without an actual `border` property. Same browser support as `backdrop-filter` (~95% in 2026 per `color-systems.md`).
- **`background-blend-mode: luminosity`.** On the light glass tier — strips chroma from the background while preserving lightness, which is exactly what you want when the background is a colored video and you want the chrome to neutralize it.
- **CloudFront video host.** Same `d8j0ntlcm91z4.cloudfront.net` bucket from prior designs in this batch — consistent infra signal.

## What's reusable

1. **`liquid-glass` + `liquid-glass-strong` tier system.** Drop into any project that has a strong background (video, gradient, photo) and you have a working material hierarchy. The two-tier model — light for labels, strong for surfaces — generalizes to any glass system, not just over video.

2. **HSL `0 0% X%` + opacity ramps for text hierarchy.** When you can't pick a color (either because the surface is busy or because the brand prohibits color), this is the answer. white / white/80 / white/60 / white/50 is a four-step ramp that holds across light AND dark surfaces.

3. **52/48 split with glass-cards-in-glass-container.** The split-hero-with-bento-sidebar pattern. Rare, defensible, and works for any product that needs to balance editorial pitch (left) with product proof (right).

4. **The gradient-border `::before` pattern.** `mask-composite: exclude` to render a 1.4px gradient stroke without using `border:`. Works on rounded corners (where actual borders look uneven on retina), works through `backdrop-filter`, works at any radius.

5. **Italic-serif-in-sans-headline.** This is the seventh design in the batch to use it (Aethera #04, Velorah #05, Asme v3 #16, Mindloop #26, others). Source Serif 4 specifically — first appearance. Track which serif appears with which sans: Bloom's Poppins+Source Serif 4 vs prior designs' Inter+Reckless. Pairings file should grow.

6. **Author with flanking horizontal lines.** Print-attribution pattern, easy to implement with `flex items-center gap-3` + `<hr class="flex-1">` left and right. Use for testimonials, quotes, captions on gallery sites.

7. **Three pills as feature taglines (not nav).** Pills below the CTA serving as topic tags, not navigation. Lower visual weight than a feature list, higher than a single subhead.

## What's NOT working

- **The left panel's three vertical zones are tightly packed.** With logo + nav at top, headline + CTA + pills in the middle, and quote + author at the bottom, plus the `inset-6` padding, the middle hero zone has to fight for breathing room at smaller viewport heights. Below 800px tall, the layout will start to feel cramped.
- **Right panel hidden on mobile.** `lg:flex` only — under 1024px the entire right column vanishes, and with it the social icons, community card, and product feature surface. That's a lot of content to gate behind one breakpoint without a mobile fallback strategy in the brief.
- **The italic doesn't read as a brand decision yet.** It reads as a Dribbble decoration. To earn it, the rest of the site (product pages, dashboard) would need to consistently use the same italic-serif-in-sans trick at the same hierarchy level. If it only shows up in the hero, it's a tic.
- **"MARCUS AURELIO" is a stylized misspelling of Marcus Aurelius.** Reads aspirational, but also reads "we couldn't license the real quote." If this is real attribution, it should be the real spelling. If it's fictional, it should be confidently labeled as such.
- **The video does an enormous amount of work.** If the video fails to load (CloudFront hiccup, slow connection, ad-blocker), the page falls back to a black canvas with floating glass cards — and the entire color story disappears. There needs to be a static poster fallback that holds up on its own.
- **No focus states described.** The brief specifies hover and active but not `:focus-visible`. On a page this restrained, focus rings need to be designed deliberately or they'll break the grayscale discipline.

## Steal-list

- The `liquid-glass` + `liquid-glass-strong` two-tier CSS, verbatim.
- The 52/48 split with the glass shell at `absolute inset-4 lg:inset-6 rounded-3xl`.
- HSL `0 0% X%` + four-step opacity ramp for text.
- The `::before` gradient border pattern with `mask-composite: exclude`.
- `background-blend-mode: luminosity` on light glass over colored backgrounds.
- The icon-in-circle CTA pattern (`w-7 h-7 rounded-full bg-white/15` inside a button).
- The "italic-serif inside sans heading at lower opacity" hierarchy trick — specifically pull `text-white/80` on the italic span.
- The author-with-flanking-lines attribution component.
- Three-pills-as-feature-tags below the CTA.
- Radius-as-hierarchy: pill / 24px / 40px scaling with importance.

## Open questions

1. **Is there more page below the fold, or is this the entire site?** The single-screen narrative is strong but unusual. If there's a second screen, what's on it — gallery, pricing, sign-up?
2. **What's the mobile design for the right panel content?** Hiding all the social/community/product cards under `lg:flex` leaves mobile users with a thinner story. Does it collapse below the left panel, become a horizontal scroll, or get cut entirely?
3. **What does the video poster frame look like?** With the video as the only color source, the poster needs to carry the page when the video isn't playing.
4. **Is the italic serif the brand or just the hero?** Will product pages use the same Poppins + Source Serif 4 italic trick, or does the serif disappear after the landing?
5. **What's the focus ring strategy?** Pure grayscale + glass + video means a white focus ring would compete with the chrome's `text-white`. Likely needs to be a high-contrast outline that breaks the discipline once per interaction.
6. **The "MARCUS AURELIO" attribution — fictional persona, misspelling, or licensing workaround?** Affects voice credibility going forward.
7. **Source Serif 4 specifically over Reckless/Tobias/Editorial New — why?** If there's a brand reason (e.g., Source Serif 4's contrast suits the floral-organic story), document it. If it was just convenient on Google Fonts, that's a different signal.
