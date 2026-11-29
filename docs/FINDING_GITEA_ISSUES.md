# Does Gitea 28.3.0 load the issue list faster than 28.2.0? Flagsmith's verdict

Gitea 28.3.0's release notes list, under Performance, "Speed up repository issue and pull request lists" ([go-gitea/gitea#40114](https://github.com/go-gitea/gitea/pull/40114)). The pull request adds indices (`access.repo_id`, `team_repo.repo_id`, one `issue` index on `(repo_id, is_closed, is_pull)`) and measured, on MySQL 8.4 with tables sized like gitea.com, the median time for `/{owner}/{repo}/issues`: **107 → 40 ms**, and **303 → 53 ms** for a repository with 9.7k issues.

Turnout put the two releases side by side, sent real Chrome visits to the same repository's issue list, and let Flagsmith Experimentation decide. Measured on 29 Nov 2026.

## Result

1,000 visits to `/demo/demo/issues` (506 on 28.3.0, 494 on 28.2.0), 50 ms of added latency per request:

| Measured | Gitea 28.2.0 | Gitea 28.3.0 | Flagsmith's verdict |
|---|---|---|---|
| **Server response** (time to Gitea's response headers, measured by Turnout's proxy) | 37.8 ms | 33.2 ms | **12.2% faster** (interval −23% to −2%), 99.0% chance to be better |
| **Largest contentful paint** (when the page's main content appeared, measured in Chrome) | 315.4 ms | 314.8 ms | **No difference**: −0.2% (interval −4% to +4%), 54% chance to be better |
| Layout shift (in Chrome) | 0.0 | 0.0 | no difference |
| Server errors | 0 | 0 | none in either release |
| Visits whose browser reported page speed | 100% | 100% | both reported every visit, so the comparison is fair |

**What it says:** the claim holds in direction: 28.3.0's server answers the issue list clearly faster. The size is far smaller than the pull request's: 4.6 ms saved, not 67 ms or 250 ms, and a visitor wouldn't see it. The page's main content appears at the same moment on both.

**Why the size differs, as far as this run can say:** the pull request measured MySQL with a million `access` rows; this run used SQLite (Gitea's single-container default) with one user, one repository and 4,240 issues. The indices it adds matter most when those tables are large, so a small single-user instance shouldn't expect the pull request's numbers. This run is the small self-hosted case; it doesn't test the large one.

## Method

- **Versions:** the official images `gitea/gitea:28.2.0` (the last release before the change) and `gitea/gitea:28.3.0` (the first with it), each with its own SQLite database, set up the same way: install locked, one admin user, one public repository created through Gitea's API with the default README, then 4,240 open issues created through the API on each (identical titles and bodies). 28.2.0 answered on :3201 and 28.3.0 on :3202.
- **Turnout:** `turnout compare localhost:3201 localhost:3202 --browser-speed` (setup check 29 ok), then `turnout browsers --visits 1000 --path /demo/demo/issues --latency 50`: each visit a fresh headless-Chrome profile, so Flagsmith assigned each one a version, loading the issue list, waiting a second, then leaving.
- **Labelled automated:** every visit's user agent ends with `TurnoutBrowserVisit/1.0`, and the visits went to a separate Flagsmith environment (Demo, simulated), never to a real experiment.
- **Scoring:** Flagsmith Experimentation's own results (Bayesian, means per exposed visitor), as of 14:26:05 UTC. Turnout computes no statistics.
- **Proxy:** the run used Turnout with the fix in this commit: a visitor leaving mid-request is no longer counted as a server error (see [FINDING_MEMOS.md](FINDING_MEMOS.md), where that bug was found).
- **Machine:** Windows 11, Docker Desktop 29.9.3, both Gitea containers, Flagsmith and Chrome on the same machine; the 50 ms latency is Chrome's network emulation on every request.

## Limits

- **SQLite and a small instance**, not the pull request's MySQL with gitea.com-sized tables. This does not contradict the pull request's numbers; it measures a different deployment.
- **Two whole releases**, not one pull request: 28.3.0 also has other changes.
- **One page, one machine, automated visits, emulated latency.** No real network, devices or users.
- **Seeding stopped at 4,240 issues per instance**, not the 9.7k of the pull request's large case, because seeding through the API was starving the machine.
