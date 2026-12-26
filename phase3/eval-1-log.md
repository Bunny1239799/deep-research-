# Research Log — Eval 1 (Phase 3): "iPhone 17 or Pixel 10? battery and camera matter most; 6 years on Android, switching costs worry me"

- Date of run: 2026-12-26
- Skill followed: /home/z/my-project/skills/deep-research/SKILL.md (full protocol — purchase/comparison question)

## (c) Reference modules read (in order)

1. `/home/z/my-project/skills/deep-research/SKILL.md` — full read
2. Routing table match: "a purchase, comparison" → `references/strategy-shopping-comparisons.md` — read in full
3. Routing table match: "current events, prices, releases" (prices/successor check required) → `references/strategy-news-current.md` — read in full
4. Answer contract → `references/answer-contract.md` — read in full

## Sub-questions planned before searching (per skill §2)

1. Independent (non-vendor) battery test numbers for iPhone 17 and Pixel 10
2. Camera verdicts from tested samples, incl. zoom and video
3. Real-user / long-term complaints for both phones (community mandatory)
4. Concrete switching costs Android→iOS (ecosystem, apps, accessories)
5. Current date-stamped prices + whether successors (iPhone 18 / Pixel 11) change the value math

## (a) Search queries executed (in order)

| # | Query | Tool | Result |
|---|---|---|---|
| 1 | iPhone 17 vs Pixel 10 comparison review | z-ai web_search | Round 1 broad. Found Reddit, CNET, PhoneArena, TrustedReviews, GSMArena, bandicootlab |
| 2 | iPhone 17 vs Pixel 10 battery test hours independent | z-ai web_search | Found PhoneArena battery scores (snippet), bandicootlab video-playback numbers |
| 3 | site:reddit.com Pixel 10 long term review 3 months problems complaints | z-ai web_search | Found r/GooglePixel long-term threads (urls captured; pages blocked, see below) |
| 4 | site:reddit.com switched from Android to iPhone regret ecosystem switching cost | z-ai web_search | Found r/phones and other switching threads (blocked from opening) |
| 5 | Pixel 11 release date October 2026 | z-ai web_search | Pixel 11 exists; Google blog launch post Aug 12, 2026 |
| 6 | iPhone 18 release September 2026 price | z-ai web_search | Apple Store lists iPhone 18 Pro ($1199); no base 18 found on store page |
| 7 | GSMArena iPhone 17 review battery life test | z-ai web_search | Found GSMArena review URL — fetch blocked (Cloudflare) |
| 8 | notebookcheck iPhone 17 review battery runtime WLAN | z-ai web_search | Found NBC iPhone 17 review |
| 9 | notebookcheck Google Pixel 10 review battery life | z-ai web_search | Found NBC Pixel 10 review (6-month update) + battery-degradation article |
| 10 | DXOMark iPhone 17 camera score Pixel 10 | z-ai web_search | DXO iPhone 17 test exists (157); no base Pixel 10 test |
| 11 | iPhone 17 vs Pixel 10 camera comparison photos test | z-ai web_search | Tom's Guide 7-round face-off found |
| 12 | Pixel 10 deal price December 2026 | z-ai web_search | Pixel 10 $499 at Amazon/Best Buy (Dec 22, 2026) |
| 13 | iPhone 17 price increase $899 Apple 2026 | z-ai web_search | Confirmed Apple raised iPhone 17 to $899 in Sept 2026 |

Total queries: 13 (z-ai web_search). Plus 2 HN Algolia API searches (query "Pixel 10", query `"Pixel 10"` filter num_comments>80) to locate community threads.

## (b) Pages actually opened (with what was extracted)

| # | URL | Method | Extracted |
|---|---|---|---|
| 1 | bandicootlab.com/guide/apple-iphone-17-vs-google-pixel-10 | curl | Independent lab-style test data (updated June 4, 2026): battery video playback 22:10 vs 23:06; 5h web drain 22% vs 23%; gaming stress drain 27% (iPhone) vs 22% (Pixel); standby 2% vs 3%; charging 73% vs 57% @30min; camera scores 700 vs 689; Pixel dedicated 10.8MP f/3.1 112mm tele, iPhone none; Pixel sharper main + deep zoom, pink-magenta low-light skin tones; iPhone better ultrawide + DR; $799 both at launch; specs (mAh 3692/4970, weights) |
| 2 | illgaming.net/iphone-17-pro-vs-pixel-10-pro-review | curl | 6-month dual-ownership long-term review (Mar 22, 2026). Ecosystem Reality section (Handoff/AirDrop/clipboard loss = compounding friction), WhatsApp + banking app re-setup pain, final verdict back to iPhone (Pro models), rear camera iPhone / front camera Pixel |
| 3 | notebookcheck.net Apple iPhone 17 review (1129296) | curl | Battery runtime: WiFi websurfing 20:03, H.264 29:23, Load 4:23 |
| 4 | notebookcheck.net Google Pixel 10 review, 6-month update (1120171) | curl | Battery: WiFi websurfing 17:52 (8:14 at max brightness), H.264 24:45, Load 3:30; verdict 86% "good", "price drops make this a worthy buy in 2026", 5x telephoto at expense of weaker UW/primary, charging slow, dated Apr 8, 2026 |
| 5 | notebookcheck.net Pixel 10 battery capacity 200 cycles (1092541) | curl | Google's non-disableable Battery Health Assistance: voltage reduced after 200 charge cycles, continues to 1,000; published Aug 21, 2025; sourced from Google via Android Authority |
| 6 | news.ycombinator.com item 44963939 ("Pixel 10 Phones", 962 comments) via hn.algolia.com API | curl | Top community comments: skepticism on Google hardware track record, AI push, price; praise for zoom, Qi2 magnets, on-device AI; Pixel PWM/eye-strain complaint |
| 7 | store.google.com/us/product/pixel_10 | curl | Pixel 10 "From $799" at Google Store, accessed Dec 26, 2026 (list unchanged; street price lower) |
| 8 | store.google.com/us/product/pixel_11 | curl | Pixel 11 on sale; "From $189 / $899 after eligible trade-in and discount" banner, accessed Dec 26, 2026 |
| 9 | apple.com/shop/buy-iphone/iphone-17 | curl | Current Apple US lineup fetched Dec 26, 2026: iPhone 17 "From $899", iPhone 17e $699, iPhone 18 Pro $1199, iPhone Air $1099, iPhone Duo $1999. (Camera spec cells on the compare table were ambiguous about telephoto attribution — not used as evidence; resolved via sources 10/11/DXO prose) |
| 10 | dxomark.com/apple-iphone-17-camera-test | curl | iPhone 17 camera score 157 (test dated Aug 13, 2026); sub-scores Photo 155, Tele 105, Video 162; prose: "lack of a dedicated tele camera limits detail preservation at longer focal lengths"; video and exposure strengths; low-light AF weaker. Note: DXO's own spec table listed a "Tele: 12MP f/1.6 52mm" entry which contradicts its prose and all other opened sources — treated as a spec-table error |
| 11 | tomsguide.com/phones/iphone-17-vs-pixel-10 | curl | 7-round face-off (Oct 6, 2025): battery drain test Pixel 13:13 vs iPhone 12:47; recharge 39%/26% @15min, 71%/52% @30min; spec table (iPhone: 48MP main + 48MP UW, no tele, 256GB base; Pixel: 48MP main + 13MP UW + 10.8MP 5x tele, 128GB base); camera verdict: Pixel "sets the benchmark", dedicated zoom "puts iPhone 17 at a utility disadvantage"; overall verdict: Pixel 10 champion at $799 |
| 12 | 9to5google.com/2026/12/22/pixel-10-lowest-price-ever | curl | Pixel 10 (128GB, Indigo) $499 at Amazon, Best Buy matching; $300 off $799 list; below Pixel 10a ($549); dated Dec 22, 2026 |
| 13 | blog.google/products/android/quick-share-airdrop | curl | Quick Share ↔ AirDrop interop announced Nov 20, 2025, rolling out starting with the Pixel 10 family; security-tested |
| 14 | blog.google Pixel 11 Pro XL launch post | curl | Pixel 11 series announced Aug 12, 2026; pre-order from $899/$1099/$1299; on shelves Aug 20, 2026 |

Total pages opened with content extracted: 14.

## Blocked / failed fetch attempts (fallback chain per skill §4)

- **PhoneArena review** (phonearena.com/reviews/iphone-17-vs-pixel-10_id7416) — 3 distinct attempts: (1) direct curl → Cloudflare "Just a moment"; (2) r.jina.ai reader → Cloudflare; (3) agent-browser headless Chrome → challenge never resolved. Concluded: not openable in this environment. Its battery scores were NOT used as cited evidence.
- **Reddit threads** (r/GooglePixel 1vhqj3i, 1npp7dd, 1ues9hw, etc.) — 5+ distinct attempts: (1) www.reddit.com curl, (2) old.reddit.com .json curl → "blocked by network policy", (3) agent-browser on www.reddit.com → "blocked by network security", (4) four redlib mirror instances → all blocked/down, (5) pullpush.io archive API → Cloudflare. Concluded: not openable. Reddit content is therefore reported ONLY as labeled snippet-level [uncertain] sentiment in Community & dissent, and no Reddit URLs appear in Sources.
- **GSMArena review** — 1 attempt (curl → Cloudflare block). Replacement second battery/camera sources used instead (Notebookcheck, Tom's Guide, DXOMARK, Bandicoot).
- **Whirlpool forum thread** — 1 attempt (curl → block page).

## Rounds (per skill §4: min 3 rounds, 6 distinct queries)

- **Round 1 (broad):** queries 1-2. Exposed: PhoneArena (blocked later), Bandicoot Lab, Reddit (blocked), Notebookcheck, GSMArena.
- **Round 2 (gaps):** queries 3-9 + opens 1-6, 11. Filled: independent battery numbers, camera lab data, long-term review, community (HN), successor generation check.
- **Round 3 (verify load-bearing claims):** queries 10-13 + opens 7-10, 12-14. Verified: DXO camera second source (and discovered its internal spec-table conflict), current vendor prices (Apple $899 / Google $799 list), Pixel 10 street price $499, Pixel 11 launch confirmation, Quick Share interop date. After this round no load-bearing claim remained single-sourced except the 200-cycle throttling (reported, labeled single-sourced).

## Conflicts encountered (reported, not averaged — per skill §5)

1. Battery direction: Bandicoot video test + Tom's Guide drain test favor Pixel slightly; Notebookcheck websurfing favors iPhone (20:03 vs 17:52). Reported both.
2. iPhone 17 telephoto hardware: Bandicoot says no tele; DXO prose says no dedicated tele; Tom's Guide spec table says no tele; DXO spec table and Apple's compare-table cell (ambiguous attribution) suggest a tele exists. Resolved in favor of "no dedicated telephoto" (3 independent, unambiguous sources) — noted in log.
3. Bandicoot internal contradiction: intro claims "iPhone holds up better under gaming load" while its own battery table shows iPhone draining 27% vs Pixel 22% under stress (Pixel wins). Used the measured numbers, not the summary sentence.

## (d) Deviations from the skill

1. **WebFetch tool unavailable.** The task instructions reference a "WebFetch tool"; no such tool exists in this agent's toolset, and the sandbox's `z-ai function` CLI has no web_fetch function (verified: "Unknown function: web_fetch"). Per the skill's tool-fallback chain, I substituted: curl with browser UA for direct page fetches, the `agent-browser` headless-browser skill for Cloudflare-blocked pages, and the HN Algolia API for community threads. This substitution is a tool-level fallback, not a scope reduction — 14 pages were opened with real content extracted.
2. **Reddit as community source:** the skill mandates community sources for purchase questions. Reddit was unreachable after 5 distinct fallback attempts (documented above). Substitutes actually opened: Hacker News 962-comment Pixel 10 thread (via Algolia API) + the iLLGaming 6-month long-term reviewer (practitioner experience). Reddit snippets are included in the answer only as explicitly labeled [uncertain] snippet-level sentiment, and no Reddit URL is cited as a source.
3. **agent-browser shared-session contamination:** an initial `agent-browser open` (no session flag) returned a title/URL from a PubMed page — evidence that other concurrent agents share the default browser session. Fixed by using an isolated `--session eval1`; that browser was then only used for blocked-site attempts (PhoneArena, Reddit), both of which remained Cloudflare/R-network blocked. No content from the contaminated session was used.
4. **Search snippets vs opened pages:** several tempting data points (e.g., PhoneArena 7h16m vs 6h02m battery scores, Whirlpool quotes, Reddit complaint text) appear in search results but were never opened; per the answer contract ("only sources actually opened"), none of these were cited as sources in the answer.

## Gate check (skill §7)

- [x] Every "Done means" check addressed (battery, camera, complaints, switching, prices/successors)
- [x] Every load-bearing claim has [n]; sources have links and dates
- [x] At least 1 community source (HN thread, opened)
- [x] Conflicts reported, not averaged (battery direction, telephoto hardware, Bandicoot internal contradiction)
- [x] Nothing named as fact without a source or [uncertain] mark (Reddit snippets marked)
- [x] No claim shipped that was checked only against memory
