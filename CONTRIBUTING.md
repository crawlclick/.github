# Contributing to CrawlClick's public projects

Thanks for your interest in contributing. This guide applies to every CrawlClick repository that doesn't have its own `CONTRIBUTING.md`. Where a repository has its own guide, follow that one first.

The public projects are:

- **Server SDKs:** [crawlclick-js](https://github.com/crawlclick/crawlclick-js) and [crawlclick-python](https://github.com/crawlclick/crawlclick-python).
- **Mobile SDKs:** [crawlclick-ios](https://github.com/crawlclick/crawlclick-ios), [crawlclick-android](https://github.com/crawlclick/crawlclick-android) and [crawlclick-flutter](https://github.com/crawlclick/crawlclick-flutter).
- **Tools and data:** [crawlclick-cli](https://github.com/crawlclick/crawlclick-cli), [crawler-registry](https://github.com/crawlclick/crawler-registry), [agent-skills](https://github.com/crawlclick/agent-skills) and [examples](https://github.com/crawlclick/examples).

## The easiest ways to start

You don't need to know our stack. Each of these is a contribution of one file or one folder:

| Where | What you add |
|---|---|
| [crawler-registry](https://github.com/crawlclick/crawler-registry/blob/main/CONTRIBUTING.md) | A correction or a new crawler, with a link to the vendor's own documentation |
| [agent-skills](https://github.com/crawlclick/agent-skills) | A `SKILL.md` that teaches agents one CrawlClick task |
| [examples](https://github.com/crawlclick/examples) | The same example in another language or framework |

## Picking an issue

Open work is labelled across the organisation:

- [`good first issue`](https://github.com/search?q=org%3Acrawlclick+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues): small and self-contained.
- [`help wanted`](https://github.com/search?q=org%3Acrawlclick+label%3A%22help+wanted%22+is%3Aissue+is%3Aopen&type=issues): larger, and we'd welcome help with it.
- [`agent-ready`](https://github.com/search?q=org%3Acrawlclick+label%3Aagent-ready+is%3Aissue+is%3Aopen&type=issues): scoped well enough that you, or your coding agent, can do it from the issue alone.
- [`research`](https://github.com/search?q=org%3Acrawlclick+label%3Aresearch+is%3Aissue+is%3Aopen&type=issues): open questions; see [RESEARCH.md](RESEARCH.md).

Comment on an issue before you start, so that work doesn't overlap.

## Before you open a pull request

- **Bugs:** open an issue with what you expected, what happened and a minimal reproduction.
- **Features:** open an issue first. The SDKs follow the API exactly, so a client can't add something the API doesn't do. If you think the API should change, say so in the issue.
- **Security issues:** don't open an issue. See [SECURITY.md](SECURITY.md).

## Pull requests

- Keep each pull request to one change, and include tests. Tests must be hermetic: no network and no real keys.
- Run the repository's checks locally (its `README.md` says how). CI must pass.
- Update the `CHANGELOG.md` under "Unreleased".
- Using a coding agent is fine. Review its work as you would your own, and say in the pull request that you used one.

## Rules every project keeps

- **Disclosure is never weakened.** A placement is always shown as sponsored, exactly as CrawlClick wrote it.
- **Keys stay on servers.** No key goes into a browser, a mobile app, a test fixture or an example, and none is ever logged. Credentials come from environment variables.
- **Money is integer micro-dollars.** Never use floating point for an amount.
- **Nothing promises an outcome.** Code, docs and examples never promise a citation, a mention, a ranking or a referral.
- **The registry cites vendors.** An entry changes only on the strength of the vendor's own published document.

By contributing, you agree that your contribution is licensed under the repository's licence: Apache-2.0, or CC BY 4.0 for the registry data.

## Code of conduct

Everyone who takes part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
