# FolkTales – Local Stories, Proverbs & Mythology Collector

> *Preserving India's cultural wisdom, one tale, one proverb, one myth at a time.*

FolkTales is a React web app for collecting Indian **folk tales**, **proverbs** and **mythological stories** in **Telugu or English**. Users can type a story or **speak it**: the app transcribes their voice in the browser and checks that it matches the language they chose. This helps elderly and rural contributors who find typing difficult.

Built as part of **Swecha Summer of AI 2025**.

---

## Our Mission

To help protect India's oral traditions by giving villagers, students and researchers a simple way to record and share local stories in their own language.

## Features

- **Voice input in Telugu and English.** Uses the browser's Web Speech API (`te-IN` / `en-IN`), with an auto-stop after 8 seconds and a "Listening…" indicator.
- **Language check.** Uses [`franc-min`](https://github.com/wooorm/franc) to detect the spoken language and warns the user if it doesn't match the language they selected.
- **Story submission form.** Captures name, language, category (Folk Story / Proverb / Mythological Tale) and the story text, with required-field validation.
- **Story list.** Displays submitted stories with their category and language.

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 19 (Create React App) |
| Speech-to-text |
