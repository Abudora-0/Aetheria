# Aetheria

**English** | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | [Español](README.es.md)

<img src="public/logo-animated.svg" alt="Aetheria logo" width="120">

[![CI](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml/badge.svg)](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml)

Social media scheduling and analytics for content creators. Write a post once, schedule it for each network, have it published on time and see which hours work best for you.

**Live demo:** https://aetheriia.vercel.app (sign in with `demo@aetheria.app` and `aurora`)

## Features

- A composer with a live preview for each network, character counters and hashtag highlighting
- A 24 hour dial and a week view where you can drag posts to another day
- Suggested posting times worked out from your own engagement history
- A queue of upcoming posts with countdowns, retry and cancel
- Analytics: impression growth with a 7 day average, engagement by network, a 7 by 24 timing heatmap, a cadence score and CSV export
- OAuth connections per network, with tokens encrypted using AES-256-GCM and refreshed before they expire
- Stripe checkout, customer portal and webhooks, with a simulated path for the demo

It runs without any configuration. With no environment variables it starts in demo mode on 90 days of seeded data. Adding MongoDB, Stripe, Cloudinary or a social network's credentials switches that part to live.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4, MongoDB with Mongoose, Framer Motion, d3-scale and d3-shape, jose, bcryptjs, Stripe and Cloudinary, hosted on Vercel.

## Run it locally

```bash
git clone https://github.com/Abudora-0/Aetheria.git
cd Aetheria
npm install
cp .env.example .env.local   # optional, everything works without it
npm run dev
```

Open http://localhost:3000.

## More documentation

- [Architecture and analytics pipelines](docs/ARCHITECTURE.md)
- [Deployment, environment variables and scripts](docs/DEPLOYMENT.md)

## Roadmap

Threads and carousels, team workspaces and roles, outgoing webhooks, and more networks (Mastodon, Bluesky, Threads, YouTube Community).

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) before opening a pull request. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## License

All rights reserved. The code is public so you can read it, but you may not copy, change, redistribute or sell it without written permission. See [LICENSE](LICENSE).
