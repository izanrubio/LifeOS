# Deployment

Vercel is the recommended host for this Next.js app.

## Vercel

1. Push the repository to GitHub.
2. Import the project at [https://vercel.com](https://vercel.com). Vercel detects Next.js automatically.
3. Add environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Deploy.

Pushes to the default branch create a new production deployment. Pull requests get preview URLs when the Vercel project is connected to GitHub.

## After deploy

In the Supabase project:

1. Open **Authentication → URL Configuration**.
2. Set **Site URL** to the production URL, for example `https://your-app.vercel.app`.
3. Add the production URL to **Redirect URLs**.

Then open the live site, register or sign in, and confirm that `/today` can save energy, tasks, and the daily note.

## Other hosts

Any Node host that can run `npm run build` and `npm start` can serve the app. `next.config.ts` sets `output: 'standalone'`. Provide the same two public Supabase environment variables at runtime.

## Checks

- Production URL loads the login page.
- Sign-in reaches `/today`.
- A new task still appears after refresh.
- `/calendar` shows the day after it has data.
- Unauthenticated visits to `/today` or `/calendar` return to `/auth/login`.

## Troubleshooting

### Login returns a 500 or network error
Confirm both environment variables are set on the host and that the Supabase URL is correct.

### Auth works locally but not in production
Add the production domain to Supabase **Site URL** and **Redirect URLs**.

### Build succeeds but the app cannot talk to Supabase
The public env vars are required at runtime. Rebuild or restart after adding them.
