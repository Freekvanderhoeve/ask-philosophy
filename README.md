# Ask Philosophy

Ask Philosophy is a Next.js app that lets users ask a question and receive original answers through different philosophical perspectives.

It does **not** impersonate real philosophers or present generated text as authentic quotes. It uses broad philosophical themes and schools of thought as inspiration.

## Features

- Ask one question and compare multiple perspectives
- Built-in lenses: Absurdist, Existentialist, Stoic, Nietzschean, Pragmatist, Buddhist
- Tone selector: balanced, gentle, dark, practical, poetic
- Structured JSON output from the OpenAI API
- GitHub/Vercel-ready MVP

## Getting started

```bash
npm install
cp .env.example .env.local
npm run dev
```

Add your API key to `.env.local`:

```bash
OPENAI_API_KEY=sk-your-key-here
```

Open http://localhost:3000.

## Deploy

The easiest path is Vercel:

1. Push this project to GitHub
2. Import the repo in Vercel
3. Add `OPENAI_API_KEY` as an environment variable
4. Deploy

## Product positioning

> One question. Many minds.

Ask Philosophy generates original reflective answers inspired by philosophical traditions. It is not a substitute for professional advice, therapy, legal counsel, or crisis support.

## Next steps

- Add shareable quote cards
- Add saved questions and favorites
- Add account system
- Add RAG with your own licensed/public-domain summaries
- Add "compare all perspectives" mode
- Add multilingual UI
