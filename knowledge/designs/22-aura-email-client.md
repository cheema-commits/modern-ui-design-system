# Aura — Design Extraction

**Source:** User paste, batch 1, item 22 of 56 (originally numbered #23)
**Captured:** 2026-05-29
**Category:** AI-native SaaS landing (email client — Mac-first launch page)
**One-line essence:** Mac-aesthetic AI inbox launch with shiny watermarked gradient.

## First impression (2-3 sentences)

Aura wants you to read "Mac app" before "marketing page." The fullscreen looping video, the inline Apple mark on the download button, the literal macOS menu bar dropped in as a section divider, and the traffic-light dots on the inbox mockup all conspire to make the page feel like a product detail screen on apple.com rather than a SaaS landing. The shiny multi-stop gradient on the word "Revitalized," echoed minutes later at 9rem as a pricing watermark, is the rare brand-consistency move where the same recipe earns its keep in two different scales and roles — and the c3-pricing-section's escape into a custom CSS namespace shows a team that knows when to leave Tailwind behind for a section that needs its own visual logic.

## Layout & composition (9 sections — describe rhythm)

Nine sections is a long page by 2026 SaaS standards, but the rhythm is musical rather than padded. The composition is:

1. **Nav (max-w-6xl)** — minimal, just LogoMark + 5 links + AppleButton. Establishes the 36rem container width that the entire page snaps to.
2. **Hero (centered, pt-16/28 pb-20)** — sparse: two-line h1, paragraph capped at max-w-md (~28rem), single CTA + microcopy. The hero deliberately doesn't fill horizontal space — the visual interest is the gradient on "Revitalized."
3. **macOS menu bar (full-width h-10 strip)** — a structural pivot. Not a section in the traditional sense — it's a divider that says "now we enter the app." Almost zero vertical real estate (40px), maximum semantic weight.
4. **Inbox mockup (max-w-6xl, h-[520px])** — the densest moment on the page. A complete three-pane mail client with sidebar / list / reader, six branded messages, AI summary card. This is the proof.
5. **FeatureTriage (2-col, gap-10/16)** — first asymmetric breath after the dense mockup. Copy left, liquid-glass card with 4 priority sub-cards right.
6. **LogoCloud (8-col grid)** — quiet, gray-on-near-black, 50% opacity logos with hover-to-100. Pure social-proof breath.
7. **Testimonials (3-col)** — three liquid-glass cards. Standard but well-scaled.
8. **Pricing (c3-pricing-section, custom CSS)** — the most ambitious composition: a giant 9rem "Your email. Revitalized" watermark behind three 580px-tall pricing cards. The watermark IS the section background.
9. **FinalCTA (max-w-6xl, py-20/32)** — a single rounded-3xl liquid-glass card with radial glow + 4xl/6xl headline + dual CTA.

The rhythm is **sparse → divider → dense → sparse → quiet → quiet → loud → sparse**. The two loudest moments (gradient hero headline + watermarked pricing) are 8 sections apart, so they don't compete — they rhyme. The macOS bar at section 3 is the most distinctive composition decision: most landing pages would never give 40px of vertical space to a "decorative" divider, but here it earns its keep by completing the Mac-app illusion that the rest of the page extends.

The two fixed vertical guide lines at the 36rem container edges (`fixed inset-y-0 left-1/2 -translate-x-[calc(50%+36rem)]`) are an invisible-until-noticed detail: 1px white/10 hairlines that run the full viewport height, anchoring every section to the same conceptual frame. Most users won't consciously see them — they'll just feel that the page is "tight."

## Typography (Inter weights 400-900, Instrument Serif via inline. Cite shiny gradient stops, watermark sizes)

Single typeface system: **Inter via Google Fonts**, weights 400/500/600/700/800/900 (six weights, more than needed — most usage is 400/500/600/800). No serif accent, no mono — the visual interest comes from gradient + scale, not face contrast.

**The headline recipe** is the page's typographic identity:
- `text-4xl md:text-7xl` — that's ~36/72px. The 7xl at desktop is the largest type on the page outside the watermark.
- `font-semibold` (600) — restrained for a hero; not the more aggressive 700/800 some sites would pick.
- `tracking-tight` (-0.025em) — modest negative tracking, appropriate for 72px.
- `leading-[0.9]` — tight leading for stacked two-line display.
- Line 1 "Your email." is white. Line 2 "Revitalized" gets the shiny gradient treatment.

**Shiny gradient stops** (the most carefully tuned bit of color in the file):
```
0%:   #091020 (near-black navy)
12.5%:#0B2551 (deep navy)
32.5%:#A4F4FD (light cyan)
50%:  #00d2ff (saturated cyan)
67.5%:#0B2551 (deep navy)
87.5%:#091020 (near-black navy)
100%: #091020 (near-black navy)
```
Notice it's not a simple A→B→A — the bright cyan peak sits at 50%, the light cyan ramps up before it (32.5%), the dark navy bookends both sides asymmetrically. Background-size 200% auto + 6s linear animation = the bright band sweeps right-to-left across the text once every 6 seconds. The SVG noise filter (feTurbulence baseFrequency 0.9, multiply blend, alpha 0.35) overlays subtle film grain on top — this is what makes the gradient feel premium rather than CSS-tutorial.

**Watermark headline** in the pricing section reuses the same recipe at much larger scale:
- `font-size: 9rem` (144px) — twice the hero's text-7xl.
- `font-weight: 800` — heavier than the hero's 600. At 144px, you need the extra weight to hold form.
- `letter-spacing: -0.05em` — twice as tight as the hero's tracking-tight.
- `line-height: 0.9` — same.
- Same gradient (slightly different stops: 0/25/65/100 vs the hero's 7-stop loop), same `filter: url(#c3-noise)` noise overlay.
- At max-width:1024px the watermark scales to 3.5rem (56px) — that's a dramatic responsive collapse from 144px to 56px, but it's correct: at tablet width, the 9rem version would break the page.

**Body type:**
- Hero paragraph: `text-base` (16px), `text-white/60`, `leading-[1.5]`, max-w-md (28rem ≈ 60ch).
- Nav links: `text-sm font-medium` (14px), `text-white/70 hover:text-white`.
- Menu bar items: `text-xs` (12px) — appropriately small for the macOS chrome reference.
- Inbox mockup body: `text-xs` and `text-sm` mostly — UI-density typography, not marketing.
- Testimonial blockquotes: `text-sm text-white/80 leading-[1.6]` — 80% opacity is a step warmer than the 60% hero subtext, signaling "human voice."

**Mac menu bar text-xs** is doing the heaviest lifting per pixel. Six menu words (File, Edit, View, Go, Window, Help) + an AppleLogo + an Aura wordmark + Search icon + clock string "Wed May 6 1:09 PM" — all at 12px, all on a 40px-tall bar. This works only because the surrounding bg-black/40 backdrop-blur-md gives the type a clean canvas.

## Color (#0c0c0c base, #3D81E3 brand, #00d2ff cyan accent, #A4F4FD light cyan, #0B2551 navy, #091020 near-black, gradient palette)

The most complex palette in batch 1 so far. There are effectively two color systems coexisting:

**System A — UI chrome (near-monochrome):**
- `#0c0c0c` — page background (near-black, slightly warmer than pure)
- `#0e1014/90` — inbox mockup container (slightly tinted, backdrop-blur)
- `bg-black/30` — sidebar
- `bg-black/40 backdrop-blur-md` — macOS menu bar
- `border-white/10` — hairlines throughout
- `text-white/40` — microcopy
- `text-white/50` — labels, time strings
- `text-white/60` — body copy
- `text-white/70` — nav links default
- `text-white/80` — testimonial body
- `text-white` — primary text
- Traffic lights: `#ff5f57` red, `#febc2e` amber, `#28c840` green — directly Mac.

**System B — brand gradient palette (the shiny family):**
- `#3D81E3` — declared as `brand` in Tailwind config, but actually used sparingly. This is the "official" brand color.
- `#00d2ff` — saturated cyan, the bright peak of the gradient. Also used for the "Work" label dot.
- `#A4F4FD` — light cyan, the soft ramp into the peak. Also used for the "Personal" label dot.
- `#0B2551` — deep navy, the dark anchor of the gradient. Also the second half of the avatar bubble gradient.
- `#091020` — near-black navy, the gradient bookend. Visually almost indistinguishable from `#0c0c0c` but technically distinct.
- Hover accent on c3-card: `rgba(34, 211, 238, 0.7)` — `#22d3ee/70`, the Tailwind cyan-400 with 70% alpha. Slightly different from `#00d2ff` (which is more saturated). This is a small inconsistency, possibly intentional to soften the hover state.

**Label dots (in the inbox sidebar):**
- Work `#00d2ff` (brand cyan)
- Personal `#A4F4FD` (brand light cyan)
- Travel `#f59e0b` (Tailwind amber-500 — outside the brand palette)
- Finance `#10b981` (Tailwind emerald-500 — outside the brand palette)

The Travel/Finance dots breaking out of the brand palette is correct — they're functional category indicators, not brand expression. Holding the cyan ramp for them would have made the sidebar feel monochromatic and false.

**The avatar gradient bubble** in the reader pane: `bg-gradient-to-br from-[#00d2ff] to-[#0B2551]` — a diagonal from bright cyan to deep navy, exactly mirroring the headline gradient's two key endpoints. A small detail, but it threads the brand color into the mockup's most "human" element (the sender icon).

**The c3-card border at `rgba(255, 255, 255, 1)` — full opaque white, 1px** — is the boldest color choice on the page. Most premium dark-mode sites would use white/10 or white/15 for card borders. Aura's pricing cards go FULL white. This reads as deliberate: the cards are the highest-stakes elements (you're being asked for money), and the loud border is part of saying "look here." On hover the border shifts to `rgba(34, 211, 238, 0.7)` — the cyan-with-transparency replaces the white-with-no-transparency, a color-and-alpha shift in one move.

**Selection color:** `bg-brand/30` — `#3D81E3` at 30% alpha. This is the rare actual usage of the declared brand color. Selection states are a craft tell — most sites leave them at OS default.

## Motion (delay ladder 0.1/0.3/0.5/0.7/0.9/1.1, shiny 6s linear, hover translateY -12px scale 1.01)

The motion vocabulary has three distinct timescales:

**1. Entry choreography (the delay ladder):**
- Nav fades down at delay 0 (0.6s easeOut, opacity 0→1, y -10→0)
- Nav links stagger inside the nav at delay 0.1 + i*0.05 (so 0.10, 0.15, 0.20, 0.25, 0.30 for the 5 links)
- Hero h1 at delay 0.3 (0.8s, custom cubic-bezier(.22, 1, .36, 1) — the "decisive arrival" curve)
- Hero paragraph at delay 0.5 (same curve)
- Hero CTA + microcopy at delay 0.7
- macOS menu bar at delay 0.9
- Inbox mockup at delay 1.1 (entering from y:40)

That's a 1.1-second choreography from page-load to fully-revealed mockup. Each element has 200ms of breathing room from the previous. The mockup landing last is correct — it's the densest content, so giving the user 1+ second to read the headline before the proof appears is good pacing.

**2. The shiny animation (6s linear infinite):**
```
@keyframes shiny {
  0%   { background-position: -200% center; }
  100% { background-position:  200% center; }
}
```
6 seconds, linear easing, infinite loop. The 200% start position + 200% size means the bright cyan band sweeps fully off the right edge before returning. Linear easing (rather than eased) is correct for an ambient looping effect — it should feel like a slow constant motion, not a pulse.

**3. Hover motions:**
- Nav links: simple color transition (white/70 → white).
- AppleButton: `transition-all hover:bg-white/90 active:scale-[0.98]`. The ChevronRight inside translates `+1px` on group hover — a 1-pixel nudge is the Emil-Kowalski-level detail that separates craft from generic.
- c3-card on hover: `border-color: rgba(34,211,238,0.7); transform: translateY(-12px) scale(1.01);` — a substantial 12px lift plus a 1% scale up. The lift is unusually large (most "hover lifts" are 4-6px); 12px feels intentional, like the card is rising up to be picked. The 1.01 scale is subtle enough not to feel cartoonish.
- LogoCloud entries: stagger 0.05 between each of the 8 logos, with on-enter (not hover) animation.

**No scroll-tied animations declared.** The page relies on initial-load choreography + hover motions + the looping shiny effect. There's no scrubbing, no parallax, no scroll-triggered reveals after the initial load. This is correct restraint — adding scroll choreography on top of an already-rich initial sequence would have been too much.

**The c3-toggle pill** (pricing yearly/monthly toggle): 52×28px container with a 20×20px knob that translateX(24px) when active. The implied transition is fast (probably 150-200ms). This is a textbook iOS-style toggle, reinforcing the Mac-app aesthetic.

## Interaction patterns (Apple-style download button, c3-toggle pill, hover card lift, traffic-light close buttons)

**AppleButton** is the most-deployed interactive primitive on the page (used in nav, hero, FinalCTA). The recipe:
- Pill shape (`rounded-full`)
- White background (`bg-white`), black text (`text-black`)
- AppleLogo (16×16) on the left, label text in the middle, ChevronRight on the right
- `gap-2` (8px) between elements
- Padding `px-5 py-3` (20×12px)
- Font: `font-medium text-sm` (500 weight, 14px)
- Hover: `bg-white/90` (slight darken) — most sites would darken more; 10% reduction is restrained
- Active: `scale-[0.98]` (subtle press feedback)
- ChevronRight: `transition-transform group-hover:translate-x-0.5` (the 1px nudge)

This button SCREAMS "download from the Mac App Store" — it's deliberately mimicking apple.com's product-page CTAs. For an email-client landing page, that signals "we're a real desktop app, not a webmail wrapper."

**c3-toggle pill (yearly/monthly):**
- Container 52×28px, `border-radius: 100px`, semi-transparent background
- Knob 20×20px, white, also `border-radius: 100px`
- `translateX(24px)` when active — that's the container width (52) minus the knob (20) minus 8px of padding
- Hits the iOS/macOS native toggle pattern dead-on

**Card hover lift (c3-card):**
The translateY(-12px) scale(1.01) hover is the most theatrical interaction on the page. 12px is generous — at 580px card height, that's about a 2% vertical translate, but it reads as a confident "card jumps up." The 1.01 scale adds an almost-imperceptible perspective hint.

**Traffic-light close buttons** on the inbox mockup card:
- Three w-3 h-3 rounded-full dots: `#ff5f57` (close), `#febc2e` (minimize), `#28c840` (maximize)
- Sized 12px each (Mac's actual traffic lights are 12-13px — accurate)
- No interaction implied, just visual chrome
- Even on a marketing screenshot, these signal "you are looking at a real Mac window"

**Inbox mockup hover states are NOT defined.** This is correct — the mockup is a static demo, not an interactive playground. Adding hover states to fake mail items would have been a distraction.

**The "Compose with Aura" button** in the sidebar has the Sparkles icon — this is the lucide-react idiom for "AI-powered action." The Sparkles icon is doing a lot of brand work across the modern AI-native landing-page ecosystem.

## Information architecture (Nav → Hero → MacOS bar → Inbox mockup → FeatureTriage → LogoCloud → Testimonials → Pricing → FinalCTA)

The IA is a classic SaaS narrative arc with one structural innovation (the macOS bar):

1. **Nav** — identity + navigation, minimal
2. **Hero** — promise ("Your email. Revitalized")
3. **macOS menu bar** — context-setter ("this is a Mac app")
4. **Inbox mockup** — proof ("here's what it looks like")
5. **FeatureTriage** — first feature deep-dive (with a specific narrative: AI categorization)
6. **LogoCloud** — social proof
7. **Testimonials** — human social proof
8. **Pricing** — commercial moment
9. **FinalCTA** — closer

The novel move is putting the menu bar at position 3, BEFORE the mockup. Most pages would either skip a divider or place it elsewhere. By putting the menu bar between hero and mockup, Aura makes the mockup feel like a continuation of the macOS chrome, not a separate screenshot — the bar visually "introduces" the window below it.

**Notable absences:**
- No "How it works" / steps section
- No FAQ
- No company / about section
- No detailed feature grid (just the FeatureTriage 2-col block)
- No video/demo embed
- No blog/changelog teaser

The page leans on one strong feature story (Triage) plus one strong product visual (Inbox mockup) and trusts those two to do the work that 12-feature bento grids do on competitor pages.

## Copy & voice (3 best lines verbatim — "Your email. Revitalized" / "Close the tabs. Open your day." / inbox mockup quotes)

The headline recipe is two-beat: a stated noun + a transformative verb/state.

**Hero:** "Your email." / "Revitalized"
- The period after "email" is doing a lot. It's not "Your email — revitalized" or "Your email, revitalized." The period gives "Your email" full stop weight before the gradient word arrives.
- "Revitalized" is more interesting than "Reimagined" or "Reinvented" — those have been used to death in SaaS hero copy. "Revitalized" suggests email isn't broken, just tired.

**FinalCTA:** "Close the tabs." / "Open your day."
- Parallel structure (Close X, Open Y) that turns the product into a daily routine, not a tool.
- "Close the tabs" is a knowing nod to the chaos of webmail in the browser.
- "Open your day" is just optimistic enough to feel like a positive close.

**Hero subhead:** "Aura is the premier inbox platform for the current era. It leverages powerful AI to organize, prioritize, and refine your messages into total clarity."
- "Premier" is a slightly stiff word — feels like a translation. "Best" or "first" would be looser.
- "For the current era" is doing brand work — implying that "the AI era" needs a new email client.
- "Total clarity" is the payoff word — it's what the user actually gets.

**Inbox mockup messages (functional copy as design):**
- "Linear — Weekly product digest" (signals: hip software brand)
- "Sophia Chen — Re: Q3 roadmap review" (signals: real person, real work context)
- "Figma — Marcus commented on your file" (collaboration context)
- "Stripe — Payout of $12,480.00 sent" (specific dollar amount — feels real)
- "Vercel — Deployment ready for aura-web" (the project name is "aura-web," cheeky self-reference)
- "GitHub — [aura/core] PR #482 approved" (another self-reference + technical detail)

These six messages are a masterclass in mockup copywriting. Each evokes a specific kind of work email (newsletter, internal coordination, design collab, financial transaction, ops alert, code review) — covering ~80% of what a designer-developer's inbox actually contains. The two self-references ("aura-web," "aura/core") are confident — the brand is comfortable being in its own demo.

**Pricing copy:**
- Free — "For creators..." (truncated in source)
- Standard — "For freelancers..."
- Pro — "For studios..."

The audience naming (creators → freelancers → studios) signals scale ascending. This is unusual — most SaaS uses "Personal / Pro / Team" or "Starter / Pro / Enterprise." Naming by audience type rather than tier creates a more empathic ladder.

**Microcopy:**
- "Download for Intel / Apple Silicon" — the explicit chip naming is the kind of detail that tells Mac users "they know."
- "Talk to sales" on the FinalCTA secondary button — calibrated to the audience that needs it (studios, teams).

**Voice register:** Confident, slightly formal ("premier," "the current era"), short sentences, occasional warm flourish ("Open your day"). It's adjacent to Apple's marketing voice without being a direct imitation. Linear's voice is funnier; Stripe's is more technical; Aura's sits between them.

## Tech signals (React 18 + Vite + Tailwind + motion/react + Supabase + lucide-react)

The stack is the modern AI-native SaaS default plus one notable addition:

- **React 18 + TypeScript + Vite** — standard. Vite over Next.js suggests this is a marketing site, not a full app (no SSR concern).
- **Tailwind CSS** — used for ~90% of the styling, with the brand color extended (`brand: '#3D81E3'`).
- **motion/react (formerly framer-motion)** — for all the entry choreography. Motion v12+ is the most up-to-date import path.
- **lucide-react** — for icons (Sparkles, ChevronRight, Search, Menu, Reply, Forward, Archive, Trash2, MoreHorizontal, Paperclip, etc.). The 2026 default icon library.
- **@supabase/supabase-js** — the standout dependency. Supabase implies backend persistence — likely a waitlist signup, possibly newsletter, possibly user accounts. **This is the only design in batch 1 so far with backend persistence indicated.** It suggests the team is preparing for either a beta signup or an actual auth flow from the landing page.
- **Google Fonts Inter** via `@import` — not self-hosted. This is a minor perf miss; on a craft-tier page you'd expect `next/font/local` or a manual self-host.

**CSS strategy:** Tailwind everywhere EXCEPT the c3-pricing-section, which gets its own namespaced CSS file. The `c3-` prefix is a deliberate isolation — it tells future developers "this section has its own rules, don't try to refactor it into Tailwind classes." Custom CSS is correct for the watermark headline + cards because the values (9rem font size, 44px border radius, custom transform translateX(20px) on the grid) don't snap cleanly to Tailwind's default scale, and writing them as arbitrary values everywhere would be uglier than a CSS file.

**No state management library** beyond useState (the `yearly` toggle in pricing). No router (single-page landing). No data-fetching library (Supabase client is enough).

**Two id="c3-noise" SVG filters** with the same id is a small technical concern — if both are in the DOM, the second one wins for any element referencing `url(#c3-noise)`. The brief specifies different filter parameters for hero vs pricing, so this is likely intentional scoping (the hero noise is rendered when hero is visible, pricing noise when pricing is visible) — but if both are always in the DOM, only one applies. Worth noting.

## What's reusable (8-12 SPECIFIC patterns with values)

1. **Shiny gradient headline recipe** — `linear-gradient(to right, #091020 0%, #0B2551 12.5%, #A4F4FD 32.5%, #00d2ff 50%, #0B2551 67.5%, #091020 87.5%, #091020 100%)` + `background-size: 200% auto` + `animation: shiny 6s linear infinite` (keyframes from -200% to 200% background-position) + `WebkitBackgroundClip: text; color: transparent` + `filter: url(#c3-noise)` for grain. Reusable for any "look at this word" emphasis.

2. **AppleButton primitive** — `rounded-full bg-white text-black font-medium text-sm px-5 py-3 transition-all hover:bg-white/90 active:scale-[0.98]` with [icon] [label] [ChevronRight], group-hover translates chevron +1px. The 1px chevron nudge is the craft moment.

3. **macOS menu bar as section divider** — `h-10 bg-black/40 backdrop-blur-md border-t border-b border-white/10`, content `max-w-6xl mx-auto px-6 h-full flex items-center justify-between text-xs` with AppleLogo + brand + menu items left, search icon + clock right. Reusable as a contextual divider on any Mac-themed product page.

4. **Traffic-light window chrome** — three `w-3 h-3 rounded-full` dots in `#ff5f57 / #febc2e / #28c840`, plus centered window-title label `text-xs text-white/50`. Drop this on any mockup container to get instant "Mac window" recognition.

5. **3-pane inbox mockup grid** — `grid grid-cols-12 h-[520px]` with sidebar (col-span-3, border-r, bg-black/30, p-4), message list (col-span-4, border-r), reader (col-span-5). Fixed 520px height is the key constraint — keeps the mockup compact and screenshot-friendly.

6. **Vertical guide hairlines at container edges** — `hidden md:block pointer-events-none fixed inset-y-0 left-1/2 -translate-x-[calc(50%+36rem)] w-px bg-white/10 z-[5]` (mirror for the right edge). Invisible structural detail that ties the page together.

7. **Watermark headline behind content** — `font-size: 9rem; font-weight: 800; line-height: 0.9; letter-spacing: -0.05em; filter: url(#c3-noise)` with the shiny gradient as text fill. Use as a section background that doubles as the headline.

8. **Card with full-white border + cyan-on-hover** — `border: 1px solid rgba(255, 255, 255, 1); border-radius: 44px;` baseline; `border-color: rgba(34, 211, 238, 0.7); transform: translateY(-12px) scale(1.01);` on hover. The full-opacity-white border is unusual and works.

9. **Delay ladder choreography** — 0.1 / 0.3 / 0.5 / 0.7 / 0.9 / 1.1 second delays for sequential page-entry. 200ms between each beat. Custom cubic-bezier(.22, 1, .36, 1) for the "decisive arrival" curve at 0.8s duration. Reusable as the default load-in pattern.

10. **iOS-style pill toggle** — 52×28px container, 20×20px knob, translateX(24px) on activation, border-radius 100px both. The math: container width 52 - knob 20 - 8px padding = 24px translate.

11. **Liquid-glass card** — `rgba(255,255,255,0.01)` background + `background-blend-mode: luminosity` + `backdrop-filter: blur(4px)` + inset box-shadow + ::before gradient border via mask-composite. The 0.01 alpha (effectively transparent) + luminosity blend is the clever bit — it leans on whatever's behind to provide color.

12. **Gradient avatar bubble** — `bg-gradient-to-br from-[#00d2ff] to-[#0B2551]` with a single letter centered, rounded-full. Reusable for sender avatars in any chat/mail/comments UI; tie the gradient endpoints to the brand to thread color throughout the page.

## What's NOT working (1-3 honest critiques)

1. **The brand color `#3D81E3` is barely visible on the page.** It's declared in the Tailwind config, but the only explicit usage in the spec is the `bg-brand/30` text selection color. Every gradient, every accent dot, every hover state pulls from the cyan family (`#00d2ff`, `#A4F4FD`, `#0B2551`) — not the brand blue. This is a real inconsistency. Either `#3D81E3` should appear somewhere prominent (a button, a focus ring, the LogoMark fill), or it shouldn't be declared as the brand color at all. The page's actual brand color is `#00d2ff` cyan.

2. **Two SVG filters sharing `id="c3-noise"` is a DOM-level bug waiting to happen.** Even if the brief intends them as scoped (one in root, one in pricing), if both are in the document, the second instance wins for any element that references `url(#c3-noise)`. This means either (a) the hero gradient and the watermark gradient look identical despite the brief's intent that they have different noise parameters, or (b) one of them silently loses its noise overlay. The fix is trivial (rename to `c3-noise-hero` and `c3-noise-pricing`), but the spec preserves the bug.

3. **9 sections is long for a page with one feature deep-dive.** The Triage section is the only place where a specific Aura feature gets a story. The rest of the page is hero + chrome + mockup + social proof + pricing + CTA. A user who's interested after the hero gets one substantive feature explanation before being asked to pay. Either more feature sections are needed, or the page is half a section too long and could collapse FeatureTriage into the mockup or move it earlier.

## Steal-list for future builds (hero recipe, mockup recipe, pricing recipe, watermark recipe, etc.)

**Hero recipe (sparse-centered with shiny gradient word):**
- Container: `pt-16 md:pt-28 pb-20 text-center flex flex-col items-center`
- h1: two lines, line 1 plain white, line 2 with shiny gradient + 6s loop + grain filter
- Sizes: `text-4xl md:text-7xl font-semibold tracking-tight leading-[0.9]`
- Paragraph: max-w-md, text-white/60, leading-[1.5], 8px top margin
- CTA: AppleButton + microcopy underneath ("Download for Intel / Apple Silicon")
- Entry: delay 0.3 for h1, 0.5 for paragraph, 0.7 for CTA, all with cubic-bezier(.22, 1, .36, 1) at 0.8s

**Mockup recipe (Mac-window dressed):**
- Outer: `rounded-2xl overflow-hidden border border-white/10 bg-[#0e1014]/90 backdrop-blur-2xl`
- Title bar: traffic lights + centered text-xs label
- Body: `grid grid-cols-12 h-[520px]` — fixed height is essential
- Three panes by col-span (3 / 4 / 5) with border-r dividers
- Sidebar bg-black/30 for slight depth
- Entry from y:40 at delay 1.1

**Pricing recipe (watermark + bold cards):**
- Custom CSS namespace (`c3-` prefix or your equivalent)
- Watermark: `9rem` font-size 800 weight letter-spacing -0.05em with brand gradient + noise filter — IT IS THE BACKGROUND
- Cards: 1px FULL white border, border-radius 44px (not the usual 12 or 16), padding 50px 24px, min-height 580px
- Hover: translateY(-12px) scale(1.01) + border color shift to cyan
- Background gradient on card: `linear-gradient(135deg, rgba(0,0,0,0.7), rgba(0,0,0,0.4))` + `backdrop-filter: blur(14px) brightness(0.91)`
- Toggle below: 52×28 pill, 20×20 knob, 24px translate
- Mobile: watermark collapses to 3.5rem, grid becomes horizontal scroll-snap

**Watermark recipe (giant-headline-as-section-background):**
- font-size around the largest reasonable display size for your scale (9rem here)
- font-weight 800 to hold form at scale
- letter-spacing -0.05em (twice as tight as a typical hero)
- line-height 0.9
- Same gradient as your hero — reuse, don't reinvent
- SVG noise filter overlay to break up the fill
- Place behind content with z-index 0 + content at z-index 1
- Collapse aggressively at tablet breakpoints (9rem → 3.5rem is correct)

**macOS bar recipe:**
- `h-10 bg-black/40 backdrop-blur-md border-t border-b border-white/10`
- Content max-w-6xl mx-auto px-6 h-full text-xs
- Left: AppleLogo + brand + menu items (File / Edit / View / Go / Window / Help)
- Right: Search icon + clock string ("Wed May 6 1:09 PM")
- Use as a transition between hero and product mockup on Mac-themed pages

**Apple-button recipe:**
- `rounded-full bg-white text-black font-medium text-sm px-5 py-3`
- `transition-all hover:bg-white/90 active:scale-[0.98]`
- AppleLogo (16×16) + label + ChevronRight, gap-2
- ChevronRight gets `group-hover:translate-x-0.5` (the 1px nudge)

**Delay ladder recipe:**
- 0.1s nav, then 0.05s stagger between nav items
- 0.3s hero h1, 0.5s subhead, 0.7s CTA — 200ms beats
- 0.9s divider (if any)
- 1.1s primary mockup or proof element
- Custom curve `cubic-bezier(.22, 1, .36, 1)` at 0.8s for all hero elements

**Container guide hairlines:**
- Two `fixed inset-y-0 w-px bg-white/10 z-[5]` lines
- Position: `left-1/2 -translate-x-[calc(50%+36rem)]` and `left-1/2 translate-x-[calc(-50%+36rem)]`
- `hidden md:block pointer-events-none`
- Invisible structural anchoring; works on any page where every section snaps to the same max-width

## Open questions

1. **Why is `#3D81E3` declared as the brand if cyan does all the visible work?** Is this a transition (rebrand from blue to cyan in progress)? Or does the brand color appear in a part of the page not detailed in the brief (e.g., the LogoMark fill or focus rings)?

2. **Is the Supabase integration just for waitlist, or is there a real auth flow?** A "Download Aura" button suggests no auth needed on the landing page itself — Supabase might be for waitlist + newsletter capture only. But if there's an actual sign-in/sign-up modal, that changes the IA.

3. **What does the fullscreen background video actually show?** The brief specifies it's looping and behind everything, but doesn't describe content. If it's abstract gradient motion, that's safe. If it's a product demo, that competes with the inbox mockup. The CloudFront URL fingerprint suggests it's from the motionsites batch generator and is likely abstract.

4. **Does the c3-noise id collision actually break the noise overlay on one of the two locations?** This is testable — needs to be checked at implementation time. The spec preserves the bug.

5. **At max-width:1024px the watermark scales from 9rem to 3.5rem — is the entire pricing section restructured at that breakpoint, or just the watermark?** The brief mentions the grid becomes horizontal scroll-snap. Worth specifying the full responsive cascade.

6. **What's the actual content of the testimonial blockquotes?** The brief specifies the structure (3-col, liquid-glass, name + role + company) but not the words. Given the strength of the inbox mockup copy and the headline copy, the testimonials should match that voice — they're the easiest place for the page to lose its voice.

7. **No mobile-specific design declared for the inbox mockup.** A `h-[520px]` 12-col grid with sidebar / list / reader will not work at 375px. Does the mockup collapse to a single-pane view? Hide entirely? Become a horizontal scroll? The most likely answer is "collapse to a stacked single-pane mock," but it's worth specifying.

8. **The Supabase + Inter-via-Google-Fonts choice are mismatched.** Supabase backend implies a real product team that cares about performance, but Google Fonts CSS import implies a quick-launch landing page. A premium build would self-host Inter via Vite's asset pipeline.

9. **Does the macOS menu bar's clock string "Wed May 6 1:09 PM" update to the current time, or is it static?** Static is fine for a mockup-feel; live would be a delightful detail. Either is a deliberate choice worth making.

---
*Analyzer: design-analyzer (max-depth)*
