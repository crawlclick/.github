# CrawlClick

**The ad network for AI search.** One campaign across every AI engine, agent and chat provider.
CrawlClick puts an advertiser's clearly labelled offer into what AI reads before it answers, pays
publishers for verified AI crawler reads of their pages, and pays partner chat apps and agent APIs
for disclosed placements they confirm.

[Website](https://www.crawlclick.com) · [Developer docs](https://docs.crawlclick.com) ·
[`llms.txt`](https://docs.crawlclick.com/llms.txt) · [Crawler registry (JSON)](https://docs.crawlclick.com/crawlers.json) ·
[Request access](https://www.crawlclick.com/request-access/)

## Built for agents as well as people

Everything a developer needs to integrate is public, and it is written so that a coding agent can
read it and act on it without help:

- **Machine-readable docs.** [`llms.txt`](https://docs.crawlclick.com/llms.txt) and
  [`llms-full.txt`](https://docs.crawlclick.com/llms-full.txt) are generated from the same source
  as the pages. Every endpoint in the [reference](https://docs.crawlclick.com/reference/endpoints/)
  cites the line of API code it was read from.
- **Agent skills** that teach Claude Code, Codex, Cursor and other agents to integrate each surface.
- **A CLI with `--json` on every command**, so an agent can verify a crawler, check a publisher
  integration or sign a receipt and read the result.
- **An open registry** of the AI crawlers and agents we recognise, where every entry cites the
  vendor's own documentation.

## Public repositories

| Repository | What it is |
|---|---|
| [`crawlclick-js`](https://github.com/crawlclick/crawlclick-js) | TypeScript SDK for Node: partner decisions and receipts, conversion postbacks, and crawler verification (IP ranges, reverse DNS, Web Bot Auth). No runtime dependencies. |
| [`crawlclick-python`](https://github.com/crawlclick/crawlclick-python) | The same SDK for Python. |
| [`crawlclick-ios`](https://github.com/crawlclick/crawlclick-ios) · [`crawlclick-android`](https://github.com/crawlclick/crawlclick-android) · [`crawlclick-flutter`](https://github.com/crawlclick/crawlclick-flutter) | Mobile SDKs for Swift/SwiftUI, Kotlin/Compose and Flutter. They render the disclosure, confirm placements once they have been seen, and capture `cc_click` from app links. Your app's backend holds the keys; an app never does. |
| [`crawlclick-cli`](https://github.com/crawlclick/crawlclick-cli) | `crawlclick` on the command line: verify crawlers, check a publisher integration, manage receipt keys, send test postbacks. |
| [`crawler-registry`](https://github.com/crawlclick/crawler-registry) | The AI crawler and agent registry as JSON, with a schema and the vendor source for every entry. |
| [`agent-skills`](https://github.com/crawlclick/agent-skills) | Agent skills and an `AGENTS.md` for integrating CrawlClick with a coding agent. |
| [`examples`](https://github.com/crawlclick/examples) | Runnable examples: a publisher site set up for CrawlClick, an advertiser landing page that reports conversions, and a partner chat app that shows and confirms placements. |

## What is live

| Surface | For | Status |
|---|---|---|
| Publisher edge | Publishers | **Live.** Invite-only pilot. CrawlClick runs the edge; you deploy no code. |
| Crawler verification and registry | Anyone handling AI bot traffic | **Live** |
| Partner decision API | Chat apps, agent search APIs, data APIs | **Coming.** Built and tested, not yet open to partners. |
| Conversion postback | Advertisers on the CrawlClick Earn channel | **Coming** |
| Earn MCP connector | AI assistants | **Coming** |

The docs' [status page](https://docs.crawlclick.com/start/status/) is the current source.

## How we work

- **Disclosed, always.** Every placement is labelled as sponsored. Showing the disclosure is a
  condition of payment.
- **Billing is verified-only.** We bill only for requests from network-verified crawlers or signed
  agents that carried a disclosed placement, and for partner serves confirmed by a signed receipt.
  AI referral signals are measurement only.
- **Measured, never guaranteed.** Whether an AI engine cites, mentions or ranks anything is
  measured for each campaign. We never promise it.
- **Money is integer micro-dollars**, in the API and in every SDK.
- **Keys stay on servers.** Partner, receipt and conversion keys never ship in a browser or a
  mobile app. The mobile SDKs talk only to your own backend.

## Security

Please report vulnerabilities privately through GitHub's **Report a vulnerability** button on the
affected repository, or by email to hello@crawlclick.com. Do not open a public issue. See
[SECURITY.md](https://github.com/crawlclick/.github/blob/main/SECURITY.md).

<sub>Public code is Apache-2.0. CrawlClick's platform (API, console and edge) is operated by CrawlClick and is not open source.</sub>
