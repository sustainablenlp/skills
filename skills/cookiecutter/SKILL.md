---
name: cookiecutter
description: Use when bootstrapping Python Makefile commands, GitHub Actions CI/CD for tests and package or application releases, or organizing a repository into clear modules. Establishes a virtual environment, resolves requirements from the pyproject.toml and requirements.txt project structure, provides separate test and run targets, and guides modularization, abstraction, and separation of duties.
---

# Python Makefile bootstrap pattern

Use this skill when a Python repository needs a consistent local command interface for environment setup, dependency resolution, tests, and launching. Inspect the existing package and test commands first, then adapt target recipes without changing application behavior.

Also apply the modularization guidance when a concern such as authentication, database access, external integrations, or a domain workflow has grown large enough to obscure the main application flow. First understand current call sites and boundaries; then isolate that concern behind a small module API, keep the caller focused on orchestration, and update documentation and tests with the move.

## Files and conventions

- `pyproject.toml` is the source of project metadata, supported Python versions, build configuration, and tool settings.
- `requirements.txt` lists installable runtime/development requirements (pin versions according to the repository's policy). It may contain a comment when the project currently has no third-party dependencies.
- `Makefile` defines `venv`, `resolve-requirements`, `tests`, and `run` as separate targets.
- `.github/workflows/ci.yml` runs the project's test target on pushes and pull requests with read-only repository permissions.
- `.github/workflows/release.yml` runs on version tags, validates the package version, tests and builds distributions, and optionally publishes a Python package to PyPI with GitHub OIDC.
- `.github/workflows/deploy-application.yml` is the application pattern: test and build once, deploy the artifact to Dev, then promote that same artifact to Prod for a version tag.
- Keep the virtual environment in `.venv/` and invoke Python and pip through that environment for all project actions.
- Group related responsibilities in dedicated packages/directories (for example, `auth/` for identity/session adapters and `database/` for persistence). Keep each module cohesive and expose a small, explicit interface to the rest of the app.
- Keep browser presentation assets (HTML, CSS, and client-side JavaScript) together in a dedicated `frontend/` directory when they form a cohesive UI. Serve them through explicit static routes or the framework's static-file mechanism, and keep API/domain handling outside that directory.
- Separate duties: HTTP/domain handlers should orchestrate operations, not embed provider-specific auth, SQL connection policy, or unrelated presentation logic. Put provider registries/config parsing, token/session validation, and other independent concerns in their owning module.
- Prefer focused functions and dependency injection/callbacks at module boundaries over duplicating behavior or adding broad abstractions without a second concrete use case. Preserve existing behavior while moving code.
- After modularizing, trace imports, static-asset routes, deployment routing, tests, Make targets, and README references so no call site or documentation points at the old location.

## Dependency graph

1. `venv` creates `.venv` with the selected `PYTHON` executable when it does not already exist.
2. `resolve-requirements` depends on `venv` and installs `requirements.txt` through `.venv/bin/python -m pip`.
3. Every operational target, including tests and launch, depends on both `venv` and `resolve-requirements`.
4. Keep tests and launching separate: `make tests` runs the repository's test command, and `make run` starts the app's normal local entry point.
5. Make the default target useful and non-interactive, typically `all: tests`; do not make the default target start a long-running server.

## Optional: interactive release preparation

When maintainers manually select a semantic version and then publish by tag,
use [Interactive release preparation](references/interactive-release-preparation.md)
to add a local `make release` command. Keep it separate from default targets
and CI. Follow an existing automated release policy when the project has one.

## Optional: automatic patch releases

When maintainers explicitly authorize a release bot to commit version changes
directly to the default branch after CI, apply the
[automatic patch release pattern](references/automatic-patch-releases.md).
Preserve the interactive path for deliberate version bumps and publish those
versions as prepared.

## Implementation checklist

- Read the project README and existing config to identify the correct Python executable, supported Python range, test command, and app entry point.
- When moving frontend assets, preserve the public URL contract or update every HTML link, module import, static route, serverless/static deployment rule, browser test, and developer document that references it. Keep the browser bundle free of server-only modules and secrets.
- Preserve current project commands and target names when they already exist; add dependencies between targets rather than duplicate setup logic.
- Use Make variables such as `PYTHON`, `VENV`, and `VENV_PYTHON` so contributors can override the interpreter and environment path.
- Ensure dependency resolution always follows environment creation and all operational targets follow both setup steps.
- Document the Make commands and note that generated `.venv` contents should not be committed.
- When adding `make release`, add the release instructions to the target repository's README. Tell maintainers to run `make release`, choose a version bump, and enter a commit message. Explain how to review and merge the generated commit, then when to push the matching tag to publish.
- If a target is added for tests, ensure the configured test discovery path exists and the target reports test failures through Make's exit status.
- Add GitHub Actions workflows when the project needs CI or releases. Start from `templates/.github/workflows/ci.yml` and `templates/.github/workflows/release.yml`, then adapt the Python versions, Make target, build backend, package version source, package name, and release destination to the target project.
- Keep CI triggers limited to pushes and pull requests, grant only `contents: read`, and cancel superseded runs for the same ref. Run the same documented Make test target in CI that contributors use locally.
- Trigger release workflows from version tags such as `v1.2.3`. Before building, verify the tag matches the package version source. Run tests before creating artifacts and fail if the build produced no distributions.
- Keep release publishing separate from the build job. For PyPI, use a protected GitHub environment and trusted publishing through OIDC; do not add long-lived PyPI tokens to workflow secrets. Configure the PyPI trusted publisher before creating the first release.
- If the project publishes to another registry or performs project-specific validation, add a dependent job after the package publish step. Do not copy MCP Registry validation or publishing steps unless the target project actually publishes an MCP Registry listing.
- If the project is not a distributable Python package, keep the CI workflow and omit or replace the release/publish workflow instead of leaving placeholder package settings enabled.
- Choose one release path from the repository's deliverable type. Use `release.yml` and PyPI publishing only for a library/package; use `deploy-application.yml` and Dev-to-Prod CI/CD only for a deployable application. These paths are mutually exclusive for most repositories.
- Combine both paths only when a large monorepo contains independently releasable libraries and deployable applications. Scope triggers, version checks, artifacts, and publish/deploy jobs to the relevant packages or applications so one release does not run the other product's release path.
- Inspect deployment docs, scripts, hosting platform, artifact format, branch/release strategy, and environment requirements before generating application release jobs. A deployable application needs a CI/CD promotion path from Dev to Prod.
- For applications, adapt `templates/.github/workflows/deploy-application.yml`: run checks, build one immutable artifact, deploy it to the development environment, and promote that exact artifact to production only for a release tag. Configure a protected GitHub `production` environment with required reviewers and environment-scoped secrets or OIDC permissions. Replace the sample build/deploy scripts with the repo's actual commands; do not leave placeholder scripts in a finished workflow.
- Preserve any existing deployment strategy and environments. If a project uses separate Dev and Prod branches, approvals, canaries, migrations, or a platform-specific release command, model those stages explicitly rather than forcing the tag-and-PyPI package flow onto an application.
