# OquAI

OquAI is a local-first AI study companion for turning lecture materials into simple explanations, summaries, glossaries, flashcards, quizzes and oral exam practice. It supports Kazakh, Russian and English, with a responsive light/dark interface.

## Requirements

- Node.js 20 or later
- A free Google Gemini API key for AI features

## Get a free Gemini key

1. Open [Google AI Studio](https://aistudio.google.com/app/apikey) and sign in with a Google account.
2. Select **Create API key** and choose a Google Cloud project, or create one.
3. Copy the key. Treat it like a password. Never commit it to source control.

Free-tier limits and available models can change. If the configured model is unavailable to your key, set `GEMINI_MODEL` to a model enabled in AI Studio.

## Run locally

```bash
npm install
```

Copy `.env.example` to `.env`, then fill in the server settings:

```env
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.0-flash
PORT=8787
```

Run the API and Vite dev server in two terminals:

```bash
npm run server
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`). The API key stays in the server environment. The Settings field for an optional personal key is intended for a key the user knowingly supplies; that value is sent directly to the OquAI server endpoint for that request.

## Deploy to Vercel for free

1. Push this folder to a GitHub repository.
2. Import the repository at [Vercel](https://vercel.com/new). Vercel detects Vite automatically; use the default build command `npm run build` and output directory `dist`.
3. In the Vercel project settings, add `GEMINI_API_KEY` and `GEMINI_MODEL` under **Settings → Environment Variables**. Set them for Production and Preview as needed.
4. Deploy. The `api/ai.ts` serverless function proxies streaming Gemini responses, validates request size and applies an in-memory per-IP rate limit.

The Vercel rate limit is best-effort per warm function instance. For higher traffic, replace it with a shared store when adding a hosted backend. Browser storage remains local to each device and is not synced between devices.

## Materials, privacy and limits

- Supported uploads: PDF, DOCX, PPTX, TXT and Markdown. PDF/DOCX/PPTX text extraction runs in the browser.
- Each file is limited to 40 MB; extracted text is capped at 500,000 characters.
- Scanned image-only PDFs need OCR, which this version does not include. It gives a clear error so the student can use a text PDF or paste extracted text.
- Lectures, flashcards and quiz scores are stored in IndexedDB. Removing a lecture also removes its cards and scores.
- AI prompts send only the relevant chat excerpts, or the selected lecture text for a study generation, to the configured Gemini API. Do not upload material you are not allowed to share with an AI service.
- Progress data stays on this browser. Clearing site data removes it.

## Project structure

```text
api/ai.ts                 Vercel Gemini streaming proxy
server/index.ts           Local Express Gemini proxy
src/App.tsx               Landing page and study application
src/lib/ai.ts             Streaming client
src/lib/db.ts             IndexedDB persistence
src/lib/extract.ts        Browser file extraction
src/lib/retrieval.ts      Keyword retrieval for lecture chat
src/store.ts              Zustand app state and preferences
src/styles.css            Responsive light/dark design system
src/types.ts              Shared TypeScript types
```

## Next improvements

1. Add optional accounts and encrypted sync with Supabase.
2. Add OCR for scanned notes and image-only PDFs.
3. Add real streak calculations and a weekly activity calendar.
4. Add editable flashcards and better quiz question review.
5. Add multilingual UI copy for every study control and accessibility audits with assistive technologies.
