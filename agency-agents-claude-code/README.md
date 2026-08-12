# Agency Agents — Design, Product, Strategy, Marketing

Selected agents from https://github.com/msitarzewski/agency-agents (54 files: design, product,
strategy, marketing divisions). These are Claude Code sub-agent persona files (YAML frontmatter +
markdown instructions), not Cowork Skills.

## Folders

- `flat/` — all 54 `.md` files in one folder, ready to drop straight into `~/.claude/agents/`
- `agents/design/`, `agents/product/`, `agents/strategy/`, `agents/marketing/` — same files,
  organized by division (better for a repo you'll browse or extend later)

## Install into Claude Code (on your machine)

```bash
mkdir -p ~/.claude/agents
cp flat/*.md ~/.claude/agents/
```

Then in a Claude Code session: "activate UI Designer mode" (or any other agent name from the
frontmatter) to use one.

## Push to your own GitHub repo

I don't have a GitHub connector authorized in this session, so I can't push on your behalf.
From a terminal on your machine:

```bash
# 1. Create a new repo on GitHub first (via github.com or `gh repo create`), then:
cd agency-agents-claude-code
git init
git add .
git commit -m "Add design, product, strategy, marketing agents from agency-agents"
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```

If you'd rather I do this directly, connect a GitHub MCP connector in Claude settings and ask me
again — I'll search for it and push for you.

## Source

Full repo (all divisions, install scripts, other tool integrations):
https://github.com/msitarzewski/agency-agents — MIT licensed.
