# Contributing to CrawlClick's public repositories

Thank you for helping. These guidelines apply to every public repository in the organisation
unless that repository has its own `CONTRIBUTING.md`.

## Before you start

- **Bugs and corrections:** open an issue with what you expected, what happened, and a minimal
  reproduction. For the crawler registry, link the vendor's own documentation. That is the only
  source we accept for an entry.
- **Features:** open an issue to discuss it first. The SDKs follow the API exactly, so a feature the
  API does not have cannot be added to a client.
- **Security issues:** do not open an issue. See [SECURITY.md](SECURITY.md).

## Pull requests

- Keep each pull request to one change and include tests. Tests must be hermetic, with no network
  and no real keys.
- Run the repository's checks locally (its `README.md` says how). CI must pass.
- Credentials come from environment variables, never literals, in code, tests and docs.
- Money is integer micro-dollars. Never use floating point for an amount.
- Never weaken disclosure. A placement is always shown as sponsored.

By contributing, you agree that your contribution is licensed under the repository's licence
(Apache-2.0 unless the repository says otherwise).

## Code of conduct

Everyone who takes part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
