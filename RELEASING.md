# Releasing

Publishing runs from GitHub Actions, never from a laptop:

- **Stable**: a merge to `main` that changes shipping files publishes the next
  patch to `latest` with provenance, then tags `vX.Y.Z` and opens a GitHub
  release. A push that only touches `docs/`, `openspec/`, `test/`, `smoke/` or
  the workflows publishes nothing: it cannot change the tarball.
- **Preview**: a non-draft pull request from this repository publishes
  `<version>-beta.<run_number>` to the `beta` dist-tag, so a branch is
  installable before it merges. `v*-beta*` tags and manual runs do the same.

No `NPM_TOKEN` secret is used: npm validates the workflow's OpenID Connect
(OIDC) identity (trusted publisher bound to this repository and `ci.yml`).
