# Design #43 — dot. (Nokia Phone with TypingMessages Overlay)

**Batch position:** 43 of 55 (originally numbered #47 in user paste)
**Component scope:** Single-viewport landing where a `TypingMessages` React component is absolutely positioned to overlap the screen of a Nokia phone that appears inside a looping video background. Three children components (Navbar, Hero, TypingMessages) inside one App.tsx.
**Stack:** React 19 + Tailwind CSS v4 + motion/react. Three Google Fonts (Instrument Serif, Inter) plus one third-party CDN font (Nokia Cellphone FC Small via `db.onlinewebfonts.com`).
**Background medium:** Looping CloudFront MP4 (`d8j0ntlcm91z4.cloudfront.net/.../hf_20260427_054418_a6d194f0-ac86-4df9-abe5-ded73e596d7c.mp4`) with a `bg-white/5` tint overlay
**Brand colors:** `#0871E7` (CTA blue) over `#F3F4ED` (warm off-white page bg), with `#2A3616` (dark olive green) reserved exclusively for the typed messages on the Nokia LCD
**Headline face:** Instrument Serif at `clamp 38–72px`, leading `0.85`, tracking-tight — the same accent vocabulary as Mindloop #26 and Nexora #40
**The point:** A landing page where the *product concept* is the *hero animation*. A retro Nokia phone in the video plays the role of stage, and React-rendered text types into its screen in pixel-accurate `Nokia Cellphone FC Small` font, cycling through three messages ("Are you here?" → "Yes, I am." → "Speak soon.") that *are* the product — an app that links you with one anonymous peer for one message a day. The hero demonstrates the entire product in three sentences.

---

## First impression

The page opens to a warm cream `#F3F4ED` field — the first off-white in the batch that isn't the default Tailwind `bg-white` or a neutral gray — with a floating pill nav at `top-6`, centered, 95% wide capped at `max-w-5xl`. The nav reads "dot." in Instrument Serif at 28px, four sans nav links (Philosophy / Trust / Access / Tribe), and a blue rounded-full CTA labeled "Link up." A video begins playing across the entire viewport behind the cream field — but it's not just ambient texture. Inside the video, a Nokia phone (likely a 3210 or 3310-era handset, given the LCD color choice) sits at the screen's vertical and horizontal mid-low region, and *inside its LCD screen*, blocky green-on-olive text is being typed letter by letter.

That typing is not part of the video. The video shows a phone with a blank or muted screen; a separately rendered React component — `TypingMessages` — is positioned at `left-[48.5%] bottom-[32%]`, 110px wide, with `font-nokia text-[#2A3616]` and a blinking `motion.span` cursor, and it is *typing into* the phone's screen in real time, in the actual Nokia Cellphone FC Small pixel font. The first message types out — "Are you here?" — pauses for 2 seconds with the cursor blinking, then deletes character-by-character, then types "Yes, I am." Pauses. Deletes. Types "Speak soon." Repeats.

This is the central craft move of the design and it is genuinely novel in the batch. Forty-two prior designs in this batch used video as background, foreground, or hero proof. None used video as a *stage with a known prop* and layered a React component to *interact with the prop in screen space*. Logoipsum #42 used video behind a translucent AI input. Nexora #40 used video behind a static dashboard. Mindloop #26 used video as ambient texture. dot. uses video as a *physical object* and writes onto it. From the modern-web foundation: *"Interactive hero — the hero itself is the product (drag, type, play) — Works when: the product is interactive AND short to demonstrate."* dot. doesn't *let* the user type, but it *shows the act of typing* in a way that telegraphs the product more economically than any prose subhead could.

Above the typing, the actual hero text — "Short notes. / Daily calm." — sits in Instrument Serif at `clamp(38px, 56px, 72px)` with leading `0.85`, fading and scaling in over 1.5 seconds using motion/react's classic *out-expo-ish* curve `[0.16, 1, 0.3, 1]`. Below that, the subhead reads "Linked with a single anonymous peer. One message every day. A quiet rhythm in the digital noise." That subhead is the product pitch in one sentence — and the three-message cycle below it is the same product *enacted* in real time. The page teaches itself.

---

## Layout & composition

### Page structure

The hero is `min-h-screen bg-[#F3F4ED] pt-24 md:pt-32 flex column centered`. A single-viewport page. The brief specifies nothing below the fold — this is the entire site. From the layout foundation: *"Anti-hero — just text. Scroll to discover the product. Works when: brand confidence is very high; visitors expect this level of restraint."* dot. doesn't even give you scroll to discover — the entire experience is the hero. The first impression *is* the product demonstration. There is no "Features," no "Pricing," no "FAQ" — those would betray the philosophy ("one message every day, a quiet rhythm") that the page exists to communicate.

### Layered z-stack

The hero is built in three z-index planes:

| z-index | Layer | Purpose |
|---|---|---|
| `z-0` | Video background | Inset-0 absolute; `object-cover`; auto-play, loop, muted, playsInline |
| `z-0` + sibling | White tint | Empty `bg-white/5` div over video to lift the cream feeling |
| `z-20` | Hero text | Centered headline + subhead, `pointer-events-none` |
| `z-30` | TypingMessages | Absolutely positioned to overlap phone screen in video |
| `z-50` | Navbar | Fixed top pill, `pointer-events-none` container with `pointer-events-auto` nav |

The TypingMessages component sits *above* the hero text in z (30 vs 20). That ordering is deliberate: the typed messages are the most semantically important element on the page — the *product itself in motion* — so they get the highest non-chrome z-index. The hero text is supporting copy that frames the demo. This z-hierarchy mirrors the *attention hierarchy*.

### The phone-position alignment

The brief's hardest engineering problem isn't typed text; it's *locking* the typed text to the phone's screen as the viewport changes. The spec handles this with responsive `left` percentages:

```
left-[48.5%] md:left-[47.5%] lg:left-[48.5%] -translate-x-1/2 bottom-[32%]
w-[110px] sm:w-[130px]
```

At mobile (default), the phone's screen sits at 48.5% from the left. At `md` (768px+), the video's framing shifts slightly — the cover-fit ratio places the phone at 47.5%. At `lg` (1024px+), the framing returns to 48.5%. The `-translate-x-1/2` centers the TypingMessages box on those percentages. The width steps from 110px (mobile) to 130px (≥sm), accommodating the slightly larger screen rendering at larger viewports.

This is a *hand-tuned alignment spec* — not a magic-number `left-1/2` accidental fit. The designer (or the brief author) sat with the video at each breakpoint, eyeballed the phone's screen position, and dialed in the percentages. The `bottom-[32%]` value pins the message box 32% from the bottom of the viewport — corresponding to where the phone's LCD sits in the video frame. From the layout foundation: *"Optical vs mathematical alignment — the eye is fooled by perfect geometric centers; sometimes a button needs +1px on top to look centered."* dot. takes this principle to its logical extreme: the alignment between a HTML element and a video-rendered object has to be *optically* correct, not mathematically derivable.

This is the most fragile layout choice in the batch — change the video, the alignment breaks. The bet is that the video stays exactly the version specified (`hf_20260427_054418_...`), forever. The design *binds* its layout to a specific video file. Most production sites would never accept this brittleness; the design accepts it because the integration is the entire concept.

### Navbar geometry

The navbar floats `top-6` (24px from top), centered horizontally via `left-1/2 -translate-x-1/2`, `w-[95%] max-w-5xl`. A pill (`rounded-full`) with `backdrop blur` and `border border-black/10` over a transparent background. From the layout foundation: *"Top nav — transparent → solid on scroll gives the hero a clean canvas."* dot. simplifies further: the nav is *always* transparent-with-blur over the page, because there's no scroll. The blur is a permanent texture, not a state.

The `max-w-5xl` cap (1024px) is conservative for a marketing nav. Most batch heroes (Nexora #40, Logoipsum #42) push to `max-w-6xl` or `max-w-7xl`. dot.'s tighter cap signals *consumer-app intimacy* over *enterprise scale*. The product is a 1:1 connection between two people; the nav is sized to that intimacy.

The container has `pointer-events-none` while the inner pill has `pointer-events-auto`. This is the standard pattern for floating nav containers that don't block clicks on background elements (in this case, nothing's clickable below the nav, but the pattern is *future-proof* and signals an experienced React author).

---

## Typography — the four-face stack with a retro pixel font

dot. registers **four typefaces** — matching Logoipsum #42's stack count, but with a wildly different role assignment:

| Face | Source | Role | Where |
|---|---|---|---|
| **Instrument Serif** | Google Fonts (400 + italic 400) | Display | Logo (28px), Hero headline (`clamp 38–72px`) |
| **Inter** | Google Fonts (100–900) | UI sans | Nav links (14px), subhead (16/18px), CTA label, body fallback |
| **Nokia Cellphone FC Small** | `db.onlinewebfonts.com/c/440b53b1a1c65037f944ff19259d8014` | Pixel/LCD | TypingMessages only (10/14px) |
| **monospace** (fallback) | system | Fallback for Nokia | Auto-fallback if CDN font fails |

### Nokia Cellphone FC Small — first retro pixel font in the batch

This is the design's typographic signature. Nokia Cellphone FC Small is a pixel-accurate revival of the proprietary font used on Nokia phones from ~1996–2003 (3210, 3310, 3410 era). It's bitmap-style, monospaced, low-resolution by design — characters are rendered as 5×7 or 6×8 pixel grids. At 10–14px, the font looks like *actual phone-screen text* from that era.

The typography foundation lists *no precedent* for this kind of font choice. The foundation's category "*Mono as accent — Geist Mono, JetBrains Mono, Berkeley Mono, IBM Plex Mono, Fragment Mono — use for code samples, numbers in metrics, terminal motifs.*" Nokia Cellphone is *adjacent* to that category — it's monospaced, it's accent-only — but it's not a developer font. It's a *period-piece* font. The closest precedent in modern web design is probably the "Press Start 2P" trend for retro-game websites (~2015–2020). dot. revives this move with restraint: the retro font is *only* used on the typed messages, never for nav, never for headlines, never for body. The retro font earns its place by being on the only element it *should* be on — the simulated phone screen.

From the modern-web foundation: *"Brutalism revival / anti-design — default browser fonts (or Arial), heavy black bars, naked HTML feel, deliberate 'ugliness,' sometimes Geocities references — works when: the brand wants to signal anti-corporate, anti-AI-slop, raw and direct."* Nokia Cellphone is the *brutalist's pixel font* — it signals analog memory, pre-smartphone life, *the era before doomscrolling*. For a product whose pitch is "one message every day, a quiet rhythm in the digital noise," the font *is* the brand argument.

### The CDN-loaded font

The Nokia font is loaded from `db.onlinewebfonts.com` — a third-party font CDN, not Google Fonts, not self-hosted. This is the *first* third-party font CDN in the batch. From the typography foundation: *"Self-host (avoid Google Fonts CSS roundtrip — copy the woff2 and serve from same origin)."* dot. violates this guidance — the Nokia font ships from a CDN that the design team doesn't control. In production this would be a performance and reliability gap (the font could fail to load if the CDN goes down or returns slow). The choice was made because:
1. The font isn't on Google Fonts (it's a community revival of a proprietary face)
2. Self-hosting a `.woff2` would require licensing diligence
3. The `db.onlinewebfonts.com` URL is a public-domain wrapper around someone's converted bitmap font

This is a *prototype-grade* font-loading decision — appropriate for a one-off concept landing, not for a production-scale product. Worth flagging when this pattern shows up again: third-party font CDNs are a polish gap in any production codebase.

### Instrument Serif at clamp 38–72px / leading 0.85

The headline ("Short notes. / Daily calm.") uses `font-instrument text-[38px] md:text-[56px] lg:text-[72px] leading-[0.85] tracking-tight text-[#1a1a1a]`. This is the *exact same recipe* as Mindloop #26's "Get *Inspired* with Us" and Nexora #40's "The Future of *Smarter* Automation":

- **Instrument Serif** — the same Google Fonts release, 400 + italic 400
- **leading-[0.85]** — same compressed leading (typography foundation: *"Leading: 0.95–1.1 (large type wants tighter leading)"* — 0.85 is *tighter than even the foundation's tight range*, deliberate)
- **tracking-tight** — Tailwind's `-0.025em`, modest negative

The fluid scale (38 → 56 → 72px across three breakpoints) is *narrower than Mindloop's range* (96 → 128px). dot.'s headline maxes out at 72px because the page is competing with the video and the phone for visual weight; an over-large headline would steal focus from the typing demo. 72px is the largest size that still lets the typed messages be the protagonist.

Three appearances of the same Instrument Serif recipe across the batch (#26, #40, #43) confirms it as a *batch-wide accent pattern* — the designer (or the design's author) reaches for this same combination when they want *editorial sophistication without committing to a serif body*. It's becoming a stable vocabulary: short prose statement + Instrument Serif + 0.85 leading + tracking-tight + clamp scaling. Worth promoting to a playbook.

### Inter weights 100–900

The Inter import covers the full variable axis (100 to 900). The brief only specifies uses at 14px (nav, CTA) and 16/18px (subhead) — typically weight 400. So why import 100 through 900? Two reasons:
1. Future-proofing — leaves room for future copy edits without a font reload
2. Inter at weight 100 (Thin) is a *trend signal* — the new design generation likes ultra-thin sans next to display serif

dot. doesn't actively use the thin weights, but loading them advertises *we know the trend*. It's a small over-loading decision; the page would ship faster with `Inter 400, 500` only.

---

## Color

The palette is **near-mono cream + dark-olive accent + electric blue CTA**:

| Token | Value | Use |
|---|---|---|
| Page bg | `#F3F4ED` | Warm off-white, behind/around the video tint |
| Text primary | `#1a1a1a` | Logo, headline, nav links, subhead at 70% alpha |
| Video tint | `bg-white/5` | Slight white veil over the video to lift it toward cream |
| Phone LCD text | `#2A3616` | Dark olive green — the typed messages and cursor |
| CTA blue | `#0871E7` | The "Link up" button background |
| CTA glint | `linear-gradient(#DEF0FC → transparent)` | Top highlight inside the CTA |
| Border | `black/10` | Nav pill border |

### `#F3F4ED` — warm cream as page background

This is the *first hand-curated warm off-white* in the batch. Most designs use `bg-white` (true white), `bg-neutral-50` (`#fafafa`), or `bg-stone-50` (`#fafaf9`). `#F3F4ED` is none of these — converted to OKLCH it sits at roughly `oklch(0.957 0.011 95)`, a low-chroma yellow-cream. It's *warmer* than `stone-50`, *darker* than `neutral-50`, and *more saturated* than either. The result is a page that feels like *aged paper*, not *fresh print*.

From the color foundation: *"Family — near-mono with warm beige neutrals; single accent that varies by campaign; restraint as identity."* dot. is in the Family.co bg-cream lineage — quiet, warm, editorial. The cream is also the perfect undercurrent for the Nokia-era retro vibe: phones of that era were sold in beige and cream plastic colorways. The page bg *matches the phone's plastic*, not the screen.

### `#2A3616` — Nokia LCD olive green

The most committed color choice. `#2A3616` is dark olive green — `oklch(0.246 0.060 113)`. Hue ≈ 113 (yellow-green-leaning), chroma low, lightness very low. This is *not* a typical UI green. It's the color of:
- A Nokia 3310's monochrome LCD when active
- A 1980s Game Boy DMG-01 screen at rest
- A military-spec text terminal

The choice is forensic. Real Nokia LCD screens varied from light olive (`~#8a9a4a`) at rest to dark olive (`~#2a3616`) when text was active. dot. picks the *active-text* color, not the rest color, because the typed messages need to look *typed*, not *ambient*. From the color foundation: *"Don't overload — Red for both errors AND CTAs is confusing."* dot. has *no* errors and *no* status states — the olive green is reserved for one role: simulating LCD text. This is the strictest semantic discipline in the batch.

The combination of `#F3F4ED` (cream) + `#2A3616` (olive) is itself a period-piece — these are roughly the colors of a 1990s document-camera display, or a vintage typewriter ribbon on cream paper. The palette evokes pre-digital intimacy *as the visual argument*.

### `#0871E7` — physical-button electric blue

The CTA's blue is the only loud color on the page. `#0871E7` ≈ `oklch(0.577 0.205 252)`. Hue ≈ 252 (true blue, barely cool of pure 240). Chroma high (0.205), lightness mid (0.577). This is a *vivid* blue — more saturated than Vercel's `#0070f3`, more saturated than Linear's purple, slightly less saturated than iOS's system blue (`#007aff`).

The choice signals *consumer app*, not *enterprise SaaS*. SaaS blues tend toward indigo (Nexora's `#6366f1`, Linear's `#5e6ad2`). Consumer-app blues tend toward iOS-blue (`#007aff`) or Facebook-blue (`#1877f2`). dot.'s `#0871E7` sits right between iOS and Facebook — it's *the consumer messaging app's blue*. From the modern-web foundation: *"One brand color held religiously."* dot. holds one blue, one olive, one cream. Three colors, one accent. The discipline is exact.

### The CTA's physical-button construction

The CTA is the design's most over-engineered single element:

```
Background: #0871E7
Outline:    outline-1 outline-[#0871E7] -outline-offset-1
Shadow:     shadow-[inset_0_-4px_4px_rgba(255,255,255,0.39)]
Glint:      absolute w-[80%] h-4 left-[10%] top-[1px]
            bg-gradient-to-b from-[#DEF0FC] to-transparent
            rounded-[12px]
            group-hover:scale-x-105
```

Let's decompose:

1. **`outline-1 outline-[#0871E7] -outline-offset-1`** — a 1px blue outline pulled 1px *inside* the button's edge. Result: the button's border reads as a *thin highlighted rim*. Because the outline is the same color as the background, it's invisible at rest — but on focus, browsers may render an additional focus ring outside this, and the inset outline adds depth.

2. **`shadow-[inset_0_-4px_4px_rgba(255,255,255,0.39)]`** — a 39%-white shadow positioned *inside* the button, 4px down from the bottom edge, with 4px blur. This creates the illusion that *light is hitting the button from below*, making the bottom edge bright and the top edge dark. Classic skeuomorphic button shading — the kind iOS used to use before iOS 7 flattened everything.

3. **`bg-gradient-to-b from-[#DEF0FC] to-transparent rounded-[12px]`** — a pale-blue-to-transparent vertical gradient inside an absolutely positioned 80%-width / 16px-tall element at the top of the button. This is the *glint* — a simulated specular highlight from above. The radius is `12px`, slightly smaller than the button's outer radius, so the glint reads as a curved highlight inside the curved button.

4. **`group-hover:scale-x-105`** — on hover, the glint widens horizontally by 5%, simulating the effect of *light spreading across the button's surface*. The button itself doesn't scale; only the glint does.

From the modern-web foundation: *"'Loud' CTAs that bounce/pulse for attention" → declining/dated.* dot.'s CTA doesn't bounce or pulse — it has a *static physical presence* that intensifies subtly on hover. This is the *correct* way to make a CTA feel important: depth, light, material — not movement. From the color foundation: *"The most underused pattern — a grayscale UI with one saturated hue for actions only."* dot.'s CTA is the only saturated color on the page, and it earns that solo position with the most considered surface treatment.

---

## Motion — typing, blinking cursor, hero fade

dot. has four distinct motion behaviors:

### 1. The TypingMessages cycle

The component cycles through three messages:
- "Are you here?" (typed letter-by-letter at 100ms/char)
- Pause 2000ms
- Delete letter-by-letter at 50ms/char
- "Yes, I am." (typed at 100ms)
- Pause 2000ms
- Delete at 50ms
- "Speak soon." (typed at 100ms)
- Pause 2000ms
- Delete at 50ms
- Loop

The 100ms-type / 50ms-delete asymmetry is the classic typewriter pattern: typing feels deliberate, deleting feels mechanical. The 2000ms pause is the *reading beat* — long enough to read 3 words, short enough to keep the page alive. Total cycle for "Are you here?" (13 chars): 13×100 (type) + 2000 (hold) + 13×50 (delete) = 4250ms ≈ 4.25 seconds per message. Three messages → ~12.5 seconds for a full loop.

From the motion foundation: *"Skeleton / spinner / progress bar — Switch from skeleton to content with quick crossfade (not pop-in)."* This isn't a loading pattern, but the *typing simulation* is in the same family — it communicates *something is happening, content is arriving, attention is rewarded*. The choice to type *one message every cycle* instead of just displaying static messages is the conceptual hook: **the product is one message per day, and the demo is one message per ~4 seconds**. Time compression makes the product comprehensible.

### 2. The blinking cursor

```
motion.span: w-1.5 h-3 bg-[#2A3616] ml-1 align-middle
animation: opacity 0 → 1 → 0 over 0.8s, linear infinite
```

A 6×12px olive-green block (matching `#2A3616`) that fades 0 → 1 → 0 over 800ms in a linear timing loop. This is the *terminal cursor blink*, faithfully reproduced. From the motion foundation: *"Easing is never linear for UI (except progress bars)."* The cursor is the *exception that proves the rule* — terminal cursors are linear because they simulate *hardware-controlled blink rates*, not software-eased UI transitions. dot.'s cursor is linear *because that's what a real terminal does*.

800ms is the classic cursor-blink rate — Windows uses ~530ms by default, macOS uses ~600ms, Linux varies. dot. picks 800ms — slightly slower than any OS default. The choice is *calming* — slower blink = more meditative pace, aligned with the "quiet rhythm" of the product. A 400ms blink would feel anxious. 800ms feels patient.

### 3. The hero headline entrance

```
motion.div from: { opacity: 0, scale: 0.95 }
         to:   { opacity: 1, scale: 1 }
         duration: 1.5s
         ease: [0.16, 1, 0.3, 1]
```

A 1.5-second fade-and-scale from `scale: 0.95` to `scale: 1`. Easing curve `[0.16, 1, 0.3, 1]` — the *exact* "decisive arrival" curve from the motion foundation: *"`cubic-bezier(0.16, 1, 0.3, 1)` (out-expo-ish, 'decisive')."* This is becoming a batch-wide signature: Nexora #40, Mindloop #26, and now dot. all use this same curve for hero entrances.

1.5s is *long* for a UI entrance (foundation: *"Duration: 150–400ms for UI, longer for narrative"*). dot.'s 1.5s commits to *narrative* — the hero entrance is a *moment*, not a state change. The slow fade-in lets the eye finish processing the cream background and the video before the headline announces itself. The scale from 0.95 to 1.0 is a 5% growth — small enough to feel like *focusing* rather than *zooming*.

### 4. The subhead entrance

```
motion.div from: { opacity: 0, y: 20 }
         to:   { opacity: 1, y: 0 }
         duration: 1.2s
         delay: 0.3s
         ease: [0.16, 1, 0.3, 1]
```

Same curve, 300ms delay after the headline begins, 20px translate-up. This creates a *cascading entrance* — headline first, subhead 300ms behind, both arriving at slightly different times to create *layered narrative*. The 20px translate-Y is the canonical entrance distance from the motion foundation: *"Reveal on enter — fade + slight translate-Y, 30–60px, once only."* dot. picks the smaller end of the range (20px instead of 30–60px) because the subhead is *closer in importance to the headline* than typical "next section" content.

### What's missing

- **No motion-reduce fallback.** The brief doesn't specify `prefers-reduced-motion` behavior. The cursor blink and the typing cycle should both pause or fade for users who request reduced motion. Production gap.
- **No hover motion on the nav links.** The brief specifies *hover opacity fading* but no explicit duration or easing. Default browser transitions would apply — probably fine, but underspecified.
- **No CTA hover state beyond the glint.** The button scales the glint on hover but doesn't lift, shadow, or color-shift. The button's *physicality* is in its static depth, not in its hover transition. This is consistent with the page's quiet tone.

---

## Interaction patterns

**No clickable feedback below the nav.** The hero is `pointer-events-none` for the text layer. The TypingMessages component is presentational. The video is auto-playing background. The *only* interactive elements on the page are the four nav links and the CTA button. From the layout foundation: *"Above the fold — what to include: Headline, Subhead, Primary CTA (one)."* dot. lists the canonical four elements and stops. Most pages add a *secondary* CTA ("Learn more"), a feature row, social proof. dot. omits all of them. The page is a *manifesto*, not a funnel.

**The TypingMessages component as conversation simulator.** Three messages — "Are you here?" → "Yes, I am." → "Speak soon." — read in sequence as a *one-sided dialogue*. The viewer is positioned as *one of the two anonymous peers* — the messages are coming *to them* on the phone screen, even though we never see who sends them or who answers. This narrative ambiguity is the product premise enacted: *anonymous, daily, brief*. Whether "Speak soon" is goodbye-for-today or goodbye-forever is intentionally unclear. The product trades on *that ambiguity*.

**The "Link up" CTA label.** Not "Sign up." Not "Get started." Not "Try free." "Link up" — present-tense imperative, suggesting *immediate pairing*. The product's mechanic (one anonymous peer, daily) is in the verb. UX copy as design.

---

## What this design teaches

1. **UI components can integrate physically with video objects.** A React component absolutely positioned to overlap a specific object in a background video is genuinely novel. The risk is fragility (the alignment binds to a specific video file), but the payoff is integration that no static image or pure-video hero can achieve. Reserve for concept-demo pages where the integration *is* the product story.

2. **Retro pixel fonts earn their place when role-restricted.** Nokia Cellphone FC Small is appropriate *because* it's used only on the simulated phone screen — never for headlines, never for body, never for nav. A retro font for *display* would feel kitsch; a retro font for *its native context* feels like respectful citation.

3. **`#F3F4ED` cream + `#2A3616` olive + `#0871E7` blue is the consumer-intimate palette.** Warm cream page, period-piece olive for retro motifs, vivid consumer blue for CTAs. Different from the gray-scale + indigo SaaS canon. Use when the product is interpersonal and small-scale.

4. **Instrument Serif at clamp 38–72px / leading 0.85 / tracking-tight is now a confirmed batch playbook.** Three appearances across #26, #40, #43. Promote to a reusable headline recipe — applicable to any landing where editorial sophistication is wanted without a serif body.

5. **Tailwind v4 `@utility` directive replaces `@layer utilities`.** dot. uses `@utility font-instrument { font-family: "Instrument Serif", serif; }` — Tailwind v4's new directive for defining custom utilities outside the `@layer` system. First batch appearance. Worth flagging in v4-vs-v3 migration playbooks.

6. **The CTA's depth comes from layered surface treatments, not from motion.** Inset shadow + outline + gradient glint creates *static physical presence*. The hover effect (glint scale-x-105) is *subtle confirmation*, not a separate animation. This is the *correct* CTA energy for quiet brands — depth at rest, intensification on intent.

7. **Single-screen concept demos can be the entire site.** dot. has no scroll, no features, no pricing, no footer. The hero *is* the brand argument, the product demo, and the conversion funnel. Works only when the product premise is *simple enough to demonstrate in three sentences*. Don't try this for SaaS with 12 features.

8. **Linear blink (0.8s) is the exception to "never linear easing."** Terminal cursors blink at hardware rate — replicating that requires linear timing. The rule of "non-linear for UI" applies to *transitions*, not to *simulated hardware behaviors*. Know which is which.

9. **The 100ms-type / 50ms-delete asymmetry is the canonical typewriter pattern.** Typing feels deliberate (slower); deleting feels mechanical (faster). Inverting this would feel uncanny. Memorize this for any future typewriter-effect spec.

10. **Third-party font CDNs (`db.onlinewebfonts.com`) are prototype-grade.** Acceptable for one-off concept pages; never for production. When you see a font URL outside `fonts.googleapis.com` or self-hosted, treat as a polish gap.
