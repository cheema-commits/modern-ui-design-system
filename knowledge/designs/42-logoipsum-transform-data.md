# Design #42 — Logoipsum (Transform Data Quickly — AI Search Hero)

**Batch position:** 42 of 55 (originally numbered #46 in user paste)
**Component scope:** Full-viewport hero with looping CloudFront video background, four-typeface stack, an `AI search input` as the centerpiece, and freemium credit metering shown on the chrome of the input
**Stack inferred:** React + Tailwind CSS (custom utility classes implied), four Google-Fonts families (`Schibsted Grotesk` + `Inter` + `Noto Sans` + `Fustat`), Lucide-style inline SVGs, custom `requestAnimationFrame`-driven video fade-loop
**Background medium:** Looping CloudFront MP4 (`d8j0ntlcm91z4.cloudfront.net/.../hf_20260329_050842_be71947f-f16e-4a14-810c-06e83d23ddb5.mp4`), sized 115% width × 115% height, anchored top-center
**Brand color (accent):** `rgba(90,225,76,0.89)` — vivid translucent green for the "Upgrade" pill; **first appearance of this exact green in the batch**
**The point:** A landing hero where the *demo is the demo* — the centerpiece isn't a hero image, a dashboard mockup, or a kinetic moment. It's a translucent **AI prompt box** (728 × 200, rounded 18, backdrop-blurred over the video) carrying ChatGPT-grade affordances: credit balance, model attribution, attach/voice/prompt buttons, character counter, dark submit-arrow. The page invites you to type, not to click. Conversion *is* the first interaction.

---

## First impression

The page opens to a 115%-sized video peeking over the top of the viewport, fading in via a 250ms `requestAnimationFrame` curve — not a CSS transition, a hand-written JS fade. A thin nav row sits across the top with `120px` of horizontal padding (premium-wide, deliberately distant from the edge). Below the nav, the eye finds a tiny "✦ New · Discover what's possible" badge, then a giant `Transform Data Quickly` headline in Fustat Bold at 80px with tracking pulled to **-4.8px** (≈-6% of size — *aggressive* negative tracking, even for a sans display). A 20px gray subtitle holds the line below it. And then, where the standard SaaS hero would put a pair of CTAs, this design plants a **dark translucent rounded card 728px wide and 200px tall** that looks exactly like ChatGPT's prompt box. Inside: a `60/450 credits` counter with a green `Upgrade` pill on the left, a `Powered by GPT-4o` badge on the right, a white inset input with `Type question…` placeholder and a black circular arrow submit, three rounded gray action chips (Attach / Voice / Prompts) on the bottom-left, and a `0/3,000` character counter on the bottom-right.

The composition is doing a single, decisive thing: **fusing the landing hero with the product UI**. There's no "Try it free" button, no "Book a demo" button. The input *is* the CTA. The credit counter announces the freemium model before you've even typed. The model attribution announces the AI-native positioning before you've scrolled. The page declares — in the same 200px of vertical real estate — *what the product is*, *how the pricing works*, and *what the next interaction will be*. From the modern-web foundation: "AI-native interfaces — chat-as-primary-UI, command-bar centerpiece. Works when: the product is AI (don't fake it)." Logoipsum doesn't fake it — the hero *is* the product surface.

The second-order signal is the **four typefaces in one viewport**. Most batch designs hold to two faces (Aethera #04 — Instrument Serif + Inter; Nexora #40 — Instrument Serif + Inter; even DesignPro #38 stayed at two). Logoipsum stacks four: **Schibsted Grotesk** for nav and microcopy, **Inter** for the badge, **Fustat** for the headline and subtitle, **Noto Sans** as fallback (likely CJK / extended-glyph coverage). This is the most fonts in any single design in the batch, and each font is *role-assigned* — not decorative variation. The typography foundation explicitly warns: "Three or more typefaces on one site (display + body + mono is already the limit)." Logoipsum violates this on purpose, with role discipline, and that's the design choice worth dissecting.

---

## Layout & composition

The page is a **single full-viewport hero** with the video pinned behind everything at `inset-0`, then a content layer ordered top-down: nav → badge → headline → subtitle → search box. There's no scroll narrative implied by the brief — this is a one-screen statement.

**Outer container:**
- Video layer: `absolute` with `width: 115%`, `height: 115%`, horizontally centered, anchored to top via `object-position: top`. The 115% oversize is deliberate — guarantees the video covers the viewport even on aspect ratios where 100% would leave a sliver. Anchoring to top means motion stays in the upper third of the frame as the viewer scrolls (if scrolling existed).
- Content layer: relative, above the video, with the hero pulled up `-50px` via `-mt-[50px]` (a negative margin that drags the entire hero column above its natural flow position). This is the *exact same trick* DesignPro #38 used to slot the hero closer to the navbar than the spacing scale would naturally allow.

**Horizontal padding:** `120px` on left and right. This is *unusually wide* — most SaaS heroes sit at 48–80px. From the layout foundation: "Max content width: typically 1280–1440px (wider feels editorial; tighter feels SaaS)." 120px of padding at a 1440px viewport leaves a 1200px content well — comfortably editorial. The wide margins signal *premium* / *uncrowded* / *patient* — the same air-around-the-content feeling that Family.co and Anthropic use to communicate confidence.

**Nav row:** `120px horizontal × 16px vertical`. The vertical padding (16px) is tight for a 16px font (read: ~48px nav height total — short and sharp). Left: `Logoipsum` wordmark in Schibsted Grotesk SemiBold 24px with **-1.44px tracking** (-6% — same aggressive negative as the headline, scaled to the wordmark's size). Right block: five menu items (`Platform`, `Features ▾`, `Projects`, `Community`, `Contact`), then two CTAs — a transparent "Sign Up" (82px wide) and a black-filled "Log In" (101px wide, white text). The width difference (82 vs 101) is the kind of pixel-level dial-in that marks a hand-tuned spec rather than auto-sized buttons.

**Vertical rhythm of the hero stack:**

| Gap | Value | Why |
|---|---|---|
| Nav → Hero | `60px` | Generous gap; the hero is *given air* below the navbar |
| Badge → Headline | `34px` | Substantial — signals the badge and headline are *separate sentences* |
| Headline → Subtitle | `34px` | Same value; tight semantic pairing |
| Subtitle → Search box | `44px` | Largest gap — the search box is *its own zone* |

The 34/34/44 escalation is the layout foundation's *"Hierarchy lives in spacing, not size"* principle applied with discipline. The two `34px` gaps create a unified header unit (badge + title + subtitle), and the wider `44px` gap signals "you've left the headline zone, now you're in the action zone." No size change is needed — the spacing does the work.

**Search box dimensions:** `728px max-width × 200px height × rounded 18px`. 728px is *just narrower* than the typical reading width (typography foundation: "60–70ch is ideal"). At 16px body, 70ch ≈ 770px — so 728px sits at ~66ch, the right pocket for a wide-but-readable input. The 200px height accommodates the three-row internal structure (credits row + main input row + actions row) without crowding. Rounded `18px` corners are *softer than the standard SaaS 12px* — they push the box toward a *consumer-app feel* (think Notion AI, ChatGPT's input box), away from a *corporate input field*.

**Internal grid of the search box:**
```
┌──────────────────────────────────────────────────┐
│ 60/450 credits · [Upgrade]    [✦] Powered by GPT-4o │  ← Top row: meta
├──────────────────────────────────────────────────┤
│ ┌──────────────────────────────────────┐ ┌────┐  │
│ │ Type question…                       │ │ ↑  │  │  ← Main: input + submit
│ └──────────────────────────────────────┘ └────┘  │
├──────────────────────────────────────────────────┤
│ [📎 Attach] [🎤 Voice] [🔍 Prompts]     0/3,000   │  ← Bottom: actions + count
└──────────────────────────────────────────────────┘
```

The three-row stack matches ChatGPT's prompt-box vocabulary exactly: model-state-row (top), input-row (middle), affordance-row (bottom). Anyone who's used a modern AI chat input recognizes the geometry on first glance — that's the *whole point* of the design choice. From the modern-web foundation: "AI-native interfaces — works when the product is AI (don't fake it)." Logoipsum mirrors the canonical AI-input layout so faithfully that the cognitive load to understand "what is this?" drops to zero.

---

## Typography — the four-face stack

This is the most ambitious type setup in the batch. Each face has one job.

### Role assignments

| Face | Weights loaded | Role | Where it appears |
|---|---|---|---|
| **Schibsted Grotesk** | 400/500/600/700 | UI chrome — nav, brand, microcopy | Logo (24/SemiBold/-1.44px), nav links (16/Medium/-0.2px), credits row (12/Medium, white) |
| **Inter** | 400/500/600/700 | Badge / labels | Badge "Discover what's possible" (14/Regular) |
| **Fustat** | 400/500/600/700 | Display + subhead | Headline "Transform Data Quickly" (80/Bold/-4.8px), subtitle (20/Medium/-0.4px) |
| **Noto Sans** | 400/500/600/700 | Fallback / extended glyphs | Likely registered but not visibly placed — covers CJK and rare-character fallback |

**Why this many?** Each face *does something the others can't do as well*. Schibsted Grotesk is a tight humanist grotesque designed by Henrik Kubel — modern, slightly editorial, looks "techy but warm" at small sizes (perfect for nav). Inter is the open-source workhorse — neutral, neverdistracting, ideal for short labels like the badge. Fustat is a more *expressive*, more *characterful* sans with a wider apertures than Inter — works at display sizes where character matters. Noto Sans is Google's universal fallback covering ~1,000 scripts — registered so the page survives an emoji, a Korean comment, or an Arabic name without falling back to system fonts mid-sentence.

The typography foundation says: *"Most sites use 2 weights total."* — and that's *weights*, not *families*. Logoipsum doesn't use many weights per face; it uses different *faces* for different *roles*. Schibsted Grotesk Medium 16 in the nav is not interchangeable with Fustat Medium 20 in the subtitle — they're different *typographic voices*. This isn't decoration; it's a system where each role has its dedicated voice.

### The Fustat Bold headline — the centerpiece

`Transform Data Quickly` — Fustat Bold, **80px**, **-4.8px tracking**, **line-height: none** (i.e., `line-height: 1`, leading equal to font size).

- **80px size:** Tailwind has no native `text-[80px]` — this is a custom value. 80px is the *sweet spot for a 3-word headline at 1200px container*: large enough to dominate, small enough that three words fit on one line without breaking. Compare to Aethera's 96px headline (longer phrase, needed more visual presence) and Nexora's 80px (also 3-word headline) — Logoipsum sits in the same display-size pocket as Nexora but with a *much more aggressive* typographic treatment.

- **-4.8px tracking:** This converts to **-6% of font-size** (4.8 / 80). The typography foundation gives the canonical scale: "*Tracking: -0.02em at 32px → -0.04em at 64px → -0.06em at 128px.*" -0.06em at 80px would land at roughly **-4.8px** — Logoipsum is exactly on the foundation's recommended curve *for 128px display type*, applied to an 80px headline. That's noticeably tighter than the curve calls for at this size. The choice signals confidence: Fustat Bold has wide apertures and tall x-height, so tightening to -6% closes the visual gaps between letters without sacrificing legibility. The result reads as *condensed without being condensed* — a dense, brand-confident headline.

- **line-height: none:** At 80px text on one line, `line-height: 1` means the line box is exactly 80px tall. This eliminates any extra leading above the cap-height. For a single-line headline, this is correct — extra leading would create dead space below the headline before the subtitle. For multi-line, it would crash descenders into ascenders. The choice commits to one-line rendering.

- **font-weight: 700 (Bold)** instead of the more common 500–600 for display. Most premium sites use Medium or SemiBold for display because Bold can read "shouty." Logoipsum chooses Bold because Fustat's Bold is *less shouty than Inter Bold or Geist Bold* — it stays elegant. The 80/Bold/-4.8px combo is the headline's full signature.

- **First Fustat in the batch.** Across all 41 prior designs, this is the first appearance of Fustat. It's a Google Fonts family released in 2023 — relatively new, less common than Inter or Geist. Choosing it is a small craft signal: the designer is browsing past the defaults.

### The subtitle

Fustat Medium, 20px, **-0.4px tracking** (-2%), color `#505050`. Two-line max with `max-width: 736px, width: 542px`. The dual-width spec is a subtle craft move: `max-width` caps the line length at 736px (about 60ch) for any future longer copy, but `width: 542px` constrains *this specific* subtitle to 542px so the line breaks roughly in the middle of the sentence. From the layout foundation: "*Letting line length exceed ~75ch for body — letting line length exceed ~60–70ch is ideal.*" Logoipsum lands at ~45ch — *tighter* than the canon — because the subtitle isn't body copy, it's a *display subhead*, and tighter line lengths read more deliberately.

### The badge

Inter Regular 14px. Dark background `#0e1311` with a star icon and "New" pill, plus light secondary text "Discover what's possible." The choice of Inter for the badge (not Schibsted Grotesk like the nav, not Fustat like the headline) is precise: the badge is a *system component* whose voice should be neutral. Inter is the neutralizer. From the foundation: "*Inter — open default; Display variant is for sizes above 28pt.*" At 14px, Inter (not Inter Display) is correct.

---

## Color

The palette is **near-monochrome + one vivid accent**:

| Token | Value | Use |
|---|---|---|
| Black text | `#000000` | Headline, log-in button bg, submit arrow circle |
| Gray text | `#505050` | Subtitle, gray-9 in a Radix sense |
| Light gray bg | `#f8f8f8` | Action chip backgrounds (Attach/Voice/Prompts) |
| Dark badge | `#0e1311` | New-announcement pill background |
| White | `#ffffff` | Page bg behind video, input field bg |
| Search box overlay | `rgba(0, 0, 0, 0.24)` | Translucent dark layer for the AI input box |
| Upgrade button | `rgba(90, 225, 76, 0.89)` | Vivid green pill — first appearance in batch |

### The translucent black `rgba(0, 0, 0, 0.24)` search box

24% black over the video. Low enough that the video shows through (motion peeks behind the input, giving the box *life*); high enough that white text on top stays legible. From the modern-web foundation: "*Glass / depth / surface — Works when there's a strong background (gradient or image) the glass can rest on.*" The video is the background; the glass rests on it. Crucially, this is *darkening* glass, not lightening glass — most glassmorphism uses translucent white. Logoipsum inverts: translucent black, white text on top. Inverted glass reads as a *dark UI panel floating over content*, exactly like ChatGPT's input on a light page.

### The `rgba(90, 225, 76, 0.89)` Upgrade green

`#5AE14C` at 89% alpha. Hue ≈ 113 (true green, leaning slightly toward yellow-green). Saturation high, lightness mid — vivid, almost neon. This is the *first* appearance of this exact green in the batch. Comparisons:
- Cursor's terminal-green is darker, more cyan
- Velorah's accent is purple
- Nexora's accent is indigo
- Most fintech "completion green" is desaturated (`#16a34a`-ish)

Logoipsum's green is *louder* — it's an **upsell color**, not a "success" color. The choice signals: "click this to spend money." The 89% alpha (not 100%) lets a sliver of the dark backdrop bleed through, softening the edge slightly. From the color foundation: "*The most underused pattern — a grayscale UI with one saturated hue for actions only.*" Logoipsum applies the discipline: the *only* saturated color on the page is the Upgrade button. Every other accent (the submit arrow, the dark badge, the action chips) is neutral.

### The Powered by GPT-4o badge

Right side of the credits row: a small AI-sparkle icon + "Powered by GPT-4o" in 12px white Schibsted Grotesk Medium. This is **explicit model attribution** — naming the underlying LLM in the hero chrome. Comparisons in the batch: Nexora #40 said "Now with GPT-5 support ✨" in a badge above the hero; Logoipsum says it inside the *input itself*, which is more product-honest. The choice positions the company as an *application layer on top of OpenAI*, not as a foundation-model competitor. This is a strategic disclosure — some AI startups hide the underlying model; some flaunt it. Logoipsum flaunts.

---

## Motion — the 250ms JS fade-loop

The motion design has exactly one moving element: the looping video background, with a **custom JavaScript fade system** (no CSS transitions).

### The fade-loop spec

- **250ms fade-in** on load and on loop restart, via `requestAnimationFrame`
- **250ms fade-out** when `0.55 seconds` remain before the video ends
- **`fadingOutRef` boolean** prevents re-triggering fade-out on repeated `timeupdate` events
- On `ended`: opacity → 0, **100ms delay**, `currentTime = 0`, `play()`, fade back in
- Each new fade cancels running animation frames (no competing animations)
- Fades resume from current opacity (no snapping)

### Why 250ms, faster than the batch's 500ms variants

Aethera #04, Asme v2 #09, Asme v3 #16 all use a **500ms** fade. Logoipsum cuts this in half to **250ms**. The 0.55s lead-time remains the same as the batch. The implication: with a 250ms fade-out triggered at 0.55s remaining, the video fades for less than half the lead window (0.25s of fading + 0.30s of held-zero), then loops. The viewer's brain experiences this as a *quicker recovery*, less of a held-black moment — the motion feels more *continuous* than the 500ms variants.

The motion foundation says: "*Duration: 150–400ms for UI, longer for narrative.*" 250ms is squarely in the UI range. Aethera's 500ms drifts into "narrative" — appropriate for an editorial brand. Logoipsum's 250ms keeps the video feeling like *live ambient texture*, not a separate cinematic moment. The shorter fade is consistent with the AI-input UX: this is a *product surface*, not a brand film.

### What the spec implies about the codebase

The fade is *not* `transition: opacity 250ms` in CSS. It's hand-written rAF, which means:
1. The author wanted **frame-accurate cancellation** when a new fade starts mid-fade (CSS transitions can't be cancelled mid-curve; they snap or interpolate to new values)
2. They wanted **resume-from-current-opacity** when interrupted (CSS transitions would snap)
3. They handled the **boolean re-entry guard** (`fadingOutRef`) explicitly because `timeupdate` fires ~4 times/sec and would otherwise re-trigger fade-out continuously

This is the same JS fade architecture as Asme v3 #16 and Aethera #04 — same author or same template — but with shorter timing. The pattern is reusable: any video-loop hero in the batch can adopt this exact fade system with a duration parameter.

### No other motion

No scroll-driven effects (single-screen page, no scroll). No CSS keyframes. No Framer Motion staggered entrances. No hover transitions specified (production gap). The page's *only* moving element is the video. From the motion foundation: "*Rule: if you removed this motion, would the user lose information? If yes, keep it. If no, cut it.*" The video communicates "this product is alive, AI-native, ambient" — removing it removes the AI-product feeling. Keep. Everything else: not specified, not needed.

---

## Interaction patterns

**The submit arrow circle.** Black circular button, 36px, with an up-arrow icon. ChatGPT-style submit. The choice of an up-arrow (not a paper-plane, not a right-arrow) is *exactly* ChatGPT's vocabulary — copied faithfully. The 36px size is large enough to tap on mobile, small enough not to dominate the input field visually.

**The three action chips.** Attach (paperclip), Voice (microphone), Prompts (search-icon for prompt library). All rounded `6px` (sharper than the 18px outer corner — a hierarchy signal where the outer container is "soft" and the inner controls are "precise"). Gray `#f8f8f8` background. This mirrors ChatGPT's input affordances and Claude's input affordances (Anthropic uses similar chips). The viewer's mental model is pre-loaded.

**The character counter `0/3,000`.** Bottom-right, 12px gray. The 3,000-character limit is a *real product constraint* — it tells the user what scale of query the model expects. ChatGPT's limit is ~4,096 tokens for input on most tiers; Claude's is much higher. 3,000 chars maps to ~750 tokens — a *short-query* product, signaling a focused use case (not "paste your novel," more "ask a question").

**The "60/450 credits" + Upgrade button.** A *freemium meter* in the hero chrome. The user sees, before any interaction, that they have 60 of 450 credits remaining. This is a hostile signal in most contexts — but in this design it works because (a) the green Upgrade button gives a clear escape valve, (b) it positions the product as *quantifiably constrained*, building credibility ("real product, real limits"), and (c) it primes the upsell early in the funnel. From a UX standpoint, this is bold — most landing pages hide pricing until the user is invested. Logoipsum surfaces it as part of the first impression.

**No specified hover states.** Production gap. The nav links, the Sign Up / Log In buttons, the search box action chips, the Upgrade button — all need hover treatment per the motion foundation's "*Hover: 120–200ms duration, properties: subtle scale (1.0 → 1.02), color shift, shadow lift.*" These aren't in the brief; assume production will add them.

**No specified focus states or `prefers-reduced-motion` handling.** Two more production gaps consistent with the rest of the batch.

---

## What this design teaches

1. **Four typefaces can work when each has a single job.** The foundation says two faces is the limit — Logoipsum violates this on purpose with role-discipline. Each face is *not interchangeable*. Schibsted Grotesk = UI chrome. Inter = labels. Fustat = display. Noto Sans = fallback. Break the rule when you have a reason; don't break it for variety.

2. **The hero CTA can be the product surface itself.** Instead of "Try it free" + "Book a demo," put the actual input. The freemium meter, the model attribution, the affordance chips — they all teach the product before the user clicks. Conversion *is* the first interaction.

3. **-6% tracking on display sans (Fustat Bold 80px → -4.8px) is the foundation's 128px-zone recipe applied at 80px** — aggressive but coherent because Fustat's wide apertures absorb the tightening.

4. **Wide horizontal padding (120px) signals premium.** Air around content is the cheapest premium signal there is. Use it when the brand can afford patience.

5. **Translucent black glass + white text inverts the standard glassmorphism move.** Most glass is translucent white over light backgrounds. Inverted glass (translucent black over a video) reads as a *floating dark UI panel* — perfect for chat inputs on light pages.

6. **Custom JS fades beat CSS transitions when you need cancellation, resumption from current state, and tight timing control.** 250ms rAF-driven fade with re-entry guards is the canonical pattern. Reusable across any video-loop hero.

7. **First green in the batch is a deliberate upsell color, not a success color.** When introducing a new accent, place it on the action that monetizes — not on confirmations.

8. **The credit meter in the hero is a confidence move.** Most products hide constraints. Showing `60/450 credits` says: "we have a real product, real limits, real pricing." It builds trust by being specific.
