# Two Memos releases that promise speed: Flagsmith's verdict, and a Turnout bug they found

Measured on 29 Nov 2026 with the method of [FINDING_GITEA.md](FINDING_GITEA.md): official images, identical setup, 50 ms emulated latency, labelled headless-Chrome visits to a separate Flagsmith environment, and Flagsmith Experimentation's results reported as they stand. Turnout computes no statistics.

## Memos 26.11.1 → 26.11.2: "Long memos parse faster when memos are listed"

The 26.11.2 release notes link [usememos/memos#6595](https://github.com/usememos/memos/pull/6595), which removes quadratic rescans from the Markdown parser that runs every time a memo is listed. Its benchmark: a 4.5 KB paragraph parsed in 15.5 ms before, 0.38 ms after.

**Setup:** `neosmemo/memos:26.11.1` on :3401 and `:26.11.2` on :3402, SQLite, the same admin user and 200 identical public memos, each one 5 KB paragraph with 40 links and tags (the case the pull request targets). Visits to `/explore`, the public feed.

**The claim, checked directly first** (one `curl` each, no Turnout): listing 16 memos took 206 ms on 26.11.1 and 52 ms on 26.11.2; listing all 200 took 1.69 s and 0.16 s. The server-side speed-up is real and large.

**Flagsmith's verdict** on 1,000 visits (471 on 26.11.2, 529 on 26.11.1), as of 15:24:56 UTC:

| Measured | 26.11.1 | 26.11.2 | Flagsmith's verdict |
|---|---|---|---|
| **Largest contentful paint** (main content shown, in Chrome) | 1,584.9 ms | 1,602.7 ms | **No difference**: +1.1% (interval −4% to +6%) |
| Server response for the page itself (the app shell) | 6.1 ms | 6.3 ms | no difference (+2.0%, −5% to +9%) |
| Server errors | 0 | 0 | none |
| Visits whose browser reported page speed | 100% | 100% | equal, so the comparison is fair |

**What it says:** the parser fix makes the list call about 4× faster, but visitors to the Explore page don't see their main content any sooner: both releases paint it at the same 1.6 s. In this setup, whatever the page waits for before its largest paint isn't the list call. A team upgrading for "faster lists" would get a faster API (useful for API clients and big months on the calendar) but not a faster-looking Explore page.

**Limits:** one page; one machine; `doc_latency_ms` measures only the single-page app's HTML shell, not its API calls, so Turnout's proxy-side metric can't see the API speed-up directly. Largest contentful paint is the visitor-facing measure, and it didn't move.

## Memos 0.29.1 → 0.30.0: "Faster feeds and Explore": not settled, and a Turnout bug it found

**Setup:** `neosmemo/memos:0.29.1` on :3301 and `:0.30.0` on :3302, 500 identical public memos with Markdown, `MEMOS_INSTANCE_URL` set on both (0.30.0 refuses anonymous reads without it), visits to `/explore`.

### First run: a wrong verdict, caused by Turnout

Flagsmith reported 0.30.0 losing on server errors (0.2 per visitor against 0.0), and Turnout recommended Revert. Memos logged no errors and never restarted. The 502s (221 on 0.30.0, 10 on 0.29.1) were all on API calls still in flight when each visit closed its tab after one second. Turnout's proxy cancelled the request to the app when the visitor left, and its error handler then recorded that cancellation as a 502 server error, blaming the release that keeps loading longer for its visitors leaving. **Fixed** in [`src/proxy/server.ts`](../src/proxy/server.ts) (a request the visitor abandoned now records nothing), with a regression test that fails on the old code ([`test/proxy-hardening.test.ts`](../test/proxy-hardening.test.ts), "a visitor who leaves mid-request is not a server error").

### Rerun on the fixed proxy: a fresh experiment, 1,000 visits

491 on 0.30.0, 509 on 0.29.1, Flagsmith at 15:02:28 UTC:

| Measured | 0.29.1 | 0.30.0 | Flagsmith's verdict |
|---|---|---|---|
| Server errors | 0 | 0 | none in either release: the first run's errors were all the bug |
| Server response for the page (the app shell) | 7.5 ms | 7.1 ms | **Not settled**: −4.8% (interval −17% to +7%), 78% chance to be better. Settling a difference this size would take about 3,200 visits per version |
| Largest contentful paint (in Chrome) | none recorded | 830.6 ms | **Can't be compared**: Chrome recorded no largest-contentful-paint entry for any 0.29.1 visit |

**What it says:** nothing yet about the claim. The speed-up the release notes describe is in the feed's rendering, which largest contentful paint would show, and 0.29.1 gives Chrome nothing to record in the one second each visit lasts. A longer visit, or a timing the page reports itself, would be needed.

**A second gap in Turnout this exposed:** `vitals_reported`, the check that both versions report page speed about as often, counted these 0.29.1 visits as reporting because their layout-shift number arrived, though their paint time didn't. It should require the paint time too. Not fixed yet.
