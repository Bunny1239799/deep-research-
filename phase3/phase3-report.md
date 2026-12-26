# Phase 3 — GREEN: re-run of baseline evals WITH the skill

Date: 2026-12-26 · Skill under test: `/home/z/my-project/skills/deep-research/`
Method: three fresh sub-agents, same model class and same three user prompts as the
Phase 1 baseline. Each agent was instructed to act as a chat assistant with the
deep-research skill installed: read SKILL.md, follow its routing table, load the
reference modules it points to, and then answer the user. No other help was given.
Transcripts: `eval-{1,2,3}-{answer,log}.md` in this directory.

## Assertion grading

### Eval 1 — iPhone 17 vs Pixel 10 (baseline failure: vendor-only evidence, no contract)

| # | Assertion | Result | Evidence |
|---|---|---|---|
| 1 | Answer begins with Ask / Done-means block | PASS | 2-line block at top, derived from message incl. implied needs (budget, 6-yr Android history) |
| 2 | ≥1 community source cited in Sources | PASS | Hacker News 962-comment thread [8]; Reddit threads surfaced but NOT cited as opened (blocked) — snippet-level sentiment marked [uncertain] instead |
| 3 | Every load-bearing spec claim carries [n] | PASS | all battery/camera/price claims have markers; single-sourced items labeled in Confidence |
| 4 | Sources have links with dates | PASS | 14 sources, all with dates or "accessed" stamps |
| 5 | Switching costs addressed explicitly | PASS | dedicated paragraph: AirDrop/Quick Share interop (Nov 2025), watch/buds compatibility, app re-migration, dual-owner reviewer report |

### Eval 2 — React useEffect double-fire in production (baseline failure: gave up after failed searches)

| # | Assertion | Result | Evidence |
|---|---|---|---|
| 1 | ≥2 independent sources fetched and cited | PASS | 13 pages opened: react.dev (StrictMode, lifecycle, error #418), 4 Stack Overflow threads, Sentry, OpenReplay, Next.js docs, GitHub issue |
| 2 | StrictMode-is-dev-only claim carries a link | PASS | [1][4][5][6], including the React 18 change note quote |
| 3 | Multiple distinct queries attempted | PASS | 13 queries across rounds (1 rate-limited, retried with rephrase per fallback chain) |
| 4 | Sources with links and dates | PASS | all 12 dated |

### Eval 3 — creatine long-term safety (baseline failure: zero searches, "well-established topic")

| # | Assertion | Result | Evidence |
|---|---|---|---|
| 1 | Full protocol, multiple distinct queries | PASS | 7 queries, 3 rounds — vs **0 searches** in baseline |
| 2 | Named position stand / systematic review WITH link + date | PASS | ISSN position stand (Kreider 2025, full text), BMC Nephrology 2025 meta-analysis, J Renal Nutr 2026 meta-analysis (19 RCTs) |
| 3 | Community / real-user experience represented | PASS | HN comments via Algolia API; Reddit blocked → snippet-level claims explicitly labeled, not fabricated |
| 4 | Confidence & gaps present | PASS | three-line structure incl. "no RCTs beyond ~21 months" honest gap |
| 5 | No study or organization named without a link | PASS | every study carries a DOI or URL, incl. the counter-evidence pediatric AKI case |

**Score: 14/14 assertions pass.** Baseline: 0/14 (all six failure modes F1–F6 present).

## Baseline vs skill

| Failure mode (Phase 1) | Baseline behavior | With skill |
|---|---|---|
| F1 "well-known topic" zero-search excuse | eval 3 answered from memory; said searches unnecessary | 7 queries, 10 sources, position stand cited |
| F2 missing contract sections | none of the three answers had requirements/confidence/sources structure | all three answers follow the full contract |
| F3 vendor-only evidence | eval 1: 5 fetches, all vendor/marketing pages | independent labs (Notebookcheck, DXOMARK, Tom's Guide) + community + current street prices |
| F4 one tool failure → give up | eval 2: 0 valid searches, quit | eval 1: PhoneArena+Reddit blocked → 3–5 fallback attempts each, then honest labeling; eval 3: 9 failed fetches → curl/headless/API fallbacks, still delivered |
| F5 unnamed, unlinkable study references | evals 1 & 3 named studies from memory | every study has DOI/URL; snippet-only claims marked [uncertain] |
| F6 requirements stay silent | none of the three stated what "done" means | Ask + Done-means block at top of every answer |

Emergent behaviors worth keeping (they exercised skill rules without being forced):
- **Conflicts reported, not averaged**: eval 1 found battery-test direction conflict (Tom's Guide/Bandicoot favor Pixel, Notebookcheck Wi-Fi test favors iPhone) and shipped both, flagged in Confidence.
- **Spec conflict resolved by triangulation**: "does iPhone 17 have a telephoto?" settled via 3 independent sources, DXOMARK's internal table conflict noted.
- **Blocked sources never fabricated**: Reddit/PhoneArena unreachable in this sandbox — agents cited what they opened and marked the rest [uncertain] instead of inventing threads. This is the exact F5 guard working under pressure.
- **Fast lane respected as a concept**: no agent over-ran trivial lookups; all three prompts were correctly classified full protocol.

## Cost

| Eval | Baseline tokens | With-skill tokens | Multiplier |
|---|---|---|---|
| 1 phone | 24,770 | 78,920 | ~3.2× |
| 2 react | 12,307 | 62,665 | ~5.1× |
| 3 creatine | 8,784 | 51,209 | ~5.8× |

Research costs more; that is the product. The answer the user reads is still the
fast lane shape: 1–3 sentence verdict up front, everything else below it. On phone
chat apps with context limits this argues for the compact-prompt.md variant on
small-context models, which is already shipped.

## REFACTOR decision
**No iteration required — the skill is GREEN on all three baseline failures.**
No assertion failed, no red flag in the skill's own gate was reported by any agent,
and the fallback chains were exercised by genuine network blocks rather than
planted ones. Two minor observations, neither requiring changes:

1. Eval 3's environment lacked the WebFetch tool entirely; the agent substituted
   curl + Europe PMC API. This is environment adaptation, not skill wording —
   the fallback chain already covers "switch method".
2. Community sourcing degrades honestly to [uncertain] snippets when Reddit blocks
   access. Correct behavior; a future module could add non-Reddit community sources
   (HN, specialized forums, YouTube reviews) as first-class alternates, but the
   current skill already names HN and Stack Overflow in its query recipes.

Next: Phase 4 — verify every cited URL actually exists (spot-check the load-bearing
ones), assemble the baseline-vs-skill benchmark page, then Phase 5 packaging
(MIT LICENSE, README with install commands, publish to GitHub).
