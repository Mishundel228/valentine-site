# Valentine Surprise Site 💌

This is a tiny Next.js app:
- `/` is the surprise letter + animations
- `/admin?token=YOUR_TOKEN` is your private scoreboard

## 1) Create the database (Supabase)

1. Create a Supabase project.
2. In the SQL editor, run:

```sql
create table if not exists public.valentine_responses (
  id bigserial primary key,
  answer text not null check (answer in ('yes','no')),
  created_at timestamptz not null default now()
);
```

No need to set RLS for this simplest version because we insert via server-side service role key.
(If you enable RLS later, keep inserts allowed for the service role only.)

## 2) Local run

```bash
npm install
npm run dev
```

Create `.env.local`:

```bash
SUPABASE_URL="https://YOURPROJECT.supabase.co"
SUPABASE_SERVICE_ROLE_KEY="YOUR_SUPABASE_SERVICE_ROLE_KEY"
ADMIN_TOKEN="make-a-long-random-string"
```

Open http://localhost:3000

## 3) Deploy to Vercel (recommended)

1. Push this folder to GitHub.
2. Import the repo in Vercel.
3. Add the same env vars in Vercel Project Settings → Environment Variables.
4. Deploy.

You will get:
- Surprise link: `https://YOUR-VERCEL-DOMAIN/`
- Admin scoreboard: `https://YOUR-VERCEL-DOMAIN/admin?token=ADMIN_TOKEN`

## Customize the message / gifs

Edit `app/page.tsx`:
- The letter text is in the `"open"` step.
- NO/YES phrases are `NO_PHRASES` and `YES_TEASE`.
- GIF urls are in `GIFS`.

Tip: if you want a *single* final GIF (instead of rotating), just keep one URL in the array.
