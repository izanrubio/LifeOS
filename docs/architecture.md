# Architecture

LifeOS is a Next.js 15 App Router application. Pages talk to Supabase from the browser through a shared client in `lib/supabase.ts`. PostgreSQL stores one daily entry and a set of tasks per user per date.

## Routes

| Path | Role |
| --- | --- |
| `/` | Redirects to `/today` |
| `/auth/login` | Email/password sign-in and registration |
| `/today` | Current-day energy, tasks, note, and day feeling |
| `/calendar` | Month calendar and read-only details for past days |

Historical review happens on `/calendar`.

## Request flow

1. The user opens the app. `/` redirects to `/today`.
2. `/today` and `/calendar` check the Supabase session in the client. If there is no user, the page routes to `/auth/login`.
3. After a successful sign-in or sign-up, the login page routes to `/today`.
4. `/today` loads or creates the `daily_entries` row for the local calendar date, then loads that date’s tasks.
5. Energy, tasks, notes, and day feeling write back to Supabase immediately.
6. `/calendar` loads the visible month’s entries and tasks, groups them by date, and shows a read-only detail panel for a selected past day.

`middleware.ts` currently lets requests through. Access control for the planner pages is enforced in those client components, and data access is enforced by Row Level Security in Postgres.

## Data model

### `daily_entries`

| Column | Notes |
| --- | --- |
| `id` | UUID primary key |
| `user_id` | References `auth.users`, cascade delete |
| `date` | Calendar date; unique with `user_id` |
| `energy_level` | `low`, `medium`, `high`, or null |
| `note` | Free text, nullable |
| `day_feeling` | Integer 1–10, nullable |
| `created_at` | Timestamp |

### `tasks`

| Column | Notes |
| --- | --- |
| `id` | UUID primary key |
| `user_id` | References `auth.users`, cascade delete |
| `date` | Calendar date the task belongs to |
| `title` | Required text |
| `completed` | Boolean, default `false` |
| `created_at` | Timestamp |

The today view enforces a maximum of 12 tasks in the UI.

## Security

- RLS is enabled on `daily_entries` and `tasks`.
- Each table has select, insert, update, and delete policies using `auth.uid() = user_id`.
- The browser uses the public anon key. The service role key is not used by the app.
- Secrets belong in `.env.local` locally and in the host’s environment variables in production.

## UI notes

- Dark layout with Tailwind CSS.
- `components/DayFeeling.tsx` is the optional 1–10 control on `/today`. Clicking the current value clears it.
- Dates are computed in local time (`YYYY-MM-DD`) so the “today” boundary follows the user’s clock.
