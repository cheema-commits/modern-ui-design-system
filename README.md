# Modern UI Design System — Claude Code Plugin

A multi-agent design knowledge system for [Claude Code](https://code.claude.com). One slash command (`/build-site`) plus 7 specialist agents, backed by 55 analyzed modern web designs and 13 synthesized playbooks.

## What's inside

```
modern-ui-design-system/
├── .claude-plugin/plugin.json     ← plugin manifest
├── skills/
│   └── build-site/SKILL.md         ← /build-site slash command (intake questionnaire + brief)
├── agents/                         ← 7 specialist agents
│   ├── design-analyzer.md          ← extract design decisions from a single site/image
│   ├── design-synthesizer.md       ← merge per-design notes into playbooks
│   ├── site-architect.md           ← orchestrate new builds + tweaks
│   ├── seo-strategist.md           ← SEO plans + audits (2026-current)
│   ├── aieo-strategist.md          ← AI Engine Optimization plans + audits
│   ├── motion-specialist.md        ← motion specs with ms/easing values
│   └── type-color-specialist.md    ← typography + color systems
└── knowledge/
    ├── INDEX.md                    ← navigation
    ├── foundations/ (9 files)      ← modern web design / type / color / motion / perf+a11y / SEO / AIEO / tech stack — all cited 2026 sources
    ├── designs/ (55 files)         ← max-depth extractions of 55 modern web designs
    ├── playbooks/ (13 files)       ← synthesized cross-design patterns
    ├── questionnaires/ (2 files)   ← create-site + tweak-site intake specs
    └── briefs/                     ← saved briefs (per-project, may be empty in fresh installs)
```

## What you get

- **`/build-site`** — slash command that runs a 3–5-round intake questionnaire (via `AskUserQuestion`), picks playbook patterns to match the brief, writes a saved brief, and proposes a next step. Use when you want to build a new website.
- **7 specialist agents** — invokable via natural language ("analyze this design", "audit my SEO") or by name. They share the same knowledge base.
- **13 playbooks** synthesized from 55 modern web designs:
  - Layout family: hero-patterns, section-rhythm, navigation-patterns, footer-patterns
  - Visual family: typography-systems, color-systems, motion-vocabulary, microinteractions, glass-and-surface
  - Meta family: tech-stack-tells, copy-voice, empty-states-and-errors, batch-lineage
- **9 foundation files** with citations covering 2026-current modern web design, typography, color (OKLCH), layout, motion, performance + accessibility (WCAG 2.2), SEO post-AI-Overviews, AIEO (generative engine optimization), and the live tech-stack landscape (Next.js 16, Astro 6, Tailwind v4, Motion 12, etc.).
- **55 design extractions** — each is a 1500–2500-word analysis of a modern site (Aether, Velorah, Asme variants, Cinematic Space-Travel, TOONHUB, Prisma, NHM, MicroVisuals, Axion Studio, Orbis NFT, Aura email client, Mindloop, Viktor Oddy, CodeNest, SENTINEL AI, Nexora SaaS, dot. Nokia phone, Halo USD, Stellar.ai, Convix, Neuralyn, Behind the Lens, Duolingo style guide, plus 30+ more).

## Install

See [INSTALL.md](./INSTALL.md) for step-by-step instructions on Windows, macOS, and Linux.

**TL;DR:**

```bash
# Clone the repo
git clone https://github.com/<your-username>/modern-ui-design-system.git ~/code/modern-ui-design-system

# Symlink into Claude Code's plugin/skill folder
# macOS/Linux:
ln -s ~/code/modern-ui-design-system ~/.claude/skills/modern-ui-design-system

# Windows (run as Administrator in cmd.exe):
mklink /D "%USERPROFILE%\.claude\skills\modern-ui-design-system" "%USERPROFILE%\code\modern-ui-design-system"

# Copy the 7 agents into the global agents folder
cp ~/code/modern-ui-design-system/agents/*.md ~/.claude/agents/
```

Restart Claude Code. The skill auto-loads. Test by typing `/build-site` in any conversation.

## Why this exists

Most "build me a website" prompts produce generic SaaS landings. This system was trained on 55 real modern designs (sourced primarily from [motionsites.ai](https://motionsites.ai/) plus selected outliers) — so every recommendation cites a specific real-world pattern with measurements, easings, and accessibility notes attached.

When you type `/build-site`:
1. You answer 3–5 focused rounds of questions
2. The skill picks specific patterns from the 13 playbooks (e.g., "big-type editorial hero", "Mindloop-style scroll-driven word reveal", "fade-rise 3-class stagger")
3. It writes a brief that cites every chosen pattern by name
4. It proposes a next step (wireframe / hero-only mockup / full design)

## License

MIT. Contributions welcome.

## Credits

Built by [@flore](https://github.com/flore) with [Claude Code](https://code.claude.com).
