# Strategy: current events, prices, releases, "latest"

## Source priority

1. Primary / official announcements: the company's own release notes,
   changelogs, official statements.
2. Two or more independent outlets for any contested or developing story.
3. On-the-record participants — posts by the actual people involved.
4. Community reaction (Hacker News, Reddit) to surface what official
   coverage misses — labeled as community reaction, not fact.

## Query patterns

- `<topic>` with a recency filter (past week / past month)
- `<company> announcement <date range>`
- `<topic> site:news.ycombinator.com`
- `<topic> confirmed` and `<topic> rumor` — run both; keep them separate
  in the answer.

## Pitfalls

- Your training cutoff is a wall, not a blur: anything after it is
  unknown to you, not "probably unchanged". Prices, versions, laws, and
  product lineups change without your knowledge — check first, then
  answer.
- Rumor roundups presented as confirmed news: label every claim as
  confirmed / reported / rumored.
- Aggregator articles republishing one original report: trace the chain
  to the original — it is the only real source.

## Example

Question: "What does X cost now, and is the new one out?"
Correct: official pricing page (fetched, dated), official release notes
or announcement post, one independent news confirmation if contested.
Failure shape: answering with remembered prices — a number can be from
years before the question was asked.
