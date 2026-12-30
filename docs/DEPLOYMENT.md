# Deployment

## Using a real database

```bash
# 90 days of history
MONGODB_URI="mongodb+srv://..." npm run seed

# check the aggregation pipelines against it
MONGODB_URI="mongodb+srv://..." npm run pipelines:check
```

Set `MONGODB_URI` (and optionally `DATA_MODE=live`) and the app reads from MongoDB. The other keys in `.env.example` enable Stripe, Cloudinary and each network.

## Vercel

1. Import the repository at vercel.com/new.
2. Add the variables you need. `CRON_SECRET` is required in production, the rest are optional.
3. Deploy. `vercel.json` registers one daily cron, which the Hobby plan allows: `/api/cron/tick` at `0 6 * * *` publishes due posts, refreshes tokens and pulls metrics.

For publishing to the minute, use Pro with more crons, point an external scheduler at `https://your-app/api/cron/publish?key=<CRON_SECRET>`, or press "Run worker now" on the queue. `/api/cron/refresh` and `/api/cron/metrics` are also available separately.

## Environment variables

| Variable | Purpose | Without it |
| --- | --- | --- |
| `MONGODB_URI` | MongoDB connection string | demo data in memory |
| `JWT_SECRET` | signs the session cookie | a development default |
| `TOKEN_ENC_KEY` | encrypts stored OAuth tokens | tokens stored reversibly, development only |
| `CRON_SECRET` | authorises cron calls | open in development, blocked in production |
| `RESEND_API_KEY`, `EMAIL_FROM` | welcome, password reset and failure emails | emails logged to the server console |
| `CLOUDINARY_*` | media uploads | placeholder images |
| `STRIPE_*` | billing | simulated billing |
| `<NETWORK>_CLIENT_ID`, `_SECRET` | live OAuth and publishing | a sandbox channel per network |

Register each OAuth app with the callback `<NEXT_PUBLIC_APP_URL>/api/oauth/<network>/callback`. X uses OAuth 2.0 with PKCE, LinkedIn and Facebook use their own flows, and Instagram uses the Instagram API with Instagram Login, which has its own credentials and publishes through `graph.instagram.com`.

## Scripts

| Command | Does |
| --- | --- |
| `npm run dev` | development server |
| `npm run build` | production build |
| `npm test` | Vitest unit tests |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | lint |
| `npm run seed` | fill a database with demo history |
| `npm run pipelines:check` | run the pipelines and print their output |
