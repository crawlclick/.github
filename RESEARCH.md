# Open research questions on AI crawlers and disclosure

AI engines now answer from pages their crawlers have just read, and agents browse on people's behalf. Basic questions about that traffic are still open. How much of it can anyone verify? How stable are the facts vendors publish? Does a disclosure survive when an engine quotes it?

CrawlClick publishes the tools and the data to work on these questions. This page lists the ones we would most like answered. Each is a GitHub issue labelled [`research`](https://github.com/search?q=org%3Acrawlclick+label%3Aresearch+is%3Aissue&type=issues): comment there to claim it, ask questions and post results.

## The questions

### Verification: can anyone tell a real crawler from a spoof?

- [How much claimed AI-crawler traffic can be verified at all?](https://github.com/crawlclick/crawler-registry/issues/2) (crawler-registry)
- [How often do vendors change their published IP ranges?](https://github.com/crawlclick/crawler-registry/issues/3) (crawler-registry)
- [Web Bot Auth in practice: which agents sign, and do their signatures verify?](https://github.com/crawlclick/crawler-registry/issues/4) (crawler-registry)

### Disclosure: does the label survive?

- [Do answer engines keep the Sponsored label when they quote a disclosed passage?](https://github.com/crawlclick/.github/issues/1) (measurement only)

## Getting the data

| Source | What's in it |
|---|---|
| [crawlers.json](https://docs.crawlclick.com/crawlers.json) ([repo](https://github.com/crawlclick/crawler-registry)) | 29 AI crawlers and agents from 17 vendors: user-agent tokens, crawl phase, IP range sources, reverse-DNS suffixes and Web Bot Auth key directories, each citing the vendor. CC BY 4.0. |
| [llms-full.txt](https://docs.crawlclick.com/llms-full.txt) | The whole developer documentation as one text file. |

## Getting the tools

| Tool | Use it for | Install |
|---|---|---|
| [crawlclick-cli](https://github.com/crawlclick/crawlclick-cli) | Check a user agent, an address or a signed request from the shell (`crawlclick verify …`, `--json`) | `npm i -g github:crawlclick/crawlclick-cli` |
| [crawlclick-js](https://github.com/crawlclick/crawlclick-js) | The `verify` module: registry matching, IP ranges, forward-confirmed reverse DNS, Web Bot Auth | `npm i github:crawlclick/crawlclick-js` |
| [crawlclick-python](https://github.com/crawlclick/crawlclick-python) | The same in Python, for notebooks | `pip install git+https://github.com/crawlclick/crawlclick-python` |

If an install doesn't work for you, that's a bug: please open an issue in the tool's repository.

## How results are credited

- **In the issue:** we acknowledge your contribution in the research issue, with a link to your work.
- **On this page:** finished results (a notebook, a dataset, a write-up or a merged PR) are linked from a "Results" section here, with your name.
- **In publications:** if CrawlClick publishes a write-up that uses your work, you are offered co-authorship.
- **In releases:** code and data changes that come out of the research are credited in release notes like any other contribution.

You keep the rights to your own write-up and can publish it wherever you like. We only ask that you link the issue so that others can find it.

## Negative results are welcome

"We tested it and found no effect" is a useful answer, and so is "this method doesn't work, for these reasons". Post them in the issue as you would a positive result. They're credited the same way.

## Ground rules

- **Don't publish personal data.** Report aggregates. Never publish visitor IP addresses, full request logs or anything that identifies a person.
- **Security research is defensive.** If you find a way to make a forged request pass a verifier, report it privately: open the repository's **Security** tab and choose **Report a vulnerability**. Don't publish it.
- **Measure, don't game.** The disclosure question is about whether labels survive, not about getting anything cited. Nothing here should promise or chase a citation or a ranking.
- **Say what you did.** Share your code, prompts, engine names and dates, so that others can rerun your work.
- **Claim before you start.** Comment on the issue with your plan so that efforts don't overlap. Several people working on one question from different angles is fine; just say so.

## Getting help

Ask in [Discussions](https://github.com/crawlclick/.github/discussions) or on the research issue itself.
