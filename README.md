# Orb

A calm, voice-first study companion for university students, built on Claude.

**Live app:** https://claude.ai/artifact/PYwNsjh11vTwJx3uUDKiyj (open while signed in to Claude)

## What it does

One-minute setup: your courses, weekly responsibilities and best study times. Then you talk to Orb and it acts:

- **Plan:** builds study blocks around your real week (lectures, work, church, commute).
- **Reminders:** an alarm card with sound and voice, plus snooze.
- **Focus:** Pomodoro sessions (25/5, a long break after four rounds) and an optional one-minute breathing exercise paced at six breaths a minute.
- **Quiz:** questions from a topic, or from your own lecture slides (PowerPoint, Word, PDF, text or images). Missed questions become flashcards.
- **Review:** flashcards scheduled with the SM-2 spaced-repetition algorithm.
- **Progress:** three daily study rings (focus minutes, cards reviewed, tasks done), a streak and a weekly friends competition.

## How it's built

Orb is a single HTML page with plain JavaScript, no framework, published as a Claude artifact.

- **Assistant:** Claude, called through the artifact runtime's `sample` API. Claude is given page tools (add task, add study block, make flashcards, start a quiz, start focus and more), so a spoken request changes your data directly.
- **Storage:** each student's data lives in a private per-user collection in the artifact database. A shared collection holds only weekly ring scores, for the leaderboard.
- **Spaced repetition:** SM-2 lives in its own small module (`SRS`), so it can be swapped for FSRS later.
- **Documents:** PowerPoint and Word files are unzipped and parsed in the browser, so only the extracted text is sent to Claude.
- **Orb:** drawn on a canvas; it breathes, pulses while listening and thinking, and rolls as you move the pointer over it. Replies are spoken with the runtime's text-to-speech.
- **Usage:** Orb runs on each student's own Claude plan.

## Run it

Orb uses Claude artifact capabilities (`sample`, `tts`, `dictation`, `db`, `user`), so its full features work when it is opened as a Claude artifact. Opened as a plain local file, planning, focus, flashcards and tasks still work on that device, without the assistant.
