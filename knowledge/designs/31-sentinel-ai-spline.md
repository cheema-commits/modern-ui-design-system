# Design 31 — SENTINEL AI (Spline 3D Scene Hero)

**Category:** Security / AI-native marketing | **Hero pattern:** Interactive 3D background + bottom-left content anchor | **Mood:** Confident, technical, alive

---

## First impression

Within two seconds you register three signals in sequence: a dark canvas that *moves* (this isn't a static image — something is rendering in real-time), then a vivid acid-green word "AI" lifting out of the headline, then a small concrete sentence at the bottom that says "Columbus, OH. 12 systems deployed." That cascade — kinetic 3D → green accent punch → specific factual proof — is the entire emotional arc of the page. It says "we run on real technology, we are confident, and we are not exaggerating."

The page is the first design in the batch to replace the now-canonical hero-video pattern with a procedural 3D scene (Spline). This matters because video heroes have a known liability: they're a recording. A Spline scene is a system. It responds to the mouse. Drag and the camera moves. That tiny affordance — discovered accidentally by visitors who mouse over the canvas — is the difference between watching a brand and touching one. For a security company built around "AI-powered surveillance" and "zero-trust architecture," the implicit message of an interactive simulation is on-brand in a way no MP4 could be.

What separates this from generic "3D hero" attempts is restraint. The Spline scene is *background*, never foreground. There's no "drag me!" prompt, no overlay tutorial, no animated arrow. The 3D scene earns its existence by being *present*, and the typography stays the protagonist.

## Layout

The layout makes a single deliberate choice that propagates through everything: **content anchors to the bottom-left, not the center**. The hero section is `relative min-h-screen flex items-end bg-hero-bg overflow-hidden`. That `flex items-end` is the entire reason the page feels different from every centered-hero competitor.

Why bottom-left works here:
1. The Spline scene wants the upper-right two-thirds of the canvas to breathe — that's where the 3D geometry lives.
2. Reading order is top-left → bottom-right. Putting the anchor *at the end* of the read invites the eye to drift through the scene first, then land on the message.
3. It signals "we have so much going on visually that we can afford to put the message in the corner" — a confidence move.

The content container is constrained: `w-full max-w-[90%] sm:max-w-md lg:max-w-2xl px-6 md:px-10 pb-10 md:pb-10 pt-32`. The max-width steps (`md → 2xl`) prevent the headline from spanning the full canvas at large viewports, which would visually compete with the 3D scene. The aggressive `pb-10` keeps the trust line off the absolute bottom edge — important on tall monitors where reaching the bottom feels jarring.

The navbar floats absolutely (`fixed top-0 left-0 right-0 z-50`) with no background — transparent over the Spline scene. Padding is `px-8 lg:px-16 py-5`, generous enough that the nav feels architectural rather than crammed. Three layout zones: logo left, links center, CTA right — the classic three-zone marketing nav, executed without ornament.

Z-index stack is worth naming:
- `z-0` (implicit): Spline canvas
- `z-[1]`: dark overlay (`bg-black/30 z-[1] pointer-events-none`)
- `z-10`: content container (`relative z-10 pointer-events-none`)
- `z-50`: fixed nav

The overlay at 30% black is the single most important contrast lever — it tames the Spline scene's brightness so white text on top hits AA contrast. Without it, the typography would fight the canvas for visual primacy.

## Typography

**Sora** (Google Fonts, weights 300/400/500/600/700) is the first appearance in the batch. It's a geometric humanist sans — circular o's, generous apertures, a slightly tech-forward but not cold character. Compared to Inter, Sora is more *graphical*; compared to Geist, it's warmer. The choice fits a security brand that wants to read "technical" without sliding into "military."

The type system is purely fluid via `clamp()`, with **zero breakpoint-based size changes**:
- Heading: `clamp(3rem, 8vw, 6rem)` — 48px at narrow viewport, scales linearly with viewport width to 96px max
- Subheading: `clamp(1.125rem, 2.5vw, 1.875rem)` — 18px to 30px
- Description: `clamp(0.875rem, 1.5vw, 1.25rem)` — 14px to 20px

This is meaningful because it abandons the entire `sm: md: lg:` paradigm for size. Every viewport between 320px and 3840px gets a proportionally-correct size, no awkward "375px = small, 376px = jump to medium" steps. The math: at 1280px viewport, 8vw = 102.4px, which clamps to the 6rem (96px) max, so the headline locks at 96px above ~1200px and scales below it. Below 600px viewport, 8vw = 48px, which is also the floor.

Headline character: `font-bold leading-[1.05] tracking-[-0.05em] uppercase`. The tight negative tracking (-0.05em = -5% letter-spacing) is mandatory at display sizes — without it, "SENTINEL AI" reads loose and amateur. Leading at 1.05 packs the lines if it ever wraps (it doesn't on most viewports). Uppercase + bold + tight tracking = the security/industrial vocabulary, executed restrained rather than aggressive.

The headline splits color: "SENTINEL" stays `text-foreground` (96% white), " AI" wraps in `<span className="text-primary">` for the vivid green. The split-color headline is the cheapest, strongest brand-color statement available — one accent word, one accent color, period.

Subheading uses `font-light` (Sora 300) at `text-foreground/80`. The weight drop from 700 → 300 is the largest contrast in the type stack, and the 80% opacity creates the secondary tier without changing the hue. Description goes further: `font-light text-muted-foreground` (60% white). Three weight/color tiers, decreasing emphasis, no font-size confusion.

Nav links: `text-sm text-muted-foreground hover:text-foreground transition-colors uppercase tracking-widest`. Caps + wide tracking is the industrial/architectural typography signal — same as Linear's nav, same as countless brutalism-adjacent agency sites. The hover transitions only the color, not the weight or size — that's the disciplined choice.

## Color

Pure dark mode, no light variant. The palette is built around **one neutral ramp (dark grays) + one saturated brand hue (vivid green) + nothing else**. This is textbook mono-plus-one-accent — the most premium pattern in the foundations doc, and the hardest to hold.

Neutrals (HSL):
- `--hero-bg: 0 0% 8%` — the darkest, near-black at #141414
- `--background: 0 0% 10%` — slightly lifted, #1a1a1a
- `--secondary: 0 0% 18%`, `--muted: 0 0% 16%`, `--nav-button: 0 0% 18%`, `--border: 0 0% 20%` — a tight ramp from 16–20% lightness for surfaces, dividers, and the nav button
- `--foreground: 0 0% 96%` — near-white text
- `--muted-foreground: 0 0% 60%` — secondary text

The accent: `--primary: 119 99% 46%`. In hex that's roughly `#00ed05` — a vivid, near-fluorescent green. Hue 119 sits just past pure green (120) toward yellow-green; 99% saturation is essentially the limit; 46% lightness is the sweet spot where green reads "alive" without going pale-mint or forest-dark. This is in the same family as CodeNest's `#5ed29c` (also hue ~120, but lower saturation and higher lightness — softer). Sentinel goes harder.

Why a green this saturated works here:
1. The dark background absorbs saturation. On white, this green would be retina-burning; on `#141414`, it's vibrant but legible.
2. Security/AI vocabulary uses "active," "live," "monitored" — green is the universal signal for "system online."
3. Used sparingly: one word in the headline, one button background, one focus ring. Three surfaces total. The restraint is what keeps it premium.

The dark overlay at `bg-black/30` over the Spline scene is doing real work — without it, the colorful 3D geometry would clash with the green accent. The overlay tames the canvas to a near-monochrome dark field over which the green can pop.

Notice what's *missing*: no semantic colors (no info-blue, no warn-amber), no gradient mesh, no secondary accent. The destructive token exists (`0 84% 60%`) but isn't used on this page. The palette is restraint-as-identity.

## Motion

The fade-up keyframe is the page's motion signature, and it deserves dissection:

```css
@keyframes fade-up {
  0%   { opacity: 0; transform: translateY(20px); filter: blur(4px); }
  100% { opacity: 1; transform: translateY(0);  filter: blur(0); }
}
animation: fade-up 0.7s cubic-bezier(0.16, 1, 0.3, 1) forwards;
```

Three properties animate simultaneously: **opacity, translateY, and filter:blur**. The blur(4px → 0) is the detail that elevates this from generic. A normal fade-up has opacity + translate. Adding blur gives the entry a *photographic depth-of-field* feel — content arrives from "out of focus" to "in focus," not just from "hidden" to "shown." Same paradigm as Cinematic Streaming #19's `blurFadeUp`.

Performance note: `filter: blur()` is *not* GPU-composited the same way transform/opacity are — it triggers a paint on every frame. At 4px max blur on a 0.7s animation, this is acceptable but not free. On low-end devices or large content, it can drop frames. The mitigation here: the blur applies to small content elements (headline, subhead, etc.), not to backgrounds or large images.

Easing `cubic-bezier(0.16, 1, 0.3, 1)` is the "decisive arrival" curve from the foundations doc — out-expo-ish, fast initial deceleration, settles softly. It's the canonical curve for "this is appearing on purpose."

Duration of 0.7s is deliberately on the longer side of the UI range (foundations says 150-400ms for UI, longer for narrative). Hero entry animations get to be slow because they're narrative — the visitor is reading and absorbing, not interacting. The 0.7s gives the eye time to register the blur clearing.

**Stagger pattern:**
- Heading: 0.2s delay
- Subheading: 0.4s delay
- Description: 0.55s delay
- CTA buttons: 0.7s delay
- Trust line: 0.85s delay

The stagger interval shrinks from 200ms (heading→sub) to 150ms (sub→desc) to 150ms (desc→CTA) to 150ms (CTA→trust). That deceleration of intervals matches reading speed — the eye lingers on the headline, then moves faster down the rest. Total entry choreography: 0.85s + 0.7s animation = 1.55s from first appearance to last element settled.

Button motion: `hover:brightness-110 transition-all active:scale-[0.97]`. Brightness on hover (cheap, GPU-cheap, doesn't change layout) plus a tactile 3% scale-down on active. Standard, restrained, correct.

Nav links: `transition-colors` only — no scale, no underline animation. Caps-and-wide-tracking text doesn't need decoration; the color shift is enough.

The Spline scene itself moves continuously — that's the ambient motion. Combined with the entry choreography, the page has two motion layers (ambient background + foreground entries) that never collide because the Spline scene is dark, slow, and not gesture-driven, while the foreground motion is sharp and one-shot.

## Interaction patterns

The standout pattern is the **pointer-events double-pass**: the content container has `pointer-events-none`, but the buttons inside have `pointer-events-auto`. This lets the Spline scene receive mouse interactions (drag to rotate the 3D camera) everywhere on the canvas *except* on the clickable UI.

This pattern deserves a name. Call it **"Pass-through Container, Active Buttons"** or **"Transparent UI Layer"**. The implementation:

```jsx
<div className="relative z-10 pointer-events-none ...">
  <h1>...</h1>
  <p>...</p>
  <div className="flex flex-wrap gap-3">
    <button className="pointer-events-auto ...">Book a Call</button>
    <button className="pointer-events-auto ...">Our Work</button>
  </div>
  <p>...trust line...</p>
</div>
```

It's the cleanest way to overlay text/buttons on an interactive canvas. Compare to the alternative — wrapping each text element individually to block events — and you see the elegance. Default to "transparent to events," opt back in only on the actually-clickable elements.

Other interaction details:
- **No mobile menu.** Nav links use `hidden md:flex`, CTA uses `hidden md:inline-flex`. On mobile, you see the logo and nothing else. This is aggressive — it's the inverse of the standard "hamburger drawer with full link list" pattern. The reasoning: mobile visitors to a security marketing page are likely arriving from a specific source (search, referral, direct), and the primary action (contact) can be embedded elsewhere on the page rather than always-visible in the nav. Whether this is right for the business is a judgment call; as a design move, it's a confident simplification.
- **CTAs are plain `<button>` elements**, not shadcn Button components. Why? The page extends shadcn with custom variants (`navCta`, `hero`, `heroOutline`) but the hero CTAs sidestep the system entirely. Likely because the hero buttons need very specific styling (the white "Our Work" button doesn't fit any standard variant) and going plain HTML was simpler than adding more variants.
- **Focus ring** uses `--ring: 119 99% 46%` — the same vivid green. Focus state is brand-coherent.

## Information architecture

Page IA is single-section: just a hero. No bento, no logos, no testimonial section, no pricing — this is a *landing* page in the strictest sense, an entry point that says "here's what we are, here's how to reach us." The navigation anchors point to sections (`#section-name`) that presumably exist further down or on other pages, but the rendered slice is hero-only.

Content hierarchy within the hero:
1. **Brand** — "SENTINEL AI" headline (with AI in accent green)
2. **Promise** — "We implement security correctly." (subhead — short, declarative, doesn't promise revolution; promises competence)
3. **Capability proof** — Description listing what they actually do (enterprise security systems, AI surveillance, smart access control)
4. **Action** — Two CTAs (book a call, see work)
5. **Credibility** — Trust line with specific location and count

That last item is the unsung hero of the page. "Trusted security partner. Columbus, OH. 12 systems deployed." Three facts: trust positioning, a specific city, a specific number. Compare to the generic "Trusted by industry leaders" — which is meaningless. Specificity is credibility. A real city and a real number are claims the visitor can verify; a vague claim is one they can't.

Nav structure is conventional five-item: Services, About Us, Projects, Team, Contacts. The order suggests they're optimizing for service-first browsing (visitor arrives interested in what's offered, not who's offering). "Contacts" plural is slightly unusual — most US-targeting marketing uses "Contact" singular. Likely a small i18n/localization tell, or just intentional plural.

## Copy & voice

The voice is **clipped, declarative, slightly understated**. Listen to the rhythm:

> "We implement security correctly."

Four words. Subject-verb-object-adverb. No marketing language. The word "correctly" does heavy lifting — it's a competence claim, not a superiority claim. The implied subtext: "everyone else does it incorrectly." That's confidence without arrogance.

Description sentence structure:

> "Enterprise security systems built in days. AI-powered surveillance deployed with zero-trust architecture. Smart access control set up for your entire facility. All of it done right, not just fast."

Four sentences, three of them past-participle fragments ("built," "deployed," "set up"). The grammatical pattern signals *delivery* — the work is done, not theoretical. The closing sentence ("All of it done right, not just fast") preempts the obvious skepticism — "if it's fast, is it good?" — by saying the right/fast tradeoff is solved.

CTA labels are short and direct: "Book a Call" / "Our Work" / "Get Quote". No "Schedule a Free Consultation Today" filler. The verbs are active and the nouns are specific.

Trust line is the masterclass: **"Trusted security partner. Columbus, OH. 12 systems deployed."** Three sentences separated by periods (not commas), each free-standing. The period rhythm gives each fact equal weight. Specific city (Columbus) signals "we're real and findable"; specific count (12) signals "we have track record." This is the AIEO/factual-claim pattern from the modern-web foundations — verifiable, dated-feeling, specific.

What's *not* in the copy: no superlatives ("best," "leading"), no urgency ("get yours today"), no abstractions ("transform your security posture"). The voice trusts the reader to be a competent buyer.

## Tech signals

- **React + Vite + TypeScript + Tailwind + shadcn/ui** — modern indie/agency stack, post-Next.js trend for marketing pages that don't need SSR
- **`@splinetool/react-spline` + `@splinetool/runtime`** — Spline's React integration for embedding `.splinecode` scenes; the runtime is the WebGL renderer, the react package is the React wrapper
- **`React.lazy` + `<Suspense>`** for the Spline component — critical for performance. The Spline runtime is large (~1MB+ of WebGL machinery), and lazy-loading lets the rest of the page render before the 3D loads
- **`tailwindcss-animate` plugin** for the animation utilities
- **`class-variance-authority` (CVA)** for the custom shadcn button variants (`navCta`, `hero`, `heroOutline`)
- **HSL CSS custom properties** (rather than OKLCH) — slightly conservative but maximally compatible; the foundations doc notes OKLCH is the modern default in 2026, so this is a small lag
- **No light mode at all** — single-theme implementation reduces scope by half
- **Google Fonts Sora via `<link>` tag** — not the Next.js `next/font` pattern (which auto-self-hosts); Vite project means manual loading. The `preconnect` to `fonts.gstatic.com` is correct hygiene
- **Spline scene URL** is `prod.spline.design/Slk6b8kz3LRlKiyk/scene.splinecode` — Spline's CDN hosts the binary scene file. This is a hosted dependency the developer doesn't control

Performance considerations the design implies:
- Suspense fallback is a solid color `<div className="absolute inset-0 bg-hero-bg" />` — no skeleton, no shimmer. Smart: the page doesn't need to communicate "3D is loading," just "background is here," and a solid color does that without drawing attention to the load
- The Spline scene auto-rotates/responds continuously, meaning the page never reaches an idle render state — battery and CPU implications on long sessions
- No `prefers-reduced-motion` handling visible in the spec — the Spline scene will animate regardless

## What's reusable

1. **Pass-through Container + Active Buttons pattern** — `pointer-events-none` on the content layer, `pointer-events-auto` on actually-interactive children. Reusable any time you overlay UI on an interactive canvas (3D, map, video player, draggable surface).
2. **Blur fade-up keyframe** — opacity + translateY + filter:blur in one animation with cubic-bezier(0.16, 1, 0.3, 1) easing at 0.7s. Photographic depth-of-field entry, more sophisticated than plain fade-up. Pair with stagger delays of 150-200ms.
3. **Pure clamp() fluid typography** — abandon breakpoint-based size scaling entirely; let one clamp() expression handle every viewport. Especially elegant for hero headlines.
4. **Mono-plus-one-saturated-accent palette** — dark neutrals from 8% to 20% lightness, one accent color (here HSL 119 99% 46%), nothing else. Holdable, premium, simple.
5. **Split-color headline** — one word in the brand color, rest in neutral. Cheapest way to make the brand color do real work.
6. **Bottom-left content anchor** — `flex items-end` + constrained max-width on content. Inverts the centered-hero default; signals confidence.
7. **Lazy Spline import** — `React.lazy(() => import("@splinetool/react-spline"))` wrapped in Suspense with solid-color fallback. The pattern generalizes to any heavy 3D/canvas dependency.
8. **Custom shadcn button variants** — extending the system rather than overriding with className everywhere. The `navCta` variant pattern keeps button styling consistent.
9. **Specific-fact trust line** — concrete city + concrete count as a single short sentence beats any generic "trusted by" copy.

## What's NOT working / risks

1. **No `prefers-reduced-motion` fallback** — the Spline scene animates regardless, and the entry blur/translate animations don't degrade. This is the largest accessibility gap.
2. **Spline scene dependency is fragile** — the scene URL is on Spline's CDN. If Spline changes its hosting, breaks the file, or goes down, the hero has a solid-color fallback but the brand impression collapses. There's no local fallback for the scene itself.
3. **No mobile menu** is a strong opinion that breaks discoverability — visitors on phones can't navigate to Services, Projects, etc. Acceptable only if the page's primary mobile goal is "scroll and contact," not "browse the site."
4. **Filter:blur in keyframe** is GPU-expensive on low-end devices — on a Pixel 4a or iPhone SE, the 0.7s blur animation can drop frames during the entry choreography. Visible on the hero only, but it's the moment of first impression.
5. **HSL color space** in 2026 is a small modernization lag — OKLCH would give better ramp uniformity, especially if the palette expanded. Not wrong, just behind the curve.
6. **CTAs use plain `<button>` instead of shadcn Button** — inconsistent with the rest of the system's design language. Either commit to shadcn for everything or define why these break out.
7. **No social proof beyond the trust line** — single-page hero with no logo strip, no testimonial. The trust line carries all the credibility load.
8. **"Contacts" plural** reads slightly off in US English — minor copy nit.
9. **Page lacks scroll content** — the spec ends at the hero. Visitors who scroll find nothing, breaking the implicit promise of nav links pointing to sections.

## Steal-list (for design library)

- **Pass-through container pattern** — pointer-events-none with selective pointer-events-auto children
- **Blur+translate+opacity fade-up** — the three-property entry animation at 0.7s with decisive easing
- **`clamp(3rem, 8vw, 6rem)`** as the canonical hero headline scale
- **HSL 119 99% 46%** as the "AI/security/active green" — saturated, vivid, restrained
- **Split-color headline** — one accent word, rest neutral
- **Bottom-left anchored hero** with constrained max-width content
- **Sora** as the geometric-humanist sans for tech/security brands (alternative to Geist/Inter)
- **Caps-and-wide-tracking nav links** — `uppercase tracking-widest text-sm`
- **Specific-fact trust line** — city + count + period rhythm
- **Lazy Spline import with solid-color Suspense fallback**
- **No-mobile-menu, hide-and-pray responsive simplification** (with caveats)
- **Custom shadcn variants** (`navCta`, `hero`, `heroOutline`) as a system pattern

## Open questions

1. What's the rest of the page? The nav anchors point to sections that aren't specified — at full implementation, does Sentinel keep the same restraint or does it bento out?
2. What does the Spline scene actually depict? Geometric shapes? A camera-like object? Server racks? The semantic content of the 3D scene matters for whether it reinforces the security message.
3. Does the Spline scene have a click-to-pause / reduced-motion variant? Even if not implemented now, what's the design intent?
4. How does the "Get Quote" CTA differ from "Book a Call"? Both are top-of-funnel; the differentiation isn't clear from copy alone.
5. Is the 12 in "12 systems deployed" a number that grows? If so, is there a CMS field or is it hard-coded?
6. Why HSL instead of OKLCH? Habit, tooling, or deliberate compatibility choice?
7. The button styling sidesteps shadcn — is that an exception or a sign the custom variants weren't quite right?
