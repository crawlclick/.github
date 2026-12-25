<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/crawlclick/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/crawlclick/.github/main/profile/assets/wordmark-light.png" alt="CrawlClick" width="366">
  </picture>
</p>

<p align="center"><b>The ad network for AI search.</b><br>
One campaign across every AI engine, agent and chat provider: disclosed, verified, and built for agents.</p>

<p align="center">
  <a href="https://www.crawlclick.com">crawlclick.com</a> ·
  <a href="https://docs.crawlclick.com">Developer docs</a> ·
  <a href="https://docs.crawlclick.com/llms.txt">llms.txt</a> ·
  <a href="https://docs.crawlclick.com/crawlers.json">crawlers.json</a> ·
  <a href="mailto:hello@crawlclick.com">hello@crawlclick.com</a>
</p>

---

When people ask an AI engine what to buy, the answer is built from the pages its crawler has just read. **CrawlClick** puts an advertiser's clearly labelled offer into those pages and pays the publisher for every verified AI read. Chat apps and agent APIs can also show placements and get paid when they confirm them. Only requests from verified crawlers or signed agents are billed.

Everything a developer touches is open source and written so a coding agent can use it on its own. The docs publish `llms.txt`, every endpoint cites the API code it was read from, every CLI command speaks `--json`, and there are agent skills for every surface.

### What we build

| project | what it does | install |
|---|---|---|
| **[crawlclick-js](https://github.com/crawlclick/crawlclick-js)** | The TypeScript SDK. Ask for a placement, show it, and confirm it with an Ed25519 receipt. Report conversions. Verify AI crawlers by IP range, reverse DNS or Web Bot Auth signature. Also serves your mobile app's backend. No runtime dependencies. | `npm i github:crawlclick/crawlclick-js` |
| **[crawlclick-python](https://github.com/crawlclick/crawlclick-python)** | The same SDK for Python, typed and checked with `mypy --strict`. | `pip install git+https://github.com/crawlclick/crawlclick-python` |
| **[crawlclick-cli](https://github.com/crawlclick/crawlclick-cli)** | `crawlclick` on the command line: check whether a request really came from GPTBot, test a publisher's integration, generate receipt keys, send a test postback. `--json` and meaningful exit codes on every command. | `npm i -g github:crawlclick/crawlclick-cli` |
| **[crawlclick-ios](https://github.com/crawlclick/crawlclick-ios)** · **[android](https://github.com/crawlclick/crawlclick-android)** · **[flutter](https://github.com/crawlclick/crawlclick-flutter)** | Mobile SDKs for SwiftUI, Jetpack Compose and Flutter. They render the "Sponsored" passage exactly as written, confirm it once it has been seen, and capture `cc_click` from app links. Your backend holds the keys; the app never does. | Swift package · Gradle · pub (git) |
| **[crawler-registry](https://github.com/crawlclick/crawler-registry)** | Every AI crawler and agent we recognise, as JSON with a schema. Each entry cites the vendor's own documentation. | [`crawlers.json`](https://docs.crawlclick.com/crawlers.json) |
| **[agent-skills](https://github.com/crawlclick/agent-skills)** | Skills that teach Claude Code, Codex, Cursor and other agents to integrate CrawlClick: publisher onboarding, crawler verification, partner placements, conversions and the CLI. | copy into `~/.claude/skills` |
| **[examples](https://github.com/crawlclick/examples)** | Runnable samples: a publisher site set up for CrawlClick, an advertiser landing page that reports conversions, and a partner chat app that doubles as the backend for the mobile SDKs. | `git clone` |

None of these is on npm, PyPI, pub.dev or Maven yet, so install from GitHub. A package elsewhere with a CrawlClick-like name is not ours ([details](https://docs.crawlclick.com/reference/sdks/)).

### What's live

| surface | for | status |
|---|---|---|
| [Publisher edge](https://docs.crawlclick.com/publishers/) | Publishers | 🟢 Live, invite-only pilot. CrawlClick runs the edge; you deploy no code. |
| [Crawler verification](https://docs.crawlclick.com/verification/) and [registry](https://docs.crawlclick.com/verification/registry/) | Anyone handling AI bot traffic | 🟢 Live |
| [Partner decision API](https://docs.crawlclick.com/partners/) | Chat apps, agent search APIs, data APIs | 🟡 Coming. Built and tested, not yet open. |
| [Conversion postback](https://docs.crawlclick.com/advertisers/conversions/) | Advertisers on the CrawlClick Earn channel | 🟡 Coming |
| [Earn MCP connector](https://docs.crawlclick.com/assistants/earn-connector/) | AI assistants | 🟡 Coming |

### Contribute

Everything here is open source, and contributions are welcome. You don't need to know our stack: one example in another language, one agent skill or one registry correction is a real contribution.

- **Fix the registry:** when a vendor publishes a new crawler, IP range file, reverse-DNS hostname or signing key, open an issue in [crawler-registry](https://github.com/crawlclick/crawler-registry/blob/main/CONTRIBUTING.md) with a link to the vendor's own document. That is the only source we accept.
- **Pick an issue:** look for [`good first issue`](https://github.com/search?q=org%3Acrawlclick+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues), [`help wanted`](https://github.com/search?q=org%3Acrawlclick+label%3A%22help+wanted%22+is%3Aissue+is%3Aopen&type=issues) and [`agent-ready`](https://github.com/search?q=org%3Acrawlclick+label%3Aagent-ready+is%3Aissue+is%3Aopen&type=issues). The last is scoped so that you or your coding agent can work from the issue alone.
- **Take on a research question** about how verifiable AI crawler traffic really is, and whether disclosures survive when an engine quotes them: see [RESEARCH.md](https://github.com/crawlclick/.github/blob/main/RESEARCH.md).
- Read the [call for contributors](https://github.com/crawlclick/.github/discussions/2) and the [contributing guide](https://github.com/crawlclick/.github/blob/main/CONTRIBUTING.md).

### Pick a track

Choose the kind of work you like, then take a `good first issue` in that track:

- **Server SDKs: TypeScript and Python**: [crawlclick-js and crawlclick-python](https://github.com/search?q=repo%3Acrawlclick%2Fcrawlclick-js+repo%3Acrawlclick%2Fcrawlclick-python+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **Mobile: Swift, Kotlin and Dart**: [crawlclick-ios, crawlclick-android and crawlclick-flutter](https://github.com/search?q=repo%3Acrawlclick%2Fcrawlclick-ios+repo%3Acrawlclick%2Fcrawlclick-android+repo%3Acrawlclick%2Fcrawlclick-flutter+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **CLI, agent skills and examples**: [crawlclick-cli, agent-skills and examples](https://github.com/search?q=repo%3Acrawlclick%2Fcrawlclick-cli+repo%3Acrawlclick%2Fagent-skills+repo%3Acrawlclick%2Fexamples+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **Open data: the crawler registry**: [crawler-registry](https://github.com/search?q=repo%3Acrawlclick%2Fcrawler-registry+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)

### Finished one? Try a second project

The projects build on each other, so your first one gives you a head start on the next:

- **crawler-registry → crawlclick-js**: the SDK's crawler verification loads the registry's `crawlers.json`.
- **crawlclick-js → crawlclick-cli**: the CLI is built on the TypeScript SDK.
- **examples → mobile SDKs**: the partner chat example doubles as the backend for apps using the iOS, Android and Flutter SDKs.

[`integration` issues](https://github.com/search?q=org%3Acrawlclick+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues) connect a project to a framework, package registry or server. Once you have a merged pull request, you can add yourself to **[CrawlClick talent](https://github.com/crawlclick/talent)**, which links your merged work. Tips on making your work count: **[STANDING-OUT.md](https://github.com/crawlclick/.github/blob/main/STANDING-OUT.md)**.

### Open data

The [crawler registry](https://github.com/crawlclick/crawler-registry) lists **29 AI crawlers and agents** from **17 vendors**, last reviewed 2026-11-23, under CC BY 4.0:

| how a vendor lets you verify its crawler | agents |
|---|---|
| Published IP ranges | 18 |
| Reverse-DNS hostnames | 8 |
| Signed requests (Web Bot Auth) or a key directory | 8 |
| **Nothing at all:** a request claiming to be one of these cannot be verified | **6** |

The registry divides agents into crawl phases: 14 crawl for a search index, 7 fetch a page live for a user's question, 4 browse on a person's behalf to complete a task, and 4 crawl for training. Training crawlers are never billed or shown a placement. Read it in [the docs](https://docs.crawlclick.com/crawlers/), as [JSON](https://docs.crawlclick.com/crawlers.json), or in a model's context with [`llms-full.txt`](https://docs.crawlclick.com/llms-full.txt).

### How we work

- **Disclosed, always.** Every placement says "Sponsored" in the sentence itself, so the label survives being quoted. Showing it is a condition of payment.
- **Verified-only billing.** We bill only for verified crawler reads, signed agent requests and receipt-confirmed partner serves. AI referral signals are measured, never billed.
- **Measured, never guaranteed.** Whether an engine cites, mentions or ranks anything is measured per campaign. We never promise it.
- **Keys stay on servers.** No key ever goes into a browser or an app.

<sub>Security: report privately with the **Report a vulnerability** button on any repository, or see [SECURITY.md](https://github.com/crawlclick/.github/blob/main/SECURITY.md). Public code is Apache-2.0; the registry data is CC BY 4.0. CrawlClick's platform (API, console and edge) is operated by CrawlClick and is not open source.</sub>

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/AhmadBilalDSA"><img src="https://github.com/AhmadBilalDSA.png?size=96" width="48" height="48" alt="AhmadBilalDSA" title="AhmadBilalDSA"></a>
<a href="https://github.com/Mahdere2"><img src="https://github.com/Mahdere2.png?size=96" width="48" height="48" alt="Mahdere2" title="Mahdere2"></a>
<a href="https://github.com/ahmaddabeer"><img src="https://github.com/ahmaddabeer.png?size=96" width="48" height="48" alt="ahmaddabeer" title="ahmaddabeer"></a>
<a href="https://github.com/aliang5204"><img src="https://github.com/aliang5204.png?size=96" width="48" height="48" alt="aliang5204" title="aliang5204"></a>
<a href="https://github.com/WTiebebedigha22"><img src="https://github.com/WTiebebedigha22.png?size=96" width="48" height="48" alt="WTiebebedigha22" title="WTiebebedigha22"></a>
<a href="https://github.com/Mouhitha"><img src="https://github.com/Mouhitha.png?size=96" width="48" height="48" alt="Mouhitha" title="Mouhitha"></a>
<a href="https://github.com/sarbastss"><img src="https://github.com/sarbastss.png?size=96" width="48" height="48" alt="sarbastss" title="sarbastss"></a>
<a href="https://github.com/KaranDev316"><img src="https://github.com/KaranDev316.png?size=96" width="48" height="48" alt="KaranDev316" title="KaranDev316"></a>
<a href="https://github.com/jayoss152"><img src="https://github.com/jayoss152.png?size=96" width="48" height="48" alt="jayoss152" title="jayoss152"></a>
<a href="https://github.com/dhayveed"><img src="https://github.com/dhayveed.png?size=96" width="48" height="48" alt="dhayveed" title="dhayveed"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3Acrawlclick+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or say hello in [Discussions](https://github.com/crawlclick/.github/discussions).

<!-- contributors:end -->
