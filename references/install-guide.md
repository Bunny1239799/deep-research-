# How to install this skill in each chat app

The goal is always the same: put the skill somewhere the model reads on EVERY
message, without re-pasting it. Whatever lives only in a file or a memory note
gets ignored half the time; whatever sits in the system prompt / custom
instructions is loaded every single turn.

## Claude (claude.ai and mobile app) — native, best option

- Settings → Capabilities → Skills → upload this skill folder (or create it
  inside Claude and paste SKILL.md). Claude loads it as a native skill with
  its reference modules.
- Also works: create a Project and paste `compact-prompt.md` into the
  Project's custom instructions.

## ChatGPT (chatgpt.com and mobile app)

- Settings → Personalization → Custom Instructions → paste
  `compact-prompt.md`.
- Free and Go accounts: 1,500-character limit (the compact version fits).
  Plus, Pro, Team, Enterprise: 5,000 characters — you can append the answer
  contract from `references/answer-contract.md` to the end.
- For heavier use: create a Project and paste the protocol into the
  Project's custom instructions — every chat inside inherits it.

## DeepSeek (official app)

- The DeepSeek app has no custom-instructions field, so persistence is not
  possible from the UI. Two workarounds:
  1. Start every new chat by pasting `compact-prompt.md` as the first
     message, then ask your real question. Keep one dedicated chat going
     instead of starting new ones, so the protocol stays in context.
  2. If you use the DeepSeek API or a third-party client that exposes a
     system prompt, paste the compact version there — that is the reliable,
     every-message placement.

## Kimi (Moonshot)

- Use Kimi+ (create your own assistant) or the system-prompt field if your
  app version exposes one, and paste the compact version.
- Otherwise use the same first-message workaround as DeepSeek.

## Cross-checking (recommended)

For important decisions, ask the same question to at least two different
models (the "LLM council" idea) and compare the Sources sections. If both
surface the same independent sources, confidence goes up; if their answers
conflict, you have found a contested question worth digging into.

## Maintenance

No protocol survives contact with real usage unchanged. After a week of
use, note where the model still answered lazily or skipped the format, and
patch the compact prompt with one extra sentence targeting that exact
failure — short and specific beats long and general.
