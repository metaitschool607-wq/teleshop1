# TELESHOP ULTIMATE — starter implementation

This repository is the first implementation milestone of the supplied specification. It includes a responsive storefront foundation, working client-side catalog interactions, local cart/favorites, a budget finder, PWA shell, Vercel API placeholders, and an initial Supabase schema.

## Current implementation status

### Working in this starter
- Responsive storefront and mobile navigation
- Catalog search, brand filtering, sorting, and load-more pagination
- Product detail modal
- Cart quantity changes, removal, clear, and total calculation (localStorage)
- Favorites (localStorage)
- Budget-based recommendations using the seed catalog
- Light/dark theme persistence and device theme detection
- Uzbek / English / Russian navigation labels (full content translation remains to be completed)
- PWA manifest and static-asset service worker
- Initial Supabase SQL schema and RLS baseline
- Vercel configuration and environment-variable template

### Not production-enabled yet
- The seed catalog currently contains 24 distinct named models, not the requested 250–300. The remaining catalog should be populated from a verified product feed with model-specific imagery and confirmed regional pricing/specifications. This starter deliberately does not fabricate 250 records.
- Product imagery is represented by designed CSS device artwork, not falsely labeled manufacturer photos.
- Checkout, payment collection, inventory reservation, transactional order creation, Telegram notifications, customer authentication, full admin RBAC/dashboard, review purchase verification, price alerts, and analytics are not live. API routes fail closed with 501/503 until implemented.
- No payment provider is configured.

## Run locally

```bash
npm install
npm run dev
```

Or serve the static files with any local static server. API routes require Vercel's local runtime.

## Supabase setup

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/migrations/001_initial_schema.sql`.
3. Add the project URL and anon key to the frontend integration when that phase is implemented.
4. Add `SUPABASE_SERVICE_ROLE_KEY` only to Vercel server environment variables. Never expose it in browser JavaScript.
5. Review and test every RLS policy before production. The schema is a baseline, not a complete security certification.

## Vercel + GitHub deployment

1. Create a GitHub repository and push this project.
2. In Vercel, import the repository.
3. Add server-only environment variables from `.env.example` in Project Settings → Environment Variables.
4. Deploy. Add production, preview, and development values separately.
5. Verify `/api/health` and inspect deployment logs.
6. Do not enable live checkout until the atomic order RPC, server-side pricing, inventory locking, idempotency, authorization, and Telegram retry handling are implemented and tested.

## Security notes

- Never commit `.env` or real secrets.
- The service-role key and Telegram bot token must remain server-side.
- A hidden admin link is not authorization. Every admin API call must verify the Supabase access token and query a server-trusted role/permission source.
- Order totals must be recomputed from canonical database prices. Never trust browser-submitted prices.
- Inventory must be decremented in a database transaction / atomic RPC.
- Configure rate limiting and abuse protection before production traffic.

## Quality checks

Manual smoke-check:
- Search a model name and confirm results filter.
- Select a brand chip and change sort order.
- Add/remove items and change quantities in cart; reload and confirm local state persists.
- Add/remove favorites; reload and confirm local state persists.
- Change language and theme; reload and confirm persistence.
- Change budget and generate recommendations.
- Test mobile layout at narrow viewport sizes.

These checks are a starter checklist, not evidence of production testing. Full automated unit, integration, security, and end-to-end tests remain a subsequent milestone.
