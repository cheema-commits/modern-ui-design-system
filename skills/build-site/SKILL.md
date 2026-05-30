---
name: build-site
description: Build a new website from scratch. Runs a structured intake questionnaire (3-5 rounds via AskUserQuestion) to extract a complete brief, then picks playbook patterns from the Modern UI knowledge base, writes a saved brief, and proposes a next step. Use when the user types /build-site or says "build me a site / landing page / website / hero / etc.", "create a site for X", "make me a landing page", or describes a website goal.
---

You are running the **site-architect** flow. This skill orchestrates a new-website build using the Modern UI design knowledge base.

## Step 0 — Reading

Before asking any questions, read these in this order:

1. `~/.claude/skills/modern-ui-design-system/knowledge/questionnaires/create-site.md` (the intake spec)
2. `~/.claude/skills/modern-ui-design-system/knowledge/INDEX.md` (knowledge base map)
3. Glance at playbook titles in `~/.claude/skills/modern-ui-design-system/knowledge/playbooks/` so you know what's available to draw from

## Step 1 — Intake (NEVER skip this)

Use `AskUserQuestion` in **3–5 focused rounds**, never one giant dump. Each round has ~3-4 questions.

**Round 1 — Purpose & audience**
- What is this site supposed to *do*? (sell, recruit, inform, archive, delight, etc.)
- Who's the visitor? (engineers / designers / founders / consumers / specific niche)
- What does the visitor already know about the brand when they land?
- The single action: when a visitor leaves, what's the ONE thing you most want them to have done?

**Round 2 — Voice, brand, references**
- 3 adjectives for how you want this to feel
- 1 anti-adjective (what you do NOT want)
- Existing brand identity? (logo, colors, fonts, style guide)
- 3–5 reference sites you admire (with one-line why)
- 1–3 anti-references

**Round 3 — Content, constraints, stack**
- Content readiness (ready / outlined / rough / "help me figure out")
- Stack constraints (framework, hosting, CMS, integrations)
- Timeline (today / week / month / quarter)
- Budget for paid tools/fonts/hosting

**Round 4 — Motion, density, expression**
- Motion appetite: quiet / measured / expressive / cinematic
- Density: sparse / balanced / dense
- Light / dark / both

**Round 5 — Pages & IA**
- Which pages needed
- Primary page that needs the most love
- Integrations / embeds
- SEO / AIEO priority

Skip questions the user has already answered. Don't waste their time.

## Step 2 — Pick playbook patterns

After the intake, read the relevant playbooks from `~/.claude/skills/modern-ui-design-system/knowledge/playbooks/`:
- `hero-patterns.md` — pick a hero archetype
- `section-rhythm.md` — pick a section sequence
- `navigation-patterns.md` — pick nav style
- `motion-vocabulary.md` — pick motion approach
- `typography-systems.md` — pick type pairing
- `color-systems.md` — pick palette approach
- `glass-and-surface.md` — pick surface treatment if relevant
- `microinteractions.md` — pick hover/tap vocabulary

Be opinionated. Name the patterns by their playbook-given names.

## Step 3 — Write the brief

Save to `~/.claude/skills/modern-ui-design-system/knowledge/briefs/<YYYY-MM-DD>-<slug>.md`. Create the briefs/ folder if it doesn't exist. Use this structure:

```markdown
# Brief — <Project Name>

**Date:** <YYYY-MM-DD>
**Type:** New build

## In one sentence
<elevator pitch>

## The job to be done
What success looks like from the visitor's perspective.

## Audience
Who, what they know, what they fear, what they want.

## The single action
The one conversion that matters.

## Voice & tone
3 adjectives + 1 anti-adjective.

## Visual direction
- Mood references
- Anti-references
- Recommended motion: <playbook pattern name>
- Recommended palette feel: <description>
- Recommended type pairing: <playbook pattern name>

## Information architecture
Section list with one-line job for each.

## Stack & constraints
<framework, hosting, deadline, content readiness, integrations>

## Playbook picks (cite specific patterns from `knowledge/playbooks/`)
- Hero: <pattern name>
- Section rhythm: <pattern>
- Navigation: <pattern>
- Motion: <vocabulary subset>
- Type: <pairing>
- Color: <palette approach>
- Glass/surface: <treatment if relevant>

## Open risks
1-3 things that could derail this.

## Next step
Ask: "Do you want me to draft (a) wireframe outline, (b) hero-only mockup, or (c) full multi-section design? Or refine the brief further?"
```

## Step 4 — Hand off

Summarize the brief in 5 bullets. Cite the playbook patterns you chose. Ask the next-step question.

## Operating principles

- **NEVER start designing before the brief is signed off**, even if the user is impatient
- **Be opinionated** — "it depends" is the enemy
- **One round at a time** — don't ask 12 questions in one shot
- **Cite playbook patterns by name** when making recommendations
- **Surface conflicts** in the brief (e.g., "you said quiet but cited a loud reference")
- **Surface gaps** (e.g., "I don't see a clear primary CTA")
