# AgentDeck

A React 19 + Vite workspace for chatting with Google Gemini: reusable prompts and profiles, chat sessions, document and image analysis, optional web search / maps grounding.

## Setup

Requires Node.js 20+.

```
npm install
cp .env.example .env.local   # set GEMINI_API_KEY
npm run dev                  # http://localhost:3000
```

## Scripts

- `npm run dev` start the dev server
- `npm run build` production build
- `npx tsc --noEmit` type check

## Security note

`vite.config.ts` injects `GEMINI_API_KEY` into the client bundle, so any build you deploy exposes the key. Use a restricted key or put a server-side proxy in front of Gemini before deploying publicly.

## License

MIT, see LICENSE.
