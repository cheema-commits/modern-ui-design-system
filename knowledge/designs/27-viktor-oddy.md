# Viktor Oddy — Design Extraction
**Source:** User paste, batch 1, item 27 of 56
**Captured:** 2026-05-29
**Category:** Studio portfolio (single-page, 10 sections including bottom nav)
**One-line essence:** Founder-voice studio with PP Mondwest serif accents punctuating Apple-pedigree narrative.

---

## First impression

This is a single-person studio's portfolio doing the rare thing of *both* feeling premium and feeling personal. The first read is "ex-Apple guy, low surface area, real prices, real craft" — which is a brave positioning statement for a studio in 2026. The visual signature lands on first scroll: a tight 440px centered hero column, two fonts having a quiet conversation (PP Neue Montreal sans + PP Mondwest serif), and a heading that uses italicized serif inside an otherwise sans-serif sentence. The pull is editorial-magazine, not agency-loud. By the time you reach the auto-scrolling GIF marquee, the question shifts from "is this designer good" to "how do I get on the schedule." The page does almost no shouting — its loudest move is the multi-layered button shadow, which is a moment of pure showing-off restraint.

The other unmistakable read: this page is **deeply within the motionsites.ai design family**. The marquee uses GIFs literally named after sibling designs in the batch (`hero-velorah-preview`, `hero-asme-preview`, `hero-aethera-preview`, `hero-evr-ventures-preview`). This is unusual — most studio sites use anonymized case studies. Here, the entire marquee is an *in-group flex*: the designer is signaling lineage to other viewers in the know. The Partner section's mouse-trail GIF spawn doubles down on the same flex.

The composition decision that anchors everything: **a 440px max-width hero in an era of 1200px hero containers**. Restraint compounds. The page never widens beyond `max-w-[1200px]` and the hero stays narrower than the projects section below it. That width inversion is intentional editorial rhythm — narrow→wide→narrow makes the reader breathe before exhaling into projects.

## Layout & composition

The page runs on **four width tiers**, each doing different work:
- **440px** — hero column (narrow, intimate, "I'm reading a letter")
- **2xl (672px)** — testimonial quote section (slightly wider, but still column-feel)
- **4xl (896px)** — pricing cards, anchored right (md:ml-auto) — *off-center on purpose*
- **7xl (1280px) → 1200px** — partner section, projects, footer (full editorial spread)

This is rare. Most studio portfolios pick one container width and stay. Viktor Oddy uses width like a film director uses lens length: close-up, medium, wide. The pricing cards being anchored right (`md:justify-end`, `md:ml-auto`) is the most editorial move — it implies the rest of the spread "belongs" to the brand, and the pricing is offered modestly into one corner of it.

**Vertical rhythm** is governed by `mt-16 md:mt-20` between major sections and `py-12`/`py-20` within. The marquee's `mt-16 md:mt-20, mb-16` creates a deliberate breath after the hero before the visual flood. The partner section's `py-48` is the loudest spacing move on the page — almost half a screen of pure white container before the heading appears. This is editorial luxury: the willingness to give a section that much air.

The **projects section uses left-offset text blocks** (`ml-20 md:ml-28`). Project name + description sit indented from the left edge while the image below is full-width. This is a magazine-spread move — captions hugging the inside margin, art running edge-to-edge. It signals "these are case studies, not feature cards."

**Section rhythm follows density alternation** (per the foundations):
1. Hero (sparse, narrow)
2. Marquee (dense, edge-to-edge visual flood)
3. Testimonial quote (sparse, narrow)
4. Pricing (medium, right-anchored)
5. Testimonial carousel (dense, full-width auto-scroll)
6. Projects (medium, magazine-spread)
7. Partner (sparse, huge type, tons of air)
8. Footer (dense, comprehensive)

Each section earns the next one's breath. There's no "feature/feature/feature box" stretch anywhere.

## Typography

The headline typographic move is **PP Neue Montreal + PP Mondwest** (both from Pangram Pangram, premium-accessible foundry). This is a high-craft pairing decision worth dissecting in detail.

**PP Neue Montreal** is the body workhorse: humanist-grotesque sans, geometrically clean, similar to ABC Diatype but warmer. It carries the body copy at `text-sm md:text-base` and headlines at `text-[32px] md:text-[40px] lg:text-[44px]`. It's the rational voice of the page.

**PP Mondwest** is the fairy-tale moment: a transitional-feel serif with slightly ornate strokes (think Goudy Old Style crossed with a contemporary cut). It appears in **exactly four places** as accent on key brand-defining terms:
1. **"next wave"** in the hero headline
2. **"bold way"** in the hero headline
3. **"Apple"** in the testimonial quote ("I left Apple to build the studio...")
4. **"builders"** in the testimonial carousel header ("What builders say")

This is the highest-craft typography pattern in the batch so far. The rule: **Mondwest is reserved for the page's mythology** — the brand's origin story (Apple), the studio's positioning (next wave, bold way), and the audience (builders). The serif italicizes the noun the page wants you to remember. This is the *Reckless display + Inter body* pattern from the typography foundations, applied with surgical restraint — only on the words that matter.

The **tagline uses monospace** ("The creative studio of Viktor Oddy", `font-mono, text-xs md:text-sm`). This is the third typeface — a system mono accent below the wordmark. The pattern is borrowed from the typography foundations: *mono as accent for terminal motifs, numbers, or nav*. Here it functions as an editorial subhead — almost like a credit line at the bottom of a film poster.

Type sizes are restrained. The hero headline is **44px max at lg breakpoint** — small for a hero in 2026, where 80–200px headlines dominate. The Partner section's "Partner with us" finally hits `text-[80px]` at lg — and even that is restrained vs the batch peers running 200px+. The page's biggest type is reserved for its CTA section, not its hero. This is a clear opinion: don't waste the visitor's first second on a brand statement.

**Tracking** stays `tracking-tight` on all display sizes, per foundations recommendation (-0.02em-ish on 44px, more aggressive on 80px). Body uses leading-relaxed (1.625-ish) for the three-paragraph hero block — appropriate for editorial body density.

## Color

Palette is essentially monochrome with two near-blacks doing dual duty:
- **#051A24** — primary dark (logo, primary buttons, body text, copyright bar)
- **#0D212C** — secondary dark (heading text, borders)
- **#273C46** — muted text (testimonial author italic)
- **#F6FCFF** — primary light (text on dark surfaces)
- **#E0EBF0** — secondary light (subtitle text on dark)
- **#FFFFFF** — background throughout

The two near-blacks are only 8 hex digits apart — a 0.02-ish lightness difference in OKLCH. This is the *dark mode tint* trick from the color systems foundations: when you want surfaces and text to feel related but distinct, use very small lightness deltas of a tinted near-black. The fact that the bg is white and there's no dark mode makes this even more interesting — it's *dark-on-light tinting*, which most sites don't bother with.

The palette has **no accent color**. No purple, no blue, no green. The page operates on near-mono with the only "color" being the cool-tinted near-blacks. This is the *mono-plus-no-accent* discipline that the foundations praise — Vercel mono without the blue.

The chromatic restraint forces every visual choice to earn its presence through **type, layout, or motion**. There's no color rescuing a weak hierarchy anywhere. This is the hardest mode to design in well, and the page pulls it off because the type pairing carries the load.

The Pexels avatars in the testimonial carousel introduce skin-tone color, but those are content, not chrome. The GIFs in the marquee bring in heavily saturated motion graphics, but they're framed in white containers that act as palette quarantine.

## Motion

Motion is **abundant but disciplined**. Six distinct motion behaviors, each with a specific purpose:

**1. Section fade-in-up (custom hook)**
- IntersectionObserver with threshold 0.1, triggers once
- `@keyframes fadeInUp { 0% { opacity: 0; transform: translateY(30px); } 100% { opacity: 1; transform: translateY(0); } }`
- 0.8s ease-out forwards
- Each element within a section gets staggered `animationDelay`: 0.1s, 0.2s, 0.3s, 0.4s, 0.5s
- This is the *workhorse motion* — every section uses it, every section feels alive on entry

**2. Infinite marquee**
- `translateX(0) to translateX(-50%)` 30s linear infinite on desktop, 10s on mobile
- 8 GIFs duplicated to 16 for seamless loop
- `mx-3 rounded-2xl shadow-lg` framing on each image
- The 10s mobile speed is more aggressive than the desktop 30s — implicit assumption that mobile viewers scrub faster

**3. Auto-scrolling testimonial carousel**
- 3s interval, tripled-stack for infinite illusion
- Hover pauses (standard pattern)
- Exit animation: opacity fade + scale-down
- Transform: `cubic-bezier(0.4, 0, 0.2, 1)` with 0.8s transition — the Material standard ease-in-out
- Cards are 427.5px wide on desktop (the .5px is suspicious — likely a calc result)
- Prev/next chevron buttons in `w-12 h-12 rounded-full, border border-[#0D212C]/20`

**4. Parallax testimonial image (IntersectionObserver + scroll + rAF)**
- IntersectionObserver triggers tracking, scroll listener computes offset, requestAnimationFrame schedules the transform write
- Max offset 200px
- Scroll-linked, not scroll-driven — slight difference: this is JS-driven, more precise than CSS scroll-driven animations
- The right pattern when you need exact offset bounds and don't want to depend on `animation-timeline` browser support

**5. Mouse-trail GIF spawn (Partner section)**
- On mousemove inside the white container, spawn a GIF thumbnail at cursor position
- Random rotation between -10 and +10 degrees per spawn
- 80ms minimum throttle between spawns
- Fade-out 1000ms with scale-down
- Uses requestAnimationFrame-style cleanup
- This is the **playful interactive flex** — a moment of "look what we can do" inside an otherwise restrained page. The kind of detail that lives on Awwwards.

**6. Project items independently triggered**
- Each of the 3 project blocks has its own IntersectionObserver
- Fade-in-up happens when *that block* enters view, not when the section parent does
- Creates a cascade as you scroll through the projects

**Easing vocabulary** is mostly two curves: `ease-out` for entries (the fadeInUp) and `cubic-bezier(0.4, 0, 0.2, 1)` for the carousel transitions. This is restrained — most sites use 4–6 different curves. Two means there's an opinion.

The single missing motion: **no hover state shown on buttons or links**. The brief doesn't describe what happens on button hover. The implication from the shadow complexity is that hover is *subtle* — maybe a slight scale or shadow shift. This is consistent with the "let the type do the work" ethos but is a notable gap to interrogate.

## Interaction patterns

**Primary CTA shadow** is the design's most sophisticated single detail. Six layers:
1. `0_1px_2px_0_rgba(5,26,36,0.1)` — sharp contact shadow
2. `0_4px_4px_0_rgba(5,26,36,0.09)` — short ambient
3. `0_9px_6px_0_rgba(5,26,36,0.05)` — medium ambient
4. `0_17px_7px_0_rgba(5,26,36,0.01)` — long ambient (very faint)
5. `0_26px_7px_0_rgba(5,26,36,0)` — zero opacity hint layer (likely for hover lerp)
6. `inset_0_2px_8px_0_rgba(255,255,255,0.5)` — inner top highlight

This stacks **physical photo-realism**: a real object near a light source casts a tight contact shadow + several diffused ambient shadows + has a top highlight from above. Most buttons use 1–2 layer shadows. Six is unusual and lifts the button into "object" territory — it stops being a rectangle and becomes a *thing*.

The fifth layer being opacity 0 is the giveaway: this is probably a **hover transition target**. On hover, that layer animates to a visible opacity, lifting the shadow further — the classic "button rises off the page" microinteraction without changing the button's transform.

**Secondary button shadow** is the inverse logic: `0_0_0_0.5px_rgba(0,0,0,0.05), 0_4px_30px_rgba(0,0,0,0.08)`. A 0.5px hairline (faux-border via spread shadow) + one very diffuse 30px-radius ambient. This is the *floating glass card* effect on a button. Brilliantly economical.

**The pricing cards** repeat the same shadow philosophy: dark card uses `inset shadow` (subtle inset highlight to feel like a recessed dark surface), light card uses `0_4px_16px_rgba(0,0,0,0.08)` (the floating glass approach). The shadow language is the page's most internally consistent design system.

**Fixed bottom-nav pill** is a persistent conversion anchor. White bg, rounded-full, `px-8 py-2`, the same primary button shadow stack. Contains "V" wordmark in Mondwest + "Start a chat" button. This is a 2025/2026 pattern (seen on Linear, Cron, some indie portfolios) — the persistent CTA is a floating element rather than a sticky top nav. It signals: "you can hire me from any scroll position."

**Carousel controls** are circular borders (`border border-[#0D212C]/20`) with chevron icons. The 20% opacity border keeps them quiet — they're functional, not decorative. This is the right call for an auto-scrolling carousel: the user only reaches for the buttons if they want to override the auto-behavior, so the buttons should not compete with the content.

## Information architecture

The page is a **linear narrative**, not a feature comparison or product tour. Section sequence:

1. **Hero** — Identity (who) + value (what) + price ($5,000/mo) + actions
2. **Marquee** — Visual flex (this is the work)
3. **Quote** — Origin story (why this studio exists) + Apple/IDEO/Polygon credibility logos + parallax image as portrait of the founder
4. **Pricing** — Two service tiers (monthly partnership vs custom project)
5. **Testimonial carousel** — Social proof (what builders say) + Clutch 5/5 rating
6. **Projects** — Three case studies
7. **Partner** — CTA section (the conversion ask)
8. **Footer** — Comprehensive nav
9. **Copyright bar** — Legal + location
10. **Fixed bottom nav** — Persistent conversion

This is **the founder-portfolio canonical sequence**: identity → proof → pricing → testimonials → cases → ask. The unusual choice is **pricing before testimonials before cases**. Most sites lead with cases, then testimonials, then pricing as the bottom-of-funnel decision aid. Viktor Oddy puts pricing third — "here's the price, then here's why it's worth it." That's a confidence move: it qualifies the visitor before showing them the work. If $5,000/month is out of range, the visitor self-disqualifies before scrolling the carousel.

The **founder-voice "I" copy** ("I spent seven years at Apple...", "I founded Vortex Studio...", "I guide the creative vision on every project") is also AI hierarchy: this is a *person*, not a team page. The "I" makes the studio feel small and accessible. The phrase "deliberately small" is the studio's positioning statement — they're not trying to scale, they're trying to be the right size.

**The page has no navigation at the top.** The footer is the nav. The fixed bottom pill is the persistent CTA. This is a portfolio convention — the visitor is meant to scroll, not jump to sections. The nav lives at the bottom because the page assumes one-shot consumption.

## Copy & voice

The copy is **confident, direct, and unembellished**. No marketing-speak. Examples:
- "I spent seven years at Apple crafting products used by over a billion people." (Specific. Credentialed. No "premier" or "leading.")
- "The studio is deliberately small." (Owns the constraint as a feature.)
- "A veteran design crew that moves fast without cutting corners." (Workman-like. No "world-class.")
- "Projects start at $5,000 per month." (Numeric transparency. Brave.)
- "I left Apple to build the studio I always wanted to work with." (Personal narrative as positioning.)
- "What builders say" (heading) — uses "builders" instead of "clients" or "customers." Signals: I work with people who make things.

The **tagline "The creative studio of Viktor Oddy"** in mono is editorial — like a film credit. It positions the page as authored, not corporate.

**Button labels are direct**: "Start a chat" (not "Get in touch" or "Contact us"). "View projects" (not "See our work"). "How it works" (not "Learn more"). Verbs over nouns. Conversational over formal.

The **pricing card copy** is particularly disciplined:
- "A dedicated creative design team. / You work directly with Viktor." (Two short sentences, line break preserved.)
- "Fixed scope, fixed timeline. / Same team, same standards." (Parallel structure, repetition for clarity.)

This is **founder-copy without ego** — confident specifics, no superlatives.

## Tech signals

Stack: **React + TypeScript + Vite + Tailwind CSS** with **lucide-react** for icons. This is the current default for indie portfolio sites in 2026 — Vite over Next.js because there's no SSR need, Tailwind for fast iteration, TypeScript for the IDE experience.

**Font loading strategy** is hybrid:
- PP Neue Montreal: loaded from Webflow CDN (`assets.website-files.com`). Unusual — most sites self-host. Possibly licensed via Webflow's font library, which restricts external use.
- PP Mondwest: self-hosted as `/PPMondwest-Regular.woff2` local file. The proper move per typography foundations.

**The Webflow CDN load is a minor smell** — Webflow's CDN adds a third-party DNS lookup + connection. For a portfolio site optimizing for performance, self-hosting would be cleaner. The choice here suggests the designer values setup simplicity over absolute LCP.

**Animation library: none mentioned.** The motion is all custom CSS keyframes + JS hooks (IntersectionObserver, scroll listeners, rAF). No Motion/framer-motion, no GSAP. This is the *vanilla approach* the motion foundations recommend for marketing sites — small payload, no dependency.

**Tailwind arbitrary values are everywhere**: `text-[32px]`, `rounded-[40px]`, `pl-10`, `pr-24`, `text-[#051A24]`. The page uses Tailwind as a CSS shorthand, not as a design system. This is fine for a one-off portfolio; would be problematic at team scale.

**Performance considerations**:
- 16 GIF marquee images is heavy (GIFs are larger than WebP/AVIF for the same quality). At 280–500px height and motionsites.ai hosting, total page weight is probably 8–20MB. Acceptable for a portfolio, painful on mobile data.
- The parallax + carousel + GIF marquee + mouse-trail GIF spawn together could thrash a low-end device. No mention of `prefers-reduced-motion` fallback in the brief — this should be a follow-up.
- The fixed bottom nav with shadow is composited on top of everything — fine if the shadow doesn't trigger paints, which it won't because it's a pre-rendered box-shadow.

## What's reusable

**The PP Neue Montreal + PP Mondwest pairing pattern.** Sans body + serif accent applied only to brand-mythology nouns. This is portable to any portfolio, agency, studio, or premium SaaS that wants editorial sophistication. The rule: pick 3–5 "mythology nouns" on the page and italicize them with the serif. Don't use the serif for headlines, body, or random emphasis.

**The 6-layer button shadow.** This is a copy-paste-able primitive. The pattern: short tight contact + 2–3 diffuse ambient + 1 zero-opacity hover-target + inset top highlight. Works on any flat color, any size button. Cost: ~140 bytes of CSS for a noticeably more physical button.

**Width-tier rhythm.** Hero narrow (440px), middle medium (672–896px), spread wide (1200–1280px) is a rare and effective composition strategy. Better than one-width-for-all. Tells the visitor where to slow down.

**Founder-voice "I" copy with specifics.** "Seven years at Apple," "over a billion people," "$5,000 per month," "deliberately small." Numbers + nouns over adjectives. The structure is reusable for any solo founder or small studio.

**Auto-scrolling testimonial carousel with tripled stack.** The hover-pause + exit fade+scale + cubic-bezier(0.4, 0, 0.2, 1) at 0.8s is a complete recipe. The tripled-stack trick (render 3 copies of the array for seamless loop) is the canonical infinite-carousel technique.

**Parallax via IntersectionObserver + scroll + rAF.** The pattern is: observer triggers tracking on enter/exit, scroll listener computes offset bounded by max, rAF schedules the transform write. Performant, scoped, no library needed.

**The fixed bottom-nav floating pill.** Persistent CTA in a non-blocking location, with a small brand mark + action button. Works for any portfolio or single-product page.

**Mouse-trail GIF spawn.** Niche but memorable. Use case: a Partner/Contact section that needs a "moment" without committing to a page-wide animation library. The 80ms throttle + random rotation + 1000ms fade is the right recipe.

## What's NOT working

**No prefers-reduced-motion fallback mentioned.** The page has six concurrent animation systems (marquee, carousel, parallax, mouse-trail, fade-in-up, project cascade). Together they could trigger motion sickness or violate accessibility expectations. A user with `prefers-reduced-motion: reduce` should see static GIFs (or first-frame stills), no parallax, no mouse-trail spawn, no auto-carousel. The brief doesn't account for this.

**No hover states on buttons.** The shadow stack hints at one but isn't specified. A page this polished should have a deliberate hover — subtle scale, shadow lift, or color shift.

**GIF format for marquee.** GIFs are 5–10× larger than WebP or AVIF for equivalent quality. The marquee alone could weigh 3–10MB. Modern approach: convert to WebP or `<video autoplay muted loop playsinline>`. Performance gain is significant.

**Webflow CDN font load** adds third-party DNS overhead. Self-hosting PP Neue Montreal would be one step better.

**Pricing card text repeats "$5,000"** for both monthly partnership and custom project minimum. The "Monthly" vs "Minimum" subtitle does the disambiguation, but visually the two cards look priced identically at first glance. A different price tier (e.g., $5k/mo vs $25k minimum project) would clarify the offer faster.

**"Clutch 5/5" plus 5 black-filled stars is overkill.** Either the stars OR the text — both is redundant. The black-fill star choice is also unusual (most sites use gold/yellow). Solid black stars on white is graphically strong but loses the "rating" signal — they read as iconography rather than as five-of-five.

**No skip-to-content link visible.** With multiple auto-scrolling sections + fixed bottom nav, keyboard users need explicit jump-to-main affordance.

**The 427.5px card width** is suspicious. Half-pixel values come from calc() that wasn't rounded. Either the math is wrong or it's a leftover from a 855px container / 2 calculation. Should be 427px or 428px.

**The marquee referencing other motionsites designs** is a double-edged sword. It's a great in-group flex for designers who know the lineage, but a general visitor sees random GIFs and may not understand they're case studies. Adding hover labels (project name on hover) would solve this without breaking the visual rhythm.

## Steal-list

1. **PP Neue Montreal + PP Mondwest pairing with serif reserved for 4–6 "mythology nouns"** — copy this exactly for any portfolio that wants editorial premium feel
2. **6-layer button shadow** with contact + diffuse ambient + zero-opacity hover-target + inset highlight — physical-realism CTA button
3. **Width-tier composition rhythm** (440 → 672/896 → 1200) — narrow hero, medium middle, wide bottom
4. **Founder-voice copy pattern** — "I + specific number + specific company + specific price" — credentials without adjectives
5. **Auto-carousel with tripled stack + hover pause + exit fade-scale + cubic-bezier(0.4, 0, 0.2, 1) at 0.8s** — drop-in pattern
6. **Mouse-trail GIF spawn** — 80ms throttle + random ±10° rotation + 1000ms fade — for one playful section
7. **Fixed bottom-nav pill** with brand mark + primary CTA — persistent conversion without top-nav clutter
8. **Pricing-before-cases sequence** — qualifies the visitor early; works for premium/non-volume services
9. **Mono tagline beneath wordmark** — editorial credit-line feel
10. **Two near-blacks (#051A24 + #0D212C) with tiny lightness delta** — adds depth on light bg without using shadow
11. **Magazine-spread project layout** — left-offset captions + full-width images
12. **Parallax via IntersectionObserver + scroll + rAF** — performant, library-free pattern
13. **No accent color at all** — forces all hierarchy through type, weight, and spacing

## Open questions

1. **What's the hover state on the primary button?** The 6-layer shadow has a zero-opacity layer that implies a hover transition target — what does it actually animate to?
2. **What's the prefers-reduced-motion fallback?** Specifically for the marquee, carousel, parallax, and mouse-trail spawn.
3. **Is PP Neue Montreal licensed via Webflow's font library, or self-host pending?** If the latter, that's an easy perf win.
4. **Does the parallax respect viewport orientation?** On portrait mobile, 200px offset is a much larger relative scroll distance than on landscape desktop.
5. **What happens on the marquee at very wide viewports (>1600px)?** Does it scale, or does the image height stay fixed at 500px?
6. **Are the marquee GIFs lazy-loaded or eager?** 16 GIFs at GIF compression is meaningful initial-payload weight.
7. **How does the mouse-trail GIF spawn behave on touch devices?** The brief implies it's mousemove-driven; touch should have a different behavior or be disabled.
8. **Is there a "Services" page or is the link an anchor scroll?** The footer Services/Work/About links are anchors per the brief — but a portfolio with $5k/mo pricing usually expects detailed service descriptions.
9. **What is "V" in the bottom nav — just the letter, or does it link home?** Functionally it should be the homepage link, but it's described as just typography.
10. **Why does the Clutch 5/5 appear only on the testimonial section header but not in the footer trust strip?** It's the strongest piece of third-party social proof on the page — could be repeated near the pricing or final CTA.
11. **What's the actual file size of PP Mondwest woff2?** Mondwest is a distinctive serif — subset to the 4 words it's actually used for ("next wave bold way Apple builders" — ~20 unique glyphs) for a tiny payload.
12. **Does scroll position trigger any state in the fixed bottom nav?** E.g., does the nav change color when over a dark section, or does it always render the same?

---
*Analyzer: design-analyzer (max-depth)*
