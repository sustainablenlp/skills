# Progress

- `.agents/skills/` and `.claude/skills/` now both symlink directly to `../skills`.
- The README now lists `code-review` and `cookiecutter` and shows commands to install either or both.
- The staged `.gitignore` change is independent and should stay out of this commit.

## Design decisions

- `skills/` is the canonical source of all repository skills.
- Both agent skill directories should resolve directly to `../skills`.

## TODO

- The symlink layout, README installation instructions, and `cookiecutter` skill are committed together.
- The user's independent `.gitignore` change remains staged separately.
