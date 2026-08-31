# Fit My Day

AI-powered workout planner for YouTube home workouts. Four inputs — time, body part, workout style, energy — and you get a 1–3 video Stack in under 3 seconds.

**Live app:** [fitmyday.netlify.app](https://fitmyday.netlify.app)

## Tech Stack

- **Frontend:** Vite + React + TypeScript + Tailwind CSS
- **Backend:** Python + FastAPI + SQLAlchemy
- **Database:** Supabase PostgreSQL
- **Hosting:** Netlify (frontend) + Railway (backend) + Supabase (DB + Auth)

## Architecture

Selection is handled by a deterministic rule engine (hard filter → score → bin-pack → validate) — no LLM on the request path. LLMs are only used upstream (video tagging) or downstream (explaining selections) as scheduled background jobs.

## Repo

→ [fitmydayteam/fit-my-day](https://github.com/fitmydayteam/fit-my-day)
