# Supabase setup

LifeOS uses Supabase for authentication and PostgreSQL. Follow these steps once per environment.

## 1. Create a project

1. Open [https://supabase.com](https://supabase.com) and sign in.
2. Click **New project**.
3. Set a name, database password, and region.
4. Wait until the project is ready.

## 2. Apply the schema

1. Open **SQL Editor** → **New query**.
2. Paste the full contents of [`supabase/schema.sql`](../supabase/schema.sql).
3. Run the query. A successful run returns **Success. No rows returned**.

The schema creates:

- Enum `energy_level` (`low`, `medium`, `high`)
- Table `daily_entries` with `energy_level`, `note`, and optional `day_feeling` (1–10)
- Table `tasks`
- Indexes on `(user_id, date)`
- Row Level Security with select / insert / update / delete policies on both tables

If you already created the tables from an older schema that lacked `day_feeling`, add the column:

```sql
ALTER TABLE daily_entries
ADD COLUMN day_feeling integer
CHECK (day_feeling >= 1 AND day_feeling <= 10);
```

Fresh installs should run `schema.sql` as-is; the column is already included.

## 3. Enable email auth

1. Go to **Authentication → Providers**.
2. Confirm **Email** is enabled.

The login page uses email and password (`signInWithPassword` and `signUp`).

## 4. Copy API keys

1. Open **Project Settings → API**.
2. Copy **Project URL** and the **anon public** key.

## 5. Create `.env.local`

```bash
cp .env.local.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Do not commit `.env.local`. Do not put the `service_role` key in client-side environment variables.

## 6. Verify

In **Table Editor**, `daily_entries` and `tasks` should show RLS enabled. Each table should have four policies: select, insert, update, and delete, all scoped to `auth.uid() = user_id`.

Then run:

```bash
npm run dev
```

Register an account, open `/today`, add a task, and confirm the row appears in Supabase.

## Troubleshooting

### Invalid API key
Use the **anon** key, not `service_role`. Check for leading or trailing spaces in `.env.local`, then restart `npm run dev`.

### `relation does not exist`
Re-run `supabase/schema.sql` and confirm the SQL editor reported no errors.

### Sign-in fails after registration
If email confirmation is enabled, confirm the address from the Supabase email before signing in. You can disable confirmation under **Authentication → Providers → Email** for local testing.

### Data does not save
Open the browser console. RLS errors usually mean the schema policies were not applied, or the request is not running as the signed-in user.

### Calendar or today page redirects to login
The session is missing or expired. Sign in again at `/auth/login`.
