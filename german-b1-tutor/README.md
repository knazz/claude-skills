# German B1 Tutor — a Claude skill

A personal German tutor that takes a learner from an (incomplete) A2 level to passing a **B1 exam** — Goethe, telc, DTZ or ÖSD — by a date they choose.

It talks to the learner **in their native language** and explains German through contrast with it, because most mistakes are transfer from L1.

## What it does

- **Setup + diagnostic.** Asks for native language, exam, date and hours per day; runs a 30-minute diagnostic and builds a week-by-week plan mapped onto the real calendar.
- **Lessons.** One rule, explained briefly with L1 contrasts, then graded practice: recognize → substitute → transform → talk about your own life.
- **Error-driven review.** Every recurring mistake goes into an error log and comes back after 1, 3, 7 and 14 days until it's gone.
- **Writing correction.** Exam-style scoring (task, coherence, vocabulary, grammar), annotated text, top-3 error patterns, minimal B1-level rewrite.
- **Speaking practice.** Conversation and exam role-plays (planning together, presenting a topic) with feedback after the flow, not during it.
- **Reading, listening, vocab.** B1 texts with exam-format tasks; checks on external listening; Anki-ready CSV word lists.
- **Interactive practice pages.** For drills, the tutor builds a small web page: type answers, get instant checks on closed tasks, open a hint or translation only when you need it (answers after a hint are reported as shaky), hear correct answers in German, then copy a one-click report back into the chat.
- **A persistent drill trainer.** For daily practice, the tutor can build one trainer that remembers every item: spaced repetition, "mastered" after 3 correct in a row, stable grammar topics shown less often, look-alike wrong options, sentence variants, words in context, verb forms and gender colours, and a path-to-B1 progress view. The design rules are in SKILL.md.
- **Mock exams** in the format of the chosen exam.
- **Memory between chats.** A compact status block (or a Google Drive doc, if connected) holds the plan, level estimates and error log.

![Practice page](../docs/practice-page-mobile.png)

## Example

> **Learner:** урок
>
> **Tutor:** Неделя 5, тема — предлоги с двумя падежами. План: 3 мин — повтор ошибок с Dativ, 20 мин — Wechselpräpositionen, 10 мин — описать свою квартиру.
>
> Правило в одной строке: **где? → Dativ, куда? → Akkusativ** — так же, как в русском «в городе» (предложный) и «в город» (винительный).
> *Ich bin **in der** Stadt* — я в городе. *Ich fahre **in die** Stadt* — я еду в город.
>
> Переведи: 1. Книга лежит на столе. 2. Я кладу книгу на стол. …

## Install

**Claude.ai / Claude desktop:** download [`dist/german-b1-tutor.zip`](../dist/german-b1-tutor.zip), then go to **Customize → Skills → + → Create skill → Upload a skill**.

**Claude Code:** copy the folder to `~/.claude/skills/german-b1-tutor/`.

Then start a chat with something like "I want to prepare for German B1" or "Хочу сдать немецкий B1".

Tip: run it inside a Claude Project and keep the status block in the project instructions, or connect Google Drive so it saves the status itself.

## Files

```
german-b1-tutor/
├── SKILL.md                     # tutor behavior, modes, session flow
├── references/
│   ├── curriculum.md            # 26-week A2→B1 template + how to fit it to a real calendar
│   ├── exam-formats.md          # Goethe / telc / DTZ / ÖSD structure, mock task rules
│   ├── writing-rubric.md        # scoring, error codes, correction format
│   └── l1-notes/
│       └── russian.md           # interference patterns for Russian speakers
└── assets/
    ├── status-template.md       # the between-chats memory block
    └── practice-app.html        # interactive drill page; the tutor fills in its JSON
```

## Adding your native language

Add `references/l1-notes/<language>.md` with the contrasts that matter: articles and gender, word order, case or preposition mismatches, verb government, false friends. Without a file, the tutor derives contrasts on its own — the notes just make them sharper. PRs welcome.

## Limitations

- It can't play audio. Listening practice is planned around external resources (DW, Easy German, official Modellsätze) and checked through summaries.
- Pronunciation can only be assessed in voice mode, and only roughly.
- The persistent trainer needs a place that keeps data between visits (e.g. a Claude artifact with storage).
- Exam formats change — always check the examiner's official site before registering.
