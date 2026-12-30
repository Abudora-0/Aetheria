# Architecture

```
Next.js 16 App Router (one Vercel project)
  app/(marketing)          landing, pricing
  app/(auth)               sign in and sign up, JWT in an httpOnly cookie (jose + bcrypt)
  app/(studio)             overview, composer, dial, queue, analytics, channels, billing, settings
  app/api/cron/*           publish, token refresh, metrics
  app/api/webhooks/stripe  subscription lifecycle
lib/
  data/                    repository interface with live and demo implementations
  queue/                   atomic job claim with findOneAndUpdate, retry with backoff
  social/                  one adapter per network, real HTTP or a deterministic mock
  analytics/               aggregation pipelines and their demo equivalents
  crypto.ts                AES-256-GCM for stored tokens
  stripe.ts                checkout, portal, webhook verification
models/                    User, Account, Post, Metric, Subscription
```

## Scheduling worker

The worker is built for serverless. A job is claimed atomically before any network call, a lock older than five minutes can be reclaimed, and failures retry after 1, 5, 15 and 60 minutes. The queue sits behind an adapter interface, so BullMQ or Agenda.js could replace it.

## Analytics pipelines

Every dashboard number comes from a MongoDB aggregation pipeline in [`lib/analytics/pipelines.ts`](../lib/analytics/pipelines.ts).

- Impression growth: `$dateTrunc` into local days, `$densify` to fill gaps, then `$setWindowFields` for the 7 day average and daily growth rate.
- Engagement rate: one `$facet` returns the per network breakdown and the total.
- Posting times: `$dayOfWeek` and `$hour` with a timezone build a 7 by 24 grid of average engagement, and the top cells become the suggested windows.
- Cadence score: `$setWindowFields` with `$shift` measures the gap between posts, and `$bucketAuto` relates gap length to results.

Demo mode produces the same shapes with reducers over fixture data.

## Tests and CI

`npm test` covers token encryption, the OAuth helpers (PKCE, signed state), the analytics reducers, composer helpers, the rate limiter and the publish worker (a due post publishes, a failed one backs off, and a job is claimed once when two runs race). GitHub Actions runs lint, typecheck, tests and a build on every push and pull request.
