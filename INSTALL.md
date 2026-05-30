# Install — Modern UI Design System

Three options, from simplest to most flexible.

## Option A — Direct clone into `~/.claude/skills/` (simplest)

Clone the repo straight into the Claude Code skills folder. No symlinks. Future updates = `cd ~/.claude/skills/modern-ui-design-system && git pull`.

### macOS / Linux

```bash
cd ~/.claude/skills
git clone https://github.com/<your-username>/modern-ui-design-system.git
cp ~/.claude/skills/modern-ui-design-system/agents/*.md ~/.claude/agents/
```

### Windows (PowerShell)

```powershell
cd "$env:USERPROFILE\.claude\skills"
git clone https://github.com/<your-username>/modern-ui-design-system.git
Copy-Item "$env:USERPROFILE\.claude\skills\modern-ui-design-system\agents\*.md" "$env:USERPROFILE\.claude\agents\"
```

### Windows (Git Bash)

```bash
cd ~/.claude/skills
git clone https://github.com/<your-username>/modern-ui-design-system.git
cp ~/.claude/skills/modern-ui-design-system/agents/*.md ~/.claude/agents/
```

## Option B — Clone anywhere, symlink into `~/.claude/`

Keep the repo in your dev folder; symlink into Claude's location. Best if you want one canonical clone.

### macOS / Linux

```bash
# Clone wherever you want
git clone https://github.com/<your-username>/modern-ui-design-system.git ~/code/modern-ui-design-system

# Symlink the skill folder
ln -s ~/code/modern-ui-design-system ~/.claude/skills/modern-ui-design-system

# Symlink the agents
for f in ~/code/modern-ui-design-system/agents/*.md; do
  ln -s "$f" ~/.claude/agents/$(basename "$f")
done
```

### Windows (cmd.exe, run as Administrator)

```cmd
git clone https://github.com/<your-username>/modern-ui-design-system.git %USERPROFILE%\code\modern-ui-design-system

mklink /D "%USERPROFILE%\.claude\skills\modern-ui-design-system" "%USERPROFILE%\code\modern-ui-design-system"

REM Symlink each agent (run for each .md file)
for %f in ("%USERPROFILE%\code\modern-ui-design-system\agents\*.md") do mklink "%USERPROFILE%\.claude\agents\%~nxf" "%f"
```

## Option C — Install via Claude Desktop UI

If your Claude Desktop has the Skills panel (some versions do):

1. Open Claude Desktop
2. Sidebar → **Customize** → **Skills**
3. Click **+** next to "Personal plugins"
4. Paste the GitHub repo URL: `https://github.com/<your-username>/modern-ui-design-system`
5. Done — the skill auto-installs

## Verify install

After install, **restart Claude Code** (or start a new conversation) and check:

```
You: /build-site

Claude: [should respond with the intake questionnaire — 3-5 question rounds]
```

If the skill doesn't appear in your slash-command list, check:

- `~/.claude/skills/modern-ui-design-system/skills/build-site/SKILL.md` exists
- The file has YAML frontmatter at the top (`---\nname: build-site\ndescription: ...\n---`)
- `~/.claude/agents/` contains the 7 design `.md` files
- You restarted Claude Code after install

## Updating

```bash
cd ~/.claude/skills/modern-ui-design-system  # or wherever you cloned it
git pull
```

Knowledge base files (foundations, designs, playbooks) get refreshed. Agents and the skill get the latest definitions. No restart needed for content updates; restart if you changed SKILL.md frontmatter.

## Uninstall

```bash
# Option A install:
rm -rf ~/.claude/skills/modern-ui-design-system
rm ~/.claude/agents/{design-analyzer,design-synthesizer,site-architect,seo-strategist,aieo-strategist,motion-specialist,type-color-specialist}.md

# Option B install:
rm ~/.claude/skills/modern-ui-design-system  # removes symlink only
rm ~/.claude/agents/{design-analyzer,design-synthesizer,site-architect,seo-strategist,aieo-strategist,motion-specialist,type-color-specialist}.md
# Then optionally rm -rf ~/code/modern-ui-design-system if you don't need the source
```

## Troubleshooting

**Q: The `/build-site` slash command doesn't appear.**
- Check `~/.claude/skills/modern-ui-design-system/skills/build-site/SKILL.md` exists
- Check that file has valid YAML frontmatter (no missing `---`, no syntax errors)
- Restart Claude Code (close all windows, reopen)

**Q: The skill loads but can't find the knowledge files.**
- Paths in `SKILL.md` use `~/.claude/skills/modern-ui-design-system/knowledge/...` — the tilde should resolve to your home directory. If your install is at a non-standard location, edit `SKILL.md` and the 7 agent files to use the correct absolute paths.

**Q: The agents don't fire on natural-language requests.**
- The 7 `.md` files must be in `~/.claude/agents/` directly (not in a subfolder)
- Check the frontmatter `description:` field — Claude uses that to decide when to invoke
