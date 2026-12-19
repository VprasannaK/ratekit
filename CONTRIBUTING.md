# Contributing to RateKit

Thanks for helping. By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Prerequisites

- .NET SDK 10.0.100 or a later 10.0 release (see `global.json`)
- Docker, running, for tests that use Redis or PostgreSQL (Testcontainers)

## Build and test

```sh
dotnet restore
dotnet build -c Release
dotnet test -c Release
```

Warnings are treated as errors. Package versions are managed centrally in `Directory.Packages.props`.

## Branch naming

Branch from `main` and use `<type>/<short-description>`, for example `feat/gcra-limiter` or `fix/redis-expiry`.

## Commit style

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>(<optional scope>): <description>
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`.
Mark breaking changes with `!` (`feat!: ...`) or a `BREAKING CHANGE:` footer.

## Pull request checklist

- [ ] The title follows Conventional Commits
- [ ] `dotnet build -c Release` succeeds with zero warnings
- [ ] CI is green on the PR
- [ ] All tests pass, with Docker running
- [ ] New behaviour and bug fixes have tests
- [ ] Public APIs have XML documentation and are listed in the PublicAPI files
- [ ] Documentation is updated where needed
- [ ] `CHANGELOG.md` has an entry under Unreleased

## Reporting problems

Use the issue templates for bugs and feature requests. For security problems, follow [SECURITY.md](SECURITY.md) instead.
