# Security policy

## Reporting a vulnerability

Report vulnerabilities privately. Use the **Report a vulnerability** button on the repository's
Security tab, or email hello@crawlclick.com with "security" in the subject. Please do not open a
public issue, discussion or pull request for a vulnerability.

Include what is affected (a repository and version, or an endpoint on `api.crawlclick.com` or
`docs.crawlclick.com`), how to reproduce it, and what an attacker could do with it.

We will acknowledge your report, keep you updated while we investigate, and credit you when the fix
ships unless you would rather we did not.

## Scope

In scope: the public repositories in this organisation, and CrawlClick's public endpoints as
documented at https://docs.crawlclick.com.

Out of scope: denial-of-service and volumetric testing, social engineering, physical attacks, and
findings that need a compromised device or a leaked credential to exploit.

## Keys and credentials

Partner keys (`ccp_…`), conversion keys (`cck_…`), receipt signing keys and toolbar tokens are
secrets. If you find one in a public place, report it as above so that it can be revoked. Do not
use it.

## Package names

CrawlClick packages are published only from the repositories in this organisation. Treat a package
with a CrawlClick-like name that is not linked from https://docs.crawlclick.com/reference/sdks/ as
not ours, and never give it a key.
