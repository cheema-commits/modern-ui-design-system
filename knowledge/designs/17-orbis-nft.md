# Design #17 — Orbis.Nft (NFT collection landing, 4 sections, neon + cursive over space video)

**Source brief:** `knowledge/designs/_staging/17-orbis-nft.md`
**Captured:** 2026-05-29
**Batch position:** 17 of 56
**Category:** NFT / collectible drop landing, dark-space themed, video-heavy editorial
**Related siblings:** No direct sibling in this batch. Lineage signal — CloudFront host `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/` matches Aethera #04, Velorah #05, Asme v2 #09, Asme v3 #16, Vex Ventures #08, NHM #13, MicroVisuals #14. **Same generation pipeline, radically different aesthetic.**
**One-line essence:** An NFT drop page that ignores every other 2026 NFT cliché (no glitch, no chromatic-aberration logo, no Discord-purple) and instead pairs Anton-uppercase brutalism with a *Condiment cursive script* riding mix-blend-exclusion over four CloudFront space-videos, with one neon green and one purple-gradient color story laid across a 1831px-wide stage.

---

## First impression

The page opens on a deep-navy `#010828` viewport, fills it with a looping CloudFront space-video, and then commits the most surprising typographic choice in the entire batch: **Anton geometric uppercase headlines overlaid by Condiment cursive script in `#6FFF00` neon, blended into the video through `mix-blend-exclusion`**. Condiment is a Google Fonts handwriting-category face that almost never shows up on premium sites — it reads as a hand-painted sign or vintage soda label. Pairing it with Anton's industrial-poster confidence creates the kind of friction that batch-1 has been carefully avoiding everywhere else. This page leans into the friction.

Three signals tell you within five seconds that this isn't another Asme/Velorah/Aethera variant despite the shared CloudFront infrastructure:

1. **Color story.** Where the rest of the batch is monochrome-plus-zero-accent or monochrome-plus-one-accent, Orbis runs **three saturated color families**: deep navy ground, neon green accent (`#6FFF00`), and *purple gradient* buttons (`#b724ff → #7c3aed`) with colored drop shadow. Three families is the playbook anti-pattern — except here it's load-bearing identity.
2. **Mix-blend-exclusion on the Condiment overlays.** The cursive accent text doesn't sit *on* the video; it interacts with it. Per-frame color inversion against the underlying video frame means the cursive shifts hue continuously — sometimes neon green, sometimes magenta, sometimes nearly invisible. It's the most kinetic typographic moment in the batch without using any JS or scroll-driven animation.
3. **A global `/texture.png` overlay at `z-50, mix-blend-mode: lighten, opacity: 0.6, pointer-events-none`.** This is foundations' "grain overlay" turned up loud — not 1-3% noise but a full-strength texture image lightening the entire page. The page feels printed, not rendered.

The page's commitment is total. Four sections, no footer, no internal anchors — Hero → About → Grid → CTA. Each section is essentially a video card with editorial type laid over it. The NFT-category page conventions (rarity scores, buy buttons, social proof) are present but executed in this brutalist-editorial register rather than the typical Web3-shiny chrome-and-purple-gradient template.

---

## Layout & composition

**The 1831px max-width.** Every section is capped at `max-w-[1831px]` centered with responsive horizontal padding. **This is the unusual move:** the rest of the batch sits at 1280-1440px, and the foundations doc explicitly recommends 1280-1440 ("wider feels editorial; tighter feels SaaS"). 1831 is past editorial — it's *cinematic*. Likely chosen to let the full-bleed videos breathe wider on 4K and ultra-wide monitors without forcing horizontal scroll on standard laptops. Side-effect: on 1440px screens the content uses essentially the full viewport width with only horizontal padding gutters, which makes the page feel "bigger" than its sibling designs.

**Section rhythm:**

| Section | Background | Container | Vertical breath |
|---|---|---|---|
| 1 — Hero | Full-bleed video, `object-cover` | `max-w-[1831px]` | Full viewport, `rounded-b-[32px]` clip |
| 2 — About / Intro | Full-bleed video, `object-cover` | `max-w-[1831px]` | Full viewport, `py-16/24` |
| 3 — Collection Grid | Solid `#010828` | `max-w-[1831px]` | Section breaks the video pattern |
| 4 — CTA / Final | Native-aspect video, `w-full h-auto block` | (full bleed) | Video defines section height |

**Section 1's bottom-clipped video — `rounded-b-[32px]`.** The hero video has rounded bottom corners but the *page* doesn't — the corner radius lives on the video container, clipping the otherwise full-bleed media. This is the only structural rounded-corner moment in the page shell. Visually it gives the hero the feel of a *card laid against the page*, not a section bleeding into the next. Tells the reader "this is a contained moment, not a continuous environment."

**Section 4's native-aspect video — the page's most unusual layout choice.** Every other section uses `object-cover` to force the video to fill its container. Section 4 instead sets the video to `w-full h-auto block`, which means the section height is *whatever the video's native aspect ratio gives at full width*. If the video is 16:9 and the viewport is 1920px wide, the section is 1080px tall. **This is different from every other section in the batch.** Practical effect: the CTA section frames its content inside the video's actual frame rather than cropping it. The text overlays then sit precisely where they were composed against the video.

**Hero composition layers (Section 1, z-order top-down):**
- Texture overlay (`z-50, fixed inset-0, pointer-events-none`) — sits above everything
- Social icons cluster (top-right desktop, below-heading mobile)
- Header bar with nav pill (centered, liquid-glass)
- Hero text content (offset `lg:ml-32`, max-w-780px, slightly left-of-center)
- Hero video background (`absolute inset-0, object-cover`)

The hero text **offsets to the right of center** via `lg:ml-32`, leaving the left third of the section empty. This is deliberate asymmetry — the video has its visual interest concentrated in different regions, and the text positioning works around the underlying composition rather than fighting it.

**Section 2's dual-row layout:**
- Top row: heading (Anton + Condiment overlay) on left, monospace paragraph (266px max-width) on right
- Bottom row: two columns of `opacity-10` decorative paragraphs as visual texture

This is the page's most unconventional layout move. The bottom row has paragraphs at 10% opacity — semantically present, visually almost-absent. Right column is hidden below `lg`. On mobile the text color flips to `#010828` (the background color), making it *completely invisible against the video*. The effect: **invisible body copy as background texture**. Foundations would call this anti-pattern (text smaller than 14px on marketing, contrast failure) — but here it isn't body copy *to be read*, it's body copy *as visual rhythm*. Same intent as a torn-newspaper collage moment in editorial design.

**Section 3's grid (Collection):**
- Header row with editorial heading on left, "SEE ALL CREATORS" button on right
- 3-column responsive grid (1/2/3 at sm/md/lg), gap 24px
- Each card is a liquid-glass container with a square video inside (`pb-[100%]` aspect ratio padding trick) and a glass-bar overlay at the bottom showing rarity score + a purple-gradient circular CTA button

The grid uses the same `liquid-glass` recipe as the rest of the batch but at a heavier `rounded-[32px]` on the outer card and `rounded-[24px]` on the inner video container — two nested rounded corners that create a visible padding bezel between the card edge and the video. **18px of padding inside the card** (more generous than typical grid cards which use 12-16px), giving each video room to feel like a framed artifact rather than a tile.

**Section 4's anchored social column.** Bottom-left absolute positioning at `left-[8%], bottom-[12%]` (mobile) to `bottom-[20%]` (desktop) holds a vertical stack of three liquid-glass social icons (Mail, Twitter, Github). This **breaks the convention from every other section** — Section 1 has social icons in the top-right, Section 4 puts them in the bottom-left. The asymmetry is deliberate: the hero is "incoming," the CTA is "outgoing" (here are our channels, follow us).

**Layout grade:** Confident but visually loud. The 1831px max-width gives every section more horizontal breath than typical, and the video-per-section pattern (3 of 4 sections use background video) makes the page feel saturated with motion. The break in Section 3 to a solid `#010828` background is essential rest — without it the page would never let the eye settle on still type. Single biggest layout risk: the texture overlay sitting above the type means *all* type is being filtered through a lighten-blended texture, which can reduce legibility on lower-contrast displays.

---

## Typography

| Role | Face | Size | Weight | Notes |
|---|---|---|---|---|
| Logo wordmark | Anton | 16px | regular | Uppercase, top-left of nav |
| Nav links | Anton | 13px | regular | Uppercase, `hover:text-neon` |
| Hero headline | Anton | 40/60/75/90px responsive | regular | Uppercase, `leading-[1.05]/[1]`, max-w-780px |
| Hero cursive accent | Condiment | 24-48px responsive | regular | "Nft collection", neon, `mix-blend-exclusion`, `-rotate-1`, opacity-90 |
| Section 2 heading | Anton | 32-60px responsive | regular | Uppercase, "Hello! I'm orbis" two-line |
| Section 2 cursive accent | Condiment | 36-68px responsive | regular | "Orbis" overlay, neon, mix-blend-exclusion |
| Section 2 body paragraph | system mono | 14-16px responsive | regular | Uppercase, cream, max-w-266px |
| Section 2 decorative copy | system mono | 14-16px | regular | `opacity-10`, mobile `text-[#010828]` (invisible) |
| Section 3 heading | Anton + Condiment mixed | 32-60px responsive | regular | "Collection of [Space] objects" — "Space" in Condiment cursive neon |
| Section 3 button "SEE" | Anton | 32-60px responsive | regular | Large primary word |
| Section 3 button "ALL"/"CREATORS" | Anton | 20-36px responsive | regular | Stacked secondary words |
| Section 3 card "RARITY SCORE:" label | (likely system sans) | 11px | regular | cream/70% opacity |
| Section 3 card score value | (likely system sans) | 16px | regular | cream |
| Section 4 cursive intro | Condiment | 17-68px responsive | regular | "Go beyond", neon, mix-blend-exclusion |
| Section 4 main heading | Anton | 16-60px responsive | regular | Uppercase, 4-line CTA |

**Anton — the geometric uppercase commitment.**

Anton (by Vernon Adams, Google Fonts) is a *single-weight*, condensed-grotesque display face explicitly designed for poster work. It has no italic axis, no weight axis, no width axis — one cut, one purpose. Using it for *all* headings, nav, and logo means the page commits to a single typographic register: bold poster type, no nuance. This is **first Anton appearance since TOONHUB #02** and the only repeat of Anton in the batch so far.

Pairing Anton with system mono for body copy keeps the contrast axis clean: condensed display vs. fixed-width body, both reading as "industrial" but in different registers. No third sans (no Inter, no Geist, no Söhne) — the page's body voice is monospace.

**Condiment — the rarest pick.**

Condiment is the *load-bearing* typographic choice. Listed in Google Fonts under "Handwriting," it's a brush-script with thick downstrokes and thin upstrokes, designed to look hand-painted. It appears almost nowhere on premium sites because it reads as folksy and casual — the inverse of premium-tech-SaaS register.

**Why it works here:**
1. It's the *only* place soft form lives on the page. Anton is rigid, mono is fixed, the liquid-glass surfaces are sharp-cornered (32px radius is corner-curvature, not soft); the page's only "drawn" element is the cursive.
2. The `mix-blend-exclusion` means the cursive is never one color — it dances against the video. The hand-painted quality is reinforced by the painted quality of the blend.
3. The `-rotate-1` slight rotation in Section 1 emphasizes the "thrown on" quality — the cursive feels like graffiti, not typography.
4. Setting it in neon `#6FFF00` would normally be aggressive. But because the blend mode color-inverts against the video, the actual rendered hue varies frame-to-frame and the underlying brand neon shows through only at certain video moments.

**This is the batch's most distinctive typographic moment.** Every other design uses Instrument Serif or Editorial New (premium serif display) as the protagonist. Orbis uses *Anton + Condiment* — a font pair that 99% of premium sites would reject as "off-brand for tech." The pair works because the page commits totally; if either face were softened or replaced, the system would collapse.

**The "mixed Anton + Condiment within a single line" trick (Section 3 heading).** *"Collection of / [indented] Space objects"* — where "Space" alone is in Condiment cursive neon and the surrounding "Collection of" and "objects" are in Anton uppercase. This is exactly the **Velorah/Asme gray-italic-emphasis pattern translated to a louder vocabulary**: instead of italic-muted-spans signaling soft emphasis, Orbis uses cursive-neon-spans signaling *loud* emphasis. Same structural idea (one word in a contrasting style highlights it as the thematic noun), opposite execution (whisper vs. shout).

**Tracking/leading discipline.** Anton at 90px wants tight leading (`leading-[1]` desktop) and probably negative tracking, though the brief doesn't specify. Anton's letterforms are condensed by design, so default tracking already reads tight; pushing further may not be needed. Mobile uses `leading-[1.05]` — a single tick looser to prevent the ascenders/descenders from crashing at smaller display sizes.

**No italic anywhere.** Anton has no italic cut, Condiment is already a "drawn" face that needs no italic, mono italic in body would clash with the editorial register. The page is 100% upright — even the cursive script reads as upright-but-painted rather than slanted.

**Voice grade for typography:** A. The Anton + Condiment pair is risky in theory and correct in execution. The system mono body is a quiet supporting choice that doesn't fight either display face. The mix-blend-exclusion on the cursive is the page's signature kinetic moment, achieved with zero JavaScript.

---

## Color

**Palette — three families instead of the batch-standard one:**

| Token | Value | Use |
|---|---|---|
| Background `bg-dark` | `#010828` | Page ground, Section 3 base, mobile invisible-text |
| Cream | `#EFF4FF` | All primary text, nav links, body copy |
| Neon | `#6FFF00` | Condiment cursive overlays, "SEE ALL CREATORS" underline bar |
| Purple gradient start | `#b724ff` | Section 3 card chevron button (`bg-gradient-to-br from-...`) |
| Purple gradient end | `#7c3aed` | Section 3 card chevron button (`...to-[#7c3aed]`) |
| Purple shadow | `rgba(168,85,247,0.5)` (`shadow-purple-500/50`) | Drop shadow under purple button |
| Glass surface | `rgba(255,255,255,0.01)` | Every `.liquid-glass` element |
| Glass hover | `rgba(255,255,255,0.10)` (`hover:bg-white/10`) | Nav links, social icons, grid cards |

**Three color families is the playbook's anti-pattern flag** ("three becomes a clown costume"). The reason it works here:
1. **Saturated dark navy** (`#010828`) is so deep it reads almost as black — at 1% lightness the hue barely registers. The navy is the *ground*, not a color.
2. **Neon green** is used *only* on the Condiment cursive overlays and one underline bar — never on plain text, never on buttons. It's a special-purpose accent reserved for the rarest typographic moments.
3. **Purple gradient** appears *only* on the Section 3 card chevron buttons (48x48px circles). Total purple surface area across the entire page: ~3% of one section. The gradient + colored drop shadow reads as "this is the buy button" without needing the word "Buy."

So the page operates on **navy ground + cream type + neon for typography + purple for one button class**. Each color has exactly one assigned role and zero overlap. This is **monochrome discipline applied to a multi-accent palette** — same restraint principle as the rest of the batch, just with three accent colors each held to one job.

**Mix-blend-exclusion as a color-generation engine.** The `mix-blend-mode: exclusion` on the Condiment overlays means the rendered color of those characters isn't the source `#6FFF00` — it's `(1 - source) XOR underlying_pixel` per channel, which inverts the underlying video frame in the regions of the cursive characters. Result: the cursive renders as some inverted color of whatever video pixel sits behind each glyph. **The actual color is determined by the underlying video frame at any given moment.** This is the page's most kinetic effect, achieved via a CSS blend mode rather than JS.

**Texture overlay color logic.** The `/texture.png` overlay at `mix-blend-mode: lighten, opacity: 0.6` works by *lifting the darkest pixels* of the page toward the texture's brighter values. Visually this means the deep `#010828` ground gets lightened wherever the texture is bright, while highlights (cream text, neon cursive) are mostly unaffected (lighten only takes the brighter of the two values per channel). Effect: the page picks up film-grain warmth without losing legibility at the text/highlight level.

**No dark-mode toggle.** This page exists only in dark — the navy ground is too saturated to invert, and the mix-blend-exclusion calculus depends on the dark base.

**Contrast notes.** Cream `#EFF4FF` on `#010828` ground is ~16:1 contrast at full opacity — well past WCAG AAA. The `opacity-10` decorative paragraphs in Section 2 are *intentionally* unreadable (decorative-not-readable counts as exempt). The `cream/70` rarity score label on Section 3 card glass surfaces needs an audit at 11px — at 70% opacity over a `rgba(255,255,255,0.01)` glass surface over a video frame, contrast depends on the video frame's brightness underneath.

---

## Motion

**The page's motion vocabulary is unusually narrow.** No scroll choreography, no entrance animations, no kinetic typography (other than mix-blend), no GSAP. The motion lives in three places:

1. **CSS hover transitions on nav, cards, and social icons.** `hover:text-neon` (color transition, ~150ms default), `hover:bg-white/10` (background transition on glass surfaces), `hover:scale-110` on the purple chevron buttons.
2. **The video loops themselves.** Each section has its own CloudFront MP4 playing at its native frame rate. Three of four sections fill the section with video; the fourth (Section 3 cards) has 3 looping videos in a grid.
3. **The mix-blend-exclusion color shift on Condiment overlays.** This is the *only* per-frame color change on the page, and it's generated by the browser's compositor against the video frame underneath — no animation declaration, no scroll trigger. Just: the cursive text picks up new colors every time the video advances a frame.

**No framer-motion. No GSAP. No useInView. No scroll-driven animation. No CSS keyframes for fade-up.**

This is different from the Asme v3, NHM, and MicroVisuals designs that use framer-motion `useInView` for section entrances. Orbis trusts the videos themselves to carry all the kinetic energy — every section already has motion *built into the background plate*, so layering JS-driven entrance animations on top would be redundant motion.

**The purple button hover-scale (`hover:scale-110`).** A 10% scale (from 1.0 to 1.1) is *aggressive* by foundations' standard (which recommends 1.02-1.05 for premium feel). 1.1 reads as "clownish hover" in most contexts — but here it's used on a tiny 48x48px circular button with a colored drop shadow, and the scale combined with the shadow makes the button feel like a *clicker pad lighting up*. The aggressiveness matches the page's loud register.

**No `prefers-reduced-motion` handling specified in the brief.** This is a gap — the autoplaying videos especially need a reduced-motion fallback (poster image, pause-by-default). The mix-blend-exclusion effect is technically "motion" in the perceptual sense (colors shift per frame), and a reduced-motion user might benefit from a static-frame poster image with the source-color cursive directly painted on top.

**Motion grade:** B. The decision to let the videos carry all motion is defensible, but the gap in reduced-motion handling is real. The hero, about, grid card videos, and CTA video all autoplay — that's 5+ simultaneous video loops on the initial page load, which has both performance and accessibility implications. A `prefers-reduced-motion: reduce` query that swaps videos for poster images would discharge most of the accessibility risk.

---

## Interaction patterns

**Liquid-glass surfaces — count across the page:**
1. Nav pill (center, Section 1) — `rounded-[28px]`, `px-[52px] py-[24px]`
2. Mail social icon (Section 1 top-right) — `rounded-[1rem]`, 56x56px
3. Twitter social icon (Section 1 top-right)
4. Github social icon (Section 1 top-right)
5. Each Section 3 card outer container (3 cards) — `rounded-[32px]`, `p-[18px]`
6. Each Section 3 card bottom-bar overlay (3 bars) — `rounded-[20px]`, `px-5 py-4`
7. Section 4 vertical social icon column (Mail/Twitter/Github stacked) — `rounded-[0.5rem] to [1.25rem]` responsive

**Total glass surfaces: 11+** (1 nav + 3 hero socials + 3 grid cards + 3 grid card overlays + 1 CTA social column with 3 nested buttons). Heavy commitment to the material, even by batch standards.

**Two button classes that signal hierarchy:**
- **Glass pill** (nav, social) — passive, "this is here"
- **Purple gradient circle** (Section 3 card chevron) — active, "click to buy"

The purple gradient buttons are visually the loudest interactive element on the page — they're the only saturated-color buttons, they have a colored shadow, they have an aggressive hover-scale. **Every other interactive element is a glass surface that hovers to slightly-more-opaque white.** This is intentional CTA hierarchy at a system level: glass = passive nav, purple = action.

**Nav link hover (Anton 13px → text-neon transition).** The nav links transition from cream to neon green on hover. The other place neon shows up on the page is the Condiment cursive accents — so the hover state makes the nav links *briefly type-match the cursive accents*, visually linking the nav state to the page's identity color.

**"SEE ALL CREATORS" button construction (Section 3).** A custom button design that breaks Anton hierarchy:
- "SEE" at 32-60px (largest)
- "ALL" and "CREATORS" stacked smaller next to it at 20-36px
- Underline bar in neon green at 6-10px height, full width below

This is the page's only ornamental CTA — a button shaped like a magazine title block rather than a pill or rectangle. It signals "explore the larger collection" through *editorial composition* rather than visual prominence.

**Mobile responsive behavior:**
- Nav is `hidden lg:block` — completely hidden below `lg`. There's no mobile hamburger mentioned in the brief, which is either a gap or a deliberate "this is a desktop-first page."
- Section 2's right-column decorative paragraphs are `hidden lg:block`, and the mobile-visible left column uses `text-[#010828]` to make those paragraphs effectively invisible against the video — preserving the same "invisible texture" effect with a different mechanism.
- Hero social icons go from "stacked vertical column in top-right" (desktop) to "horizontal row centered below the heading" (mobile).
- Section 4's anchored social column shrinks responsively via viewport units.

**No mobile nav specified.** This is a gap. Either the brief is incomplete or the page genuinely has no mobile nav, in which case all navigation lives only at the desktop breakpoint. For an NFT drop page that's an unusual choice — NFT visitors arrive disproportionately from mobile (Twitter clicks, Discord links).

---

## Information architecture

**Four sections, no footer, no in-page anchors:**

1. **Hero** — Brand, headline ("Beyond earth and (its) familiar boundaries" with "Nft collection" cursive overlay), nav, social
2. **About / Intro** — "Hello! I'm orbis" with the brand-name cursive overlay, a 266px monospace manifesto paragraph, and a field of opacity-10 decorative copy
3. **Collection Grid** — "Collection of Space objects" heading + 3 NFT cards with rarity scores + a "SEE ALL CREATORS" button
4. **CTA / Final** — "JOIN US. REVEAL WHAT'S HIDDEN. DEFINE WHAT'S NEXT. FOLLOW THE SIGNAL." with "Go beyond" cursive intro and the bottom-left social column

**Reading pattern:** Linear scroll. F-pattern at the section level, modular at the card level (Section 3).

**The nav links don't anchor.** Homepage, Gallery, Buy NFT, FAQ, Contact — five links in the nav pill — and none of them anchor to in-page sections. Section 3 *is* the gallery (the collection grid), but the nav says "Gallery" and there's no `href="#gallery"`. This is the **same gap as Asme v3** — the nav is decorative, not functional. Either the links go to other pages (Buy NFT might be a separate purchase flow) or they're placeholders. For an NFT drop page where "Buy NFT" should be the primary action, this gap is more critical than on a brand page.

**No footer.** The page ends at Section 4's CTA. No newsletter, no secondary nav, no legal links, no contract address (NFT pages typically display the contract address or marketplace links somewhere). The CTA itself is the close — "Follow the signal" + 3 social icons in the bottom-left.

**The IA is "drop-page" not "marketplace."** NFT marketplace pages (OpenSea, Magic Eden) emphasize browsing, filtering, sorting, and per-NFT detail. Orbis is shaped as a *drop announcement* — here's the brand, here's the collection, here's how to follow us. No filter UI, no per-NFT modal, no price comparison. The page assumes the visitor is here to *learn about the drop* and then *go elsewhere to buy* (via the "Buy NFT" nav link, presumably).

**The rarity score in each card (8.7/10, 9/10, 8.2/10) is the only quantitative information on the page.** This is a clever single-data-point disclosure — visitors learn the collection has a rarity-scoring system without being shown the whole scoring breakdown. The purple chevron button next to each rarity score implies "click here to see this one in detail," but that detail page isn't shown.

---

## Copy & voice

**Hero headline:** *"Beyond earth and (its) familiar boundaries"* — with "(its)" in parentheses. Reading the parens literally, it's a phrase that adds a parenthetical hedge to itself. Reading it as a designed phrase, the parens are *typographic ornament* — a visual interruption that breaks the line into syllables. The headline is unusual for an NFT page in being *poetic rather than promotional*. No "Mint Now!" or "Limited Drop!" — just an opening like a science-fiction novel's first sentence.

**Hero cursive accent:** *"Nft collection"* — the lowercase-n in "Nft" is deliberate. Treating the collection-category descriptor as a *cursive subtitle* rather than the headline frames the page as "earth-and-boundaries first, NFT-category second." Most NFT pages put the collection name as headline #1. Orbis hides the category in a cursive aside.

**Section 2 heading:** *"Hello! I'm orbis"* — with "Orbis" cursive-neon-overlayed. The greeting is *personal* (NFT pages usually skip personal voice entirely; Orbis introduces itself like an indie portfolio site). The fact that the brand name appears *only in the cursive overlay* (not in plain Anton type) means the brand name reads at two different visual registers — quiet declarative in Anton, loud signature in Condiment.

**Section 2 body:** *"A digital object fixed beyond time and place. An exploration of distance, form, and silence in space."* — restrained, science-fiction-poetic. Same register as the hero headline ("Beyond earth..."). "Silence in space" is the page's most considered phrase — it implies the collection is about absence rather than presence, contemplation rather than spectacle. **This copy could appear in an exhibition catalogue.** Voice grade for the line: A-.

**Section 3 heading:** *"Collection of Space objects"* — with "Space" in Condiment cursive neon. The phrasing is intentionally austere — not "Explore the Orbis Collection" or "Featured Drops," just "Collection of [Space] objects." Plain noun-and-modifier. The cursive on "Space" turns the bland phrase into something kinetic.

**Section 3 button:** *"SEE ALL CREATORS"* — the only functional CTA copy on the page. "Creators" plural implies the collection is multi-artist rather than solo. Not "Browse," not "Shop," not "View Collection" — just "See all creators." Centering the people behind the work rather than the work itself.

**Section 4 heading (4 lines):**
- *"JOIN US."* — direct command, large mb-12 separation below
- *"REVEAL WHAT'S HIDDEN."* — implies the collection has hidden content (likely behind purchase)
- *"DEFINE WHAT'S NEXT."* — futurism cliché but functional here as a community-invitation
- *"FOLLOW THE SIGNAL."* — the literal CTA (follow our channels, which are right below in social icons)

**Section 4 cursive intro:** *"Go beyond"* — the rallying-cry connecting the four headlines. Pairs back to the hero's "Beyond earth..." — opening and closing the page with the verb-and-object construction.

**Voice grade overall:** A-. The voice is **rare for the NFT category**: contemplative, sci-fi-poetic, austere where most NFT pages are hype-driven and exclamation-heavy. The four sections together read as a *book chapter sequence* (Opening → Author Introduction → Collection Index → Closing Invitation) rather than a marketing funnel. The weak spot is Section 4's "REVEAL WHAT'S HIDDEN / DEFINE WHAT'S NEXT" — those are the genre cliches the rest of the copy avoids. If the page is graded on whether its voice is consistent with its visual identity, the answer is yes; if graded on whether the voice avoids genre tropes throughout, Section 4's middle two lines slip.

**Three best lines verbatim:**
1. *"A digital object fixed beyond time and place. An exploration of distance, form, and silence in space."* (Section 2)
2. *"Beyond earth and (its) familiar boundaries"* (Section 1)
3. *"Follow the signal."* (Section 4)

---

## Tech signals

- **Stack:** React + TypeScript + Vite + Tailwind CSS. Same baseline as most batch designs.
- **Icons:** `lucide-react` (Mail, Twitter, Github). Three icons total — minimal vocabulary.
- **Fonts via Google Fonts CSS in `index.html`:** `https://fonts.googleapis.com/css2?family=Anton&family=Condiment&display=swap`. Single weight per face (Anton has no weights, Condiment has one). Two static font files total.
- **Tailwind config customization:** Custom font aliases `font-grotesk: Anton`, `font-condiment: Condiment`. Custom colors `cream: #EFF4FF`, `neon: #6FFF00`. Background color `#010828` is used directly via arbitrary values.
- **Video pipeline:** Pure CloudFront MP4, host `d8j0ntlcm91z4.cloudfront.net`, user folder `user_38xzZboKViGWJOttwIXH07lWA1P` — **same bucket as Aethera, Velorah, Asme variants, Vex Ventures, NHM, MicroVisuals**. No HLS, no Mux. All videos are autoplay loop muted playsInline.
- **Asset URLs (5 distinct videos):**
  - Hero (Section 1): `hf_20260331_045634_e1c98c76-1265-4f5c-882a-4276f2080894.mp4`
  - About (Section 2): `hf_20260331_151551_992053d1-3d3e-4b8c-abac-45f22158f411.mp4`
  - Grid Card 1 (Score 8.7): `hf_20260331_053923_22c0a6a5-313c-474c-85ff-3b50d25e944a.mp4`
  - Grid Card 2 (Score 9): `hf_20260331_054411_511c1b7a-fb2f-42ef-bf6c-32c0b1a06e79.mp4`
  - Grid Card 3 (Score 8.2): `hf_20260331_055427_ac7035b5-9f3b-4289-86fc-941b2432317d.mp4`
  - CTA (Section 4): `hf_20260331_055729_72d66327-b59e-4ae9-bb70-de6ccb5ecdb0.mp4`
- **Date stamps on videos** — all six videos were generated on `20260331` (March 31, 2026), six different timestamps within hours of each other. This is the **first observed case in the batch where all video assets share a single generation date and consecutive timestamps**. Strong signal that these are a coordinated batch of generations for a single design, not assets pulled from a shared library across designs.
- **Liquid-glass class:** Same standard pattern as the rest of the batch (`rgba(255,255,255,0.01)` bg, `background-blend-mode: luminosity`, `backdrop-filter: blur(4px)`, inset box-shadow, `::before` mask-composite gradient border).
- **Texture overlay:** `/texture.png` at `position: fixed, inset: 0, z-50, pointer-events-none, mix-blend-mode: lighten, opacity: 0.6, background-size: cover`. Single PNG asset, applied globally.
- **No framer-motion. No GSAP. No useInView. No custom JS fade-loop.** Motion is 100% CSS hover transitions + autoplaying videos + mix-blend-exclusion.
- **Accessibility gaps:**
  - No `prefers-reduced-motion` handling for the 5+ simultaneous autoplaying videos
  - No mobile nav specified — `hidden lg:block` on nav with no hamburger replacement
  - `opacity-10` text in Section 2 is decorative-not-readable (likely OK if marked `aria-hidden`)
  - `cream/70` rarity score labels at 11px on glass surfaces need contrast audit
  - Nav links don't anchor in-page (functional accessibility for keyboard navigation)
  - Texture overlay at `z-50` over all type may slightly reduce contrast (lighten blend mainly affects dark pixels, but worth testing on cream text)

---

## What's reusable

The reusable kernel — patterns to lift verbatim or generalize:

1. **The Anton + Condiment uppercase-cursive font pair** — geometric condensed sans uppercase for primary type + a hand-drawn cursive script as overlay accent. The pair creates loud-but-considered editorial energy that no premium-tech-SaaS design dares to attempt. Generalizes to: any page where the brand voice is contemplative-but-bold (galleries, drops, single-product launches, indie magazines).

2. **mix-blend-exclusion on overlay text over video** — `mix-blend-mode: exclusion` on display text laid over a video background means the text's color is *computed against the video frame per-pixel*, generating per-frame color variation with zero JavaScript. Best-in-class kinetic typography moment for any page with a video hero. Source color should be saturated (here `#6FFF00`) so the blended result remains vibrant.

3. **Global `/texture.png` overlay at `z-50, mix-blend-mode: lighten, opacity: 0.6`** — the loud-as-statement alternative to subtle 1-3% grain noise. Lifts the page's deep shadows toward the texture's brighter tones, gives a "printed" quality without affecting highlights. Use when the page benefits from a maximalist treatment rather than a minimalist grain.

4. **1831px max-width container** — beyond the standard 1280-1440 range, gives cinematic horizontal breath on large screens without breaking the laptop case (1440px viewports still use the full container with padding). Reserve for pages where videos are protagonists and horizontal scale carries identity.

5. **The mixed-typeface-within-a-headline pattern (cursive accent inside an Anton heading)** — *"Collection of Space objects"* with "Space" in Condiment, surrounding text in Anton. Same structural idea as the Velorah/Asme italic-gray spans for emphasis, opposite execution (loud accent vs. quiet accent). Generalizes to any single-line headline where one word should pop visually.

6. **Three color families with strict role assignment** — navy ground / cream type / neon for cursive only / purple gradient for one button class. Breaks the foundations rule against three accent colors *by giving each color exactly one job and zero overlap*. Workable pattern for brands that need more chromatic identity than monochrome-plus-one allows.

7. **Purple gradient circular buttons with colored drop shadow** — `bg-gradient-to-br from-[#b724ff] to-[#7c3aed]` + `shadow-lg shadow-purple-500/50` + `hover:scale-110`. 48x48px circle with chevron icon. Premium CTA pattern for any single primary action class (buy, save, sign up) where the button needs to feel like a clicker pad rather than a navigation pill.

8. **Anchored bottom-left vertical social column (Section 4)** — `left-[8%], bottom-[12-20%]` absolute-positioned liquid-glass vertical stack of icon buttons. Breaks the convention of "social icons in top-right or footer." Use as a closing-gesture: instead of a footer, anchor social channels in the bottom-left corner of the final section.

9. **Native-aspect video section (Section 4) — `w-full h-auto block` instead of `object-cover`** — let the video's actual aspect ratio determine the section height. Best for sections where the video was *composed* to be the canvas (text placement matches the video frame's compositional regions), not cropped from a larger original.

10. **Decorative opacity-10 paragraphs as visual texture (Section 2 bottom row)** — body copy at 10% opacity, treated as background pattern rather than readable content. Marks the column as "visual rhythm, not content." Generalizes to any editorial section that wants the layout density of text without the reader's attention going to it.

11. **The `rounded-b-[32px]` on a full-bleed hero video (Section 1)** — bottom-clipped corners on the hero only, treating the hero as a "card laid against the page" rather than a section bleeding into the next. Small but effective signal that this section is contained.

12. **Editorial CTA composition (Section 3 "SEE ALL CREATORS")** — one large primary word + two stacked smaller words + a thick accent-color underline bar. A button that *looks like a magazine title block* rather than a pill or rectangle. Reserve for ornamental secondary CTAs where the composition can do the work of visual prominence.

---

## What's NOT working

1. **Three accent colors plus saturated ground is at the edge of palette discipline.** It works because each color has exactly one job, but the system is *one slip away from collapsing*. If a designer added a fourth color (say, an "info blue" for a tooltip), the page would tip into clown-costume territory. The system is hard to extend without rebuilding the rules.

2. **The mobile nav gap.** Brief specifies `hidden lg:block` for the nav with no hamburger fallback. Below `lg` (1024px) the page has no navigation. For an NFT drop where mobile arrivals are likely majority, this is a hard accessibility failure.

3. **No reduced-motion fallback for 5+ simultaneous autoplaying videos.** Performance and accessibility issue. Even users without `prefers-reduced-motion: reduce` may experience choppy playback on lower-end devices when 5+ video elements are decoding in parallel.

4. **No `aria-hidden` mentioned on the `opacity-10` decorative paragraphs.** Screen readers will still announce them as visible content. The brief should specify these as `aria-hidden="true"`.

5. **No footer.** NFT pages especially benefit from a footer with contract addresses, marketplace links, terms of sale, and legal disclosures. Orbis ends at Section 4 with just a CTA and three social icons — the legal and crypto-context information has nowhere to live.

6. **Nav links don't anchor.** Same gap as Asme v3 — the nav is decorative until the links are wired. For an NFT page where "Buy NFT" should be the primary conversion path, this is more critical than on a brand page.

7. **The texture overlay at `z-50` sits above all type.** While `mix-blend-mode: lighten` mostly affects dark pixels (preserving cream text legibility), it does affect everything underneath. On lower-contrast displays or for users with visual impairments, the additional layer may push contrast below acceptable thresholds. Worth testing on a 60% gamut laptop screen.

8. **Section 2's "invisible text" treatment relies on visual-coincidence-with-background.** On mobile the decorative text uses `text-[#010828]` to disappear into the page background, but if the video's brightness varies behind the text, the text may flicker into visibility. The desktop treatment (`opacity-10`) is more reliable.

9. **No price information anywhere on the page.** NFT visitors usually scan for "mint price" or "floor price" within the first scroll. Orbis shows rarity scores (8.7, 9, 8.2) but no prices. Either the prices are intentionally hidden until visitors click into the marketplace (a poetic choice that may hurt conversion), or the page is positioning as gallery-not-shop (in which case the rarity scores undercut the gallery framing).

10. **No `prefers-color-scheme: light` consideration.** The page is dark-only. Visitors using forced-light-mode browser extensions or accessibility tools that invert pages would see unpredictable results from the mix-blend-exclusion calculus.

---

## Steal-list for future builds

- **Anton + Condiment font pair** — geometric uppercase + hand-drawn cursive for editorial loud-but-considered identity. Reserve for pages that can commit to the maximalist register.
- **mix-blend-exclusion on overlay text over video** — kinetic per-frame color variation with zero JS. Best motion-moment-per-line-of-code in the batch.
- **Global texture.png at `z-50, mix-blend-mode: lighten, opacity: 0.6`** — printed-quality global treatment, alternative to subtle grain.
- **1831px max-width container** — cinematic horizontal scale for video-protagonist pages.
- **Three-color palette with strict role assignment** — ground / type / accent-A (typography only) / accent-B (one button class only). Anti-pattern made workable through total role discipline.
- **Purple gradient circular button with colored drop shadow + `hover:scale-110`** — premium clicker-pad CTA for single primary action class.
- **Mixed Anton + Condiment within a single headline** — `Collection of [Space] objects` with "Space" in cursive accent. Structural inverse of Velorah's italic-gray emphasis.
- **`rounded-b-[32px]` on hero video** — hero-as-card framing.
- **Anchored bottom-left vertical social column** — closing-gesture alternative to footer social bar.
- **Native-aspect video section** — `w-full h-auto block` to let video composition determine section height.
- **Opacity-10 decorative paragraphs as background rhythm** — body copy as visual texture.
- **Editorial CTA composition** — large primary word + stacked smaller words + accent underline bar (instead of a pill).

---

## Open questions

1. **Why are all six video assets dated `20260331` with consecutive timestamps?** All other batch designs pull video files from across many dates in the CloudFront bucket. Orbis is the first observed case of *single-day batch generation*. Either this design was generated in one session (suggesting a coordinated production), or these assets were specifically created for this brief.

2. **Is the Anton + Condiment pair a one-off experiment in the batch or part of a sub-style?** Anton appeared once before (TOONHUB #02), Condiment is brand new. Are there more Anton/Condiment designs ahead in the 56-item batch, or is this the only one?

3. **What's the "Buy NFT" nav link's destination?** No purchase flow specified. Marketplace integration? Contract page? Self-hosted mint UI?

4. **Why no mobile nav?** Deliberate desktop-first commitment, or oversight?

5. **What does the texture.png file actually look like?** Brief says "`/texture.png`" without describing the texture. Film grain? Paper grain? Fabric weave? The character of the global treatment depends heavily on this single asset.

6. **Are the three Section 3 NFT cards static (always these three), or are they samples from a larger collection that rotates?** "SEE ALL CREATORS" implies more behind the curtain, but the page doesn't gesture at the size of the collection.

7. **Should the `text-[#010828]` mobile-invisible-text trick be considered a craft moment or an accessibility failure?** It works visually because the background is `#010828`. But text colored exactly to background is the textbook contrast-failure pattern.

8. **Why is the purple chevron `hover:scale-110` more aggressive than typical (1.02-1.05)?** Intentional clicker-pad feel, or default hover that wasn't tuned down?

---

## Cross-design notes

**Same CloudFront infrastructure as the rest of the batch, but radically different design language.** The shared host (`d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`) confirms Orbis is part of the same generation pipeline that produced Aethera, Velorah, Asme variants, Vex Ventures, NHM, MicroVisuals, etc. But:
- Aethera/Velorah/Asme use Instrument Serif as protagonist; Orbis uses Anton + Condiment
- Aethera/Velorah/Asme commit to monochrome + zero accent or one accent; Orbis runs three accent colors
- Aethera/Velorah/Asme use framer-motion `useInView` for section entrances; Orbis uses zero JS for motion
- Aethera/Velorah/Asme use single-section or quietly-paced editorial; Orbis is a 4-section drop page

**Hypothesis:** The motionsites.ai batch infrastructure supports multiple design *templates* (or generative prompts), and Orbis is the first encountered instance of the "loud editorial + cursive overlay + dark space theme" template. Confirmation would require finding another Anton/Condiment design later in the batch, or another `mix-blend-exclusion` overlay design.

**This is the batch's first cursive script appearance.** Across 16 prior designs, no Condiment, no Caveat, no Pacifico, no handwriting-category face. Orbis is the outlier — and the way it commits totally to the cursive (using it for the brand name's signature moments in Sections 1, 2, 3, and 4) suggests the cursive isn't an experiment but the *core identity decision* of this template.

**This is also the batch's first three-accent-color palette.** All prior designs have been monochrome + 0-1 accent. Orbis's navy + cream + neon + purple commits to three saturated families. The fact that each color is held to one role-assignment is what prevents the page from collapsing into "clown costume" — confirming the foundations principle that *restraint can be applied at the role-assignment level, not just at the color-count level*.

**The mix-blend-exclusion technique is novel for the batch.** Other dark-mode designs use opacity layering (`text-white/40`, `text-white/60`) to vary perceptual weight. Orbis uses blend modes to generate per-frame color variation against video frames. This is **a different category of "color as design moment"** — color generated by composition rather than declared.

**Likely batch-position:** This is a thematic outlier, but the CloudFront fingerprint, the liquid-glass recipe (same `rgba(255,255,255,0.01)` + `backdrop-filter blur(4px)` + inset box-shadow + `::before` mask-composite gradient border), and the React+TypeScript+Vite+Tailwind stack all match the rest of the motionsites.ai batch. **Confirmed batch member.** The design language divergence is a *template* difference, not an infrastructure difference.
