# Design #46 — Stellar.ai (Auto-Cycling Tab Hero over CloudFront Video)

**Batch position:** 46 of 55 (originally numbered #49a — first half of a mashed entry)
**Component scope:** Full-width light-theme hero with a centered text stack, an auto-cycling 4-tab bar, and a video container whose conditional overlay swaps to a different in-product mockup with every tab change
**Stack inferred:** React + Tailwind CSS + Lucide React + `useState`/`useEffect` for the 4-second auto-cycle, custom CSS `@keyframes` (no Framer Motion)
**Background medium:** Looping CloudFront MP4 (`d8j0ntlcm91z4.cloudfront.net/.../hf_20260319_165750_358b1e72-c921-48b7-aaac-f200994f32fb.mp4`) — same provider and `hf_` prefix as Nexora #40 and Mindloop #26
**Brand color:** Pure black `#000` (text + CTA) on `bg-white`. The brand has no accent of its own — accents only appear *inside the conditional overlays*, where each tab carries its own progress hue (purple / orange / green / neutral). This is **monochrome-plus-conditional-accent**.
**The point:** A self-playing demo where the headline is the promise and the video container is the *teaching surface*. The hero doesn't say "we do four things" — it *shows* the four things in 4-second beats, each accompanied by a mini-product mockup overlay. The page does the work of a feature tour without ever leaving the hero.

---

## First impression

The page loads `bg-white`. A thin nav row sits across the top — a filled Lucide Star icon paired with "Stellar.ai" wordmark on the left, four small gray nav links in the middle (`Solutions ▾`, `For Teams ▾`, `About Us`, `Learn Hub`), and a "Login" link plus a black `rounded-full` "Get started free" pill on the right. The whole nav reads as *neutral SaaS chrome* — no brand color, no badge, no announcement, just calm wayfinding.

Below the nav, the eye drops into a centered hero stack that fades up in stagger via inline `animationDelay` styles (`0.2s` → `0.3s` → `0.4s` → `0.5s` → `0.6s` → `0.7s`). First a tiny *reviews badge* — a 24×24 bordered square holding a filled Star icon, plus "**4.9 rating from 18.3K+ users**" in 14px black. Then the headline lands at `text-[80px]` on large breakpoints, `leading-[1.1]`, `tracking-tight`, weight 400: "**Work Smarter. Move Faster.**" on line one and "**AI Powers You Up.**" on line two, the second line painted with a *horizontal black-to-gray gradient* via `bg-gradient-to-r from-black via-gray-500 to-gray-400 bg-clip-text text-transparent`. Then a `text-xl` muted-gray subhead, then a single black `rounded-full` CTA — "**Begin Free Trial**". Then, sitting on a `bg-gray-100 rounded-lg p-1` pill, a **4-tab bar**: `Analyse · Train · Testing · Deploy`.

And then — without the visitor doing anything — the active tab changes. A four-second `setInterval` walks the `useState('analyse')` value through `analyse → train → testing → deploy → analyse → ...`. With every change, the video container below the tab bar swaps its **conditional overlay**: a 4-step wizard with a purple `25%` progress bar (Analyse), then a 4-metric training panel with orange `67%` progress (Train), then a green-success test-results panel reading `127/127` tests (Testing), then a 4-line deploy checklist with a "Deploy Now" button (Deploy). The video plays underneath the whole time; the overlay is what changes.

That's the entire design move: a self-playing tour where the headline stays still, the video stays still, but every four seconds the *teaching surface* renames itself. The page demonstrates the product's four phases in a 16-second loop, without scrolling, without clicking, without the visitor doing any work. It's a **demo that demos itself**.

The companion signal is the **logo strip below the tour**: INTERSCOPE, SPOTIFY, Nexera, M3, LAURA COLE, vertex. Two of those — Interscope (record label) and Spotify (streaming) — place this product in the **music industry**, not the typical SaaS-tools cohort (Stripe / Vercel / Linear customers). That's a strategic positioning choice the rest of the hero supports quietly: a polished, AI-flavored "workspace" product whose initial design partners are music labels and creator platforms.

---

## Layout & composition

**Outer container:** `px-6 pt-24 pb-32 max-w-7xl mx-auto text-center`. A 1280px content well, generous top padding (96px above the hero), even more bottom padding (128px), centered horizontally. The `text-center` commitment is total — every hero element is center-aligned, including the headline, the badge, the subhead, the CTA, and the tab bar. Center-alignment for a marketing hero is the *safe-but-confident* choice; it works because the hero stack is short (badge → 2-line headline → 1-line subhead → 1-button CTA → 1-row tab bar), so the eye doesn't have to track left-edges across a long page.

**Vertical rhythm of the hero stack:**

| Element | Class | Implied gap |
|---|---|---|
| Reviews badge | `mb-8` | 32px below badge |
| Headline | `mb-5` | 20px below headline |
| Subhead | `mb-8` | 32px below subhead |
| CTA | `mb-12` | 48px below CTA |
| Tab bar | (top of next zone) | — |
| Video container | (after tab bar) | — |
| Logo strip | `mt-24` | 96px above logos |

The escalation `8 → 5 → 8 → 12` (rhythm units of 4) compresses badge-to-headline-to-subhead into a tight semantic block, then opens a wider 48px gap before the tab bar to mark "you're entering a new zone now." The 96px (`mt-24`) gap above the logo strip is the largest gap on the page — the logos are *visually separated* from the hero so they read as standalone social proof, not as a continuation of the hero. From the layout foundation: *"Hierarchy lives in spacing, not size."* Stellar's rhythm sequence is the textbook application.

**The reviews badge** at `inline-flex items-center gap-2 mb-8`. A 24×24 (`w-6 h-6`) bordered square (`border border-gray-300 rounded`) with a filled black Star icon centered inside, plus "4.9 rating from 18.3K+ users" in `text-sm font-medium text-black`. The badge is a *micro-trust signal* that performs three jobs: (a) the 4.9 number commits to a *high but not-suspicious* score (4.9 is plausible; 5.0 reads as fake), (b) the "18.3K+" volume signals scale (eighteen thousand reviewers ≠ a startup with five customers), and (c) the *specific* digit before the K (18.3, not "20K") signals real-data sourcing rather than rounded marketing copy. Compare to Nexora #40 which used a *product-news* badge ("Now with GPT-5 support ✨") — Stellar uses a *trust* badge instead. Different rhetorical move, same slot.

**The headline at `text-6xl md:text-7xl lg:text-[80px]`.** Three breakpoint sizes: 60px → 72px → 80px. The bespoke `lg:text-[80px]` (vs Tailwind's `text-8xl` = 96px) commits to a *very specific* desktop size. 80px sits in the same display-size pocket as Logoipsum #42's headline and Nexora #40's headline — there's an emerging batch consensus that "80px headline on a 1280px container" is the right pocket for a 4-to-7-word marketing claim. The `font-normal` (weight 400) is *much* lighter than the typical bold/semibold display weight — at 80px, Inter Regular reads as confident and modern without shouting.

**The tab bar at `bg-gray-100 rounded-lg p-1`.** A 4-tab pill with a 4px inner padding (`p-1`). Active tab gets `bg-white text-black shadow-sm`; inactive tabs are `text-gray-600`. Two responsive layouts:
- **Mobile (`md:hidden`):** 2×2 grid — Analyse + Train on row one, Testing + Deploy on row two. Each tab is a labeled button with its Lucide icon.
- **Desktop (`hidden md:flex`):** Single horizontal row with `w-px h-5 bg-gray-300` vertical dividers between tabs (a thin 1px gray hairline at 20px height, exactly the kind of *hairline-as-fingerprint* detail the modern-web foundation calls out).

The 4 icons map to phases: `Analyse → BarChart3`, `Train → BookOpen`, `Testing → Users`, `Deploy → Rocket`. Each icon is *semantically apt*: a bar chart for analysis, a book for training, a group icon for testing/QA, a rocket for deployment. Lucide's icon vocabulary maps cleanly to ML-workflow phases.

**The video container at `relative rounded-3xl overflow-hidden h-[400px] md:h-[500px]`.** Fixed-height (400px on mobile, 500px on desktop) with 24px (`rounded-3xl`) corner radius and `overflow-hidden` to clip the video to the rounded shape. The video itself is `autoPlay loop muted playsInline w-full h-full object-cover` — standard ambient-background-video setup. The 500px height is shorter than a viewport — meaning the entire hero + tab bar + video fits in roughly one screen on a 1080p display, which is the right pocket for a "first impression" zone.

**The overlay system inside the video container.** This is where the design earns its keep. With each tab change, an outer wrapper using `.animate-fade-in-overlay` (a 0.4s opacity-only fade) crossfades the new overlay in. An inner card using `.animate-slide-up-overlay` (a 0.5s `translate(-50%, -50%)` transform that combines centering with motion) slides up into position. The result: every 4 seconds the video stays, but a different *floating product card* appears over it, anchored to roughly the center of the container.

---

## The four conditional overlays — the heart of the design

The four overlays are *separate, distinct mini-mockups*, each a teaching surface for one phase of the Stellar.ai workflow. They are not just text labels — each is a tiny dashboard.

### Overlay a: Analyse — "Set Up Your AI Workspace" wizard
- **Headline:** "Set Up Your AI Workspace"
- **Progress bar:** **purple** at **25%**
- **4 steps:** likely "Choose data source · Connect tools · Configure rules · Review settings" (or similar wizard sequence)
- **Visual vocabulary:** wizard-with-progress, the canonical onboarding pattern
- **Meaning:** *Phase 1 — get the workspace ready*. The 25% progress signals "you're at the very beginning."

### Overlay b: Train — "AI Model Training" metrics panel
- **Headline:** "AI Model Training"
- **Progress bar:** **orange** at **67%**
- **4 metrics:** likely "Loss · Accuracy · Epochs · Validation" or similar ML training numbers
- **Visual vocabulary:** training-metrics dashboard with progress
- **Meaning:** *Phase 2 — model is mid-flight*. The 67% progress signals "we're past the halfway point, things are working."

### Overlay c: Testing — "Test Suite Results" panel
- **Headline:** "Test Suite Results"
- **Status:** green success indicator, **127/127** tests passing
- **Visual vocabulary:** CI-style test results, all-green checkmarks
- **Meaning:** *Phase 3 — quality check passed*. The 127/127 number signals "100% pass, not a flaky 124/127 — fully tested."

### Overlay d: Deploy — "Deploy to Production" checklist
- **Headline:** "Deploy to Production"
- **Items:** 4 checklist rows (likely "Build · Security scan · Smoke test · Live")
- **CTA:** "Deploy Now" button at the bottom
- **Visual vocabulary:** pre-flight checklist with a primary action
- **Meaning:** *Phase 4 — ready to ship*. The "Deploy Now" button is the simulated terminal action of the whole workflow.

The **per-tab progress colors** are doing semantic work — they're not random branding. Purple at 25% reads as *thinking / exploration / setup*. Orange at 67% reads as *active work / energy / mid-process*. Green at 127/127 reads as *complete / safe / success*. The implied fourth (Deploy) is likely neutral (black/gray) because deployment is a *decision point*, not a progress state. The four colors map to *psychological phase markers* — the user feels the workflow's narrative arc just from the color choice.

This is a **color-coded narrative**, not a color system. From the color foundation: *"Color-coding by category — state: info / success / warn / danger."* Stellar's overlays repurpose the semantic-state palette as a *workflow-phase palette*, which is an inventive override of the canonical pattern. Each phase has its own state-color identity, building a mini-vocabulary across the 16-second loop.

---

## Typography

**One face: Inter.** Imported from Google Fonts with weights 400, 500, 600, 700. Set on the body as `font-family: 'Inter', sans-serif`. No display variant, no serif counterpart, no mono accent — a single-family system.

| Element | Class | Size | Weight | Color | Purpose |
|---|---|---|---|---|---|
| Logo "Stellar.ai" | `text-lg font-semibold` | 18px | 600 | black | Brand mark |
| Nav links | `text-sm` | 14px | 400 | gray-700 → black on hover | Navigation |
| Login link | `text-sm` | 14px | 400 | gray-700 | Secondary action |
| Nav CTA | `text-sm font-medium` | 14px | 500 | white-on-black | Primary nav action |
| Reviews badge | `text-sm font-medium` | 14px | 500 | black | Trust signal |
| Headline | `text-6xl md:text-7xl lg:text-[80px] leading-[1.1] tracking-tight` | 60→72→80px | 400 | black + gradient | Promise |
| Subhead | `text-lg md:text-xl` | 18→20px | 400 | gray-600 | Support |
| CTA | `text-base font-medium` | 16px | 500 | white-on-black | Primary action |
| Tab labels | (text-sm implied) | 14px | varied | varied | Tour controls |
| Overlay headings | (varied per mockup) | varied | bold | dark | Mockup chrome |
| Logo strip | (varied per logo) | varied | varied | gray | Social proof |

**The gradient text trick on line two.** The headline is split:
- Line 1: "Work Smarter. Move Faster." — solid black, 80px, weight 400, `tracking-tight`, `leading-[1.1]`
- Line 2: "AI Powers You Up." — same size and weight, but with `bg-gradient-to-r from-black via-gray-500 to-gray-400 bg-clip-text text-transparent`. A *horizontal* black-to-gray-to-lighter-gray gradient across the line, clipped to the text shape.

The choice is *unusual* in two ways. First, most gradient-text moments in 2024–2026 use *vertical* gradients (top to bottom) to mimic light falling on the letters. Stellar uses *horizontal* (left to right), which reads as the words *fading into the distance* — semantically apt for "AI Powers You Up" (the AI is the *direction you're going toward*; the words trail off into the future). Second, the gradient uses **only grays** (`from-black via-gray-500 to-gray-400`), not a brand-color gradient. Most gradient-text examples ramp through brand hues. Stellar stays within the mono palette but uses the *gradient itself* as the moment of expression. The text gradient is the *one decorative effect on the entire page*, and it's executed inside the brand's monochrome discipline. That's the design move.

The implication: this is **gradient text as restrained ornament**. A reader sees "AI Powers You Up" and registers the fade-away effect without leaving the brand's grayscale palette. It's a kinetic-style typographic moment without using kinetic motion.

**`leading-[1.1]` on the headline.** From the typography foundation: *"Display leading: 0.95–1.1 (large type wants tighter leading)."* Stellar lands at the loose end of the recommended range. At 80px headline, `leading-[1.1]` gives 88px line-height — enough that the two lines breathe distinctly (line 1 is solid black; line 2 is gradient — they shouldn't visually merge). Compare to Nexora #40's `leading-[0.95]` (tighter) on a single-line italic-word headline. Multi-line headlines need looser leading; Stellar's choice is correct.

**`tracking-tight` on the headline.** Tailwind's `tracking-tight` = `-0.025em`. From the foundation: *"-0.02em at 32px → -0.04em at 64px → -0.06em at 128px."* At 80px, the foundation calls for roughly `-0.045em`. Stellar's `-0.025em` is *looser* than canonical. The choice is consistent with the **font-weight 400** decision — a Regular-weight Inter headline already has open spacing, and tightening it too far would crowd. The pair (weight 400 + tracking-tight) is a *soft-confident* display setup, the inverse of the *aggressive* setup Logoipsum #42 used (Fustat Bold + -0.06em at 80px).

**The subhead at `text-lg md:text-xl text-gray-600 mb-8 max-w-2xl mx-auto`.** 18px → 20px responsive, gray-600 (≈ `#4b5563`), capped at `max-w-2xl` (672px). The `max-w-2xl mx-auto` centers and constrains the subhead to about 60ch — exactly the typography foundation's reading-width sweet spot. The copy: *"Intelligent automation syncs with the tools you love to streamline tasks, boost output, and save time."* Standard SaaS-subhead structure: *what* (intelligent automation) → *how* (syncs with tools you love) → *benefits* (streamline / boost / save). Three benefit verbs in parallel structure — the kind of construction that signals copywriting effort rather than first-draft hacking.

---

## Color

The palette is **monochrome-plus-conditional-accent** — a discipline pattern where the brand itself is grayscale, and color only appears inside the conditional overlays as semantic phase markers.

### Brand palette (visible on the static page)

| Token | Value | Use |
|---|---|---|
| Background | `bg-white` / `#fff` | Page canvas |
| Foreground | `text-black` / `#000` | Headline line 1, logo, CTA bg, reviews badge text |
| Gradient end | `text-gray-400` / ≈`#9ca3af` | Trailing color in line 2 gradient |
| Gradient mid | `text-gray-500` / ≈`#6b7280` | Middle stop in line 2 gradient |
| Subhead | `text-gray-600` / ≈`#4b5563` | Subhead text |
| Nav links | `text-gray-700` / ≈`#374151` | Nav link default |
| Tab inactive | `text-gray-600` / ≈`#4b5563` | Non-active tab labels |
| Tab bar bg | `bg-gray-100` / ≈`#f3f4f6` | Tab pill container |
| Tab active bg | `bg-white` + `shadow-sm` | Active tab |
| Hairline | `bg-gray-300` / ≈`#d1d5db` | Vertical dividers between desktop tabs |
| Border | `border-gray-300` | Reviews badge square border |

### Conditional accents (only inside overlays)

| Phase | Accent | Implied hex | Semantic role |
|---|---|---|---|
| Analyse | Purple progress at 25% | `#a855f7` or similar | Setup / exploration |
| Train | Orange progress at 67% | `#f97316` or similar | Active work / energy |
| Testing | Green success / 127/127 | `#22c55e` or similar | Complete / passed |
| Deploy | (neutral, primary button) | likely black or dark | Decision / action |

**Why no top-level brand color?** Most batch designs commit to one accent (Nexora's indigo, Mindloop's purple, Logoipsum's green). Stellar.ai chooses *no* always-on brand hue — only the conditional overlays carry color, and that color *changes* with the tab. The strategic implication: the *product surface itself* is what brands the company. The colors aren't Stellar's brand colors; they're the *workflow phases*' colors. The product *contains* color, the brand stays mono.

This is **brand by absence of color** — a Family.co-adjacent move (restraint as identity) executed with a different mechanism. Family uses warm beige neutrals + one rotating accent per campaign. Stellar uses black + white + grayscale ramp + four conditional accents that *belong to the product*, not the brand. Either way, the brand identity is the *discipline*, not the hue.

**The black `#000` CTA on white.** Pure black. The color foundation warns against `#000` for text *body* ("too harsh") but says nothing against `#000` for CTAs and brand marks — high contrast on buttons is *desired*. Stellar uses pure black for the headline line 1 (display, not body, so harshness doesn't matter), the CTA, and the logo wordmark. It's a high-confidence color choice — the page lives or dies on the strength of its black-on-white discipline, and pure black asserts that confidence.

---

## Motion — pure CSS, inline `animationDelay`, no Framer Motion

The motion design is **entrance stagger + 4-second tab auto-cycle + per-tab overlay crossfade**, all driven by CSS keyframes with inline `animationDelay` styles (no Framer Motion, no spring physics).

### The custom CSS keyframes

```css
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(30px); }
  to   { opacity: 1; transform: translateY(0); }
}
.animate-fade-in-up { animation: 0.6s ease-out forwards; }

@keyframes fadeInOverlay {
  from { opacity: 0; }
  to   { opacity: 1; }
}
.animate-fade-in-overlay { animation: 0.4s ease-out forwards; }

@keyframes fadeInDialog { /* used as slide-up-overlay */
  from { opacity: 0; }
  to   { opacity: 1; }
}
.animate-slide-up-overlay {
  animation: 0.5s ease-out forwards;
  transform: translate(-50%, -50%);
}
```

Each major hero block applies `.animate-fade-in-up` plus `style={{ animationDelay: 'Xs', opacity: 0 }}` — the `opacity: 0` inline holds the element invisible until the animation runs, at which point `forwards` makes the final state stick.

### The entrance sequence

| Element | animationDelay |
|---|---|
| Nav | `0.1s` |
| Reviews badge | `0.2s` |
| Headline | `0.3s` |
| Subhead | `0.4s` |
| CTA | `0.5s` |
| Tab bar | `0.6s` |
| Video + overlay container | `0.7s` |
| Logo strip | `0.8s` |

A linear 100ms stagger across 8 elements. Total entrance window: nav at 0.1s + 0.6s duration = visible at 0.7s; logo strip at 0.8s + 0.6s = visible at 1.4s. The whole page settles by 1.4 seconds — fast enough that a hurried visitor doesn't feel held back, slow enough that the page feels intentionally choreographed.

The choice of **CSS keyframes over Framer Motion** is a craft signal. Most batch designs (Aethera, Mindloop, Nexora) ship Framer Motion for entrance animations. Stellar uses *pure CSS* with inline delays. The trade-offs:
- **CSS pros:** No JS dependency, zero bundle cost, GPU-composited (transform + opacity only — the motion foundation's exact recommendation), no React-render cycle interference
- **CSS cons:** Less control over springs, no reduced-motion auto-handling (production must add `@media (prefers-reduced-motion: reduce) { .animate-fade-in-up { animation: none; opacity: 1; } }`)

For a marketing-only entrance sequence with no need for gestures, drags, or layout animations, CSS wins on every dimension. Stellar's choice is correct.

### The 4-second tab auto-cycle — `useEffect` + `setInterval`

```js
const [activeTab, setActiveTab] = useState('analyse');

useEffect(() => {
  const tabs = ['analyse', 'train', 'testing', 'deploy'];
  const interval = setInterval(() => {
    setActiveTab(prev => {
      const i = tabs.indexOf(prev);
      return tabs[(i + 1) % tabs.length];
    });
  }, 4000);
  return () => clearInterval(interval);
}, []);
```

A 4-second cycle through `analyse → train → testing → deploy → analyse`. Total loop duration: 16 seconds. The viewer experiences the entire workflow narrative in *one repeat*, then sees it again if they're still on the page.

**Why 4 seconds per tab?** From the motion foundation: *"Duration: 150–400ms for UI, longer for narrative."* Tab cycles aren't UI transitions in the strict sense — they're *narrative beats*. 4 seconds is the canonical "watch this slide" duration in carousel UX (Apple Keynote default, most slideshow plugins, web banner ad standards). At 4s per beat, the viewer has time to:
1. Read the overlay's headline (~1s)
2. Scan the progress / metrics / checklist (~2s)
3. Register the visual state (~1s)

Faster than 3s feels rushed; slower than 5s feels tedious. 4s is the sweet spot. From a *user-control* standpoint, this is borderline aggressive — the visitor doesn't choose to advance, the page does. **The brief doesn't specify a pause-on-hover or pause-on-focus behavior**, which is a production gap. Accessibility best practice (WCAG 2.1 SC 2.2.2: Pause, Stop, Hide) requires that auto-advancing content over 5 seconds be controllable. At 4s per beat, Stellar arguably squeaks under the threshold, but a 16s loop is well over — production should add a pause control.

### The per-tab overlay crossfade — 0.4s + 0.5s

When the tab changes:
1. The outer wrapper (`.animate-fade-in-overlay`) runs a 0.4s opacity 0 → 1 ease-out
2. The inner card (`.animate-slide-up-overlay`) runs a 0.5s opacity 0 → 1 with a `translate(-50%, -50%)` transform that centers the card

The 100ms offset between outer and inner fade creates a *layered reveal* — the surrounding panel appears first, then the contents settle in. From the motion foundation: *"Tab change — 200–300ms — crossfade is acceptable but slide + fade feels more deliberate."* Stellar's 400ms (outer) + 500ms (inner) is slightly longer than the foundation's recommended range, but appropriate because tab changes here are *self-paced narrative beats*, not user-driven transitions. The longer duration gives the new content time to *announce itself*.

### What's missing

- **No `prefers-reduced-motion` fallback.** All animations should respect the user's OS preference. Production gap.
- **No pause-on-hover or pause-on-focus.** Auto-cycling content needs an opt-out per WCAG 2.2.2.
- **No specified hover states** on the tab buttons themselves (e.g., a hover that highlights an inactive tab to signal interactivity even during auto-cycle). Production gap.
- **The video has no `prefers-reduced-motion` pause.** Same gap as Nexora #40, DesignPro #38, and the rest of the CloudFront-video cohort.

---

## The logo strip — Interscope and Spotify as positioning

`mt-24 flex` with six logos: **INTERSCOPE, SPOTIFY, Nexera, M3, LAURA COLE, vertex**.

Comparison to typical SaaS logo strips:
- **Stripe** shows: Shopify, Amazon, Google, Microsoft — *commerce + tech*
- **Vercel** shows: GitHub, Adobe, Loom, Sonos — *developer tools + brands*
- **Linear** shows: Ramp, Vercel, Cash App, Loom — *startup operators*

Stellar shows: **Interscope (Universal-owned record label), Spotify (streaming), and four others (Nexera, M3, LAURA COLE, vertex) that read as smaller creator-economy brands.** Two of six are music-industry heavyweights. That's a *deliberate cohort statement*: Stellar's intended customer is in music / media / creator-content, not the usual SaaS cohort (devtools, fintech, ops).

**This is unusual in the batch.** Out of 44 prior designs, *none* lead with music-industry logos. Most use either:
- Generic logoipsum placeholders
- Actual SaaS customer logos (Linear, Stripe, etc.)
- Y Combinator / dev-tools logos
- Vague enterprise brands

Stellar leading with Interscope + Spotify is **the strongest customer-cohort signal in the batch**. It implies the demo workflow (Analyse → Train → Testing → Deploy) might map to AI-music-tooling specifically: analysing tracks, training generative-audio models, testing output, deploying to streaming. The product is plausibly an *AI music workspace* — though the brief doesn't say so explicitly. The logos do the positioning the copy doesn't.

**The mixed-typography logos:**
- INTERSCOPE — all-caps bold sans (real Interscope wordmark)
- SPOTIFY — all-caps with logotype curl on the 'i' (real Spotify wordmark)
- Nexera — sentence-case sans (likely with a dot-grid mark to the left)
- M3 — serif italic (a *very* distinctive type signature; M3 may be Lenovo's brand or a fictional)
- LAURA COLE — all-caps with an LC circle monogram
- vertex — lowercase with dot marks (likely a wordmark with circular dots replacing letters)

The variety of logo treatments (all-caps bold, all-caps with logotype, sentence-case, serif italic, monogram-plus-name, dot-decorated lowercase) is *deliberate visual diversity* — the strip avoids the "all logos look the same" homogeneity that makes generic SaaS logo walls feel like stock graphics. From the layout foundation: *"Logos — social proof (small, gray, not distracting)."* Stellar's logos are sized to be small but their *typographic variety* keeps the strip from reading as bland filler.

---

## Interaction patterns

**Nav links with `hover:text-black`.** Default state `text-gray-700`, hover state `text-black`. Tailwind default transition (150ms). Standard nav-hover pattern — *darken to indicate engagement* without changing the visual hierarchy. From the motion foundation: *"Hover: 120–200ms duration."* 150ms is in range.

**CTAs with `hover:bg-gray-800`.** Both the nav CTA ("Get started free") and the hero CTA ("Begin Free Trial") use `bg-black` with `hover:bg-gray-800` — a *subtle darken-on-hover* that says "you're touching this." The choice of `gray-800` (not pure black → pure white inversion, not adding a shadow) is *quiet*. The button doesn't dramatize the hover; it just acknowledges it. From the motion foundation: *"Properties: subtle scale (1.0 → 1.02), color shift, shadow lift, or background tint."* Stellar uses *background tint*, the most restrained option.

**The tab bar's tap behavior is unspecified.** During the 4-second auto-cycle, what happens if a user *clicks* a tab? Options:
- (a) Reset the cycle — the clicked tab becomes active and the 4-second timer restarts
- (b) Pause the cycle — the clicked tab becomes active and auto-cycle stops permanently
- (c) Ignore the click — auto-cycle continues
- (d) Pause-while-hovered, resume-on-leave — sophisticated but expected on accessible auto-carousels

Production should pick (b) or (d). Option (a) is annoying because users can't *escape* the auto-cycle — they have to wait 4 seconds for any state they want to inspect. Option (c) is broken. Option (b) is the simplest acceptable; (d) is the best.

**The overlay cards inside the video container have no specified interactions.** The wizard checklist, the training metrics, the test results, the deploy checklist — none of them are interactive in the brief. They're *visual mockups*, like Nexora #40's dashboard preview. Production should apply `pointer-events-none` to prevent users from clicking, e.g., the "Deploy Now" button and getting no response (which would read as broken).

**Reduced motion.** Not specified. Production needs:
```css
@media (prefers-reduced-motion: reduce) {
  .animate-fade-in-up,
  .animate-fade-in-overlay,
  .animate-slide-up-overlay {
    animation: none;
    opacity: 1;
  }
  /* And: pause the auto-cycle */
  /* useReducedMotion() check on the setInterval */
}
```

**Focus states.** Not specified. The nav links and CTAs need `:focus-visible` outlines that meet 3:1 contrast — likely a thin gray-300 or black focus ring. Standard Tailwind would apply `focus-visible:ring-2 focus-visible:ring-black focus-visible:ring-offset-2` or similar.

---

## IA & copy

**Above-the-fold structure:**

1. **Brand identity** — Star icon + "Stellar.ai" wordmark, upper-left
2. **Navigation** — Solutions ▾ / For Teams ▾ / About Us / Learn Hub (4 destinations)
3. **Secondary nav** — Login link
4. **Nav CTA** — "Get started free" (black pill)
5. **Trust signal** — Reviews badge ("4.9 from 18.3K+ users")
6. **Promise** — Headline ("Work Smarter. Move Faster. // AI Powers You Up.")
7. **Value clarification** — Subhead (automation + tools + benefits)
8. **Primary conversion** — CTA ("Begin Free Trial")
9. **Demo navigator** — Tab bar (Analyse / Train / Testing / Deploy)
10. **Self-playing demo** — Video container with conditional overlays
11. **Customer proof** — Logo strip (Interscope / Spotify / 4 others)

That's 11 zones in one viewport-and-a-bit. The IA covers the entire AIDA funnel — Attention (badge + headline) → Interest (subhead + auto-cycling tour) → Desire (logo strip showing peers) → Action (two CTAs in the hero, one in the nav).

**The nav scope (4 items + login + CTA) is *medium-small* for SaaS.** Compare:
- Nexora #40 had 4 items (Home, Pricing, About, Contact) — small
- Stripe has 6+ via mega menu — large
- Linear has 4 hover-menus — medium

Stellar's 4 items with two using `ChevronDown` (Solutions, For Teams — meaning they expand into submenus) implies a *hub-and-spoke IA*: two main product areas (Solutions for individual products, For Teams for B2B) and two informational sections (About, Learn Hub). The submenu pattern lets the company scale the product line without expanding the visible nav width.

**Copy voice — confident, brief, parallel-structured.**

- **Headline:** "Work Smarter. Move Faster. AI Powers You Up." — Three short imperative sentences, each 3-4 words. Parallel structure (verb-comparative or verb-noun-verb). The first two are *user-benefits* (the user works smarter, moves faster); the third is *product-claim* (the AI does the powering). The pivot from user to product on line 2 is what the gradient text emphasizes — the gradient signifies "this is the AI's voice now."

- **Subhead:** "Intelligent automation syncs with the tools you love to streamline tasks, boost output, and save time." — 16 words, three benefit verbs (streamline / boost / save). The phrase *"tools you love"* is doing trust work — it tells the reader Stellar integrates with existing workflows rather than replacing them. *"Intelligent automation"* is the category label.

- **CTA:** "Begin Free Trial" — Two-word verb-noun. *"Begin"* is slightly more elevated than the common *"Start"*; *"Free Trial"* commits to a freemium GTM (try before you buy, no demo required). Compare to Nexora #40's "Book a demo" (sales-led GTM). Stellar's "Begin Free Trial" implies self-serve product-led growth.

- **Nav CTA:** "Get started free" — Echoes the hero CTA but in lowercase + sentence-case. Three words. Consistent message (free + self-serve), differentiated tone (the nav is conversational; the hero is decisive).

**Voice consistency.** The page voice is **confidently understated**. No exclamation marks, no emoji, no sparkles. The reviews badge gives a number; the logos give brand names; the headline gives a promise; the demo *shows* the product. Nothing is overstated, nothing is hyped. The voice belongs in the same family as Family.co, Plain.com, and Anthropic — *quiet confidence*.

---

## Tech signals

**React + Tailwind + Lucide + custom CSS.** The minimal modern stack. No Framer Motion, no shadcn/ui (the brief doesn't mention it), no Radix primitives. Pure React state for the auto-cycle, pure Tailwind for layout and color, pure CSS keyframes for the entrance + overlay animations, pure Lucide for icons (Star, ChevronDown, BarChart3, BookOpen, Users, Rocket).

**Inter from Google Fonts via `@import` URL.** From the typography foundation: *"avoid Google Fonts CSS roundtrip — copy the woff2 and serve from same origin."* Same production gap as Nexora #40, Logoipsum #42, and most of the batch. Production should migrate to `next/font/google` for auto-self-hosting.

**The `useState('analyse') + useEffect + setInterval` pattern.** Classic React auto-cycle. Worth noting that this should clean up on unmount (`return () => clearInterval(interval)`) — the brief implies this is handled correctly, but production must verify. Memory leaks from un-cleared intervals are a common React bug.

**Inline `animationDelay` styles.** A small craft signal — the developer chose to apply delays via inline JSX (`style={{ animationDelay: '0.3s' }}`) rather than via Tailwind utility classes or CSS variables. This is *flexible* (delays can be computed from props if needed) but slightly less semantic. Acceptable; a matter of taste.

**Pure-CSS keyframes for animations.** Roughly 100 lines of CSS for three keyframes plus their utility classes. Zero JS animation library. Bundle savings: ~30KB vs Framer Motion. Performance: GPU-composited (transform + opacity only — the motion foundation's exact recommendation). This is the *correct* choice for marketing entrance animations.

**The CloudFront video.** `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260319_165750_358b1e72-c921-48b7-aaac-f200994f32fb.mp4` — same CloudFront origin, same `user_38xzZboKViGWJOttwIXH07lWA1P/` path, and same `hf_` prefix as Nexora #40, DesignPro #38, and Mindloop #26. **At least four designs in the batch share this video infrastructure.** The `user_38xzZ...` user-key is identical across the four — meaning all four were authored from the same generation account, likely the same author or team. The `hf_` prefix consistently indicates a HuggingFace-flavored generation pipeline. The March 2026 generation timestamp (`20260319`) places this in the same vintage as the rest of the batch.

This is the **strongest cross-design tech fingerprint in the batch so far** — same CDN, same user key, same naming convention, same video role (ambient autoplay/loop/muted/`object-cover` background). The motionsites batch is *one author's portfolio* (or one team's template family), not a collection of independent designs.

**No mobile responsive specifics beyond the tab bar's `md:hidden` → `hidden md:flex` switch.** Production needs to verify:
- The headline at `text-6xl` (60px) on mobile fits a 375px viewport (likely yes, with the 2 lines wrapping)
- The 24px-rounded video container scales appropriately on mobile
- The 6 logos in the logo strip wrap to multiple rows on mobile
- The conditional overlays remain readable at 400px tall on mobile

---

## What's reusable

1. **The auto-cycling tab-pill + conditional overlay pattern.** `useState` for active tab + `useEffect` with `setInterval(4000)` to cycle through 4 tabs. Each tab's overlay is a separate React component conditionally rendered on the active value. Reusable for any feature-tour hero where the product has multiple phases or modes. Better than a static screenshot, lighter than an interactive prototype.

2. **Per-tab semantic accent colors as workflow narrative.** Purple → orange → green → neutral mapped to phase-states (setup / active / complete / decision). Reusable for any multi-step product where each step has a different *emotional* tone. The colors aren't brand; they're *phase markers*. Pair with progress bars that match.

3. **Pure-CSS staggered entrance with inline `animationDelay`.** `style={{ animationDelay: '0.Xs', opacity: 0 }}` + `.animate-fade-in-up` keyframe (0.6s ease-out forwards). 100ms stagger across 8 elements. Zero JS, GPU-composited, ~50 bytes per element. Reusable across any marketing entrance choreography.

4. **Horizontal black-to-gray gradient text on one headline line.** `bg-gradient-to-r from-black via-gray-500 to-gray-400 bg-clip-text text-transparent`. A monochrome gradient that adds visual interest without breaking grayscale discipline. Reusable for any "trailing into the future" or "fading distance" headline word/line where you want kinetic-style emphasis without leaving the palette.

5. **Monochrome-plus-conditional-accent palette structure.** Brand is pure black + white + gray ramp. Accents live *inside the product surface* (overlays, charts, status indicators), not on the brand chrome. The brand is *the discipline of not coloring*. Reusable for any product where the workflow has its own color-meanings (CI/CD, ML training, financial states, healthcare phases).

6. **"4.9 from 18.3K+ users" specific-number reviews badge.** Specificity > roundness. 18.3K reads as real data; "20K+" reads as marketing. The bordered-square-with-Star icon primitive (`w-6 h-6 border border-gray-300 rounded`) is a reusable micro-icon container — drop a star, a check, a number inside for instant trust-signal badges.

7. **The 2×2 mobile / horizontal-with-dividers desktop tab pattern.** Mobile: `grid grid-cols-2 gap-1`. Desktop: `flex` with `w-px h-5 bg-gray-300` vertical dividers. Reusable for any multi-tab UI that needs to gracefully collapse on mobile. The vertical-divider hairline is a *hairline-as-fingerprint* detail.

8. **The 0.4s outer fade + 0.5s inner slide overlay transition.** Wrap an overlay in two animation layers: outer wrapper at `animate-fade-in-overlay` (opacity 0→1, 0.4s) + inner card at `animate-slide-up-overlay` (opacity 0→1 with transform, 0.5s). The 100ms offset creates a layered reveal. Reusable for any modal-like transition where the surrounding panel should appear before the contents.

9. **The CloudFront-hosted ambient autoplay-loop-muted video for hero background.** `d8j0ntlcm91z4.cloudfront.net/.../hf_*.mp4`, autoplay, loop, muted, playsInline, `w-full h-full object-cover`. The motionsites batch's signature backdrop pattern. Reusable for any hero that wants ambient motion without committing to a specific brand video.

10. **The 80px / 400-weight / `tracking-tight` / `leading-[1.1]` Inter headline at `text-6xl md:text-7xl lg:text-[80px]`.** A soft-confident display setup that contrasts with the more aggressive Bold + tight tracking used elsewhere in the batch (Logoipsum #42, Aethera #04). Reusable for any brand whose voice is *quietly confident* rather than *visually loud*.

11. **Music-industry logo strip as positioning move.** Interscope + Spotify + 4 smaller creator-economy brands. Instead of generic SaaS logos, choose logos from your *actual* target cohort. Reusable for any vertical-specific SaaS — show your customer cohort, not the universal SaaS pantheon.

12. **The 4-second narrative-beat duration for auto-cycling tours.** Faster than 3s feels rushed; slower than 5s feels tedious. 4s lets viewers read + scan + register each beat. Add pause-on-hover for accessibility. Reusable across any auto-advancing carousel, feature tour, or testimonial rotator.

---

## What's NOT working

- **No `prefers-reduced-motion` handling on the entrance animations *or* the auto-cycle.** Vestibular-sensitive users get the same staggered fade-up and the same 4-second tab cycling. Production must add a media query that disables `.animate-fade-in-up` and clears the `setInterval` when reduced-motion is preferred.

- **No pause-on-hover / pause-on-focus on the auto-cycling tab bar.** WCAG 2.2.2 requires users to be able to pause auto-advancing content over 5 seconds. The 16-second full loop is well over the threshold. Production must add a pause mechanism (hover-pause is standard).

- **The tab-click behavior is unspecified.** If a user clicks a tab during auto-cycle, does it (a) reset the timer, (b) pause auto-cycle permanently, (c) get ignored? Production should pick (b) or (d) — letting users *escape* the auto-cycle once they engage.

- **The conditional overlays' `pointer-events-none` is not specified.** The overlay mockups contain a "Deploy Now" button that, if clicked, would do nothing. Without `pointer-events-none`, users will try to click and get a dead response. Apply `select-none pointer-events-none` to all four overlays (same pattern as Nexora #40's dashboard).

- **The headline weight 400 + `tracking-tight` is *under-tightened* per the typography foundation's curve.** At 80px, the foundation calls for ~-0.045em; Tailwind's `tracking-tight` is -0.025em. The choice is defensible (weight 400 + open spacing reads soft-confident), but production might experiment with `tracking-[-0.04em]` to see if a slightly tighter version still preserves the soft tone while gaining the foundation's recommended density.

- **No focus-visible styles specified.** The nav links, the CTAs, the tab buttons, the action chips inside the overlays — none of them have explicit focus styles. Production needs to apply `:focus-visible` rings throughout, meeting 3:1 contrast against white and gray-100 backgrounds.

- **The video has no `prefers-reduced-motion` pause.** Same gap as all other CloudFront-video designs in the batch (Nexora, Mindloop, DesignPro). Production should pause the video when reduced-motion is preferred — ideally falling back to a still poster frame.

- **The Google Fonts CSS roundtrip.** Inter loads via `@import url('https://fonts.googleapis.com/...')`. Production should migrate to `next/font/google` (auto-self-hosts) or manually copy the woff2 files.

- **The overlay-render-on-tab-change has no `key` prop specified.** React's reconciler will reuse the same DOM nodes across overlay swaps unless each overlay gets a unique `key` (e.g., `key={activeTab}`). Without a key change, the `.animate-slide-up-overlay` animation won't replay on each tab change — the overlay will just swap content silently. Production must add `key={activeTab}` to the overlay's root element.

- **The conditional overlay content is *very high information density* for a 4-second beat.** Each overlay shows a headline + 4 list items + a progress indicator + sometimes a button. Reading all that in 4 seconds is tight. Some viewers will miss content. Defensible if the loop runs multiple times (you catch what you missed on the next loop), but a more readable design might split each phase into a *single key visual* instead of a mini-mockup.

- **No mobile-specific overlay sizing.** At 400px container height on mobile, the overlay cards may overflow or get cropped. Brief doesn't specify mobile layouts for the overlay contents. Production needs to design each overlay's mobile variant.

- **The logo strip's 6 logos may not all render cleanly on a 375px mobile viewport.** Brief shows `mt-24 flex` with no wrap specifier. At 6 logos in a row on mobile, the strip will either horizontal-scroll or compress logos beyond readability. Production needs to add `flex-wrap` and probably split into a 2- or 3-column grid on mobile.

- **The "M3" and "vertex" logos may be trademark-adjacent.** M3 in serif italic is *very close* to Mazda's M3 / BMW's M3 / Apple's M3 chip. Vertex with dots is a real company. Production should verify these are either authentic customer logos or fully fictional brand designs that don't infringe.

- **The auto-cycle interrupts the user's reading.** A visitor partway through reading the Train overlay's metrics may have the tab change to Testing before they're done. Without pause-on-hover, this is frustrating. The pattern works best when the visitor watches *passively* (e.g., scrolling past); it works worst when the visitor stops to *engage*. Production needs to detect engagement (hover, focus, scroll-into-view dwell) and pause accordingly.

- **No keyboard navigation specified for the tab bar.** Standard tab-bar UX uses arrow keys to navigate between tabs (per WAI-ARIA Authoring Practices). Brief doesn't specify keyboard handling. Production needs Arrow Left/Right to cycle tabs and Enter/Space to activate.

---

## Steal-list

1. **Auto-cycling 4-tab UI with `useState('analyse') + setInterval(4000)`.** The signature move. Add `key={activeTab}` to overlay root so animations replay. Add pause-on-hover for accessibility.
2. **4 distinct mini-mockup overlays per tab** — wizard with progress bar, training metrics panel, test-suite-passed panel, deploy checklist. Each is a teaching surface for one product phase.
3. **Per-tab semantic accent colors** — purple (Analyse 25%) → orange (Train 67%) → green (Testing 127/127) → neutral (Deploy). Phase-state palette mapped onto workflow steps.
4. **Horizontal black-to-gray gradient text** on a single headline line — `bg-gradient-to-r from-black via-gray-500 to-gray-400 bg-clip-text text-transparent`. Monochrome gradient as restrained ornament.
5. **`text-6xl md:text-7xl lg:text-[80px] font-normal leading-[1.1] tracking-tight`** — the soft-confident Inter display setup.
6. **"4.9 rating from 18.3K+ users"** specific-number reviews badge with a bordered-square Star icon container.
7. **Pure-CSS staggered entrance** with `.animate-fade-in-up` keyframe + inline `style={{ animationDelay: '0.Xs', opacity: 0 }}` — no Framer Motion, GPU-composited, zero bundle cost.
8. **Two-layer overlay transition:** 0.4s `animate-fade-in-overlay` (outer opacity) + 0.5s `animate-slide-up-overlay` (inner transform). Layered reveal.
9. **2×2 mobile / horizontal-with-dividers desktop tab pattern** with `w-px h-5 bg-gray-300` vertical hairlines between desktop tabs.
10. **Music-industry logo strip:** Interscope + Spotify + 4 smaller brands. Industry-specific positioning via logo selection.
11. **Monochrome-plus-conditional-accent brand structure** — brand is grayscale, color lives in the product overlays as phase markers, never on the brand chrome.
12. **CloudFront ambient video** behind a `rounded-3xl overflow-hidden` container, `autoPlay loop muted playsInline object-cover`. Same provider as Nexora #40, Mindloop #26, DesignPro #38 (motionsites batch).
13. **The `rounded-lg p-1 bg-gray-100` tab-pill container** with active state `bg-white text-black shadow-sm`. The canonical iOS-style segmented control rendered in Tailwind.

---

## Open questions

1. **What happens when a user clicks a tab during auto-cycle?** Reset, pause permanently, ignore, or pause-while-hovering? Production needs to pick a behavior — option (b) or (d) is recommended.

2. **What are the actual 4 wizard steps in the Analyse overlay?** Brief says "4 steps" but doesn't enumerate them. Production needs the exact step labels.

3. **What are the 4 training metrics in the Train overlay?** Loss / Accuracy / Epochs / Validation is the standard ML quad — but Stellar's product might use different terminology. Brief doesn't specify.

4. **What are the 127 tests testing?** "127/127 passing" is great optics, but what *kind* of tests? Unit / integration / end-to-end / model-eval / output-quality? The specificity of "127" suggests production code, but the framing is vague.

5. **What are the 4 deploy checklist items?** Build / Security scan / Smoke test / Live is plausible, but production needs the actual labels.

6. **Is Stellar.ai an AI-music workspace?** The Interscope + Spotify logos imply yes, but the headline ("Work Smarter. Move Faster. AI Powers You Up.") and subhead ("intelligent automation syncs with the tools you love") are *generic* SaaS copy that could apply to any vertical. The logos do positioning work the copy doesn't. Is the music-industry framing intentional, or are the logos placeholder?

7. **What's the background CloudFront video showing?** Generic ambient motion, or product-related visuals? The brief specifies the file URL but not the content. The motionsites batch's videos have generally been *abstract ambient motion* (gradient flows, lens flares, soft particles) — Stellar's likely follows.

8. **What's the "Solutions" and "For Teams" submenu content?** Both nav items have `ChevronDown` — implying dropdowns. Brief doesn't specify the dropdown contents.

9. **What's the loop duration after the first full cycle?** Does the auto-cycle continue forever as long as the page is open? Stop after N loops? Reset on scroll-away? Production decision.

10. **How does the auto-cycle interact with `prefers-reduced-motion`?** Should it (a) disable entirely (no auto-advancement), (b) advance much slower (e.g., 20 seconds per tab), or (c) advance only on explicit user action? Production needs to decide.

11. **Mobile responsive specifics for the overlays.** The brief specifies `h-[400px] md:h-[500px]` on the video container but doesn't specify how the overlay contents adapt. Production needs explicit mobile overlay designs.

12. **The pricing model.** "Begin Free Trial" CTA implies freemium-with-trial-period. But the freemium meter shown in Logoipsum #42 (`60/450 credits`) is *not* present here. Is Stellar trial-based (14/30 days then convert), credits-based, or seat-based? Brief doesn't say.
