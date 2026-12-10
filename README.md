# Claude Skills

**Ready-to-install skills for Claude, built for real use and tested against plain Claude.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Tested: 27/27 checks](https://img.shields.io/badge/tested-27%2F27%20checks-2ea44f)
![Works in Claude.ai and Claude Code](https://img.shields.io/badge/works%20in-Claude.ai%20%7C%20Claude%20Code-8A63D2)

---

## 🇩🇪 German B1 Tutor

> A personal German tutor that takes you from A2 to a **passed B1 exam** (Goethe, telc, DTZ, ÖSD) and explains everything **in your native language**.

Most German apps teach everyone the same way. This tutor builds a plan around your exam date and the time you actually have. It explains grammar through contrasts with *your* language: for a Russian speaker that's *ждать кого* → *warten **auf*** + Akk, for a Spanish speaker it's "the verb jumps to the end after *weil*, unlike after *porque*". And it keeps bringing your own mistakes back until they're gone.

<p align="center">
  <img src="docs/practice-page.png" width="640" alt="Interactive practice page built by the tutor: instant checks, hints, and a one-click report back to the tutor">
</p>

### What it does

| | |
|---|---|
| 🗓️ **Plan to your exam date** | Asks your exam, date and hours per day, then maps a 4-phase plan onto the real calendar. It tells you honestly if the timeline is tight. |
| 🧠 **Teaches in your language** | Explanations and feedback in your native language, with built-in notes for Russian and Spanish speakers (more welcome). |
| 🔁 **Learns from your mistakes** | An error log with spaced review: 1 → 3 → 7 → 14 days, until the error disappears. |
| ✍️ **Checks your writing like an examiner** | Score against the 60 % pass mark, annotated text, error codes, your top-3 patterns and a minimal B1 rewrite. |
| 📱 **Interactive practice pages** | For drills it builds a small web app: type answers, get instant checks, hidden hints and translations, German audio, then send a one-click report back to the tutor. |
| 🏋️ **A daily drill trainer** | For learners who drill every day, it builds a persistent trainer: spaced repetition, look-alike wrong answers, sentence variants, words in context, and progress toward B1. |
| 🗣️ **Speaking, reading, listening, Anki** | Exam role-plays, B1 reading texts, check-ins on external listening, and Anki-ready word lists. |
| 💾 **Remembers progress between chats** | A compact status block, or a Google Drive doc if you have it connected. |

### Install (2 minutes)

**Claude.ai / Claude desktop app**
1. Download [`dist/german-b1-tutor.zip`](dist/german-b1-tutor.zip).
2. Go to **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**, and pick the zip.
3. Start a chat: *"I want to pass German B1 in June"*, or in your own language: *«Хочу сдать немецкий B1»*, *"Quiero aprobar el B1 de alemán"*.

**Claude Code**
```bash
git clone https://github.com/knazz/claude-skills
cp -r claude-skills/german-b1-tutor ~/.claude/skills/
```

> 💡 Tip: use it inside a Claude Project and keep the status block in the project instructions, so every chat picks up where you left off.

### Does it actually help? Tested.

Four realistic learner messages, each answered once **with the skill** and once by **plain Claude**, graded against concrete checks ([details](german-b1-tutor/evals/RESULTS.md)):

| Scenario | With skill | Plain Claude |
|---|:-:|:-:|
| New learner (English): setup, honest timeline, plan | 6/6 | 6/6 |
| Russian speaker, week 10: lesson with native-language contrasts | 6/6 | 4/6 |
| Spanish speaker: telc letter check | 9/9 | 8/9 |
| Ukrainian speaker: drill as an interactive practice page | 6/6 | 3/6 |
| **Total** | **100 %** | **78 %** |

Without the skill, Claude gives no exam score on writing and frames grammar as "like in your language" instead of naming the trap. It also hand-builds a different practice page every time.

### Example

> **You:** урок
>
> **Tutor:** Неделя 10, идём по плану. Тема: глаголы с предлогами. Главная ловушка: *ждать **кого*** (без предлога) → *ich warte **auf** dich* (Akk)…
> **Aufwärmen:** 1. Ich fahre jeden Tag mit ___ (die U-Bahn) zur Arbeit. …

---

## Contributing

The easiest way to help is to **add notes for your native language**: `german-b1-tutor/references/l1-notes/<language>.md`. List the articles, word order, case and preposition mismatches and false friends that trip up speakers of your language. Use [`russian.md`](german-b1-tutor/references/l1-notes/russian.md) as a model. PRs and issues are welcome.

## About

Built by [@knazz](https://github.com/knazz), a Berlin-based developer building Claude-powered software, who is himself on the way to B1. Every skill here started as something I use daily and was then generalized and tested for everyone.

⭐ If this helps you, a star helps others find it.

## License

[MIT](LICENSE)
