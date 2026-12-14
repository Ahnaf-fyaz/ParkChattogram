# Deploying ParkChattogram to Vercel

1. Make sure the project folder contains: `src/`, `database/`, `api/`, `index.html`, `package.json`, `vercel.json`, `vite.config.ts`.
2. Push to GitHub: `git add . && git commit -m "Deploy" && git push`
3. Create a free PostgreSQL database (Neon or Supabase). Run `drizzle-kit push`, then `database/views.sql`, `procedures.sql`, `triggers.sql`, `seed.sql`.
4. On vercel.com: Add New -> Project -> import the repo -> add the variables from `.env.example` -> Deploy.
5. Firebase Console -> Authentication -> Settings -> Authorized domains: add your `*.vercel.app` domain.
