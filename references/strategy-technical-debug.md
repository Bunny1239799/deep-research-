# Strategy: bugs, errors, "why does X happen?"

## Source priority

1. Official documentation for the exact tool/version — check whether the
   behavior is documented, not folklore.
2. GitHub issues on the project repo: exact error text in quotes; open AND
   closed issues; maintainer replies outrank random comments.
3. Stack Overflow / Stack Exchange: high-vote answers with recent activity
   (old accepted answers go stale between major versions).
4. Changelogs / release notes between the versions where behavior changed.
5. Writeups by maintainers or engineers who hit and fixed the same thing.

## Query patterns

- `"<exact error message>"` in quotes
- `"<error>" <library> <version>`
- `site:github.com <repo> "<error>"`
- `site:stackoverflow.com <error> <library>`
- `<library> <behavior> changelog <version>`
- `<error> site:news.ycombinator.com`

## Pitfalls

- Folklore explanations that predate a fix ("that's just how it is" answers
  from years ago on a current version). Date-check every answer against
  the user's version.
- XY problem: the user's framing may be wrong (e.g. blaming StrictMode for a
  production-only symptom). Verify the root-cause category in current docs
  before confirming their theory.
- Development-only behaviors claimed to explain production symptoms:
  check which behaviors are documented as dev-only in the current docs.

## Example (from this skill's own baseline testing)

Question: "useEffect fires twice in production, removed StrictMode."
Correct sub-questions: is StrictMode double-invocation documented as
dev-only in current React docs? Which GitHub issues cover production
double-fires (changing keys, nested component definitions, duplicate
bundle loads)? Which causes have cleanup logs between runs?
Baseline failure: answered entirely from memory with zero links, after one
failed search attempt was treated as "no network".
