_Owner: Kelly Ballinger | Last updated: 2026-01-10 | Status: Draft_

# Deployment Guide

## Purpose
This guide documents how the web app is deployed, including environments, required configuration, environment variables, and a repeatable deployment process. The current plan is a Next.js frontend deployed to Vercel with Supabase providing authentication and the Postgres database.

## Environments
### Dev: 
* Goal: Local development on each member's machine
* Runs: next.js on a local level, connects to our supabase project which is shared
* Typical url: localhost:3000

### Staging:
* Goal: a shared pre production environment for team QA before merging and release of alpha
* Runs: vercel preview deployments or a dedicated staging vercel project can work here
* Typical url: would be a vercel url (still TBD)

### Prod:
* Goal: stable release environment used for grading demos
* Runs: a vercel deployment from our main branch, connection to the supabase project
* Typical url: will be a vercel production domain

## Provisioning

### Create Supabase project

At minimum, provision:

* Supabase (Prod) project

Optionally:

* Supabase (Dev/Staging) project for safer testing

In Supabase:

* Enable Auth (email magic link)

* Create required tables (e.g., games, cards)

* Enable Row Level Security (RLS) on user-owned tables

* Add policies to enforce ownership and prevent cross-user access

### Create Vercel project

* Connect Vercel to the GitHub repo

* Configure build settings for Next.js

* Add environment variables in Vercel for the target environment

### Access control

* Limit who can edit Vercel and Supabase environment variables

* Ensure secrets are never committed to git

## Configuration

### Required 

* NEXT_PUBLIC_SUPABASE_URL

* NEXT_PUBLIC_SUPABASE_ANON_KEY

### Optional / server-only

* SUPABASE_SERVICE_ROLE_KEY (server-only)

* NEXT_PUBLIC_SITE_URL (redirect)

### Where to set them

* Local dev: .env.local (not committed)

* Vercel: Project Settings -> env variables

* Set values separately for Development, Preview, and Production as needed

### Secrets

* Do not commit Supabase keys, service role keys, or tokens into the repo

* Use .env.local for local dev

* Use Vercel Environment Variables for Preview/Production

* If service role keys are needed, we ensure they are used only in server-side code and never in client bundles

## Deployment steps

### Standard workflow

* Create a feature branch

* Open a Pull Request into main

* Vercel generates a Preview Deployment automatically (staging-like environment, in a perfect world in which this is working)

* Team runs smoke tests on preview

* Merge PR into main after approval

* Vercel deploys main to Production

## TBD still
* Whether staging will be dedicated environment itself, or only previews
* Whether we will have a custom domain
* Final list of env variables


