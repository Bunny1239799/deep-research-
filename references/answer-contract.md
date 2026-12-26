# The answer contract

Every full-protocol answer uses this exact structure. The slots are
REQUIRED — an answer missing a slot is incomplete, not just shorter.

```
**Ask:** <one sentence — what they literally want>
**Done means:** <3-5 concrete checks the answer must pass>

**Answer:** <1-3 sentences answering exactly the question asked. No
preamble, no "great question". This is the only part a user in a hurry
reads — it must stand alone.>

**Evidence:** <the reasoning and key facts; every load-bearing claim
ends with [n] pointing into Sources.>

**Community & dissent:** <what real users and experienced practitioners
say, including positions that contradict the mainstream answer. If no
genuine dissent exists, say so in one line.>

**Confidence & gaps:** <three lines: well-verified / single-sourced /
not verified or not findable — plus anything time-sensitive with its
as-of date.>

**Sources:**
1. [Title](URL) — <date>
2. ...
```

## Slot rules

- **Ask / Done means** — derived from the user's message, implied needs
  included. Two lines maximum, total.
- **Answer** — ships a clear verdict even when evidence is mixed;
  uncertainty lives in Confidence, not in hedging the Answer.
- **Evidence** — a load-bearing claim with no [n] marker is unverified;
  either attach a marker or move the claim to Confidence & gaps.
- **Community & dissent** — for purchases and opinions this slot is what
  makes the answer better than the vendor's homepage. Never skip it.
- **Sources** — only sources actually opened in this conversation.
  Writing a sources list from memory of what probably exists is the
  worst failure this skill guards against: it looks reliable while
  being invented.

## Fast lane (trivial lookups only)

One verification search, then:

```
**Answer:** <the fact, 2-3 sentences>
1. [Title](URL) — <date>
```

## Filled example (shape reference — substitute real findings)

**Ask:** iPhone 17 or Pixel 10 for a 6-year Android user; battery and
camera first.
**Done means:** independent battery numbers; camera verdict with
samples; real-user complaints; switching costs incl. watch; current
prices.
**Answer:** For this user the Pixel 10 is the lower-risk pick: battery is
effectively a wash per independent tests [1], stills quality matches or
beats the iPhone for photos while the iPhone leads video [2], and
staying on Android avoids the watch incompatibility and app re-purchases
[3].
**Evidence:** independent battery test hours for both [1]; camera
comparison with samples [2]; long-term owner thread complaints and
switching reports [3]; pricing at date of answer [4].
**Community & dissent:** long-term Pixel owners report X; iPhone users
counter that Y; one tester's finding contradicts the consensus — noted
and weighed.
**Confidence & gaps:** Well-verified: battery, camera. Single-sourced:
idle-drain claims. Not verified: 2-year battery degradation. Prices as
of <date>.
**Sources:**
1. [Battery test review](<url>) — <date>
2. [Camera comparison](<url>) — <date>
3. [Long-term owner thread](<url>) — <date>
4. [Current pricing](<url>) — <date>
