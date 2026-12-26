# Research log — Eval 2 (Task 3-b, Phase 3)

User question: "why does my react useEffect fire twice even though I removed StrictMode? it only happens in the built app not dev"

## (a) Search queries executed, in order

All via `z-ai function -n web_search -a '{"query":"...","num":10}'`.

| # | Query | Result |
|---|---|---|
| 1 | `useEffect fires twice in production build without StrictMode React` | OK — 10 results (SO 72238175, Sentry, OpenReplay, Reddit r/reactjs 1epir3s, etc.) |
| 2 | `site:stackoverflow.com useEffect runs twice production React 18 not StrictMode` | OK — 10 results |
| 3 | `site:github.com/facebook/react issue useEffect fires twice in production` | **FAILED — HTTP 429 rate limit** (run in parallel with #2). Followed fallback chain: rephrased and re-ran later as #8. |
| 4 | `React component remounts in production effect runs twice nested component definition key change` | OK — surfaced react.dev lifecycle-of-reactive-effects, SO 56448760, Datadog/eslint-react nested-component rules |
| 5 | `useEffect fires twice in production but not development React GitHub issue` | OK — surfaced react/react #24502, #24455, Vercel next.js #57688 |
| 6 | `site:reddit.com useEffect called twice not in strict mode production build` | OK — snippets from r/reactjs 1epir3s ("Strict mode doesn't run effects twice when not in dev mode"), r/nextjs 18lvr6c |
| 7 | `React effect runs twice component mounted twice check cleanup log unmount remount debug` | OK — mostly StrictMode-dev content; confirmed the space is dominated by dev-only explanations |
| 8 | `github facebook/react issue effect fires twice in production build not development remount` | OK (this is the rephrase/retry of failed #3) — surfaced facebook/react #25734, react/react #12856, #20938 |
| 9 | `React component mounts twice in production build app rendered twice createRoot script loaded twice` | OK — surfaced SO 49055172 (mounting twice), SO 63496568, erikras GitHub #429 |
| 10 | `React defining component inside component remounts effect runs again nested components bad practice` | OK — eslint-react.xyz rule, Datadog rule, levelup article |
| 11 | `React 18 hydration mismatch causes full client re-render remount effects run twice production` | OK — surfaced react.dev error pages, **SO 78107909 (exact user scenario: rendering twice in production with strict mode off)**, nextjs.org hydration docs |
| 12 | `react.dev recoverable error hydration failed client render again mismatch` | OK — react.dev error text "the entire root will switch to client rendering" |
| 13 | `React app mounted twice bundle loaded twice two roots duplicate script tag production` | OK — confirmed SO 49055172 as the canonical double-mount thread |

Total: **13 queries executed** (12 successful, 1 rate-limited then retried with rephrasing per the skill's fallback chain).

## (b) Pages actually opened (fetched), and what was extracted

Note on method: there is no WebFetch tool in this environment; pages were opened with `curl` in Bash. Stack Overflow HTML pages are Cloudflare-blocked for curl, so SO questions/answers were opened via the official Stack Exchange API (`api.stackexchange.com`) — same source, different access method (this is the skill's step-2 fallback "switch method"). Reddit pages were blocked by network policy (see deviations).

1. **https://react.dev/reference/react/StrictMode** (curl) — Extracted: "Strict Mode enables the following development-only behaviors: ... Your components will re-run Effects an extra time to find bugs caused by missing Effect cleanup." Confirms double-invoke is dev-only. Also: no way to opt out inside a wrapped tree.
2. **https://react.dev/learn/lifecycle-of-reactive-effects** (curl) — Extracted: "In development, React always remounts each component once ... React starts and stops your Effect one extra time in development." And: "The main reason your Effect will re-synchronize in practice is if some data it uses has changed." (i.e., prod effect re-runs = dep change or remount.)
3. **https://react.dev/errors/418** (curl) — Extracted error text: "Hydration failed because the server rendered HTML didn't match the client. As a result this tree will be regenerated on the client." Lists causes: `typeof window` branches, `Date.now()`/`Math.random()`, locale date formatting, invalid HTML nesting, browser extensions.
4. **https://api.stackexchange.com/2.3/questions/72238175/answers** (SO 72238175, via Stack Exchange API) — Extracted from accepted answer (285 score): React 18 StrictMode remount check quote — "This only applies to development mode, production behavior is unchanged." Also the 44-score dissenting answer recommending a `useRef` "effectRan" guard (used for Community & dissent).
5. **https://api.stackexchange.com/2.3/questions/75016412** + `/answers` (SO 75016412 "Does useEffect run twice in production?", via API) — Extracted: answer confirms StrictMode is "a development mode only feature"; next.config.js `reactStrictMode` for Next.js.
6. **https://sentry.io/answers/react-useeffect-running-twice/** (curl) — Extracted (Shivan M., Sep 3, 2026): StrictMode mounts/unmounts/remounts in development; "In most cases, it should be fine to leave your code as-is, since the useEffect will only run once in production"; recommends refactoring rather than suppressing.
7. **https://blog.openreplay.com/useeffect-runs-twice/** (curl) — Extracted (Oct 4, 2026): "The double run happens only in development builds. In production, an effect runs once when the component mounts and again only when its dependencies change or the component remounts." Also: Vite React template wraps in StrictMode; Next.js App Router enables it by default since 13.5.1; "Removing StrictMode or adding a useRef 'has run' guard hides missing cleanup without fixing it."
8. **https://github.com/erikras/react-redux-universal-hot-example/issues/429** (curl, HTML after GitHub API rate-limited) — Extracted: historical double `componentDidMount` on initial load; maintainer/collaborator resolution: "It's just because we do 2 initial renders in dev mode ... Doesn't affect production." (Used as historical example of framework-level double render, and as an attempted-cause that is dev-only.)
9. **https://api.stackexchange.com/2.3/questions/49055172** + `/answers` (SO 49055172 "React Component Mounting Twice", via API) — Extracted: 83-vote answer (StrictMode in CRA / reactStrictMode in Next.js) AND 20-vote answer documenting the real-remount cause: inline HOC in `component={...}` "will cause the previous component to unmount and the new one to mount"; "any component that is created with a HOC application during rendering will get remounted during React's reconciliation." Also the `render` prop fix.
10. **https://docs.datadoghq.com/security/code_security/static_analysis/static_analysis_rules/jsx-react/no-nested-components/** (curl `--compressed`; first fetch without decompression, second attempt OK) — Extracted: "the nested component is re-created every time the parent component renders," with non-compliant/compliant code examples.
11. **https://api.stackexchange.com/2.3/questions/56448760/answers** (SO 56448760, via API) — Extracted: changing `key` = new node → full remount ("The same as replacing it entirely with another type").
12. **https://api.stackexchange.com/2.3/questions/78107909** + `/answers` (SO 78107909 "My React component is rendering twice in production, even with strict mode off", via API; asked 2024-03-05) — Extracted: exact user scenario; self-resolved — page was wrapped in `RootLayout` while `layout.tsx` already rendered it → everything rendered twice in production. Direct evidence for the structural double-render cause.
13. **https://nextjs.org/docs/messages/react-hydration-error** (curl) — Extracted: hydration error causes (invalid HTML nesting, `typeof window !== 'undefined'`, browser-only APIs, `Date()`, browser extensions, Cloudflare Auto Minify) and fixes (Suspense/client-specific rendering etc.).
14. **https://eslint-react.xyz/docs/rules/no-nested-component-definitions** — **BLOCKED by Cloudflare JS challenge.** Fallback: used the Datadog rule page (#10) for the same claim (nested components re-created each render) — claim verified via an actually-opened source.
15. **https://old.reddit.com/r/react/comments/vgiisj/react_app_mounting_twice/.json** — **BLOCKED by Reddit network policy** ("whoa there, pardner"). Fallback: `site:reddit.com` search (#6) captured the key snippet ("Strict mode doesn't run effects twice when not in dev mode") but since the page itself was never opened, Reddit is NOT cited in the answer's Sources list, per the contract ("only sources actually opened").

## (c) Reference modules read (via Read tool)

1. `/home/z/my-project/skills/deep-research/SKILL.md` — full file
2. `/home/z/my-project/skills/deep-research/references/strategy-technical-debug.md` — routed per section 3 (bug / "why does X happen"); its example literally covers this question ("useEffect fires twice in production, removed StrictMode") and prescribed the sub-questions used
3. `/home/z/my-project/skills/deep-research/references/answer-contract.md` — required structure for the final answer

## Requirements / sub-questions (per skill sections 1-2)

- Ask: why does the effect double-fire in the built app though StrictMode was removed and dev runs once.
- Done means: (1) StrictMode's prod behavior confirmed from current docs; (2) actual causes of production double-runs; (3) a way to tell which cause applies; (4) fixes per cause; (5) what removing StrictMode actually did.
- Sub-questions (from the debug module's guidance, avoiding the user's framing): Is StrictMode double-invocation documented as dev-only in current React docs? What real causes produce production double effect runs (remounts: nested/inline component definitions, key changes, double-wrapped layouts, double initial render; dep changes; hydration mismatch)? Which community reports match "prod-only, StrictMode off"? What's the dissent on the fix (guards/suppression vs. cleanup)?

## Research rounds

- Round 1 (queries 1-2, pages 1, 4): confirmed StrictMode double-invoke is dev-only — i.e., the user's theory (StrictMode) cannot explain a production symptom. Gap: what DOES cause prod double-runs?
- Round 2 (queries 4-10, pages 5-11): attacked the gap — found the real-remount causes (nested/inline component definitions, HOC-in-`component` prop, key changes), the structural double-render case (SO 78107909, exact user scenario), historical framework double-render (GitHub #429, dev-only).
- Round 3 (queries 11-13, pages 3, 13): verified the prod-only asymmetry explanation (hydration mismatch → tree regenerated on client) and hunted counter-evidence; confirmed no source claims StrictMode double-invokes in production; gathered the dissent position (useRef guards / disable StrictMode vs. proper cleanup).

Saturation: round 3 added the hydration cause and the dissent; a final check (query 13) returned already-known threads. Stopped after round 3 with all load-bearing claims sourced.

## Verification summary

- StrictMode dev-only double-invoke: 4+ independent sources actually opened [react.dev StrictMode; SO 72238175; Sentry; OpenReplay].
- Remount causes (inline/nested definitions, key change): SO 49055172 + SO 56448760 + Datadog rule (independent of each other).
- Structural double-render: single case report (SO 78107909) — presented as a documented instance, not a universal cause.
- Hydration → client regeneration: react.dev error #418 + Next.js docs (docs agree; no dissent found).
- Conflicts: "suppress the double run" (ref guard, disable StrictMode — SO 72238175 answer 2, 44 votes) vs. "fix cleanup / tolerate double runs" (React docs via Sentry/OpenReplay) — both reported in Community & dissent, not averaged.

## (d) Deviations from the skill, and why

1. **No WebFetch tool exists in this environment** (the task brief mentioned one; the tool list has only Bash/Read/etc.). Deviation: pages were opened with `curl` in Bash (including `--compressed` after one page arrived gzip-garbled). Same effect — pages were actually opened.
2. **Stack Overflow HTML blocked by Cloudflare** (5,362-byte challenge page). Fallback per skill section 4: switched method to the official Stack Exchange API for SO questions/answers. Counted as "opened"; noted per-source in this log.
3. **Reddit blocked by network policy** (old.reddit.com/.json → "whoa there, pardner"). Fallback: `site:reddit.com` web_search (query 6) captured snippets, but since no Reddit page was ever opened, Reddit is excluded from the answer's Sources list (contract: "only sources actually opened"). Reddit's position is represented indirectly via the SO/Sentry/OpenReplay community content that was opened.
4. **GitHub REST API rate-limited** (unauthenticated). Fallback: fetched the issue's HTML page directly from github.com — succeeded.
5. **One web_search call failed with HTTP 429** (query 3, run in parallel). Fallback chain followed: rephrased and re-ran as query 8 — succeeded.
6. **eslind-react.xyz blocked by Cloudflare JS challenge.** Fallback: verified the identical claim (nested components re-created per parent render) on the Datadog rule page, which opened fine.
7. Queries were run mostly sequentially (not batched) after the 429, to avoid rate-limiting — minor process deviation, no effect on coverage.
