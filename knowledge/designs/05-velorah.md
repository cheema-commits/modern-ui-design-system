# Velorah — Design Extraction

**Source:** User paste, batch 1, item 5 of 56
**Captured:** 2026-05-28
**Category:** Brand / Studio / Editorial
**One-line essence:** Deep-navy anti-hero with full-bleed video and serif headline as cinema title card.

## First impression

A near-cinematic deep-navy canvas swallowed by a full-bleed looping video, with a single serif sentence floating dead-center in white — except the italicized phrases inside it are grayed back, as if the headline were *thinking out loud*. A glass pill nav at the top and a glass pill CTA below the headline are the only chrome. The brand reads not as a product but as a place: the kind of opening title card you'd see in a film you don't quite know the genre of yet. The restraint is total — there is no "below the fold." The whole site is this one image.

## Layout & composition

- **Single full-viewport hero, no other sections.** This is the entire page. There is no scroll story, no bento, no footer beyond what's visible.
- The hero shell is implied at `relative` with `min-h-screen` behavior, video pinned to fill via `absolute inset-0 w-full h-full object-cover z-0`. The video is *the background* — not an accent (this is the inversion of Aethera 04, where the video was inset starting 300px from top).
- Content frame: `relative z-10`, `flex flex-col`, centered (`text-center`), with `px-6 pt-32 pb-40 py-[90px]`. Note the simultaneous `pt-32 pb-40` (Tailwind scale: 128px top, 160px bottom) *and* `py-[90px]` (90px both sides) — the latter overrides because it comes last in className order, but the brief lists both, suggesting the designer tried multiple vertical paddings before settling. End result is approximately 90px vertical padding, hero text vertically centered with slight upward bias.
- Nav container: `max-w-7xl mx-auto` at `px-8 py-6`. 1280px max nav width — the standard editorial container; nothing exotic.
- Z-layering, explicit and shallow: video at `z-0`, nav and hero content at `z-10`. No `z-20`, no overlay layer. The video is *the* background, and the foreground sits directly on it without intermediary gradient masking (unlike Aethera, which used a `from-background via-transparent to-background` gradient to fade video edges into the page color).
- No grid. No columns. **One centered text block + one centered button**, axis-aligned vertically, breathing on the video.
- Headline `max-w-7xl` (1280px) — unusually wide for a headline (more typical is `max-w-4xl`/`5xl` for display type). This allows the sentence to span confidently across the screen at desktop, which is necessary because of the `text-8xl` (96px) ceiling. Subtext is constrained tighter at `max-w-2xl` (672px), the conventional reading-measure width.

The layout's job here is to **stay out of the video's way**. Every other layout decision (centering, generous padding, max-width capping) is in service of letting the video read clearly while the type sits *on* it without competing.

## Typography

- **Display:** Instrument Serif — Google Fonts' open-source homage to Times-style editorial type. Same face as Aethera 04. Used for the logo "Velorah®" (`text-3xl`, `tracking-tight`) and the headline.
- **Body:** Inter (weights 400 and 500). CSS vars `--font-display` and `--font-body` keep the assignments declarative. Body is `var(--font-body)`; headings get inline `fontFamily: "'Instrument Serif', serif"` — slight inconsistency between var-driven body and inline-style headings, but functionally fine.
- **Headline scale:** `text-5xl sm:text-7xl md:text-8xl` — 48px → 72px → 96px Tailwind defaults, with custom `leading-[0.95]` and `tracking-[-2.46px]`. The -2.46px tracking is **the exact same value as Aethera 04**, which confirms these are sibling designs from the same template — that tracking number is tuned to Instrument Serif at this size and the designer carried it across.
- **Headline weight:** `font-normal` (400). Same as Aethera. Foundations recommends 500–600 for display impact; staying at 400 leans on the serif's elegance and signals contemplation over assertion.
- **Headline color trick:** main word "rise" remains white (`text-foreground`, `hsl(0 0% 100%)`), but the italic phrases "dreams" and "through the silence." are wrapped in `<em className="not-italic text-muted-foreground">` — which means **the `<em>` tag's default italic is suppressed (`not-italic`) and replaced with a color shift to `hsl(240 4% 66%)` (a cool gray)**. So semantically these are emphasis spans, but visually they're *muted-foreground spans* — softer than the main text, not louder. This is the **dark-mode inversion of Aethera's gray-italic-on-white trick**: same logic (emphasis through quieting), inverted color polarity (gray on dark instead of gray on white).
  - Subtle point: Aethera used real italic `<em>` text in gray. Velorah uses `not-italic` `<em>`. So Aethera says "italic + gray = softer emphasis," Velorah says "gray alone is enough; the italic stylistic is unnecessary on dark." This is a craft-tier refinement, not a regression.
- **Description (subtext):** `text-base sm:text-lg` (16px → 18px), `max-w-2xl`, `mt-8`, `leading-relaxed` (1.625), color `text-muted-foreground` (`hsl(240 4% 66%)`). Same role as Aethera's `#6F6F6F` description — permanently secondary voice.
- **Nav menu items:** `text-sm` (14px) Inter, "Home" in `text-foreground` (white, current page), the other four (`Studio, About, Journal, Reach Us`) in `text-muted-foreground` with `hover:text-foreground transition-colors`. The hover state — interpolating from muted-gray to full-white on dark — is foundations-canonical for dark mode nav. The transition duration isn't specified; defaults to Tailwind's `transition-colors` ~150ms ease.
- **Wordmark "Velorah®":** the `®` is set as `<sup className="text-xs">` — same mid-century corporate-identity reference as Aethera. Brand-considered, restrained, references the era when wordmarks bore their marks proudly. Consistent across the family.

Single most reusable typographic move from this design specifically: **gray-on-dark emphasis as a quieting device on a dark background** — the dark-mode counterpart to Aethera's gray-on-white. Same idea, inverted polarity.

## Color

HSL CSS variables (shadcn/ui convention):

- `--background: 201 100% 13%` — deep saturated navy. HSL(201, 100%, 13%) is approximately `#003954` or `#004167` depending on rounding — a midnight blue with full chroma at 13% lightness. This is **not** a typical near-black (foundations cites `#0d0d10` / `#0a0a0e` for premium dark mode); Velorah chose a *blue-saturated* dark base. The chroma at 100% saturation means this color is a true blue, not a desaturated near-black with a hint of blue. It reads as cinematic — like the title card of a film set at sea or at night.
- `--foreground: 0 0% 100%` — pure white. Foundations warns against pure white on near-black (use gray-12 instead) for harshness reasons, but here the background isn't near-black — it's saturated blue at 13% lightness. White-on-saturated-blue reads softer than white-on-black because the blue absorbs more in the eye than black does. The choice is defensible.
- `--muted-foreground: 240 4% 66%` — cool gray with a tiny blue tint (hue 240, near-neutral). 66% lightness is unusually *bright* for muted text on a dark bg (would more typically be 50–60%). High lightness on the gray text means the gray-italic emphasis still reads clearly against the deep blue — the designer compensated for the saturated bg by pushing the gray brighter than they would on near-black.
- `--primary: 0 0% 100%` / `--primary-foreground: 0 0% 4%` — white as primary action color, with near-black foreground for primary surfaces (would be used inside white solid buttons; here primary is invisible because the CTA uses liquid-glass instead of solid).
- `--secondary: 0 0% 10%`, `--muted: 0 0% 10%`, `--accent: 0 0% 10%` — all set to the same near-black gray (`hsl(0 0% 10%)` ≈ `#1a1a1a`). These would surface in any component that uses them, but on this single-screen page nothing references them — they're inherited shadcn defaults left as-is.
- `--border: 0 0% 18%`, `--input: 0 0% 18%` — slightly lighter near-black for borders. Same pattern: inherited, unused on this page.

Effective working palette on screen: **deep navy + white + cool-tinted gray + glass**. Four "colors" if you count glass as a surface. The video supplies the chromatic complexity — the brand identity is the navy, the white, and the gray. Foundations' "monochrome-plus-one-accent" pattern doesn't quite fit; this is closer to "dark-mode brand color as base + white text + muted gray + transparent glass." There's no accent hue, no semantic colors, no gradients (the brief explicitly forbids "decorative blobs, radial gradients, or overlays").

No light mode implied or supported. The brand identity is this navy. Inverting would destroy it (same as Aethera's commitment to white).

### Liquid glass — the load-bearing chrome material

The `.liquid-glass` class is mentioned twice (nav CTA and hero CTA) and described as: `bg rgba(255,255,255,0.01)` + `background-blend-mode: luminosity` + `backdrop-filter: blur(4px)` + inset box-shadow + `::before` pseudo-element for gradient border with mask-composite trick. This is the post-Apple-Liquid-Glass-system pattern foundations names — translucent surface, mild blur, gradient hairline border. On a video background it earns its keep (foundations: "Works when: there's a strong background the glass can rest on"). The 1% white tint (`rgba(255,255,255,0.01)`) is *extremely* subtle — basically clear with the faintest milkiness. The mask-composite gradient border trick produces the thin bright edge that catches light differently as the underlying video changes. This material *is* the brand's UI signature.

## Motion

**Entrance choreography (CSS), identical to Aethera 04:**

```css
@keyframes fade-rise {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-rise { animation: fade-rise 0.8s ease-out both; }
.animate-fade-rise-delay { animation: fade-rise 0.8s ease-out 0.2s both; }
.animate-fade-rise-delay-2 { animation: fade-rise 0.8s ease-out 0.4s both; }
```

- Same keyframe shape as Aethera (opacity 0→1, translateY → 0, 0.8s ease-out). One *micro* difference: Velorah's translate distance is 24px vs Aethera's 20px. A 4px nudge — barely perceptible, but consistent with foundations' guidance that 30–60px is the upper bound for "reveal on enter" and 20–24px is restrained.
- Stagger: H1 at 0s → subtext at 0.2s → CTA at 0.4s. Same 200ms cascade as Aethera. Cumulative reveal window 1.2s from page-ready to last element settled.
- 0.8s duration is on the slow end of foundations' 150–400ms UI guidance — appropriate because this is **narrative** motion (curtain-up), not stateful UI.
- ease-out is the right curve for entrance (content arrives, settles, doesn't bounce).

**Video — no JS-driven fade loop.** Unlike Aethera, Velorah uses the **native `loop` attribute** on `<video>`. The brief explicitly says no JS-driven video fade; it's `autoPlay loop muted playsInline`. This is a simplification from Aethera's manual rAF loop with fade transitions and `ended` event handler. The trade-off: Velorah will have a visible jump-cut at the loop point if the video doesn't loop perfectly seamlessly. The designer accepted this — possibly because (a) the video itself loops cleanly, (b) the deep navy edges already absorb visual seams, or (c) the brief's authors valued simplicity over polish. Foundations would prefer Aethera's approach (`ended` event + 100ms invisible cut + currentTime reset) but the native attribute is acceptable if the source is well-cut.

**Hover motion:**

- CTA buttons (both nav and hero): `hover:scale-[1.03]`. Same value as Aethera. Foundations recommends 1.0 → 1.02 for "subtle scale on hover" — 1.03 is one tick louder, appropriate for the only interactive elements on a single-page site. Tailwind's `transition-transform` default resolves to ~150ms ease.
- Nav menu items: `hover:text-foreground transition-colors`. Color interpolates from muted-gray to white on hover. Duration unspecified; ~150ms default.

**No spring, no overshoot, no parallax, no scroll-driven anything.** Same vocabulary as Aethera. There's nothing to scroll to.

**No reduced-motion fallback** specified — same gap as Aethera. The fade-rise stagger is mild and arguably acceptable to keep under reduced-motion; the looping video, however, should be replaced with a `poster` frame for `prefers-reduced-motion: reduce` users. Currently missing.

## Interaction patterns

- **Nav:** "Home" active in white, four other links (Studio, About, Journal, Reach Us) muted with hover-to-white. Standard editorial nav pattern. Hover state is the only feedback — no underline, no pill highlight.
- **CTA appears twice:** nav CTA "Begin Journey" (`liquid-glass rounded-full px-6 py-2.5 text-sm text-foreground hover:scale-[1.03]`) and hero CTA "Begin Journey" (`liquid-glass rounded-full px-14 py-5 text-base text-foreground mt-12 hover:scale-[1.03] cursor-pointer`). Same label, same action, two sizes — identical deliberate-redundancy pattern as Aethera. Nav CTA is the always-available shortcut; hero CTA is the main moment.
- Both CTAs use the same liquid-glass material. This is **identity through material** — the brand says "we are this glass" by repeating it across both surfaces. Foundations' restraint principle: hold the line.
- Note: hero CTA gets `cursor-pointer` explicitly. Nav CTA doesn't. Inconsistency; probably an oversight, easily corrected.
- Button shape: pill (`rounded-full`). Hero pill at `px-14 py-5` is wide-but-short — generous internal whitespace, low vertical mass. Same calibration as Aethera; just on glass instead of black.

## Information architecture

- **Single page. Single section.** Same IA as Aethera. The entire site is one screen.
- Top-level nav: Home / Studio / About / Journal / Reach Us — **identical labels and order to Aethera 04**. This is the strongest signal that Aethera and Velorah are siblings from the same template.
- Same brand-voice signals: "Journal" (not "Blog"), "Reach Us" (not "Contact"), "Studio" first after "Home" implying creative practice. No search, no theme toggle, no language switcher, no auth.
- "Begin Journey" CTA destination unspecified — likely a contact form, Calendly, or manifesto page. One-step funnel.

## Copy & voice

- **Headline:** *"Where dreams rise through the silence."* — main words *"rise"* roman white, italic phrases *"dreams"* and *"through the silence."* in muted gray (via `<em className="not-italic text-muted-foreground">`).
- **Description:** *"We're designing tools for deep thinkers, bold creators, and quiet rebels. Amid the chaos, we build digital spaces for sharp focus and inspired work."*
- **CTA:** *"Begin Journey"* — same as Aethera.

The voice is **contemplative, brand-considered, post-hype** — same register as Aethera. Headline pairs an abstract noun ("dreams") with an action ("rise") and an environmental phrase ("through the silence"). The italic-gray on "dreams" and "through the silence." makes those *feel like backdrop concepts* against the foregrounded verb "rise." Read it the way the type is set: **"Where _dreams_ RISE _through the silence._"** — the verb is the figure, the rest is the ground. This is unusually intelligent typesetting for emphasis: not "look at the noun," but "watch the verb act on the noun."

**3 best lines verbatim:**
1. "Where dreams rise through the silence."
2. "We're designing tools for deep thinkers, bold creators, and quiet rebels."
3. "Amid the chaos, we build digital spaces for sharp focus and inspired work."

Voice risks (same as Aethera): "deep thinkers, bold creators, and quiet rebels" is the triple-noun chain that brand copy reaches for when the brand can't say specifically what it does. "Sharp focus and inspired work" is similarly broad. The lines work because of surrounding restraint, not because the lines themselves are precise. If a user asks "what does Velorah actually make?" the copy doesn't answer.

## Tech signals

- **Stack:** Vite + React + TypeScript + Tailwind CSS + shadcn/ui. Same as Aethera. Modern but standard.
- **CSS architecture:** HSL CSS variables (shadcn pattern) — `--background`, `--foreground`, `--muted-foreground`, etc. This is shadcn-canonical and lets the design system theme by overriding root variables.
- **Fonts:** Imports Instrument Serif + Inter from Google Fonts. CSS variables `--font-display` and `--font-body`. No specifics on subsetting/preload — foundations would push for self-hosted woff2 with `font-display: swap` and `<link rel="preload">` on the headline font (LCP element).
- **Video:** CloudFront-hosted MP4 (same `d8j0ntlcm91z4.cloudfront.net` host as Aethera — these designs share infrastructure, almost certainly originating from the same shop or template generator). No webm fallback, no `<source>` alternatives. Native `loop` attribute (simpler than Aethera's rAF approach).
- **Z-layering:** explicit and shallow — `z-0` for video, `z-10` for nav and hero. Clean.
- **shadcn/ui:** the brief calls for the library but on a single-hero page there's nothing for shadcn to do beyond providing the CSS variable convention. The `liquid-glass` class is custom (not a shadcn primitive).

No SSR, no view transitions, no analytics, no SEO meta specified. This is a presentation, not a product surface.

## What's reusable

1. **Dark-mode anti-hero recipe:** deep saturated brand color background (not near-black), full-bleed video, serif headline centered, glass CTA. Single section. No scroll. Inversion of light-mode anti-hero.
2. **Saturated-color dark base instead of near-black:** `--background: 201 100% 13%` keeps full chroma at low lightness rather than defaulting to `#0a0a0e`. Yields a *colored* darkness that reads as cinematic rather than digital. Reusable for any brand willing to commit to a single hue as identity.
3. **Gray-on-dark emphasis (not-italic em):** `<em className="not-italic text-muted-foreground">` — turn semantic emphasis into a color-only quieting move. Removes the italic stylistic (which on a serif can read as decorative) and keeps the color shift. Dark-mode inversion of Aethera's italic-gray-on-white.
4. **Liquid-glass material as brand UI signature:** identity carried by the surface material itself, not by an accent color. `rgba(255,255,255,0.01)` + `backdrop-filter: blur(4px)` + gradient mask-composite border. Reads only on a non-flat background (video, image, gradient).
5. **Three-class fade-rise stagger (same as Aethera):** one keyframe (opacity 0→1, translateY 24px→0, 0.8s ease-out) + three CSS classes for delays 0 / 0.2 / 0.4s. Apply to headline, description, CTA.
6. **Native `loop` attribute as acceptable shortcut:** when the source video loops cleanly and the surrounding chrome (deep navy + glass) softens edges, the native attribute is fine. Reach for the rAF-driven manual loop only when you need invisible-cut polish.
7. **Headline `max-w-7xl`:** wider than conventional headline measures. Lets a long serif sentence span the screen at 96px without breaking awkwardly. Reusable for any hero with a one-sentence headline that wants to occupy the full nav-container width.
8. **HSL CSS variables for theming:** shadcn convention. `--background`, `--foreground`, `--muted-foreground` decouple semantic role from hex value. Theme-by-variable lets you switch the entire palette by overriding `:root`.
9. **CTA in nav + hero, same label, same material, two sizes:** redundant deliberately. Glass pill in nav at `px-6 py-2.5`, glass pill in hero at `px-14 py-5`. Both rounded-full, both 1.03 hover scale. Same pattern as Aethera, ported to dark mode.
10. **Superscript ® on wordmark:** consistent with Aethera. Mid-century brand-identity reference. Signals brand-considered in one glyph.

## What's NOT working

1. **This is the same design as Aethera 04 with the color polarity inverted.** Side-by-side: same font pairing (Instrument Serif + Inter), same `-2.46px` headline tracking, same `font-normal` weight, same three-class fade-rise stagger, same nav labels (Home/Studio/About/Journal/Reach Us), same CTA copy ("Begin Journey"), same wordmark ®-superscript treatment, same `<em>` emphasis trick (with one refinement: `not-italic`), same liquid-glass material on CTAs, same single-section IA, same 1.03 hover scale. **This is a template — almost certainly auto-generated by an AI design tool given the brief consistency, or the work of a single studio producing variants on a successful pattern.** The brand "Velorah" and the brand "Aethera" are sibling outputs from the same generative engine. Flagged as **design family** — when synthesizing across the catalog, treat these as one pattern with light/dark variants, not two independent designs.
2. **No reduced-motion fallback (inherited from template).** Same gap as Aethera — the looping video should be replaced with a `poster` frame under `prefers-reduced-motion: reduce`. Trivially fixed.
3. **The single-section page may not justify the brand investment.** Same critique as Aethera: the headline and brand voice promise a studio with depth, the rest of the page never delivers it. Velorah needs at least a "Recent Work" or "Journal" preview below the hero to discharge the promise. On a video-heavy dark-mode design this is even more critical — visitors will scroll looking for proof, find none, and bounce.

## Steal-list for future builds

- **Hero recipe (dark anti-hero with video bg):** deep saturated brand color as `--background` (not near-black), full-bleed video at `absolute inset-0 object-cover z-0`, serif headline centered with gray-on-dark emphasis on chosen phrases, single liquid-glass pill CTA, glass nav above. No overlay gradient — let the video read.
- **Motion recipe (3-class fade-rise stagger — same as Aethera):** one keyframe (`opacity 0→1, translateY 24px→0, 0.8s ease-out`), three CSS classes for delays `0 / 0.2s / 0.4s`. Apply to headline, description, CTA in order. Identical across the family.
- **Type recipe (gray-on-dark soft emphasis):** wrap emphasis phrases in `<em className="not-italic text-muted-foreground">`. Removes italic, keeps color shift. Dark-mode inversion of Aethera's gray-italic-on-white. Use when you want emphasis to feel *contemplative*, not *louder*.
- **Color recipe (saturated dark base):** pick a brand hue, set HSL at 100% saturation and 10–15% lightness. White foreground, muted gray (66% lightness, hue near 240 for cool tint) for secondary. No accent. Deep navy here, but the recipe transfers — burgundy, forest, indigo, charcoal all work the same way.
- **Liquid-glass on video as UI signature:** `rgba(255,255,255,0.01)` + `backdrop-filter: blur(4px)` + gradient mask-composite border. Pill-shaped. Carry the same material across nav and hero CTAs to make the material itself the brand.
- **HSL CSS variables (shadcn convention):** `--background`, `--foreground`, `--muted-foreground`, `--border` etc. as space-separated HSL triplets. Use `hsl(var(--foreground))` in Tailwind to compose. Lets theme switching happen at the variable level.

## Open questions

- **Why deep navy specifically?** Saturated dark base is the move; the choice of hue 201 (a deep cyan-blue, toward navy) is undocumented. Was this tuned to the video content (does the video also lean cyan-blue, making the bg an extension of it), or is navy a brand-equity choice independent of the asset?
- **Is `--muted-foreground` at 66% lightness too bright?** On a saturated blue 13%-lightness background, 66% gray will read clearly. But on a near-black bg the same gray would feel too loud. The choice is bg-relative — is the system robust enough to retune muted-foreground when the bg changes, or is this hardcoded?
- **Why drop the JS-driven video fade that Aethera used?** Was the source video already loop-clean enough to use native `loop`, or did the designer prioritize simpler code over invisible loop polish?
- **Why is the same template being deployed under multiple brand names (Aethera, Velorah, ...)?** Is this an AI-generated portfolio, a studio's repeat-business pattern, or a deliberate "design family" the user is sampling? The naming convention (Greek/celestial-feel: Aethera, Velorah) suggests intentional family branding.
- **What's behind the five nav links?** Same labels, same single-page treatment — does the design system extend to subpages, and if so, do all sibling brands share that too?
- **Are there more siblings in the upcoming 51 designs?** If so, this template's recipe (single hero + Instrument Serif + Inter + fade-rise + liquid-glass + ® wordmark + "Begin Journey" CTA) needs to be encoded once and referenced by the variants rather than re-extracted in full each time.

---
*Analyzer: design-analyzer (max-depth) | Read by: design-synthesizer, site-architect*
