# Releasing

How CrawlClick's public packages are versioned and published. Nothing is on a package registry yet: every package installs from GitHub. This page is the standard for when they are published.

## Versions

- Every package follows [semantic versioning](https://semver.org/) and keeps a `CHANGELOG.md`.
- A release is a tag `vX.Y.Z` on `main` with a GitHub release whose notes are the changelog entry.
- The SDKs follow the API contract. A change to a public surface (the decision API, the conversion postback, crawler verification, the registry) ships in every SDK it affects. The mobile SDKs follow only the app-backend routes.

## Where each package goes

| Package | Registry | How to publish | Secret needed |
|---|---|---|---|
| `@crawlclick/sdk`, `@crawlclick/cli` | npm | `npm publish --provenance` with a trusted publisher on npmjs.com | none (fallback: `NPM_TOKEN`) |
| `crawlclick` (Python) | PyPI | `pypa/gh-action-pypi-publish` with a trusted publisher on pypi.org (environment `pypi`) | none |
| `crawlclick` (Flutter) | pub.dev | `dart pub publish` with GitHub Actions OIDC publishing on pub.dev | none |
| `com.crawlclick:crawlclick`, `crawlclick-compose` | Maven Central | Gradle with the Central Portal | `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`, `MAVEN_SIGNING_KEY`, `MAVEN_SIGNING_KEY_PASSWORD` |
| `CrawlClick` (Swift) | Swift Package Manager | The git tag is the release; nothing to upload | none |
| `crawler-registry` | GitHub and docs.crawlclick.com | Regenerated from the API with `npm run sync`; the docs serve the same file | none |

Prefer **trusted publishing** (OpenID Connect from GitHub Actions) over a long-lived token wherever the registry supports it.

## Before the first publish

Claim the names (`@crawlclick` on npm, `crawlclick` on PyPI and pub.dev, `com.crawlclick` on Maven Central) before announcing anything, and link each listing from https://docs.crawlclick.com/reference/sdks/ in the same change. That page tells readers that a package it does not link to is not ours.

## Rules

- Never print secrets, and never pass them to steps that run pull-request code.
- Release jobs run only on tags or published releases, never on `pull_request` or `pull_request_target`.
- Give each job the least permissions it needs: set `permissions: {}` or `contents: read` at the top of the workflow and widen it per job.
- A failed publish must fail the job. Don't hide it with `|| true`.
- No package ever contains a key, a real endpoint credential or a test fixture made from production data.
