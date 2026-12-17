# Interactive release preparation

Use this pattern for a project whose maintainers choose a version and publish
or deploy via a separate version-tag workflow. The command creates a local
release commit. Pushing the version tag is a separate step after merge and CI.

## Make target

Adapt this example to the project's environment target and Python variable.
Keep the prompt out of the default target and all CI jobs.

```makefile
.PHONY: release
release: venv ## Choose a version bump and commit release files locally
	@"$(VENV_PYTHON)" scripts/prepare_release.py
```

## Helper behavior

1. Identify the tracked release files. Stop if any already have staged or
   unstaged edits. Read the current version from the project's canonical version source, such as
   `project.version` in `pyproject.toml`. Show it before prompting for
   `patch`, `minor`, or `major`. Abort on invalid input, end of input, or
   cancellation before writing release files.
2. Apply the requested bump to the canonical version and synchronized release
   metadata. For example, from `1.2.3`, patch produces `1.2.4`, minor produces
   `1.3.0`, and major produces `2.0.0`. Use the project's package tooling when
   it can update the canonical version without reformatting unrelated content.
3. Update only the metadata this deliverable uses, such as a package manifest,
   image tag, or distribution descriptor. Use the project's existing dependency
   resolution target to refresh committed lockfiles and exports where required.
4. Verify that the resulting version and references agree with the release
   workflow's expected tag. Stage the edits in a temporary copy or restore all
   touched release files if a write, resolution, or validation fails.
5. Show a summary of the proposed changes and prompt for a commit message.
   Offer a conventional default such as `chore(release): prepare v1.2.4`. Commit
   only the release paths and preserve unrelated staged and unstaged edits.
   Restore the release files if the prompt is cancelled. If Git rejects the
   commit, report the failure and leave the prepared changes available.
6. Print the proposed tag and next steps for reviewing and merging the local
   commit. Leave tagging, pushing, publishing, and deploying to the documented
   release workflow.

Exercise all three choices in a temporary checkout, plus invalid input and a
forced resolver failure. Verify the metadata is synchronized in the resulting
commit, only the intended files were committed, and unrelated changes are
preserved. Check commit message cancellation and a rejected Git commit as well.
