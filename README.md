<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tnalbant/tnalbant/main/assets/hero-dark.jpg">
    <img src="https://raw.githubusercontent.com/tnalbant/tnalbant/main/assets/hero-light.jpg" width="100%" alt="Timtim — macOS and iOS apps, and small tested fixes to other people's open source">
  </picture>
</p>

### Now

- **[Trailwarden](https://github.com/tnalbant/trailwarden)** — a local audit trail for coding agents on macOS: what they ran, which files they touched, the moment one ran something you would have stopped.
- **Tidemark** — an app updater that only says "up to date" after a check proved it. Coming soon.
- **Work Games** — 18 short office games for the gaps between meetings. [Free on the App Store](https://apps.apple.com/app/id6826828595).

### Merged pull requests

![merged pull requests](https://img.shields.io/github/issues-search?query=is%3Apr%20author%3Atnalbant%20is%3Amerged&label=merged%20pull%20requests&style=flat-square)

| Repository | PR | What changed |
|---|---|---|
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) ![stars](https://img.shields.io/github/stars/nesquena/hermes-webui?style=flat-square&label=%E2%98%85&color=gray) | [#8399](https://github.com/nesquena/hermes-webui/pull/8399) | a revoked share link stayed reachable — the revocation now reaches the durable token, not a cached copy |
| [DenverCoder1/readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg) ![stars](https://img.shields.io/github/stars/DenverCoder1/readme-typing-svg?style=flat-square&label=%E2%98%85&color=gray) | [#504](https://github.com/DenverCoder1/readme-typing-svg/pull/504) | typing speed scales with each line's width instead of one fixed rate |
| [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ![stars](https://img.shields.io/github/stars/conorbronsdon/avoid-ai-writing?style=flat-square&label=%E2%98%85&color=gray) | [2 PRs](https://github.com/conorbronsdon/avoid-ai-writing/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged) | whitespace edits no longer rewrite the inside of HTML blocks; the detector runs on every maintained Node release line |
| [neomjs/neo](https://github.com/neomjs/neo) ![stars](https://img.shields.io/github/stars/neomjs/neo?style=flat-square&label=%E2%98%85&color=gray) | [2 PRs](https://github.com/neomjs/neo/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged) | a list picker announces a single match as "1 match"; in dev, reloading one open tab no longer leaves the other tabs on a dead SharedWorker |
| [LibrePCB/LibrePCB](https://github.com/LibrePCB/LibrePCB) ![stars](https://img.shields.io/github/stars/LibrePCB/LibrePCB?style=flat-square&label=%E2%98%85&color=gray) | [#1947](https://github.com/LibrePCB/LibrePCB/pull/1947) | the automatic via net is assigned again on board pads |
| [zzet/gortex](https://github.com/zzet/gortex) ![stars](https://img.shields.io/github/stars/zzet/gortex?style=flat-square&label=%E2%98%85&color=gray) | [#1695](https://github.com/zzet/gortex/pull/1695) | a real process is crashed at the untrack boundary, so the indexer check cannot pass on a lie |
| [mattt/iMCP](https://github.com/mattt/iMCP) ![stars](https://img.shields.io/github/stars/mattt/iMCP?style=flat-square&label=%E2%98%85&color=gray) | [#441](https://github.com/mattt/iMCP/pull/441) | `events_create` makes repeating events again — its advertised `isRecurring` flag had been ignored, turning them into single events |
| [Aletheore/Aletheore](https://github.com/Aletheore/Aletheore) ![stars](https://img.shields.io/github/stars/Aletheore/Aletheore?style=flat-square&label=%E2%98%85&color=gray) | [7 PRs](https://github.com/Aletheore/Aletheore/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged) | the CLI's machine-readable output now covers dependents, tests-for and usages, and `tests-for` finds a test by its resolved call path; a VS Code panel shows the dependents, tests and findings for the open file; the benchmark measures the real extension host instead of a stand-in |
| [solongate/agent-security](https://github.com/solongate/agent-security) ![stars](https://img.shields.io/github/stars/solongate/agent-security?style=flat-square&label=%E2%98%85&color=gray) | [8 PRs](https://github.com/solongate/agent-security/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged) | fail closed when a policy signature cannot be trusted; reject root and home workspace roots after symlink resolution |
| [finos/architecture-as-code](https://github.com/finos/architecture-as-code) ![stars](https://img.shields.io/github/stars/finos/architecture-as-code?style=flat-square&label=%E2%98%85&color=gray) | [3 PRs](https://github.com/finos/architecture-as-code/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged) | the saved Hub URL survives a disconnect; an empty namespace selection shows every namespace |

[All merged pull requests →](https://github.com/pulls?q=is%3Apr+author%3Atnalbant+is%3Amerged)

### Patch landed in a maintainer's PR

Two of the largest projects I contribute to do not run their full CI on pull requests from forks.
The maintainer, or the repository's own bot, recreates the change in a PR of their own and keeps the author. Each of these is mine:

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ![stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square&label=%E2%98%85&color=gray) — a slow read of a profile file could stall a
  multi-profile gateway into a watchdog restart. Landed in [#161749](https://github.com/NousResearch/hermes-agent/pull/161749) with my commits
  kept ([#144889](https://github.com/NousResearch/hermes-agent/pull/144889)).
- **[PostHog/posthog](https://github.com/PostHog/posthog)** ![stars](https://img.shields.io/github/stars/PostHog/posthog?style=flat-square&label=%E2%98%85&color=gray) — two fixes landed this way: a token-less CORS preflight on `/api/early_access_features` answered 401 and the
  browser blocked the real request, and JSON escapes in person and group property reads were decoded incorrectly. Landed in
  [#139176](https://github.com/PostHog/posthog/pull/139176) with co-author credit ([#137453](https://github.com/PostHog/posthog/pull/137453)) and in
  [#145947](https://github.com/PostHog/posthog/pull/145947) with my commit kept ([#142427](https://github.com/PostHog/posthog/pull/142427)).
  Both are in production; the property-read fix shipped to dev, prod-eu and prod-us on 9 December and has not been reverted.

### How I work

- Reproduce first, then fix. I would rather write the test that shows the bug than argue about the fix.
- Every change ships with a test that fails without it.
- Small diffs and clear messages; no unrelated cleanup.
- Read the repository's own process before writing code.

<p align="center"><sub><a href="https://www.tnalbant.com">tnalbant.com</a> · <a href="https://github.com/tnalbant">GitHub</a> · <a href="https://apps.apple.com/app/id6826828595">Work Games</a></sub></p>
