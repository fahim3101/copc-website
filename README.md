# COPC Website

Official website for the BUP Computer Programming Club (COPC), with a
3D animated hero (`three-hero.js`) and an AI assistant powered by Groq
(`api/chat.js`).

## Run locally

```bash
cp .env.example .env   # then set GROQ_API_KEY
npm install
npm run dev            # http://localhost:3000
```

Without a Groq key the static site still runs; the AI assistant
endpoint (`POST /api/chat`) will report the missing key.

## Production

Deployed on Vercel (`vercel.json`). Set `GROQ_API_KEY` in the Vercel
project environment variables — never commit a real key.
