# LongevityIQ

A longevity and wellness platform from Sovereign Shield Technologies, with three portals: wellness (consumer), franchise (spa locations), and clinical partner.

**Live app:** [longevity-iq-ruby.vercel.app](https://longevity-iq-ruby.vercel.app) (also at [longevityiq.sovereignshieldtechnologies.com](https://longevityiq.sovereignshieldtechnologies.com))

## What's in this repo

- **Wellness portal** (`/consumer`): dashboard, biomarker panels and panel upload, insights, protocols, wearable page, and membership.
- **Bio age:** a bio age assessment and API (`/api/bio-age`), plus the Levine 2018 PhenoAge calculation in the shared `packages/clinical-core` package.
- **Franchise portal** (`/franchise`): bookings, clients, protocols, revenue, and location settings.
- **Clinical partner portal** (`/clinical`): patients, orders, protocols, compliance, and revenue.
- **AI coach and insights** (`/api/coach`, `/api/insight`) using the Anthropic API.
- **Magic-link sign-in** (`/api/magic-link`, `/auth/callback`).
- **Stripe** membership routes (`/api/stripe`).
- **Wearable routes** (`/api/wearables/connect`, `/api/wearables/webhook`, and a demo seed route).
- **`packages/clinical-core`:** shared biomarker definitions, PhenoAge, wearable types, and training event helpers used across Sovereign health apps.

## Tech stack

- Next.js 14, React 18, TypeScript, Tailwind CSS
- Supabase (`@supabase/supabase-js`, `@supabase/ssr`)
- Anthropic SDK
- Stripe
- Deployed on Vercel

## Run locally

```bash
git clone https://github.com/matpcul-tech/longevityIQ.git
cd longevityIQ
npm install
cp .env.example .env.local   # fill in Supabase, Anthropic, and Stripe values
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Embeds the SPA bundle, then starts the dev server |
| `npm run build` | Production build |
| `npm run typecheck` | TypeScript check |
| `npm run lint` | ESLint |

See [`DEPLOY.md`](DEPLOY.md) for the full deployment runbook (Supabase project, auth email, Stripe products, and Vercel).
