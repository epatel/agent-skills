# agent-skills

Claude Code skills (one directory per skill, `SKILL.md` + optional `references/`, `scripts/`, `assets/`). Projects install them by copying into `.claude/skills/`, following https://ai.memention.net/setup (source: `../ai-setup`). `README.md` is the skill list that setup reads, so keep it in sync when adding, renaming, or removing a skill.

## Commands

- Check agent docs: `python3 -I ../ai-setup/site/cards/check-agent-docs.py .`
- Smoke-test `project-discovery`: follow the "How to run" steps in `project-discovery/SKILL.md` with `<ROOT>` = `.`. On the first run it asks, then creates `.venv-tools/project-discovery/` in this repo. Git ignores that directory.

## Rules

- `description` says when to use the skill.
- After each edit, a hook (`.claude/hooks/check-skill.py`) checks four things. Fix each problem it reports.
  - `name` matches the directory.
  - `description` has at most 1024 characters.
  - README lists the skill.
  - The copies in `.claude/skills/<name>` and `../ai-setup/.claude/skills/<name>` match their source.
- `.claude/skills/review-agentic-setup` and `.claude/skills/ste-writing` are this project's installed copies: re-copy one after changing its source directory.
- Diagrams in skills are mermaid, never ASCII.
- Some skill changes need action in projects that have a copy of the skill. For such a change, add an `Affects: skill:<name>` item to `../ai-setup/site/cards/setup-changelog.md`, and increase the version in `site/setup`. If you do not, refresh mode never tells those projects to copy the skill again.
- Projects copy skills from the latest **release tag**, not `main`. After such a change, tag a release, `vYYYY.MM.DD` (`.2`, `.3` for later releases the same day), and name it in the changelog item. Push the tag before publishing the setup that names it. Tag only commits on `main`. Never move or delete a published tag. A fix gets a new tag.
- Claims about how Claude Code loads skills or settings must match `../ai-setup/cards/claude-code-loading.md`.

## Cards

- [standing-defaults](cards/standing-defaults.md) — adding a Python script or dependency to a skill, or a skill that stores data
