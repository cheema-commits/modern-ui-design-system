# Aurora Sign Up — Design Extraction
**Source:** User paste, batch 1, item 28 of 56
**Captured:** 2026-05-29
**Category:** Two-column auth UI (sign up)
**One-line essence:** Asymmetric video-led sign up where the hero outweighs the form.

## First impression

This is the first authentication UI in a batch otherwise dominated by marketing landings, and the shift in context is immediately legible. The screen reads as one rounded video pane on the left and one quiet form on the right, sharing a `bg-black` shell with `p-2` (mobile) and `lg:p-4` padding. Because the outer container clips to `rounded-3xl` only on the left pane, the page reads as a card-on-canvas composition rather than a flat split — the form lives in the negative space around the video card. The first detail that lands is the asymmetry: `w-[52%]` for video, `flex-1` (≈48%) for form. The video is wider than the form, which inverts the usual auth hierarchy where the form is the protagonist. The second detail is the brief's CRITICAL note — *do NOT add any dark overlay, gradient, or tint mask over the video*. Combined with the heavy `pb-32 px-12` content padding inside the hero, this is a confident declaration that the video can carry contrast on its own, and the text just has to find a quiet corner. The third detail is the three-step onboarding indicator floating on the hero pane — not on the form, which is unusual. Reassurance is being delivered alongside brand, not alongside the action. The net read is "premium SaaS that's secure but doesn't apologize for its motion."

## Layout & composition

The shell is `flex min-h-screen w-full` with a hard pivot at `lg`: below lg the left pane is hidden entirely (`hidden lg:flex`), and on lg the page locks into `lg:h-screen lg:overflow-hidden`. This is a 100vh design on desktop — no body scroll, the form's interior scrolls if it overflows (`overflow-y-auto lg:overflow-hidden` on the right pane is a clever inversion: scroll allowed on small screens, locked on desktop). The 52/48 ratio is the signature decision. Standard split heroes are 50/50 (boring) or 40/60 with form dominant; 52/48 with hero dominant is a deliberate weight shift, and at typical desktop widths the extra 4% reads as "the video is the brand statement, the form is the price of admission."

The hero column uses `justify-end pb-32 px-12` — content is bottom-aligned with a deep `8rem` bottom pad. This leaves the top ~60% of the video pane unobstructed for whatever the aurora footage shows, while content nestles in a calm zone at the bottom. The inner content container is `w-full max-w-xs space-y-8` (20rem max width). On a wide hero pane that's intentionally narrow — content occupies maybe a third of the pane width, so the video feels even more like the protagonist.

The right column is `py-12 lg:py-6 px-4 sm:px-12 lg:px-16 xl:px-24` — vertical padding tightens at desktop (the column is fixed height), horizontal padding ramps up at each breakpoint. The form's max-width is `max-w-xl` (36rem). The vertical rhythm uses fluid `space-y-8 lg:space-y-6 sm:space-y-10` — explicit acknowledgement that sections need different breathing per breakpoint, with desktop tightest because of the height constraint.

The social row is `grid grid-cols-2 gap-4`, and the name row is also a 2-column grid. Email and password are full-width. This is a textbook auth-grid: two halves above the divider, two halves below, then descending stack. The 8pt grid is honored throughout (gap-4, space-y-8, h-11 inputs, h-14 submit, rounded-xl, py-12).

## Typography

Single typeface: **Inter** at weights 300/400/500/600/700. Loaded from Google Fonts, applied to `body` via Tailwind `--font-sans` token. No display serif, no mono accent — restraint that matches the functional task. The brief never reaches for weight 700 in actual usage; the heaviest applied weight is `font-semibold` (600) on the submit button.

The hero stack is three sizes: `text-xl font-semibold tracking-tight` for "Aurora" wordmark, `text-4xl font-medium tracking-tight whitespace-nowrap` for "Join Aurora", and `text-sm leading-relaxed` (at `text-white/60`) for the description. The `whitespace-nowrap` on the H1 is a quiet but important call — at `max-w-xs` the heading would naturally wrap to two lines, and the designer chose to let it bleed if needed rather than break. This is editorial confidence.

The form mirror is `text-3xl font-medium tracking-tight` for "Create New Profile" — one step smaller than the hero H1, which intentionally subordinates the form's voice to the hero's. Subtitle is `text-sm` at `text-white/40` (vs `text-white/60` on the hero) — the form's secondary text is *quieter* than the hero's, again pushing weight toward the video pane.

Caps treatment: the "Or" divider uses `text-xs font-medium uppercase tracking-widest` — classic caps-with-letterspacing as a small-caps substitute. This is the only all-caps moment, and it earns its weight by being the only one.

Tracking is `tracking-tight` everywhere display sizes appear and unadjusted (`tracking-normal`) on body. No font-feature-settings called out — Inter's defaults handle figure spacing fine here.

## Color

Two near-blacks, two near-whites, no chroma. That's the whole system.

| Token | Value | Use |
|---|---|---|
| `bg-black` | `#000` | page and divider seamlines |
| `--color-brand-gray` | `#1A1A1A` | input fields, inactive step cards |
| `text-white` | `#fff` | display headings, primary text |
| `text-white/60` | rgba 60% | hero secondary text |
| `text-white/40` | rgba 40% | form subtitle, "Or" divider, inactive step number |
| `text-white/20` | rgba 20% | input placeholder |
| `text-white/10` | rgba 10% | inactive step number bg, social button border |
| `border-white/10` | rgba 10% | divider line, social button border |
| `selection:bg-white/30` | rgba 30% | text selection (custom!) |

The `#1A1A1A` brand-gray is the design's single non-trivial color choice. On `#000`, this gray is ~10% lighter perceptually — just enough that inputs read as recessed surfaces but don't pop forward as cards. The hierarchy inverts the typical "card on canvas" — here the canvas is darker than the card. This is a subtle inversion that makes the form feel embedded in the page rather than floating above it. The same gray serves double duty as inactive-step background, which means the inactive step states feel kin to the form inputs — a visual rhyme.

The white alphas (`/60`, `/40`, `/20`, `/10`) form a 4-step opacity ramp that does all the hierarchy work text-color usually requires. Color isn't carrying meaning here; opacity is. This is post-Linear discipline.

The selection style is a small detail with outsized polish payoff. `selection:bg-white/30` overrides browser default (usually electric blue or system accent) with a neutral white wash. Anyone who highlights text gets a flash of the brand's restraint.

## Motion

Two motion vocabularies are in play.

**Hero stagger:** the hero content container uses Motion's `staggerChildren: 0.15` with `delayChildren: 0.2`. Every child (`motion.div` for wordmark, headings, each StepItem) transitions `opacity: 0 → 1` and `y: 10 → 0` over `duration: 0.5`. The cascade is 0.2s wait, then each piece 0.15s after the prior. With ~6 children (wordmark, heading, description, three steps), the full reveal takes about 1.1s — long enough to feel deliberate, short enough not to delay interaction (the form is interactable independently).

**Form fade:** the right column wraps in a single `motion.div` with `opacity: 0 → 1`, `duration: 0.8`, `ease: "easeOut"`. No stagger, no slide — the form just appears as a unit. This asymmetric motion treatment matches the asymmetric weight: the hero gets the choreographed reveal, the form gets the soft entrance. A user trying to sign up doesn't wait for staggered form fields to populate.

The submit button gets `active:scale-[0.98]` — tap-press feedback, ~2% scale-down. No explicit Motion config on hover (`hover:bg-white/90` is CSS only). This is the right call: the button is the only spring-feel surface, and CSS transitions handle hover/focus cleanly.

The body has `transition-all duration-500` on the outer `<main>`. This is unusual — transitioning the root container suggests the layout itself responds to theme or breakpoint changes smoothly. It's belt-and-suspenders for the `lg:` pivot, ensuring the padding shift from `p-2` to `lg:p-4` interpolates rather than snapping.

No `prefers-reduced-motion` fallback is called out in the brief. This is a gap — the staggered hero reveal should respect the user preference.

## Interaction patterns

- **Password reveal toggle** — `lucide-react` `Eye` icon absolutely positioned right inside the password input. Conventional, well-executed. No mention of `EyeOff` for the toggled state, which the implementation should add.
- **Social auth before email** — Google + Github above the divider, native form below. Reduces friction for the ~40% who'd rather not type.
- **Inputs use `focus:ring-2 focus:ring-white/20`** — a subtle 2px white ring at 20% opacity on focus. Visible enough to read state, restrained enough to not glow.
- **Submit button** — `w-full h-14 bg-white text-black font-semibold rounded-xl hover:bg-white/90 active:scale-[0.98]`. Pure-white CTA on the black-and-near-black field is the loudest contrast on the page. The button *is* the brand color.
- **Step indicator** — purely visual at this stage. No mention of progression beyond visual state. In a real flow these would become anchors or progress markers between routes.
- **Footer link** — "Member of the team? Log in" — a single text link, not a button. Correct hierarchy: the action is up top, this is a fallback.

## Information architecture

The hero teaches the user the journey ("Follow these 3 quick phases to activate your space.") and shows the map (three step cards). The form executes step 1 only. This means a user dropping in cold gets two pieces of context for free: *what's coming next* and *where they are now*. Most sign-up forms communicate neither — they just present fields and hope.

Step copy is task-framed, not field-framed:
1. "Register your identity" (active)
2. "Configure your studio"
3. "Finalize your profile"

"Studio" is a brand-specific term (Aurora is presumably a creative tool). Step 1's name "Register your identity" is broader than just "make an account" — it signals that what comes next is about who you are, not just credentials. Smart positioning.

Form field IA:
1. First Name + Last Name (2-col)
2. Email
3. Password (with helper "Requires at least 8 symbols.")
4. Submit
5. Log-in link

No phone, no role, no marketing checkbox. Minimum viable account.

## Copy & voice

Pithy and second-person throughout. No marketing fluff.

- "Join Aurora" — verb-first, two words, unhedged
- "Follow these 3 quick phases to activate your space." — uses "phases" not "steps" (phases sound more substantive), "activate your space" sounds like territory not chore
- "Create New Profile" — title case, neutral
- "Input your basic details to begin the journey." — "input" reads slightly tech-stiff but matches the form context; "begin the journey" is on-brand for the activation framing
- "Requires at least 8 symbols." — "symbols" rather than "characters" — slightly off-convention, possibly translation seam, possibly deliberate
- "Member of the team? Log in" — frames the alternate path as belonging rather than returning, in keeping with the "studio" vocabulary

Voice is confident, slightly designed (the unusual word choices feel curated), never apologetic. No "Don't worry, we won't spam you." No "By signing up you agree to..." (the legal copy isn't specced — gap).

## Tech signals

- **Tailwind v4** with `@theme` token syntax (same as NHM #13, RIVR #24 — a v4 cluster across this batch)
- **React with `motion/react`** (the rebranded Framer Motion package, post-2024 rename)
- **`lucide-react`** for icons — `Circle`, `Chrome`, `Github`, `Eye`
- **CloudFront-hosted MP4 video** at `d8j0ntlcm91z4.cloudfront.net` — confirms the motionsites generation pipeline
- **Single-file architecture** — `App.tsx` and `index.css` only. `export default function App()` at the top
- **No `next/image`, no `next/font`** — Google Fonts via `<link>` import, no Next.js
- **No form library** — vanilla controlled inputs; no react-hook-form or formik
- **No validation library** — the helper text is the only validation surface specced

This is a deliberately small stack — auth UI that could drop into any React shell.

## What's reusable

Three components are extracted at the bottom of the file, and each is the right size:

1. **`<StepItem>`** — `{number, text, active?}`. Active state: `bg-white text-black border border-white` with `bg-black text-white` number circle. Inactive: `bg-brand-gray text-white border-none` with `bg-white/10 text-white/40` number circle. The inversion (active = white card with black circle; inactive = gray card with faint circle) reads correctly at a glance — your eye finds the active step in <200ms.
2. **`<SocialButton>`** — `{icon, label}`. `bg-black border border-white/10 rounded-xl hover:bg-white/5`. A 2.5% white tint on hover (`white/5`) is the kind of low-touch hover that whispers "you can click this" without shouting. The `Chrome` icon as proxy for Google identity is the clever workaround for Lucide's lack of a Google glyph — it's the brand-adjacent move that actually works because Chrome is Google's visual identity in most users' minds.
3. **`<InputGroup>`** — `{label, placeholder, type}`. Label is `text-sm font-medium text-white`. Input is `bg-brand-gray border-none rounded-xl h-11 px-4 text-white placeholder:text-white/20 focus:ring-2 focus:ring-white/20`. `border-none` is the key tell — no border on the input means the gray fill *is* the affordance, no outline competing with the focus ring.

All three primitives generalize cleanly. StepItem is reusable for any onboarding indicator. SocialButton is the OAuth row standard. InputGroup is the form atom for any future field.

The asymmetric 52/48 split with the rounded video pane is itself a reusable shell pattern for auth, settings, even product hero sections.

## What's NOT working

- **`whitespace-nowrap` on "Join Aurora"** combined with `max-w-xs` (20rem) container is fine for "Join Aurora" specifically (~12ch), but the rule is brittle — any localization or brand change to longer text would clip.
- **No reduced-motion handling** for the staggered hero reveal. WCAG and modern hygiene require it.
- **No `EyeOff` state** specced for the password toggle. The brief asks for the toggle but doesn't describe the toggled state.
- **No legal copy** above or below the submit button. Real sign-ups need TOS/privacy links.
- **"Symbols" instead of "characters"** in password helper — minor copy seam.
- **No error states** specced for inputs. Real form needs invalid-email, password-too-short, account-already-exists, etc.
- **Hero hidden below `lg`** — mobile/tablet users lose the entire brand story including the step indicator. The step indicator should probably condense to a compact horizontal version on mobile, not vanish.
- **`overflow-hidden` on lg** means a form longer than the viewport gets cut off — only OK because the form is short. Brittle if extended.
- **No loading state** specced for the submit button (spinner, "Creating account…", disabled). Critical for real auth.
- **`focus:ring-2 ring-white/20`** is 20% white on a dark gray field — APCA Lc likely below 60. Accessible enough for *visual* feedback but not strong enough for low-vision users; bumping to `/40` would help without breaking the aesthetic.

## Steal-list

1. **Asymmetric 52/48 split with the larger side being the visual/brand pane.** Inverts the usual auth weighting and feels confident. Apply anywhere the conversion task isn't the only payoff for visiting (early-funnel sign-up, paid trial start, account upgrades).
2. **Onboarding step indicator on the hero pane, not the form.** Decouples "what's coming" from "what you're doing now." Reduces form cognitive load while keeping orientation.
3. **No video overlay; let footage carry contrast.** Trust the asset. If your text legibility fails, that's a contrast problem to solve with text placement and weight, not a tint mask. (Caveat: works when you control the video and can guarantee a dark zone.)
4. **`#1A1A1A` inputs on `#000` background.** The "two near-blacks" technique. Inputs feel embedded, not floating. Removes the popout effect of border-card-on-canvas auth forms.
5. **Single `text-white/X` opacity ramp** doing all hierarchy work. `/100, /60, /40, /20, /10` — five steps, no color tokens needed. Pairs perfectly with a single neutral background.
6. **`selection:bg-white/30`** as a custom selection color. Tiny detail, huge polish signal.
7. **Asymmetric motion treatment between panes** (staggered hero, soft single fade form). Mirrors the asymmetric weight.
8. **Three reusable primitives for auth** — StepItem, SocialButton, InputGroup. Reach for these by name in any future auth or settings flow.
9. **Chrome icon as proxy for Google identity** when icon library lacks the brand glyph. Better than skipping social or building a custom SVG.
10. **`border-none` on inputs with fill as the only affordance.** Cleaner than dual-treatment (fill + border) and lets the focus ring be the only outline that matters.
11. **`active:scale-[0.98]`** on the submit button — 2% press feedback, CSS only, no spring lib needed.
12. **`whitespace-nowrap` on display headings inside narrow containers** — editorial confidence over reflow politeness, when you control the copy.

## Open questions

- Does the video have a captioned dark zone in the bottom-left where text lives, or is the contrast purely a coincidence of the aurora aesthetic? If the latter, this pattern doesn't generalize to user-supplied media.
- What's the loading-state design when "Create Account" is clicked — disabled white button with spinner, or some other treatment?
- Does step 2 ("Configure your studio") become active after submit on the same page, or does the user navigate to a new route?
- Are there validation states for inputs (invalid border color, error message position, success checkmark)?
- Is the mobile experience just the form alone, or does the hero condense into a compact header with the step indicator above the form?
- How is the focus-management handled for keyboard users — does focus land on First Name on load, and does Tab order respect the visual reading order?
- Is the `EyeOff` state implied for password reveal? Should it animate the icon swap?
- Are TOS / privacy / marketing-opt-in checkboxes legally required, and where do they land in this layout without breaking the rhythm?

---
*Analyzer: design-analyzer (max-depth)*
