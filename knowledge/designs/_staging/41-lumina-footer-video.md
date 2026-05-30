# Design #41 — LUMINA (Footer Over Video Background)

**Source:** User paste, batch 1, item 41 of 55 (originally numbered #45)

---

Create a React frontend using Tailwind CSS v4, the `motion/react` library for animations, and `lucide-react` for icons. I want to build a page with an immersive video background and a highly stylized "liquid glass" footer.

## 1. Global CSS & Fonts (`index.css`)

Add the following exact `@font-face`:

```css
@font-face {
    font-family: "Helvetica Regular";
    src: url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.eot");
    src: url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.eot?#iefix") format("embedded-opentype"),
    url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.woff2") format("woff2"),
    url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.woff") format("woff"),
    url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.ttf") format("truetype"),
    url("https://db.onlinewebfonts.com/t/a64ff11d2c24584c767f6257e880dc65.svg#Helvetica Regular") format("svg");
}
```

## 2. The "Liquid Glass" CSS

Standard pattern (rgba(255,255,255,0.01), background-blend-mode luminosity, backdrop-filter blur(4px), inset box-shadow, ::before pseudo-element gradient border via mask-composite).

## 3. Main App Structure (`App.tsx`)

- Wrap the page in a `<main>` with `relative w-full min-h-[115vh] overflow-x-hidden flex flex-col items-center font-sans selection:bg-white/20 selection:text-white`.
- Add a `<video>` element fixed to the background (`fixed inset-0 w-full h-full object-cover z-[0]`) that auto-plays, loops, and is muted.
- The `src` for the video must be exactly this CloudFront URL: `https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260429_114316_1c7889ad-2885-410e-b493-98119fee0ddb.mp4`

## 4. Content Wrapper

On top of the video (`z-10`), add a `max-w-7xl` container that holds an upper CTA (placeholder) and pushes the footer to the bottom.

## 5. The Footer (`motion.footer`)

- Start it with these exact Framer Motion props: `initial={{ opacity: 0, y: 40 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 1, delay: 0.4, ease: "easeOut" }}`
- Give it the classes: `liquid-glass w-full rounded-3xl p-6 md:p-10 text-white/70 mt-32 md:mt-64`

## 6. Footer Layout - Top Grid

- A 12-column grid (`grid-cols-1 md:grid-cols-12 gap-10 md:gap-12 mb-10`).
- **First column (md:col-span-5):**
  - An SVG Logo `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 256 256" fill="currentColor"><path d="M 4.688 136 C 68.373 136 120 187.627 120 251.312 C 120 252.883 119.967 254.445 119.905 256 L 0 256 L 0 136.096 C 1.555 136.034 3.117 136 4.688 136 Z M 251.312 136 C 252.883 136 254.445 136.034 256 136.096 L 256 256 L 136.095 256 C 136.032 254.438 136.001 252.875 136 251.312 C 136 187.627 187.627 136 251.312 136 Z M 119.905 0 C 119.967 1.555 120 3.117 120 4.688 C 120 68.373 68.373 120 4.687 120 C 3.117 120 1.555 119.967 0 119.905 L 0 0 Z M 256 119.905 C 254.445 119.967 252.883 120 251.312 120 C 187.627 120 136 68.373 136 4.687 C 136 3.117 136.033 1.555 136.095 0 L 256 0 Z" /></svg>` along with the text "LUMINA" (text-xl font-medium).
  - A description below it: "Lumina provides premium clarity on global events and cosmic wonders - shared with all for free." (`text-sm leading-relaxed max-w-sm`).

## 7. Footer Layout - Links Section (md:col-span-7)

Make a 3-column grid containing these lists:
- **Discover:** Labs & Workshops, Deep Dive Series, Global Circle, Resource Vault, Future Roadmap
- **The Mission:** Origin Story, The Collective, Newsroom Hub, Join the Team
- **Concierge:** Get in Touch, Legal Privacy, User Agreement, Report Concern

(Headers should be `text-sm uppercase tracking-wider text-white font-medium mb-4` and links `text-xs space-y-2 hover:text-white transition-colors`).

## 8. Footer Layout - Bottom Bar

- Create a bottom border (`pt-6 border-t border-white/10 flex flex-col md:flex-row items-center justify-between gap-6 md:gap-4`).
- Left side: `<p className="text-[10px] uppercase tracking-widest opacity-50">Curated by @GotInGeorgiG</p>`
- Right side: A label `<span className="text-[10px] uppercase tracking-widest opacity-50">Join the Journey:</span>` alongside a horizontal flex row of `lucide-react` icons (sizes 16): Music2, Facebook, Twitter, Youtube, and Instagram. Wrap each in an `<a>` with `opacity-70 hover:opacity-100 transition-colors hover:text-white`.

---

**Notable signatures:**
- **Footer over full-page background video** — same paradigm as Kresna #32 (footer with video) but here the video is page-bg, not card-bg. Liquid-glass footer floats over video.
- **Custom 4-quadrant rounded-arch SVG logo** — 256×256 path with 4 quadrant arches inscribed in corners. Geometric primitive serving as brand mark.
- **5 social icons including Music2** — unusual (Music2 = music/audio). Suggests content platform with audio offering. First Music2 icon in batch.
- **mt-32 md:mt-64 footer offset** — pushes footer well below viewport top, creating scroll-to-reveal pattern
- **Helvetica Regular via onlinewebfonts.com** — same source as RIVR #24. Premium serif-less restraint.
- **Selection styling** `bg-white/20 text-white` — small premium detail
- **min-h-[115vh]** — page is 115% viewport height. Forces some scroll to discover footer.
- **CloudFront video** confirms motionsites batch
- **"Curated by @GotInGeorgiG"** — first-person curator attribution. Personal-brand-as-publication.
- **3 link sections** — Discover / The Mission / Concierge — refined editorial vocabulary
- **liquid-glass footer at p-6/p-10** with motion entrance (opacity 0 → 1, y 40 → 0, 1s easeOut, delay 0.4) — premium reveal
