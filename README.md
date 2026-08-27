# Novaris — company platform

Standalone corporate site for **Novaris** (parent company). Interview Room is a separate product app.

## Commands

```bash
npm install
npm run dev    # http://localhost:3001
npm run build
npm start
```

## Environment

Copy `.env.example` → `.env.local`:

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_SITE_URL` | This Novaris site (canonical URL) |
| `NEXT_PUBLIC_INTERVIEW_ROOM_URL` | Interview Room product app |

## Routes

| Path | Page |
|------|------|
| `/` | Company homepage |
| `/products` | Product portfolio (Interview Room featured) |
| `/about` | Company story |
| `/contact` | Contact / mailto |

## Deploy on Vercel

1. Import **https://github.com/kiaracaesar5627/kiaracaesar5627-novaris** in Vercel
2. Root directory: `.` (repo root — not a monorepo subdirectory)
3. Production branch: `master`
4. Set env vars:
   - `NEXT_PUBLIC_SITE_URL` → `https://kiaracaesar5627-novaris.vercel.app`
   - `NEXT_PUBLIC_INTERVIEW_ROOM_URL` → `https://kiaracaesar5627-project-4.vercel.app`
5. Deploy: `npx vercel deploy --prod --yes`

Then set `NEXT_PUBLIC_NOVARIS_URL` on the **Interview Room** app to this Novaris URL.

## Repository

**GitHub:** https://github.com/kiaracaesar5627/kiaracaesar5627-novaris

## Related

- **Interview Room** (product): https://github.com/kiaracaesar5627/hult-cohort-program (submissions/kiaracaesar5627-project-5)
