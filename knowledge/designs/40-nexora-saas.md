# Design #40 — Nexora (SaaS Hero + Coded Dashboard Preview)

**Batch position:** 40 of 55
**Component scope:** Full-viewport SaaS hero with video background, italic-emphasized headline, dual-CTA stack, and a fully coded-in-React dashboard preview clipped at the bottom
**Stack:** React + TypeScript + Tailwind CSS + Framer Motion + Lucide React + shadcn/ui Button
**Two-typeface system:** Instrument Serif (display + italic) + Inter (body)
**Background medium:** Looping CloudFront MP4 (`d8j0ntlcm91z4.cloudfront.net/...mp4`)
**Brand color:** `#6366f1` (indigo, `hsl(239 84% 67%)`) — used for chart fill, ring focus, and dashboard primary
**The point:** A single-viewport SaaS landing where a quiet hero (badge → italic headline → subhead → dual CTA) sits above an ambitiously hand-coded dashboard mockup wrapped in a frosted-glass card. Every dashboard pixel is React + Tailwind, including a custom SVG cubic Bézier area chart. The dashboard *exists* in real DOM, not as a PNG — that's the whole flex.

---

## First impression

The page loads white. A muted video begins playing behind a thin nav row — `✦ Nexora` mark on the left, four nav links and a pill CTA on the right. Within a beat, the hero stack fades up: a small rounded badge announcing "Now with GPT-5 support ✨", then a centered headline that reads "The Future of *Smarter* Automation" with the single word *Smarter* set in Instrument Serif italic, then a one-line subhead in the muted-gray body color, then two CTAs side by side — a black pill "Book a demo" and a small white circular play button with a soft drop shadow. So far, this is competent restraint. Nothing visually loud, nothing that announces craft beyond the italic-word trick.

Then the eye drops to the bottom of the viewport, and the page *announces itself*. A wide frosted-glass card containing a complete SaaS dashboard mockup — sidebar with named workflows, top bar with a search field and ⌘K hint, two stat cards side by side, an account-balance area chart rendered in SVG, and a recent-transactions table with real-feeling AWS / Client Payment / Payroll / Office Supplies entries. The dashboard is *too big to fit*. It overflows the bottom of the viewport and is visually clipped by the page's `overflow-hidden` containment. The bottom edge is not styled as a fade or a gradient — it is a hard clip, and that's the point: the page is telling you "this is a real product, not a hero illustration."

This is a fundamentally different design move than the rest of the batch. Most batch heroes (Mindloop #26, DesignPro #38, Velorah #5) put their craft into a single moving word or a single visual primitive. Nexora puts its craft into a **fully rendered React component tree** that costs ~10x more design work than an image-based mockup would. The signature here isn't a single trick — it's the *willingness to build the dashboard at all*. Anyone can paste a PNG; building the SVG chart by hand says "we are the kind of team that ships this."

The page's third impression is its restraint elsewhere. Despite the dashboard's ambition, the hero stack itself is one of the quietest in the batch — small badge, short headline, single-line subhead, two compact CTAs. The page knows that the dashboard is the loud thing, so everything above it is deliberately dimmer. From the modern-web foundation's principle that *"sparse hero → dense bento → sparse quote → dense feature shot → sparse CTA"* — Nexora compresses this into a single viewport: sparse hero stack on top, dense dashboard preview on the bottom, all visible simultaneously.

---

## Layout

The page is a single `h-screen flex flex-col bg-background overflow-hidden` container — fixed at 100vh with **no scroll** anywhere. This is the structural commitment that makes everything else work. Sub-structure:

**Outer page:**
- `h-screen flex flex-col` — vertical column, fixed-viewport
- `bg-background` — white via `hsl(var(--background))` = `hsl(0 0% 100%)`
- `overflow-hidden` — the dashboard *will* overflow this container and we want it visually clipped

**Layers (z-index stacking):**
- Video: `absolute inset-0 w-full h-full object-cover z-0` — fills viewport behind everything
- Content layer: `relative z-10 flex flex-col items-center w-full` — guaranteed above video

**Vertical composition** (top to bottom of viewport):

```
[Navbar]                          ← Logo + 4 nav links + CTA pill
[Badge]                           ← "Now with GPT-5 support ✨"
[Headline]                        ← "The Future of Smarter Automation"
[Subhead]                         ← One-line value prop
[CTA row]                         ← "Book a demo" pill + Play circle
[Dashboard preview card]          ← Clipped at bottom by overflow-hidden
```

**Navbar:** `flex items-center justify-between px-6 md:px-12 lg:px-20 py-5 font-body`. Responsive horizontal padding (24 → 48 → 80px) is a classic shadcn-style escalation — narrow padding on mobile, generous on desktop. The `py-5` (20px vertical) is the standard SaaS nav height for a 16px font size. Left: `✦ Nexora` wordmark with `text-xl font-semibold tracking-tight`. Right: 4 nav links (Home, Pricing, About, Contact) hidden below `md:`, plus a CTA button always visible.

**Hero stack:** centered horizontally via `flex flex-col items-center`. The stack is *deliberately compact*:
- Badge: `mb-6` (24px below it)
- Headline: `mt-4` (16px above? wait — `mt-4` on the headline means 16px below the badge if order is preserved, but `mb-6` on the badge already establishes the gap; the `mt-4` is additive — total ~40px gap above the headline)
- Subhead: `mt-4` (16px below headline)
- CTAs: `mt-5` (20px below subhead)
- Dashboard: `mt-8` (32px below CTAs)

The escalating margin sequence (6→4→4→5→8) is intentional. The badge sits *closer* to the headline than to the navbar (because it belongs to the hero stack). The headline-to-subhead-to-CTA gaps are tight (16, 16, 20) because they read as a single semantic unit. The CTA-to-dashboard gap is the largest (32) because the dashboard is a *new section* visually, separated from the hero stack by the largest gap in the stack. From the layout foundation: *"Hierarchy lives in spacing, not size."* Nexora applies this exactly.

**Dashboard container:** `mt-8 w-full max-w-5xl`. The `max-w-5xl` (1024px) is *narrower* than typical desktop content (`max-w-7xl` = 1280px is more common). Why narrower? Because the dashboard is meant to feel like a *floating preview card*, not a full-width product page. Constraining to 1024px keeps the side margins generous on a 1440px+ display, framing the dashboard as a *specimen* rather than a *site element*.

**The frosted-glass wrapper:** `rounded-2xl overflow-hidden p-3 md:p-4` with inline style `background: rgba(255, 255, 255, 0.4); border: 1px solid rgba(255, 255, 255, 0.5); boxShadow: var(--shadow-dashboard);`. Three notable choices:
- **`overflow-hidden` on the wrapper** — the dashboard internals are also clipped to the rounded corners
- **40% opaque white background** — sits over the video, gives the glass its frosted quality (since the video is muted/ambient, the glass reads as a translucent panel laid over a soft texture)
- **0.5px-equivalent border at 50% white** — a half-tone hairline that catches light at the rounded edges, exactly the *liquid-glass* edge treatment Apple's 2025 system uses
- **`--shadow-dashboard` multi-layer shadow** — `0 25px 80px -12px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.06)`. Two layers: a long deep drop shadow (25px down, 80px blur, -12px spread, 8% black) for elevation, plus a `0 0 0 1px` inset-style ring shadow at 6% black for edge definition

The shadow setup is *not* a generic Tailwind `shadow-xl`. It is a hand-tuned, custom-named CSS variable: `--shadow-dashboard`. From the foundation principle that *"edges and corners are a fingerprint"* — Nexora's fingerprint is this exact shadow, applied to exactly this one element. The named variable is a tell that this isn't a one-off — it's a system token, meaning the dashboard preview is a *first-class design primitive* in the codebase.

**Dashboard internal grid** (inside the glass wrapper):
- Top bar (full-width): Logo + Search + Account chip
- Below: `flex` row of sidebar (w-40 = 160px) + main content (flex-1)
- Main content: greeting → action button row → two equal-width cards (`flex-1 basis-0`) → transactions table

The internal layout is dense — text-[11px] body throughout, `select-none pointer-events-none` so users can't accidentally interact with the mockup. This is the *visual-realism / non-functional* contract: the dashboard *looks* alive but can't be clicked, so users don't think it's broken.

---

## Typography

**Two faces: Instrument Serif (display + italic) + Inter (body).** Imported via a single Google Fonts URL:

```css
@import url('https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600&display=swap');
```

The `ital@0;1` clause requests both upright (0) and italic (1) Instrument Serif. The Inter weights are 400/500/600 — three weights, enough for body/medium/semi-bold contrast.

**Type stack:**

| Element | Class | Size | Weight | Color | Family | Purpose |
|---|---|---|---|---|---|---|
| Logo "✦ Nexora" | `text-xl font-semibold tracking-tight` | 20px | 600 | foreground | Inter | Brand mark |
| Nav links | `text-sm` | 14px | 400 | muted | Inter | Navigation |
| Nav CTA | `text-sm font-medium` | 14px | 500 | primary-fg | Inter | Action |
| Badge | `text-sm` | 14px | 400 | muted | Inter | Announcement |
| Headline | `text-5xl md:text-6xl lg:text-[5rem] leading-[0.95] tracking-tight` | 48 → 60 → 80px | (default 400) | foreground | Instrument Serif | Promise |
| Headline italic word | (inherits) | 48 → 80px | 400 italic | foreground | Instrument Serif Italic | Emphasis |
| Subhead | `text-base md:text-lg leading-relaxed` | 16 → 18px | 400 | muted | Inter | Support |
| CTA labels | `text-sm font-medium` | 14px | 500 | varied | Inter | Action |
| Dashboard body | `text-[11px]` | 11px | varied | varied | Inter | Mockup density |
| Balance amount | (implicit, ~18-20px) | 18-20px | semibold | foreground | Inter | Stat |
| Balance cents | `text-xs text-muted-foreground` | 12px | 400 | muted | Inter | Decimal portion |

**The italic-word trick.** From the foundation principle that *"weight is stronger than size at small scales"* and from typography canon — Nexora uses an **italic face change** to emphasize the single word *Smarter* inside the headline "The Future of *Smarter* Automation". The rest of the headline is upright Instrument Serif; one word switches to Instrument Serif Italic. This is the exact same architectural pattern as **Mindloop #26**, which used Instrument Serif italic on the words "Inspired", "changed.", "meaningful", "Journey" inside its longer headline. The trick is identical, the typeface is identical, the deployment is identical — same author, or at minimum same template family.

Why italic on *Smarter* and not on *Future* or *Automation*? Because *Smarter* is the **differentiation word** — every SaaS landing page promises "Future of Automation" generically; *Smarter* is the claim that distinguishes Nexora. The italic functions as a visual highlight on the word that *carries the marketing claim*. Other words could carry it (*Intelligent*, *Adaptive*, *Better*), but the brief chose *Smarter* — short, comparative, and slightly bold (compared to whom?). The italic doesn't just emphasize the word; it **frames it as a claim** the rest of the sentence supports.

**`leading-[0.95]` on the headline.** From the typography foundation: *"Display leading: 0.95–1.1 (large type wants tighter leading)."* Nexora is right at the tight end of the recommended range. At 80px headline, 0.95 leading gives 76px between lines — close enough that the headline reads as a single visual block but loose enough that descenders on the italic *Smarter* don't crash into the line below (Instrument Serif Italic has long descenders on the `r`).

**`tracking-tight` on the headline.** Tailwind's `tracking-tight` = `-0.025em`. From the foundation: *"Tracking: -0.02em at 32px → -0.04em at 64px → -0.06em at 128px."* At 80px (the lg size), Nexora's `-0.025em` is *less* tight than the recommended `~-0.04em`. This is a defensible choice for a *serif* display face — serifs already have tight visual rhythm because of their bracketed letterforms, and serifs at -0.04em can crowd. Sans-serifs would push tighter; Instrument Serif at -0.025em is in the right pocket.

**Display in serif, body in sans.** From the foundation's pairing rules: *"Reckless display + Inter body, Tobias display + Söhne body, Editorial New display + Suisse Int'l body."* Nexora's choice — **Instrument Serif + Inter** — is in the same editorial-display-plus-restrained-sans-body family. The Instrument Serif italic on *Smarter* is the single moment where the display face breaks character; everywhere else, body type is Inter at varying weights.

**The shadcn HSL token system.** All colors expressed as `hsl(var(--token))` where the variable holds **space-separated HSL components without `hsl()` wrapping**. Example: `--foreground: 210 14% 17%` rather than `--foreground: hsl(210, 14%, 17%)`. This is the modern shadcn pattern and lets Tailwind compose colors with opacity: `bg-foreground/50` works because Tailwind can wrap `hsl(var(--foreground) / 0.5)`. The pattern is standard for any project built on the shadcn template.

**`210 14% 17%` for foreground.** Not pure black (`0 0% 0%`), not even near-black. It's a **warm charcoal** with a slight cyan-blue cast (hue 210). At lightness 17%, this is `#252b30`-ish — visibly different from `#000` to a designer's eye, almost imperceptible to a casual user. The choice is the same Apple Dark / Linear move: never use pure black for text, because pure black is *harsh* against off-white backgrounds. From the color foundation: *"Don't use #000 and #fff for text — too harsh."* Nexora avoids this exactly. The 14% saturation is enough to give the gray a *temperature* (slightly cool) without reading as a tint.

**`184 5% 55%` for muted-foreground.** A *near-neutral mid-gray* with a faint cyan undertone (hue 184). At 55% lightness, this is roughly `#858a8b`. Used for nav links, subhead, badge text, and dashboard secondary text. The cyan tint at 5% saturation is so faint it reads as gray to most users — but next to the foreground gray (hue 210), it creates a subtle *cool-warm* pairing that adds depth without color. Tier-A craft detail.

---

## Color

**The palette is monochrome-plus-indigo**, executed with HSL tokens throughout.

| Token | HSL | Hex equivalent | Use |
|---|---|---|---|
| background | `0 0% 100%` | `#FFFFFF` | Page canvas |
| foreground | `210 14% 17%` | `#252B30` (warm charcoal) | Primary text, primary button bg |
| primary | `210 14% 17%` | same as foreground | Primary button background |
| primary-foreground | `0 0% 100%` | white | Text on primary button |
| secondary | `0 0% 96%` | `#F5F5F5` (off-white) | Subtle backgrounds, action button row |
| secondary-foreground | `0 0% 9%` | `#171717` (darker) | Text on secondary |
| muted | `0 0% 96%` | `#F5F5F5` | Card surfaces (muted bg) |
| muted-foreground | `184 5% 55%` | `#858A8B` (cool gray) | Body secondary, nav, captions |
| accent | `239 84% 67%` | `#6366F1` (indigo) | Dashboard primary action, chart, ring |
| accent-foreground | `0 0% 100%` | white | Text on accent |
| border | `0 0% 90%` | `#E5E5E5` (gray-200 equivalent) | Hairlines |
| ring | `239 84% 67%` | `#6366F1` (indigo) | Focus ring |

**Indigo as the brand accent.** From the color foundation: *"The most underused pattern. A grayscale UI with one saturated hue for actions only. Forces every choice to earn its color."* Nexora's indigo `#6366f1` (or `hsl(239 84% 67%)`) is the **first indigo in the batch**. Linear is purple, Vercel is blue, Stripe is purple, Plain is red, Cursor is terminal green — Nexora's indigo (the Tailwind 500 default for the indigo ramp) sits between Vercel-blue and Linear-purple. It's a *modern SaaS-default* choice: indigo is the AI-era brand color because it reads as both "tech-blue" and "creative-purple" without committing to either.

The indigo appears in exactly three places:
1. **Chart stroke and gradient fill** on the dashboard balance card (the single biggest indigo moment)
2. **"Send" button** in the dashboard action row (the only colored pill among the action buttons)
3. **`--ring`** for focus rings (visible only on tab-focus, not always-on)

The discipline is total — outside these three uses, no other element is indigo. The black-and-white-plus-one-accent pattern executed exactly per the foundation's recipe.

**Why indigo specifically, not blue or purple?** Indigo `#6366f1` has hue 239 in HSL — that's *almost exactly halfway between* blue (~210) and purple (~270). It signals both *trust* (blue) and *creativity* (purple) without picking a side. AI companies (Anthropic, OpenAI's API docs) have leaned indigo in 2024–2026 because it reads as "tech but warmer than Stripe-purple, calmer than Linear-purple." Nexora joins this cohort. The hue also pairs cleanly with the warm-charcoal foreground (hue 210) — same family, different lightness, related saturations.

**The frosted-glass white.** `rgba(255, 255, 255, 0.4)` over the video. 40% opaque white means the video shows through but is muted by more than half. The border at `rgba(255, 255, 255, 0.5)` is slightly *more* opaque than the fill — so the edge of the glass card is brighter than its center, exactly the way real frosted glass catches light at edges. From the modern-web foundation: *"Glass / depth / surface — Works when there's a strong background (gradient or image) the glass can rest on."* Nexora's video provides the background; the glass rests on it correctly.

**Light-mode only.** From the brief: *"No dark mode — light only."* This is a counter-batch move. Most batch designs (Mindloop, DesignPro, Velorah, Vex Ventures) are dark-canvas. Nexora explicitly commits to a single light theme — no toggle, no `prefers-color-scheme: dark` block, no dark token set. This is a *brand* statement (we're confident enough in our light design to not hedge) and a *production* statement (we don't have to maintain a dark variant of the dashboard's complex internals).

**Status colors in the transactions table.** Amber for Pending (AWS), green for Completed Client Payment, green for Completed Payroll, green for Completed Office Supplies. Standard semantic status palette — amber = pending/waiting, green = success/complete. Not specified in the design tokens but implied by Tailwind defaults (`text-amber-600`, `text-green-600` likely). These are *additional* hues beyond the indigo accent, but they're semantic colors (per the color foundation's *"State: info / success / warn / danger"* layer), so they don't violate the mono-plus-one discipline.

---

## Motion

The motion design is **entrance-staged only** — five Framer Motion `motion.div` blocks with sequenced delays, no continuous animations, no scroll-tied effects.

**The Framer Motion stagger sequence:**

| Element | from | duration | delay |
|---|---|---|---|
| Badge | `opacity: 0, y: 10` | 0.5s | 0 |
| Headline | `opacity: 0, y: 16` | 0.6s | 0.1s |
| Subhead | `opacity: 0, y: 16` | 0.6s | 0.2s |
| CTAs | `opacity: 0, y: 16` | 0.6s | 0.3s |
| Dashboard | `opacity: 0, y: 30` | 0.8s | 0.5s |

The pattern: each element fades up from a small translate-Y, slightly delayed from the previous. From the motion foundation: *"Reveal on enter — fade + slight translate-Y, 30–60px, once only."* Nexora is *below* the recommended 30–60px translate range — most elements travel only 10–16px. The dashboard travels 30px (the upper bound). This is a tight, restrained entrance — closer to "settle into place" than to "drop in dramatically."

**Why 0.5s delay for the dashboard?** The whole hero stack completes by ~0.9s (0.3 delay + 0.6 duration). The dashboard then fades up at 0.5s (i.e., *while the CTAs are still finishing*) and completes at 1.3s (0.5 + 0.8). The overlap is deliberate: the dashboard appears *while the user is still reading the hero text*, creating the perception that the page is *revealing itself in layers*. By the time the user's eye finishes the CTA row, the dashboard is already in place to receive attention.

**The 0.8s dashboard duration.** Longer than the hero text (0.5–0.6s). Long entrances feel *deliberate*; short entrances feel *snappy*. The dashboard wants deliberate — it's the showcase element and deserves visible time to enter. From the motion foundation: *"Duration: 150–400ms for UI, longer for narrative."* 800ms is in the narrative range, appropriate for the page's hero element.

**No continuous animation anywhere.** Unlike DesignPro #38 (3-second infinite shine), Mindloop #26 (cursor-blink), or Aethera #4 (fade-rise), Nexora has *zero* infinite-loop animations. The page enters, the dashboard settles, motion stops. The only ongoing movement on the page is the ambient background video.

**No scroll-driven motion.** Because `h-screen overflow-hidden` makes the page un-scrollable. There's no scroll to drive anything.

**Hover states are unspecified.** The brief doesn't describe what happens when users hover the CTAs, the nav links, or the dashboard chrome (even though the dashboard is `pointer-events-none`). Production needs to add standard hover transitions on the actual interactive elements (nav links, CTAs, the play button).

**`prefers-reduced-motion` handling not specified.** All five motion blocks should respect `useReducedMotion()` — for users who opt out, the elements should appear in their final position immediately, skipping the fade-up. Production gap.

**The ambient video.** Looping CloudFront MP4 (`hf_20260319_015952_e1deeb12-8fb7-4071-a42a-60779fc64ab6.mp4`) — same CloudFront origin and `hf_` prefix as Mindloop #26 and DesignPro #38. Three designs in the batch share this video infrastructure. The `hf_` prefix likely denotes "HuggingFace" (or a similar AI-generated content pipeline). The video is autoplay/muted/loop, sized `object-cover`, behind everything at `z-0`.

---

## The dashboard preview — the centerpiece

This is the most ambitious in-code element in the batch. Worth dissecting in detail.

**Container hierarchy:**
```
Glass wrapper (rounded-2xl, frosted, max-w-5xl)
└─ Dashboard inner (rounded, bg-white, overflow-hidden)
   ├─ Top bar (border-b, full width)
   └─ Body (flex)
      ├─ Sidebar (w-40, border-r)
      └─ Main content (flex-1, bg-secondary/30)
         ├─ Greeting
         ├─ Action button row
         ├─ Two stat cards (flex side-by-side)
         └─ Transactions table
```

**The top bar.** Logo "N" in a small rounded box + "Nexora" + chevron (account switcher pattern), middle search bar with `⌘K` shortcut indicator, right side "Move Money" CTA + bell + "JB" avatar. This is a **direct visual reference to Mercury Bank's dashboard top bar**. Mercury (mercury.com) is the modern fintech reference for this exact UI vocabulary — small rounded brand logo, account-switcher chevron, command-bar search with `⌘K`, primary action button, bell, initial-avatar. Nexora isn't subtle about the influence; the "Mercury Balance" label on the stat card confirms the reference.

**The sidebar items.** Home (active), Tasks (badge "10"), Transactions, Payments (chevron — meaning expandable), Cards, Capital, Accounts (chevron). Then a section break, "Workflows" header, four more items: **Trake rutes**, Payments, Notifications, Settings.

**`Trake rutes` — the typo.** This is **"Track routes"** misspelled. Two transpositions: `Trake` for `Track` (swap c/k order, drop one) and `rutes` for `routes` (drop `o`). The typo appears in the brief verbatim and would ship to production if not caught. From a brief-extraction standpoint, this is a flag — either:
1. The brief author typed quickly and made an error (likely)
2. The brief is from a screenshot OCR pass (less likely given how confidently the rest of the brief reads)
3. The brief is deliberately preserving a typo from an original mockup

The QA-ready note: any production deployment of this design needs to verify "Trake rutes" is changed to "Track routes" (or whatever the actual feature name is — possibly "Workflows" already covers what "Track routes" would mean, suggesting the item may be reduceable). Flagging because a typo in shipped dashboard chrome is an immediate craft-killer.

**The action button row.** Six pill buttons: Send (indigo/accent — the primary), Request, Transfer, Deposit, Pay Bill, Create Invoice, plus a "Customize" text link at the end. Each is `rounded-full` at `text-[10px]` — tiny, dense, dashboard-realistic. The Send button being the only colored one (indigo) signals it as the *most-used action*, which is correct for a fintech UI — sending money is the primary verb.

**The balance card.**
- Header: "Mercury Balance" with a checkmark (verified/connected status)
- Amount: `$8,450,190.32` where the cents (`.32`) render as `text-xs text-muted-foreground` — a classic premium-fintech typography trick: the dollars are large/dark, the cents are small/gray. Mercury, Brex, Ramp all use this exactly.
- Stats: "Last 30 Days, +$1.8M green, -$900K red" — three small inline stats, real-feeling magnitudes
- **The SVG area chart** — see below

**The SVG area chart.** This is the second most ambitious element in the design (after the dashboard itself). Specs from the brief:

- `h-20` (80px tall)
- Smooth cubic Bézier curve — hand-crafted SVG path, not a charting library output
- Linear gradient fill from accent at 15% opacity to transparent (vertical gradient — opacity decreases toward the bottom)
- Stroke in accent color, `strokeWidth="1.5"`

A typical implementation:
```svg
<svg viewBox="0 0 400 80" preserveAspectRatio="none">
  <defs>
    <linearGradient id="chart-grad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="hsl(239 84% 67%)" stop-opacity="0.15"/>
      <stop offset="100%" stop-color="hsl(239 84% 67%)" stop-opacity="0"/>
    </linearGradient>
  </defs>
  <path d="M0,60 C50,40 100,55 150,30 C200,15 250,45 300,25 C350,10 400,35 400,40 L400,80 L0,80 Z" 
        fill="url(#chart-grad)"/>
  <path d="M0,60 C50,40 100,55 150,30 C200,15 250,45 300,25 C350,10 400,35 400,40" 
        fill="none" 
        stroke="hsl(239 84% 67%)" 
        stroke-width="1.5"
        stroke-linecap="round"/>
</svg>
```

**Why hand-crafted instead of Recharts/Visx/Chart.js?** Three reasons:
1. **No JS overhead** — pure SVG renders at parse time, no JS-driven render lifecycle
2. **Perfect curve control** — cubic Bézier (`C` command) gives smooth, eye-pleasing curves that match the dashboard's hand-tuned aesthetic. Chart libraries default to linear interpolation between data points, which looks angular.
3. **Bundle size** — Recharts is ~100KB; hand-SVG is 200 bytes

The choice signals craft. Anyone shipping a "dashboard preview" with a charting library is *using the chart for the data*; Nexora ships it with hand-SVG because *the chart isn't data*, it's *decoration that looks like data*. Different intent, different toolkit.

**The accounts card.** Three rows: Credit `$98,125.50`, Treasury `$6,750,200.00`, Operations `$1,592,864.82`. Each row is `py-3` with no dividers (whitespace as separator), `text-xs`, `justify-between` (label on left, amount on right). The decimal amounts are real-feeling — `$98,125.50` is *not* `$98,125.00`. The non-round numbers signal "this is real account data" rather than "we used $100,000 as a placeholder."

**The transactions table.** Four rows:
1. AWS — $5,200 — Pending (amber)
2. Client Payment — +$125,000 — Completed (green)
3. Payroll — $85,450 — Completed
4. Office Supplies — $1,200 — Completed

These are *highly specific* line items. **AWS at $5,200 Pending** is exactly the kind of cloud-services expense a startup CFO sees in their banking dashboard. **Client Payment +$125,000** is a believable invoice payment for a B2B SaaS. **Payroll at $85,450** implies a small team — ~6 employees at $150K average comp / 12 months = $75K, close to $85K including taxes. **Office Supplies $1,200** is a normal week of office spend. The amounts are *internally consistent* — this is a small-but-revenue-generating startup's bank ledger.

The specificity is the design choice. A generic dashboard would show "Transaction 1: $100, Transaction 2: $200." Nexora shows brands and magnitudes that *feel like a real company's books*. From the foundation principle that *"information density signals product maturity"* — Nexora's transaction realism communicates that the product *handles real businesses*, not toy demos.

---

## Interaction patterns

**Pointer events.** The dashboard is `select-none pointer-events-none` — users can see it but can't interact. This prevents the visual confusion of a user clicking "Send" and nothing happening. From the foundation: *"motion communicates state."* The lack of interactivity is itself a state communication — "this is a preview, not the product."

**CTA hierarchy.** Two CTAs side-by-side: "Book a demo" (primary, charcoal pill, full label) and a circular play button (secondary, white circle with shadow, icon-only). The primary is heavy and verbose; the secondary is light and icon-only. From the layout foundation: *"Above the fold — optional secondary CTA (lower visual weight)."* Nexora hits this exactly. The play button is the *exploration* path (watch a video about the product); the demo button is the *commitment* path (book a sales call).

**Play button shadow.** `shadow-[0_2px_12px_rgba(0,0,0,0.08)]`. A short soft shadow that gives the white circle elevation against the video background. The shadow has to be heavier than typical because the button is white on what might be a white-ish video frame at any given moment.

**The CTA pill geometry.** `rounded-full px-6 py-5 text-sm`. The `py-5` (20px vertical padding) on a 14px text label = ~54px total height. Tall pill. The nav CTA is also `rounded-full px-5` but shorter — there's a deliberate height difference between the nav CTA (small) and the hero CTA (large) signaling visual importance hierarchy.

**Nav link hovers.** `text-muted-foreground hover:text-foreground` — gray-to-charcoal transition. Default Tailwind transition. From the motion foundation: *"Hover: 120–200ms duration."* Tailwind defaults to 150ms — in range.

**Focus rings.** `--ring: 239 84% 67%` — indigo focus ring. Not always visible (only on `:focus-visible` per modern best practice), but present in the token system. Production needs to verify shadcn Button is actually wired to this token.

**Reduced motion.** Not specified. Production gap (same as DesignPro #38 had).

---

## IA

**Above-the-fold information architecture:**

1. **Brand identity** — `✦ Nexora` mark in top-left
2. **Navigation** — 4 destinations (Home, Pricing, About, Contact) in the top-right
3. **Nav CTA** — small primary button (purpose unspecified — likely "Sign up" or "Get started")
4. **Hero announcement** — Badge: "Now with GPT-5 support ✨"
5. **Aspirational promise** — Headline: "The Future of *Smarter* Automation"
6. **Value clarification** — Subhead: "Automate your busywork with intelligent agents that learn, adapt, and execute—so your team can focus on what matters most."
7. **Primary conversion** — "Book a demo"
8. **Secondary exploration** — Play icon (presumably opens a product video)
9. **Product proof** — The coded dashboard preview

The IA covers a complete funnel: *who we are → what we sell → who we help → what to do → why to trust us*. The dashboard is the trust signal — it's the *proof* slot.

**Nav scope.** Only four links (Home, Pricing, About, Contact) is *small* for SaaS. Common SaaS nav has Pricing, Product, Solutions, Customers, Docs, Blog, Login, Sign Up. Nexora's slim nav implies this is an *early-stage marketing site* with a focused IA — no overlong product taxonomy, no resource hub yet. Defensible: cleaner first impression, but limits SEO scope.

**Pricing is in nav, not in hero.** A common pattern — the pricing page is *deferred*. The hero pushes "Book a demo" because demos let sales qualify before quoting. Standard B2B SaaS funnel.

**No mobile menu.** Brief doesn't specify mobile nav handling. The nav links are hidden below `md:` (`hidden md:flex`), so mobile shows only the logo and CTA. This is *aggressive* mobile reduction — no hamburger, no overlay menu. Mobile users get only the brand and the CTA, which is either *very focused* or *broken* depending on interpretation. Production needs to clarify whether mobile users see only brand+CTA permanently, or whether a hamburger should be added.

**The play button's destination is unspecified.** It could open: (a) a modal with an embedded video, (b) a YouTube tab, (c) the same demo-booking flow. Most modern SaaS uses (a) — modal with HLS-streamed product walkthrough. Production decision.

**The badge "Now with GPT-5 support ✨".** A *current-news* announcement element. From the layout foundation: *"Above the fold — optional: small social proof (logo strip, badge, count)."* Nexora's badge is *product-news* rather than social-proof, but serves the same trust-signaling slot. The mention of GPT-5 specifically signals "we ship fast — we're on the latest model already." Date-stamping a brand: GPT-5 is the cultural frontier in mid-2026 (assuming the model exists by then; this brief reads like a 2026 snapshot).

---

## Copy & voice

**Headline:** *"The Future of Smarter Automation"*

Six words, three syllables in the italicized word. The phrase is built from familiar SaaS-marketing units:
- *"The Future of"* — claim of definitiveness, classic Web2 SaaS opener (cf. "The Future of Work" — every SaaS-as-a-platform marketing page has used this)
- *"Smarter"* — italic-emphasized comparative. Smarter than what? Implicit answer: smarter than the rule-based automation that came before (Zapier, IFTTT, n8n). This is a *positioning word*.
- *"Automation"* — the category Nexora is competing in

The phrase performs three jobs at once: category claim (we are automation), differentiation (we are *smarter*), and positioning (we are *the future*). For six words, that's high information density.

**Subhead:** *"Automate your busywork with intelligent agents that learn, adapt, and execute—so your team can focus on what matters most."*

Standard B2B-SaaS subhead structure: action → mechanism → benefit. The em-dash construction (`execute—so your team`) is the modern editorial choice — em-dashes have replaced colons in marketing copy as the preferred long-sentence connector. The word *busywork* is specific (better than "tasks" or "work") and signals an audience self-aware enough to label some of their work as busy/unimportant.

**The badge:** *"Now with GPT-5 support ✨"*

Casual, time-stamped, slightly playful with the sparkle. The ✨ sparkles emoji is the *2024-2026 AI-product cliché* — every AI feature in shadcn/ui templates includes it. Used here it signals "we know the conventions of the AI product category" without committing to any specific aesthetic choice.

**CTA voice:** *"Book a demo"*

Standard B2B SaaS. From the DesignPro #38 analysis: *"Apply" implies selectivity, "Sign up" implies access, "Get started" implies low commitment.* "Book a demo" implies *sales-led GTM* — there's a sales team, there's a calendar, there's a 30-minute meeting where someone walks you through. This is appropriate for the high-end automation SaaS positioning ($XX,000+ ACV implied).

**Nav copy.** Home/Pricing/About/Contact — generic, no positioning. Could be any SaaS. Defensible at this scale (small site, no need for product taxonomy yet).

**Voice consistency.** The page voice is **professionally enthusiastic** — not breathless, not boring. The badge has light playfulness (sparkles), the headline has confident futurism, the subhead has crisp utility, the CTA has sales-friendly low-commitment. No voice clashes.

---

## Tech signals

**React + TypeScript + Tailwind + Framer Motion + Lucide + shadcn/ui.** The modern marketing-page stack, same as #26, #28, #38. The shadcn/ui Button explicitly named in the brief signals the project uses the shadcn template's component library.

**shadcn-style HSL token system.** All colors expressed as `--token: H S% L%` (no `hsl()` wrapping). This is the precise convention shadcn introduced and that has become the modern default for token-driven design systems. Tailwind config uses `hsl(var(--token))` for color compositions, allowing transparent variants via `bg-foreground/50` etc.

**The custom `--shadow-dashboard` CSS variable.** Not a generic Tailwind shadow utility (`shadow-xl`, `shadow-2xl`). The brief defines it explicitly:
```css
--shadow-dashboard: 0 25px 80px -12px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.06)
```
And it's applied via inline style. From the layout foundation principle *"edges and corners are a fingerprint"* — Nexora's custom shadow variable IS the fingerprint. Reusable as a design-system token across the product surface (any "elevated card" gets `box-shadow: var(--shadow-dashboard)`).

**`@import url('https://fonts.googleapis.com/...')` for fonts.** Google Fonts CDN. From the typography foundation: *"Self-host (avoid Google Fonts CSS roundtrip — copy the woff2 and serve from same origin)."* The brief specifies CDN loading, which is the *fast-to-build* choice but *not* the production-best choice. Production should migrate to `next/font/google` or self-hosted woff2.

**`font-display: swap`** (in the Google Fonts URL). Prevents FOIT (flash of invisible text). Acceptable trade-off — text appears in fallback font, then switches to Instrument Serif / Inter when loaded.

**Framer Motion (`motion/react`).** Used for 5 fade-up entrance animations. Could be replaced by CSS-only animations (`@keyframes` + `animation-delay`), but Motion gives more control over springs and reduced-motion handling. Bundle cost: ~30KB gzipped — heavy for an entrance-only use case, but the project likely uses Motion elsewhere too.

**Lucide React.** Used for icons: Search, ⌘K hint (probably custom), bell, chevrons, Play (CTA), and dashboard icons (likely Home, ListTodo, ArrowLeftRight, CreditCard, etc.). Tree-shakable, ~2KB per icon used. Standard modern choice.

**CloudFront-hosted video.** `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260319_015952_e1deeb12-8fb7-4071-a42a-60779fc64ab6.mp4`. The user-keyed path (`user_38xzZ...`) and `hf_` prefix (HuggingFace?) match the same template family as Mindloop #26 and DesignPro #38. Same provider, same generation pipeline.

**Performance considerations:**
- LCP candidate: either the headline (text) or the dashboard (rendered DOM). Either should be fast on modern devices.
- The dashboard's hand-SVG chart is ~200 bytes — effectively free.
- The video file is the heavyweight asset — ~2-5MB typical.
- Inter and Instrument Serif via Google Fonts CDN: 2 CSS roundtrips + 2 font files. Could be slow on first paint. Self-hosting recommended.
- The `select-none pointer-events-none` on the dashboard is critical for keeping it accessibility-compliant (no fake-clickable elements that confuse screen readers).

---

## What's reusable

1. **The coded-in-React dashboard preview as hero-element pattern.** Build the actual UI in React/Tailwind rather than pasting a screenshot. Costs 10x more to design but signals craft and lets the dashboard *animate* (e.g., fade-up entrance, hover effects, even pseudo-real-time updates). Reusable for any fintech/SaaS/dashboard product where the dashboard *is* the value proposition.

2. **The hand-crafted SVG cubic Bézier area chart.** `<path d="M0,60 C50,40 100,55 150,30 ..." />` with a vertical linear gradient from `accent / 15%` to `transparent`. Reusable as a *decorative chart pattern* anywhere a chart-shape adds visual weight without needing real data. Drop-in for hero illustrations, footer ambient graphics, card backgrounds. Costs ~200 bytes vs ~100KB for Recharts/Visx.

3. **The frosted-glass wrapper around a content card.** `background: rgba(255, 255, 255, 0.4); border: 1px solid rgba(255, 255, 255, 0.5); box-shadow: var(--shadow-dashboard); border-radius: 1rem;`. Sits over a video or gradient background. Reusable for any *elevated specimen card* — pricing tables, testimonial highlights, feature showcases. The 40%/50% opacity asymmetry (less opaque fill than border) is the *edge-catches-light* trick.

4. **The `--shadow-dashboard` custom CSS variable.** `0 25px 80px -12px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.06)`. Two-layer shadow: deep soft drop + edge ring. Reusable as a design-system token for any *premium elevation* moment. Pairs especially well with light-mode + glass surfaces.

5. **The shadcn-style HSL token system.** `--foreground: 210 14% 17%` (space-separated, no `hsl()` wrap) consumed via `hsl(var(--foreground))` and `bg-foreground/50` (opacity composition). Reusable across any shadcn-based or shadcn-style project. Specifically: the **warm charcoal foreground** (`210 14% 17%`) and **cool gray muted-foreground** (`184 5% 55%`) pairing is a transferable two-token system for any black-on-white SaaS.

6. **Indigo `#6366f1` as the AI-era brand accent.** First indigo in the batch. Sits between Vercel-blue and Linear-purple. Signals "AI but warmer than tech-blue, calmer than creative-purple." Reusable for any AI product that wants brand identity without aligning with an existing tech-titan color.

7. **The italic-emphasis word inside a serif headline.** "The Future of *Smarter* Automation" — Instrument Serif upright for most words, Instrument Serif italic for the differentiation word. Same architecture as Mindloop #26. Reusable for any headline where one word carries the marketing claim. Better than bolding (already-bold serifs read as commercial) or color-shifting (breaks the mono palette). Italic is the editorial choice.

8. **The dashboard top-bar pattern (Mercury-inspired).** Small brand logo + brand name + chevron + search bar with ⌘K + primary action + bell + initial-avatar. Reusable for any fintech or B2B SaaS dashboard. Mercury, Brex, Ramp, and Pilot all use this; Nexora joins the family.

9. **The realistic transaction data as trust signal.** AWS $5,200 Pending, Client Payment +$125,000 Completed, Payroll $85,450 Completed, Office Supplies $1,200 Completed. Specific brands, magnitude-realistic amounts, internally consistent (it reads as one company's actual books). Reusable for any product mockup where realism > placeholder.

10. **The dollars-large / cents-small typography in fintech balances.** `$8,450,190` in semibold foreground + `.32` in muted-foreground text-xs. Mercury/Brex/Ramp pattern. Reusable for any monetary display where the cents are *information* but not *signal*.

11. **The `h-screen overflow-hidden` no-scroll page commitment.** The entire site fits in 100vh. The dashboard overflows but is visually clipped. Reusable for *single-screen marketing* where you want a complete pitch in one viewport. Counter to scroll-page design — appropriate for high-intent traffic (paid ads, sales-led GTM).

12. **The dashboard `select-none pointer-events-none` lock.** Visual-only preview, no fake interactivity. Reusable for any decorative-UI mockup inside a marketing page. Prevents user confusion when they try to click a button that does nothing.

13. **The 5-step Framer Motion entrance stagger (badge → headline → subhead → CTA → dashboard).** Delays 0/0.1/0.2/0.3/0.5s, durations 0.5/0.6/0.6/0.6/0.8s. Reusable for any hero-with-showcase entrance choreography. The dashboard's longer duration (0.8s vs 0.6s for text) gives it deliberate emphasis.

---

## What's NOT working

- **The typo "Trake rutes" in the sidebar.** Should be "Track routes" (or whatever the actual feature name is). Two transpositions in two adjacent words. Would ship to production if not caught. **High-priority fix.**

- **No `prefers-reduced-motion` handling on the 5-stage fade-up entrance.** Vestibular-sensitive users get the same motion sequence. Production needs `useReducedMotion()` checks on all five `motion.div` blocks — when reduced, render in final position immediately.

- **No `prefers-reduced-motion` handling on the autoplay video.** Same gap as DesignPro #38. Production should pause the video for reduce-motion users.

- **No mobile nav fallback.** The nav links are `hidden md:flex` — below 768px, the nav disappears entirely. Mobile users get only logo + CTA. No hamburger, no overlay menu. Either intentional minimalism (defensible) or oversight (likely). Production decision needed.

- **The play button's destination is unspecified.** Modal? YouTube? Inline-expanding video? Production needs to specify the interaction.

- **The nav CTA's label and destination are unspecified.** Brief says "CTA button" with `rounded-full px-5 text-sm font-medium` using primary styling, but doesn't say what the label is or what it does. Likely "Sign up" or "Get started" — needs explicit copy.

- **The dashboard's `pointer-events-none` removes all hover affordances.** A user might still try to interact (hover the sidebar items, hover the Send button). The lack of feedback could read as broken. Consider adding subtle visual hover states *or* a tooltip explaining "interactive preview coming soon."

- **The Google Fonts CDN loading creates a CSS roundtrip.** Inter and Instrument Serif both load via Google Fonts URL. From typography foundation: *"avoid Google Fonts CSS roundtrip — copy the woff2 and serve from same origin."* Production should migrate to `next/font/google` (auto-self-hosts) or manually self-host woff2.

- **No focus-visible styles specified beyond the indigo `--ring` token.** Production needs to verify the shadcn Button actually applies the ring on `:focus-visible` and that the contrast against varied backgrounds (white nav, gray secondary, etc.) hits 3:1.

- **The dashboard's `text-[11px]` body is below typical readable thresholds.** 11px text is very small — fine for a *preview* where the user is meant to glance at it as a *mockup*, not actually read it. But for accessibility, this is borderline. If users have low vision and the dashboard is treated as informational rather than decorative, it fails WCAG. Add `aria-hidden="true"` to the dashboard wrapper to mark it as decorative (which it functionally is).

- **The video URL is hard-coded to a specific CloudFront asset with a generation timestamp.** `hf_20260319_015952_e1deeb12-8fb7-4071-a42a-60779fc64ab6.mp4` — the timestamp is March 2026. Production needs a video-asset versioning story.

- **The Mercury Bank visual references could be a trademark issue.** "Mercury Balance" label + the dashboard top-bar pattern that mirrors Mercury exactly = potential trade dress concern. Substitute "Bank Balance" or "Account Balance" for the label; the top-bar pattern is generic enough to be defensible.

- **The headline "Smarter Automation" is unspecific.** Smarter than what? Better than what? The competitive differentiation is implied but not stated. For a sales-led B2B SaaS, prospects landing on this page already know automation exists — they need to know *why Nexora* specifically. The italic on *Smarter* signals it's the differentiator, but the page doesn't elaborate above the fold. Defensible if the demo is where elaboration happens; risky if visitors bounce before booking.

- **No customer logo strip.** Mercury, Stripe, Vercel, Linear all show "trusted by X, Y, Z" logos in their hero or just below. Nexora's hero relies entirely on the dashboard preview for trust. Defensible (the dashboard *is* the proof) but a logo strip would add an additional trust dimension.

- **The CTA pair has no `aria-label` semantics for the play button.** "Book a demo" is a clear text button; the play button is icon-only. Screen readers will announce it as "button" with no context. Needs `aria-label="Watch product video"` or similar.

- **The frosted-glass border at `rgba(255, 255, 255, 0.5)` may be invisible at full white video frames.** If the background video has any predominantly-white moments, the 50% white border vanishes against it. Production should pick a video without large white expanses, or shift the border to a slight color (e.g., `rgba(255, 255, 255, 0.7)` with a subtle tint).

- **The dashboard overflow-clipping at the bottom of the viewport is a hard cut.** No fade, no gradient, no visual indicator that "there's more dashboard below." Users on shorter viewports (1024×768, older laptops) will see the dashboard cut off mid-transaction-table. Either accept this (deliberate "cliff" design) or add a soft bottom fade to the dashboard via `mask-image` to indicate continuity.

---

## Steal-list

1. **Build the dashboard in React, not as an image.** The signature move. Sidebar + main + 2 stat cards + transactions table + SVG chart, all coded. Costs 10x more to design but signals 100x more craft. Drop-in component scaffold for any SaaS hero that needs a product-preview slot.
2. **Hand-crafted SVG cubic Bézier area chart.** `<path d="M..C...">` + linear gradient fill `accent/15% → transparent`. ~200 bytes vs Recharts' ~100KB.
3. **Frosted-glass wrapper:** `rgba(255, 255, 255, 0.4)` fill + `rgba(255, 255, 255, 0.5)` border + custom drop shadow over an ambient video.
4. **`--shadow-dashboard` custom CSS variable:** `0 25px 80px -12px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.06)`. Two-layer (drop + edge ring) premium elevation token.
5. **shadcn HSL tokens with warm-charcoal foreground (`210 14% 17%`) instead of pure black.** Cooler than Linear, warmer than Vercel's grayscale.
6. **Indigo `#6366f1` (HSL 239 84% 67%) as AI-era brand accent.** First indigo in batch. Modern alternative to Linear-purple and Vercel-blue.
7. **Instrument Serif italic on one word inside an upright Instrument Serif headline.** Same trick as Mindloop #26 — applied to *Smarter* in "The Future of *Smarter* Automation."
8. **`h-screen overflow-hidden` no-scroll page** — entire site fits in 100vh with the dashboard deliberately overflowing the bottom and clipped.
9. **Mercury-inspired dashboard top bar:** logo + brand + chevron + ⌘K search + primary action + bell + initial-avatar. The fintech-UI vocabulary.
10. **Realistic transaction data as trust signal:** AWS $5,200 Pending (amber), Client Payment +$125,000 Completed (green), Payroll $85,450 Completed, Office Supplies $1,200 Completed. Specific brands + amounts + statuses that read as one company's actual books.
11. **Dollars-large / cents-small fintech typography:** `$8,450,190` in semibold + `.32` in muted-foreground text-xs.
12. **`select-none pointer-events-none` on the dashboard:** visual-only preview, no fake interactivity. Plus `aria-hidden="true"` for screen readers.
13. **5-stage Framer Motion entrance:** badge (0/0.5s) → headline (0.1/0.6s) → subhead (0.2/0.6s) → CTA (0.3/0.6s) → dashboard (0.5/0.8s). Y-translate from 10/16/16/16/30px.

---

## Open questions

1. **What's behind the "Sign up" / nav CTA?** Label and destination are unspecified. Is it a separate flow from "Book a demo," or do they collapse to the same?

2. **What does the play button open?** Modal video, YouTube tab, or inline-expanding preview?

3. **What does the rest of the site look like below the fold?** The brief is hero-only with `h-screen overflow-hidden`. If users want to scroll, they can't. Is the rest of the site separate pages, or is this a truly one-screen marketing site?

4. **What's the actual feature name behind "Trake rutes"?** Almost certainly "Track routes" — but "Track routes" doesn't fit a typical SaaS automation feature taxonomy. Could be "Workflow tracking," "Route automation," or simply an unused placeholder.

5. **Why "Mercury Balance" specifically?** Trade-dress concern if Mercury Bank is meant. Or is the dashboard meant to *integrate with* Mercury (so users see their Mercury balance inside Nexora)? Different positioning.

6. **What's the GPT-5 support claim verifying?** "Now with GPT-5 support ✨" — but the page doesn't explain what GPT-5 powers in the product. Agents-as-LLM is implied but not stated.

7. **The dashboard is `max-w-5xl` (1024px) but the page padding is `lg:px-20` (80px on each side at 1024px+).** At a 1024px viewport, that's 1024 - 160 = 864px of content space — but the dashboard wants 1024px. Either the dashboard breaks the page padding (unlikely from the brief) or the dashboard is intentionally narrower than `max-w-5xl` at desktop. Production needs to clarify.

8. **Mobile dashboard rendering.** Below 768px, does the dashboard collapse to a single-column stack, or stay horizontal-scrollable? Or hide entirely? Brief doesn't specify, but the dashboard's horizontal structure (sidebar + main) doesn't fit a 375px mobile viewport in any usable way.

9. **The `Move Money` button in the dashboard top bar.** Mercury Bank uses this label. Is Nexora's dashboard meant to *be* a money-movement product, or is the dashboard just stylistically Mercury-inspired? Different IA implications.

10. **The dashboard's z-index relative to the hero CTAs.** If a user's eye/finger lands on a CTA, the CTA must be above the dashboard. Brief says CTAs are at `mt-5` above the dashboard at `mt-8`, so they're vertically separated — but if the dashboard is large and CTAs are small, there's no overlap concern. Verify in production.
