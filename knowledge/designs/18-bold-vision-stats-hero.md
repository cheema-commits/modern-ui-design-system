# Design #18 — Bold Vision (Stats Hero — Fearless Vision Delivered)

**Source:** Batch 1, item 18 of 56. Single-section hero, React 18 + Tailwind 3 + Framer Motion + lucide-react. Inter font, ambient looping CloudFront video as background (`hf_20260517_222138_3e3205be-3364-417b-a64a-bfe087acbec4.mp4`). Light-theme hero — black text on a video the brief presumes light enough to support it, with a single deep-purple accent `#5E0ED7`.

---

## First impression

A black-on-near-white agency hero that pretends to be three pages: a tiny logo + clean nav at the top, a row of three big chest-thumping stats pinned to the right midway down, and at the bottom — a small vertical tagline on the left, a text-link CTA in purple on the right, then a paragraph of UPPERCASE micro-copy on the lower left and finally a three-word stack ("FEARLESS / VISION / DELIVERED") sized like a billboard on the right. Three vertical zones, each doing one job, separated by `flex-1` not by section dividers. Below all of it, a video runs — autoplaying, muted, looping — quiet enough to read across.

That structure — **nav top / stats middle / mega-headline bottom** — is what distinguishes this hero from every centered-content sibling in the batch. Most batch heroes (#01, #02, #04, #10, #11) place type in the optical center of the viewport. Design #18 doesn't have a center. It has a top, a middle, and a bottom — and each is anchored to its own gravity. The viewer's eye reads down, not toward.

The cumulative message reads: a studio with proof (+300 brands), an offer (work with us), a positioning statement (fearless vision delivered for your tribe), and a video texture that does the mood-setting. No screenshots, no logo wall, no testimonial — only counts, copy, and craft.

## Layout

**Container.** `min-h-screen` flex column. The page is its own scaffold: no max-width on the outer container, only horizontal padding that scales `px-5 sm:px-8 md:px-12`. The hero fills the viewport edge-to-edge by design — the video below it has nothing to be inset against.

**Three vertical zones via `flex-1` middle.**

1. **Top (nav).** Fixed height. `pt-5 md:pt-6`, padding side-matched to the container. Holds logo / nav links / hamburger.
2. **Middle (stats).** `flex-1 flex items-center justify-end` — takes all leftover vertical space and centers the stats row vertically while pinning it to the right edge. `py-8 md:py-0` keeps mobile breathing room when `flex-1` collapses against small screens.
3. **Bottom (content stack).** Pinned to the bottom with `pb-8 md:pb-12`. Two rows inside: Row A (tagline + CTA, justified between) and Row B (description block + three-word heading, justified between, `items-end`).

This split is the design's first big idea. **Different from most batch heros which are centered-content.** When the viewport is tall, the stats float in the upper-middle and the bottom content sits low — the space between them becomes negative-space breathing room. When the viewport is short (laptop in landscape), the stats compress upward toward the nav and the bottom content stays anchored. The layout responds to height by adjusting the *gap*, not the *position*.

**Stats row alignment.** `justify-end` on the middle zone means the stats hug the right edge of the viewport with their right padding. Each stat is a small vertical stack — number on top, label below — with `gap-5 sm:gap-8 md:gap-10` between siblings. **Right-aligned stats rows are uncommon.** Most stats blocks center or left-align; this one borrows the right-edge for the same reason a magazine right-aligns a kicker: it implies you should read down-and-leftward into the bottom content, not up-and-leftward.

**Row B asymmetry.** The description paragraph is wrapped in a `w-[120px] sm:w-[180px] md:w-[280px] shrink-0` container — a fixed measure that gives the paragraph its shape. The three-word heading is unconstrained, free to span as much horizontal room as the clamp allows. The two share an `items-end` row so their baselines (description bottom = heading bottom) meet at the same horizontal line. Magazine pull-quote vs masthead.

**Mobile breakpoints.** Three tiers — default (mobile), `sm:` 640px, `md:` 768px. Nav links collapse to hamburger below md, font sizes step up at each tier, fixed widths grow. No `lg:` or `xl:` rules — the design is implicitly capped at the md+ layout, no wider variants. This is a hero meant to be experienced at a single density across desktop sizes, not progressively reflowed.

## Typography

**Font.** Inter, root-applied. The brief calls out `'Inter', sans-serif` on the root container — no Inter Display, no variable file noted, just the default Inter. Combined with `font-semibold` (600) used throughout, this is Inter's most confident utility weight. Single weight, single family.

**ALL UPPERCASE WITH WIDE LETTER-SPACING.** Every visible piece of text is set in caps with `tracking-widest` or `tracking-wide`. The brief is explicit: nav links, stat labels, tagline, description paragraph, the three-word heading — all uppercase, all wide-tracked.

Caps + Inter Semibold + tracking-widest produces a specific texture: typographic-mark, not typographic-voice. Words become signs. The body paragraph isn't to be *read*, it's to be *scanned* as a pattern. This is editorial-poster discipline — agency portfolios, fashion lookbooks, brutalist gallery sites all converge on this treatment.

**Sizes.**
- Hero heading words: `fontSize: clamp(2rem, 9vw, 9rem)`, `lineHeight: 0.88`, `fontWeight: 600`. `0.88` leading is tight — the stack reads as one block. 9vw is aggressive; at 1440px viewport this is ~130px, and `9rem` cap (144px) means desktop tops out near billboard size.
- Stat numbers: `clamp(1.5rem, 5vw, 3.5rem)`, weight 600. "+" rendered as a separate inline span at `0.5em` — half the parent's computed size. On a 56px number the "+" is 28px. Visual subordination via size; tonal subordination via color (purple vs black).
- Stat labels: `text-[10px] sm:text-xs md:text-sm`, semibold, tracking-widest. `whitespace-pre-line leading-tight` so the two-word label can carry a manual line break ("CRAFTED" newline "BRANDS").
- Nav links: 14px, semibold, tracking-widest.
- Tagline (Row A left): `text-[10px] sm:text-xs md:text-sm`, tracking-widest, semibold. `<br />` line breaks turn the four-word tagline into three lines ("SHAPING BOLD / VISIONS INTO POWER / FOR YOUR TRIBE"). Max-width `130px sm:160px md:max-w-xs` clamps the column.
- CTA (Row A right): `text-base sm:text-xl md:text-2xl`, weight 600, accent color, `whitespace-nowrap`. The CTA is body-sized, not button-sized — text-link discipline, not SaaS-button.
- Description (Row B left): `text-[9px] sm:text-xs md:text-sm`. Tinier on mobile than the tagline because it lives next to the giant heading and needs to disappear into the margin. `text-left md:text-right` — interesting: left-aligned on mobile (read normally) but right-aligned at md+ (paragraph hugs the heading edge).

**Tracking discipline.** Caps need spacing — Inter at 600 in all-caps without `tracking-widest` reads cramped, almost frowning. `tracking-widest` (Tailwind: `letter-spacing: 0.1em`) is the maximum default and is correct here for the small label/nav text. The hero heading words are big enough that they don't need extra tracking — the `9vw` clamp is doing all the work.

**Two-clause information hierarchy.** Every text block in the bottom zone is uppercase + tracking-widest, which means hierarchy comes from *size* alone, not face/weight/color. Tagline (10px) < description (9–14px) < CTA (16–24px) < heading (32–144px). Five sizes, one weight, one face, one color, one casing. That's the discipline.

## Color

A two-tone system plus one accent — and the brief is strict about the accent's three touchpoints.

| Token | Hex | Use |
|---|---|---|
| `bg.video` | (video URL) | Ambient hero background |
| `text.primary` | `#000000` | All body text, all type |
| `text.button` | `#FFFFFF` | Hamburger lines, X icon |
| `bg.button` | `#000000` | Hamburger button, close button (36px circles) |
| `accent` | `#5E0ED7` | Logo dot, "+" symbols, CTA link text |

**The 3-touchpoint discipline.** `#5E0ED7` appears in **exactly three places**:
1. The logo circle's inner solid dot (and its 2px border).
2. The "+" symbols in front of "300", "200", "100".
3. The "Work With Us" CTA link text (and the ArrowUpRight icon inheriting the color).

That's the entire purple budget. Three appearances, page-load total. **No purple on hover states. No purple borders. No purple drop-shadows. No purple in the mobile menu's nav links** (those are black). Only the menu's own "Work With Us" CTA repeats the purple touchpoint, which is the same CTA from the desktop hero.

This is mono-plus-accent at its strictest. The accent isn't a brand color used liberally — it's a **typographic dot** dropped exactly where the eye needs to land. The brief draws a direct line: logo (mark) → stats (proof) → CTA (action). Purple is the thread connecting "who you are" to "what you've done" to "what to do next."

**Why #5E0ED7?** Deep purple at OKLCH ≈ `oklch(36% 0.27 290)` — high chroma, low lightness. It's darker than Linear's purple, more saturated than Stripe's, and lacks the warm bluish bias of Notion's accents. On a near-white video frame the contrast against black text is sufficient — purple isn't pretending to be a second body color, it's punching specifically.

**Black on video.** The hero presumes the video frame is light enough that pure-black text reads across it. This is risky — videos with bright edges or sun moments can crush text legibility. The brief doesn't mention a backdrop tint or `mix-blend-mode` solution, so the assumption is the video's chosen frames stay calm. Compare to #11 VaultShield, #12 LinkFlow, #15 Axion — all three use static light surfaces under their type rather than relying on a video's mood holding still.

**White button accents.** The hamburger and close buttons are 36px solid black circles with white iconography — a small inversion that breaks the otherwise grayscale-with-purple palette. These are utility surfaces, not branding surfaces.

## Motion

A clean two-variant Framer Motion system, one curve, custom-prop staggering.

**Single ease: `[0.22, 1, 0.36, 1]`.** This cubic-bezier is the "out-expo-ish, decisive arrival" curve — sharp start, soft landing. Same curve used by designs #03 (Prisma), #05 (Velorah), #11 (VaultShield), #12 (LinkFlow). **The batch family signature easing.** Choosing one ease across two variants × three durations is what makes the page feel like a single character moving, not a sequence of unrelated animations.

**Variant 1 — `fadeDown` (nav stack).**
- From: `{ opacity: 0, y: -20 }`
- To: `{ opacity: 1, y: 0 }`
- Delay: `custom * 0.1s`. Duration: 0.5s.
- Applied to: logo (custom=0), nav link 1 (custom=1), …, nav link 4 (custom=4), hamburger (custom=5).
- Total nav animation runtime: 0 → 1.0s.

The nav drops in from above as a sequential zip — logo first, then each link, then hamburger last. The 0.1s stagger is small enough that they feel like one wave, not six individual entrances. -20px is a subtle Y offset; the motion is gentle.

**Variant 2 — `fadeUp` (stats + bottom content stack).**
- From: `{ opacity: 0, y: 32 }`
- To: `{ opacity: 1, y: 0 }`
- Delay: `custom * 0.12s`. Duration: 0.6s.
- Applied to: stat 1 (custom=2), stat 2 (custom=3), stat 3 (custom=4), tagline (custom=5), CTA (custom=6), description (custom=7).
- Notice `custom` indices begin at 2, not 0. This is intentional — the indices are global across the page, so stats (2–4) land after nav (0–5 finishes at 0.5s) and before bottom content (5–7). Sequential narrative, not a parallel cascade.

The 32px offset is double the nav's 20px — body content has more weight than nav, so it travels farther and slower (0.6s vs 0.5s). The aesthetic principle: things further from the viewer's expected attention need a bigger entrance.

**Variant 3 — Heading slide-up (clip-reveal stack).** The headline of the page.

Three words — "FEARLESS", "VISION", "DELIVERED" — each in its own `overflow-hidden` parent wrapper. Each word starts at `y: "110%"` (110% of its own height below the wrapper's bottom edge — fully clipped, invisible) and animates to `y: 0`. As the word moves up, the parent's overflow-hidden boundary acts as a slit — only the portion inside the wrapper is visible. The result: each word *rises into view* from below, like a printing-press impression appearing line by line.

- Word 1 "FEARLESS": delay 0.40s.
- Word 2 "VISION": delay 0.54s (0.40 + 0.14).
- Word 3 "DELIVERED": delay 0.68s.
- Duration: 0.7s each. Ease: `[0.22, 1, 0.36, 1]`.

Total heading reveal: 0.40s → 1.38s. By the time "DELIVERED" lands, the page has been on-screen ~1.5s — the perfect window for a hero to compose itself before the user's first scroll.

**The 0.14s stagger** is the key tempo. Faster (0.1s) and the three words feel simultaneous, killing the rhythm. Slower (0.2s) and they feel sluggish, like the third word is an afterthought. 0.14s is the *agency reveal* tempo — same as Pentagram-portfolio-grade page-load choreography. **This is the classic agency-reveal move** — variations in this exact pattern have been recycled across high-end portfolios since the early 2010s.

**Why clip-reveal beats fade-up for headlines.** A faded letter is visible the entire time it animates (just at lower alpha). A clip-revealed letter is *not there*, then *is there*. The clip-reveal is binary in perception, which gives the headline a deliberate, paced unveiling — it reads as performed, not animated. For a brand whose word is "FEARLESS", binary commitment is on-brand.

**No scroll-driven motion.** No parallax, no scroll-tied opacity, no sticky-pin. The hero is a one-shot performance on load. After ~1.5s everything is in place, and the only motion left is the looping background video. This is appropriate for a single-screen hero — there's nothing to scroll into.

**`prefers-reduced-motion` is not specified.** A miss. The brief should at minimum disable the 32px Y offsets and 110% clip-reveals — accessibility users should still see the page composed, just without translation. Same gap as design #15 (Axion).

## Interaction patterns

- **Hamburger → full white overlay.** Tap the 36px black circle in the top-right. A fixed, full-screen, z-50, white-background overlay paints over the hero. The mobile menu is **not a slide-in drawer** (which would push from the right edge — see design #11 VaultShield, #12 LinkFlow). It's a **full takeover**. Same logo top-left, X close button top-right, four nav links stacked vertically at `text-3xl` with `gap-8`. At the bottom of the overlay (`mt-auto`): the same "Work With Us" CTA in purple at `text-xl` with the ArrowUpRight icon — the CTA repeats so the most important action is reachable from any state.
- **Why full overlay vs drawer.** A drawer keeps the hero partially visible behind it. The full overlay erases the hero. For a design whose hero is dense (stats, tagline, heading, video), erasure is the right move — the menu becomes its own page, not a peek. Same approach as Apple's mobile menu, anti-approach of Linear/Stripe's drawer pattern.
- **No hover states documented.** The brief specifies CTAs and nav links but doesn't call out hover. By implication the static-final state and the load animation are the whole interaction. This is a one-screen marketing capture, not a multi-page nav surface — hover micro-polish is out of scope.
- **CTA gesture.** "Work With Us" is text + ArrowUpRight icon. The arrow direction (up-right diagonal) is the agency-portfolio standard for "go to project" or "next page." The icon is set at 18px on mobile, 22px on sm+, sized just under the cap height of the surrounding text so the baseline doesn't shift.
- **No autoplay-controls on the video.** Muted, loop, autoplay implied by the `<video>` attributes. No play/pause toggle, no mute toggle, no scrub bar. The video is *atmosphere*, not content. Trade-off: users on data plans get the video forced on them; accessibility users can't request a still frame.

## Information architecture

**Five content nodes, no nav-driven sub-pages from this hero alone.**

1. Identity (logo + brand mark via purple dot).
2. Proof (+300 brands / +200 products / +100 ventures).
3. Tribe positioning (tagline: "Shaping Bold Visions Into Power For Your Tribe").
4. Offer description (Row B left paragraph: "Creative Studios Built Around Elevating Your Vision Into Striking Reality").
5. Action (Work With Us CTA → ArrowUpRight target).

The nav links (Story / Expertise / Studios / Feedback) imply a four-page studio site behind the hero but the hero doesn't show them. The hero is a **billboard** — it presents the brand, the receipts, and the door. Visitors who want depth click through; visitors who don't get the gist and bounce. That's by design.

**Why three stats.** Three is the smallest set that establishes a pattern — two stats look like a comparison, three stats look like a portfolio. The three categories (brands / products / ventures) also signal a studio's range of work: branding for clients, product builds, and equity-aligned partnerships. The "+" prefix turns the numbers from precise counts ("300") into "more than 300" — implying ongoing scale without committing to an exact figure.

**Numerical claim hierarchy.** Always descending — 300, 200, 100. Three round numbers in a ratio that reads as natural decay (a third less, a third less again). The brief's choice of "+300/+200/+100" is more sophisticated than "+300/+400/+500" would be — descending tells a focused story (most brands, fewer products, fewest co-funded ventures), while ascending would imply expanding ambition.

## Copy & voice

- **Heading:** "FEARLESS / VISION / DELIVERED." Three single-word claims. Imperative noun, abstract noun, past-participle verb. The grammar dissolves — these aren't sentences, they're claims. Same posture as Nike's "Just Do It" or AKQA's "Imagine Then Act." Each word is a thesis.
- **Tagline:** "Shaping Bold / Visions Into Power / For Your Tribe." Three-line manifesto. Verb-led ("Shaping"), object that grows ("Visions Into Power"), audience claim ("Your Tribe"). "Tribe" is the contestable word — it dates the design (the term peaked ~2017–2020 in startup copy) and signals an aspirational community claim more than a literal user base.
- **CTA:** "Work With Us." Three words, declarative not interrogative. "Get In Touch" / "Contact" / "Hire Us" would all be more transactional. "Work With Us" implies an ongoing partnership, not a one-shot engagement.
- **Stat labels:** "CRAFTED BRANDS / DIGITAL PRODUCTS / VENTURES FUNDED." Past-tense verbs implicit ("crafted", "funded") — the studio has done these things, not is doing them. Receipts, not promises.
- **Description (Row B left):** "Creative Studios Built Around Elevating Your Vision Into Striking Reality." Long noun phrase, no verb in main clause. Reads as a tagline annotation rather than a sentence. "Creative Studios" (plural) implies multiple practice areas — branding, product, ventures — matching the three stats.

**Voice signature.** Caps + abstract nouns + zero qualifiers + zero hedge words + zero exclamation points. Reads like a manifesto for a studio that bills enterprise. No "We're passionate about..." energy.

## Tech signals

- **React 18 + Tailwind 3 + Framer Motion + lucide-react.** Standard batch stack.
- **Inter via root container, weight 600 only.** Single weight from the variable file (or one static cut). Loading strategy not specified — should be preloaded via `<link rel="preload" as="font">` to avoid FOUT on the hero.
- **Two Framer Motion variants reused.** `fadeDown` and `fadeUp` are declared once and consumed with a `custom` prop. The pattern:

```tsx
const fadeUp = {
  hidden: { opacity: 0, y: 32 },
  visible: (i: number) => ({
    opacity: 1, y: 0,
    transition: { delay: i * 0.12, duration: 0.6, ease: [0.22, 1, 0.36, 1] }
  })
};

<motion.div variants={fadeUp} custom={2} initial="hidden" animate="visible">…</motion.div>
```

This is a textbook Framer Motion pattern and **deserves to be lifted as a reusable utility** — `useStagger(index)` hook or `<Stagger index={n}>` component.

- **Heading clip-reveal via overflow-hidden parents.** Each word wrapped in `<span className="block overflow-hidden">` with `<motion.span>` inside, `y: "110%" → 0`. 110% (vs 100%) is a small over-correction to make absolutely sure descenders don't peek above the bottom edge before the animation begins. Pure CSS would be possible with `@keyframes` + `clip-path` but Framer Motion handles it cleanly for synchronization with the rest of the page's load choreography.
- **`whitespace-pre-line` on stat labels.** Stores the label as `"CRAFTED\nBRANDS"` in JSX (with `{'\n'}`) and lets CSS render the line break. Cleaner than a `<br />` in JSX, more semantic than two `<span>`s.
- **`clamp()` for both heading and number sizes.** No breakpoint utility classes (`text-4xl md:text-7xl lg:text-9xl`) — pure fluid type. Cleaner than Tailwind's tier system for one-screen heroes; loses precision at intermediate breakpoints.
- **CloudFront video URL.** Same `d8j0ntlcm91z4.cloudfront.net` prefix as the rest of the batch — same generation pipeline.
- **No `prefers-reduced-motion`, no `loading="lazy"` on video, no `poster` attribute.** All accessibility/performance gaps to flag.
- **`<video autoplay loop muted playsinline>` required.** `playsinline` is critical for iOS — without it, mobile Safari opens the video in fullscreen on autoplay. Brief should state this explicitly.

## What's reusable

1. **Three-zone vertical hero layout** — nav top / `flex-1` middle / pinned bottom. Breaks the centered-content default. Use when you have three independent content priorities that shouldn't compete for the optical center.
2. **Right-aligned stats row with separated "+" in accent color.** The "+" rendered at 0.5em in accent, the number at full size in primary text color. Compound-styled metric — visually announces "more than" without spelling it out. Drop-in for any social-proof block.
3. **fadeDown + fadeUp Framer Motion variant pair with custom-prop stagger.** Two variants × one ease × global indices = clean, reusable, narratively-sequenced page load. Lift as a hook.
4. **Clip-reveal word stack.** Three+ words in `overflow-hidden` parents, `y: 110% → 0` with 0.14s stagger. The classic agency reveal — works for headlines, names, manifestos, anywhere words should *arrive* rather than fade.
5. **Mono-plus-accent with strict 3-touchpoint discipline.** Define the accent's locations up-front (logo / metric / CTA) and refuse to spread. Forces every accent placement to be load-bearing.
6. **Full white overlay mobile menu** (vs slide-in drawer). Better when the hero behind it is dense and shouldn't peek through. Bottom-anchored CTA inside the overlay = action is reachable from any nav state.
7. **All-caps + tracking-widest + Inter Semibold as page-wide voice.** A single typographic register applied across every text block. Hierarchy via size only. Brutal but disciplined.
8. **Text-link CTA at body+1 size in accent color** ("Work With Us" + ArrowUpRight). Editorial alternative to the boxed SaaS button. Reads as invitation, not transaction.
9. **`clamp()` for hero type instead of Tailwind tier classes.** Fluid type without breakpoint juggling — one declaration, every size between mobile and desktop.
10. **Single cubic-bezier `[0.22, 1, 0.36, 1]` across all animations.** Page feels like one character moving rather than multiple effects firing.

## What's NOT working

- **Black text on a video assumes the video stays light.** No backdrop tint, no `mix-blend-mode: difference`, no fallback. One bright sun frame in the video and the heading is unreadable.
- **No `prefers-reduced-motion` documented.** The clip-reveal is the largest motion on the page; users with vestibular sensitivity should at minimum get a non-animated fallback.
- **"Tribe" is a dated word.** Peaked in startup copy 2017–2020 (Tribe by Sebastian Junger, "Tribe of Mentors," "find your tribe" marketing). In 2026 it reads slightly stale — consider "community," "circle," or rewrite the line.
- **Three CTAs labeled identically.** "Work With Us" appears on the desktop hero, in the mobile menu footer, and presumably elsewhere on the site. With no differentiation (no project type, no urgency, no avail-status), it's just a generic contact link.
- **Stats with no source citation.** "+300 CRAFTED BRANDS" — proof of what? An "as featured in" logo strip or a "since 2018" anchor would give the stats credibility. Without it, the claim is bald.
- **Hamburger icon on desktop md+.** The brief implies the hamburger button persists even when the nav links are visible. Redundant on desktop — should be `md:hidden` if the nav links cover the same destinations.
- **No focus styles documented.** A keyboard user tabbing through the page hits logo → 4 nav links → hamburger → CTA → no visible ring spec. Likely default-browser focus rings, which against black-on-near-white may not pass 3:1.
- **Tagline + description repeat the same idea.** "Shaping Bold Visions Into Power" (tagline) and "Elevating Your Vision Into Striking Reality" (description) are paraphrases of each other. Two copies of the same claim in different sizes — one should go, or one should pivot to a different message (process, values, locations).
- **Video has no `poster` frame.** First paint shows whatever the browser decides to render — could be a black canvas or a default. A `poster` attribute would lock the LCP.
- **`text-left md:text-right` on the description paragraph** creates an alignment swap at the md breakpoint that's jarring if you resize the window. Either commit to right-aligned at all sizes (matching the rest of the page's right-anchoring) or keep left for legibility.

## Steal-list (8 patterns to extract)

1. **Three-zone hero scaffold** — `flex flex-col min-h-screen` with `flex-1` middle. Nav top / stats middle / pinned bottom.
2. **Compound-styled stat metric** — `+` (accent, 0.5em) followed by number (primary, full size). Right-aligned row, label below.
3. **`fadeDown` + `fadeUp` variant pair** with custom-prop staggered delays, single cubic-bezier ease.
4. **Clip-reveal word stack** — `<span overflow-hidden><motion.span y:"110%→0"></motion.span></span>` × N words with 0.14s stagger.
5. **Mono-plus-accent 3-touchpoint discipline** — one accent color, three predetermined uses, no exceptions.
6. **Full-screen white mobile-menu overlay** with bottom-anchored CTA repeat.
7. **Text-link CTA in body+1 size, accent color** — editorial CTA pattern.
8. **All-caps + tracking-widest + single weight** as page-wide typographic voice.

## Open questions

- Does the video have a `poster` frame, and if so, what is it?
- What is the actual video — a brand reel, abstract motion, a workspace shot? The mood depends on the content.
- Is the hamburger truly visible on md+ (alongside nav links), or should it be `md:hidden`? Brief is ambiguous.
- "Story / Expertise / Studios / Feedback" — what does "Studios" link to? Locations? Practice areas? Sub-brands?
- Does the CTA route to a contact form, a Cal.com booking, or an email?
- Are there focus-visible rings on tab through? Brief is silent.
- What's the reduced-motion fallback for the clip-reveal? Static text only, or fade-in with no Y?
- Does the design have a footer or any sub-page IA, or is this hero the entire site?
- Why are the stats "+300/+200/+100" — does the studio actually have these numbers, or are they placeholder values? If real, the source should be cited.
- For the "Work With Us" CTA appearing in three places, should they have different micro-copy ("Start a project" / "Book a call" / "Send a brief") to differentiate intent?
