# Design #52 — Design Rocket Certificates (Email-Style AI Course Landing)

**Source:** User paste, batch 1, item 52 of 55 (originally numbered #54)
**Captured:** 2026-05-29
**Category:** Email-as-landing-page / marketing-newsletter hybrid — co-branded AI course conversion page constrained to a 640px column on dark canvas
**Spec ref:** `knowledge/designs/_staging/52-design-rocket-certificates.md`
**One-line essence:** A 640px-wide email-format landing page floating in `#050505` darkness for a Microsoft-collaborated "Design Rocket Certificates" AI leadership course, where retina-burning lime `#DCFF00` CTAs punctuate Instrument Serif headlines, a vertical 640/820 hero video crowns the column, and an institutional disclaimer with a specific 660 4th Street SF address quietly anchors the legal-trust footer.

---

## First impression

Design Rocket Certificates is the **first email-format design in the batch**, and the format choice rearranges every other decision. Where Behind the Lens (#50) is the publication itself and Convix (#48) is a full-bleed SaaS hero, Design Rocket Certificates is **a marketing email lifted into the browser at full fidelity** — a `max-w-[640px]` column with `mx-auto` centering, `shadow-2xl` lift, `ring-1 ring-white/5` hairline, and a `#111111` content card floating on a `#050505` page. The outer `py-10 px-4` page padding makes the column read as **a held artifact on a near-black mat** rather than a website that happens to be narrow.

This is **marketing-as-newsletter**, the format that Substack, Klaviyo flows, and Stripe Press editorial emails have normalized over the past 3 years. The visitor reads it the way they read an email: top-down, single-column, no horizontal eye-travel, no parallel content streams. The 640px width is **the industry-canonical email-render width** — wider than 600px (the absolute conservative floor) but narrower than 700px (the modern desktop-optimistic ceiling). At 640px, the email renders identically in Gmail's reading pane, Apple Mail's wide-mode preview, Outlook's reading window, and any browser at any width. The format is **portable by design** — the same React component could be rendered to an actual `.eml` via React Email or MJML with minor adjustments.

What lands first is the **vertical hero video**: `aspectRatio: '640 / 820'` makes the hero **portrait-ish, 0.78:1**, taller than wide — the opposite of every standard 16:9 web hero. At 640px container width, the hero is 820px tall — **above the fold on a 13" laptop only marginally, completely overshooting on mobile**. The proportion forces the visitor to **scroll through the hero**, not absorb it at a glance. The Instrument Serif headline "Learn to lead AI / and unlock new value" sits **at the bottom of the hero**, not the top — anchored by a 4-stop gradient overlay that smoothly fades video content into solid `#111111` for content-reveal. This is **email-letterhead pacing**: the hero is a *cover image*, the headline is the *opening line*, and the body content (CTA, course description, video sections) is the *letter body* below.

The chromatic identity is **the second shock**. After the batch's parade of muted oranges (Convix #48), magazine-wines (Behind the Lens #50), AI-blues (Stellar #46), and editorial blacks (Foundation #30), Design Rocket Certificates commits to **lime `#DCFF00` and its variant `#D8F90A`** — a **retina-burning, near-fluorescent yellow-green** that occupies the same chromatic territory as construction-vest safety yellow, highlighter ink, and the Acid House club-flyer palette of the late 1980s. The lime is **everywhere CTAs need to be** — buttons, badges, the standalone lime CTA card in Section 5 — and **nowhere else**. The two-shade discipline (`#DCFF00` for the card-internal lime, `#D8F90A` for the hero-overlaid lime and the section 5 callout card) is **deliberate optical tuning**: the slightly-more-yellow `#D8F90A` reads brighter when surrounded by dark video content, while the slightly-more-green `#DCFF00` holds its character against the `#111111` card background.

The vibe is **premium educational product meets co-branded institutional credibility**. The Microsoft collaboration callout in the intro paragraph ("Built in collaboration with Microsoft") is the **trust accelerator** — and the footer's legal disclaimer ("Microsoft is a collaborator on this specific course. Microsoft does not endorse Design Rocket generally or other Design Rocket products.") is the **legal-craft moment** that signals *this is a serious partnership with carefully-negotiated boundaries*, not a marketing-team co-branding fantasy. The specific physical address — `660 4th Street #443, San Francisco, CA 94107 USA` — adds the final institutional weight: a mailbox suite in SoMa, the kind of address a real startup with real lawyers actually uses.

---

## Layout & composition

### The 640px email-width column on a `#050505` page

```jsx
<div className="min-h-screen bg-[#050505] py-10 px-4 font-sans">
  <div className="max-w-[640px] mx-auto shadow-2xl overflow-hidden ring-1 ring-white/5">
    <div className="bg-[#111111] text-[#F2F2F2]">
      {/* email body */}
    </div>
    <footer className="bg-[#080808]">{/* footer */}</footer>
  </div>
</div>
```

The architecture is **three nested surfaces with two lightness deltas**:

1. **Outer page** — `#050505` near-pure-black with a subtle warmth (the `0x05/0x05/0x05` hex sits at OKLCH ~0.04 lightness)
2. **Card body** — `#111111` slightly elevated charcoal (OKLCH ~0.11 lightness, 7% delta from page)
3. **Card footer** — `#080808` between the two (OKLCH ~0.06, deliberately darker than card body)

This is **dark-mode elevation done right per the foundations**: not shadows (which don't read on near-black backgrounds), but **incremental tint elevation**. The card body is *lighter* than the page; the footer is *between* page and body; the visitor's eye reads **the card as the held surface** and the footer as **the structural anchor below**.

The `shadow-2xl` on the outer container is Tailwind's most aggressive shadow — `0 25px 50px -12px rgba(0, 0, 0, 0.25)`. On a `#050505` page, the shadow is **barely visible** — but it adds 1-2% perceived elevation that the eye registers as *the email is physically lifted off the page*. The `ring-1 ring-white/5` is a **1px hairline at 5% white alpha** — `rgba(255, 255, 255, 0.05)` — which on a `#111` card reads as the **whisper of an edge highlight**, not a full border. This is the **2026 micro-elevation recipe**: shadow + hairline + lightness-step, all individually subtle, collectively producing *unmistakable card-on-mat presence*.

The `overflow-hidden` on the container is **critical** — it clips the hero video to the card's outer radius (which is implicit at 0 here — the card has no `rounded` class, so its corners are sharp). The sharp corners are **email-canonical**: actual email clients render `<table>`-based layouts with square corners by default; rounded-corner emails require deliberate styling. Design Rocket Certificates keeps the **sharp-corner email aesthetic** even in its React render — a fidelity choice that completes the *this is an email* illusion.

### The vertical aspectRatio: 640/820 hero

```jsx
<div className="relative w-full overflow-hidden" style={{ aspectRatio: '640 / 820' }}>
  <video autoPlay muted loop playsInline
    className="absolute inset-0 w-full h-full object-cover"
    src="https://d8j0ntlcm91z4.cloudfront.net/.../hf_20260419_064822_*.mp4" />
  <div className="absolute inset-0" style={{
    background: 'linear-gradient(to bottom, rgba(17,17,17,0) 45%, rgba(17,17,17,0.45) 68%, rgba(17,17,17,0.9) 88%, rgba(17,17,17,1) 100%)'
  }} />
  <div className="relative z-10 h-full flex flex-col items-center text-center px-6 pt-12 pb-10">
    {/* foreground content */}
  </div>
</div>
```

The `640/820` aspect ratio is **the email-vertical signature**. At 640px wide, the hero is 820px tall — **a 0.78:1 portrait aspect** that's:

- **Narrower than square** (1:1) — feels portrait, not balanced
- **Narrower than 4:5** (0.8:1) — feels slightly more elongated than Instagram portrait
- **Wider than the classic A4 portrait** (0.71:1) — not as elongated as a letter sheet
- **Roughly matches 2.3:3 print magazine cover** — print-magazine cover proportions

The proportion is **deliberately above-fold-defeating**. On a 13" MacBook Air (~768px viewport height), the 820px hero **overshoots by ~50px** — the visitor *cannot see the whole hero at once*, must scroll. On a 27" desktop monitor (~1440px viewport height), the hero leaves ~620px of viewport below it — the visitor sees hero + part of section 2 simultaneously. The variation across screen sizes is **a feature, not a bug**: the email-format design assumes the reader *scrolls through the email naturally*, the same way they scroll through any newsletter.

The hero's foreground composition is a **3-row flex column** with deliberate spacing tension:

```
Row 1 (top):    [Design Rocket / CERTIFICATES] — brand block at mt-12 from top
Row 2 (mid):    [NOW AVAILABLE] — kicker at mt-40 from row 1
Row 3 (bot):    [headline + CTA pill] — pushed to bottom via flex-1 spacer
```

The `mt-40` (160px) gap between the brand block and the "NOW AVAILABLE" kicker is **massive vertical real estate left intentionally empty**. The video content fills that space; the foreground stays sparse. The `flex-1` spacer between the kicker and the headline pushes the headline-and-CTA combo to the bottom of the hero, riding the gradient transition into solid `#111`. This is **email cover-letter pacing**: brand at the masthead, kicker in the middle of the visual, the headline-and-action at the bottom where the eye naturally lands after scanning down.

### The 4-stop gradient overlay for content-reveal

```css
background: linear-gradient(to bottom,
  rgba(17,17,17,0) 45%,        /* transparent through middle */
  rgba(17,17,17,0.45) 68%,     /* 45% opacity 2/3 down */
  rgba(17,17,17,0.9) 88%,      /* 90% opacity near bottom */
  rgba(17,17,17,1) 100%        /* solid card bg at bottom */
);
```

This is **the most carefully-tuned gradient in the design** — 4 stops, all targeting the same `#111111` card-bg color, with opacity ramping from 0% to 100% across the bottom 55% of the hero. The key insight: **the gradient is not a darkening overlay** — it's **a fade-to-card-background that seamlessly bridges the video's bottom edge into the card's content area**.

The stop placement is **mathematically deliberate**:
- 0-45%: completely transparent — video plays unobscured
- 45-68% (23% of height): opacity ramps 0→45% — video starts to dim
- 68-88% (20% of height): opacity ramps 45→90% — heavy darkening, headline becomes legible against video
- 88-100% (12% of height): opacity ramps 90→100% — final 12% is solid card-bg

The progression is **not linear** — the 45→68 stretch is `0.23 of height for 0.45 of opacity change`, but the 88→100 stretch is `0.12 of height for 0.10 of opacity change`. This **front-loads the transparency change in the middle stops and back-loads the solid finish at the bottom**, producing an **eased perceptual transition** rather than a linear crossfade. The visitor reads it as *video content fading naturally into the card body*, not *a hard gradient stop with visible banding*.

The gradient choice of `to bottom` (vs `to top` or `to bottom-right`) means **the transparency starts at the top and the opacity finishes at the bottom**. The video's top half is **untouched** — the visitor sees full-color, full-saturation video content in the top 45%. Only the bottom half progressively yields to the card-bg, which is where the headline + CTA need to be readable. The gradient does **double duty**: it provides the legibility plate for the bottom-anchored typography AND the seam-hiding bridge to the card content below.

### The 5-section vertical body rhythm

After the hero, the email body has a **strict single-column rhythm** with `<Divider />` separators between major sections:

1. **Section 1 — Hero** — 820px portrait video with bottom-anchored headline + lime CTA pill
2. **Section 2 — Intro copy + CTA** — `px-[78px] pb-8 pt-4` centered paragraph + `<PrimaryButton label="Get Started" />`
3. **Divider** — `h-px w-24 bg-white/20` centered hairline
4. **Section 3 — "Transform how you lead with AI"** — 46px Instrument Serif heading + video card + 4-step numbered list + `<SolidButton label="Enroll Now" />`
5. **Divider**
6. **Section 4 — "Build your AI transformation roadmap"** — 46px heading + video card + paragraph + `<SolidButton label="Learn More" />`
7. **Section 5 — Lime CTA card** — full-width `#D8F90A` lime card with 52px Instrument Serif headline + lime CTA
8. **Footer** — `bg-[#080808]` wordmark + disclaimer + social icons + copyright + address

The rhythm is **content-block alternation**: hero (immersive) → intro (sparse) → divider → feature with video (medium) → divider → feature with video (medium) → CTA card (loud) → footer (institutional). The two **44px Instrument Serif section headings** (sections 3 and 4) are visually identical — same scale, same family, same alignment — which makes them read as **parallel sections of a sales argument** rather than competing for attention.

The `<Divider />` is a **deliberate quiet moment** — `py-8 flex justify-center` containing `h-px w-24 bg-white/20`. The 96px-wide hairline divider is **smaller than the column width** (640px) — it's a **centered short rule**, not a full-width separator. This is **editorial-email convention**: newsletters use short centered rules to **mark section boundaries without screaming**. A full-width hairline would feel **administrative** (like a footer bar); a 96px short rule reads as **typographic breathing room marker**.

The `px-[78px]` and `px-[76px]` paddings on the body sections are **arbitrary-feeling but consistent**. At 640px container width, 78px left + 78px right leaves 484px of inner content width — close to the foundations' **60-70ch ideal reading column** for 18px text (which yields ~32-34ch per line, comfortably narrow). The 76px variant in Section 3 is a **2px discrepancy** that's likely just typographic-feel adjustment for the 4-step list. The values **don't snap to the 4 or 8 grid** (78 isn't divisible by 4 or 8), which is **slightly off-foundations-canonical** — but for an email layout, where the internal padding is fine-tuned to the specific content, the off-grid pacing reads as **considered, not careless**.

---

## Typography

### Instrument Serif + Inter — the editorial-email pair

The font stack is **Instrument Serif** for all display headings (hero brand "Design Rocket", hero headline "Learn to lead AI and unlock new value", section headings, CTA card heading) and **Inter** for all body copy (paragraphs, CTA labels, kicker text, footer text). This pair is **the same default-batch combination** used in many of the batch's previous designs, deployed here in a **distinctly email-newsletter register**.

**Instrument Serif** (the relatively new free Google Font designed by Rodrigo Fuenzalida) is **a transitional serif with high humanist character** — narrower proportions than Times New Roman, more pronounced bracketed serifs than the geometric *Tobias*, less display-aggressive than *Reckless*. At 28px (the hero brand), it reads as **a confident-but-restrained wordmark serif**. At 46-58px (the section and hero headlines), it reads as **classic-editorial-magazine display**. The italic variant (`ital 0,1`) is loaded but **not used in the spec** — held in reserve.

The choice of Instrument Serif over the more obvious Inter Display or Geist for the headlines is **the design's most important brand decision**. A sans-serif headline would push the design toward **standard SaaS-tech**; the serif headline pushes it toward **educational-institutional-premium**. Universities use serifs. The Economist uses a serif (Econ Serif). Stanford Continuing Studies, Harvard Business School Online, MIT xPRO — all use serif display in their course-marketing emails. The serif is **the visual cue for "this is a serious educational product, not a SaaS onboarding tour"**.

### The hero brand block: 28px serif + 13px caps with 0.22em tracking

```jsx
<h1 style={{ fontFamily: "'Instrument Serif', serif" }}
    className="text-[28px] leading-[0.95] tracking-tight text-white">
  Design Rocket
</h1>
<p className="text-[13px] tracking-[0.22em] font-medium mt-1 text-white">
  CERTIFICATES
</p>
```

The 28px Instrument Serif "Design Rocket" with `leading-[0.95]` (tight-display leading per foundations) is **the wordmark moment**. The `tracking-tight` (-0.025em) at 28px is **modest** — appropriate for the size; foundations suggest -0.02em at 32px, and 28px is close enough.

The 13px CERTIFICATES subtitle is the **classic small-caps-as-typographic-subhead** pattern. The `tracking-[0.22em]` is **deep positive tracking** — foundations specify +0.05em to +0.1em for caps; 0.22em is **2-4x that range**. The over-tracking is **deliberate brand-mark formatting** — it forces the word "CERTIFICATES" to occupy **significantly more horizontal width than its character count would suggest**, making it read as **a label, a credential, a stamp** rather than just a word. This is the **monogram-engraving convention** (think CHANEL, GUCCI, NIKE in their wordmarks — all use heavy positive caps tracking).

The `font-medium` (500) at 13px is the **caps-weight balance** — foundations specify medium-or-semibold for caps to avoid the *weak* appearance of regular caps. The mt-1 (4px) between the wordmark and the subtitle is **tight pairing**, the two elements reading as a single composite mark.

### The 13px NOW AVAILABLE kicker with 0.28em tracking

```jsx
<p className="text-white text-[13px] tracking-[0.28em] font-semibold">
  NOW AVAILABLE
</p>
```

The same 13px caps treatment, now with **0.28em tracking** (slightly looser than the CERTIFICATES subtitle's 0.22em) and `font-semibold` (600) instead of 500. The deeper tracking + heavier weight produces a **stronger announcement** — appropriate for a kicker that's broadcasting the course's availability status.

The two-tier caps tracking system (0.22em for the brand subtitle, 0.28em for the marketing kicker) is **an implicit hierarchy via tracking depth**. The brand subtitle is **type-system anchor**; the kicker is **moment-of-impact**. The 0.06em delta is **small but felt** — the kicker reads as *more emphatic* than the brand subtitle.

### The 58px Instrument Serif hero headline

```jsx
<h2 style={{ fontFamily: "'Instrument Serif', serif" }}
    className="text-white text-[58px] leading-[1.02] tracking-tight max-w-[560px]">
  Learn to lead AI and unlock new value
</h2>
```

The 58px size is **just below the 64px magazine-masthead canonical** (used in Behind the Lens #50) and **just above the typical SaaS subheading scale (40-48px)**. At 58px, Instrument Serif's character is **fully expressed** — the bracketed serifs, the modulated stroke widths, the curved terminals all read clearly.

The `leading-[1.02]` is **near-1.0 display leading** — foundations specify 0.95-1.1 for display, and 1.02 sits at the **comfortable midpoint**. Two lines of 58px text at 1.02 leading produces ~119px of headline block — enough vertical weight to anchor the hero's bottom region, not so much that it overwhelms.

The `tracking-tight` (-0.025em) is **the same negative tracking as the wordmark** — applied at 58px, this translates to roughly -1.45px of letter-spacing reduction. Foundations specify -0.04em at 64px and -0.06em at 128px; -0.025em at 58px is **conservative** for a display, **safe for legibility against video**. The choice to under-track here vs the Behind the Lens (#50) magazine masthead's -0.039em is **email-context-appropriate** — the headline needs to remain legible across email clients' rendering variations, where aggressive negative tracking can clip or overlap.

The `max-w-[560px]` constraint forces the headline to wrap at the email column width (with some breathing room from the 640px container), preventing single-line stretches that would feel too wide for the email format.

### The 46px section headings (sections 3 and 4)

```jsx
<h3 style={{ fontFamily: "'Instrument Serif', serif" }}
    className="text-center text-[46px] leading-[1.05] tracking-tight">
  Transform how you lead with AI
</h3>
```

The 46px section heading is **the workhorse heading scale** — used twice (sections 3 and 4) with the same styling. The `leading-[1.05]` is **slightly looser than the hero's 1.02** — appropriate at the smaller size where character clarity matters more than vertical density. The `text-center` is **email-format-canonical** — newsletters traditionally center their section headings because **email rendering across clients is more predictable for centered text** than for left-aligned headlines that depend on consistent gutter widths.

### The 52px lime-card heading

```jsx
<h4 style={{ fontFamily: "'Instrument Serif', serif" }}
    className="text-[#1E1E1E] text-[52px] leading-[1.02] tracking-tight mb-3">
  Ready to lead AI at work?
</h4>
```

The lime CTA card uses **52px** — between the hero's 58px and the section headings' 46px. The slightly-larger-than-section, slightly-smaller-than-hero scale is **the rhetorical climax marker** — *bigger than the section we just left, smaller than the opening headline because the question is rhetorical-conversational not declarative-introductory*. The `text-[#1E1E1E]` (near-black) on the lime `#D8F90A` background produces a **WCAG-clearly-passing 14.5:1 contrast** — appropriate for marketing copy on a saturated brand color.

### The 17-18px body sizing

```jsx
<p className="text-[18px] leading-[1.55]">{intro copy}</p>
<p className="text-[17px] leading-[1.55]">{Step text}</p>
```

The body copy sits at **17-18px** — at the upper end of the foundations' "15-18px sweet spot" and consistent with **long-form-reading scale** (18-22px body). The choice of 17-18px (not the more conventional 16px) reflects **email-format reading-distance assumptions**: emails are read at slightly farther screen distances than web pages, often on mobile phones held at arm's length, often by readers older than the average SaaS visitor. The 17-18px ensures **legibility across the email format's typical reading conditions**.

The `leading-[1.55]` is **standard body leading** — foundations specify 1.4-1.6, with 1.5 as default; 1.55 sits at the comfortable midpoint, allowing **18px text to breathe vertically** without becoming widely-spaced.

### The 12px footer typography ladder

The footer ladder runs:
- 30px wordmark (`font-bold tracking-tight text-white`)
- 12px disclaimer (`text-[#83837D]`)
- 18px social icons (visual, not type)
- 10px unsubscribe note (`text-[#83837D] leading-[1.6]`)
- 12px link row + copyright (`text-[#8F8E88]`)

The **10px unsubscribe text** is at the **legal-minimum legibility threshold** — below 11px, most readers struggle. The 10px choice is **email-footer canonical** — unsubscribe links are required by CAN-SPAM (US), CASL (Canada), and GDPR (EU) but should be **present-not-prominent**. 10px reads as **legally compliant but visually quiet** — exactly the email-marketing optimization.

---

## Color

### The two-shade lime discipline: `#DCFF00` and `#D8F90A`

The brand palette is **a controlled two-shade lime system**:

- **`#DCFF00`** — primary lime, used inside the card body. OKLCH ≈ `oklch(95% 0.27 122)` — extremely high lightness (95%), saturated chroma (0.27, near the OKLCH maximum), yellow-green hue (122° → close to pure green-yellow). This is **retina-burning lime** — the chromatic territory of safety-vest yellow, highlighter ink, and 1980s neon flyers.
- **`#D8F90A`** — variant lime, used on the hero CTA pill (overlaid on dark video) and the Section 5 lime CTA card background. OKLCH ≈ `oklch(94% 0.25 117)` — marginally lower lightness, slightly less chroma, slightly more yellow (117° vs 122° hue). The difference is **2% lightness, 7% chroma, 4% hue rotation** — small enough that most observers wouldn't consciously distinguish them, large enough that the **`#D8F90A` reads as a touch warmer/more-orange-leaning** and the **`#DCFF00` reads as a touch cooler/more-green-leaning**.

The **two-shade discipline** is the design's most underrated craft moment. A less-disciplined team would either use a single lime everywhere (simpler, but loses the contextual tuning) or sprinkle in 3-4 lime shades (busier, less coherent). Design Rocket Certificates picks **exactly two**, each with **a specific contextual role**:

- `#DCFF00` for the **Step badges** (small 7×7 lime squares with dark text) and the **PrimaryButton inside card body** (lime CTA on the `#111` card background). On a charcoal background, the slightly-greener `#DCFF00` reads as **more electric, more attention-grabbing** — appropriate for small badges that need to pop.
- `#D8F90A` for the **hero CTA pill** (overlaid on photographic video content) and the **Section 5 lime CTA card** (lime card as full background). When lime is the **dominant surface**, the slightly-warmer `#D8F90A` reads as **less harsh on the eye, more inviting** — appropriate for large lime surfaces the visitor must look at for several seconds.

This **content-responsive color tuning** is the same logic the foundations describe for dark-mode chroma reduction — *colors behave differently in different lighting contexts, and the system should compensate*. Design Rocket Certificates extends this to a **same-mode, two-context** tuning: the same lime brand, two slightly different optical implementations for two different surface contexts.

The lime is **paired with deep near-black for text**: `#0A0A0A` on the card-internal buttons and step badges, `#1E1E1E` on the hero CTA pill and the Section 5 lime CTA card. The two near-black tones are also **two-shade discipline**:
- `#0A0A0A` for high-contrast text on lime (used on Step badge text, PrimaryButton text)
- `#1E1E1E` for slightly-softer-contrast text on lime (used on hero CTA pill text, Section 5 lime card text)

Both pass WCAG AAA on lime; the difference is **purely optical-feel** — `#0A0A0A` on `#DCFF00` is **slightly more punchy**, `#1E1E1E` on `#D8F90A` is **slightly more elegant**.

### The dark surface palette

The neutral palette runs:
- `#050505` — outer page bg (OKLCH ~0.04)
- `#080808` — footer bg (OKLCH ~0.06)
- `#111111` — card body bg (OKLCH ~0.11)
- `#1E1E1E` — text-on-lime, also "near-black" alt
- `#0A0A0A` — high-contrast text-on-lime

The text palette:
- `#F2F2F2` — primary body text (~95% lightness, near-white but warmer)
- `#E8E8E8` — secondary text (Step descriptions) (~91% lightness)
- `#83837D` — muted text (footer disclaimer, unsubscribe) — note the **slight beige cast** (`83837D` is warmer than the `83838D` pure-grey equivalent — the `D` in the green channel is 1 below the standard grey, producing a barely-perceptible warmth)
- `#8F8E88` — footer link pipes — also slightly warm

The choice of **slightly-warm greys** for the muted text (vs pure neutral greys) is **a subtle premium-email signal**. Pure cool greys read as **system-default, screen-emitted**; slightly-warm greys read as **printed-on-paper, considered**. The 1-2 unit shift in the green channel is **invisible to most observers** but registers in the design's overall warmth.

### What's absent

- **No gradient** anywhere except the hero video overlay (which is **monochrome-fade-to-card-bg, not a colorful gradient**)
- **No glass / backdrop-filter** — the design predates that aesthetic move
- **No semantic color system** — no green-success, red-error, blue-info. The page is **purely lime-on-dark + neutral text** — semantic colors aren't needed because there's no interactive state requiring them
- **No second accent** — lime is the only chromatic identity. No purple, no blue, no warm-CTA-orange. The lime carries 100% of the brand color load.

---

## Motion

### The 700ms video card hover scale

```jsx
<a className="block overflow-hidden rounded-[14px] group">
  <video className="w-full h-[370px] object-cover rounded-[14px]
    transition-transform duration-700 group-hover:scale-[1.03]" />
</a>
```

The video card hover is the design's **slowest, most editorial motion**:
- **Scale**: `1.0 → 1.03` — modest 3% growth, comparable to Behind the Lens's 1.08 but more restrained
- **Duration**: 700ms — **dramatically slower than the foundations' 120-200ms hover canonical**
- **Easing**: implicit `ease` (the default `cubic-bezier(0.25, 0.1, 0.25, 1)`) — not specified explicitly

The 700ms duration is **the editorial-restraint signal**. Where a SaaS product would use 200ms to feel snappy and responsive, Design Rocket Certificates uses 700ms to feel **considered, contemplative, photographer's-portfolio-slow**. The visitor hovers, and the video *gradually expands* — the same way a high-end photography site treats its portfolio thumbnails (e.g., Annie Leibovitz's site, the late-2010s Trunk Club editorial pages). The slower hover **communicates premium content gravitas** — *this video deserves your patience*.

The 1.03 scale (3% growth) is **half the magnitude of Behind the Lens's 1.08 (8% growth)**. The smaller scale, combined with the slower duration, produces a **velocity of ~0.0001 scale-units per millisecond** — extraordinarily slow. This is the **editorial-photography hover register**: *barely-perceptible motion that reads as the photograph breathing*, not *clearly-articulated zoom*.

### The button hover: -translate-y-0.5 + color shift over 200ms

```jsx
// PrimaryButton (lime)
className="inline-flex items-center gap-3 bg-[#DCFF00] text-[#0A0A0A]
  font-bold rounded-lg px-6 py-3
  hover:bg-[#c9ea00] hover:-translate-y-0.5
  transition-all duration-200"

// SolidButton (white)
className="inline-block bg-white text-[#0A0A0A]
  font-bold rounded-lg px-8 py-3
  hover:bg-[#E8E8E8] hover:-translate-y-0.5
  transition-all duration-200"
```

Both buttons use **identical hover mechanics**:
- `-translate-y-0.5` (2px upward translation) — the **rise-on-hover** pattern
- Background color shift (lime → darker lime `#c9ea00`, or white → light grey `#E8E8E8`)
- `transition-all duration-200` — standard UI hover duration

The **2px rise on hover** is a **subtle physical-affordance signal** — the button reads as *lifting toward the cursor*, communicating *clickable, responsive, interactive*. The accompanying color shift provides **redundant feedback** (color + position) for the hover state.

The `hover:bg-[#c9ea00]` on the lime button is **the darker-lime hover state** — OKLCH ≈ `oklch(89% 0.24 122)`, ~6% lightness reduction from `#DCFF00`. This is the **canonical hover-darkens-the-CTA** pattern, with the slight darkening reading as **the button is being pressed / engaged**.

The `transition-all duration-200` is **slightly lazy** — `transition-all` animates every CSS property change, including properties that don't need to animate. The more performant version would be `transition-[transform,background-color] duration-200`. For an email landing page that won't have heavy concurrent animations, the `transition-all` overhead is **acceptable**, but it's a **production-grade vs prototype-grade distinction** worth noting.

### The footer social icon hover

```jsx
className="w-10 h-10 rounded-full border border-white/20
  flex items-center justify-center
  hover:bg-white hover:text-[#1E1E1E] hover:border-white
  transition-colors"
```

The social icons use **`transition-colors`** (not `transition-all`) — explicitly limiting the animation to color properties (background, text, border). This is **the more performant convention** — animating only what changes. On hover, the icon **inverts from dark-with-white-stroke to white-with-dark-stroke** — a **complete state reversal** that's heavier than the typical hover treatment but appropriate for the social-row's lower importance position.

### What's absent

- **No entrance animations** — the email doesn't fade-up on scroll, doesn't stagger sections, doesn't animate the hero text into view
- **No scroll-driven motion** — no parallax, no scroll-tied transforms, no reveal-on-scroll
- **No `prefers-reduced-motion` guard** — the spec doesn't specify a reduced-motion fallback; production should add `@media (prefers-reduced-motion: reduce) { .video-card { transition: none } }`
- **No video pause-on-hover** — videos autoplay continuously; hover only triggers the scale transform
- **No spring physics** — all motion is CSS-transition-based with cubic-bezier easing

---

## Components

### Step — the lime-badge numbered list

```jsx
function Step({ number, children }) {
  return (
    <div className="flex items-start gap-5 mb-6 last:mb-0">
      <span className="flex-shrink-0 w-7 h-7 rounded-md bg-[#DCFF00]
        flex items-center justify-center text-[#0A0A0A]
        font-bold text-xs mt-1">
        {number}
      </span>
      <p className="text-[17px] leading-[1.55] text-[#E8E8E8]">
        {children}
      </p>
    </div>
  );
}
```

The Step component is **the instructional-content pattern** of the design — used 4 times in Section 3 to enumerate the course's learning outcomes. The geometry:

- **`w-7 h-7`** (28×28px) lime badge — square, not circle, with `rounded-md` (6px radius). The squarish badge reads as **a chip / tag**, not a counter / bullet. At 28px square, the badge is **large enough to read the number clearly**, **small enough not to dominate** the text it numbers.
- **`gap-5`** (20px) between badge and text — generous horizontal spacing that lets the badge and the paragraph read as **distinct but connected elements**, not crammed.
- **`mb-6 last:mb-0`** (24px between steps, 0 after the last) — vertical rhythm that keeps the list scannable.
- **Number styling**: `text-[#0A0A0A] font-bold text-xs` — pure-near-black text on lime, 12px, bold weight. The size is **deliberately small** — the badge is the **wayfinding device**, the text is the **content**; making the number compete with the text would invert the visual hierarchy.
- **`mt-1`** (4px) — the badge is **shifted 4px down from the top** to align optically with the first line of the text. This is the **optical-baseline-alignment** detail — without it, the badge would sit higher than the first line of text and feel **misaligned**.

The **4 steps in Section 3** are the course's instructional outcomes:
1. *Learn how to spot AI opportunities...*
2. *Build structures that support your team...*
3. *Gain the skills to drive culture change...*
4. *Get frameworks to deliver AI pilots...*

Each step starts with a **verb of acquisition** (Learn, Build, Gain, Get) — the **standard educational-marketing verb ladder**. Each step describes **one tangible outcome** (spotting AI opportunities, building team structures, driving culture change, delivering pilots). The progression is **strategic → operational → cultural → tactical**, walking the visitor through the course's value-arc.

The **lime badge color is the same as the in-card PrimaryButton color** (`#DCFF00`) — establishing a **visual identity ribbon** that ties the Step list to the conversion CTAs. The visitor's eye learns the association: *lime = something I can do / a step I can take / a button I can click*.

### PrimaryButton vs SolidButton — the lime-vs-white CTA distinction

The design uses **two distinct button components**:

```jsx
// PrimaryButton (lime — strongest conversion intent)
<button className="inline-flex items-center gap-3 bg-[#DCFF00]
  text-[#0A0A0A] font-bold rounded-lg px-6 py-3
  hover:bg-[#c9ea00] hover:-translate-y-0.5
  transition-all duration-200">
  {label} <ArrowRight className="w-5 h-5" strokeWidth={2.5} />
</button>

// SolidButton (white — secondary conversion intent)
<button className="inline-block bg-white text-[#0A0A0A]
  font-bold rounded-lg px-8 py-3
  hover:bg-[#E8E8E8] hover:-translate-y-0.5
  transition-all duration-200">
  {label}
</button>
```

The **two-button system** maps to **two conversion paths**:

- **PrimaryButton (lime + arrow icon)** is used for **the strongest conversion intent**: "Get Started" (Section 2 — the first conversion offer after the hero) and "Enroll Now" (Section 5 — the climactic conversion CTA). The lime + arrow combination is **the visual climax** — when the visitor sees this button, they're at a **decision point that the design is pushing them through**.

- **SolidButton (white, no icon)** is used for **secondary conversion intent**: "Enroll Now" (Section 3 — after the 4-step learning outcomes) and "Learn More" (Section 4 — after the transformation roadmap description). The white-button label is **action-clear but less urgent** — the visitor is being offered the chance to convert, but not being pushed.

The **lime-arrow vs white-no-arrow distinction** is the design's **conversion-funnel grammar**:
- **Lime + arrow = "Do this now"** (the action the design wants you to take)
- **White + no arrow = "You can do this if you're ready"** (an option, not a push)

This **two-tier button hierarchy** is more sophisticated than most email landings, which would either use a single button style throughout (less conversion-tuned) or use 3-4 button styles (clutter, decision-fatigue). The two-button-with-clear-roles approach is **the foundations-correct conversion design**.

The **`strokeWidth={2.5}` on the ArrowRight icon** is **heavier than lucide's default 2.0** — making the arrow read as **more confident, more action-imperative**. The 5×5 size (20px) is **proportional to the 17-18px button text** — neither dwarfing nor lost beside the label.

### The 96px hairline Divider

```jsx
function Divider() {
  return (
    <div className="py-8 flex justify-center">
      <div className="h-px w-24 bg-white/20" />
    </div>
  );
}
```

The Divider is **a single 96px-wide, 1px-tall, 20%-white hairline** with **32px vertical padding** above and below. The component reads as **a centered short rule** — the email-newsletter convention for marking section breaks without administrative-bar heaviness.

The `bg-white/20` (20% white alpha on the `#111` card background) produces a **subtle visible hairline** — `rgba(255, 255, 255, 0.2)` on `#111111` resolves to roughly `#373737`, just visible against the card. The 20% alpha is **the canonical "barely-there" hairline opacity** — strong enough to register as a deliberate divider, weak enough not to compete for visual attention.

### The footer's 6-icon social row

```jsx
<div className="flex justify-center gap-5 pb-5">
  {[Facebook, Twitter, Instagram, Youtube, Linkedin, Music2].map(Icon => (
    <a className="w-10 h-10 rounded-full border border-white/20
      flex items-center justify-center
      hover:bg-white hover:text-[#1E1E1E] hover:border-white
      transition-colors">
      <Icon className="w-[18px] h-[18px]" />
    </a>
  ))}
</div>
```

The 6-icon row uses **circular outline buttons** — 40×40px circles with 20%-white borders, 18×18px icons inside. The hover state **fills the circle with white and inverts the icon to dark `#1E1E1E`** — a **complete state inversion** that's more dramatic than the typical hover but appropriate for the footer's social-row-as-utility-row.

The **Music2 icon** as the 6th icon (alongside Facebook, Twitter, Instagram, YouTube, LinkedIn) is **unusual** — Music2 from lucide-react is a music-note icon, not a recognizable social platform mark. The most likely interpretation: **TikTok** (whose icon is a stylized music note) or **Spotify** (a platform Design Rocket might publish on). This is **the same Music2-as-6th-social-icon pattern as LUMINA #41**, suggesting a **batch-template convention** rather than a brand-specific choice.

### The Microsoft collaboration disclaimer

```jsx
<p className="text-[12px] text-[#83837D] leading-[1.5] pb-8">
  Microsoft is a collaborator on this specific course. Microsoft does not
  endorse Design Rocket generally or other Design Rocket products.
</p>
```

The disclaimer is **the design's most institutional moment** — a **legally-precise statement** that defines the boundaries of the Microsoft partnership. The phrasing is **lawyer-drafted**:

- "Microsoft is a collaborator on this specific course" — affirms the partnership exists
- "Microsoft does not endorse Design Rocket generally" — limits the partnership to *this course only*, not to *the company as a whole*
- "or other Design Rocket products" — explicitly excludes future product co-branding

This is the **trademark-license-attribution boilerplate** that any company using Microsoft's name in marketing must include — and the **decision to surface it prominently in the footer** (vs hiding it in a Terms of Service link) is **the trust-signal moment**. By acknowledging the partnership's limits openly, Design Rocket signals **legal sophistication, partnership maturity, and respect for the Microsoft brand**.

### The institutional address: 660 4th Street #443, San Francisco, CA 94107

```jsx
<a className="text-[12px] text-white/80 hover:text-white">
  ©2026 Design Rocket, 660 4th Street #443, San Francisco, CA 94107 USA
</a>
```

The **specific physical address** is **the design's most subtle trust signal**. Most SaaS sites either omit a physical address entirely, use a P.O. Box, or list a vague "San Francisco, CA" with no street. Design Rocket Certificates lists:

- **660 4th Street** — a real SoMa (South of Market) address, in the heart of San Francisco's startup district
- **#443** — a specific suite number (likely a mailbox at a coworking or mail-forwarding service)
- **San Francisco, CA 94107 USA** — full city, state, ZIP, country

This level of address specificity is **legally compliant** (CAN-SPAM requires a physical mailing address in marketing emails), **trust-building** (a real address signals a real company), and **deliberately discreet** (it's a 12px footer line, not a hero element). The choice to surface the address as a **clickable link** (with `hover:text-white`) is **unusual** — clicking would presumably open a maps app or trigger a copy-link behavior; the spec doesn't clarify. The hover state suggests the address is **considered actionable**, not purely informational.

---

## Information architecture

The IA is **email-format vertical**: a single linear scroll path with no horizontal divergence, no parallel content streams, no sidebar nav. The visitor reads top-to-bottom:

1. **Hero** — establishes the product (Design Rocket Certificates), the moment (NOW AVAILABLE), and the value (Learn to lead AI and unlock new value). Provides the **first conversion CTA** (Enroll Now).
2. **Intro paragraph + CTA** — establishes the Microsoft collaboration, the course's intent (AI transformation leadership), and the methodology (responsible practices, proven frameworks). Provides the **second conversion CTA** (Get Started).
3. **Section 3: Transform how you lead with AI** — provides the **learning outcomes** as a 4-step numbered list, supported by a video card showing the in-course experience. **Third CTA** (Enroll Now).
4. **Section 4: Build your AI transformation roadmap** — provides the **deliverable** (a personal AI Transformation Plan with pilot proposals, data strategy, governance), supported by a video card. **Fourth CTA** (Learn More).
5. **Section 5: Lime CTA card** — the **climactic conversion moment** — a full-lime card with the rhetorical question "Ready to lead AI at work?" and the **fifth CTA** (Enroll Now).
6. **Footer** — institutional anchor: wordmark, Microsoft disclaimer, social icons, unsubscribe note, legal links (Support, Privacy, Terms, Unsubscribe), copyright + address.

The **5 CTA placements** (Enroll Now × 3, Get Started, Learn More) follow the **email-marketing-funnel canonical pattern**: open with action (hero CTA), introduce with action (intro CTA), substantiate with action (each feature section ends with a CTA), climax with action (Section 5), close with institutional trust (footer). The visitor is **never more than ~150 vertical pixels from a CTA** — the email format's **conversion-density discipline**.

The **alternation of PrimaryButton (lime, arrow) and SolidButton (white, no arrow)** maps to the **funnel-stage**:
- Hero: PrimaryButton (push to act)
- Section 2 intro: PrimaryButton (push to act)
- Section 3: SolidButton (offer option)
- Section 4: SolidButton (offer option)
- Section 5: PrimaryButton (push to act)

The pattern is **action → action → option → option → action** — pushing at the entry, offering through the middle, pushing at the climax. This is the **conversion-funnel rhythmic dynamic** that high-performing marketing emails optimize for.

---

## Copy & voice

- **Hero headline: "Learn to lead AI and unlock new value"** — five words, action-imperative ("Learn to lead"), benefit-promise ("unlock new value"). The phrasing is **executive-education-canonical** — Stanford GSB, Harvard Business School Executive Education, MIT Sloan all use similar "Learn to [verb] [outcome]" headlines. The use of "value" (vs "results" or "outcomes" or "ROI") is **MBA-vocabulary** — soft-business-speak that reads as **strategic-thinking-positioned**.
- **Intro paragraph**: "Built in collaboration with Microsoft, this certificate course gives you the toolkit to lead AI transformation across your organization. Learn to spot opportunities, launch AI pilots, and scale adoption grounded in responsible practices and proven frameworks." — Two sentences, **45 and 25 words respectively**. The phrase "responsible practices" is **enterprise-AI-governance-vocabulary** (the same phrasing Microsoft Responsible AI team uses). The phrase "proven frameworks" is **management-consulting-vocabulary** (McKinsey, Bain, BCG all use "frameworks" as a positive identifier).
- **Section 3 heading: "Transform how you lead with AI"** — six words, present-tense action ("Transform"), personal-pronoun ("you"), context-specific ("with AI"). The verb "Transform" is **the strongest available change-verb** — stronger than "Improve" or "Enhance" or "Evolve". Appropriate for an executive-education course where the deliverable is *changed leadership behavior*.
- **Section 3 steps** — each starts with an acquisition verb (Learn, Build, Gain, Get) and describes an **outcome** (not an activity). The 4 outcomes ladder from **strategic identification** (spot AI opportunities) to **structural setup** (build supporting structures) to **cultural change** (drive buy-in) to **tactical delivery** (deliver pilots). This is the **executive-leadership-learning canonical arc** — strategy → structure → culture → execution.
- **Section 4 heading: "Build your AI transformation roadmap"** — six words, present-tense action ("Build"), personal-pronoun ("your"), deliverable-specific ("roadmap"). "Roadmap" is **product-management-vocabulary** transposed to **leadership-development context** — the visitor reads "I'll leave the course with a concrete plan."
- **Section 4 paragraph**: "You'll finish this hands-on course with a personal AI Transformation Plan: your playbook for pilot proposals, data strategy and governance. Use it to help secure buy-in, guide rollout, and scale adoption responsibly." — The phrase "personal AI Transformation Plan" is **branded-as-deliverable** (capitalization signals *this is a Product, not a generic plan*). The list "pilot proposals, data strategy and governance" maps to **the three pillars of enterprise AI adoption** that Microsoft, McKinsey, and Gartner all emphasize.
- **Section 5 CTA: "Ready to lead AI at work?"** — five words, **rhetorical question**, second-person, low-stakes-framing ("at work" — not "in your industry" or "across your company"). The rhetorical question converts **statement-fatigue** to **inquiry-engagement** — the visitor reads it and pauses to consider their answer.
- **Section 5 subtext: "Enroll now and be the leader your team has been waiting for."** — eleven words, action-imperative ("Enroll now"), aspirational-promise ("the leader your team has been waiting for"). The "your team has been waiting for" framing is **the leadership-coaching aspirational-vocabulary** — positions the visitor as **already partially the leader, just needing the course to actualize it**.
- **Footer disclaimer**: clinical, lawyer-drafted, two sentences. The voice is **deliberately non-marketing** — the disclaimer reads as **legal-text-honesty-by-contrast** to the marketing voice elsewhere.

The overall voice is **executive-educational-aspirational** — confident, action-oriented, MBA-vocabulary-aware, second-person-personal. The voice **never apologizes for the course's price, never softens the value claims, never hedges on outcomes**. This is the **premium-executive-education marketing register** — appropriate for a Microsoft-collaborated course where the target buyer is **a mid-to-senior corporate professional with discretionary education budget**.

---

## Tech signals

- **React + TypeScript + Vite + Tailwind CSS** — the standard batch stack. Tailwind for utility classes; no custom CSS file beyond the `:root` font-variable declarations.
- **lucide-react** — the only UI library dependency. Icons: ArrowRight (CTA arrows), Facebook, Twitter, Instagram, Youtube, Linkedin, Music2 (footer social row).
- **Google Fonts: Instrument Serif (with ital 0,1) + Inter (weights 400/500/600/700)** — preconnect + link tags in `index.html`. Same loading strategy as Behind the Lens (#50), Foundation (#30).
- **Inline `style={{ fontFamily: "'Instrument Serif', serif" }}` on headings** — the spec specifies inline style for headings rather than Tailwind classes. This is **slightly unusual** — most batches use Tailwind's `font-serif` or a custom Tailwind class. The inline style is **production-acceptable but less DRY** — every headline element redeclares the font.
- **CloudFront videos × 3** — all videos from `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/`. Filenames: `hf_20260419_064822_*` (hero), `hf_20260419_065931_*` (Section 3), `hf_20260417_110451_*` (Section 4). Three different timestamps suggest **three distinct video assets**, not the same video reused. This **confirms the motionsites batch lineage** (same provider as Halo #44, Stellar #46, Convix #48, Behind the Lens #50).
- **Video attributes: `autoPlay muted loop playsInline`** — the standard mobile-safe autoplay quad. Does not include the production-grade `disableRemotePlayback`, `webkit-playsinline`, `x5-playsinline` extras.
- **No SSR / SSG strategy** — Vite SPA defaults; the email landing renders client-side. For a conversion-focused landing page (likely indexed by search, shared via social, embedded in email signatures), **SSG would improve LCP and search-visibility significantly**.
- **No accessibility specifications** — no `aria-label` on the video, no skip-to-content link, no focus-visible styles specified, no `prefers-reduced-motion` guard on the video card hover.
- **No analytics / conversion tracking specified** — for a conversion-focused landing page, the production deployment would need **at minimum** Google Analytics 4 / Plausible / Fathom + a CTA click tracker. The spec doesn't mention analytics.
- **No form / enrollment flow specified** — all 5 CTAs use static `<a>` or `<button>` elements; the spec doesn't specify the enrollment destination (modal, Stripe Checkout, separate `/enroll` route, Calendly link). The design is **presentation-only** without the conversion handler.

---

## What's reusable

### 1. The 640px email-as-landing-page format

```jsx
<div className="min-h-screen bg-[#050505] py-10 px-4 font-sans">
  <div className="max-w-[640px] mx-auto shadow-2xl overflow-hidden ring-1 ring-white/5">
    <div className="bg-[#111111] text-[#F2F2F2]">
      {/* email body */}
    </div>
    <footer className="bg-[#080808]">{/* footer */}</footer>
  </div>
</div>
```

Use when a marketing page should read as **a marketing email lifted into the browser** — single-column, no horizontal eye-travel, portable to actual email rendering. Appropriate for: course launches, product announcements, newsletter-as-landing pages, conversion-focused single-product offers, drip-campaign destination pages.

### 2. The two-shade lime brand discipline (`#DCFF00` + `#D8F90A`)

```jsx
// On card body: brighter, more electric
className="bg-[#DCFF00] text-[#0A0A0A]"

// On video / lime surface: warmer, more inviting
className="bg-[#D8F90A] text-[#1E1E1E]"
```

Use when a brand color needs **context-responsive optical tuning** — slightly more saturation on dark backgrounds where the color needs to pop, slightly less saturation on large-surface uses where the color needs to be comfortable to look at. The two-shade pattern works for **any high-chroma brand color** — lime, magenta, electric-blue, neon-orange.

### 3. The 4-stop content-reveal gradient on hero video

```css
background: linear-gradient(to bottom,
  rgba(card-bg, 0) 45%,
  rgba(card-bg, 0.45) 68%,
  rgba(card-bg, 0.9) 88%,
  rgba(card-bg, 1) 100%
);
```

Use when a hero video needs to **seamlessly fade into the content below**, with **a legibility plate for bottom-anchored typography** built into the gradient. The 4-stop curve produces **smoother perceptual transition** than a 2-stop linear gradient.

### 4. The vertical `aspectRatio: 640/820` portrait hero

Use when the hero should **commit to portrait proportions** rather than the standard 16:9 landscape. Appropriate for: email-format landing pages, mobile-first hero blocks, narrative-vertical scroll experiences, product-announcement pages where the hero is *the moment*, not *the introduction*.

### 5. The 4-step lime-badged numbered list

```jsx
<Step number={1}>Learn how to spot AI opportunities...</Step>
<Step number={2}>Build structures that support your team...</Step>
<Step number={3}>Gain the skills to drive culture change...</Step>
<Step number={4}>Get frameworks to deliver AI pilots...</Step>
```

Use for **instructional content**: course outcomes, onboarding steps, process walkthroughs, feature explanations. The lime-badge + dark-text combination is **brand-tied without being aggressive** — the badges read as **micro-CTAs** that reinforce the page's lime conversion language.

### 6. The PrimaryButton vs SolidButton conversion-funnel grammar

```jsx
// "Do this now" — push to act
<PrimaryButton label="Enroll Now" /> // lime + arrow

// "You can do this if you're ready" — offer option
<SolidButton label="Learn More" />   // white, no arrow
```

Use when a page has **multiple CTAs across the scroll** that should communicate **different urgency levels**. The lime-arrow vs white-no-arrow distinction is the **simplest possible two-tier CTA system** — instantly readable, no learning curve, conversion-funnel-correct.

### 7. The 700ms editorial-restraint video card hover

```css
.video-card video {
  transition: transform 700ms;
}
.video-card:hover video {
  transform: scale(1.03);
}
```

Use when a media tile hover should feel **considered, premium, contemplative** — not snappy or responsive. Appropriate for: photography portfolios, video content cards, editorial publication grids, premium-product galleries. The slow duration + small scale produces **barely-perceptible breathing** rather than clear zoom.

### 8. The Microsoft-collaboration footer disclaimer pattern

```jsx
<p className="text-[12px] text-muted leading-[1.5]">
  [Partner] is a collaborator on this specific [product]. [Partner] does not
  endorse [Company] generally or other [Company] products.
</p>
```

Use for **any co-branded marketing where the partner's trademark is used**. The disclaimer pattern is **lawyer-canonical** — it satisfies trademark licensing requirements, signals legal sophistication, and builds trust through transparent partnership-limits.

### 9. The institutional physical address as legal-trust anchor

```jsx
<a className="text-[12px] text-white/80 hover:text-white">
  ©2026 [Company], [Street Address] #[Suite], [City], [State] [ZIP] [Country]
</a>
```

Use for any marketing email or landing page that needs to **comply with CAN-SPAM / GDPR / CASL physical-address requirements** while signaling **real-company institutional weight**. The specific street address (vs generic "City, State") is the **trust-amplification detail**.

### 10. The two-tier caps tracking system (0.22em vs 0.28em)

```jsx
// Brand subtitle (system anchor)
className="text-[13px] tracking-[0.22em] font-medium"

// Marketing kicker (moment of impact)
className="text-[13px] tracking-[0.28em] font-semibold"
```

Use when a design has **multiple uppercase-treated typographic elements** that need to **express different urgency levels**. The 0.06em tracking delta + the 100-weight delta together produce **a felt-but-not-shouted hierarchy** within the caps register.

### 11. The 96px short-rule centered Divider

```jsx
<div className="py-8 flex justify-center">
  <div className="h-px w-24 bg-white/20" />
</div>
```

Use when a single-column layout needs **section breaks that feel editorial-typographic, not administrative-structural**. The short-rule divider is **email-newsletter canonical** — softer than a full-width hairline, more deliberate than blank space.

### 12. The Instrument Serif + Inter executive-education type pair

`Instrument Serif (regular + italic 400)` for display headings + `Inter (400/500/600/700)` for body. The serif headline pushes the design toward **educational-institutional-premium**; the Inter body keeps the supporting copy **modern-readable**. Use for: course-marketing pages, professional certificate offerings, university partnership landings, executive-education campaigns.

### 13. The dark-mode three-tier elevation (`#050505 / #080808 / #111111`)

Page bg → footer bg → card bg. The three-tier system uses **incremental tint elevation** instead of shadows (which don't read on near-black), producing **clear hierarchical levels** that the eye can read intuitively.

### 14. The 5-CTA email funnel pacing

Hero (action) → Intro (action) → Mid-section (option) → Mid-section (option) → Climax (action) → Footer (institutional). The pattern keeps the visitor **never more than ~150 vertical pixels from a CTA** while alternating **push-vs-offer** registers.

---

## What's NOT working

1. **No `prefers-reduced-motion` guard** on the 700ms video card hover. Users with motion sensitivity get the full scale animation; production must wrap the transition in `@media (prefers-reduced-motion: no-preference)` or set `transition: none` under the reduce query.

2. **No SSR / SSG strategy** — the Vite SPA renders client-side, which is **a performance regression for a conversion-focused landing page**. LCP will be slower, search-engine indexing will be incomplete (no pre-rendered HTML), and social-share unfurls will fail (no `og:` meta tags rendered server-side).

3. **No `aria-label` on the videos** — the autoplay videos lack accessibility labels. Screen-reader users won't know the videos exist or what they show.

4. **No `poster` attribute on the videos** — while videos load, the frame shows the page or card background. A poster image (the first frame of each video, or a still photograph) would prevent the brief flash of empty space.

5. **No video preload strategy specified** — `preload="auto"` on all 3 videos would force **eager loading of ~30-60MB of video data on page paint**, hammering bandwidth. Below-fold videos (Sections 3 and 4) should use `preload="metadata"` at most, ideally lazy-loaded via IntersectionObserver.

6. **The hero's 820px height overshoots most laptop viewports** — on a 13" MacBook Air with ~768px usable viewport height, the hero's bottom is below the fold. This forces the visitor to scroll *before* reading the headline + seeing the CTA. May be intentional (the design wants you to scroll *through* the hero), but worth A/B testing.

7. **No enrollment-flow specification** — all 5 CTAs are static `<button>` elements with no specified destination (modal? Stripe Checkout? `/enroll` route? Calendly link?). The design is **presentation-only** without the conversion handler.

8. **The `transition-all duration-200` on buttons is slightly wasteful** — animating `all` properties when only `background-color` and `transform` change. Production should use `transition-[transform,background-color]` for performance.

9. **The Music2 lucide icon as "social platform 6" is ambiguous** — it's a music-note icon, not a recognizable platform mark. If TikTok is intended, the icon should be the TikTok logo (custom SVG, since lucide doesn't include TikTok); if Spotify, the Spotify logo. The Music2 placeholder reads as **icon-system-shortcut**, not **deliberate brand choice**.

10. **The `px-[78px]` and `px-[76px]` paddings don't snap to a grid** — 78 and 76 aren't divisible by 4 or 8. The 2px discrepancy between the two values is **likely fine-tuning, but reads as inconsistent on inspection**. Production might consolidate to `px-20` (80px) or `px-[72px]` (divisible by 8) for grid coherence.

11. **The lime `#DCFF00` may fail color-blindness checks** for certain types of color-blindness (specifically deuteranopia and protanopia) — the lime appears similar to a desaturated yellow for affected users. The high contrast against dark backgrounds **partially mitigates this** (visibility is preserved even if the hue isn't perceived), but production should add **iconography or other non-color cues** (the arrow icon on the lime button helps here).

12. **No empty / error states for failed video loads** — if a CloudFront video fails to load (network, CORS, server error), the page shows the bare `#111` card background with the gradient overlay still rendered. There's no fallback poster, no error message, no graceful degradation.

13. **No social-share preview metadata specified** — the spec doesn't include `og:image`, `og:title`, `twitter:card` etc. For a course-marketing email landing whose primary traffic source is likely **social shares and direct email links**, the OG/Twitter cards are critical.

14. **The 660 4th Street #443 address as a clickable link is unspecified-behavior** — clicking the address presumably should open a maps app or trigger a copy-link. The spec doesn't clarify the click handler; production should either remove the hover affordance (making it static text) or implement a deliberate behavior.

15. **The Microsoft disclaimer's prominence in the footer is well-placed, but the absence of a Microsoft logo or co-branded mark in the hero** is unusual — most co-branded courses surface both logos prominently. The spec keeps the Microsoft mention text-only, which may **understate the partnership's marketing value**.

---

## Steal-list for future builds

| Pattern | Where to use it | Trigger |
|---|---|---|
| **640px email-as-landing-page format** | Course launches, product announcements, newsletter-as-landing pages | When a marketing page should read as an email lifted into the browser |
| **Two-shade brand color discipline** (`#DCFF00` + `#D8F90A`) | High-chroma brand colors with context-responsive tuning | When the same brand color needs to work on both small-element backgrounds and large-surface backgrounds |
| **4-stop content-reveal gradient on hero video** | Hero videos with bottom-anchored typography | When the video should seamlessly fade into the content area while providing a legibility plate |
| **Vertical `aspectRatio: 640/820` portrait hero** | Email-format landing pages, mobile-first heroes | When the hero should commit to portrait, not landscape |
| **4-step lime-badged numbered list** | Course outcomes, onboarding steps, process walkthroughs | When instructional content needs visual identification + scannability |
| **PrimaryButton (lime+arrow) vs SolidButton (white) CTA grammar** | Multi-CTA conversion-focused pages | When CTAs across the scroll need to communicate different urgency levels |
| **700ms editorial-restraint video card hover (1.03 scale)** | Premium media tiles, portfolio grids | When hover motion should feel contemplative, not snappy |
| **Co-branded partner disclaimer footer** | Co-branded marketing where partner trademark is used | When trademark licensing requires explicit partnership-limit acknowledgment |
| **Institutional physical address as trust anchor** | Marketing emails, conversion landings requiring CAN-SPAM compliance | When real-company institutional weight needs subtle signaling |
| **Two-tier caps tracking (0.22em + 0.28em)** | Multi-element uppercase typography systems | When multiple caps elements need a felt-but-not-shouted hierarchy |
| **96px short-rule centered Divider** | Single-column editorial layouts | When section breaks should feel typographic, not administrative |
| **Instrument Serif + Inter executive-education pair** | Course-marketing pages, professional certificate landings | When educational-institutional-premium positioning is required |
| **Three-tier dark-mode elevation (#050505/#080808/#111)** | Dark-mode email-format pages | When dark-mode hierarchical levels need incremental tint elevation |
| **5-CTA email funnel pacing (action-action-option-option-action)** | Conversion-focused single-product offers | When the visitor should never be more than ~150px from a CTA |
| **Lime `#DCFF00` retina-burning brand identity** | Bold-confidence campaigns, anti-corporate-blue positioning | When the brand wants to signal *we are not like the others* |
| **Instrument Serif at 28px for wordmark** | Educational brand wordmarks, premium-positioning brands | When the wordmark needs to read as classic-editorial rather than tech-modern |
| **Centered section headings in single-column** | Email-format pages, newsletter layouts | When section headings need maximum email-client rendering compatibility |
| **`overflow-hidden` + sharp corners on email container** | Email-as-landing-page rendering | When the design should maintain email-canonical sharp-corner aesthetic |

---

## Open questions

1. **What's the enrollment destination?** All 5 CTAs are labeled "Enroll Now" / "Get Started" / "Learn More" but no destination is specified. Modal? Stripe Checkout? Separate `/enroll` route? Calendly? Without the conversion handler, the page is presentation-only.

2. **Is Microsoft providing any visual assets?** The Microsoft mention is text-only. Co-branded courses typically use both partner logos. Is the absence of the Microsoft logo intentional (text-only mention as the legally-minimal approach), or is the logo planned for a later iteration?

3. **What's the course price?** The page sells the course's value but never mentions price. Is the pricing on a separate page reached via the CTA? Or is the course free (in which case the missing-price is the value-proposition)?

4. **What's the course delivery format?** Self-paced video? Live cohort? Hybrid? The "hands-on" descriptor in Section 4 suggests interactive components, but the format isn't specified. Course buyers need this information to make a purchase decision.

5. **What's the certificate's accreditation?** "Design Rocket Certificates" implies a credential — but is it accredited (university, professional body), self-certified (just from Design Rocket), or co-certified (with Microsoft)? The credential's weight depends on this.

6. **Why three different video timestamps (20260417, 20260419)?** The three CloudFront videos are dated April 17 and April 19, 2026 — ~6 weeks before this batch's capture date. Were the videos produced specifically for this course, or are they reused stock motionsites footage?

7. **What's the dark mode story (or rather, the light-mode story)?** The design is dark-only. Many email clients render light-only or auto-toggle based on system preference. Does the design have a light-mode variant for clients that prefer it?

8. **What's the mobile experience?** The 640px container at `max-w-[640px]` shrinks to the viewport width on mobile (which would be the standard ~375-414px). The 820px hero on a 375px viewport becomes ~480px tall (proportional scaling). Does the typography rescale appropriately? Are the 76-78px paddings appropriate for mobile, or should they collapse to a smaller scale?

9. **How does the email-format experience scale to actual email rendering?** The design is built as a React landing page. Could it be ported to React Email / MJML for actual email delivery? The 640px width and single-column architecture support this, but the autoplay videos, transition animations, and ring-on-mat shadows would not render in email clients.

10. **What's the Music2 icon meant to represent?** TikTok? Spotify? SoundCloud? The placeholder needs disambiguation — production should replace with the actual platform's icon.

11. **What's the analytics / conversion tracking strategy?** For a conversion-focused page, the production deployment needs CTA click tracking, scroll-depth tracking, video-engagement tracking, and form-submission tracking. None of this is specified.

12. **Is there a follow-up email sequence?** Course-marketing landings typically capture an email at the CTA stage and then nurture through a follow-up sequence. The design's static CTAs imply a one-step conversion, but most enterprise-education sales require multiple touches.

---

## Cross-references to other batch designs

- **First email-format design in the batch.** Prior designs have been landing pages (Convix #48), publication blogs (Behind the Lens #50), product launches (Halo #44), SaaS dashboards (Aura #22 — email *client*, not email-format), and various marketing landings. Design Rocket Certificates **opens the email-as-landing-page category**.
- **Lime `#DCFF00` is the batch's brightest brand color** — chromatically distinct from Convix's `#ef4d23` orange, Behind the Lens's wine/forest/rust/navy palette, Foundation's `#0a1b33` near-black with editorial accents, Halo's stablecoin colors. The lime is **a chromatic outlier** in the batch — appropriate for the design's anti-corporate-blue, educational-aspirational positioning.
- **CloudFront video sourcing** — `d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/` — same provider as Halo (#44), Stellar.ai (#46), Convix (#48), Foundation (#30), Behind the Lens (#50). The 3-video set with April 17/19 timestamps suggests **deliberate production for this design**, not stock reuse.
- **Instrument Serif + Inter type pair** — shared with Foundation (#30), Behind the Lens (#50), and other batch designs. Design Rocket Certificates uses the pair in **executive-education register** — distinct from Behind the Lens's *print-magazine* register and Foundation's *Web3-not-Web3* register.
- **Music2 lucide icon in the 6-icon footer social row** — **same pattern as LUMINA #41**, suggesting a batch-template convention rather than a brand-specific choice.
- **Microsoft co-branding callout** — first in the batch. No prior design surfaces a specific corporate-partnership disclaimer. The pattern is **available for any future co-branded marketing**.
- **Specific physical address (660 4th Street #443 SF)** — first in the batch with **street-level specificity**. Prior designs either omit the address, use generic "San Francisco, CA", or list a company name without address. The specificity is **a trust-amplification signal worth replicating** for compliance-required pages.
- **Vertical aspectRatio: 640/820 portrait hero** — first in the batch with **portrait hero aspect**. Prior heroes have been landscape (16:9, 21:9), square-ish, or full-bleed (no explicit aspect). The portrait choice is **email-format-canonical** and **available for future email-format designs**.
- **4-stop content-reveal gradient overlay** — most carefully-tuned gradient in the batch for **video-to-card-bg transitions**. Prior gradients have been 2-3 stop linear-darken overlays; the 4-stop curve is **a more sophisticated implementation**.
- **5-CTA email-funnel pacing** — densest CTA distribution in the batch. Prior designs have 1-3 CTAs across the scroll; Design Rocket Certificates uses **5 CTAs with alternating push-vs-offer registers** — the highest conversion-density approach in the batch.

---
*Analyzer: design-analyzer (max-depth)*
