# Opt-in automatic patch releases

Use only with explicit authorization for a release bot to create version
commits directly on the default branch. Document the opt-in, release triggers,
required branch and tag permissions, and recovery in the target README.
Keep the interactive `make release` path available for maintainers.

1. Trigger preparation only after successful push CI for the default branch
   in the same repository. Ignore pull request runs. Serialize release work and
   fetch the default branch and version tags before deciding what to publish.
   Verify the tested commit is still the branch tip before modifying it.
2. If the checked-in version has no release tag and is newer than the previous
   release, honor that version exactly. This is how a version prepared through
   `make release` gets published without a second bump. If the checked-in version
   is already released, increment its patch component, synchronize release
   metadata and dependency exports, and commit only those files.
3. Validate that the version, tag, and artifact references agree, then tag the
   exact release commit. Use a normal fast-forward push and update the branch
   and tag atomically where supported. Never overwrite an existing tag or force
   a protected branch. If main advances, let its successful CI run take over.
4. Call the same reusable publishing workflow used for manual tag releases.
   A tag created with the workflow's `GITHUB_TOKEN` does not trigger a separate
   tag-push workflow. Use the built-in token with the minimum required job
   permissions; do not introduce a broader token to trigger publication.
5. Make publication retries reuse the existing version and its verified
   artifact. Failed publication must not cause a second patch bump.

Verify that successful ordinary merges prepare a patch, manually prepared
versions are retained, failed CI and stale branch heads do not publish, and
retries do not overwrite an existing release.
