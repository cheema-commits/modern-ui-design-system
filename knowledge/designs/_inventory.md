# Design Inventory — Batch 1

**Captured:** 2026-05-28
**Source:** User-typed paste in chat
**Items as pasted:** 57 numbered chunks
**Unique designs after cleanup:** 56
**Status:** Awaiting user confirmation before dispatching analyzer agents

---

## Issues found and resolved

### Duplicates (deduped — kept once)
- Original items **#21 and #22** were identical (very short, just a Cloudinary video URL + one sentence). Kept as new **#21**.
- Original items **#31 and #32** were identical (modern logo-marquee landing page). Kept as new **#30**.
- Original item **#55** contained the Duolingo style guide content twice. Kept once as new **#54**.

### Mashed entries (one chunk contained two designs — split into two)
- Original **#48** ends with "System Prompt: High-Fidelity 'Liquid Glass' Hero Section" — that's a separate Taskly hero design bolted to the end of the Halo stablecoin design. Split into new **#45 (Halo)** and **#46 (Taskly)**.
- Original **#49** contains Stellar.ai then a separate hotel booking site brief mid-content. Split into new **#47 (Stellar.ai)** and **#48 (Booking site)**.
- Original **#56** contains a project estimation calculator section followed by a 404 page brief. Split into new **#55 (Estimation Calculator)** and **#56 (Nexto 404)**.

### Missing
- Original item **#43** has no content (user skipped this number).

### Very short / incomplete content
- New **#21** — just a video URL plus one line of description. Not enough for max-depth analysis.
- New **#35** (originally #37) — only one sentence describing the design. Same problem.

These two will get a "thin extraction" with limitations noted, instead of full max-depth.

---

## Clean inventory (56 designs)

Each row's `New #` is the filename prefix the analyzer will use (`01-<slug>.md` etc.).

| New # | Original # | Brand / Name | Type | Signature feature |
|-------|------------|--------------|------|-------------------|
| 01 | unnumbered | Cinematic Space-Travel (Mars voyage) | Landing, 2 sections | Custom JS crossfade videos, BlurText word-by-word reveal, liquid glass system |
| 02 | unnumbered | TOONHUB | Hero / 3D figurine carousel | Role-based positioning (center/left/right/back), giant ghost "3D SHAPE" text, Anton + Inter |
| 03 | unnumbered | Prisma | Landing, 3 sections | Almarai + Instrument Serif italic, AnimatedLetter scroll opacity per-character |
| 04 | unnumbered | Aethera | Hero | White bg, fade-rise CSS animations, "Beyond silence" |
| 05 | unnumbered | Velorah | Hero | Dark navy, liquid-glass, "Where dreams rise through the silence" |
| 06 | unnumbered | Asme (v1) | Hero | HLS Mux stream, email capture with typewriter placeholder |
| 07 | unnumbered | Jack — 3D Creator | Portfolio, 5 sections | Kanit font, Magnet mouse-follow portrait, sticky-stacking project cards |
| 08 | unnumbered | Vex Ventures | Hero | Char-by-char heading entrance, glass tag bottom-right, bottom-aligned hero |
| 09 | unnumbered | Asme (v2 — Built for the curious) | Hero | Translate-Y[20%] hero, email pill + social icons row |
| 10 | unnumbered | SkyElite | Private jet hero | Light theme, "Premium." / "Accessible." overlap heading |
| 11 | unnumbered | VaultShield | Hero | Helvetica Now Display, inline lucide icons within heading, purple #7342E2 CTA |
| 12 | unnumbered | LinkFlow | Hero | Boomerang canvas-captured video, green palette, off-white bg |
| 13 | #13 | NHM Natural History Museum | Landing, 3 sections | Cloudinary videos, custom NHM SVG logo, SandTransitionImage SVG filter, sticky chapter list |
| 14 | #14 | MicroVisuals | Hero | Boomerang video + gsap parallax mouse track, Instrument Serif italic display |
| 15 | #15 | Axion Studio | Landing, 3 sections | `shaders/react` (Swirl + ChromaFlow + FlutedGlass + FilmGrain), orange #F26522 |
| 16 | #16 | Asme (v3 — Know it then all) | Landing, 5 sections | Black bg, big italic accents, video sections, ServicesSection bento |
| 17 | #17 | Orbis.Nft | Landing, 4 sections | Anton + Condiment cursive, NFT card grid, /texture.png lighten overlay |
| 18 | #18 | (Stats hero — Fearless Vision Delivered) | Hero | +300/+200/+100 stats row, three-word stacked heading with clip reveal |
| 19 | #19 | (Cinematic streaming) | Hero | Bottom blur via mask-image, IMDB metadata row, Watch Now CTA |
| 20 | #20 | Max Reed Portfolio | Features section | Multi-card dark grid, marquee software icons, noise overlay, video tiles |
| 21 | #21+#22 | (Generic dark hero — `dds3_1_rqhg7x.mp4`) | Hero (THIN) | **Only a video URL and 1 sentence — limited extraction** |
| 22 | #23 | Aura | Email client landing | macOS menu bar, full inbox mockup, shiny gradient + noise SVG headline, c3-pricing watermark |
| 23 | #24 | (Animated gradient CTA + FAQ + Footer) | Section | CSS @property gradient blobs (5 + 5 size animations), accordion, Inter |
| 24 | #25 | RIVR | DeFi hero | Off-white #f0f0f0, rounded faux-cutout corners, glass badges |
| 25 | #26 | Core Features (3 cards) | Section, static | Pure CSS, no JS, three radial-gradient cards (smart prompt / API / library) |
| 26 | #27 | Mindloop | Landing, multi-section | Pure black, HLS Mux on CTA, scroll-driven word reveal mission |
| 27 | #28 | Viktor Oddy | Single-page studio | PP Neue Montreal + PP Mondwest serif, infinite marquee, parallax IO image, GIF hover trail |
| 28 | #29 | Aurora Sign Up | Two-column auth | Hero video left + step indicator, form right with social buttons |
| 29 | #30 | CodeNest | Hero | HLS bg, liquid glass tip card, vivid green #5ed29c, "LAUNCH YOUR CODING CAREER" |
| 30 | #31+#32 | (Foundation of new digital epoch) | Hero + marquee | Floating bottom navbar, gradient-hover logo cards, CSS-only marquee |
| 31 | #33 | SENTINEL AI (HLS version) | Hero | HLS stream, dark + vivid green #5ed29c, fade-up stagger |
| 32 | #34 | Kresna | Footer (single-file HTML) | Video left card, "Feeling lucky?" cube badge, Caveat handwriting, watermark SVG `getBBox` fit |
| 33 | #35 | Bloom | Hero (split-panel) | Two-panel liquid-glass-strong, "Innovating the spirit of bloom AI" |
| 34 | #36 | (3 Glowing Feature Cards) | Section | Hardware/Studio/Motion, big gradient glow + gradient border with `background-clip` trick |
| 35 | #37 | (Generic HLS hero — bottom-left content) | Hero (THIN) | **Only one sentence — limited extraction** |
| 36 | #38 | Vize | Footer | Inter, glass-card layout, giant "vize" SVG with handcrafted `feMerge` glass filter |
| 37 | #39 | SENTINEL AI (Spline 3D version) | Hero | Spline 3D scene `Slk6b8kz3LRlKiyk`, Sora font, dark + vivid green |
| 38 | #40 | HAUL! | Parallax landing | Truck PNG scroll parallax via useScroll/useTransform, top-aligned footer card with hover icons |
| 39 | #41 | DesignPro | Hero | ShinyText component (Framer Motion sweep, #64CEFB shine), "Become Product Leader" |
| 40 | #42 | Xero | Hero w/ animated icon pipeline | 3-node beam state machine via rAF + SVG gradient sweep, pink-magenta arc gradient, brands row |
| 41 | #44 | Nexora | SaaS hero + coded dashboard | Custom React dashboard (not an image), SVG cubic Bézier area chart, transactions table |
| 42 | #45 | LUMINA | Footer over video | Cloudfront full-page video, liquid-glass footer, hand-drawn SVG logo |
| 43 | #46 | (Logoipsum — Transform Data Quickly) | Hero | Custom JS fade video (250ms), AI search box with credits + voice + attach buttons |
| 44 | #47 | dot. | Hero with Nokia phone messages | TypingMessages component types into a phone in the video, Nokia Cellphone FC Small font |
| 45 | #48 (a) | Halo / USD Halo | Landing, 4 sections | TT Norms Pro, brand marquee × 2 (hero + backers), Use Cases video card |
| 46 | #48 (b) | Taskly | Hero with glassy orb | future.co orb video with hue-rotate(-55deg) filter, "Work smarter, achieve faster" |
| 47 | #49 (a) | Stellar.ai | Hero w/ conditional overlays | ShinyText, 4-tab auto-cycle (Analyse/Train/Testing/Deploy), per-tab UI overlays on video |
| 48 | #49 (b) | (Hotel booking site) | Hero | Manrope + Cabin + Inter + Instrument Serif, purple #7b39fc, "Book your perfect stay" |
| 49 | #50 | Convix Software | Hero | PR-agency SaaS, dashboard preview with custom Gauge SVG, orange #ef4d23 |
| 50 | #51 | Neuralyn | Landing, 2 sections | Dark, parallax dashboard with mixBlendMode luminosity, scroll-driven word reveal testimonial |
| 51 | #52 | Behind the Lens | Photography blog grid | White bg, corner-bracket video cards, + icon hover, Supabase-backed |
| 52 | #53 | (Dark AI website builder) | Hero | HLS Mux, "Build Faster" gradient text, motion staggered, Instrument Sans + Instrument Serif |
| 53 | #54 | Design Rocket Certificates | Email-style landing | 640px column "email" layout, looping videos in card frames, lime #DCFF00 CTA |
| 54 | #55 | Duolingo Style Guide | Style guide page | Nunito + Feather Bold, 8 panels (colors / type / buttons / cards / components), dark blue + green |
| 55 | #56 (a) | (Project Estimation Calculator) | Section | Dark calc form left, 3 cost cards right (agency / freelancer / yours with gradient) |
| 56 | #56 (b) | Nexto 404 | 404 page | Spaceship bg image, "Whoops! Nothing here yet" + floating cloud/heart icons, mobile hamburger |

---

## Brand-name patterns to flag for synthesizer

- **"Asme"** appears as the brand name across 3 different page designs (#06, #09, #16) — same product, different pages
- **"SENTINEL AI"** has 2 different implementations (#31 HLS video, #37 Spline 3D scene)
- **liquid-glass CSS class** appears in ~20 designs — clearly part of an emerging shared vocabulary in this batch
- **Cloudfront videos** appear in ~30 designs — there's a clear pattern of motion-heavy hero design
- **Instrument Serif italic** as accent appears in ~15 designs — major typographic signature of this batch
- **Inter + Instrument Serif** is the single most common font pair

These will all be picked up by the synthesizer once analyses run.

---

## Dispatch plan (recommended)

Given **maximum depth × 56 designs** is heavy:

1. **Skip the 2 thin entries (#21 and #35)** OR give them "thin extraction" (your call below)
2. **Dispatch in waves of 4** at max depth — each wave takes ~3–5 minutes
3. Total: **~14 waves**, run sequentially to stay under session limits
4. Mid-checkpoint after wave 7 (28 designs) — verify quality, course-correct
5. **One synthesis pass at the end** across all completed designs

---

*Last updated: 2026-05-28*
