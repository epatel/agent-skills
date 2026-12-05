# agent-skills

Claude Code skills for code structure, planning, and writing. Each skill is one directory with a `SKILL.md` file. Some skills add a `references/` directory for longer material.

Claude reads the `description` field in each `SKILL.md` to decide when a skill applies. You can also name a skill directly.

## Skills

### Code structure

| Skill | What it does |
| --- | --- |
| `state-machines` | Replaces boolean-flag soup with a named state enum and a transition table. |
| `adt-types` | Turns anemic records into abstract data types that hide their representation. |
| `clean-modules` | Restores module boundaries: one public surface, one direction of dependency. |
| `focused-refactor` | Applies the three skills above to one bounded concept, in order. |

### Project work

| Skill | What it does |
| --- | --- |
| `project-discovery` | Builds an architecture digest of an unfamiliar repository with tree-sitter. |
| `makefile-actions` | Writes a Makefile that lists and runs the real commands of a project. |
| `design-system` | Sets up design tokens for color, spacing, and type, with light and dark themes. |
| `review-agentic-setup` | Reviews and updates the agent configuration of a project. |
| `double-check` | Reviews a change for completeness, correctness, safety, and simplicity, and verifies it. |
| `minimal-repro` | Builds a small separate program with the project's versions to reproduce a bug, test a fix, or probe an API. |
| `dx-boost` | Improves developer experience in short cycles: asks what hurts, checks a fresh clone, then fixes one pain point with the smallest change. |

### Thinking and writing

| Skill | What it does |
| --- | --- |
| `backward-planning` | Plans from a clear success outcome back to the goals that cause it. |
| `ste-writing` | Rewrites prose into ASD-STE100 Simplified Technical English. |

## Install

Install skills per project. A project skill lives in `.claude/skills/` inside the repository, and you commit it with the repository. Then every collaborator, worktree, and fresh clone gets the same version, and the skill triggers only in projects where it applies.

1. Go to the root of the project.
2. Copy the skills that the project needs from the latest release. Each release has a tag `vYYYY.MM.DD`, with `.2`, `.3` for later releases the same day. `main` may hold unreleased changes.
   ```sh
   REPO=https://github.com/epatel/agent-skills.git
   TAG=$(git ls-remote --tags --refs "$REPO" | sed 's|.*/||' | sort -V | tail -1)
   SRC=$(mktemp -d) && echo "clone in $SRC"
   # An annotated tag makes git print "... is not a commit!". That warning is harmless.
   git -c advice.detachedHead=false clone -q --depth 1 --branch "$TAG" "$REPO" "$SRC" && echo "agent-skills $TAG"
   mkdir -p .claude/skills
   cp -R "$SRC/focused-refactor" .claude/skills/
   rm -rf "$SRC"        # when every skill you need is copied
   ```
3. Commit `.claude/skills/`.
4. Use the skill. Skills live-reload, so the running session sees it. If `.claude/skills/` did not exist when the session started, run `/reload-skills` first.

Copy, do not link. A link points into your home directory and breaks for collaborators and fresh clones. Install only the skills that match the work of the project. Each installed skill puts its description into every session of that project.

The setup at https://ai.memention.net/setup does these steps for you. It records each skill as `skill:<name>`, and the release as `skills_release`, so that a later refresh can update them.

A personal install in `~/.claude/skills/` loads the skill in every project on the machine and is not shared. Use it only for a skill that you want everywhere and that no collaborator needs.

## Add a skill

1. Make a directory with the name of the skill.
2. Write `SKILL.md` in that directory.
3. Give the file YAML frontmatter with a `name` field and a `description` field.
4. Write the `description` so it states what the skill does and when to use it. Claude matches on this text.
5. Put long reference material in a `references/` directory. Keep `SKILL.md` short.

## License

MIT. See [LICENSE](LICENSE). `ste-writing` adapts another MIT-licensed work and keeps that notice in `ste-writing/LICENSE.txt`.
