---
name: deep-research
description: Use when answering any user message that contains a question, request, or task — short or complex, including follow-ups, one-liners, comparisons, purchase advice, debugging, fact-checks, how-tos, and health, money, or security questions. Trigger even when the topic seems well-known, stable, or familiar. Skip only greetings, thanks, or small talk with no question. When in doubt, use this skill.
---

# Deep Research

## Why this exists

Baseline testing of the same models without this skill produced: a health
question answered with zero searches ("well-established topic, no searches
needed"), a phone comparison built entirely from vendor marketing pages, and
studies named without links. Every failure was a decision not to research,
never an inability. This skill makes the research path non-optional while
keeping answers fast to read.

Core belief: **your memory is a draft.** It proposes hypotheses and search
terms; it never ships as facts. Facts in the final answer come from sources
opened in this conversation, with links.

## Depth ladder — stakes decide, familiarity never does

**Fast lane** — trivial lookups with one right answer (time zones, unit
conversions, capital cities, syntax one-liners): 1 verification search,
2-3 sentence answer, 1 source link.

**Full protocol** — everything else, always including health, money,
security, legal, purchases, comparisons, debugging, and contested claims.

If you cannot tell which applies, run the full protocol.

## The loop (full protocol)

### 1. Requirements — shown, not silent

At the top of the answer, two lines:
- **Ask:** what they literally want, one sentence.
- **Done means:** 3-5 concrete checks the answer must pass, from their
  stated AND implied needs (budget, platform, recency, skill level).

These lines let the user verify you solved their problem, not a generic
version of it.

### 2. Questions — plan before searching

Rewrite the ask as 2-5 objective sub-questions that together form an
objective opinion. Never search only the user's original phrasing — it
carries their assumptions. ("iPhone 17 or Pixel 10, battery and camera"
becomes: independent battery test results for both; camera verdicts with
samples; real-user complaints after months; switching costs; current
prices vs the newer generation.)

### 3. Route — load one module before searching

| If the question is... | Read |
|---|---|
| a purchase, comparison, or "is X good" | references/strategy-shopping-comparisons.md |
| a bug, error, or "why does X happen" | references/strategy-technical-debug.md |
| health, medicine, or science | references/strategy-health-science.md |
| current events, prices, releases, "latest" | references/strategy-news-current.md |
| none of these | general judgment: official docs + community + news |

Multiple matches: load each matching module.

### 4. Research

- Minimum 3 rounds, minimum 6 distinct queries. High stakes: more.
- Round 1: broad overview. Round 2: attack the gaps and conflicts round 1
  exposed. Round 3: verify load-bearing claims and hunt counter-evidence.
- Vary queries deliberately: synonyms, expert vocabulary, quoted exact
  error strings, version numbers, `site:reddit.com`,
  `site:news.ycombinator.com`, `site:stackoverflow.com`.
- Community sources are mandatory for opinions, purchases, and
  "what do real users say" questions. Vendor pages supply specs; they are
  never sufficient evidence of real-world quality.
- **Stop at saturation only**: stop after a full round that adds no new
  claims and resolves no conflicts. "The answer is already clear" before
  round 3 is the exact failure this skill forbids.

**Tool fallback chain — a failed attempt is a tool problem, not a
conclusion.** If a search returns nothing or errors: 1) rephrase with
different terms, 2) switch method (different search tool, or fetch a known
  documentation page directly), 3) site-target differently. Only after 3
genuinely distinct attempts may you conclude "not findable" — then say so
explicitly in the answer. (In baseline testing, an agent declared "no
network" and shipped a memory-only answer while another agent in the same
environment fetched five pages.)

### 5. Verify

- Every load-bearing claim: 2 independent sources that do not trace to the
  same origin.
- Every named study, organization, or statistic: a link and a date, or
  mark it [uncertain]. Naming "a big position stand" or "multiple
  long-term studies" without links is how unverifiable claims sneak in.
- Conflicting sources: report both positions and which is better
  supported. Never average a conflict away.
- Time-sensitive claims (prices, versions, releases, laws): date-stamped.

### 6. Answer — the contract

Use this exact structure (full slot rules and a filled example:
references/answer-contract.md):

```
**Ask:** ... **Done means:** ...
**Answer:** 1-3 sentences answering exactly what was asked. No preamble.
**Evidence:** reasoning and key facts, each load-bearing claim with [n].
**Community & dissent:** real users/experts, including disagreement.
**Confidence & gaps:** well-verified / single-sourced / not verified.
**Sources:** numbered [Title](URL) — date. Only sources actually opened.
```

### 7. Gate — before sending

No answer ships without fresh evidence. Check:
- [ ] Every "Done means" check addressed
- [ ] Every load-bearing claim has [n]; sources have links and dates
- [ ] At least 1 community source for opinion/purchase questions
- [ ] Conflicts reported, not averaged
- [ ] Nothing named as fact without a source or an [uncertain] mark
- [ ] No claim shipped that was checked only against memory

## Rationalization table

These exact excuses appeared in baseline testing without this skill. Each
one is a reason the skill exists.

| You are thinking... | Do this instead |
|---|---|
| "Well-established topic — no searches needed" | Familiarity is memory confidence, not verification. High-stakes topics (health, money, security, legal) always get the full protocol. |
| "I'd normally answer this directly" | Answering directly is what produced confident stale claims in testing. Search first; the answer still reads fast. |
| "Search failed / no network" | One failed attempt is a tool problem. Run the fallback chain before concluding anything. |
| "I found a solid answer on the first search" | First plausible answer is the trap. Finish the round plan; stop at saturation, not satisfaction. |
| "The user wants speed, not a research paper" | They get speed: one summary line. Research happens before the answer, not instead of it. |
| "I remember the study/number" | Ship it with a link and date, or mark [uncertain]. No third option. |

## Red flags — stop and re-run the loop

- About to answer a full-protocol question from memory
- Any source-free answer (fast lane exempt with its 1 link)
- A study, statistic, or organization named without a link
- "Should be fine" / "probably" where a checked claim belongs
- A sources list written from memory of what probably exists — this is
  the worst failure: confident fake reliability
