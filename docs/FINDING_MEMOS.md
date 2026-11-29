# Two Memos releases that promise speed: Flagsmith's verdict, and a Turnout bug they found

Measured on 29 Nov 2026 with the method of [FINDING_GITEA.md](FINDING_GITEA.md): official images, identical setup, 50 ms emulated latency, labelled headless-Chrome visits to a separate Flagsmith environment, and Flagsmith Experimentation's results reported as they stand. Turnout computes no statistics.

## Memos 26.11.1 → 26.11.2: "Long memos parse faster when memos are listed"

The 26.11.2 release notes link [usememos/memos#6595](https://github.com/usememos/memos/pull/6595), which removes quadratic rescans from the Markdown parser that runs every time a memo is listed. Its benchmark: a 4.5 KB paragraph parsed in 15.5 ms before, 0.38 ms after.

**Setup:** `neosmemo/memos:26.11.1` on :3401 and `:26.11.2` on :3402, SQLite, the same admin user and 200 identical public memos, each one 5 KB paragraph with 40 links and tags (the case the pull request targets). Visits to `/explore`, the public feed.

**The claim, checked directly first** (one `curl` each, no Turnout): listing 16 memos took 206 ms on 26.11.1 and 52 ms on 26.11.2; listing all 200 took 1.69 s and 0.16 s. The server-side speed-up is real and large.

**Flagsmith's verdict** on 867 visits (414 on 26.11.2, 453 on 26.11.1), as of 14:42:48 UTC:

| Measured | 26.11.1 | 26.11.2 | Flagsmith's verdict |
|---|---|---|---|
| **Largest contentful paint** (main content shown, in Chrome) | 1,597.4 ms | 1,598.3 ms | **No difference**: +0.1% (interval −5% to +5%) |
| Server response for the page itself (the app shell) | 6.0 ms | 6.2 ms | no difference (+4.1%, −3% to +12%) |
| Server errors | 0 | 0 | none |
| Visits whose browser reported page speed | 99.8% | 99.5% | about equal, so the comparison is fair |

**What it says:** the parser fix makes the list call about 4× faster, but visitors to the Explore page don't see their main content any sooner: both releases paint it at the same 1.6 s. In this setup, whatever the page waits for before its largest paint isn't the list call. A team upgrading for "faster lists" would get a faster API (useful for API clients and big months on the calendar) but not a faster-looking Explore page.

**Limits:** 867 of the planned 1,000 visits (the deadline); one page; one machine; `doc_latency_ms` measures only the single-page app's HTML shell, not its API calls, so Turnout's proxy-side metric can't see the API speed-up directly. Largest contentful paint is the visitor-facing measure, and it didn't move.

## Memos 0.29.1 → 0.30.0: "Faster feeds and Explore": no verdict, and a Turnout bug

**Setup:** `neosmemo/memos:0.29.1` on :3301 and `:0.30.0` on :3302, 500 identical public memos with Markdown, `MEMOS_INSTANCE_URL` set on both (0.30.0 refuses anonymous reads without it), 1,000 visits to `/explore`.

**What Flagsmith reported:** 0.30.0 losing on server errors (0.2 per visitor against 0.0) and its page shell 16% slower (interval +0% to +32%). Turnout recommended Revert.

**Why that verdict is wrong:** Memos logged no errors and never restarted. The 502s (221 on 0.30.0, 10 on 0.29.1) were all on API calls still in flight when each visit closed its tab after one second. Turnout's proxy cancelled the request to the app when the visitor left, and its error handler then recorded that cancellation as a 502 server error. The release that keeps loading longer gets blamed for its visitors leaving. **That's a Turnout bug, fixed in this commit** ([`src/proxy/server.ts`](../src/proxy/server.ts): a request the visitor abandoned now records nothing), with a regression test that fails on the old code ([`test/proxy-hardening.test.ts`](../test/proxy-hardening.test.ts), "a visitor who leaves mid-request is not a server error"). The Gitea issues and Memos 26.11 runs above used the fixed proxy.

**Also unusable:** 0.29.1 reported a largest contentful paint of 0 for every visit, so there is no page-speed comparison either. This run settles nothing about 0.30.0's claim; it needs a rerun on the fixed proxy.
