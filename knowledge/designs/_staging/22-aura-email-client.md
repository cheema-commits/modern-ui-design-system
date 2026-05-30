# Design #22 — Aura (AI-native Email Client)

**Source:** User paste, batch 1, item 23 of 56 (originally numbered #23)

---

Build a premium, AI-native email client landing page called "Aura" using **React 18 + TypeScript + Vite + Tailwind CSS + motion/react (framer motion) + lucide-react**. The aesthetic is dark (bg `#0c0c0c`), cinematic, glassy, with a looping fullscreen background video, a shiny gradient headline, a macOS-style menu bar, a realistic inbox mockup, and a custom "liquid-glass" card treatment.

## Stack / setup

- `package.json` dependencies: `react`, `react-dom`, `@supabase/supabase-js`, `motion` (v12+, import from `motion/react`), `lucide-react`
- Tailwind config extends colors with `brand: '#3D81E3'` and fontFamily sans with `['Inter','system-ui','sans-serif']`
- Font: Google Fonts Inter weights 400, 500, 600, 700, 800, 900. Import in `index.css` via `@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');`
- `html,body { font-family: 'Inter', system-ui, sans-serif; -webkit-font-smoothing: antialiased; }`
- Background color base `#0c0c0c`, text white, selection `bg-brand/30`

## Global background video (fixed, behind everything)

Inside the root wrapper (`relative min-h-screen overflow-x-hidden bg-[#0c0c0c] text-white`), render a fixed full-screen video:

```jsx
<div className="fixed inset-0 z-0 pointer-events-none">
  <video autoPlay loop muted playsInline
    className="w-full h-full object-cover pointer-events-none"
    src="https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260508_064122_c4750c0e-7476-4b44-94a2-a85a65c63bf2.mp4" />
</div>
```

Two hidden-on-mobile fixed vertical guide lines at the 36rem container edges:

```jsx
<div className="hidden md:block pointer-events-none fixed inset-y-0 left-1/2 -translate-x-[calc(50%+36rem)] w-px bg-white/10 z-[5]" />
<div className="hidden md:block pointer-events-none fixed inset-y-0 left-1/2 translate-x-[calc(-50%+36rem)] w-px bg-white/10 z-[5]" />
```

## Global SVG noise filters (two, both id `c3-noise`)

- One at root level (subtle grain, multiply blend) for the shiny headline
- One inside the pricing section (fractal noise, overlay blend) for the watermark

Root filter:
```xml
<filter id="c3-noise">
  <feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2" stitchTiles="stitch" />
  <feColorMatrix type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 0.35 0" />
  <feComposite in2="SourceGraphic" operator="in" result="noise" />
  <feBlend in="SourceGraphic" in2="noise" mode="multiply" />
</filter>
```

Pricing filter:
```xml
<filter id="c3-noise">
  <feTurbulence type="fractalNoise" baseFrequency="0.5" numOctaves="2" stitchTiles="stitch" />
  <feComponentTransfer><feFuncA type="linear" slope="0.075" /></feComponentTransfer>
  <feComposite in2="SourceGraphic" operator="in" result="noise" />
  <feBlend in="SourceGraphic" in2="noise" mode="overlay" />
</filter>
```

## Shared primitives

- **AppleLogo** — inline SVG Apple mark, viewBox `0 0 384 512`, `fill="currentColor"`, default `w-4 h-4`. (full path provided)
- **LogoMark** — abstract 4-quadrant curve mark, viewBox `0 0 256 256`, default `w-8 h-8`, white fill. (full path provided)
- **AppleButton** — rounded-full white pill, Apple logo + "Download Aura" label + ChevronRight. Chevron translates `+1px` on group hover. Classes: `group inline-flex items-center justify-center gap-2 rounded-full bg-white text-black font-medium text-sm px-5 py-3 transition-all hover:bg-white/90 active:scale-[0.98]`. Accepts `label` and `full` props.
- **SectionEyebrow** — `<span className="w-1.5 h-1.5 rounded-full bg-white" />` + label, optional tag pill with `px-2 py-0.5 rounded-full border border-white/10 text-white/50`.

**gradientStyle** used on the headline word "Revitalized":
```js
backgroundImage: 'linear-gradient(to right, #091020 0%, #0B2551 12.5%, #A4F4FD 32.5%, #00d2ff 50%, #0B2551 67.5%, #091020 87.5%, #091020 100%)'
backgroundSize: '200% auto'
WebkitBackgroundClip: 'text'  // + backgroundClip text
color: 'transparent'; WebkitTextFillColor: 'transparent'
filter: 'url(#c3-noise)'
```

Shiny animation (`.animate-shiny`): 6s linear infinite, keyframes shiny `{0%: background-position: -200% center; 100%: 200% center;}`.

## Liquid-glass utility

Standard `.liquid-glass` class (rgba(255,255,255,0.01), background-blend-mode luminosity, backdrop-filter blur(4px), inset box-shadow, ::before pseudo-element gradient border via mask-composite).

## SECTION 1 — Navbar

Max-width `max-w-6xl mx-auto px-6`. Motion nav fades/slides down (opacity 0 → 1, y -10 → 0, 0.6s easeOut).
- Left: just the `LogoMark` (NO "Aura" word)
- Center (`hidden md:flex gap-8`): links `['Solutions','Pricing','Blog','Documentation','Careers']` each `text-white/70 text-sm font-medium hover:text-white` with staggered y animation (delay 0.1 + i*0.05)
- Right desktop: `<AppleButton />` default label "Download Aura"
- Mobile right: `w-10 h-10 rounded-full border border-white/10 bg-white/5` Menu icon button

## SECTION 2 — Hero

Centered section, `pt-16 md:pt-28 pb-20 text-center flex flex-col items-center`.
- Motion h1 (delay 0.3, 0.8s cubic-bezier(.22,1,.36,1)), classes `text-4xl md:text-7xl font-semibold tracking-tight leading-[0.9]`:
  - Line 1: "Your email." (white)
  - Line 2: "Revitalized" — apply `animate-shiny` and the gradientStyle inline
- Motion paragraph (delay 0.5): `mt-8 text-white/60 max-w-md text-base leading-[1.5]`: "Aura is the premier inbox platform for the current era. It leverages powerful AI to organize, prioritize, and refine your messages into total clarity."
- Motion div (delay 0.7) with `<AppleButton />` and `text-xs text-white/40` "Download for Intel / Apple Silicon"

## SECTION 3 — macOS menu bar strip

Full-width bar `h-10 bg-black/40 backdrop-blur-md border-t border-b border-white/10`. Inside `max-w-6xl mx-auto px-6 h-full flex items-center justify-between text-xs`. Left: AppleLogo + "Aura", then menu items `['File','Edit','View','Go','Window','Help']`. Right: Search icon + "Wed May 6 1:09 PM". Enters with delay 0.9.

## SECTION 4 — Inbox mockup

`max-w-6xl mx-auto px-6 py-16 md:py-24`. Outer container `relative rounded-2xl overflow-hidden border border-white/10 bg-[#0e1014]/90 backdrop-blur-2xl`. Motion enters from y:40 at delay 1.1.

Title bar: three traffic lights `#ff5f57`, `#febc2e`, `#28c840` (each `w-3 h-3 rounded-full`); center label "Aura — Inbox" `text-xs text-white/50`.

Body `grid grid-cols-12 h-[520px]`:

**Sidebar (col-span-3, border-r, bg-black/30, p-4):**
- White "Compose with Aura" button with Sparkles icon
- Nav items: Inbox (12, active), Starred (3), Sent, Drafts (2), Archive, Trash
- Labels section: 4 color dots — Work `#00d2ff`, Personal `#A4F4FD`, Travel `#f59e0b`, Finance `#10b981`

**Message list (col-span-4, border-r):**
- 6 messages with name, subject, preview, time, unread/active flags:
  - Linear — "Weekly product digest" — 9:41 AM — unread + active
  - Sophia Chen — "Re: Q3 roadmap review" — 8:12 AM — unread
  - Figma — "Marcus commented on your file" — Yesterday
  - Stripe — "Payout of $12,480.00 sent" — Yesterday
  - Vercel — "Deployment ready for aura-web" — Mon
  - GitHub — "[aura/core] PR #482 approved" — Mon

**Reader (col-span-5):**
- Toolbar: Reply, Forward, Archive, Trash2, MoreHorizontal
- Header: "Weekly product digest" + sender avatar gradient bubble `bg-gradient-to-br from-[#00d2ff] to-[#0B2551]` with "L" + "Linear" + "to me · 9:41 AM" + "Work" pill
- Body: Card with Sparkles + "Summary by Aura" + multiple paragraphs + attachment pill with Paperclip "digest-may-6.pdf"

## SECTION 5 — FeatureTriage

Two-column grid `grid md:grid-cols-2 gap-10 md:gap-16 items-start`. Left: eyebrow "Triage" + tag "AI-native", h2 "Clear your inbox / in a single pass." + paragraph + chips ("Auto-categorize", "Snooze for later", "Silent newsletters", "One-tap unsubscribe"). Right: `liquid-glass rounded-2xl p-5` with 4 sub-cards:
- Priority (4) `#ffffff`
- Follow-up (7) `#e5e5e5`
- Updates (18) `#a3a3a3`
- Archived (13) `#525252`

## SECTION 6 — LogoCloud

`max-w-6xl mx-auto px-6 py-16 md:py-20`. Centered kicker "Trusted by the world's most thoughtful teams". Grid `mt-10 grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-6`, each logo name as `text-sm font-semibold tracking-tight text-white/50 hover:text-white`. Names: Linear, Vercel, Figma, Stripe, Ramp, Notion, Loom, Arc. Each fades in with stagger 0.05.

## SECTION 7 — Testimonials

3-col grid of `liquid-glass rounded-2xl p-6` figures. Each: blockquote `text-sm text-white/80 leading-[1.6]` + name + role + company.

## SECTION 8 — Pricing (custom CSS, c3-* prefix)

Outer `<section className="c3-pricing-section">` with custom SVG noise filter.

Watermark headline `<div className="c3-watermark-container">`:
- "Your email." in `c3-watermark-line-1`
- "Revitalized" in `c3-watermark-line-2` (gradient)

State: `yearly` boolean toggle. Three plans:
- **Free** — "Free" — "For creators..."
- **Standard** — monthly "$9,99/m" yearly "$99,99/y" — "For freelancers..."
- **Pro** (`c3-card-pro`) — monthly "$19,99/m" yearly "$199,99/y" — "For studios..."

Each card: `c3-tier-small` + `c3-tier-large` (price) + `c3-desc` + `c3-list` of checkmark rows + `c3-btn` "Choose Plan".

Below: `c3-toggle-wrap` with "Yearly" label and a pill toggle (52x28px, knob 20x20 translates 24px when active).

Detailed CSS (key tokens):
- `.c3-pricing-section { padding: 40px 20px 80px; }`
- `.c3-watermark-main { font-size: 9rem; font-weight: 800; line-height: 0.9; letter-spacing: -0.05em; filter: url(#c3-noise); }`
- `.c3-watermark-line-2 { background: linear-gradient(to right, #091020 0%, #0B2551 25%, #A4F4FD 65%, #00d2ff 100%); -webkit-background-clip: text; color: transparent; }`
- `.c3-grid { grid-template-columns: repeat(3, 1fr); gap: 24px; max-width: 1100px; transform: translateX(20px); }`
- `.c3-card { background: linear-gradient(135deg, rgba(0,0,0,0.7), rgba(0,0,0,0.4)); backdrop-filter: blur(14px) brightness(0.91); border: 1px solid rgba(255,255,255,1); border-radius: 44px; padding: 50px 24px; min-height: 580px; }`
- `.c3-card:hover { border-color: rgba(34,211,238,0.7); transform: translateY(-12px) scale(1.01); }`
- `.c3-btn { background: #fff; color: #000; padding: 10px 32px; border-radius: 100px; }`

Media query (max-width:1024px): watermark scales to 3.5rem, grid becomes horizontal scroll-snap flex, toggle centers.

## SECTION 9 — FinalCTA

`max-w-6xl mx-auto px-6 py-20 md:py-32`. Motion `liquid-glass relative overflow-hidden rounded-3xl px-8 py-16 md:py-24 text-center`. Radial glow overlay: `radial-gradient(600px circle at 50% 0%, rgba(255,255,255,0.15), transparent 70%)` at opacity 0.3.
- h2 `text-4xl md:text-6xl font-semibold tracking-tight leading-[1.02]`: "Close the tabs." / "Open your day."
- Paragraph "Join thousands of builders, founders, and operators..."
- `<AppleButton label="Download Aura" />` and `rounded-full border border-white/15 text-white text-sm font-medium px-5 py-3 hover:bg-white/5` "Talk to sales" + ChevronRight

---

**Notable signatures (most complex design in batch so far — 9 sections):**
- **Shiny gradient headline** with multi-stop gradient + 6s linear backgroundPosition animation + SVG noise filter overlay
- **Apple-aesthetic primitives** — AppleLogo, AppleButton — Mac-app launch page convention
- **macOS menu bar** as a section divider — extends Mac aesthetic into the page
- **Realistic inbox mockup** — 3-column grid, 6 named messages with brands (Linear, Stripe, Vercel etc.), gradient avatar bubble
- **Custom c3-* CSS namespace** for pricing section — escapes Tailwind entirely for a distinct visual zone
- **Watermark headline** — c3-watermark-main at 9rem font-size, 800 weight, with same shiny gradient as hero. Serves as section background.
- **Card hover with cyan border + translateY** — `.c3-card:hover` lifts -12px + scales 1.01 + border-color rgba(34,211,238,0.7)
- **Brand color #3D81E3** (a saturated blue) plus secondary palette #00d2ff (cyan) + #A4F4FD (light cyan) + #0B2551 (deep navy) + #091020 (near-black-navy)
- **Vertical guide lines** at 36rem container edges — invisible structural detail
- **Stagger ladder** very deliberate: nav 0.1+i*0.05, hero 0.3/0.5/0.7, menu bar 0.9, mockup 1.1
- **Supabase dependency** — only design in batch so far with backend persistence indicated
