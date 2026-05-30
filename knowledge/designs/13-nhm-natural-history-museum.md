# NHM — Natural History Museum — Design Extraction

**Source:** User paste, batch 1, item 13 of 56
**Captured:** 2026-05-29
**Category:** Museum / cultural-editorial homepage, three-section narrative (light hero → light explore → dark collection)
**One-line essence:** A monochrome editorial museum site whose protagonist is craft itself — a custom polygon-built NHM SVG wordmark reveals letter-by-letter while a sand-particle SVG-filter component dissolves chapter images between auto-cycling exhibits, all on a Cloudinary-hosted React 19 + Vite 6 + Tailwind 4 stack that signals this design is from a different lineage than the surrounding motionsites.ai batch.

## First impression

The page does not greet you with a video. It greets you with **letters arriving**. Three giant glyphs — N, H, M — built as polygon-by-polygon SVG paths (3 + 3 + 4 = 10 polygons total), each slab sliding up from `y: 120` over `duration: 1.2s` on the easing `cubic-bezier(0.16, 1, 0.3, 1)`, staggered `0.06s` apart. The wordmark reveals like a slow flag-raising. Only **after 2800ms** does the background video appear — by which time the letters have already finished their performance and the type itself has framed the space the video will occupy. This is a deliberate choreography: the brand reveals, then the world reveals. The rest of the surface is whisper-quiet — Inter at near-thin weights, JetBrains Mono micro-labels at `10px / tracking-[0.2em]`, a single near-black CTA with a sliding white panel on hover, and a Tyrannosaurus Rex specimen card filed away in the right margin like a museum object label. Then you scroll, the page handing you a hero → curated-pills section → dark Ancient Collection section, with a pterodactyl image *overlapping the section boundary* — its lower body in the dark section, its upper wing still in the light. The whole thing reads like a museum gallery catalog that learned how to animate without losing its dignity.

## Layout & composition

- **Three-section structure**: light hero (`min-h-screen`) → light Explore Our World (`min-h-[75vh] md:min-h-screen`) → dark Ancient Collection (no min-height; sized by content). Light → light → dark rhythm rather than the more common light → dark → light. The transition between Section 2 and Section 3 is bridged by an overlapping image, not by a color band.
- **Hero internal layout** is a sidebar pattern, not a centered hero: the NHM wordmark spans the full top, then below it sits a four-column micro-grid (left 15% / arrow 5% / center 30% / arrow 5% / right 15% / hamburger) of mono-labeled metadata. The actual headline ("Timeless Wonders") and CTA are tucked into a **left sidebar at `w-[320px]`**, with a **right sidebar at `w-[200px]`** holding a specimen info card (T-Rex, Late Cretaceous, dimensions). The center of the hero is empty — that's where the video plays. The composition is a frame around a window, with the wordmark as the lintel.
- **Section 2 is centered editorial**: section label `[ 02 ] Explore Our World` → centered display headline (max-width 1000px, `text-[2.2rem] md:text-[3.5rem] lg:text-[4.2rem]`) → 5-pill category row → tall spacer (`min-h-[220px] md:min-h-[450px]`) → bottom-edge mono captions ("WE DON'T JUST TELL STORIES." / "PALEONTOLOGY (C) 2026") absolute-positioned at justify-between corners. The spacer is **functional**, not decorative — it makes room for the Section 3 pterodactyl to scroll up *into* Section 2.
- **Section 3 is a two-column panel** below a generous heading area: left panel 35% / right panel 65%, separated by `h-[1px] bg-gray-800`. Left holds the cycling chapter image (with `***` decoration above and `01 / 05` counter below); right holds a 5-row chapter list. Stable text-on-left / list-on-right pattern, but the left isn't text — it's the dissolving image. Layout swap: the **stable visual surface and the changing list have traded sides** versus the typical pattern.
- **Max-content discipline:** `px-6 md:px-16` outer rails on the hero (24px → 64px), `px-8 md:px-16` in Section 2/3 (32px → 64px). No `max-w-7xl` container — the layout breathes edge-to-edge. The internal anchors are the sidebars, not a centered max-width column.
- **Z-stack layering:** hero video at `z-0`, sidebars at `z-10`, header at `z-20`, hamburger at `z-60`. Section 2 is `z-20`. Section 3 is `z-30`. Each section progressively higher z, so the pterodactyl `z-0` (negative-relative to its own section) sits *behind* Section 3's content but *above* Section 2's `z-20` text — which is why the pterodactyl can poke up into the prior section's space without being clipped behind it.
- **Reading pattern:** Hero is anti-Z — your eye lands on the giant wordmark center-top, drops to the left-sidebar headline, glances across to the right-sidebar specimen card, then to the bottom-left "Scroll to explore" pause-icon. Section 2 is pure linear-center. Section 3 is left-right modular (image-and-counter on the left, list on the right).

## Typography

Inter (300/400/500/600) for everything that has a body or display role; JetBrains Mono (400/500) for every micro-label. **No serif anywhere**, no third face. The hierarchy is held by **scale + weight + tracking + face-switching** between sans and mono, never by adding a third face.

| Role | Face | Size | Weight | Tracking | Leading | Notes |
|---|---|---|---|---|---|---|
| Wordmark (NHM logo) | Custom SVG polygons | `viewBox="0 0 840 100"`, full-width | n/a (solid shapes) | n/a | n/a | Not type, but functions as the display tier |
| Section-1 headline | Inter | `text-[3.5rem] md:text-[5rem]` (56→80px) | `font-normal` (400) | `tracking-tight` (-0.025em) | `leading-[1]` (1.0) | "Timeless Wonders" — restrained for a display |
| Section-2 headline | Inter | `text-[2.2rem] md:text-[3.5rem] lg:text-[4.2rem]` (35→56→67px) | `font-medium` (500) | `tracking-tight` | `leading-[1.1]` | "Unearth the stories…" — narrative tone, one notch heavier than hero |
| Section-3 headline | Inter | `text-[1.8rem] md:text-[3rem] lg:text-[3.8rem] xl:text-[4rem]` (29→48→61→64px) | `font-medium` | `tracking-tight` | `leading-[1.15]` | "Curated from millions of years…" with inline circle icons |
| Chapter name (list) | Inter | `text-2xl md:text-[2rem]` (24→32px) | `font-medium` | `tracking-tight` | default | Active = white, inactive = `#444` hover `#999` |
| Section indicator | JetBrains Mono | `text-xs` (12px) | `font-normal` | default | default | "01" + horizontal line, hero left-sidebar |
| Sub-nav metadata | JetBrains Mono | `text-[10px] md:text-[11px]` | default | `tracking-[0.2em]` (200‰) | `leading-relaxed` | UPPERCASE — the mono labels |
| Section-2 label | JetBrains Mono | `text-[10px] md:text-[11px]` | default | `tracking-[0.2em]` | default | "[ 02 ] Explore Our World" |
| Pill text | Inter | `text-[11px]` | `font-medium` | `tracking-wider` (+0.05em) | default | UPPERCASE, Section 2 pills |
| Section-3 pill text | JetBrains Mono | `text-[9px]` | default | `tracking-widest` | default | UPPERCASE, Section 3 pills (smaller, mono — different tier than S2 pills) |
| Chapter counter | JetBrains Mono | `text-[10px]` | default | `tracking-widest` | default | "01 / 05", `#888` text on `#333` divider |
| Bottom captions | JetBrains Mono | `text-[10px]` | `font-medium` | `tracking-widest` | default | "WE DON'T JUST TELL STORIES." |
| CTA button text | Inter | `text-[15px]` | `font-medium` | default | default | "Explore Now" |
| Body description | Inter | `text-[13px] md:text-[14px]` | default | default | `leading-[1.6]` | `text-gray-700`, hero `w-[240px]` |

- **The mono / sans duality is the typographic identity.** Inter handles everything narrative; JetBrains Mono handles everything *metadata* (chapter numbers, section indices, captions, dimensions, footer ledger lines). This is the **Linear / Vercel-style hierarchy** — sans for the voice, mono for the apparatus around the voice. It's also the **Berkeley Mono / IBM Plex Mono pattern from the foundations doc**, except using the free JetBrains Mono substitute. Pairing rule held: one display family + one mono accent + zero serifs.
- **Section-1 headline at weight 400 is a restraint move.** The foundations doc says "weight 500–600 default for impact, 700+ for aggressive" at display size. "Timeless Wonders" at 80px / weight 400 is consciously quieter than the standard — it lets the SVG NHM wordmark be the loud type and lets the hero subheadline be the *whisper* below. Compare to Section 2's "Unearth the stories…" at weight 500 — one notch heavier, because Section 2 lacks the SVG wordmark and the headline has to carry alone.
- **`tracking-[0.2em]` is the museum-label tracking.** 200‰ letter-spacing on 10–11px uppercase mono creates a wall-text-card cadence — the exact tracking you'd find on a brass plaque next to a fossil. Held consistently across hero metadata, Section 2 label, and Section 3 captions. The pill rows use **slightly less tracking** (`tracking-wider` / `tracking-widest`) because pills are interactive and tighter tracking reads as more clickable; the wall-label tracking reads as informational.
- **`.text-mega` utility is defined but appears unused.** `font-size: 21vw; line-height: 0.75; letter-spacing: -0.04em;` lives in `@layer utilities` but the brief does not show it applied anywhere — the NHM wordmark is SVG not text, the section headlines use tailwind size classes. Flag: either dead CSS, or the wordmark was originally text before being converted to SVG and the utility wasn't deleted.

Single most reusable typographic move: **the 10px / `tracking-[0.2em]` / UPPERCASE / JetBrains Mono micro-label**, applied identically as section index, chapter counter, page caption, and metadata sub-nav. One token, four jobs, recognizable across the page.

## Color

Strict monochrome. The palette is **5 functional grays plus near-white and near-black**, with absolutely no chromatic accent — no purple, no blue, no green, no warm earth-tone despite this being a paleontology site. (A lesser hand would have reached for amber-fossil or sandstone-beige; this brief refused.)

| Token | Hex | Role |
|---|---|---|
| Page background (light) | `#fcfcfc` | Section 1 and Section 2 bg; sliding CTA panel; mobile menu bg |
| Primary text | `#111` | Hero headline, body text on light; CTA hover text |
| CTA background | `#1a1a1a` | Filled button before hover |
| Section 3 background | `#0a0a0a` | Dark section bg; bottom footer bg |
| Border / divider (light) | `border-gray-300` (~#d1d5db) | Pills, view-details circle |
| Border / divider (mid) | `border-gray-400` (~#9ca3af) | Scroll-to-explore circle (light), specimen card |
| Border / divider (dark) | `border-gray-600` (~#4b5563) | Dark-section pills, circle icons |
| Divider line (dark) | `bg-gray-800` (~#1f2937) | Section-3 internal dividers |
| Subtle line (hero) | `bg-black/20` | Section indicator line in hero |
| Body text low (light) | `text-gray-700` (~#374151) | Hero description |
| Body text mid (light) | `text-gray-800` (~#1f2937) | Sub-nav body line |
| Caption text (light) | `text-gray-500` (~#6b7280) | Bottom-edge captions, scroll text |
| Caption text (mid) | `text-gray-600` (~#4b5563) | Scroll pause-icon lines |
| Caption text (dark) | `text-gray-400` (~#9ca3af) | Dark-section taglines, sub-arrows |
| Inactive chapter | `#444` | Chapter list inactive items |
| Inactive-hover chapter | `#999` | Chapter list hover state |
| Active chapter | `text-white` | Active chapter row, dark-section pill text |
| Counter numeral | `#888` | "01 / 05" counter color |
| Counter divider | `#333` | The "/" between counter numerals |

- **Light section bg is `#fcfcfc` not `#ffffff`.** A 3-step desaturation off pure white. Reduces the "monitor-screen" feel and gives the page a paper-stock quality. Pure `#fff` would make the giant SVG NHM wordmark feel like ink on a screen; `#fcfcfc` makes it feel like ink on a museum catalog. The selection style is `bg-black text-white` — high-contrast selection on a near-white surface, exactly per the foundations "don't use #000/#fff for body, but DO use them for high-stakes contrast moments."
- **Dark section bg is `#0a0a0a` not `#000`.** Per the foundations doc, `#0d0d10` is "most premium" and `#0a0a0a` is "slightly elevated, allows tints for depth." This brief sits between those — barely lifted off pure black, which lets the gray-800 dividers register at all.
- **No accent color at all.** Compared to the entire monochrome-plus-one-accent pattern (Linear purple, Vercel blue, Plain red), this design holds **monochrome-zero-accent**. The "accent" job is done by the white-active / gray-inactive state in the chapter list, and by the inverted-on-hover pill states (`bg-white text-black border-white` on dark, `bg-black text-white` on light). State change carries what color would otherwise carry.
- **Mix-blend-lighten on the chapter image:** the SandTransitionImage in Section 3 uses `mix-blend-lighten` so the dark areas of the chapter PNG drop out into the `#0a0a0a` bg. This means the chapter images are essentially **lighten-only on dark bg** — they read like specimens lit from above against a black gallery wall. This is a critical color choice: without `mix-blend-lighten`, the images would have rectangular dark backgrounds and the dissolve effect would have visible edges.
- **Hover-inversion is the only state color.** Pills go from outline-on-bg to filled-with-inverse-text. Active chapter goes from gray to white. Circles on Section 3 heading go from `bg-black text-gray-400 border-gray-600` to `bg-white text-black border-white`. The pattern is: **every interactive surface inverts**. Cheap, on-palette, no new tokens introduced.

Palette in three numbers: `#fcfcfc` (paper), `#111` (ink), `#0a0a0a` (gallery wall after dark).

## Motion

The most motion-rich design in the batch so far. **Five distinct motion vocabularies live on one page** without colliding, each in service of a different communicative goal.

### 1. The NHM wordmark letter reveal (signature finding #1)

The wordmark is **not a font**. It is 10 polygons (N=3, H=3, M=4) inside a `viewBox="0 0 840 100"` SVG, each polygon animating independently using the `letterBlock` variant:

```tsx
const letterBlock = {
  initial: { y: 120, opacity: 0 },
  animate: { y: 0, opacity: 1, transition: { duration: 1.2, ease: [0.16, 1, 0.3, 1] } }
};
```

The outer `motion.header` container has `staggerChildren: 0.1, delayChildren: 0.1`. The `motion.h1` wrapping the SVG has `staggerChildren: 0.06, delayChildren: 0.1` — so each polygon arrives 60ms after the previous one. Total reveal time ≈ `0.1 (delay) + 0.06 × 10 (stagger) + 1.2 (final duration) = ~1.9s`. The wordmark builds **stroke by stroke** like a calligrapher drawing each letter.

The easing `cubic-bezier(0.16, 1, 0.3, 1)` is the foundations doc's "decisive arrival" curve (out-expo-ish) — letters launch hard and **settle, not bounce**. Slabs of glyph slam into their final position with a confident deceleration. This is the museum-equivalent of a Linear page transition: it tells you *we made this glyph, not picked it from Google Fonts*.

### 2. The SandTransitionImage dissolve (signature finding #2 — the marquee finding)

Used in Section 3 to swap between chapter images. **This is the most sophisticated motion in the batch up to this point.** It is not Motion-the-library doing a fade; it is a hand-built SVG filter chain animated by `requestAnimationFrame` over 900ms.

The filter stack:

1. `feTurbulence` — `type="fractalNoise"`, `baseFrequency="1.8"`, `numOctaves="4"`. Generates an animated grain texture per frame. Higher `baseFrequency` (1.8 is high) = finer noise grain, closer to sand-size particles than smoke.
2. `feDisplacementMap` — `scale` ramps **from 0 up to 150** based on progress. As progress grows, the noise displaces the image pixels by up to 150 logical units. This is what makes the image **scatter** rather than just fade.
3. `feOffset` — `dy` ramps up to `-80` on enter (so the dust rises) or `120` on exit (so it falls); `dx` ramps to `-30` or `+30`. Adds directional drift to the particle cloud.
4. `feGaussianBlur` — `stdDeviation` ramps up to `6px`. Softens the displaced pixels into a haze.
5. `feColorMatrix` — opacity multiplier fades via `1 - progress * 1.2`. Pushes the image to invisible before progress hits 1.0 (the 1.2 multiplier means it disappears at progress ≈ 0.83, which gives the eye a final empty frame before the next image starts arriving).

The easings are split between enter and exit:
- **Entering image**: `1 - Math.pow(1 - t, 4)` — quartic ease-out. The image is **mostly assembled fast**, then settles slowly. Reads as particles rushing into place and then fine-tuning.
- **Exiting image**: `Math.pow(t, 3)` — cubic ease-in. The image dissolves **slowly at first**, then rapidly disperses. Reads as the structure holding briefly before it gives way.

Implementation details:
- `usePresence()` from `motion/react` is read so the component knows whether it's mounted-with-animate-in or being-removed-with-animate-out. The same component renders both phases by branching the easing function.
- A `useRef` generates a unique `filterId` per instance so multiple SandTransitionImages on the page don't share an SVG filter ID (a real bug if you forget).
- `crossOrigin="anonymous"` and `referrerPolicy="no-referrer"` on the `<img>` — necessary because SVG filters that read pixel data from cross-origin images need CORS or they paint nothing. The Cloudinary host serves the `Access-Control-Allow-Origin` header that makes this work.

This is **fundamentally different from a CSS fade**. A fade reduces opacity uniformly. This reads as **the image *becoming* and *unbecoming* particle by particle**, with directional drift, with grain, with blur — five effects choreographed across 900ms with two different easings depending on direction. It's the visual translation of "the past is reconstructed from fragments."

### 3. The auto-cycling chapter list (signature finding #3)

A `setInterval(() => setActiveChapter(p => (p + 1) % 5), 3500)`. Every 3.5s the chapter list auto-advances, which triggers the SandTransitionImage on the left panel via the `key={activeChapter}` pattern + `AnimatePresence mode="wait"`. **Click-to-select also works** — the auto-cycle and manual selection share the same state; manually selecting a chapter resets the cycle (effectively, the next interval fires 3.5s after the manual selection).

Why this matters: it's **a kiosk-mode demo** baked into the homepage. The page is *self-narrating*. A visitor who does nothing still sees all 5 chapters cycle. A visitor who interacts gets manual control. This is the **pattern from the Apple iPad Pro feature kiosks** translated to a museum exhibit.

### 4. The pterodactyl overlap (signature finding #4)

The pterodactyl image sits at the top of Section 3 (`z-0` relative to that section's `z-30` context) and uses `whileInView` to animate **from `y: "-65%", opacity: 0` to `y: "-78%", opacity: 1`** over `duration: 1.4` with `ease: "easeOut"`, `viewport={{ margin: "100px" }}`. The image is `w-[160vw] md:w-[1100px]` — wider than the viewport on mobile, exactly 1100px on desktop.

The negative-percentage Y values are doing something specific: at `-65%`, the image is **65% of its own height above** its container's top. At `-78%`, it's 78% above. So as you scroll Section 3 into view, the image **rises further into Section 2's space**. The pterodactyl's lower body lives in Section 3; its outstretched wings live in Section 2. The dark/light section boundary cuts through the creature.

This is the **same composition trick as a magazine spread where an image bleeds across the gutter**. The page now reads as one continuous spread instead of three stacked sections. The 220→450px spacer in Section 2 is the runway for this bleed; without that spacer, the pterodactyl would land on top of Section 2's content.

### 5. The CTA sliding-panel hover (signature finding #5)

The Explore Now button is `bg-[#1a1a1a]` with a child `bg-[#fcfcfc]` panel positioned absolute and `-translate-x-[101%]`. On hover the panel slides to `translate-x-0` over `duration-700 ease-[cubic-bezier(0.16,1,0.3,1)]`. Simultaneously: the leaf icon rotates `-12deg`, scales `110`, and translates `-1`; the button itself lifts `0.5px` and gains a `shadow-[3px_3px_0px_rgba(17,17,17,0.5)]` hard-pixel shadow; the text color inverts from white to `#111`.

Five things happen on one hover, all on the same 700ms timing and the same easing as the wordmark reveal. **The button hover is the wordmark animation in miniature** — same curve, same character, just for an interactive element instead of a brand reveal. This is **motion-as-language at its best**: every motion on the page descends from one easing curve, so the page feels authored by a single hand.

### Other motion details

- **2800ms video reveal delay** — the video doesn't appear until after the wordmark reveal completes (~1.9s) plus a ~900ms breathing pause. The hero arrives in two acts: act 1 is type, act 2 is world. By the time the video starts, the visitor has read the brand and is ready to receive content.
- **Mobile-menu hamburger animation:** two lines (`w-8 h-[1.5px]`) shrink/grow on hover (first → `w-6`, second → `w-10`), then rotate `+45deg` / `-45deg` with translateY when opened. `duration-300`. Classic Vercel-style hamburger, restrained.
- **The whileInView "once: true, margin -100px"** pattern is used on Section 2's headline reveal. Standard reveal-once-on-enter. Combined with the chapter auto-cycle and the pterodactyl scroll-driven reveal, the page has three distinct "viewport-aware" motion systems.

## Interaction patterns

- **Pills (Section 2):** rounded-full border-gray-300, hover inverts to bg-black text-white border-black. Icons from Lucide at `size 14, strokeWidth 2`. Five categories (Bone / Dna / Gem / Leaf / BookOpen — the icon library doing the conceptual sorting for the museum: skeletal, life, mineralogy, botanical, archival).
- **Pills (Section 3):** smaller, mono-text, same hover-invert pattern but in dark mode (border-gray-600 → bg-white text-black border-white). Two tiers of pills (S2 / S3) — same gesture, different palette context.
- **Chapter list rows:** click sets activeChapter; active row shows `ArrowUpRight` icon (size 22, strokeWidth 1, text-gray-400). The icon animates in/out — presumably opacity + slight translate-X — with the `key={chapter.name}` pattern.
- **Specimen card "View Details":** circle (w-10 h-10 rounded-full border-gray-400) with Plus icon, paired with text label. The plus-in-circle is the affordance vocabulary across the entire site — implies expand / reveal / open-record.
- **Scroll to explore:** w-12 h-12 circle with **two vertical lines as a pause icon, not a chevron**. This is unusual — normally scroll-cues are a down-arrow or a wiggling chevron. The pause icon reads as "the page is on pause, scroll to play," which fits the museum/exhibit metaphor. Tracking-widest uppercase mono "Scroll to explore" label.
- **Hamburger:** explicit z-60 above everything (the highest z-index on the page), so it stays clickable even when the mobile menu overlay is open. Mobile menu opens with `AnimatePresence` from `y: -20, opacity: 0` to `y: 0, opacity: 1` — drops down rather than sliding from a side.
- **No focus styles described in the brief.** A concern for accessibility on a museum site (broad audience, schools, public-funding requirements). Flag.

## IA & content structure

- **Navigation:** primary (Visit / Exhibitions / Discover / Learn / About) lives in the **right column of the hero sub-nav bar**, not in a traditional top nav. The "logo + nav" pattern has been broken apart — the logo is the entire top, the nav is below it in a metadata row. This is **anti-conventional but coherent**: it tells you the wordmark *is* the logo, and the nav is *commentary on the wordmark*.
- **Hero metadata grid:** `Natura / History / Museum` (three lines, expansion of the acronym) → arrow → tagline "Exploring the story of life on earth…" → arrow → nav links. The arrows are visual conjunctions — the page is **telling you the brand name expands to "Natural History Museum", which is exploring life on earth, which gives you these pages to visit**. The sub-nav is a sentence.
- **Hero specimen card** (T-Rex with Late Cretaceous, 68-66 million years ago, Length 12.3m, Height 4.0m) — a **museum object label** in the corner of the hero, suggesting the page itself is an exhibit. This is a clever IA move: the homepage is a specimen.
- **Section 2 categories:** Dinosaurs / Ancient Life / Minerals / Fossils / Learn More. Four content categories + one transactional. The transactional pill is **the same visual weight** as the content pills, which is unusual — usually CTAs get distinct styling. Here, "learn more" is just another category, which signals the museum's voice: *learning is a category, not a conversion.*
- **Section 3 chapter list:** Age of Dinosaurs / Fossils of Ancient Life / Reptiles of the Mesozoic / Marine Fossil Gallery / Prehistoric Giants. Five chapters, ordered roughly by audience expectation (dinosaurs first — the kid-magnet — then ascending in scholarship). `activeChapter` starts at `2` ("Reptiles of the Mesozoic"), **not at 0** — the page launches mid-cycle. This is a deliberate choice: starting at index 0 would feel like "loading the first item"; starting at index 2 feels like "you walked into the middle of an exhibit."
- **Footer line:** "DIGGING INTO OUR PLANET'S PAST" — the only true footer, in mono caps. Replaces the standard sitemap-newsletter-social footer entirely. This is **anti-pattern by the foundations doc** ("the footer is as designed as the hero") but **on-brand for this design** — a museum doesn't need a newsletter inline in its footer, it needs an exhibit caption.
- **No CTA below the hero.** The "Explore Now" button is in the hero's left sidebar; the rest of the page contains pills (browse) and chapter rows (browse). The page **does not ask for an action again after the hero**. The site is editorial more than transactional.

## Copy & voice

- **Headlines are imperatives or assertions, never questions.** "Step into the natural world…" / "Unearth the stories of our planet's past…" / "Curated from millions of years of wonder & discovery." Verbs in the imperative + ambient adjectives. Museum-curator voice — assured, slightly grandiose, never hyped.
- **Mono captions are documentary.** "WE DON'T JUST TELL STORIES." / "WE DON'T JUST DISPLAY FOSSILS / WE SHARE EARTH'S STORY" / "PALEONTOLOGY (C) 2026" / "DIGGING INTO OUR PLANET'S PAST". Each one is a **manifesto-fragment** — short, declarative, often using "we don't just X, we Y" rhetorical structure. The mono caps face make these read like **wall-text card excerpts**.
- **Tagline length discipline:** every mono label is ≤8 words. Every display headline is ≤12 words. Every body description is ≤20 words. Tight word counts feel curated, not generated.
- **Specimen labels are technical without being dry.** "Late Cretaceous period / 68-66 million years ago / Length 12.3 m / Height 4.0 m" — period, range, two dimensions. Identical to the label format on a real museum case. No "Did you know?" interpretation; the data is the voice.
- **Voice consistency check:** does the body description ("Step into the natural world and discover the stories written millions of years ago") feel like the same voice as the mono caps ("DIGGING INTO OUR PLANET'S PAST")? Yes — same register, same metaphor-economy, same restraint. Voice held across faces.

## Tech signals

This brief is **from a different toolchain than the surrounding motionsites.ai batch**, and the evidence is multiple converging signals:

1. **Cloudinary hosting (not CloudFront).** All assets — video, 5 chapter PNGs, pterodactyl PNG — are served from `res.cloudinary.com/dsdxaxkiz/...`. The motionsites.ai batch designs (#04 Aethera, #05 Velorah, #07 Jack 3D, #08 Vex, #09 Asme v2, #10 SkyElite, #11 VaultShield, #12 LinkFlow) all use `*.cloudfront.net` AWS-CloudFront-CDN URLs. Cloudinary is a different cloud-image platform with different URL conventions, transformation APIs, and pricing — a team-level switch, not a per-project asset choice.
2. **React 19** (`^19.0.1`) vs the motionsites batch's React 18.
3. **Vite 6** (`^6.2.3`) vs the motionsites batch's Vite 5.
4. **Tailwind 4** (`^4.1.14`) using the new `@tailwindcss/vite` plugin and `@theme` CSS-first config block — vs the motionsites batch's Tailwind 3 with PostCSS config.
5. **`@import "tailwindcss"` in CSS** — the Tailwind v4 import syntax. Tailwind 3 would use `@tailwind base / components / utilities`.
6. **The custom polygon-built SVG wordmark.** Every other batch site uses either text-as-display or an externally-loaded SVG/PNG logo. This one **hand-authored 10 polygons** for an "N", "H", "M". That's the work of a designer-engineer with time and aesthetic commitment, not a template-fork.
7. **The SandTransitionImage filter chain.** A 5-stage SVG filter (feTurbulence → feDisplacementMap → feOffset → feGaussianBlur → feColorMatrix) driven by `requestAnimationFrame` with two different easings is **not in any motionsites.ai template**. This is original work.

Other tech signals worth flagging:

- **Single App.tsx file** plus the SandTransitionImage helper in the same file. No component decomposition. This is **prototype-tier organization** (which is fine — the design lives or dies in one file, easy to reason about) but it's also the same pattern as the motionsites batch (single App.tsx). Whoever built this either shares a habit with that batch or is reusing the same Vite scaffold template.
- **`overflow-x-hidden` global.** The pterodactyl image is `w-[160vw]` on mobile — without `overflow-x-hidden` the page would horizontal-scroll on phones. Necessary plumbing.
- **TypeScript ~5.8.2** — recent TS, no surprises.
- **Lucide React 0.546.0** — recent Lucide. Used for icons in Section 2 pills and Section 3 circles + chapter ArrowUpRight.
- **No image optimization apparent.** The Cloudinary URLs are direct PNG/MP4 — no `f_auto,q_auto` transforms in the URL. The host supports it, the design isn't using it. Flag for production.
- **No `prefers-reduced-motion` handling described.** The wordmark reveal, the SandTransitionImage, the auto-cycle, the pterodactyl scroll-in — all run regardless of user preference. **Accessibility gap**, and a real one for a museum site.
- **The 5 PNG chapter images on Cloudinary are versioned `v1779624247` through `v1779624374`** — uploaded within ~127 seconds of each other on the same Cloudinary day. The pterodactyl is `v1779625001` — about 12 minutes later. The video is `v1779624998` — 3 seconds before the pterodactyl. **All assets were uploaded in a single afternoon session**, which suggests this design was built in a short focused sprint, not iterated across weeks.
- **The video filename** `magnific_use-img-2-as-the-exact-ba_Piu3X0W42C_wnrc8f.mp4` and the pterodactyl filename `ChatGPT_Image_May_23_2026_12_24_44_PM_1_lv1dne.png` reveal **AI-generated assets**: "magnific" is an AI image upscaler, "ChatGPT_Image" is the literal export filename from ChatGPT's image generation. The hero video and the pterodactyl were both AI-synthesized. The chapter images may also be. This is increasingly the 2026 baseline — high-craft sites pairing hand-built motion code with AI-generated stills.

## What's reusable (the steal-list)

In rough order of how often you'll reach for these:

1. **The 10px / `tracking-[0.2em]` / UPPERCASE / JetBrains-Mono micro-label as a universal metadata token.** Use it as section index, chapter counter, page caption, footer line, sub-nav. One CSS class, four jobs, immediately recognizable as "museum-grade metadata." Most of your sites have something like this already but don't apply it consistently — this design's discipline is the lesson.
2. **The SandTransitionImage SVG-filter dissolve.** Lift the filter chain (feTurbulence + feDisplacementMap + feOffset + feGaussianBlur + feColorMatrix) and the dual easing (quartic-out enter, cubic-in exit) wholesale. 900ms is the right duration. Use for any image-swap context where a crossfade feels too cheap.
3. **Hover-invert as the only state color in a monochrome palette.** Pills, circle icons, chapter rows all invert on hover (`border-gray-300 → border-black bg-black text-white`). Cheap, on-palette, requires zero new tokens, communicates interactivity unambiguously.
4. **The two-section overlap via negative-percentage `whileInView` Y values.** `y: "-65%" → y: "-78%"` makes an image bleed across a section boundary as you scroll. Pair with a deliberately-sized spacer (220→450px here) in the prior section. Reads as magazine-spread continuity instead of stacked-card monotony.
5. **The sliding-panel-on-hover CTA.** `bg-[#fcfcfc]` panel at `-translate-x-[101%]` slides to `0` on hover. `duration-700` matched to the page's master easing curve. The 101% (not 100%) avoids a sub-pixel sliver at the trailing edge.
6. **The chapter-list auto-cycle + manual-override pattern.** `setInterval` advances state every 3500ms; click handlers set the same state. Pair with `AnimatePresence mode="wait"` on the dependent visual. Kiosk-mode demo with full interactivity, ~15 lines of code.
7. **Wordmark-as-SVG-polygons with stagger reveal.** When the brand is short (3 letters), hand-author the polygons and `staggerChildren` them with `[0.16, 1, 0.3, 1]` easing. The reveal becomes the brand. The 2800ms-delay-before-video pattern lets the wordmark land before the world arrives.
8. **The `cubic-bezier(0.16, 1, 0.3, 1)` curve as page-wide easing token.** Same curve on wordmark reveal, CTA hover panel slide, anything that "arrives decisively." Motion-as-language: one curve, the page feels authored.
9. **Two tiers of pills with the same hover gesture in different palette contexts.** Section 2 pills are light-on-light with Inter; Section 3 pills are dark-on-dark with JetBrains Mono. Same invert-on-hover, different scale. Lets you have category-pills in two visual contexts on one page without inventing two interaction patterns.
10. **The pause-icon scroll-cue.** Two vertical lines (`w-[1px] h-[12px]`) inside a circle, instead of a down-chevron. Reads "the page is paused; scroll to play." Different from every other scroll-cue I've documented in the batch.

## What's NOT working / risks

- **`.text-mega` utility is defined and unused.** Either delete it or apply it. Dead CSS is a craft tell.
- **No `prefers-reduced-motion` handling.** Wordmark reveal (1.9s), SandTransitionImage (900ms per chapter swap × auto-cycle every 3.5s), pterodactyl rise on scroll — all are motion-intolerant-hostile. Real risk for a public-museum audience.
- **No focus-visible styles described.** Keyboard accessibility blind spot.
- **No image optimization on the Cloudinary URLs.** Direct PNG/MP4 with no `f_auto,q_auto,w_*` transforms. Page-weight risk.
- **The chapter auto-cycle resets on manual click but never pauses on hover.** A user who clicks a chapter to read it gets 3.5s before the page advances anyway. Should probably pause on hover/focus.
- **The pterodactyl `w-[160vw]` on mobile** likely overflows the layout horizontally, which is why `overflow-x-hidden` is global — but a user with reduced-motion + screen-reader might experience this as a layout that announces empty horizontal space. Worth testing.
- **AI-synthesized hero video and pterodactyl PNG** carry the usual risks of AI imagery: stochastic anatomical errors (a pterodactyl wing with the wrong number of bones), brand-genericity (every museum site that uses ChatGPT pterodactyls looks like the others), and licensing ambiguity (output IP is still being litigated in 2025–2026).
- **The Specimen card in the hero right sidebar** (T-Rex, dimensions) reads as a hardcoded curiosity, not a piece of dynamic content. If this is a real museum site, it should rotate or tie to the active chapter — otherwise it's a static visual prop pretending to be data.
- **No clear "Visit" call-to-action.** A museum site usually wants to drive ticket sales or visit-planning. The CTA is "Explore Now" (browse online), not "Plan Your Visit" (drive footfall). The IA is editorial-first; transactional intent is absent. For a portfolio piece this is fine; for a real museum, missing.

## Open questions

- Is the SandTransitionImage component originally from a public source (Codrops, a CSS-tricks demo) or hand-authored? The five-filter chain is specific enough that I suspect a reference but can't confirm without searching. Worth checking before lifting.
- Is `dsdxaxkiz` (the Cloudinary account ID) shared across multiple "different toolchain" designs in the queue (#13-#56)? If so, this is a **batch family** of its own. Worth grepping the staging directory.
- Was the NHM wordmark hand-drawn in a vector tool (Figma → SVG export) or generated from a font and traced? The polygon-count (3+3+4) suggests hand-authored — a font glyph would have more nodes.
- The `letterBlock` variant has `y: 120` initial — 120 units in a 100-unit viewBox = 1.2× the SVG's own height of clearance. The letters start fully off the bottom. Was that intentional clearance for a deliberate "from below the viewport" feel, or just a comfortable round number?
- Why does `activeChapter` start at index `2` and not `0`? Aesthetic / "mid-cycle" feel? Or a quirk of someone leaving in a debug value?
- The 5 chapter PNGs are all named `0X_<random>.png`. Are the contents dinosaur silhouettes / fossils / specimens? The mix-blend-lighten on `#0a0a0a` suggests light-on-dark imagery — probably translucent skeletal x-rays or scientific illustrations. Worth peeking at the actual files.
