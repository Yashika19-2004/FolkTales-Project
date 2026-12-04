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
| Speech-to-text | Web Speech API (`webkitSpeechRecognition`) |
| Language detection | franc-min |
| Styling | CSS |

> **Note:** stories are currently stored in the browser session and are lost on refresh. Saving them to a database is the next step (see Roadmap).

## Getting Started

**Prerequisites:** Node.js and npm

```bash
git clone https://github.com/Yashika19-2004/FolkTales-Project.git
cd FolkTales-Project/client
npm install
npm start
```

Open http://localhost:3000. Voice input works best in **Chrome** or **Edge**.

## Project Structure

```
FolkTales-Project/
└── client/
    ├── public/
    └── src/
        ├── App.js
        └── components/
            ├── SubmitStory.js   # form, voice input, language check
            └── StoryList.js     # list of submitted stories
```

## Roadmap

- [ ] Node.js + Express backend with MongoDB to save stories
- [ ] Search and filter by category and language
- [ ] Text-to-speech playback for low-literacy users
- [ ] Automatic category suggestions using NLP
- [ ] Telugu → English translation
- [ ] Regional map of collected stories

## Team

| Name | Role | Swecha Profile |
|---|---|---|
| Yashika Bagam | Project Lead & Developer | [@Yashika](https://code.swecha.org/Yashika) |
| Sushma | UI/UX Design | [@sushma16](https://code.swecha.org/sushma16) |
| Nishitha | Voice/AI Integration | [@Nishitha04](https://code.swecha.org/Nishitha04) |
| Asma | Content Curator & Community Outreach | [@mohdasma](https://code.swecha.org/mohdasma) |
| Shaheen | Documentation & Deployment | [@Shaheen](https://code.swecha.org/Shaheen) |

## Acknowledgements

- Swecha Summer of AI 2025
- Contributors from rural communities who shared their stories

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

<div align="center">

**"Every village has a voice. Every proverb holds wisdom. Every tale deserves to live on."**

</div>
