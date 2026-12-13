# WonderTales 📖✨

An interactive AI bedtime storybook for kids. Pick a hero, draw your own art, explore animal sounds, and steer the story with choices while a narrator reads it aloud.

## Features

- 🪄 **3-tap story creation:** pick a hero, a world, and a mission
- 🌿 **Branching adventures:** 2-3 choices on every page, each with new text, illustrations, and vocabulary words
- 🧙 **Character customization:** name, outfit, hair, and personality carry through every story
- 🎨 **Drawing studios:** crayons, stickers, undo/redo, and PNG export, with drawings woven into the story
- 🐾 **Animal sounds:** 14 animals, plus a "Guess the Sound" game
- 🔊 **Read-aloud narration** with personalized voice styles
- 👑 **Free tier:** 2 custom stories, then a Magic Pass modal behind a parental math gate

## Tech Stack

- **Frontend:** React + TypeScript
- **Backend:** Express (`server.ts`) with `/api` routes for branching, characters, art acknowledgment, illustrations, and TTS
- **AI:** Gemini API (`gemini-3.8-flash`, `gemini-3-pro-image-preview`, `gemini-3.8-flash-tts`)

## Getting Started

You need [Node.js](https://nodejs.org/) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
npm install
echo "GEMINI_API_KEY=your_api_key_here" > .env.local
npm run dev
```

Never commit `.env.local` to GitHub.

## License

[MIT](LICENSE)
