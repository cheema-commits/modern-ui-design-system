# Design #53 — Duolingo Style Guide (Brand-Replica Design-System Showcase)

**Source:** User paste, batch 1, item 53 of 55 (originally numbered #55; deduped — Duolingo content was pasted twice)
**Captured:** 2026-05-29
**Category:** Design-system showcase / brand-replica style guide — comprehensive component catalog rendered as a 2×4 panel grid alternating light/dark theme
**Spec ref:** `knowledge/designs/_staging/53-duolingo-style-guide.md`
**One-line essence:** An unauthorized but meticulously faithful Duolingo brand-replica style guide that loads the company's actual logo SVG from `d35aaqx5ub95lt.cloudfront.net`, pulls the proprietary **Feather Bold** display font from `db.onlinewebfonts.com`, commits to Duolingo's saturated educational palette (#58CC02 green, #1CB0F6 blue, #100F3E dark blue, #FF4B4B red, #FF9600 orange, #FFC800 golden), pairs Nunito body with Feather Bold display, lays out an 8-panel 2-column grid of colors / typography / buttons / cards / components alternating light and dark theme variants, and reproduces Duolingo's signature **3D button physics** (a `box-shadow: 0 4px 0 darker-hue` "lip" that vanishes into `translateY(4px)` on `:active`) across every interactive element — the first design-system-as-deliverable in the batch, the first brand-replica/homage, and the first multi-color saturated palette after dozens of restrained mono-plus-accent batch siblings.

---

## First impression

Duolingo Style Guide is the **first design-system showcase in the batch** — not a marketing page, not a product UI, not a portfolio piece, but **a meta-document that catalogs design tokens**. After 52 designs that each render *a product story* (Stellar #46's AI hero, Behind the Lens #50's photography magazine, Design Rocket #52's course email, AI Website Builder #51's HLS hero), Design #53 pivots to **the page-as-spec**: every component lives on the page as a labeled, contextualized specimen, the visitor reads it the way a developer reads a Figma library or a typographer reads a font specimen.

What lands first is **the brand replica audacity**. The fixed top navbar loads Duolingo's actual logo — the green Duo owl wordmark — as an SVG pulled from `https://d35aaqx5ub95lt.cloudfront.net/images/splash/f92d5f2f7d56636846861c458c0d0b6c.svg` (Duolingo's production CDN, hash-named for cache-busting, 140×33px). Beside it: a 24px-tall 1px vertical divider, then a `11px / uppercase / letter-spacing 1.5px / gray` "STYLE GUIDE" label. The composition reads as **a sub-brand identity** — "DUOLINGO / STYLE GUIDE" rendered in the same anatomy as airline sub-brand naming ("UNITED / CARGO", "DELTA / VACATIONS"). The visitor cannot help reading this as *Duolingo's official brand portal* until they notice the URL bar says something else.

Below the navbar, the hero is **a chromatic announcement of the brand's character**: a centered headline reading "duolingo design" in **52px Feather Bold, lowercase, brand green `#58CC02`** on a gentle green-to-white vertical gradient background. The lowercase treatment is **Duolingo-canonical** — the company's marketing materials use lowercase headlines as a *friendly, approachable, child-safe* register. Below the headline, two CTAs render Duolingo's signature 3D button physics: a **green "GET STARTED" primary** with a `4px green-shadow #61B800` lip below it, and a **transparent "I ALREADY HAVE AN ACCOUNT" secondary** with a `2px gray border` and a `4px gray shadow` lip. Both buttons appear to *sit on the page surface with a physical edge below them* — when pressed, the shadow vanishes and the button drops 4px via `translateY`, simulating *the depression of a real plastic key*. This single interaction model is the entire reason Duolingo's buttons feel like *toys you want to press*.

Below the hero, the main grid commits to its scholastic-publication structure: **a 2-column CSS grid, no gap, 8 panels arranged 2×4, each panel marked with an uppercase section label** (COLOR PALETTE, TYPOGRAPHY, BUTTONS, CARDS, COMPONENTS) and **a 1px line extending to the panel's right edge via a `::after` pseudo-element**. The line-extending-from-label is the **textbook printed-style-guide convention** — open any Pantone color reference, any IDEO design system PDF, any major brand-book deliverable from Wolff Olins or Pentagram, and the section labels are formatted exactly this way. The convention signals: *this is a reference document, not a presentation*.

The alternation pattern — odd panels light (white bg), even panels dark (`#100F3E` Duolingo dark-blue bg) — turns the grid into **a theme-variant showcase**. Panel 1 (Colors, light) sits beside Panel 2 (Typography, light); below them Panel 3 (Buttons, light) beside Panel 4 (Buttons-on-dark); then Panel 5 (Cards, light) beside Panel 6 (Cards-on-dark); finally Panel 7 (Components, light) beside Panel 8 (Components-on-dark). The visitor scans down and sees **every component twice** — once in its default light context, once in its dark-mode variant — without any explicit theme-toggle. The grid *is* the toggle.

The vibe is **kids-education-tech crossed with serious design-system documentation** — Duolingo's playful saturated palette enforced through Swiss-printed-style-guide rigor. No competing visual mode reads quite the same: it's not a Vercel-style restrained mono-plus-accent (this is multi-color), it's not a Linear-style dark-default product surface (this is theme-mixed), it's not an Apple-style minimal-aesthetic (this is densely-cataloged). The reference is **Material Design's documentation site circa 2018**, or **Atlassian Design System's component pages**, or **Salesforce Lightning Design System** — all rendered through Duolingo's specific brand chrome.

---

## Layout & composition

### The fixed 64px navbar with sub-brand identity

```jsx
<nav className="fixed top-0 left-0 right-0 h-16 bg-white border-b border-[#E5E5E5] z-50">
  <div className="max-w-[1440px] mx-auto h-full px-10 flex items-center justify-between">
    <div className="flex items-center gap-4">
      <img src="https://d35aaqx5ub95lt.cloudfront.net/.../f92d5f2f7d56636846861c458c0d0b6c.svg"
           alt="Duolingo" width="140" height="33" />
      <div className="w-px h-6 bg-[#E5E5E5]" />
      <span className="text-[11px] tracking-[1.5px] uppercase text-[#777] font-bold">
        Style Guide
      </span>
    </div>
    <div className="hidden md:flex gap-8">
      {['Colors', 'Type', 'Buttons', 'Cards', 'Components'].map(link => (
        <a className="text-[13px] tracking-[0.5px] uppercase font-bold text-[#777]
                       hover:text-[#58CC02]">{link}</a>
      ))}
    </div>
  </div>
</nav>
```

The 64px navbar height is **the canonical fixed-nav height** (between Apple's 48px compact and Stripe's 80px generous) — appropriate for a content-dense reference document where the nav must stay visible but should never dominate the fold. The `bg-white border-b border-[#E5E5E5]` with no shadow is **the printed-document fingerprint**: the navbar reads as a hairline-separated page-header, not a floating UI bar. Most modern fixed navbars use `backdrop-blur` or `bg-white/80` for translucent depth; this design commits to **solid white with hairline** — a deliberate flatness that signals *documentation, not application*.

The **logo + divider + sub-brand-label** anatomy on the left is the design's most carefully-tuned trio. The Duolingo logo (140×33px) loads from production CDN with cache-busting hash — a detail that **proves the design was assembled by someone with access to inspect Duolingo's real assets**, not someone reconstructing from screenshots. The `w-px h-6 bg-[#E5E5E5]` divider is **24px tall, 1px wide, light-gray** — a hairline rule between two label elements. The "STYLE GUIDE" caption uses the same gray (`#777`) as the inactive nav links, formatted as **11px uppercase with 1.5px letter-spacing** — foundations specify +0.05em to +0.1em for caps (which at 11px would be ~0.55px to ~1.1px); 1.5px is **slightly over the foundations canonical**, justified at the small size where letters need extra breathing room to read clearly.

The five-link center nav (Colors, Type, Buttons, Cards, Components) maps **one-to-one to the panel categories** — clicking each link should anchor-scroll to its corresponding panel. The 13px uppercase bold treatment with 0.5px letter-spacing is **slightly heavier than the corner sub-brand label** (which is 11px / 1.5px tracking / bold) — the heavier nav links read as **primary navigation**, the lighter sub-brand label reads as **identity caption**. The two share the same visual family but different weights in the hierarchy.

The hover state shift from `text-[#777]` to `text-[#58CC02]` is the **brand-green-on-hover convention** — every interactive element in the design echoes the green primary color in some hover/active state. The green is **always the affordance signal**.

### The hero with green-to-white gradient and 3D button pair

```jsx
<section className="pt-20 pb-10 px-10 text-center 
                    bg-gradient-to-b from-[#58CC02]/10 to-white">
  <h1 style={{ fontFamily: 'Feather Bold' }}
      className="text-[52px] lowercase text-[#58CC02] leading-[1.1] mb-4">
    duolingo design
  </h1>
  <p className="text-[17px] text-[#777] max-w-[520px] mx-auto leading-[1.5] mb-8">
    A comprehensive system for crafting playful, accessible language learning experiences.
  </p>
  <div className="flex gap-4 justify-center flex-wrap">
    <button className="h-12 px-6 bg-[#58CC02] text-white text-[15px] font-bold uppercase
                       tracking-[0.5px] rounded-xl
                       shadow-[0_4px_0_#61B800]
                       active:shadow-none active:translate-y-[4px]
                       hover:bg-[#4BB200]
                       transition-all duration-100">
      Get Started
    </button>
    <button className="h-12 px-6 bg-transparent text-[#1CB0F6] text-[15px] font-bold uppercase
                       tracking-[0.5px] rounded-xl border-2 border-[#E5E5E5]
                       shadow-[0_4px_0_#E5E5E5]
                       active:shadow-none active:translate-y-[4px]
                       transition-all duration-100">
      I Already Have An Account
    </button>
  </div>
</section>
```

The hero's `bg-gradient-to-b from-[#58CC02]/10 to-white` is a **10%-green to white vertical gradient** — at 10% alpha, the green is barely a tint, reading as **a green-tinted off-white wash** rather than a colored background. The gradient direction (top-green, bottom-white) anchors the hero to the white grid below — the visitor's eye flows from the gentle green wash down into the white panels without a hard boundary. This is **atmospheric-gradient-as-section-bridge** rather than gradient-as-feature.

The 56px top / 40px sides / 40px bottom padding (`pt-20 pb-10 px-10`) gives the hero **balanced vertical airspace** — enough to feel like a proper hero, not so much that it dominates the page (this is a style guide, the panels are the content). The `text-center` commits to symmetric composition — appropriate for a *headline announcement* register.

The **52px Feather Bold lowercase headline** is the design's most identifiable brand moment. Feather Bold's character at 52px is unmistakable: **wide, friendly, sans-serif with slight serif-suggestion at terminals, rounded corners on every junction**, leaning toward what type designers call **"chunky humanist"**. The lowercase treatment is **Duolingo-canonical**: the company's marketing pages, app onboarding, and educational materials all default to lowercase headlines as a *friendly, approachable, low-formality* register. Uppercase Feather Bold would read as *shouting institutional*; lowercase reads as *encouraging tutor*.

The two CTAs implement **Duolingo's signature 3D button physics**, which deserves its own subsection:

### The 3D button effect — Duolingo's signature physics

```css
.dp-button-primary {
  background: #58CC02;
  color: white;
  border-radius: 12px;
  box-shadow: 0 4px 0 #61B800;  /* the "lip" */
  transition: all 0.1s;
}
.dp-button-primary:active {
  box-shadow: none;
  transform: translateY(4px);
}
.dp-button-primary:hover {
  background: #4BB200;
}
```

The trick is **a 0-blur box-shadow used as a solid colored lip below the button**. Standard box-shadow with blur creates a soft drop shadow — `box-shadow: 0 4px 8px rgba(0,0,0,0.1)` produces a fuzzy gradient. But `box-shadow: 0 4px 0 #61B800` (the **last value being `0` blur**) produces **a solid hard-edged copy of the button's silhouette, offset 4px downward**, in a slightly darker shade of the button's color. The visual effect: the button has **a 4px-tall colored "edge" or "lip"** below it, the way a real plastic key has visible side-walls.

On `:active`, two things happen simultaneously:
1. `box-shadow: none` — the lip vanishes
2. `transform: translateY(4px)` — the button drops 4px downward, occupying the space the lip just vacated

The combined illusion: **the button has been pressed down, depressing into where its own shadow-lip was**. The 100ms transition duration is **deliberately quick** — faster than the foundations' UI canonical (150-400ms) — because the eye reads it as *mechanical, instantaneous physical depression*, not *animated UI fade*. Slower would feel sluggish; instant (0ms) would feel jarring; 100ms is the sweet spot for *snappy-but-readable*.

This pattern is **Duolingo's most signature visual identity beyond the green owl mascot**. The buttons feel *tappable* in a way most digital buttons do not — they have **perceived mass and tactility**. Children and adults both *want to press them*. The 3D button effect is **gamification-by-haptic-suggestion** — it makes the entire app feel like a *toy* rather than a *productivity tool*, which is the entire psychology of Duolingo's product strategy.

The discipline: **every interactive element in the design uses this same physics**. Primary buttons (green over green-shadow), secondary buttons (gray-bordered over gray-shadow), danger buttons (red over darker-red shadow), even the small variants — all use the same `0 4px 0 [darker-hue]` + `translateY(4px) on :active` pattern. The shadow color is always **the same hue as the button, but darker by ~10% lightness**. For green button `#58CC02`, the shadow is `#61B800` (slightly more green, slightly darker). For red `#FF4B4B`, the shadow is `#CC3C3C`. For the white "TRY 1 WEEK FREE" button on dark, the shadow is `#88879F` (a muted gray-purple that contrasts against the `#100F3E` dark-blue background).

The **`hover:bg-[#4BB200]`** is the **canonical lighter-darker hover** — the button background shifts 5% darker on hover (without translating, without losing the lip). The hover and active states are **separate but complementary**: hover signals *I am the click target*, active signals *I am being pressed*. The visitor moves through three distinct states: rest (button + lip) → hover (darker button, lip still there) → active (no lip, button depressed).

### The main grid — 2 columns, no gap, max-width 1440px

```jsx
<main className="grid grid-cols-1 md:grid-cols-2 max-w-[1440px] mx-auto">
  <Panel theme="light" label="Color Palette">{/* swatches */}</Panel>
  <Panel theme="light" label="Typography">{/* type rows */}</Panel>
  <Panel theme="light" label="Buttons">{/* button variants */}</Panel>
  <Panel theme="dark"  label="Dark Theme Buttons">{/* dark buttons */}</Panel>
  <Panel theme="light" label="Cards">{/* card examples */}</Panel>
  <Panel theme="dark"  label="Dark Theme Cards">{/* dark cards */}</Panel>
  <Panel theme="light" label="Components">{/* badges, toggles, etc */}</Panel>
  <Panel theme="dark"  label="Dark Theme Components">{/* dark components */}</Panel>
</main>
```

The grid is **2 columns at md+, single column at mobile**. The `max-w-[1440px]` ceiling is **at the wider end of the modern marketing range** (foundations specify 1280-1440px; 1440 is the upper bound), appropriate for a documentation page that benefits from showing more content per row.

The **`gap-0` (no gap between panels)** is the design's most distinctive grid decision. Most modern grids use 16-32px gaps between cells; this design commits to **adjacent, edge-sharing panels**. Combined with each panel's `border-right` and `border-bottom` (with the even-column panels having `no right border` to avoid double-borders against the grid edge), the panels form a **continuous tabular grid** — like a spreadsheet or a periodic table. The visual reference is **a printed reference document**: dictionary pages, encyclopedia spreads, scientific reference posters all use edge-sharing cells with thin rules between them.

The trade-off: edge-sharing panels feel **denser and more catalog-like** than gapped panels (which feel **lighter and more presentation-like**). For a style guide whose purpose is *to be referenced quickly*, the dense catalog reads correctly. For a marketing page, the gap-0 grid would feel oppressive.

Each panel uses **36px vertical padding + 40px horizontal padding** (`py-9 px-10`). The asymmetric padding (more horizontal than vertical) gives the panels **slight horizontal-emphasis breathing room** — content centers comfortably across the panel's width, doesn't crush against the side borders.

### The section label with extending hairline rule

```jsx
<div className="relative mb-6">
  <span className="text-[11px] font-extrabold uppercase tracking-[2px] text-[#AFAFAF]
                   bg-white pr-3 relative z-10">
    Color Palette
  </span>
  <div className="absolute top-1/2 left-0 right-0 h-px bg-[#E5E5E5] -z-0" />
</div>
```

The section label anatomy is **textbook printed-style-guide convention**:
- `11px font-extrabold uppercase` — small, bold, caps for **label register**
- `tracking-[2px]` — deep positive caps tracking (above the foundations' +0.1em canonical, calibrated for the 11px scale)
- `text-[#AFAFAF]` — the muted gray nav-text color, intentionally **less visually present than the content below**
- **`bg-white pr-3 relative z-10`** — the label has a white background with right padding, sitting above the hairline rule that runs the full panel width

The result: a **labeled section divider** where the label appears to *interrupt* a hairline rule that extends to the right edge of the panel. Pull any Pantone color reference, any IDEO design system PDF, any major brand-book deliverable, and this is **the canonical "section label with extending rule" pattern**. The convention signals *this is a structured reference document*, not a marketing page.

The dark-theme panels invert the colors: label text becomes white with `bg-[#100F3E]` matching the dark-blue panel background, hairline becomes `rgba(255,255,255,0.1)` — a 10% white hairline that registers without harshness on the dark surface.

---

## Typography

### Nunito + Feather Bold — the brand-specific pair

```css
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;500;600;700;800;900&display=swap');

@font-face {
  font-family: 'Feather Bold';
  src: url('https://db.onlinewebfonts.com/c/14936bb7a4b6575fd2eee80a3ab52cc2?family=Feather+Bold') format('woff2');
  font-weight: 700;
  font-display: swap;
}

:root {
  --font-body: 'Nunito', 'DIN Round Pro', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-display: 'Feather Bold', 'Nunito', sans-serif;
}
```

The font stack is **the design's most unmistakable brand-replica decision**. Two faces:

**Nunito** (Google Fonts, weights 400/500/600/700/800/900) — a **rounded, friendly, humanist sans** designed by Vernon Adams. Nunito's character is defined by **soft, rounded terminals** on every letter, **generous letter-spacing** at default tracking, and **wide proportions** that read as *open, approachable, child-safe*. The full weight range (400-900) gives the design **comprehensive emphasis options** — from the 400 utility text to the 900 super-bold accents.

**Feather Bold** is **Duolingo's proprietary custom display font**, designed in-house specifically for the Duolingo brand. The font is loaded from **`db.onlinewebfonts.com/c/14936bb7a4b6575fd2eee80a3ab52cc2`** — a third-party web font CDN that distributes commercial fonts (often without proper licensing). The CDN hash and `family=Feather+Bold` query parameter suggest the font was **extracted from Duolingo's production assets and re-hosted by onlinewebfonts.com** for unauthorized public download.

This is **the batch's first brand-specific font** — every prior design used either Google Fonts open-source faces (Inter, Geist, Instrument Serif, Outfit, Bricolage Grotesque) or assumed commercial faces from premium foundries (Söhne, Editorial New) but didn't load them specifically. Duolingo Style Guide commits to loading **the actual brand font from a third-party CDN** — a move that's **technically copyright-questionable** but signals **the design's commitment to brand fidelity**.

Feather Bold's character at display sizes (32px-52px) is **the unmistakable Duolingo voice**: rounded geometric letterforms with **slightly varied stroke widths** (not perfectly uniform like Futura), **horizontal terminals on most letters** but with a few characteristic flourishes (the `a` has a curved tail, the `g` has a single-storey design), **wide aperture on the `e` and `c`**, and **a friendly squareness to the `m` and `n`**. The font reads as **the lovechild of Chunk Five, Bookman, and a rounded sans** — distinctively *children's-book-illustrated* while remaining functional at UI scales.

The choice to use Feather Bold **only for the display headline and display panel sample**, with Nunito for all body and UI text, is **the typographic brand convention**: Feather Bold is the *signature voice*, Nunito is the *legible support*. Using Feather Bold for body text would compromise legibility (it's designed for display); using Nunito for the headline would lose the brand fingerprint.

The fallback stack `'Nunito', 'DIN Round Pro', -apple-system, BlinkMacSystemFont, sans-serif` is the **production-conservative web fallback chain**: Nunito (primary, Google Fonts) → DIN Round Pro (commercial round sans, similar character) → system UI fonts (-apple-system on macOS, BlinkMacSystemFont on Chrome). The chain ensures **visual coherence across all loading states** — if Nunito fails to load, the page falls back to a similar rounded humanist sans rather than a generic sans-serif.

### The 6-row typography panel — the type ladder catalog

The Typography panel (Panel 2) is **the design's type-system documentation**:

```jsx
<div className="space-y-5">
  <TypeRow size="48px" weight="Feather Bold" sample="Display" color="green" />
  <TypeRow size="32px" weight="Bold 700" sample="Heading One" color="gray-text" />
  <TypeRow size="28px" weight="Feather Bold" sample="heading two" color="green" />
  <TypeRow size="18px" weight="Medium 500" sample="Body text paragraph..." color="gray-text" />
  <TypeRow size="14px" weight="Bold 700" sample="CAPTION LABEL" uppercase color="gray-text" />
  <TypeRow size="12px" weight="Semi 600" sample="Small utility text" color="gray-light" />
</div>
```

Each `TypeRow` renders as **a meta-column + sample-text horizontal layout**:

```jsx
function TypeRow({ size, weight, sample, color, uppercase }) {
  return (
    <div className="flex items-center gap-6">
      <div className="w-20 text-right">
        <div className="text-[11px] font-bold text-[#1CB0F6]">{size}</div>
        <div className="text-[10px] text-[#AFAFAF]">{weight}</div>
      </div>
      <div className={`${color} ${uppercase ? 'uppercase' : ''}`}
           style={{ fontSize: size, fontWeight: weight, 
                    fontFamily: weight.includes('Feather') ? 'Feather Bold' : 'Nunito' }}>
        {sample}
      </div>
    </div>
  );
}
```

The meta-column (80px wide, right-aligned) shows **size in 11px brand-blue bold + weight label in 10px nav-gray** — the type-spec annotation pattern lifted from print typography specimens. The 11px size value uses brand blue `#1CB0F6` because **the size is the most useful metadata** (the visitor scans the size to identify the type role); the 10px weight label uses muted gray because **the weight is secondary information**. The two-tier metadata typography establishes a **micro-hierarchy within the annotation itself** — a tiny taste of the design system's hierarchy thinking.

The 6-row ladder progresses **48px → 32px → 28px → 18px → 14px → 12px** — a **non-modular scale** (the ratios don't follow a clean 1.25 or 1.333 step). The progression is **functional-not-mathematical**:
- 48px: **Display** (page-level headline)
- 32px: **Heading One** (section-level)
- 28px: **Heading Two** (subsection-level)
- 18px: **Body** (paragraph copy)
- 14px: **Caption** (label/metadata)
- 12px: **Small** (utility/microcopy)

The **alternation of green and gray colors** (display green, H1 gray, H2 green, body gray, caption gray, small gray-light) maps **Feather Bold display moments to brand green** and **Nunito utility text to neutral gray**. The pattern signals: *when the brand voice speaks (display), it's green; when the system speaks (utility), it's gray*.

The **lowercase "heading two"** specimen demonstrates the **Duolingo lowercase headline convention** explicitly — the visitor sees the same lowercase treatment as the hero headline, but smaller and labeled.

The Body 18px Medium 500 sample is **above the foundations' default body weight (400)** and **at the upper end of the body sizing range** (15-18px). Duolingo's choice of 18px / 500 weight body is **the educational-app reading-distance optimization**: app users often read at arm's length on phones, often in distracted contexts (waiting, commuting), often on smaller screens. The slightly-larger, slightly-heavier body text **maintains legibility** across these conditions.

The Caption 14px / Bold 700 / uppercase / +tracking is **the canonical small-caps-label pattern** — used throughout the design for badges, button text, nav links, section labels. The 700 weight at 14px is **the foundations-recommended caps-as-medium-or-semibold** taken to **bold** — appropriate for Duolingo's chunky-confident voice.

---

## Color

### The saturated multi-color palette — counter to batch restraint

```
Brand primary:    --green: #58CC02       (oklch ~75% 0.21 130)
Brand hover:      --green-hover: #4BB200  (oklch ~67% 0.20 130)
Brand shadow:     --green-shadow: #61B800 (oklch ~70% 0.20 125)
Brand alt:        --footer-green: #4EC604 (oklch ~70% 0.21 130)

Brand secondary:  --blue: #1CB0F6        (oklch ~71% 0.16 230)
Brand dark:       --dark-blue: #100F3E   (oklch ~17% 0.10 280)

Semantic danger:  --red: #FF4B4B         (oklch ~65% 0.22 25)
Semantic warn:    --orange: #FF9600      (oklch ~74% 0.18 55)
Semantic premium: --golden: #FFC800      (oklch ~84% 0.16 85)

Neutral text:     --gray-text: #4B4B4B   (oklch ~37% 0 0)
Neutral muted:    --gray-light: #777777  (oklch ~52% 0 0)
Neutral nav:      --nav-text: #AFAFAF    (oklch ~73% 0 0)
Neutral border:   --border-color: #E5E5E5 (oklch ~92% 0 0)
```

The palette is **12 hand-picked colors** organized into **four functional groups**: brand (4 greens + blue + dark-blue), semantic (red + orange + golden), neutral text (3 grays), and structural border (1 light gray). 

This is **the batch's most saturated multi-color palette** by a significant margin. Where Linear holds to mono-plus-one-purple, Vercel holds to mono-plus-one-blue, Plain holds to mono-plus-one-red, and the batch's recent designs (Behind the Lens #50, Design Rocket #52) commit to single-hue + neutral systems, Duolingo Style Guide deploys **6 saturated hues simultaneously** (green, blue, dark-blue, red, orange, golden) plus 3 neutral grays plus the border. The total chromatic vocabulary is **10 distinct hues**.

The choice violates the foundations' restraint principle ("One brand color held religiously") — but Duolingo's brand context **justifies the violation**. Educational apps for children and beginners use **multi-color systems** because:
1. **Color-coded information** is foundational to pedagogy (red for errors, green for correct, blue for hints, orange for streaks, gold for premium)
2. **Saturated chroma triggers attention** in distracted-context users (children, language learners)
3. **Multi-color signals "fun" and "approachable"** in a way monochrome signals "professional"

Duolingo's brand is **deliberately the antithesis of restraint-as-premium**. The brand says: *we are not Linear, we are not Vercel, we are not enterprise SaaS — we are a friendly green owl that wants you to learn Spanish through cute lessons*. The saturated palette is **brand strategy expressed as color strategy**.

### The green-shadow ladder — same hue, three lightness steps

```
#58CC02 — Primary green        (button face)
#4BB200 — Hover green          (button hover)
#61B800 — Shadow green         (button "lip")
#4EC604 — Footer green         (slightly different alt)
```

The four greens are **a tightly-controlled hue family** — all in the 125-130° hue range (the green-yellow region), all at high chroma (0.20-0.21), all at high lightness (70-75%). The variations are **lightness adjustments for functional roles**:
- **#58CC02** at L=75 — the default brand presence
- **#4BB200** at L=67 — darker for hover (8% lightness reduction, the foundations-canonical hover darken)
- **#61B800** at L=70 — slightly darker than primary but lighter than hover; **calibrated specifically for the shadow lip** to read as *the same color but in shadow* (not as *a different color*)
- **#4EC604** at L=70 — used in footer; effectively interchangeable with #61B800

The discipline of **four greens for four roles** (primary, hover, shadow, alt) is the design system's **brand-color tuning sophistication**. A less-disciplined system would use a single green everywhere; a more-fragmented system would use 7-8 greens with no clear roles. Duolingo's four-green discipline is **the right level of granularity** — enough variation to support functional state changes, not so much that it loses coherence.

### The dark-blue `#100F3E` — the dark-mode signature

The `#100F3E` dark-blue is **Duolingo's dark theme background** — not pure black, not Apple-canonical near-black, not Vercel-style dark gray, but **a deep navy with blue undertone**. OKLCH ≈ `oklch(17% 0.10 280)` — low lightness (17%), mid chroma (0.10), violet-blue hue (280°). The color is **distinctly more chromatic than typical dark-mode backgrounds** — most dark themes use neutral grays (`#0a0a0a`, `#111111`, `#16161a`) for the bg; Duolingo uses a **chromatic dark color** that reads as *deep midnight ocean* rather than *void*.

The choice ties the dark theme to **Duolingo's identity color palette**. Where Vercel's dark mode is *the absence of color* (a backdrop for the brand blue), Duolingo's dark mode is **a dark version of the brand itself** — the dark-blue is one of the brand colors, used at maximum darkness as the background. This is **brand-color-as-bg-color** rather than **neutral-as-bg-color**, and it gives the dark panels a distinctly Duolingo character.

The chromatic dark-blue means **the dark panels feel warmer and more brand-coherent** than a neutral dark would — but it also means **white text on dark-blue produces slightly less contrast** than white on pure black. The pairing white-on-#100F3E delivers ~13.5:1 contrast (well above WCAG AAA), so legibility is fine; the choice is **chromatic-coherence over absolute-contrast**.

### The semantic color trio — red, orange, golden

```
Red:    #FF4B4B  — danger / errors / streak-broken / "delete"
Orange: #FF9600  — warning / streaks / energy / "in progress"
Golden: #FFC800  — premium / mastery / achievement / "PRO"
```

The three semantic colors **map to Duolingo's specific app states**:
- **Red** — used for *incorrect answers, streak breaks, deletion actions, error states*. Saturated, high-energy, attention-grabbing.
- **Orange** — used for *streak counters, fire flames, "in progress" badges*. Slightly less aggressive than red, warmer, energy-without-alarm.
- **Golden** — used for *premium subscription, mastery achievements, "SUPER" badge, crown levels*. Reads as *gold metal, valuable, rare*.

The discipline: **each color has a specific semantic role**, never reused for unrelated purposes. Red is *only* for danger/error, never for promotional CTAs. Orange is *only* for streaks/energy, never for warnings. Golden is *only* for premium, never for highlights. This **strict semantic mapping** is what makes multi-color systems work — when a visitor sees orange, they immediately know *this is a streak / progress / energy moment* without ambiguity.

The foundations call out this discipline explicitly: *"Don't overload. Red for both errors AND CTAs is confusing."* Duolingo's color system **lands this principle perfectly** — each hue carries one meaning, the meanings don't overlap.

### The brand-blue `#1CB0F6` — the secondary color

The brand blue `#1CB0F6` ≈ `oklch(71% 0.16 230)` is **Duolingo's secondary color** — used for *the secondary button text*, *the "POPULAR" badge*, *the IN PROGRESS badge*, *the meta-column type-spec numbers*. The blue is **lighter and more cyan than typical brand blues** — `#1CB0F6` is at 230° hue (slightly cyan-leaning), where most brand blues sit at 240-260° (more pure blue).

The cyan-lean makes the blue read as **softer, friendlier, more sky-like** than corporate-blue conventions. This is **brand-character through hue choice** — the same lightness/chroma at 250° would feel *professional, corporate, distant*; at 230° it feels *approachable, optimistic, atmospheric*.

The blue is **functionally the second brand color** but **visually subordinate to the green**. In Duolingo's design system, green is *the action / progress / correct* color, blue is *the secondary / hint / informational* color. The design's hero CTA pair makes this explicit: green primary button (action), blue-text secondary button (alternative).

---

## Motion

### The 100ms button physics — Duolingo's mechanical-press transition

```css
.dp-button {
  transition: all 0.1s;
}
.dp-button:active {
  box-shadow: none;
  transform: translateY(4px);
}
```

The **100ms transition** on the button physics is **deliberately faster than the foundations' UI canonical (150-400ms)**. The reasoning: the button-press effect is **simulating a mechanical phenomenon** (a key being depressed), not a *UI state change*. Mechanical depression is **near-instantaneous** in physical reality — a real plastic key drops in ~30-50ms when pressed. Digital simulation at 100ms is **slightly slower than real physics for perceptual readability** — fast enough to feel mechanical, slow enough that the visitor can perceive the depression as an animation rather than an instantaneous state swap.

The `transition: all` is **production-acceptable but not optimal** — animating *all* CSS properties when only box-shadow and transform need to animate. The more performant version would be `transition: box-shadow 0.1s, transform 0.1s`. For a style guide demo, `transition: all` is fine; for a high-traffic production site, the specific property list would reduce paint cost.

### The hover hover-no-translate — distinct from active

The hover state changes **only the background color** (`hover:bg-[#4BB200]`), not the shadow or the transform. The button stays at its rest position with its shadow lip intact, but darkens slightly. This is the **canonical "I am the click target" hover** — color shift signals interactivity without committing to the mechanical-press state (which is reserved for `:active`).

The two-state hover/active distinction is **important for affordance clarity**:
- **Hover** = *this is clickable, your cursor is on it*
- **Active** = *you are currently pressing it*

Some lesser button systems collapse these into a single state (the button changes on hover and stays that way). Duolingo's two-state system maintains the **standard tactile vocabulary**: visual attention (hover), physical commitment (active).

### The card hover with `translateY(-4px)` lift

```jsx
<div className="bg-white border-2 border-[#E5E5E5] rounded-2xl p-6
                transition-all duration-200
                hover:translate-y-[-4px] hover:shadow-lg
                cursor-pointer">
  {/* card content */}
</div>
```

Card hovers use **translate-Y(-4px) + shadow-lg** — the card lifts 4px upward while gaining a soft shadow. The 200ms duration is **slower than the button's 100ms** — appropriate for cards (which are *larger, more passive* objects) vs buttons (which are *smaller, more interactive* objects). The 4px lift is **the same magnitude as the button drop** — establishing a **system-wide 4px motion vocabulary**.

The card lift signals *this card is selectable/clickable* without the mechanical-press simulation. Cards aren't pressed like buttons; they're hovered to inspect, then clicked to navigate. The lift-with-shadow reads as **the card rising toward your cursor** — the inverse of the button's depress-on-press.

### The swatch hover with `scale(1.05)`

```jsx
<div className="aspect-square rounded-xl
                transition-all duration-200
                hover:scale-[1.05] hover:shadow-lg">
  {/* color swatch */}
</div>
```

Color swatches use **`scale(1.05)` + shadow-lg** on hover. The 5% scale-up is **slightly above the foundations' canonical 1.02-1.03** — appropriate for *small inspection targets* (color swatches are typically 100×100px) where a larger scale is needed to clearly signal hover. At 100×100px, a 1.05 scale grows the element by 5px in each dimension — *perceptible but not jarring*.

The pattern signals **examination affordance** — *click to copy the color value, or look closer*. This is the canonical interaction for swatches in design tools (Figma's color picker, Sketch's swatch panel, Adobe's color libraries all use similar scale-on-hover).

### What's absent — no Framer Motion, no entrance animations

The design specifies **no entrance animations**, **no scroll-driven motion**, **no Framer Motion library import**, **no `prefers-reduced-motion` guard**. The design is **pure CSS hover/active states** with no JS motion library.

This absence is **appropriate for a style guide**. Marketing pages benefit from cinematic entrances (Design #51 AI Website Builder's 4-step stagger, Behind the Lens #50's masthead reveal) because they're *presentations*. A style guide is **a reference document** — visitors arrive to look up a specific component, not to be entertained by a choreographed entrance. Entrance animations would slow the reference's primary use case (*scroll/scan/find*).

The lack of `prefers-reduced-motion` guard is **slightly underspecified for production** — even CSS transitions should honor the user's reduced-motion preference. Production should add `@media (prefers-reduced-motion: reduce) { .dp-button { transition: none } }`. For a style guide demo, the absence is acceptable.

---

## Components

The Components panels (7 light, 8 dark) catalog **the comprehensive UI component library**. Each component is **a small specimen with its label**, organized in a vertical stack.

### Badges — the pill-tag system

```jsx
function Badge({ color, label }) {
  const colors = {
    green: { bg: '#58CC02', text: 'white' },
    blue:  { bg: '#1CB0F6', text: 'white' },
    red:   { bg: '#FF4B4B', text: 'white' },
    orange:{ bg: '#FF9600', text: 'white' },
    golden:{ bg: '#FFC800', text: '#4B4B4B' },
  };
  return (
    <span className="inline-flex items-center px-3 py-1 rounded-full
                     text-[11px] font-bold uppercase tracking-[0.5px]"
          style={{ background: colors[color].bg, color: colors[color].text }}>
      {label}
    </span>
  );
}
```

The 5 badge variants (COMPLETED green, IN PROGRESS blue, FAILED red, STREAK orange, PREMIUM golden) demonstrate **the semantic color system in action**. Each badge:
- **Pill shape** (`rounded-full`) — friendly, soft, non-corporate
- **11px uppercase + 0.5px tracking + 700 weight** — the canonical caps-label treatment
- **3px / 12px padding** (`px-3 py-1`) — compact, fits inline with text
- **White text on color, except golden** which uses dark-gray text for legibility (golden + white is 1.8:1 contrast, golden + #4B4B4B is 8.4:1)

The **golden + dark-text exception** is the design's most carefully-tuned contrast decision. Golden (`#FFC800`) at L=84 is too light to support white text legibly. The system **automatically swaps to dark text** for this color. A less-disciplined system would either (1) use white text on golden and accept the legibility failure, or (2) darken the golden to make white work. Duolingo's choice — keep the brand golden, swap the text — is the **brand-fidelity-over-uniformity** principle.

### The toggle switch — 48×28 with white circle thumb

```jsx
function Toggle({ checked, onChange }) {
  return (
    <button onClick={onChange}
            className={`w-12 h-7 rounded-full transition-colors duration-200
                        ${checked ? 'bg-[#58CC02]' : 'bg-[#E5E5E5]'}
                        relative`}>
      <span className={`absolute top-0.5 left-0.5 w-6 h-6 rounded-full bg-white
                        transition-transform duration-200
                        ${checked ? 'translate-x-5' : 'translate-x-0'}`} />
    </button>
  );
}
```

The toggle is **48×28px** with a **24×24 white circle thumb** that translates 20px left-to-right on state change. The track changes color from `#E5E5E5` (off) to `#58CC02` (on). Both transitions run 200ms.

The dimensions are **the iOS toggle canonical** — Apple's `UISwitch` is roughly 51×31, Material Design's `Switch` is 52×32. Duolingo's 48×28 is **slightly more compact**, fitting the design's overall friendly-but-utilitarian register.

The pattern is **standard toggle anatomy** with no Duolingo-specific innovations — the design uses the conventional pattern because it's *correct and recognized*. Inventing a custom toggle would compromise accessibility (users wouldn't recognize the affordance) without any brand-fidelity benefit (toggles aren't a strong Duolingo brand element).

### Progress bars — hue-coded with rounded-pill geometry

```jsx
function ProgressBar({ value, color }) {
  return (
    <div className="w-full h-3 bg-[#E5E5E5] rounded-full overflow-hidden">
      <div className="h-full rounded-full transition-all duration-300"
           style={{ width: `${value}%`, background: color }} />
    </div>
  );
}
```

The 3 progress bars in Panel 7 (85% green, 60% blue, 35% orange) demonstrate **the color-coded progress pattern**. The geometry is **canonical fitness-app progress** — a 12px-tall rounded-pill track with a fill that uses the same border-radius (creating perfectly-fitting rounded ends).

The **hue mapping** is implicit semantic communication:
- Green progress = *good progress, on track*
- Blue progress = *informational, neutral*
- Orange progress = *warning, attention-needed*

Without labels, the visitor reads the colors as *traffic-light states*. This is **gamification through chromatic emotion** — Duolingo's specific psychological tactic for keeping learners engaged.

### Tooltips — bubble with arrow tail

```jsx
function Tooltip({ children, content }) {
  return (
    <div className="relative group inline-block">
      {children}
      <div className="absolute bottom-full left-1/2 -translate-x-1/2 mb-2
                      px-3 py-2 bg-[#100F3E] text-white text-[12px] rounded-lg
                      opacity-0 group-hover:opacity-100 transition-opacity duration-200
                      pointer-events-none whitespace-nowrap">
        {content}
        <div className="absolute top-full left-1/2 -translate-x-1/2 
                        border-4 border-transparent border-t-[#100F3E]" />
      </div>
    </div>
  );
}
```

The tooltip uses **dark-blue bg + white text + arrow tail** — the canonical tooltip anatomy. The arrow tail is constructed with **CSS border-triangle technique** (`border-4 border-transparent border-t-[#100F3E]`) — a 4-side border with 3 transparent sides and one colored side creates a triangle pointing down toward the trigger element.

The 200ms opacity transition on `group-hover` is standard. The `pointer-events-none` ensures the tooltip doesn't interfere with hover on the trigger. The `whitespace-nowrap` prevents the tooltip from wrapping to multiple lines (production tooltips often need a `max-width` cap for long content).

### The streak counter — fire emoji + number

```jsx
<div className="flex items-center gap-2 px-4 py-2 bg-[#FF9600]/10 rounded-full
                border-2 border-[#FF9600]">
  <span className="text-2xl">🔥</span>
  <span className="text-2xl font-extrabold text-[#FF9600]">42</span>
</div>
```

The streak counter is **the design's most brand-iconic component** — Duolingo's *streak* (consecutive days of practice) is the company's core retention mechanic, and the fire-emoji + number pill is its visual signature. The orange `#FF9600` is **the streak hue** (deliberately not red, which would signal danger; deliberately not gold, which would signal premium). Orange = *energy, momentum, fire*.

The pill geometry (`rounded-full`) with `2px orange border + 10% orange bg` is **the outlined-pill pattern** — the streak feels *contained and protected*, not just floating. The fire emoji 🔥 is **the universal streak symbol** (used by Snapchat, Discord, gaming achievements universally).

### Language pills with flag SVGs — Panel 8 signature

```jsx
function LanguagePill({ flag, language, active }) {
  return (
    <button className={`flex items-center gap-3 px-4 py-2 rounded-xl border-2
                        transition-all duration-200
                        ${active 
                          ? 'bg-white/10 border-white' 
                          : 'bg-transparent border-white/20 hover:bg-white/5'}`}>
      <img src={flag} alt="" className="w-6 h-[18px] rounded" />
      <span className="text-white text-[14px] font-bold uppercase tracking-[0.5px]">
        {language}
      </span>
    </button>
  );
}

<LanguagePill flag="https://d35aaqx5ub95lt.cloudfront.net/.../es.svg" 
              language="Spanish" active />
<LanguagePill flag="https://d35aaqx5ub95lt.cloudfront.net/.../fr.svg" language="French" />
<LanguagePill flag="https://d35aaqx5ub95lt.cloudfront.net/.../de.svg" language="German" />
<LanguagePill flag="https://d35aaqx5ub95lt.cloudfront.net/.../jp.svg" language="Japanese" />
```

The Language Pills component (Panel 8) loads **actual country flag SVGs from Duolingo's vendor CDN** — `d35aaqx5ub95lt.cloudfront.net` (the same CDN as the Duolingo logo). The 24×18 flag dimensions are **the broadcast-standard flag aspect ratio (4:3)**, sized small enough to fit inline beside the language label.

The flag-from-vendor-CDN choice is **the design's second brand-replica audacity** — beyond loading the brand font and logo, it loads **brand-curated flag assets**. Duolingo's flag SVGs are presumably **stylized for the brand** (simplified geometric versions vs strict national-flag specifications), giving the language pills a **consistent Duolingo-house visual treatment**.

The **active vs inactive state** uses `bg-white/10 border-white` (active: 10% white bg, full white border) vs `bg-transparent border-white/20` (inactive: transparent bg, 20% white border). The pattern is **opacity-as-active-state** on the dark theme — perfectly mirroring how light-theme components would use *color-density-as-active*.

### Avatar group with overlap

```jsx
<div className="flex items-center -space-x-2">
  {avatars.map(src => (
    <img src={src} className="w-9 h-9 rounded-full border-2 border-[#100F3E]" />
  ))}
  <span className="ml-3 px-2 py-1 rounded-full bg-white/10 text-white text-[11px] font-bold">
    +5
  </span>
</div>
```

The avatar group uses **`-space-x-2` (negative 8px horizontal margin)** to create the **overlapping avatars** pattern. Each avatar has a **2px border in the dark-blue bg color**, which creates the *cookie-cutter* effect — the borders match the background, so the avatars appear to *cut out* of one another rather than *stack* with visible boundaries.

The `+5` count badge at the end is **the canonical "more than visible" overflow indicator** — used in Slack channel members, Discord voice channels, Notion sharing dialogs. The 11px bold treatment matches the badge typography throughout the design.

The "8 learners active" caption below uses the muted gray text — *contextual metadata about the avatar group*, formatted as **supporting microcopy**.

---

## Information architecture

The IA is **reference-document-vertical-with-anchor-nav**:

1. **Navbar** (fixed) — *navigation to specific panel sections via uppercase link list*
2. **Hero** — *page-title announcement with brand demonstration via CTA buttons*
3. **Panel 1: Color Palette (light)** — *all 12 color tokens with names + hex values*
4. **Panel 2: Typography (light)** — *6-row type ladder with size/weight metadata*
5. **Panel 3: Buttons (light)** — *4 button variants (primary/secondary/danger/ghost) × small variants*
6. **Panel 4: Buttons (dark)** — *button variants in dark-theme context*
7. **Panel 5: Cards (light)** — *2 example cards with images and tags*
8. **Panel 6: Cards (dark)** — *2 example dark cards with premium badges*
9. **Panel 7: Components (light)** — *badges, input+button, toggles, progress, tooltips, streak*
10. **Panel 8: Components (dark)** — *language pills, avatar group, progress (dark), badges (dark)*

The IA mirrors **the canonical design-system documentation organization** — Foundations (colors + type) first, Atomic (buttons) second, Components (cards + UI components) third, all paired light/dark for theme demonstration. This is the **structure of Material Design's documentation, Atlassian Design System, IBM Carbon Design, Salesforce Lightning** — all use approximately this order.

The **anchor-link navbar** (Colors → Type → Buttons → Cards → Components) maps directly to **the panel categories**, enabling jump-to-section navigation. The visitor uses the nav as a **table of contents** — clicks "Buttons", the page scrolls to the Buttons panel.

The **light/dark alternation** creates an **implicit theme-comparison IA** — the visitor sees every component twice (in both themes) without needing to toggle. This is **more efficient than a single-theme display with a toggle** for the documentation use case, because:
- No JS state management for the toggle
- No "did I remember to check the other theme?" cognitive load
- The visitor can see *both themes simultaneously* and compare directly

The trade-off: the page is **roughly twice as long** as a single-theme display would be. For a reference document, the length is acceptable; for a marketing page, it would be excessive.

---

## Copy & voice

- **Hero headline: "duolingo design"** — two words, lowercase, friendly. The lowercase treatment **immediately signals the Duolingo voice** — approachable, encouraging, child-safe. "Duolingo Design" (title case) would feel *institutional, formal, corporate*; "duolingo design" (lowercase) feels *the way the brand actually speaks*.
- **Hero subhead**: "A comprehensive system for crafting playful, accessible language learning experiences." — fourteen words, one sentence. The vocabulary mix is **brand-aware**: *comprehensive* (signals completeness), *crafting* (signals care), *playful* (signals brand character), *accessible* (signals inclusion), *language learning experiences* (signals product domain). This is **the canonical design-system page subhead** — describing what the system enables, who it's for, what its character is.
- **Primary CTA: "GET STARTED"** — two words, uppercase. The uppercase is **CTA-formal** despite the lowercase headline above — buttons traditionally use uppercase in Duolingo's design language for *emphasis-of-action*. The CTA copy is **canonical onboarding** — used by virtually every SaaS product.
- **Secondary CTA: "I ALREADY HAVE AN ACCOUNT"** — five words, uppercase. The phrasing is **first-person from the visitor's perspective** — *the user is telling the system what they are*, not *the system telling the user what to do*. This is more **conversational/personal** than the standard "Sign In" or "Log In" alternative. Duolingo uses this exact phrasing in their actual app's onboarding.
- **Section labels: "COLOR PALETTE", "TYPOGRAPHY", "BUTTONS", "CARDS", "COMPONENTS", "DARK THEME BUTTONS", "DARK THEME CARDS", "DARK THEME COMPONENTS"** — uppercase, structured. The pattern is **clinical reference labeling** — no decorative flourishes, no marketing-creative subheads. The labels do **one job**: identify the section unambiguously.
- **Badge copy: "COMPLETED", "IN PROGRESS", "FAILED", "STREAK", "PREMIUM", "MASTERED", "REVIEW", "CROWN", "NEW", "POPULAR", "SUPER", "PRO"** — all uppercase, all single-word or two-word labels. The vocabulary is **gamification-canonical** — every word maps to a recognizable status state in educational/gaming apps.
- **Card titles: "Spanish for Beginners", "French Conversations", "Unlimited Hearts", "Mastery Quizzes"** — title-case, product-specific. These read as **actual Duolingo course/feature names**.
- **Component labels: "Sound effects", "Animations", "Hover me", "8 learners active"** — sentence-case, descriptive. The voice is **conversational and concrete**.

The overall voice is **friendly-educational with gamification-vocabulary**. The voice **never apologizes**, **never hedges**, **never uses corporate jargon** (no "leverage," no "synergy," no "ecosystem"). The voice **always speaks at the visitor**, **uses simple words**, **assumes the visitor wants to learn**.

---

## Tech signals

- **React + TypeScript + Vite + Tailwind CSS** — standard batch stack. No SSR framework specified.
- **No icon library** — the design uses inline SVG flags (from Duolingo's CDN) and emoji (🔥 for the streak). No `lucide-react`, `heroicons`, or other icon library import. This is **unusual for the batch** — most designs import lucide-react for at least the CTA arrows.
- **Google Fonts: Nunito (weights 400-900)** — preconnect + link tags in `index.html`. Standard loading strategy.
- **Third-party font CDN: Feather Bold from `db.onlinewebfonts.com`** — loaded via `@font-face` in CSS. The CDN is a **commercial-font redistribution service** that often hosts fonts without proper licensing. Production use of Feather Bold via this CDN would be **legally risky** — the font is Duolingo's proprietary asset, and the CDN's redistribution may not be authorized. For a portfolio piece / style guide demonstration, the legal risk is low; for a published commercial site, the design would need to either (1) obtain proper Feather Bold license, or (2) replace with a similar Google Fonts alternative (Lilita One, Concert One, Fredoka One — all rounded display sans-serifs).
- **Duolingo CDN assets**: Logo SVG from `d35aaqx5ub95lt.cloudfront.net/images/splash/...`, flag SVGs from same CDN. These assets are **copyrighted by Duolingo** — using them in a public-facing site without permission would be **trademark/copyright infringement**. The design is **likely intended as a private portfolio piece** or **educational/learning exercise**, not a commercial deployment.
- **Pexels image CDN**: Card images and avatar images load from Pexels (free stock photo service). The Pexels license (CC0-like) permits commercial use without attribution. This is the **safe fallback for placeholder content**.
- **No Framer Motion / Motion library** — pure CSS for all hover/active states. Smaller bundle, faster page load, simpler maintenance.
- **No video assets** — unlike most batch designs (Halo #44, Stellar #46, Convix #48, Behind the Lens #50, Design Rocket #52, AI Website Builder #51), this design has **zero video content**. The style guide doesn't need video — it's a static reference document.
- **No analytics / conversion tracking** — appropriate for a style guide; would be needed for a marketing page.
- **No accessibility specifications** — no `aria-label` on the navbar logo, no focus-visible styles specified, no `prefers-reduced-motion` guard on the button transitions. Production should add ARIA labels for icon-only navigation, focus rings on all interactive elements, and reduced-motion fallbacks.
- **Responsive breakpoints**: 900px and below — grid becomes single column, hero h1 shrinks to 36px, nav links hidden, cards stack, hero buttons stack. 600px and below — hero h1 shrinks further to 28px, panel padding reduces to 28px/20px, color grid drops to 3 columns, type meta column hidden, display sample shrinks to 32px. The two-breakpoint system is **conservative but functional** — production might benefit from a third breakpoint at ~480px for very small phones.

---

## What's reusable

### 1. The 3D button physics (Duolingo signature pattern)

```css
.dp-button {
  background: var(--brand-color);
  color: white;
  border-radius: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  box-shadow: 0 4px 0 var(--brand-shadow);
  transition: all 0.1s;
}
.dp-button:hover {
  background: var(--brand-hover);
}
.dp-button:active {
  box-shadow: none;
  transform: translateY(4px);
}
```

Use when interactive elements need to feel **mechanically tactile** rather than digitally flat. The 0-blur `box-shadow` as a colored "lip" + `translateY(4px)` on `:active` produces the perception of *a real physical key being depressed*. Works for any kid-friendly, gamification-focused, or playful brand context. The pattern requires **three coordinated colors per button**: face color, hover color (5-10% darker), shadow color (8-12% darker, same hue). For non-brand contexts, the shadow color can be derived programmatically from the face color via OKLCH lightness reduction.

Use for: educational apps, gaming UIs, kid-focused products, mobile-game-inspired web interfaces, any brand context that wants buttons to feel *toy-like*.

### 2. The 8-panel 2×4 light/dark alternating grid (style-guide structure)

```jsx
<main className="grid grid-cols-1 md:grid-cols-2 max-w-[1440px] mx-auto">
  {panels.map((panel, i) => (
    <Panel key={panel.label}
           theme={i % 2 === 0 || Math.floor(i / 2) % 2 === 0 ? 'light' : 'dark'}
           hasRightBorder={i % 2 === 0}
           label={panel.label}>
      {panel.content}
    </Panel>
  ))}
</main>
```

Use when a design-system documentation page needs to **display every component in both light and dark themes simultaneously** without requiring a theme toggle. The light/dark alternation is **read as theme comparison** by the visitor, eliminating the need for JS theme state. The 2-column grid with `gap-0` and panel border-rights creates **a periodic-table-like reference document feel** — dense, scannable, catalog-canonical.

Variations:
- **4×2** (4 columns, 2 rows) for wider documentation pages
- **3×3** for nine-panel layouts with central feature
- **1×N** (single column) for mobile or narrow-window contexts

Use for: design system documentation, brand guideline portals, component library showcases, design token references.

### 3. The section-label-with-extending-rule (printed-style-guide convention)

```jsx
<div className="relative mb-6">
  <span className="text-[11px] font-extrabold uppercase tracking-[2px] text-[#AFAFAF]
                   bg-[panel-bg] pr-3 relative z-10">
    {label}
  </span>
  <div className="absolute top-1/2 left-0 right-0 h-px bg-[border-color]" />
</div>
```

Use when a content section needs **a labeled visual divider** that signals *structured reference document* rather than *marketing presentation*. The label's `bg-[panel-bg]` "interrupts" the hairline rule that runs across the full panel width, producing the **canonical print-typography section-label pattern** seen in design system PDFs, brand books, and reference documents from agencies like Pentagram, Wolff Olins, IDEO.

Use for: design system documentation, technical specifications, reference manuals, brand guideline pages.

### 4. The brand-replica audacity (loading actual brand assets from production CDNs)

```jsx
{/* Brand logo from production CDN */}
<img src="https://[brand-cdn].com/.../[hash].svg" alt="Brand" />

{/* Brand font from third-party CDN */}
@font-face {
  font-family: 'Brand Font';
  src: url('https://db.onlinewebfonts.com/.../[hash]?family=Brand+Font') format('woff2');
}

{/* Brand asset (e.g., flag) from CDN */}
<img src="https://[brand-cdn].com/.../flag.svg" />
```

Use when a project requires **maximum brand fidelity** to an existing company (style guides for educational purposes, design tributes/homages, portfolio pieces demonstrating capability). The pattern is **legally risky for commercial deployment** — using a company's logos, fonts, and proprietary assets without license may constitute trademark/copyright infringement. Appropriate uses:
- **Educational style guides** (showing how a real brand's system works)
- **Personal portfolio pieces** (demonstrating brand-replication skill)
- **Internal team training materials**
- **Pitch decks** (showing competitor analysis or inspiration)

Not appropriate for commercial deployment without explicit license from the brand.

### 5. The four-color semantic system (red/orange/golden/green)

```css
:root {
  --semantic-danger: #FF4B4B;    /* errors, deletion, failure */
  --semantic-warn:   #FF9600;    /* warnings, energy, streaks */
  --semantic-premium:#FFC800;    /* premium, mastery, achievement */
  --semantic-success:#58CC02;    /* correct, complete, on-track */
}
```

Use when a product requires **chromatic state communication** — typically educational apps, gamified products, productivity tools with multiple status types. The four-color system maps to **the four canonical state archetypes**: danger (red), warn (orange), achievement (gold), success (green). Use **strictly semantically** — never reuse a color for unrelated purposes (gold for promotional CTA, red for brand color, etc.).

Use for: educational apps, gamification systems, status dashboards, project management tools, any UI that displays state across many concurrent items.

### 6. The Nunito + display-font pair (rounded humanist sans + character display)

```css
--font-body:    'Nunito', 'DIN Round Pro', -apple-system, sans-serif;
--font-display: 'Feather Bold', 'Lilita One', 'Fredoka One', sans-serif;
```

Use when a brand needs **friendly-approachable body type + character-driven display type**. Nunito (or alternatives: Quicksand, Comfortaa, Mulish) provides the **rounded humanist body** that reads as *warm, child-safe, encouraging*. The display font (Feather Bold for Duolingo; alternatives Lilita One, Fredoka One, Concert One, Bowlby One SC) provides the **chunky character moment** that signals *brand identity*.

Use for: educational products, family-oriented brands, gaming UIs, food/drink consumer products, lifestyle brands, kid-focused apps.

### 7. The hue-coded progress bar trio (green/blue/orange)

```jsx
<ProgressBar value={85} color="#58CC02" /> {/* green = good */}
<ProgressBar value={60} color="#1CB0F6" /> {/* blue = informational */}
<ProgressBar value={35} color="#FF9600" /> {/* orange = warning */}
```

Use when progress bars need to communicate **status as well as completion percentage**. The hue mapping (green/blue/orange) is **traffic-light-canonical** — universally recognized state communication. Combine with text labels for accessibility (color alone is insufficient per WCAG).

Use for: fitness apps, learning platforms, task management, fundraising progress, capacity indicators, KPI dashboards.

### 8. The opacity-as-state pattern on dark themes

```jsx
{/* Active state */}
<button className="bg-white/10 border-white text-white">Active</button>

{/* Inactive state */}
<button className="bg-transparent border-white/20 text-white/60">Inactive</button>

{/* Hover state */}
<button className="hover:bg-white/5 hover:border-white/40 hover:text-white/80">Hover</button>
```

Use when a dark-theme interface needs **state communication through opacity rather than color**. The pattern uses **white-with-varying-alpha** instead of multiple hue tokens, simplifying the color system. The visual hierarchy is **alpha 100 = full presence**, **alpha 60-80 = secondary**, **alpha 20-40 = inactive border**, **alpha 5-10 = hover background**.

Use for: dark-mode dashboards, app sidebars, navigation systems, dark-context filter/category selectors.

---

## Takeaway

Duolingo Style Guide is **the batch's most committed brand-replica design** and **the first design-system-as-deliverable**. Where prior designs render *a product story* (marketing pages, app UIs, course landings), this design renders **the design tokens themselves** — colors, type, buttons, cards, components — as a comprehensive cataloged reference. The 8-panel 2×4 alternating-theme grid is **the structural innovation**; the 3D button physics (`box-shadow 0 4px 0 + translateY(4px) on active`) is **the brand-physics signature**; the actual Duolingo logo, Feather Bold font, and country flag SVGs loaded from production CDNs are **the brand-replica audacity**.

The saturated multi-color palette (6 hues simultaneously) **violates the foundations' restraint principle** but **justifies the violation through brand context** — Duolingo's educational/gamification psychology *requires* multi-color semantic state communication. The Nunito + Feather Bold typography pair establishes **friendly-approachable body + character-driven display**, the canonical pattern for kid-focused brands.

For reusability, the design contributes **three highly reusable patterns**: (1) the 3D button physics for any gamification context, (2) the 8-panel theme-alternating grid for any design-system documentation page, (3) the section-label-with-extending-rule for any structured reference document. The pattern of **loading brand assets from production CDNs** is reusable but **legally constrained** to educational/portfolio contexts.

The design is **the most catalog-like artifact in the batch** — closer to Material Design's documentation site, Atlassian Design System's component pages, or IBM Carbon's reference portal than to any marketing or product page. It's the design pattern that exists to *document other design patterns* — the reference for the reference.
