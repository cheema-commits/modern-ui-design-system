# Install — Modern UI Design System

This repo is a **Claude Code plugin marketplace**. Installing is two commands inside Claude Code — no manual file copying, no path editing. The skill (`/build-site`) and all 7 agents load automatically.

## Option A — Plugin marketplace (recommended)

Inside any Claude Code session, run:

```
/plugin marketplace add florevapakistan-netizen/modern-ui-design-system
/plugin install modern-ui-design-system@modern-ui
```

- Line 1 registers this GitHub repo as a marketplace named `modern-ui`.
- Line 2 installs the `modern-ui-design-system` plugin from it.

Restart Claude Code (or start a new conversation). Then type `/build-site` to confirm.

That's the whole thing. The plugin bundles the skill, the 7 agents, and the full knowledge base (9 foundations, 55 design extractions, 13 playbooks), so everything works immediately.

### Updating later

```
/plugin marketplace update modern-ui
```

Pulls the latest from GitHub.

### Uninstalling

```
/plugin uninstall modern-ui-design-system@modern-ui
/plugin marketplace remove modern-ui
```

## Option B — Manual clone (if you prefer files on disk)

```bash
# macOS / Linux / Windows (Git Bash)
git clone https://github.com/florevapakistan-netizen/modern-ui-design-system.git ~/.claude/skills/modern-ui-design-system
cp ~/.claude/skills/modern-ui-design-system/agents/*.md ~/.claude/agents/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/florevapakistan-netizen/modern-ui-design-system.git "$env:USERPROFILE\.claude\skills\modern-ui-design-system"
Copy-Item "$env:USERPROFILE\.claude\skills\modern-ui-design-system\agents\*.md" "$env:USERPROFILE\.claude\agents\"
```

Restart Claude Code, then `/build-site`.

## Verify

```
You: /build-site
Claude: [responds by detecting the website type and asking a tailored question round]
```

If it doesn't appear:
- Confirm the plugin installed: `/plugin` (lists installed plugins)
- Restart Claude Code after install
- For manual installs, confirm `~/.claude/skills/modern-ui-design-system/skills/build-site/SKILL.md` exists and `~/.claude/agents/` has the 7 design `.md` files

## What gets installed

| Component | What it does |
|---|---|
| `/build-site` skill | Type-aware website intake → precise brief → recommended patterns |
| 7 agents | design-analyzer · design-synthesizer · site-architect · seo-strategist · aieo-strategist · motion-specialist · type-color-specialist |
| knowledge/ | 9 foundations · 55 design extractions · 13 playbooks · 2 questionnaires |

## Notes for plugin installs

- The skill and agents resolve the bundled knowledge base automatically (they Glob for it), so they work regardless of where Claude Code places the plugin on disk.
- Briefs are written next to the knowledge base when writable, otherwise to `./briefs/` in your current project — the skill tells you where it saved.

## Troubleshooting

**`/plugin marketplace add` says repo not found** — the repo must be public, and the path is `owner/repo` (e.g. `florevapakistan-netizen/modern-ui-design-system`), not a full URL.

**Skill installs but can't find knowledge files** — start a fresh conversation so the plugin is fully registered; the skill Globs for `**/modern-ui-design-system/knowledge/INDEX.md` on first use.

**Agents don't fire on natural language** — they auto-load from the plugin's `agents/` folder on install; restart Claude Code if they don't appear.
