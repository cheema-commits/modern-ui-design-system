# Modern UI — Knowledge Base Index

A multi-agent design knowledge system. Per-design notes feed playbooks; playbooks feed new builds and audits.

## Structure

```
C:/Users/flore/Documents/Modern UI/knowledge/
├── INDEX.md                        ← you are here
├── foundations/                    ← baseline principles, refreshed periodically
│   ├── modern-web-design.md        ← philosophy + trends 2025/2026
│   ├── typography.md               ← type systems
│   ├── color-systems.md            ← color, dark mode, OKLCH
│   ├── layout-and-composition.md   ← grids, IA, navigation
│   ├── motion-and-microinteractions.md
│   ├── performance-and-accessibility.md
│   ├── seo-2026.md                 ← VOLATILE — refresh quarterly
│   ├── aieo-fundamentals.md        ← VOLATILE — refresh monthly
│   └── tech-stack.md               ← VOLATILE — refresh quarterly
├── designs/                        ← per-design extractions (1 file per analyzed site)
│   └── (empty until you share designs)
├── playbooks/                      ← synthesized patterns across designs
│   └── (empty until enough designs are analyzed)
├── briefs/                         ← per-project briefs from site-architect
│   └── (created on demand)
├── audits/                         ← SEO/AIEO/perf/a11y audits
│   └── (created on demand)
└── questionnaires/                 ← intake question sets
    ├── create-site.md
    └── tweak-site.md
```

## Agents (global, in `~/.claude/agents/`)

| Agent | Role | When it fires |
|---|---|---|
| `design-analyzer` | Extracts every design decision from ONE site/image into `knowledge/designs/` | When you share a design or URL |
| `design-synthesizer` | Reads all per-design notes, merges them into playbooks | After new designs are added |
| `site-architect` | Orchestrates new builds and tweaks; runs the intake questionnaire | When you ask to create or tweak a site |
| `seo-strategist` | Plans/audits SEO | When you ask about ranking or SEO |
| `aieo-strategist` | Plans/audits AI engine visibility | When you ask about AI search / citations |
| `motion-specialist` | Locks down motion spec for a build | Called by site-architect when motion is central |
| `type-color-specialist` | Locks down typography and color systems | Called by site-architect during a build |

## Workflow

### To analyze a new design
You share a URL or image. The main agent invokes `design-analyzer`. Result: a new file in `knowledge/designs/`.

After every 3–5 new designs, invoke `design-synthesizer` to update playbooks.

### To create a new site
You say "build me a site" or describe a project. The main agent invokes `site-architect`. It:
1. Reads `knowledge/questionnaires/create-site.md`
2. Runs the questionnaire in 3–5 rounds (via `AskUserQuestion`)
3. Reads playbooks, picks patterns
4. Writes a brief to `knowledge/briefs/`
5. Optionally calls `motion-specialist`, `type-color-specialist`
6. Asks how you want to proceed (wireframe, mockup, code)

### To tweak an existing site
You point at the URL or repo. The main agent invokes `site-architect` in tweak mode, which runs `tweak-site.md` questions, optionally invokes `design-analyzer` on the current state, and proposes ranked moves.

### To audit SEO or AIEO
You ask. The main agent invokes `seo-strategist` and/or `aieo-strategist`. Output goes to `knowledge/audits/`.

## How to invoke an agent

In a conversation with the main Claude agent, you can:
- Describe what you want — the agent will pick the right specialist
- Or explicitly say "use the design-analyzer" / "spawn the site-architect"

## Refresh policy

| File | Cadence |
|---|---|
| foundations/seo-2026.md | Quarterly (Google updates monthly) |
| foundations/aieo-fundamentals.md | Monthly (new field, fast-changing) |
| foundations/tech-stack.md | Quarterly (lib versions, new entrants) |
| foundations/modern-web-design.md | Twice a year |
| Other foundations | Once a year |

When the API session resets, ask any of the strategist agents to run `WebSearch` and update their foundation file.

## Last events

- **2026-05-28** — System initialized. 9 foundation files written from training-data knowledge. Web-research enrichment pending (session limit hit on first attempt).

## Open todos
- [ ] Refresh `seo-2026.md`, `aieo-fundamentals.md`, `tech-stack.md` with WebSearch after API reset
- [ ] Add `modern-web-design.md` source URLs
- [ ] Receive first batch of design references from user
- [ ] Once 3+ designs analyzed, build first playbooks

---
*Last updated: 2026-05-28*
