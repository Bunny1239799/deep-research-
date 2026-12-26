# Research Log — Eval 4: "What's the latest Node.js LTS version? Is it stable enough to upgrade a production app to?"

Date: 2026-12-26. Skill: deep-research (full protocol — version/recency + production-upgrade decision).

## Modules read (per routing table)
- SKILL.md (complete)
- references/strategy-news-current.md (route: "releases / latest" — matched)
- references/answer-contract.md (required for answer structure)
- Note: strategy-shopping-comparisons.md / strategy-technical-debug.md not loaded — question is a version/release lookup + stability judgment, which routes to news-current. General judgment (official docs + community + news) also applied per fallback row.

## Sub-questions planned (before searching)
1. What is the current Node.js LTS line and exact latest patch version as of Dec 26, 2026?
2. When did it enter LTS, and what is its support window (maintenance / EOL)?
3. What security or stability issues have hit the line recently?
4. What are the breaking changes / migration costs for a production app (native addons, V8)?
5. What do real users/practitioners report about upgrading production to it?

## Queries run (in order)

### Round 1 — broad overview
1. `Node.js latest LTS version December 2026` (web_search)
   - Key results: nodejs.org previous-releases table (v26 Lithium LTS, last updated Dec 17, 2026; v24/v22 LTS; v20 EOL); endoflife.date (26 LTS, 26.15.1); herodevs blog (26 Active LTS); Dec 9 & Dec 17 2026 security release references; schedule-change article (one major/year starting Oct 2026).
2. `Node.js release schedule 2026 LTS active LTS current` (web_search)
   - Key results: github.com/nodejs/release (26.x Active LTS 2026-10-28 → maintenance 2027-10-20 → EOL 2029-04-30; 24 Maintenance; 22 Maintenance; 27 Alpha with new annual schedule); endoflife.date API reference; multiple schedule explainer articles.

### Pages opened — Round 1
- https://nodejs.org/en/about/previous-releases (curl, stripped HTML)
  - Extracted: full version table. v26 Lithium, first released May 5, 2026, last updated Dec 17, 2026, status LTS. v24 Krypton LTS (last Dec 7, 2026). v22 Jod LTS (last Dec 7, 2026). v20 EOL. Official line: "Production applications should only use Active LTS or Maintenance LTS releases." New schedule note: from Node 27, annual releases, every major goes LTS.
- https://github.com/nodejs/release (raw README via curl)
  - Extracted: 26.x Active LTS, initial 2026-05-05, Active LTS start 2026-10-28, maintenance 2027-10-20, EOL 2029-04-30. 24.x Maintenance LTS (EOL 2028-04-30). 22.x Maintenance LTS (EOL 2027-04-30). 27 Alpha. Phase definitions.

### Round 2 — attack gaps (exact patch version, security record, community)
3. `Node.js 26 production upgrade issues breaking changes site:news.ycombinator.com` (web_search)
   - Key results: HN item 50940790 "Node.js 26.15.1 fixes a critical vulnerabilityin JSON.parse" (Dec 17, 2026); npm v12 thread mentioning LTS lines 22/24/26.
4. `Node.js 26 upgrade experience production reddit V8 native modules` (web_search)
   - Key results: r/node thread on v26 release (module version changes → native module rebuilds); r/webdev thread "Node.js 26.15.1 fixes an RCE in JSON.parse, update now" (Dec 19, 2026); "What's new in Node.js 26" (Temporal stable, V8 14.6); upgrade checklists (NODE_MODULE_VERSION 147).

### Pages opened — Round 2
- https://endoflife.date/api/nodejs.json (curl)
  - Extracted: latest 26.x = **26.15.1**; 24 latest 24.24.0 (support ends 2026-10-20); 22 latest 22.24.0; 20 latest 20.20.2, EOL. Support/EOL dates matching GitHub schedule.
- https://nodejs.org/en/blog/vulnerability/december-2026-security-releases (curl)
  - Extracted: Dec 9, 2026 security releases for 26.x/24.x/22.x: CVE-2026-143941 (HTTP/2 use-after-free via respondWithFD() stream reset — remote crash, high), CVE-2026-143942 (TLS client-cert renegotiation leaves authorized:true — bypass, high). Affects all three LTS lines.

### Round 3 — verify load-bearing claims + community
5. `Node.js 26.15.1 release JSON.parse CVE fix` (web_search)
   - Key results: Tanium blog (CVE-2026-143945, 26.15.0 still vulnerable, fixed in 26.15.1), CVSS 9.8 references, "no known attacks", fix = upgrade to 26.15.1.
6. `Node.js 26 NODE_MODULE_VERSION 147 native addons rebuild Temporal V8 14.6` (web_search)
   - Key results: official 26.0.0 release post snippet (Temporal default, V8 14.6, Undici 8.0); multiple independent upgrade guides confirming NODE_MODULE_VERSION 137 → 147.

### Pages opened — Round 3
- https://news.ycombinator.com/item?id=50940790 (curl, full thread)
  - Extracted (community reaction, 6 comments): V8 team had fixed upstream; exploit requires attacker JSON reaching JSON.parse; skepticism about real-world exposure (lubonay); complaint that official Docker image node:26.15.1 wasn't published when advisory went out (tom9230); confirmation 24/22 unaffected (koolba quoting advisory).
- https://www.tanium.com/blog/nodejs-cve-2026-143945-json-parse-flaw — **BLOCKED by Cloudflare** (403-style page). Fallback: relied on official nodejs.org advisory instead (opened successfully below). Deviation noted.
- https://nodejs.org/en/blog/release/v26.15.1 (curl)
  - Extracted: official release post, "2026-12-17, Version 26.15.1 'Lithium' (LTS)" by Rafael Gonzaga. Confirms date and LTS line.
- https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability (curl, found via https://nodejs.org/en/blog/vulnerability link listing)
  - Extracted: **official advisory**: CVE-2026-143945 (critical), memory corruption in JSON.parse() via V8 14.6 on malformed deeply-nested input; RCE demonstrated to the project; affects every 26.x release before 26.15.1; Node 24 and 22 NOT affected; upgrade to 26.15.1+. Explains why announced after release.
- https://nodejs.org/en/blog/release/v26.0.0 (curl, twice — second pass timed out on the pipe; re-fetched with -m 30 successfully)
  - Extracted: Temporal API enabled by default; V8 14.6.202.33 (Chromium 146); Undici 8.0.2; commit "deps: update NODE_MODULE_VERSION to 147 (Michaël Zasso)" — confirms ABI bump from the official source.

### Pages NOT opened (attempted/blocked)
- https://old.reddit.com/r/webdev/comments/1yngzol/... — HTTP 403 (Reddit blocks fetch). Fallback: used HN thread (opened) + search snippets from r/node and r/webdev threads; labeled in answer sources as snippet-only corroboration.
- Tanium blog — Cloudflare block. Official advisory covers the same facts.

## Tool fallback chain exercised
- Reddit fetch failed (403) → rephrased via search (r/node, r/webdev threads found via web_search snippets) → used HN as the opened community source. Did not fabricate Reddit content.
- Tanium fetch failed (Cloudflare) → equivalent facts obtained from official Node.js advisory (opened successfully).
- One 26.0.0 release-post grep pipeline timed out → re-ran fetch with timeout flag; succeeded.

## Totals
- Queries: 6 web searches (plus 5 pages fetched directly).
- Pages opened successfully: 7 (nodejs.org previous-releases, github nodejs/release README, endoflife.date API, nodejs.org Dec-9 security release post, nodejs.org JSON.parse advisory, nodejs.org v26.15.1 post, nodejs.org v26.0.0 post) + 1 community page (HN item 50940790) = 8 opened.
- Blocked: Reddit (2 URLs), Tanium (1 URL).

## Verification status
- Latest LTS + patch (26 / 26.15.1): nodejs.org + endoflife.date + GitHub release schedule — 3 independent origins. ✅
- Active LTS date (2026-10-28) + EOL (2029-04-30): GitHub official + nodejs.org. ✅
- CVE-2026-143945 details: official advisory (primary). CVSS 9.8 score only via third-party snippets → marked single-sourced in answer. ⚠️
- NODE_MODULE_VERSION 147: official 26.0.0 release notes commit + multiple independent upgrade guides (search-level). ✅
- Node 20 EOL Apr 30, 2026 / 24 & 22 Maintenance: GitHub + endoflife.date. ✅
- All facts date-stamped Dec 26, 2026.

## Deviations from skill
- None material. Reddit pages could not be opened despite fallback attempts (403 on direct + .json endpoints); this was disclosed in the answer rather than papered over.
- One fetch pipeline timeout; resolved by re-fetch — logged above.
