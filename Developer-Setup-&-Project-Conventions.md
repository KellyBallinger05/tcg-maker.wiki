_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Runtime(s): Node.js (LTS recommended)
- Package manager(s): npm
- Database(s): Supabase (Postgres)
- Tooling (Docker/Make/etc.): Git, Supabase account

## Clone and setup
```bash
git clone https://github.com/KellyBallinger05/tcg-maker
cd tcg-maker/web
npm install
```

## Environment variables
- NEXT_PUBLIC_SUPABASE_URL = Supabase project URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY = Supabase anon public API key
- (optional) SUPABASE_SERVICE_ROLE_KEY = Server-only key (server-only if we ever need it)

## Run locally
```bash
# start deps
TBD

# run app
npm run dev
```

## Repo layout (conventions)
- All application code lives under web/
- Static assets (including prototype data) live under web/public
- Shared docs (if any) may live in top-level or in a docs/ folder later


## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.

