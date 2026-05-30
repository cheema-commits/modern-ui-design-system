# Intake Questionnaire — Create a New Site

> Used by the **site-architect** agent at the start of every new build. The agent runs this in 3–5 focused rounds via `AskUserQuestion` — not as a single wall of questions. Skip anything the user has already answered.

## Round 1 — Purpose and audience

1. **In one sentence: what is this site supposed to make happen?**
   (sell a product, recruit, inform, archive work, attract investment, build community, etc.)

2. **Who is the visitor?** Pick the strongest:
   - Engineers / developers
   - Designers / creatives
   - Product / PM
   - Marketing / growth
   - Founders / execs
   - Enterprise buyers
   - General consumer
   - Specific niche (describe)

3. **What does the visitor already know about you when they land?**
   - Nothing — cold traffic from ads/search
   - Some — they've seen the brand mentioned
   - A lot — referral, repeat visit
   - Mixed

4. **The single action.** When a visitor leaves, what's the ONE thing you most want them to have done?
   - Signed up / created an account
   - Booked a call
   - Bought a product
   - Joined a waitlist
   - Subscribed to newsletter
   - Downloaded something
   - Read content (no conversion)
   - Other

## Round 2 — Voice, brand, references

5. **3 adjectives that describe how you want this site to feel.**
   (e.g., quiet/considered/premium ... or loud/fun/irreverent ... or technical/dense/honest)

6. **1 anti-adjective — what you do NOT want it to feel like.**

7. **Existing brand?** If yes:
   - Do you have a logo, color palette, fonts you must use?
   - Is there a style guide or design system?
   - Are you allowed to evolve it, or must it match exactly?

8. **3–5 reference sites you genuinely admire.** URLs preferred, with one line on what you love about each.

9. **1–3 anti-references — sites in your space you want to avoid feeling like.**

## Round 3 — Content, constraints, stack

10. **Content readiness:**
    - All written, ready to drop in
    - Outlined, needs polish
    - Rough ideas
    - Help me figure out what to say

11. **Stack constraints (any of these locked in?):**
    - Framework (Next.js, Astro, SvelteKit, Webflow, Framer, other)
    - Hosting (Vercel, Netlify, Cloudflare, custom)
    - CMS (Sanity, Contentful, Notion-as-CMS, MDX, none)
    - Analytics, auth, payments, email — anything pre-decided

12. **Timeline:**
    - Today / this week
    - Within 2 weeks
    - Within a month
    - Within a quarter

13. **Budget for paid tools / fonts / hosting:**
    - Free tier only
    - Small ($10–50/mo)
    - Moderate ($50–500/mo)
    - Don't care

## Round 4 — Motion, density, expression

14. **Motion appetite (pick one):**
    - **Quiet** — minimal motion, mostly CSS transitions on hover/focus
    - **Measured** — purposeful motion at key moments (page transitions, hero reveal)
    - **Expressive** — motion is part of identity, multiple choreographed moments
    - **Cinematic** — motion-as-protagonist, scroll-driven narrative, WebGL moments

15. **Density appetite:**
    - **Sparse** — generous space, few sections, magazine feel
    - **Balanced** — sparse hero with denser product proof below
    - **Dense** — information-rich, dashboard-like

16. **Light/dark default:**
    - Light only
    - Dark only
    - Both with toggle (light default)
    - Both with toggle (dark default)
    - System preference

## Round 5 — Pages and IA

17. **Pages needed?** Check all:
    - Homepage / landing
    - Features / product
    - Pricing
    - About / team
    - Blog / changelog
    - Docs
    - Login / signup
    - Specific feature deep-dives
    - Case studies
    - Careers
    - Contact
    - Legal (privacy, terms)
    - Other

18. **Is there a primary page that needs the most love?**
    - Just the homepage to start
    - Homepage + one product page
    - Full marketing site
    - Other

19. **Any integrations or embeds?** (Stripe pricing tables, Cal.com booking, ProductHunt badge, Y Combinator badge, GitHub stars counter, etc.)

20. **SEO / AIEO priority:**
    - High — we're trying to rank
    - Medium — we want it indexed, not optimized for top spots
    - Low — direct traffic only, social shares

## Sign-off

When all rounds are done, the site-architect summarizes the brief, asks for sign-off, then proceeds to playbook selection.

If the answers reveal a **conflict** (e.g., "quiet/restrained" + reference site that's loud), surface the conflict explicitly: "You said X but you cited Y as a reference — which wins?"

If the answers reveal a **gap** (e.g., no clear single action), push back: "I don't see a strong primary CTA in what you've told me. What's the conversion that matters?"
