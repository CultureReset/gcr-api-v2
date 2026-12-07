# gcr-api-v2

**What it is:** a copy of the `gcr-api-clean` Express API made on 2026-07-20 ("Initial copy from gcr-api-clean — starting point for structured-data rebuild"). Its `package.json` name is still `gcr-api-clean`. It is the GCR/CyberCheck/Trip Swipe backend over Supabase, plus about 40 root-level data import, repair and check scripts for specific venues.
**What it does:** the same API surface as `gcr-api-clean` as of July 2026, about 50 routers under `/api/*`. In this copy the routers whose backing tables are missing from the live database are commented out, and there are four Vercel crons.
**Status:** abandoned fork-in-place. Only one code commit exists (the July copy). The 2026-11-16 commit only moved two hard-coded secrets into env vars. The previous README says it is not deployed for production and that the live API is `gcr-api-clean`.

## Where it fits

This is a branch-off of the **Gulf Coast Radar / CyberCheck / Trip Swipe** API in A NEXT GENT, made for a "structured-data rebuild" that did not continue here. The maintained API is `gcr-api-clean`. It is not part of the box/Paperclip/approval stack.

## How it works

- `server.js` (`PORT` default 3000) uses `cors({ origin: '*' })`, a JSON parser and `mount(path, loader)`.
- Mounted routers include:
  - `/api/auth`, `/api/gcr`, `/api/admin`, `/api/dashboard`, `/api/public`, `/api/user`, `/api/site`
  - menu editors, `/api/tourist*`, `/api/admin/tourists`, `/api/admin/setup-questions`, `/api/apps`, `/api/platform`
  - `/api/sms`, `/api/qr`, `/api/ar-hunts`, `/api/links`, `/api/update` and `/update`
  - `/api/stripe`, `/api/square`, `/api/webhooks`, `/api/availability`, `/api/transportation`, FareHarbor, live photo, AI provider
  - reviews, team, gallery, FAQs, blog, bookings, analytics, artists, artist bookings, cooperatives, goals
  - `/api/meta-webhook`, rentals, services, voice notes, `/api/email-parser` (mounted twice), `/api/deals`, `/api/ocr`, `/api/verify-dns`, `/api/gcr/deep-crawl`
- **Commented out** ("backing tables don't exist in the live DB"): modules, google-business, boat-rental, charter, rides, photographer, messaging and whatsapp.
- Vercel crons (`vercel.json`):

  | Route | Schedule |
  |---|---|
  | `/api/platform/cron/reminders` | hourly |
  | `/api/gcr/deep-crawl/run` | every 30 min |
  | `/api/email-parser/ical-import/run` | hourly |
  | `/api/transportation/expire` | every 5 min |

- `extractors/venmo.js` and `extractors/cashapp.js` parse payment-notification emails (amount, sender, memo, `REQ-…` request code) for the email parser.
- `lib/`: `menu-gcr.js` (menu tables), `entity-resolver.js` and `find-existing-entity.js`, `staff-commands.js`, `edit-log.js`, and `analyze-photo.js`.
- `utils/`: SMS (Twilio), email (Brevo), AI provider (several LLM backends), Google Places import, iCal feed and parse, the listing category map, entity type config and upload processing.

## What's inside

| Path | What it contains |
|---|---|
| `server.js`, `vercel.json` | App entry, mounts, crons |
| `routes/` (59 files incl. `routes/gcr/deep-crawl.js`) | API routers |
| `middleware/auth.js`, `lib/`, `utils/`, `extractors/` | Shared code (above) |
| `db.js`, `db-old.js` | Supabase clients (env-driven) |
| `schema.sql`, `TOURIST_TABLES.sql`, `TOURIST_SCHEMA_EXTENSIONS.sql`, `admin_users_setup.sql` | Schema and Trip Swipe tourist tables |
| `ADMIN_SETUP.md`, `EMAIL_SETUP.md` | Setup notes |
| `import-*.js`, `scripts/insert-*.js` | One-off venue imports: Cobalt, The Wharf, Tiki, glass-bottom/dolphin tours, Gulf Coast events, activity listings, missing venues |
| `fix-wolf-*.js`, `find-*.js`, `check*.js`, `audit-db.js`, `inspect-tables.js`, `get-table-info.js`, `verify-save*.js`, `scan-images.js`, `pull-missing-*.js`, `upload-tripshock-images.js`, `match-tripshock-to-places.js`, `migrate-from-source-db.js`, `deploy-schema.js`, `run_migration.js`, `set-pin.js`, `setup-menu-editor.js`, `delete-admin.js` | Data repair, inspection and migration scripts |
| `data-imports/the-wharf/the_wharf_enriched_data.json`, `tripshock-google-matches.json` | Import data |
| `supabase/.temp/` | Supabase CLI link cache (project ref, pooler URL without a password, versions) that was committed by accident |
| `.env.example`, `.gitignore`, `.vercelignore` | Config templates |

## Run / deploy

```bash
cp .env.example .env
npm install
npm run dev      # node --watch server.js (PORT default 3000)
```

Deploy target: Vercel (`vercel.json`).

Env var names used in the code:
- Database: `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `GCR_SUPABASE_URL`, `GCR_SUPABASE_KEY`, `GCR_SUPABASE_SERVICE_KEY`, `SOURCE_URL`, `SOURCE_KEY`
- Auth and secrets: `JWT_SECRET`, `ADMIN_SECRET`, `CRON_SECRET`, `EMAIL_WEBHOOK_SECRET`, `OAUTH_TOKEN_ENCRYPTION_KEY`
- Stripe: `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY(_LIVE/_TEST)`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CLIENT_ID`, `STRIPE_CONNECT_REDIRECT_URI`, `STRIPE_KEY_ENCRYPTION_KEY`, `PLATFORM_FEE_PERCENT`
- Square: `SQUARE_PLATFORM_FEE_PERCENT`
- SMS and email: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, `TWILIO_FROM_NUMBER`, `TWILIO_INBOUND_WEBHOOK_URL`, `BREVO_API_KEY`, `BREVO_SMS_ENABLED`, `BREVO_SMS_SENDER`, `EMAIL_FROM`
- Meta and Firebase: `META_APP_SECRET`, `META_PAGE_ACCESS_TOKEN`, `META_WEBHOOK_VERIFY_TOKEN`, `FB_APP_ID`, `FB_APP_SECRET`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`
- Google: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `GOOGLE_MAPS_API_KEY`, `GOOGLE_PLACES_API_KEY`, `GOOGLE_AI_API_KEY`
- AI: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENAI_MODEL`, `GROQ_API_KEY`, `GROQ_MODEL`, `GROK_API_KEY`, `XAI_API_KEY`, `MISTRAL_API_KEY`, `OLLAMA_BASE_URL`, `AI_PROVIDER`
- People and URLs: `OWNER_PHONE`, `OWNER_RELAY_MODE`, `ADMIN_SMS_NUMBER`, `PLATFORM_ADMIN_EMAIL`, `API_BASE`, `PUBLIC_API_BASE_URL`, `PUBLIC_DASHBOARD_URL`, `PUBLIC_PAGE_BASE_URL`, `PUBLIC_SITE_BASE_URL`, `REVIEW_BASE_URL`, `DASHBOARD_URL`, `DASHBOARD_BASE_URL`, `LINKS_BASE_URL`, `GCR_UNIFIED_URL`, `TRIP_SWIPE_URL`

## Last month

- 2026-11-11: README added.
- 2026-11-16: "Remove hardcoded secrets; read them from the environment". `find-missing-venues.js` and `run_migration.js` now read keys and the database URL from env vars. The commit message says the old values are still in git history and must be rotated.

Other branches:
- `security/no-committed-keys` (2026-11-09): reads the Supabase service key from env.
- `draft/security-ical-privacy-20261106` (2026-11-06): keeps calendar credentials out of API responses and logs.
- `docs/product-readme` (2026-11-28): README env var notes.
- `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Secrets in history.** Keys and database passwords were committed before 2026-11-16 and are in git history; they need rotation. No live keys were found in the current tree. `supabase/.temp/` exposes the project ref and pooler host (no password) and should not be committed.
- **Duplicate of `gcr-api-clean`.** It duplicates and lags the maintained API. The two security branches were never merged here.
- **Open CORS.** CORS is `*`, and `/api/email-parser` is mounted twice.
- **Disabled routers.** Eight routers are disabled because their tables don't exist in the live database.
- **One-off scripts.** Many scripts are written for single venues (Wolf Bay, Cobalt, The Wharf, Tiki) and are not reusable.
