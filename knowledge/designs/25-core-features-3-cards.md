# Core Features (3 Gradient Cards) — Design Extraction
**Source:** User paste, batch 1, item 25 of 56
**Captured:** 2026-05-29
**Category:** Marketing 3-card feature section (static, no JS)
**One-line essence:** Three pastel radial-gradient cards as composed product tableaux.

---

## First impression

This is a quiet, content-as-composition feature section that lands as a triptych: three pastel cards in a single row, each holding one staged "scene" of the product. Where the rest of this batch leans on Framer Motion, Lottie, video, and JS-driven scroll storytelling, this design strips all that away. No animation. No hover states. No scripted reveal. The energy comes purely from **color rotation**, **gradient-clipped headlines**, and **little staged scenes** (a prompt with a cursor, an SVG illustration, a search pill over a dot grid). It reads as a Linear/Vercel-style "we're confident enough to be still" section — but with the warmth of pastel gradients instead of mono-plus-accent restraint. The radius is generous (20px on cards), the surface is one neutral (`#F4F8F9`) repeated across all three, and the type is restrained (2.75rem heading at weight 500, not the usual 600+/700+ macho display weight). It's the kind of section that earns its place by saying: *the product itself is the show — we just need to frame three of its moves.*

## Layout & composition

Container caps at **1100px** wide — narrower than the 1280–1440px marketing default in the layout foundation, which signals "editorial" rather than "dense SaaS." Body padding is asymmetric: **80px vertical / 20px horizontal**, generous breathing room without choking on small viewports.

Header block follows a strict three-line vertical rhythm: badge → title → subtitle with **16px / 12px / 50px** gaps. The 50px before the grid is the load-bearing one — it isolates the title block from the cards. Title sits at **2.75rem** (44px), subtitle at **1.125rem** (18px) with explicit `<br>` for line break control (a deliberate compositional choice over auto-wrap).

Grid is **3 equal columns, 24px gap**, breaking to 2-up under 900px and 1-up under 600px (with title scaling to 2.25rem). Each card is **fixed 340px height** with `flex-direction: column` and `justify-content: flex-end` — meaning the heading anchors to the bottom and the entire upper region becomes a stage for absolutely-positioned scene elements. This **"card as theater"** pattern (text at bottom, scene above, no flow content) is what makes each card a tableau rather than a feature list item.

Card titles get **24px padding** and `z-index: 2`, sitting above the gradient and decorative layer. Inside each card, decorative pieces are all `position: absolute` with explicit pixel coordinates (top:30px, top:180px, top:205px, top:220px, etc.) — no flex, no grid for these scenes. Pixel-perfect composition.

## Typography

**One face, three weights:** Inter at 400, 500, 600 from Google Fonts. No display variant, no mono, no serif accent. This is restrained even by the foundations' standard (which suggests Inter Display above 28pt).

- Badge: **0.75rem / 600 / uppercase / letter-spacing 1px** — the classic eyebrow caps treatment. Tracking is on the conservative end (foundations say +0.05em–0.1em for caps; this is roughly +0.083em, in range).
- Title: **2.75rem / 500 / letter-spacing -0.02em** — note weight 500, not 600/700. This is the "premium-quiet" move. Tracking matches the typography foundation's guidance (-0.02em at 32px).
- Subtitle: **1.125rem / line-height 1.5 / color #64748b** — body sizing on the larger end, slate-500 for low-contrast secondary text.
- Card heading (h3): **1.05rem / 600 / color #1e293b** — barely larger than body, but weight 600 carries it. This follows the foundation principle that "weight is stronger than size at small scales."
- Prompt box inner text: **0.8rem / line-height 1.6** — small but readable, with extra leading for the longer line.
- Pills: **0.75rem / 500–600** — caption-scale, designed to read as UI chrome inside the scene.

Hierarchy is built through **scale + weight + color**, not size alone. The title is only ~2.5× the body, but the weight contrast (500 vs 400) and the color step (slate-900 `#0f172a` vs slate-500 `#64748b`) carry the load.

## Color

The color story is the **single most reusable thing in this design**. Three cards, three different radial gradients, all converging to one shared surface color.

**Card surface base:** `#F4F8F9` — a very-near-white with the faintest cool tint. Used both as the card background AND as the convergence color for the gradient (60–100% stops). This means the gradient fades into the same surface it sits on top of — the colored hues seem to "lift off" the card.

**Gradient stops** (all `radial-gradient(circle at 50% 0%, ...)` — origin at top-center):
- **Card 1:** `#FFB347` → `#F9ED96` → `#F4F8F9` — warm orange → yellow → surface (sunset)
- **Card 2:** `#E5A1F5` → `#F8ACA0` → `#F4F8F9` — purple → coral → surface (dusk)
- **Card 3:** `#F9ED96` → `#E5A1F5` → `#F4F8F9` — yellow → purple → surface (twilight)

Each card uses a different paired hue, but the **same gradient structure** (0% → 30% → 60% → 100%, same radial origin). This is a **color rotation system**, not three separate palettes. Hues rotate; structure stays constant.

**Badge gradient (clipped text):** `linear-gradient(90deg, #F5C344, #F28482, #B567C2)` — yellow → coral → magenta. This same hue family (warm yellow, coral pink, soft magenta) is the unifying palette across all three cards' radial gradients. The badge is essentially a **mini-summary of the three card hues**, compressed into 0.75rem of clipped text.

**Card 1 prompt-box accent:** `.c1-blur-text` uses `linear-gradient(90deg, #FFB347, #E5A1F5)` — orange to lilac — clipped onto bold phrases inside the prompt. This pulls the card's gradient hues into the typography.

**Text colors:** `#0f172a` (slate-900) for title, `#1e293b` (slate-800) for card headings, `#64748b` (slate-500) for subtitle, `#475569` (slate-600) for prompt-box body. A clean slate ramp. No semantic state colors (no red, green, blue) — this is purely brand/marketing.

**Accent character:** `#a855f7` (violet-500) on the `✦` glyph in Card 1's pill button — the single saturated accent inside an otherwise pastel-soft section.

The discipline here is real: **3 gradients, 1 surface, 1 slate text ramp, 1 violet accent**. No semantic noise.

## Motion

**There is none.** Zero CSS animations, zero keyframes, zero JS-driven motion, no hover states defined. The card SVGs are static, the cursor arrow doesn't pulse, the search pill doesn't lift on hover.

This is a deliberate **counter-pattern** to most of the batch. In the foundations' framing, motion's question is "if you removed this motion, would the user lose information?" Here the answer is no for every potential motion — the scene communicates without it. Removing motion is the design choice.

Implication for a build: skip Framer Motion entirely. Skip any `scroll-driven` CSS. Skip `animation-timeline: view()`. This is a section that ships in a single CSS file and a single HTML fragment. The browser's only job is to paint.

## Interaction patterns

Effectively none. No hover, no focus styles defined for the pills or cards. The pills (`.c1-blur-text` parent, "Add more details", "Search in library") **look interactive** — they have rounded corners, borders, shadows, and microcopy that suggests action — but no behavior is wired up. They're **trompe-l'oeil UI**: decorative renders of buttons that exist inside the actual product.

This is consistent with the "card as theater" approach. The pills are props in a scene, not real UI. A user looking at this section understands: *this is a representation of the product, not the product itself.*

If building this section for production, you'd want to add at minimum a `:focus-visible` ring on any actually-interactive parent (a "Learn more" link below the section, perhaps) and respect `prefers-reduced-motion` even though no motion exists (future-proofing against later additions).

## Information architecture

Three features, presented in parallel — not sequentially. This is the classic "3-up" feature grid, but elevated.

Each card carries:
1. A **scene** (the upper 270px or so) — composed illustration of the feature in action
2. A **single-line heading** (bottom 70px, anchored by `justify-end`) — the feature name

No descriptions, no bullets, no "learn more" links. The scene **is** the description. This works because:
- Each scene is concrete enough to telegraph the feature without prose
- Card 1's prompt box + cursor literally shows the interaction
- Card 2's network illustration suggests connections (API)
- Card 3's folder + dot grid + search pill suggests library + retrieval

The header above carries narrative context: "Built for Speed & Quality" (title) and "Everything you need to go from idea to image" (subtitle). The subtitle's `<br>` puts "from idea to image" on its own line — this is the actual product positioning statement, treated as a typographic moment.

The IA is **wide and shallow**: three features, no depth. This works as a section, not a page. It assumes the visitor has already seen a hero and will see deeper content below.

## Copy & voice

- **Badge:** "Core Features" — descriptive, no marketing flourish
- **Title:** "Built for Speed & Quality" — Apple-cadence (short, Title Case, abstract benefit)
- **Subtitle:** "Everything you need to go / from idea to image" — line-broken on purpose, ends on the product's domain ("idea to image" — image-generation product)
- **Card titles:** "Smart Prompt Suggestions", "API Access", "Project Library" — direct, descriptive, no jargon
- **Prompt-box body:** "A bright, high-resolution 3D illustration of a **cheerful cartoon** of a **girl character** **centred against a** smooth blue background" — sample prompt, with bold phrases gradient-clipped to look like UI highlighting. Note the British spelling "centred" — possibly an authorial tell.
- **Pill copy:** "Add more details" (Card 1), "Search in library" (Card 3) — action-as-button-label, no period

Voice is **direct, restrained, image-AI-native**. No exclamation, no "supercharge," no "10x faster." It assumes the reader recognizes what each feature does.

## Tech signals

- **Pure CSS section.** No build step required beyond the Google Fonts link.
- **`.c1-` namespace** — every class prefixed `c1-` (c1-container, c1-badge, c1-title, c1-grid, c1-card, c1-card-1, c1-blur-text, c1-mesh, c1-folder, c1-search, c1-network-img, c1-api-visual). This is the third instance of this pattern in the batch (after `c3-` for Aura and `c5-` for design #23) — a recurring **CSS island** convention. Custom CSS escaping Tailwind (or sitting beside it) for sections with complex layered visuals.
- **R2 CDN for assets:** `pub-f170a2592d2c4a1485466404c36807be.r2.dev/viktor/...` — same bucket as design #23. The `viktor/` path suggests a shared asset folder, possibly a designer or project name. Two designs sharing the same CDN bucket strongly implies **shared toolchain or author**.
- **`background-clip: text`** (with `-webkit-` prefix) used twice — once on the badge, once on the `.c1-blur-text` spans inside Card 1. Universal support in 2026 but the `-webkit-` prefix is still ritually included.
- **Dot grid via two crossed `linear-gradient`s** (`linear-gradient(rgba(255,255,255,0.8) 1px, transparent 1px)` + same at 90deg, sized 16x16) + a `radial-gradient` mask. This is the pure-CSS dot pattern playbook — no SVG, no image, no canvas.
- **Mask compositing:** `mask-image` + `-webkit-mask-image` with `radial-gradient(circle at center top, black 0%, transparent 80%)` — fades the dot grid out at the edges. Modern mask syntax, universal support.
- **Inline SVG** for the cursor arrow and the search icon — lucide-style search (circle r=8 + line). Small enough to inline; no external icon library required.
- **Drop-shadow filter** vs `box-shadow` — the folder image uses `filter: drop-shadow` (respects PNG/SVG alpha), the cards use `box-shadow` (rectangular). Correct tool for each.

Build cost: extremely low. ~150 lines of CSS, a single HTML fragment, two SVGs from R2. Ships in a static-site build with zero JS.

## What's reusable

1. **Radial-gradient-on-card system with shared convergence surface.** Pick N hues, build N cards, all gradients fade into the same neutral. This is a near-infinite source of variety with strong system coherence. Works for any pastel/warm palette.
2. **Card-as-theater layout** — `flex-direction: column; justify-content: flex-end;` on a fixed-height card with `overflow: hidden`, then absolutely-position decorative scene elements in the upper region. The heading anchors the bottom; the scene plays above.
3. **Gradient-clipped eyebrow badge** with 90deg multi-stop gradient — `background-clip: text; -webkit-text-fill-color: transparent`. The three-hue gradient (yellow → coral → magenta) acts as a "trailer" for the section's color palette below.
4. **Trompe-l'oeil pill buttons** — render UI elements that look like buttons from the product, positioned within the card scene. Communicates what the product looks like without showing a screenshot.
5. **Pure-CSS dot grid with edge fade** — two crossed linear-gradients + radial mask. ~10 lines of CSS, no assets.
6. **Color rotation across N cards** — same gradient structure (origin, stops percentages), different hue pairs per card. Cleaner than N bespoke gradients.
7. **`background-clip: text` on emphasis spans inside body copy** — pulls section accent hues into the prose itself. Subtle but distinctive.

## What's NOT working

1. **Fixed `height: 340px`** on cards is brittle. The content fits this height by coincidence; longer headings or added microcopy would overflow or get clipped (`overflow: hidden`). A `min-height` with content-driven sizing would be more robust.
2. **All scene elements use absolute pixel coordinates** (top:30px, top:180px, top:205px). When the card scales (mobile single-column where the card likely becomes wider), the scenes don't reflow — they sit anchored to the same pixel positions, which may look stranded in a wider card. No fluid composition.
3. **No reduced-motion concern** because there's no motion — but also no hover/focus states means **zero feedback for keyboard users**. If pills are decorative, they shouldn't look like buttons; if they're real buttons, they need focus styles.
4. **No alt text spec** for the network.svg and library icon.svg images. Accessibility gap.
5. **Two of the three "buttons" are not buttons** (they're divs inside cards). Screen readers may interpret them as UI; semantic markup matters.
6. **`<br>` in subtitle** is a fragile compositional choice — fights line wrapping at narrow viewports. Would prefer to use `display: block` on spans or a flex layout for the line break.
7. **British spelling "centred"** in the prompt-box text — fine if intentional, but inconsistent with US-default "Project Library" elsewhere. Detail-level inconsistency.
8. **The pills sit at fixed top:180px / top:220px** — a few pixels of viewport variance and they collide with the heading or the gradient transition. Brittle.

## Steal-list

If borrowing from this design, take:
- The **radial-gradient color rotation system** (same structure, hue rotation per card)
- The **shared surface convergence** (`#F4F8F9` as both card bg and final gradient stop)
- The **card-as-theater layout pattern** (`justify-end` + absolute scene elements)
- The **gradient-clipped badge** as a section-opener motif
- The **dot grid via crossed linear-gradients + radial mask** — universal pure-CSS pattern
- The **trompe-l'oeil pill** as a way to show product UI without a screenshot
- The **`.c1-` CSS namespace** pattern for sections that need to escape utility-CSS conventions
- The **type discipline:** one face, three weights, slate ramp, no semantic colors

Skip or adapt:
- The **fixed pixel heights and positions** (rebuild as fluid)
- The **lack of any interaction state** (add hover/focus at minimum)
- The **`<br>` for line breaks** (use a more robust mechanism)

## Open questions

1. Is the `viktor/` R2 path a person's name (designer) or a project codename? Designs #23 and #25 share it — does #23's analyzer note this too? Could be a fingerprint for identifying the author of multiple batch entries.
2. What's the rest of this page look like? A section this restrained implies a confident larger page — what's the hero, what's the footer? Worth pulling up if there's a companion design later in the batch.
3. Why weight **500** on the 2.75rem title? Most marketing defaults to 600 or 700. Is this a brand decision, a Linear/Vercel inspiration, or a quirk of the source product? Worth noting as a reusable "premium-quiet" headline pattern.
4. The bold phrases inside the prompt-box are `.c1-blur-text` — the class name suggests **blur**, but the actual styling is gradient-clip. Was an earlier version supposed to apply a blur filter to simulate ML inpainting? Worth checking if there's a more interesting prior version.
5. No dark mode mentioned. The pastel gradients would behave very differently on a dark surface — does this product have a dark mode and how does this section adapt? (Foundations: "dark mode is its own design, not an inversion.")
6. Should the three cards be reordered? Card 2 (API Access) feels least visual — would Card 3 (with the more elaborate dot-grid scene) work better in the middle for rhythm?

---
*Analyzer: design-analyzer (max-depth)*
