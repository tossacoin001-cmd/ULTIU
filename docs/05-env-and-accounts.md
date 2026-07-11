# 05: Accounts & Environment Variables

Every account to create and every env var to set. Never commit real secrets; use `.env`
locally and the host's dashboard (Vercel/Railway) for production. Keep a `.env.example`
in each repo with keys but no values.

---

## Accounts to create (Phase 0)

| Service | Purpose | Notes |
|---|---|---|
| **GitHub** | Code hosting | Two repos: storefront, backend |
| **Vercel** | Host the Next.js storefront | Connect the storefront repo |
| **Railway** (or Render) | Host the Medusa backend | Long-running server + can host PG/Redis |
| **Neon** | PostgreSQL for Medusa | Free tier fine to start |
| **Upstash** | Redis for Medusa | Free tier fine to start |
| **Stripe** | Payments + Stripe Tax | Start in **test mode**; go live in Phase 7 |
| **Cloudinary** | Product images + uploaded paddle graphics + proofs | S3-compatible option too |
| **Resend** | Transactional email | Order confirmations |
| **Shippo** | Shipping labels + rates | Global rates |
| **Domain registrar** | `ultiusport.com` | Buy in Phase 0; point DNS to Vercel |
| (later) **Klaviyo** | Marketing/abandoned-cart | Growth phase |
| (later) **GA4 / Meta** | Analytics / pixel | Phase 7 |

---

## Backend env (`ultiu-backend/.env`)

```
# Core
DATABASE_URL=postgres://...            # from Neon
REDIS_URL=rediss://...                 # from Upstash
JWT_SECRET=<long-random-string>
COOKIE_SECRET=<long-random-string>
MEDUSA_ADMIN_ONBOARDING_TYPE=default

# Store/CORS: allow the storefront origin
STORE_CORS=https://ultiusport.com,http://localhost:3000
ADMIN_CORS=https://<your-admin-domain>,http://localhost:9000
AUTH_CORS=https://ultiusport.com,http://localhost:3000

# Stripe
STRIPE_API_KEY=sk_test_...             # test first; swap to live in Phase 7
STRIPE_WEBHOOK_SECRET=whsec_...

# File storage (Cloudinary/S3-compatible)
S3_URL=...
S3_BUCKET=...
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
S3_REGION=...

# Email
RESEND_API_KEY=re_...

# Shipping
SHIPPO_API_KEY=shippo_test_...
```

---

## Storefront env (`ultiu-storefront/.env.local`)

```
# Point the storefront at the Medusa backend
NEXT_PUBLIC_MEDUSA_BACKEND_URL=https://<your-railway-backend-url>
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=pk_...   # from Medusa admin (publishable API key)

# Stripe (publishable only, never the secret here)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...

# Analytics (Phase 7)
NEXT_PUBLIC_GA_ID=G-...
NEXT_PUBLIC_META_PIXEL_ID=...
```

---

## Secrets hygiene (do not skip)

- `.env` / `.env.local` are gitignored. Commit only `.env.example` (keys, no values).
- Production secrets live in Vercel (storefront) and Railway (backend) dashboards.
- The Stripe **secret** key lives ONLY in the backend, never in the storefront.
- Rotate `JWT_SECRET` / `COOKIE_SECRET` if ever exposed.
- Generate long random secrets: `openssl rand -base64 32`.

---

## The test -> live switch (Phase 7)

1. Swap `STRIPE_API_KEY` and `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` from test to live.
2. Recreate the Stripe webhook for the live endpoint; update `STRIPE_WEBHOOK_SECRET`.
3. Swap Shippo test key for live.
4. Do one real end-to-end purchase + refund before announcing launch.
