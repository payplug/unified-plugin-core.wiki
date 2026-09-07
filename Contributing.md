# Local setup

See the [Home](Home) page for `make install` and the available `make` targets. All tooling runs
inside a dev Docker container — no local PHP/Composer install required.

Before committing, make sure the full quality gate passes:

```
make quality
```

This runs code style checks, PHPStan static analysis, and the PHPUnit suite — the same checks
enforced in CI.

# Code conventions

- Follow PSR-12 and the existing code style; `make cs-fix` applies formatting automatically.
- New code goes under the existing `src/` categories (`Auth/`, `Contracts/`, `DataValues/`,
  `Dto/`, `Exceptions/`, `Output/`, `Services/`, `Traits/`, `Utilities/Helpers/`, `Validators/`)
  rather than new top-level directories — see [Architecture](Architecture).
- No PHP syntax newer than 7.1 in `src/` or `tests/` (see [Architecture](Architecture) for why).
  This is checked automatically in CI and locally via git hooks.

# Naming conventions

CaptainHook enforces both of these on commit (see [Architecture](Architecture) for the CI side):

- **Commit messages** must match a Jira ticket prefix (`PRE-<n>: ...` or `SMP-<n>: ...`), or, for
  fixes riding along on a patch/release branch with no ticket of their own, `PATCH-X.Y.Z: ...` /
  `PATCH-X.Y.Z-rcN: ...`.
- **Branch names** must match `(feature|fix|hotfix|refactor)/(PRE|SMP)-<n>...` for ticketed work,
  or `(release|patch)/x.y.z` with an optional `-rcN` suffix (e.g. `release/0.0.2`,
  `patch/0.0.2-rc0`) — see [Release process](Release-process) for what each branch type is for.

# Pull requests

- Branch from `develop` and open pull requests against `develop` (see
  [Release process](Release-process) for `release/*`/`patch/*` branches, which follow a different
  flow).
- Keep PRs focused and include tests for new behavior.
- A git hook (CaptainHook) runs code style checks on commit; CI re-runs the full quality and
  compatibility matrix on the PR.
