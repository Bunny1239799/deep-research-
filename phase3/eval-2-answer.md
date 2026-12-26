**Ask:** Why does a `useEffect` fire twice in the built (production) app even though StrictMode was removed, when dev only fires once?
**Done means:** (1) Confirms from current React docs whether StrictMode can double-fire effects in production at all; (2) lists what actually causes a double effect run in production builds; (3) gives a concrete way to tell which cause applies to your app; (4) gives the fix for each cause; (5) is clear about what removing StrictMode actually did.

**Answer:** StrictMode can't be your culprit — its double-invocation of Effects is a development-only behavior and never runs in production builds [1][4][5]. So the production double-fire means your component is genuinely mounting twice or its dependencies change after mount in the built app — the most common causes are a component re-created during render (defined inside another component, or passed inline via `component={...}`/an HOC call), a changing `key`, your tree being rendered twice structurally, or an SSR hydration mismatch forcing React to regenerate the tree on the client.

**Evidence:**
- StrictMode is dev-only, so removing it can't fix production. The official docs list "components will re-run Effects an extra time" among "development-only behaviors" [1]. The React 18 change note (quoted in the canonical SO answer) says: "This only applies to development mode, production behavior is unchanged" [4]. Recent practitioner write-ups confirm the effect "will only run once in production" and that "the double run happens only in development builds" [5][6].
- So in production an effect runs exactly when: the component mounts, its dependencies change, or the component remounts [2]. Your double fire is one of those three:
  - **Component defined or created during render.** Defining a component inside another component, or passing a freshly-created type (`component={HOC(Wall)}`, inline wrappers) makes React see a *new component type* each render → it unmounts and remounts the child → the effect runs again. Documented in a 20-vote SO answer ("any component created with a HOC application during rendering will get remounted during React's reconciliation") [7] and in static-analysis rules that flag nested components for exactly this reason [8].
  - **Changing `key`.** React treats a new key as a different node and remounts it entirely [9].
  - **Tree rendered twice structurally.** A Next.js user with your exact symptom — "rendering twice in production, even with strict mode off" — found their page was wrapped in a `RootLayout` that `layout.tsx` already rendered, mounting everything twice [10].
  - **SSR hydration mismatch (production builds only — likely if you're on Next.js/Remix).** React's error text: "Hydration failed because the server rendered HTML didn't match the client. As a result this tree will be regenerated on the client" [3]. That client regeneration runs effects again. Triggers include `typeof window !== 'undefined'` render branches, `Date.now()`/locale formatting, invalid HTML nesting, and even browser extensions modifying the HTML before React loads [3][11].
  - **Dependencies that change once after mount** (e.g., an object/array prop re-created each render) — the React docs call changing data "the main reason your Effect will re-synchronize" [2].
- Why dev looked fine: the double-run in dev was masked once you removed StrictMode, but the *production-only* triggers (hydration, `process.env.NODE_ENV`/`import.meta.env.PROD` code paths, structural differences in the served build) only execute in the built app.
- **How to find yours:** add logs to the effect *and* its cleanup:
  ```js
  const mountId = useRef(Math.random().toFixed(3));
  useEffect(() => {
    console.log('effect setup', mountId.current);
    return () => console.log('cleanup', mountId.current);
  }, [/* deps */]);
  ```
  Setup → cleanup → setup means a remount or a dep change (log the deps themselves to separate the two; on a remount, all component state resets). Then check the console of the built app for hydration errors [3][11], and check for the structural causes above (inline/nested component definitions, keys, double-wrapped layouts). Also grep for `key={...}` with non-stable values and any component declared inside a parent's body.

**Community & dissent:**
- The most common community report of double mounting is indeed StrictMode (dev only) — an 83-vote SO answer traces it to CRA's `<React.StrictMode>` wrapper and, for Next.js, `reactStrictMode` in `next.config.js` [7]. That matches your dev experience, not your production one.
- Real users with production-only double mounting found structural causes: the Next.js RootLayout-nested-in-page case [10], and an older SSR boilerplate that did two initial renders by design [12].
- Dissent on "the fix": some answers recommend a `useRef` "has run" guard or disabling StrictMode to silence double effects [4]. The React team's position, echoed by recent write-ups, is the opposite — suppressing the double run hides missing cleanup, and effect code should be written to tolerate running twice (abort requests, remove listeners, clear timers) [5][6]. For your case the guard is a band-aid anyway, since the production double-run reflects a real double mount or real dep change.

**Confidence & gaps:**
- Well-verified: StrictMode double-invocation is dev-only [1][4][5][6]; production double-runs come from remounts or dep changes [2][7].
- Single-sourced: the hydration-mismatch → tree regeneration → visible double effect run is an inference from React's own error text [3] plus Next.js's docs [11]; whether it's *your* cause can only be confirmed by your production console logs.
- Not verified: which specific cause applies to your app — I can't see your code, framework, or React version (behavior described matches React 18/19; sources checked as of 2026-12-26). If you paste the component and its parent, the cause is usually identifiable in minutes.

**Sources:**
1. [React docs — StrictMode](https://react.dev/reference/react/StrictMode) — accessed 2026-12-26 (current docs, React 19.3)
2. [React docs — Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects) — accessed 2026-12-26
3. [React error #418 — Hydration failed](https://react.dev/errors/418) — accessed 2026-12-26
4. [Stack Overflow — Why useEffect running twice and how to handle it well in React](https://stackoverflow.com/questions/72238175/why-useeffect-running-twice-and-how-to-handle-it-well-in-react) — 2022-05-14
5. [Sentry Answers — React useEffect Running Twice](https://sentry.io/answers/react-useeffect-running-twice/) — 2026-09-03
6. [OpenReplay — Why Your useEffect Runs Twice](https://blog.openreplay.com/useeffect-runs-twice/) — 2026-10-04
7. [Stack Overflow — React Component Mounting Twice](https://stackoverflow.com/questions/49055172/react-component-mounting-twice) — 2018-03-01
8. [Datadog code security rule — jsx-react/no-nested-components](https://docs.datadoghq.com/security/code_security/static_analysis/static_analysis_rules/jsx-react/no-nested-components/) — accessed 2026-12-26
9. [Stack Overflow — Why does component remount every time it receives different keys](https://stackoverflow.com/questions/56448760/why-does-component-remounted-every-time-it-recieves-different-keys) — 2019-06-04
10. [Stack Overflow — My React component is rendering twice in production, even with strict mode off](https://stackoverflow.com/questions/78107909/my-react-component-is-rendering-twice-in-production-even-with-strict-mode-off) — 2024-03-05
11. [Next.js docs — react-hydration-error](https://nextjs.org/docs/messages/react-hydration-error) — accessed 2026-12-26
12. [GitHub — erikras/react-redux-universal-hot-example issue #429: componentDidMount called twice for initial load](https://github.com/erikras/react-redux-universal-hot-example/issues/429) — 2015-10-26
