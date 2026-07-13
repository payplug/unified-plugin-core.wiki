# Branching model

- `feature/**` branches are opened as pull requests against `develop`.
- A `release/X.Y.Z` branch is cut from `develop` for release candidates.
- Once a release branch is merged into `master`, a tag `X.Y.Z` is pushed to publish the release.
- A `patch/*` branch fixes a specific version rather than introducing new scope. Where it's cut
  from depends on which version it's fixing:
  - `patch/X.Y.Z` (no `-rcN`) branches from `master` to patch an already-published release.
  - `patch/X.Y.Z-rcN` branches from the corresponding still-open `release/X.Y.Z` branch to fix
    that pre-release before it's finalized.
- CI (see [Architecture](Architecture)) runs on `release/**` and `patch/**` branches too, not just
  `develop`/`master` — this matters because patch branches merge into release branches (e.g.
  `patch/0.0.2-rc0` → `release/0.0.2`), not always directly into `master`.

# Tagging

- Creating a `release/*` branch automatically publishes an `X.Y.Z-rc0` pre-release tag.
- Pushing a plain `X.Y.Z` tag on `master` publishes the corresponding GitHub release.
- Both cases auto-generate release notes from merged pull requests/commits.

# Versioning

The project follows semantic versioning (`MAJOR.MINOR.PATCH`).
