# SAHP Website

Next.js + TypeScript + Tailwind, with Supabase for database, auth and file storage.

## 1. Supabase setup (once)
1. Create a project at supabase.com. Copy `.env.example` to `.env.local` and fill in the three keys
   (Project Settings > API: Project URL, anon public key, service_role key).
2. In the SQL Editor, run these files in order:
   `supabase/schema.sql`, then `supabase/migrations/002_...sql`, `003_...sql`, `004_...sql`, `005_...sql`, `006_...sql`.
3. Create your first Super Admin: put your chosen login ID and password in `.env.local` as
   `ADMIN_USERNAME` / `ADMIN_PASSWORD`, run `npm install` then `npm run seed:admin`.
   Then DELETE those two lines from `.env.local`.
4. `npm run dev`, open http://localhost:3000, sign in at /login, then change your password in Dashboard > Website settings.

## 2. Roster spreadsheet
Google Sheets > File > Share > Publish to web > pick the roster tab > Embed > Publish.
Copy the `src` URL from the code it gives you and paste it in Dashboard > Website settings.
This only publishes a read-only view. Never share the edit link.

## 3. Deploy to Vercel
1. Push this folder to a private GitHub repo (`.env.local` is git-ignored; never commit it).
2. Vercel > Add New Project > import the repo.
3. Add environment variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
   Do NOT add ADMIN_USERNAME / ADMIN_PASSWORD.
4. Deploy. Then in Supabase > Authentication > URL Configuration, set Site URL to your Vercel URL.
5. Supabase > Authentication > Providers > Email: turn OFF "Allow new users to sign up" so nobody can self-register.
