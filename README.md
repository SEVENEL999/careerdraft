# CareerDraft

CareerDraft helps students and small businesses create CVs, reports, business plans and posters with AI.

* Website: TanStack Start + React + Tailwind (this repository)
* Database, login and file storage: Supabase
* AI: **CareerDraft AI** - `src/ai` (provider-independent: Gemini free tier by default, Claude / OpenAI-compatible optional)
* Background jobs: Supabase Edge Function `supabase/functions/ai-worker`

**Start here: [docs/START_HERE.md](docs/START_HERE.md)** (step-by-step, no coding knowledge needed)
Technical audit and architecture: [docs/AUDIT_AND_ARCHITECTURE.md](docs/AUDIT_AND_ARCHITECTURE.md)

## Commands
```
npm install
npm run dev          # local site
npm run build        # production build
npm test             # 33 automated tests of the AI engine (no network or key needed)
npm run sync:worker  # copy src/ai into the edge function after changing the engine
```
