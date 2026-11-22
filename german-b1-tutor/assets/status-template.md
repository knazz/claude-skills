# Status template

The status is the only memory between chats. Keep it compact (~60 lines max), accurate and human-readable. Dates in YYYY-MM-DD.

Write the field labels in English (so the block stays parseable) and the free-text content in the learner's language if they prefer.

```
#GERMAN-B1-STATUS v1
Updated: 2026-01-12 | Week 1 of 26 | Phase 0 — Diagnostic
Learner L1: Russian (also: English B2) | Hours/day: 2
Goal: B1 | Exam: not chosen (decide by 2026-03-22) | Exam date: ~2026-07-15
Start date: 2026-01-12 | Pace: on plan / N days behind / N days ahead

## Level (AI estimate)
Reading: A2 | Listening: A2- | Writing: A2- | Speaking: A2- | Grammar: A2-
Last mock: — (module, date, %)

## Plan (week → dates)
Phase 1: weeks 2–7 = 2026-01-19 … 2026-03-01
Phase 2: weeks 8–19 = …
Phase 3: weeks 20–26 = …
Current topic: …
Next: …
Solid: …
Shaky: …

## Error log (topic | example | times | next review)
- Dative after mit | *mit meine Freundin* → *mit meiner Freundin* | 3 | 2026-01-14
- V2 after adverbial | *Morgen ich gehe* → *Morgen gehe ich* | 2 | 2026-01-13

## This week
Sessions: 0 | Listening: 0 min | New Anki words: 0 | Writing tasks: 0 (avg —)

## Homework
- …

## Notes about the learner
(pace and feedback preferences, what motivates, what doesn't work, conversation topics)
```

## Error-log update rules
- New error → review in 1 day.
- Correct on review → next interval: 3 → 7 → 14 days. After a success at the 14-day interval, remove from the log and add the topic to "Solid".
- Wrong again → increase "times", review in 1 day.
- Keep at most ~15 active entries; merge similar ones if there are more.
