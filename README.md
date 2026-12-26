# deep-research

**A prompt-only research skill that makes any chat model actually research before it answers.**

Works in ChatGPT, DeepSeek, Kimi, and Claude on your phone — no scripts, no API keys, no setup beyond pasting once. Built from the strongest mechanics of the four best research-skill projects ever made, and tested with before/after evidence: **same model, same three questions — 0/14 checks passed without the skill, 24/24 with it, and all 46 cited links verified real.**

> [Open the benchmark evidence page →](benchmark.html)

---

## The problem it kills

We ran three ordinary phone questions through a chat model **without** the skill. These are real, measured failures:

| You asked | What the model did |
|---|---|
| *"is creatine actually safe long term? my gym buddy says it wrecks your kidneys"* | Answered with **zero searches**, saying it was *"a well-established health topic... so no searches were needed"* |
| *"should I buy the iPhone 17 or the Pixel 10? battery and camera matter most..."* | Built the comparison **entirely from vendor marketing pages** — no independent tests, no real users, no prices checked |
| *"why does my react useEffect fire twice even though I removed StrictMode?"* | One failed search → declared "no network" and quit — **while another agent in the same environment fetched five pages** |

Every failure was the model *deciding not to research* — never being unable to. This skill makes the research path non-optional, then makes the answer fast to read anyway.

## What changes

Every answer starts like this — your actual requirements, stated back to you, then solved:

```
Ask: iPhone 17 or Pixel 10 for a 6-yr Android user; battery and camera first.
Done means: independent battery numbers · camera verdicts with samples ·
real-user complaints · switching costs incl. watch · current prices.

Answer: For you the Pixel 10 is the lower-risk pick: ...
```

…and ends with numbered sources (links + dates, only pages actually opened), community views *including disagreement*, and a confidence statement with the gaps named. Snippet-level claims are marked `[uncertain]` — the skill never dresses a guess up as a source.

## Proof, not promises

- **0/14 → 24/24** — baseline assertions vs with-skill assertions, 5 evals (suite in [`evals/`](evals/evals.json), transcripts in [`phase3/`](phase3/) and [`phase4/`](phase4/))
- **46/46 cited links verified real** — every URL in every test answer checked by direct fetch or authoritative API (StackExchange, Crossref, Europe PMC)
- **Proportionality proven** — a trivial question costs 1 query and a 35-word answer; full-protocol questions get 3+ research rounds. The skill turns itself off when it should ([eval 5](phase4/eval-5-answer.md)).
- **Full method**: RED → GREEN, built exactly like [Superpowers](https://github.com/obra/superpowers) builds skills — baseline failures documented verbatim first, minimal skill to counter them second.

## Install

**Fastest (any skills-compatible client):**

```bash
npx skills add Bunny1239799/deep-research-
```

**Phone chat apps** (full guide: [`references/install-guide.md`](references/install-guide.md)):

| App | Setup (once) |
|---|---|
| **Claude** | Settings → Capabilities → Skills → upload this folder |
| **ChatGPT** | Settings → Personalization → Custom Instructions → paste [`compact-prompt.md`](compact-prompt.md) (fits the free-tier 1,500-char limit) |
| **DeepSeek** | No custom-instruction field — paste `compact-prompt.md` as the first message of a kept-open chat, or use it in the API system prompt |
| **Kimi** | Create a Kimi+ and paste `compact-prompt.md` into its system prompt |
| **GLM (Z.ai)** | Settings → Custom Instructions → paste [`OS-MODULE-PROMPT.md`](OS-MODULE-PROMPT.md) — the full kernel-style operating prompt built for GLM 5.3 |

## How it works

The core loop (full detail in [`SKILL.md`](SKILL.md)):

> **Running GLM?** [`OS-MODULE-PROMPT.md`](OS-MODULE-PROMPT.md) wraps this whole loop as a kernel-style operating system for GLM 5.3 — scheduler, exception handling, watchdog, and all.

1. **Requirements** — every answer states `Ask` + `Done means` (3–5 concrete checks), so it solves *your* problem, not a generic one
2. **Questions** — rewrite the ask into 2–5 objective sub-questions (never search only your phrasing)
3. **Route** — load one strategy module: [shopping](references/strategy-shopping-comparisons.md) · [debugging](references/strategy-technical-debug.md) · [health/science](references/strategy-health-science.md) · [news/current](references/strategy-news-current.md)
4. **Research** — minimum 3 rounds / 6 distinct queries, community sources mandatory for opinions and purchases, stop at saturation — never at the first decent answer
5. **Verify** — 2 independent sources per load-bearing claim, conflicts reported (never averaged), dates stamped
6. **Answer** — the 7-slot contract ([template](references/answer-contract.md))
7. **Gate** — a pre-send checklist; nothing ships from memory without a fresh source

Backstopping all of it: a **rationalization table** of the model's own excuses — *"well-established topic, no searches needed"* — each paired with its counter, and a **tool-failure fallback chain**: a failed search is a tool problem, not a conclusion; "not findable" requires 3 genuinely distinct attempts.

## How it compares

Built by combining the best of four projects — then adding what none of them have:

| | [Weizhena](https://github.com/Weizhena/Deep-Research-skills) (2.7k★) | [gpt-researcher](https://github.com/assafelovic/gpt-researcher) (31k★) | [anthropics/skills](https://github.com/anthropics/skills) (212k★) | [obra/superpowers](https://github.com/obra/superpowers) (343k★) | **this** |
|---|---|---|---|---|---|
| Runs in a phone chat app, zero setup | ✗ | ✗ | ✗ | ✗ | **✓** |
| Requirements extraction before answering | ✗ | ✗ | ✗ | ✗ | **✓** |
| Proportionality (trivial Qs stay fast) | ✗ | ✗ | ✗ | ✗ | **✓** |
| Measured before/after benchmark | ✗ | ✓ | ✗ | ✗ | **✓** |

Full 17-row matrix, honest trade-offs included: [`COMPARISON.md`](COMPARISON.md)

## Honest costs

Full-protocol answers use **3–6× more tokens** than a lazy answer — that is the product working. The verdict still comes first, so a user in a hurry reads one line. On small-context models, use `compact-prompt.md` (1,503 chars).

## FAQ

**Will this make every answer slow?** No — the depth ladder classifies first. Unit conversions and one-right-answer lookups get 1 verification search (proven in eval 5). Health, money, security, purchases, debugging, and contested claims always get full protocol.

**Why not just let the model use web search?** Because it doesn't — that's what the baseline proved. Familiar-feeling topics get answered from memory, confidently, with no sources. The skill's trigger rule exists precisely for that: *"Trigger even when the topic seems well-known, stable, or familiar."*

**Is a prompt really a "skill"?** It follows the [Anthropic skills format](https://github.com/anthropics/skills) (router description, progressive disclosure, reference modules) — and on Claude it installs as a native skill with this exact folder.

**Where did the ideas come from?** Source-strategy routing and `[uncertain]` marking from Weizhena; objective sub-questions and the evidence standard from gpt-researcher; format discipline from Anthropic; TDD, the rationalization table, and recipes-over-prohibitions from Superpowers. The four are compared in [`COMPARISON.md`](COMPARISON.md).

## License

[MIT](LICENSE)
