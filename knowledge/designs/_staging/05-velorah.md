# Design #05 — Velorah

**Source:** User paste, batch 1, item 5 of 56 (originally unnumbered position 5)

---

Create a single-page hero section with a fullscreen looping background video, glassmorphic navigation, and cinematic typography. Use React + Vite + Tailwind CSS + TypeScript with shadcn/ui.

## Video Background

- Fullscreen `<video>` element with `autoPlay, loop, muted, playsInline`
- Source URL: `https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260314_131748_f2ca2a28-fed7-44c8-b9a9-bd9acdd5ec31.mp4`
- Positioned `absolute inset-0 w-full h-full object-cover z-0`

## Fonts

- Import from Google Fonts: Instrument Serif (display) and Inter weights 400/500 (body)
- CSS variables: `--font-display: 'Instrument Serif', serif` and `--font-body: 'Inter', sans-serif`
- Body uses `var(--font-body)`, headings use inline `fontFamily: "'Instrument Serif', serif"`

## Color Theme (dark, HSL values for CSS variables)

- `--background: 201 100% 13%` (deep navy blue)
- `--foreground: 0 0% 100%` (white)
- `--muted-foreground: 240 4% 66%` (muted gray)
- `--primary: 0 0% 100%`, `--primary-foreground: 0 0% 4%`
- `--secondary: 0 0% 10%`, `--muted: 0 0% 10%`, `--accent: 0 0% 10%`
- `--border: 0 0% 18%`, `--input: 0 0% 18%`

## Navigation Bar

- `relative z-10`, flex row, justify-between, `px-8 py-6`, `max-w-7xl mx-auto`
- Logo: "Velorah®" (® as `<sup className="text-xs">`), `text-3xl tracking-tight`, Instrument Serif font, text-foreground
- Nav links (hidden on mobile, `md:flex`): Home (active, text-foreground), Studio, About, Journal, Reach Us — all `text-sm text-muted-foreground` with `hover:text-foreground transition-colors`
- CTA button: "Begin Journey", `liquid-glass rounded-full px-6 py-2.5 text-sm text-foreground`, `hover:scale-[1.03]`

## Hero Section

- `relative z-10`, flex column, centered, `text-center px-6 pt-32 pb-40 py-[90px]`
- H1: "Where dreams rise through the silence." — `text-5xl sm:text-7xl md:text-8xl, leading-[0.95], tracking-[-2.46px], max-w-7xl, font-normal`, Instrument Serif. The words "dreams" and "through the silence." wrapped in `<em className="not-italic text-muted-foreground">` for color contrast
- Subtext: `text-muted-foreground text-base sm:text-lg max-w-2xl mt-8 leading-relaxed` — "We're designing tools for deep thinkers, bold creators, and quiet rebels. Amid the chaos, we build digital spaces for sharp focus and inspired work."
- CTA button: "Begin Journey", `liquid-glass rounded-full px-14 py-5 text-base text-foreground mt-12`, `hover:scale-[1.03] cursor-pointer`

## Liquid Glass Effect (CSS class .liquid-glass)

Standard liquid-glass pattern (bg rgba(255,255,255,0.01), background-blend-mode luminosity, backdrop-filter blur(4px), inset box-shadow, ::before pseudo-element for gradient border with mask-composite trick).

## Animations (CSS keyframes + classes)

```css
@keyframes fade-rise {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-rise { animation: fade-rise 0.8s ease-out both; }
.animate-fade-rise-delay { animation: fade-rise 0.8s ease-out 0.2s both; }
.animate-fade-rise-delay-2 { animation: fade-rise 0.8s ease-out 0.4s both; }
```

- H1 gets `animate-fade-rise`
- Subtext gets `animate-fade-rise-delay`
- Hero CTA button gets `animate-fade-rise-delay-2`

## Layout

No decorative blobs, radial gradients, or overlays. Minimalist, cinematic, vertically centered hero. The video provides all visual depth.
