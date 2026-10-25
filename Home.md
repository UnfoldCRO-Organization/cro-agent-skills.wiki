# CRO Agent Skills — Wiki

A curated, leak-gated library of **Claude Code skills** for agency and product work: development, planning, SEO, security, data, and legal/compliance research — plus a tracked index of other good skill/tool repos.

- **Repo:** https://github.com/unfoldcro/cro-agent-skills
- **Skills index + install:** see the repo [README](https://github.com/unfoldcro/cro-agent-skills/blob/main/README.md)
- **Tracked good repos + comparison:** [GOOD-REPOS.md](https://github.com/unfoldcro/cro-agent-skills/blob/main/GOOD-REPOS.md)
- **Security policy:** [SECURITY.md](https://github.com/unfoldcro/cro-agent-skills/blob/main/SECURITY.md)
- **Using these outside Claude:** [AGENTS.md](https://github.com/unfoldcro/cro-agent-skills/blob/main/AGENTS.md)

## What a skill is

Each skill is a folder under `skills/` with a `SKILL.md` — YAML frontmatter (`name`, `description`) followed by Markdown instructions — and optional `references/`, `scripts/`, and `templates/`. No build step, no hosted service.

## Install

```bash
# all skills
cp -R skills/* ~/.claude/skills/

# or just one (keep the whole folder)
cp -R skills/seo-tech-stack ~/.claude/skills/
```

Restart Claude Code or start a new session so the skills are picked up.

## Does it work in every AI tool?

Partly. `SKILL.md` is Anthropic's Agent Skills format, so these are **native and auto-invoked in Claude Code and the Claude apps**. Other agents (Codex, Cursor, …) don't auto-discover them, but each skill is plain Markdown + optional `references/`/`scripts/`, so you can read, paste, or point any model at the file manually. The bundled scripts run anywhere.

## How the library is maintained

- 27 fully-generic skills mirror from a private source of truth through a scrub + leak gate; 5 client-flavoured ones are hand-cleaned in the repo.
- Third-party sources are listed (not vendored) in `third-party-sources.json`, with a weekly drift check.
- The good-repos list is reviewed on the 1st of each month (a scheduled workflow opens a reminder issue).

## Contributing

Open a pull request to `main`. Keep everything generic — no secrets, no personal or client data. The leak gate (`scripts/scrub_gate.py`) must pass before anything is published.
