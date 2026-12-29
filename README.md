# LifeOS

> What realistically fits today?

LifeOS is a personal daily planner. It is built around a single constraint: plan only what belongs on the current day. The product question is simple: **what realistically fits today?**

Built by **Izan Rubio Cerezo**, junior full-stack developer.

---

## Features

### Today (`/today`)
- Energy level for the day: **Low**, **Medium**, or **High**
- Task list capped at **12** items
- Add a task with Enter, complete it with a checkbox, delete it from the row
- Daily note that saves as you type
- Optional day-feeling mark on a 1–10 scale (click again to clear)

### Calendar (`/calendar`)
- Month view colored by recorded energy
- Select a past day to review completed tasks, the daily note, and energy
- Today’s cell opens `/today`
- Future days stay visible and cannot be opened

### Auth (`/auth/login`)
- Email and password sign-in
- New account registration on the same page
- Unauthenticated visits to `/today` and `/calendar` redirect to login

`/` redirects to `/today`. Past days are reviewed on `/calendar`.

---

## Stack

| Layer | Technology |
| --- | --- |
| App | Next.js 15 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS |
| Backend | Supabase Auth, PostgreSQL, Row Level Security |
| Client | `@supabase/ssr` browser client |

The UI is a dark, single-purpose daily log. Data is stored per user in Supabase.

---

## Project structure

```
app/
  auth/login/     Sign in and sign up
  today/          Current-day planner
  calendar/       Month calendar and past-day details
  page.tsx        Redirects to /today
components/
  DayFeeling.tsx  Optional 1–10 day-feeling control
lib/
  supabase.ts     Supabase client and TypeScript types
supabase/
  schema.sql      Tables, indexes, and RLS policies
docs/
  supabase.md     Detailed Supabase setup
  architecture.md Data model, routes, and auth flow
  deployment.md   Production deploy notes
```

---

## Getting started

### Prerequisites

- Node.js 18 or later
- npm
- A free [Supabase](https://supabase.com) project

### 1. Install

```bash
git clone https://github.com/izanrubio/LifeOS.git
cd LifeOS
npm install
```

### 2. Create the database

1. Open your Supabase project.
2. Go to **SQL Editor** → **New query**.
3. Paste the full contents of [`supabase/schema.sql`](supabase/schema.sql).
4. Run the query.

That script creates `daily_entries` and `tasks`, enables Row Level Security, and adds the per-user policies.

Keep **Authentication → Providers → Email** enabled. Email confirmation can stay on or off depending on how you want local sign-up to behave.

### 3. Configure environment variables

```bash
cp .env.local.example .env.local
```

In Supabase, open **Project Settings → API** and copy:

- **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
- **anon public** key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Use the `anon` key, not the `service_role` key. `.env.local` is gitignored.

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You should land on the login page, then `/today` after signing in.

Longer Supabase notes, including troubleshooting, are in [`docs/supabase.md`](docs/supabase.md).

---

## Scripts

```bash
npm run dev     # Development server at http://localhost:3000
npm run build   # Production build
npm start       # Serve the production build
npm run lint    # ESLint
```

---

## Data model

**`daily_entries`** — one row per user per date  
`energy_level` (`low` | `medium` | `high`), `note`, optional `day_feeling` (1–10)

**`tasks`** — tasks for a given user and date  
`title`, `completed`

Both tables use Row Level Security so a signed-in user can read and write only their own rows (`auth.uid() = user_id`).

---

## Deploy

Vercel is the simplest host for this Next.js app:

1. Import the GitHub repository.
2. Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Deploy.
4. In Supabase, add the production URL under **Authentication → URL Configuration**.

See [`docs/deployment.md`](docs/deployment.md) for the full checklist.

---

## Documentation

| Document | Purpose |
| --- | --- |
| [docs/supabase.md](docs/supabase.md) | Project setup, schema, keys, troubleshooting |
| [docs/architecture.md](docs/architecture.md) | Routes, data flow, and security model |
| [docs/deployment.md](docs/deployment.md) | Vercel deploy and post-deploy checks |
