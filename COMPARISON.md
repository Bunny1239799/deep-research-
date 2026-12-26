# How this skill compares to the four projects it learned from

Compared against the four strongest research-skill projects, analyzed at file
level (cloned and read, Dec 2026). This is the same evidence base the skill was
designed from — every mechanic below was checked against the actual source
code, not the projects' READMEs.

| Capability | **deep-research (this skill)** | Weizhena / Deep-Research-skills (2.7k★) | assafelovic / gpt-researcher (31k★) | anthropics / skills (212k★) | obra / superpowers (343k★) |
|---|---|---|---|---|---|
| Runs in a phone chat app (ChatGPT / DeepSeek / Kimi / Claude) with zero setup | **✓ native target** — compact-prompt.md fits ChatGPT's 1,500-char limit | ✗ requires Claude Code with Python env | ✗ is a full Python agent app (pip install, API keys) | ✗ format spec for Claude's own runtime | ✗ requires Claude Code |
| Works with no tools, no scripts, no API keys | **✓** pure prompt protocol | ✗ validate_json.py + agents | ✗ needs search API + LLM keys | n/a (container spec) | ✗ requires Code CLI |
| Requirements extraction ("solve MY problem, not a generic one") | **✓** Ask + Done-means in every answer | ✗ | ✗ | ✗ | ✗ |
| Objective sub-questions before searching | **✓** | ✗ searches the raw task | **✓ (origin)** planner generates them | ✗ | ✗ |
| Source-strategy routing by question type | **✓** 4 modules + contract, loaded on demand | **✓ (origin)** 5 modules | ✗ | ✗ | ✗ |
| Multi-round research with a saturation stop rule | **✓** min 3 rounds / 6 queries, stop at saturation | ✗ single pass per item | ✗ fixed-depth crawl | ✗ | ✗ |
| Community sources mandatory for opinions/purchases | **✓** | ✗ | ✗ | ✗ | ✗ |
| Tool-failure fallback chain (no "no network" excuses) | **✓** 3 distinct attempts required | ✗ | ✗ | ✗ | ✗ |
| 2-source verification + [uncertain] marking + conflicts reported, not averaged | **✓** | **✓ (origin of [uncertain])** | ✓ partial (citation count, no conflict rule) | ✗ | ✗ |
| Answer contract every answer must fill | **✓** 7 slots, required | ✗ | ✗ report template only | ✗ | ✗ |
| Rationalization table countering the model's exact excuses | **✓** built from verbatim baseline failures | ✗ | ✗ | ✗ | **✓ (origin)** |
| Proportionality (trivial questions stay fast) | **✓ fast lane** + eval 5 proves it (12.5k tokens vs 43–79k full protocol) | ✗ always full protocol | ✗ always full protocol | ✗ | ✗ |
| Baseline failure evidence (skill proven to change behavior) | **✓ 3-eval baseline scored 0/14; with the skill all 24/24 assertions pass across 5 evals; 46/46 cited links verified real** | ✗ | **✓ (origin)** DeepResearch Bench 35.2 vs 18.6 citations | ✗ | **✓ (origin)** TDD-for-skills |
| Human-in-the-loop checkpoints | ✗ (deliberate — phone chat has no agent runtime; the answer contract replaces it) | **✓ (origin)** | ✗ | n/a | ✗ |
| Deterministic script validation of outputs | ✗ (no runtime on target; the gate checklist replaces it) | **✓ (origin)** | ✗ | n/a | ✗ |
| Parallel sub-agent research | ✗ (phone apps have no agent runtime; sequential rounds replace it) | ✓ batches | **✓ (origin)** | n/a | ✗ |
| TDD build method itself | **✓ RED → GREEN, verbatim failure quotes preserved** | ✗ | ✗ | ✗ | **✓ (origin)** |

## Reading the table honestly

Three rows are wins for the competitors (human checkpoints, script validation,
parallel agents). All three require an agent runtime with filesystem and
process execution — Claude Code or a Python environment. On a phone chat app
those mechanics cannot exist, so this skill replaces each one with a
prompt-space equivalent that CAN exist there:

- human checkpoint → the Ask / Done-means block, which forces the same
  requirements-confirmation in one round trip instead of many;
- script validation → the pre-send gate checklist (7 boxes, every answer);
- parallel agents → 3+ sequential research rounds with distinct query
  recipes.

Everything else — the format discipline (Anthropic), the build method and
rationalization counters (Superpowers), the planner and evidence standard
(gpt-researcher), the routing and [uncertain] marking (Weizhena) — is present
and combined, then hardened with the two things none of the four have:
requirements extraction before researching, and a proportionality fast lane
that keeps trivial questions cheap. That last point matters most for daily
use: every "always deep research" skill ends up disabled by users within
weeks. This one turns itself off, by rule, when the question is trivial —
and eval 5 is the proof it actually does.
