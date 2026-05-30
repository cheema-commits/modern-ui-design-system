# Design #34 — 3 Glowing Feature Cards (Hardware / Studio / Motion)

**Source:** User paste, batch 1, item 34 of 56 (originally numbered #36)
**Captured:** 2026-05-29
**Stack:** React 19 + Vite + Tailwind v4 + `motion/react` + `lucide-react`
**Category:** Three-up feature section, dark, gradient-bordered glow cards
**One-line essence:** Three near-black cards with hand-tuned gradient borders and blurred color halos — the cards aren't *on* the page, they're *lit from within*.

---

## First impression

This is a three-card feature section that reads as a small constellation. Against a `#0A0A0B` near-black page, three rectangular cards float in a row, each radiating its own color halo — a pink-orange sunrise on the left, a cyan plume in the middle, a violet-magenta nebula on the right. Before you can parse the labels (Hardware / Studio / Motion), you feel the *temperature* of each card. The composition is teaching you that this is a portfolio of three different working modes, and they have different moods.

What makes this design land is that there's almost nothing else on the page. No headline above. No CTA below. No badge, no decorative grid, no marquee, no chrome. Just three cards. Three icons. Three short first-person sentences. That's it. The brief is essentially a craft demo: a tight constraint where every micro-decision (the 137° gradient angle, the `strokeWidth={2.5}` on the icons, the 5%-lighter inner card) is loud because it's unobstructed.

The mechanic that does the work is a two-layer trick that the foundations don't quite name explicitly but absolutely belong in the vocabulary: **a gradient-bordered solid card sitting on top of a blurred, lower-opacity copy of the same gradient**. The border is sharp; the glow is soft; both share a hue identity. The card has a body, and the body has an aura. It's the same lighting trick a movie poster uses when a character is rim-lit against a dark frame — the edges are crisp, but light wraps around them.

This belongs in the foundations' Movement #4 (Glass / depth / surface) lineage, but it's a specific dialect: not glassmorphism (no backdrop-blur, no translucency), but *gradient halo elevation* — surface depth communicated entirely through chromatic light, not through transparency or shadow. The site this would live on is a personal portfolio for a design engineer, and the first-person copy ("My entire desktop setup is built for power", "I use Motion to build lively prototypes") confirms it. This is the "indie / portfolio craft" movement from `modern-web-design.md` — `rauno.me` and `emilkowal.ski` territory — built with the Vercel/Linear modern stack cluster (#13, #24, #28, #30, #34 all share Tailwind v4 + React 19 + motion/react).

## Layout & composition

The page wrapper is `min-h-screen bg-[#0A0A0B] flex flex-col items-center justify-center p-6 md:p-12 font-sans` — full viewport, centered both axes, padding generous on desktop. This is a *single-section* composition: the cards are the whole page. The foundations' "hero earns the rest" principle (`modern-web-design.md` §Principles) is inverted here — there is no rest. The hero is the only act.

The grid is `grid-cols-1 md:grid-cols-3 gap-10 md:gap-3 lg:gap-3 w-full max-w-[936px]`. Three things to notice:

1. **`max-w-[936px]`** is unusually narrow. Marketing defaults in `layout-and-composition.md` cite 1280–1440px. 936px (300 × 3 + 12 + 12 + a bit) signals "editorial intimacy" — the cards are big-enough-to-feel-substantial but the row doesn't sprawl. The eye can hold all three cards in a single fixation. This is the same compositional logic as Design #25's `max-width: 1100px` — a 3-up grid wants a tighter container than a hero.
2. **Gap shifts at breakpoint.** Mobile gap is `10` (40px), desktop gap is `3` (12px). On mobile the cards stack vertically with plenty of separation; on desktop they sit nearly shoulder-to-shoulder, only 12px apart. The tight desktop gap matters because the glow filter blurs 45px — at gap-10 (40px) the halos would overlap obtrusively, but at gap-3 (12px) the halos *intentionally* bleed into each other, knitting the row into a single composition. The gap is doing chromatic work, not just spatial.
3. **No subgrid, no nested grid.** Each card is self-contained. The layout primitive is "three equal slots, contents handle themselves."

Each card wrapper is `relative flex flex-col justify-start items-start w-full max-w-[260px] md:max-w-[300px] group mx-auto`. The `max-w-[260px]` mobile / `max-w-[300px]` desktop is the per-card cap; combined with the 936px row width and 12px gaps, three 300px cards exactly fill 924px and the row has ~12px of slack. This is the kind of arithmetic that says "the designer cared." Most three-up grids let cards fluid-fill the row; this one pegs them to a specific width.

Cards are `h-[260px] md:h-[300px]` — square on mobile (260×260), square on desktop (300×300). The `rounded-[40px]` corner radius is the largest of the batch so far — the foundations' `modern-web-design.md` flags 4/8/12px and "pill" as the typical radii. 40px on a 300px card is 13% of the card's edge, which crosses into the "page-as-card" territory of Design #32 (Kresna footer, also at 28px on a smaller card). At this radius the corners read as deliberate roundness, not "rounded rectangle" — the card feels almost like an iOS app icon.

The internal padding is `p-7` (28px). Inside, content is `flex flex-col justify-between` — icon pins to top, title+description pin to bottom. This is the same "card as theater" pattern from Design #25 but inverted: there, content was bottom-justified with the scene in the upper region; here, the icon claims the top and text the bottom, with the entire middle as breathing room. The proportions are loose enough that the eye registers each region as a discrete element.

## Typography

There's no display moment in this design. No headline, no marketing copy, no hero type. The only typography lives inside the cards, and it's restrained — closer to UI than to editorial.

The brief specifies `font-sans` on the wrapper without naming a face. Given the modern-stack cluster signal (Tailwind v4 + React 19 + motion/react matches Aurora #28 and Foundation #30, both of which use Inter), the default safe bet is **Inter** or **Geist** — the foundations' two leading geometric/humanist sans options (`typography.md` §Current popular faces). Both ship variable, both at sub-100kb. The brief doesn't preload, doesn't subset — production work should fix that.

The on-card type sits at exactly two sizes:

- **Title:** `text-white font-medium text-xl mb-3 tracking-tight` — that's 20px / weight 500 / -0.025em tracking (Tailwind's `tracking-tight` default). Weight 500 is unusual for a card title — most three-up sections use 600 or 700 for the heading. Choosing 500 here is the same "premium-quiet" move noted in Design #25's title (also weight 500). At 20px, weight 500 reads confidently without shouting. The `tracking-tight` follows the foundations' guidance that "tracking: -0.02em at 32px → -0.04em at 64px" (`typography.md` §Display) — at 20px we're at the lower end, so -0.025em is slightly tighter than the foundation's curve recommends but still in range. `mb-3` (12px) is a snug gap between title and description, signaling they're a tight pair.
- **Description:** `text-gray-400 text-[14px] leading-[1.6] font-normal selection:bg-white/20`. 14px / weight 400 / line-height 1.6 / color gray-400. This is body-on-the-small-end (`typography.md` recommends 15–18px for marketing, 13–15px for dense UI). 14px sits exactly at the boundary, leaning UI. Line-height 1.6 follows the foundations' "1.4–1.6 (1.5 is the default; 1.6 for long-form)" recommendation, biasing toward the long-form end despite the copy being only one sentence. The extra leading makes each card's description feel like a deliberately-set paragraph rather than a UI label.

The `selection:bg-white/20` is the signature detail. Most sites never style the text selection — they ship the browser default (a high-contrast blue or system accent), which screams "default" on a dark background. By overriding to white at 20% opacity, the designer is saying "even the selection highlight is part of the design." A visitor who triple-clicks to copy the description will see a soft white wash, not a jarring blue rectangle. This is the kind of detail Emil Kowalski writes about — invisible until it's wrong, and right when it's invisible.

Two type sizes total, two weights total (medium for titles, normal for descriptions, normal/inherit for icons). That's the foundations' "Most sites use 2 weights total" rule (`typography.md` §Hierarchy patterns) followed strictly. No display weight, no all-caps eyebrow, no mono. The restraint is the signal.

## Color

This is where the design earns its name. The system is two near-blacks plus three hand-tuned multi-stop gradients, with the gradients doing 95% of the visual work.

### Base palette

- **Page background:** `#0A0A0B` — a near-black with the faintest blue tint (B is one step warmer than R/G, technically, but at this scale the perceived hue is neutral cool-black). This is squarely in the foundations' `color-systems.md` §True black vs near-black guidance — "#0d0d10 (cool near-black) — most premium sites" — though even darker. The brief drops slightly below the `#0d0d10` reference toward true black, which suggests OLED-friendliness as a goal.
- **Card inner background:** `#1A1A1C` — also near-black, but stepped up 5% in luminance (decimal 26 vs 10 — a 16-point step on a 256 scale, ~6.25%). The B is again one step warmer than R/G. This is the foundations' surface-elevation principle for dark mode: "elevation = lighter tint (shadows don't work on dark bg)" — and the step from `#0A0A0B` to `#1A1A1C` is exactly the kind of "subtle bg step" the foundations recommend, not a dramatic jump. The card sits *barely* above the page, which lets the gradient border and glow do the elevation work.
- **High-contrast text:** white (`text-white` on titles, `text-white/90` on icons). The foundations warn against pure white on near-black ("pure white on pure black is harsh; use gray-12 on gray-1") — at 90% opacity on icons, the design partially addresses this; at full white on titles it pushes the contrast. Acceptable here because of the 5%-elevated card background — the contrast against `#1A1A1C` is less harsh than against true `#000`.
- **Low-contrast text:** `text-gray-400` (Tailwind v4's gray-400, around #9ca3af in sRGB, ~OKLCH(70% 0.013 256)). This is one notch quieter than the foundations' typical body color on dark, which is more often gray-500 or gray-300 depending on contrast goals. At 14px on `#1A1A1C` the WCAG contrast is around 6.5:1 — comfortably above the 4.5:1 threshold (`color-systems.md` §Contrast).

### The three brand gradients

These are the hand-tuned heart of the design. Each is a 137° linear gradient with three stops:

| Card | Stop 0% | Stop 45% | Stop 100% | Mood |
|---|---|---|---|---|
| **Hardware** | `#FF3D77` | `#FFB1CE` | `#FF9D3C` | Sunrise / sunset, warm |
| **Studio** | `#FFFFFF` | `#7DD3FC` | `#06B6D4` | Sky, ice, cool clarity |
| **Motion** | `#4361EE` | `#E0AEFF` | `#F72585` | Blue → lavender → magenta, kinetic |

Three things to notice about these gradients:

1. **The 137° angle.** Not 0°, not 45°, not 90°, not 135°. The choice of 137° (a slight nudge past the "natural diagonal" of 135°) is the foundations' "optical vs mathematical alignment" principle applied to gradient direction. At 135° the gradient axis runs exactly corner-to-corner; at 137° it runs *almost* corner-to-corner but with a 2° tilt, which makes the gradient feel less geometric and more atmospheric. The eye can detect alignment to within a degree or two — by *just* breaking the 135° symmetry, the designer is saying "this isn't math, this is mood." Compare Design #30's editorial corner composition or Design #15's editorial play with imperfect placement: same instinct, different scale.
2. **Hand-tuned hue stops at 0/45/100.** Most three-stop gradients use 0/50/100 (perfectly equal) or 0/30/100 (top-heavy). Choosing 45% for the middle stop pushes the midpoint slightly past center, which means the *second* hue gets slightly more area than the third, but the third hue still anchors the bottom. On the Hardware card, that's pink → soft pink → orange: you see more pink than orange, but orange is the closing note. On Motion, that's blue → lavender → magenta: more lavender than magenta visible, but magenta is the closer. These are compositional decisions about which hue dominates the *middle band* of the card, where the eye spends the most time.
3. **The gradients are *not* OKLCH-interpolated** (no `in oklch` keyword). They're sRGB linear interpolations. The foundations' `color-systems.md` warns about "muddy middles" in sRGB gradients between distant hues — and indeed the Motion card's blue→magenta gradient passes through a lavender middle stop (`#E0AEFF`) precisely because the designer didn't want the sRGB-default interpolation through gray. The middle stop is *hand-placed to avoid the muddy interpolation*. This is the manual-OKLCH workaround: instead of using OKLCH, place an explicit middle hue. Studio does the same — `#FFFFFF → #7DD3FC → #06B6D4` is a deliberate three-stop fade through pastel cyan rather than letting white→teal interpolate through gray-blue.

The hue families are coordinated but not identical. Hardware's pink and Motion's magenta share the warm-pink quadrant but at different saturations. Studio's white-to-cyan is the only "cool" gradient, and it deliberately stands out as the centerpiece — it's the only one that includes white as a stop, and the only one that doesn't shift hue dramatically. This makes Studio read as the "purest" or "most refined" of the three, which fits its conceptual position (Studio is where pixels get defined; it's the precision card). Hardware's pink-orange has the most chromatic range visually; Motion's blue-purple-pink has the most hue-spread (~280° around the wheel from blue to magenta).

### The gradient as light source

The same gradient appears in two places per card:

1. **As the border.** Applied via `background: linear-gradient(#1A1A1C, #1A1A1C) padding-box, ${gradient} border-box;` with an 8px transparent border. This is the modern CSS gradient-border technique that `color-systems.md` doesn't explicitly catalog but should — see "What's reusable" below for the verbatim pattern.
2. **As the halo.** Applied via inline `background: gradient; filter: blur(45px); opacity: 0.6` on an absolutely-positioned div behind the card.

The same hex codes do double duty: the sharp gradient outline + the soft chromatic atmosphere. This is what makes the cards feel "lit from within" rather than "decorated." The card's edges and the card's aura are the *same color*, just at different blur radii and opacities.

### No semantic colors

No green for success, no red for error, no blue-for-info. The three gradients are pure brand/identity color. There's no UI inside the cards — no buttons, no inputs, no badges — so semantic ramps aren't needed. The design is uncontaminated by the usual SaaS color clutter, which is part of why it reads as portfolio rather than product.

## Motion

The motion is minimal but deliberate. Each card's `motion.div` wrapper animates on mount:

- **Initial:** `{ opacity: 0, y: 30 }` — invisible, 30px below resting position
- **Animate:** `{ opacity: 1, y: 0 }`
- **Transition:** `{ duration: 0.8, ease: "easeOut", delay }` with delays of 0.1s, 0.2s, 0.3s for the three cards

That's the only motion in the brief. No hover, no tap, no scroll-driven, no ambient animation on the gradients themselves. Three observations:

1. **Stagger of 100ms.** The 0.1s spacing between the three cards' delays is the foundations' "subtle stagger" — fast enough to feel like one event with three pulses, slow enough that the eye can distinguish them. 100ms is the floor of what `motion-and-microinteractions.md` calls "feels jarring" if all-at-once vs. staggered, but it's still well within the comfortable stagger range. Compare to Design #28's `delay-300/400/500` staggered onboarding indicators (similar concept, larger steps).
2. **Duration of 0.8s.** This is *long* for UI motion. The foundations cite "150–400ms for UI, longer for narrative." 800ms is firmly in the narrative-pace range, which signals these cards aren't UI elements transitioning — they're a *scene assembling itself*. The slow ease-out reads cinematic, not interactive.
3. **`easeOut` not spring.** The foundations recommend spring physics for "things that should feel alive" but `easeOut` for entries. The brief follows the rule exactly: entries use easeOut (`motion-and-microinteractions.md` §Hover and §Drawer reference this). A spring on the entry would feel bouncy and casual; easeOut feels confident and editorial. Right choice for a portfolio context.

What's **not** animated is just as important. The gradient border doesn't pulse. The blur halo doesn't breathe. The icon doesn't bounce on hover. The `group` class on the wrapper hints that group-hover states *could* be wired up, but the brief specifies none — and that absence is the design. The cards are tableaux: they enter, they settle, they stay. Hovering doesn't reveal more, because there isn't more to reveal.

This is the same "static after entrance" pattern as Design #25 (no motion at all) and a counter-pattern to designs like #28 (animated dot grid background) or #30 (looping ambient video). For a portfolio, this restraint feels right — the work is in the cards, not in their behavior.

### What `prefers-reduced-motion` should do

The brief doesn't address this. The 30px translate-Y and 800ms duration both qualify as "motion that vestibular-sensitive users may want to skip." The fix is trivial with motion/react: wrap the transition in `useReducedMotion()` or set `transition={{ duration: prefersReducedMotion ? 0 : 0.8 }}`. This is a small but real gap, flagged below.

## Interaction patterns

Interaction surface here is effectively zero. The cards have no links, no buttons, no menus, no expanders. They're three decorative containers with text.

Two interaction hooks are implied but not wired:

1. **`group` class on the wrapper.** This is the Tailwind convention for enabling `group-hover:` children, but the brief specifies no `group-hover:` rules anywhere. Either the designer is reserving the hook for future iteration, or it's vestigial. If wired, the natural moves would be: intensify the glow on hover (raise opacity from 0.6 to 0.8), or shift the gradient angle slightly. Neither would be wrong.
2. **`selection:bg-white/20`** on descriptions. This *is* interactive — when a user selects text. As noted in typography, this is one of the design's signature details.

There's no focus-visible spec in the brief. If the cards become interactive (clickable for a deeper view per work mode), focus states need their own spec — likely a thin white ring at 60% opacity, 2px offset, following the foundations' focus guidance (`color-systems.md` §Contrast, `motion-and-microinteractions.md` §Focus).

The trompe-l'oeil nature of "cards that look interactive but aren't" matches Design #25 exactly. There, the pills looked clickable but weren't; here, the entire card looks clickable but isn't. In both cases, the design works because the visitor reads the section as a *representation* of the work, not as a *navigation surface*.

## Information architecture

Three cards in parallel, each carrying one concept. The architecture is wide-and-shallow (the same description as Design #25), and the IA decisions are minimal because there's not much to organize.

The three concepts are:

1. **Hardware** — Monitor icon, copy about desktop setup, gradient: pink-orange. Concept: the physical workstation.
2. **Studio** — Palette icon, copy about pixel-level work, gradient: white-cyan. Concept: the software/design tool.
3. **Motion** — Zap icon, copy about Motion library and prototyping, gradient: blue-purple-pink. Concept: the bridge between design and code.

The ordering is deliberate: **physical → digital surface → digital motion**. It's a left-to-right scale from the most tangible (Hardware) through the most representational (Studio) to the most dynamic (Motion). The Zap icon for Motion is a play on words — "motion" the library, but also the visual energy of the third gradient. The Palette icon for Studio is a clean metaphor for design tools. The Monitor icon for Hardware is the most literal mapping.

What's notable is that the card titles are **concept-names** (Hardware / Studio / Motion), not "Feature 1 / Feature 2 / Feature 3" and not feature names (e.g., "Powerful Monitor" / "Pixel Editor" / "Animation Library"). The concept-name approach gives each card a noun that carries meaning *outside* the design system — a visitor scrolling past picks up "Hardware, Studio, Motion" as three distinct ideas about how the designer works, not three product features. This is the same naming logic as breadcrumb-tier IA — short, conceptual, ownable.

The flat three-up structure means there's no hierarchy *between* cards. All three are equal. This works because they're presented as siblings — three tools in a kit, three modes of work, not three steps in a process or three tiers of pricing. If the goal were to imply progression (entry-mid-pro), the design would need different visual weights per card. As is, the symmetry is correct.

## Copy & voice

Three sentences. All first-person. All under 80 characters. All declarative.

1. **Hardware:** "My entire desktop setup is built for power. It is silent, durable, and holds my focus."
2. **Studio:** "Studio is where I define every single pixel. It is the hub for each canvas I deliver."
3. **Motion:** "I use Motion to build lively prototypes, bridging the gap between views and code."

Three observations:

1. **First-person pronouns are everywhere.** "My desktop setup", "I define every single pixel", "I deliver", "I use Motion". Foundations' §Voice (`modern-web-design.md` §Principles) doesn't directly cover voice-as-design but treats it as adjacent: "Voice is part of design. Body copy, button labels, error states — the voice is as visible as the type." The first-person here positions the page as portfolio, not product. A SaaS product would say "Define every pixel with Studio" (second-person, imperative). A portfolio says "Studio is where I define every single pixel" (first-person, possessive). The grammar carries the brand.

2. **No marketing flourishes.** No exclamation points, no superlatives ("incredibly fast", "best-in-class"), no metaphor stacking. "It is silent, durable, and holds my focus" is a list of three concrete attributes. "I deliver" is plainspoken. The voice is closer to a portfolio essay than to landing-page copy.

3. **Sentence rhythm.** Each card has *two* sentences, separated by a period. Each second sentence picks up where the first left off — "...built for power. It is silent..." (continuation), "...every single pixel. It is the hub..." (elaboration), "...lively prototypes, bridging the gap..." (single sentence with comma). The cadence varies just enough to avoid feeling templated. If all three followed the exact same structure (statement + restatement), they'd read like a placeholder; the third card breaking the two-sentence rhythm is the small deviation that makes the set feel hand-written.

The Caveat-style handwritten accent moments from Design #32's footer have no equivalent here — this design is all formal sans, no script, no caps. The voice carries the warmth that other designs deliver through typographic variation.

## Tech signals

- **Stack cluster:** Tailwind v4 + React 19 + Vite + motion/react + lucide-react. This is the dominant modern cluster in the batch (#13 NHM, #24 RIVR, #28 Aurora, #30 Foundation, #34 Glowing Cards). Tailwind v4 brings OKLCH internals, container queries by default, and the new `@theme` directive — even though this brief doesn't explicitly use any of those, the stack choice locks the design in to those capabilities for free.
- **lucide-react icons at `size={32}` and `strokeWidth={2.5}`.** Lucide's default strokeWidth is 2; pushing to 2.5 thickens every line by 25%, which makes the icons feel chunkier and more present at this scale. At 32px size with 2.5 stroke, each icon has roughly the same visual weight as a 24px icon at stroke 2.0 — heavier, more present, more "decorative" than "UI." This matches Design #25's "trompe-l'oeil UI" instinct: the icons are scene-elements, not interaction affordances. Compare lucide's default usage in dense product UIs (size 16–20, stroke 1.75–2.0) — this design is the opposite of dense UI.
- **`motion/react` (the Framer Motion v11+ rebranded package).** Not `framer-motion`. This is the post-rebrand package name; using `motion/react` rather than `framer-motion` signals the codebase is on Motion v11+ (released late 2024). This matches the modern cluster.
- **CSS gradient border via `background-clip: padding-box, border-box`.** The technique deserves a callout because it's the most reusable piece in the design. Verbatim:
  ```css
  background: linear-gradient(#1A1A1C, #1A1A1C) padding-box,
              linear-gradient(137deg, #FF3D77 0%, #FFB1CE 45%, #FF9D3C 100%) border-box;
  border: 8px solid transparent;
  ```
  The card's `border-radius: 40px` masks both gradient layers to the same rounded shape. The `padding-box` layer paints the inner solid color from edge of padding inward; the `border-box` layer paints the gradient across the entire box including the border area; the 8px transparent border *reveals* the border-box gradient. Net result: 8px gradient ring around a `#1A1A1C` inner card, no SVG, no pseudo-elements, no nested divs. This is canonically modern CSS (works in every browser since ~2018) but vastly underused.
- **`filter: blur(45px)` for the glow.** GPU-accelerated, repaints cheaply. The 45px blur radius is roughly 15% of the card's 300px height — enough to make the gradient lose all edge definition and read as ambient light, not as a gradient. The 0.6 opacity tones it down so it doesn't overpower the card itself.
- **`pointer-events: none` on the glow.** Critical — without this, the glow would intercept clicks before they reached the card. The brief includes it explicitly, which is correct.
- **`overflow-hidden` on the foreground card.** Ensures nothing inside the card (icons, text) bleeds past the 40px rounded corners. Standard hygiene.
- **`z-10` on the foreground.** The glow is in normal flow (or `z-0`), the foreground card is `z-10`. The 10-step gap is conventional (`z-0 / z-10 / z-20 / z-30 / z-40 / z-50` is the standard Tailwind z-index ramp).
- **`p-6 md:p-12`** on the page wrapper. Mobile padding is 24px, desktop is 48px. Standard responsive breathing room.

## What's reusable

The most reusable patterns from this design, ranked by generality:

1. **Gradient-border via dual `background-clip`** — the entire 2-line CSS pattern (`background: solid padding-box, gradient border-box; border: Xpx solid transparent;`) is canonical and underused. Reusable for: any card that needs a gradient outline, any pill button with a brand accent border, any container that wants to indicate "premium" or "energized" without a fill. Works at any radius. Works with any gradient (linear, radial, conic). Pair it with rounded corners and it gives you the entire visual identity of this design for free.

2. **Gradient halo via blurred duplicate.** Same gradient at lower opacity (0.6 here), blurred heavily (45px), absolutely positioned behind the card, `pointer-events: none`. This is the *atmospheric* version of a drop shadow — instead of a black gray drop-shadow, it's a colored halo. Reusable for: hero CTAs that want a "glow" without WebGL, feature cards in dark sections, badge stickers that want to feel "lit," product images that need to lift off a dark background. The key parameters are blur radius (15–20% of element size feels right) and opacity (0.4–0.7 range — below 0.4 it disappears, above 0.7 it bleeds).

3. **Three hand-tuned gradients as identity per slot.** The three gradients here aren't from a palette — they're hand-placed to give each card a personality. The pattern is: pick a "from" hue, a "to" hue, and one or two hand-placed middle stops to avoid sRGB muddy interpolation. The 137° angle is incidental but worth keeping (slightly off-axis reads more atmospheric than 135° / 90° / 0°). Reusable for: three-up feature grids that want chromatic differentiation, pricing tiers with mood-coded colors, category cards (work / personal / open-source).

4. **Page bg `#0A0A0B` + card inner `#1A1A1C`** as the dark-mode surface step. The 5% luminance step is in the right range per `color-systems.md` §Surface elevation. Reusable as a token pair: `--bg: #0A0A0B; --surface: #1A1A1C;` then derive `--surface-2: #2A2A2C` for nested surfaces. The slight blue tint (B one step warmer than R/G) is what saves it from feeling like pure-gray black.

5. **`selection:bg-white/20` on descriptions.** Custom text selection on dark backgrounds. Trivial to add (one Tailwind utility), large polish gain. Reusable for: every dark-mode body text run in a portfolio or marketing site. Apply globally on the body element, or per-text-block depending on whether selection should match the brand accent.

6. **lucide icons at `strokeWidth={2.5}`.** Chunkier than default. Reusable for: any icon usage where the icon is decorative rather than functional (hero icons, feature card icons, badge icons). Default stroke 2.0 is correct for navigation, buttons, table actions, dense UI. Stroke 2.5–3.0 is correct for icons sized 24px+ where they need visual mass.

7. **`text-white/90` on icons against `#1A1A1C`.** The 10% transparency softens pure-white slightly so the icon doesn't punch quite as hard as the card title. This is the foundations' "pure white on pure black is harsh; use gray-12 on gray-1" applied with a transparency utility instead of a hard color step.

8. **Motion entrance: `{ opacity: 0, y: 30 } → { opacity: 1, y: 0 }`, duration 0.8s, easeOut, staggered 100ms.** A clean, reusable entrance recipe for hero card grids. Long duration (800ms) for cinematic feel; short stagger (100ms) for cohesion; easeOut for confident arrival; y-offset of 30px is enough to register as motion without being dramatic.

9. **First-person voice in feature copy.** "My desktop setup... I deliver... I use Motion..." — this is portfolio voice, distinct from product voice. Reusable for: indie portfolios, design engineer about pages, founder bio sections, anywhere the *person* should be visible, not the product.

10. **Concept-name card titles (Hardware / Studio / Motion).** Not "Feature 1" and not feature-name strings like "Powerful Hardware Setup." Single-word concept nouns. Reusable for any taxonomy that wants to feel ownable rather than functional.

## What's NOT working

- **No `prefers-reduced-motion` handling.** The 800ms duration and 30px translate-Y both qualify as motion that vestibular-sensitive visitors should be able to opt out of. Fix with `useReducedMotion()` from motion/react, conditioning both `duration` and `y` to 0 when set.
- **No focus-visible styling.** The brief uses `group` on the wrapper but never wires focus or hover states. If the cards become interactive (e.g., linking to detail pages per work mode), focus rings need to be designed — likely a soft white outline at 60% opacity, offset 2px, matching the card's rounded-[40px] radius.
- **No CSS containment for the glow.** The glow's `filter: blur(45px)` is GPU-cheap per element, but if the page scales to many cards (say a 12-up archive grid), the blurred halos will start to accumulate paint cost. `contain: layout style paint` on the wrapper would scope the blur work. Not a problem at 3 cards; worth noting for future scaling.
- **No empty-state / loading-state for missing icons.** If `lucide-react` lazy-loads icons or one fails to render, the card collapses asymmetrically. Robust production code should reserve the icon's space.
- **Pure white title text on `#1A1A1C` is technically slightly harsh** per the foundations. The icons are softened to `text-white/90` but the titles are full white. A consistent choice would be either both at /90 or both at full white. Minor — visitors won't consciously notice — but worth a designer's call.
- **The `group` class is vestigial without group-hover rules.** Either wire group-hover behavior (intensify glow, slight scale, gradient shift) or remove the class. Dead Tailwind utilities are tech debt.
- **No mobile gradient-overlap consideration.** At mobile (`gap-10`, vertical stack), the halos still bleed 45px outward. On a 320px-wide phone with 24px page padding, three cards stacked vertically will have their halos visibly bleeding past the page edges and into each other. The brief doesn't address this — testing on mobile is required.
- **The 137° angle isn't documented as a system value.** If the brand later wants more gradient elements (buttons, dividers, illustrations), they'd need to reach back into this brief to find that 137° is the brand angle. Promote it to a CSS custom property (`--brand-gradient-angle: 137deg`) or a design token.
- **No fallback for browsers without `background-clip: text` or `background-clip: padding-box, border-box`.** The dual background-clip is well-supported (~98% globally per caniuse 2026), but a graceful fallback to a solid border in `--brand-9` would protect against the 2% case.
- **`max-w-[936px]`** is a magic number. It should be a token (`--container-feature-grid: 936px`) so future feature sections can reuse the value.

## Steal-list

- CSS gradient border via `background-clip: padding-box, border-box` + `border: Xpx solid transparent` (verbatim)
- Blurred-gradient halo via `filter: blur(45px) opacity-60` on absolute-positioned div behind card
- Three hand-tuned 3-stop gradients (137° angle, 0%/45%/100% stops, sRGB with hand-placed middle hue to avoid muddy interp)
- Dark-mode surface step: `#0A0A0B` page → `#1A1A1C` card (5% luminance, cool tint preserved)
- `selection:bg-white/20` for custom text selection on dark
- lucide icons at `strokeWidth={2.5}` for chunky decorative icons
- `text-white/90` (not full white) for icons against dark cards
- Motion entrance: `opacity 0→1, y 30→0, 0.8s easeOut, 100ms stagger`
- First-person portfolio voice for feature copy
- Concept-name card titles (Hardware / Studio / Motion) not functional labels
- 8px transparent border as the "gradient ring width" knob
- `rounded-[40px]` at this card size (300×300) for the "page-as-card" feel
- `gap-3` (12px) at desktop to let halos bleed and knit the row
- `max-w-[936px]` as a 3-up editorial container width
- 0.1s / 0.2s / 0.3s stagger delays for the three cards
- Top-aligned icon + bottom-aligned text inside card (flex justify-between)

## Open questions

1. **What is the parent page context?** A portfolio homepage above? A "now / tools" section deep in an about page? A "uses" page (the long-form tradition of design engineers cataloging their setup)? The first-person voice and concept-name titles all point to a `/uses` or `/work-modes` page, but the brief doesn't specify. The choice changes how this section nests — at full viewport center it's a hero; as part of a longer page it's a section with siblings.

2. **Are the cards meant to become interactive?** The `group` class suggests yes, but the brief doesn't wire it. If clicks open detail pages per mode, the icon and title should probably get hover treatment (slight scale, glow intensification). If they stay static, drop the `group`.

3. **Should the glow animate on scroll-into-view?** The current motion is mount-only. If this section sits below the fold, the glow could fade in as scroll-driven (CSS scroll-driven animations per `motion-and-microinteractions.md` §Scroll-driven). Right now the entrance happens on page load, which means a visitor who scrolls past won't see it animate. IntersectionObserver-trigger would solve this without much code.

4. **Is dark mode the only mode?** The design is uncompromisingly dark — no light-mode variant is implied. If the broader site has a light mode, this section needs a complete rethink (the gradients would need to be tuned for light backgrounds; the surface step inverts; the white text becomes near-black). Or the section could stay dark even within a light-mode site, as a "section-as-island" — Stripe and Vercel both do this.

5. **What's the relationship to the rest of the portfolio?** If the designer has a hero with their name and tagline, does it pair well with the gradient palette here? The three gradients are bold; a quiet typographic hero above might land harmoniously, but a hero with its own dramatic visual could clash. Coordinating the hero's color story with these three gradients is the next design problem.

6. **Why 8px border specifically?** 4px would feel like a thin ring; 12px would dominate. 8px is a confident-medium. Worth confirming it stays at 8px at all viewport sizes, or whether it should scale (e.g., 6px at mobile to keep the inner card from getting cramped). At 260px mobile cards, an 8px border eats 16px of total internal width — the `p-7` (28px) plus 8px border means content lives in a 196px-wide column on mobile, which is fine for 14px text but tight.

7. **Could the gradient shift on hover?** A subtle rotation of the gradient angle (137° → 145°) or a hue shift (Hardware's pink-orange rotating into a slightly more orange-dominant mix) on hover would be the *one* motion this design could afford without breaking its restraint. Worth prototyping.
