# Progress

- `.agents/skills/` and `.claude/skills/` now both symlink directly to `../skills`.
- The README now lists `code-review` and `cookiecutter` and shows commands to install either or both.
- The staged `.gitignore` change is independent and should stay out of this commit.
- Cookiecutter now has CI, PyPI release, and application Dev-to-Prod workflow templates.
- PyPI release applies to libraries; Dev-to-Prod applies to applications. Combining them is for monorepos with both kinds of deliverables.

## Design decisions

- `skills/` is the canonical source of all repository skills.
- Both agent skill directories should resolve directly to `../skills`.

## TODO

- Apply the appropriate workflow template to a target project by replacing sample build and release settings with that repo's configuration.
- Review or commit the release scope clarification on `codex/cookiecutter-skill` when ready.
