# Agent Skills

Reusable skills for Claude Code and OpenAI Codex.

## Install

Install every skill from this repository into the current project for both agents with one command:

```sh
npx skills add sustainablenlp/skills --skill '*' --agent claude-code codex --yes
```

The Skills CLI creates agent-readable links in the project. Claude Code uses `.claude/skills/`; Codex uses `.agents/skills/`. Keep the generated `skills-lock.json` with your project if you want the installation to be reproducible for teammates. See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) for all options.

In this repository, both `.agents/skills/` and `.claude/skills/` are directory symlinks to `skills/`. Add each skill only under `skills/<name>/` so both agents see the same canonical files.

To install only one skill, replace `'*'` with its directory name, for example `--skill code-review`.

### Available skills

- `code-review` — review a change for concrete correctness, security, and requirement gaps.
- `cookiecutter` — bootstrap Python Makefile commands and CI, then choose PyPI releases for libraries or Dev-to-Prod deployment for applications. These release paths are normally alternatives; use both only for a monorepo with both kinds of deliverables.

Install one skill for both agents with its name:

```sh
npx skills add sustainablenlp/skills --skill code-review --agent claude-code codex --yes
npx skills add sustainablenlp/skills --skill cookiecutter --agent claude-code codex --yes
```

## Update

From the project where the skills were installed, update them with:

```sh
npx skills update --yes
```

To update only selected skills in a project containing other managed skills, list their names:

```sh
npx skills update code-review cookiecutter --yes
```

The CLI checks the recorded source and downloads changed skill contents. Re-run the install command above to add skills introduced in a later release.

## Use

Start Claude Code or Codex in the project after installation. Ask the agent to use an installed skill by name, or use the agent's skill picker/command where available. The root [`CLAUDE.md`](CLAUDE.md) and [`AGENTS.md`](AGENTS.md) describe how each agent should discover and follow repository skills.

**Claude Code note:** Claude Code may also provide a built-in `/code-review`. Installing this repository's skill under the same name can shadow that command. If you need both, install this skill under a distinct name with `npx skills add sustainablenlp/skills --skill code-review --rename repo-code-review --agent claude-code --yes`, or install it only for Codex.

## Developing this repository

Each skill lives in its own directory under `skills/` and must include a `SKILL.md` with `name` and `description` frontmatter. The Skills CLI discovers these files when installing the repository.

## Archive of helpful public skills & plugins
- https://github.com/mattpocock/skills
- https://github.com/obra/superpowers
- https://github.com/affaan-m/ecc
- https://github.com/janestreet/agent_skills: socratic-tutor
- https://github.com/DietrichGebert/ponytail: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.
- https://github.com/cursor/plugins
