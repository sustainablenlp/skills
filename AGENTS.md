# Skills repository instructions

When a skill from this repository is installed, read its `SKILL.md` and follow its instructions when the user's task matches its description. Skills are exposed under `.agents/skills/` in the project; the canonical source in this repository is under `skills/`.

Do not assume every skill applies to every task. If no installed skill matches, proceed normally.

Before moving commits between branches, inspect the current branch, branch ancestry, commit list, and worktree state. Move only the commits the user identified, and preserve unrelated commits and untracked files.

When documenting alternative workflows, state which project type each applies to; treat library publishing and application deployment as mutually exclusive unless a monorepo contains both.
