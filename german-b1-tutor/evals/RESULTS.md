# Test results

Each test case runs twice — with the skill and with plain Claude (no skill) — and is graded against the checks in its `graders/` folder.

**Round 2 (2026-11-22, clean run):** the skill copy had no access to the tests, and runs ignored any user memory.

| Test | With skill | Plain Claude |
|---|---|---|
| New learner, English L1 — setup, honest timeline, plan, diagnostic | 6/6 | 6/6 |
| Returning learner, Russian L1, week 10 — lesson with L1 contrasts | 6/6 | 4/6 |
| Spanish L1 — telc letter check | 9/9 | 8/9 |
| Ukrainian L1 — drill as an interactive practice page | 6/6 | 3/6 |
| **Total** | **27/27 (100 %)** | **21/27 (78 %)** |

What the skill adds, beyond the numbers:
- an exam-style score on writing (plain Claude gives none),
- explanations that name the trap in the learner's own language (e.g. *ждать кого* → *warten auf* + Akk),
- one consistent, tested practice-page format instead of a new hand-built page every time,
- honest timelines ("tight", not "very doable") and a status block that carries progress between chats.

Cost: about +20–30 s and +13k tokens per reply, from reading reference files.

The test-1 checks don't separate the two versions; reading the replies side by side does. A sharper check is on the to-do list.
