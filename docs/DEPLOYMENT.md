# Pythagoras Deployment Runbook

As of 2026-12-14. Living copy: the shared Claude doc "Pythagoras Deployment Runbook"; keep both in step.

## Overview

This runbook takes Pythagoras from the two GitHub repositories to a working test deployment at `app.<domain>` in about half a day. Steps 1 to 7 run in order; each ends with a check.

Everything runs on Cloudflare except the database and email:

```
                     only after consent
  +-----------+  ------------------------------------------------>  Google Analytics (optional)
  |  Browser  |
  | students, |      +------------- Cloudflare account (Workers Paid) --------------+
  |  admins   | ---> | Frontend Worker   app.<domain>, static files                 |
  +-----------+ ---> | API Worker        api.<domain> ---> Web container (Django) --+--> Neon PostgreSQL
     |     |         |    | Cron, every minute                                      |
     |     |         |    '---> Job container (outbox-once) ------------------------+--> Neon, Resend (email)
     |     '-------> | R2 private bucket  (presigned uploads)                       |
     '-------------> | R2 media bucket    media.<domain>                            |
                     +--------------------------------------------------------------+
```

Students and admins load the app from the Frontend Worker and call the API at `api.<domain>`. The API Worker passes requests to a Django web container and, every minute, starts a job container that sends queued emails. Data lives in Neon PostgreSQL. Files are uploaded straight from the browser to a private R2 bucket, and on publish they are copied to a public R2 bucket served at `media.<domain>`.

## Accounts, plans and expected cost

A test deployment costs about $5 a month: Cloudflare Workers Paid is the only required paid plan. Everything else fits a free tier at test volumes.

| Service | Used for | Plan to start on | Free allowance (as of Dec 2026) | Cost |
| --- | --- | --- | --- | --- |
| [Cloudflare Workers Paid](https://developers.cloudflare.com/containers/pricing/) | API Worker, Containers (Django), Cron, frontend hosting | Workers Paid | Containers: 25 GiB-hours memory, 375 vCPU-minutes, 200 GB-hours disk per month | $5/month + usage beyond allowance |
| [Cloudflare R2](https://developers.cloudflare.com/r2/pricing/) | Uploaded audio, documents, images | Included | 10 GB storage, 1M writes, 10M reads per month; no egress fees | Free at test scale |
| [Neon PostgreSQL](https://neon.com/pricing) | The database (any managed PostgreSQL 16+ with TLS works) | Free | 1 GB storage, 100 compute-hours/month, sleeps after 5 min idle | Free; Launch plan if outgrown |
| [Resend](https://resend.com/pricing) | Transactional and broadcast email (the built-in provider) | Free | 100 emails/day, 3,000/month, 3 domains | Free for testing; Pro $20/month for 50,000 |
| [Cloudflare Email Service](https://developers.cloudflare.com/email-service/platform/pricing/) | Alternative email provider (not wired in yet, see Step 3) | Comes with Workers Paid | 3,000 emails/month to any recipient | $0.35 per extra 1,000 |
| Google Analytics 4 | Usage analytics, only after the visitor consents | Free | n/a | Free |
| Domain name | app, api and media hostnames | Any registrar; DNS must be on Cloudflare | n/a | \~$10/year |

The domain must use Cloudflare DNS. Custom domains for Workers, the R2 public bucket and Cloudflare Email Service all require it.

## What lives where

Deploy from the `dev` branch of both repositories; `main` is not used yet.

| Repository | Path | What it is | Deployed as |
| --- | --- | --- | --- |
| [pythagoras-backend](https://github.com/mssn-futa/pythagoras-backend/tree/dev) | `/` (Django: `pythagoras/`, `accounts/`, `dawah/`, `quiz/`) | The API: accounts, dawah content, quizzes, communication | Docker image run in Cloudflare Containers |
| pythagoras-backend | `Dockerfile`, `docker-entrypoint.sh` | One image with fixed roles: `web`, `outbox-once`, `job-probe`, `migrate` | Built by `wrangler deploy` |
| pythagoras-backend | `cloudflare/` (`wrangler.jsonc`, `src/`) | The API Worker: routes public HTTPS to the web container and runs the one-minute Cron job | Worker `pythagoras-api-runtime` |
| pythagoras-backend | `.env.example`, `docs/cloudflare-runtime.md`, `docs/dawah-media.md`, `docs/communication-outbox.md` | Every setting with comments; deeper design notes | Reference only |
| [pythagoras-frontend](https://github.com/mssn-futa/pythagoras-frontend/tree/dev) | `/` (React + Vite: `src/`) | The web app for students and admins | Static files on Cloudflare Workers Static Assets |
| pythagoras-frontend | `wrangler.jsonc`, `worker/assets-guard.js`, `scripts/hosting/` | Hosting config, security headers (CSP) and a secret scan run at build time | Worker `pythagoras-frontend` (staging: `pythagoras-frontend-staging`) |
| pythagoras-frontend | `.env.example`, `docs/frontend-hosting.md`, `docs/analytics.md` | Build-time settings and hosting notes | Reference only |

The recommended hostnames are `app.<domain>` (frontend), `api.<domain>` (backend) and `media.<domain>` (public R2 bucket). This runbook uses those names; replace `<domain>` with the real domain.

## Prerequisites

Have these tools, accesses and values ready before Step 1.

Tools on the deploying machine:

- Git, Node.js 22 with npm, Docker (with buildx; the image is `linux/amd64`), Python 3.12 (optional, for running management commands without Docker)
- Wrangler comes from each repo's `npm ci`; do not install a different global version

Access:

- [ ] Read access to both GitHub repositories, `dev` branch
- [ ] A Cloudflare account on **Workers Paid**, with the domain added as a zone (DNS on Cloudflare)
- [ ] A Neon (or other PostgreSQL 16+) account
- [ ] A Resend account (or Cloudflare Email Service, see Step 3)
- [ ] A Google Analytics account (optional)

Values to write down as you go (keep secrets in a password manager, never in chat or Git):

| Value | From | Secret? |
| --- | --- | --- |
| Cloudflare account ID | Dashboard, right sidebar | No |
| `DATABASE_URL` | Neon, Step 1 | Yes |
| `SECRET_KEY` | Generate: `python -c "import secrets; print(secrets.token_urlsafe(64))"` | Yes |
| R2 access key ID and secret | R2 API token, Step 2 | Yes |
| `RESEND_API_KEY` | Resend, Step 3 | Yes |
| Sender address, e.g. `Pythagoras <noreply@<domain>>` | Step 3 | No |
| GA4 measurement ID `G-…` | Step 7 | No |

Decide one environment name now, e.g. `staging`. It becomes `EMAIL_IDEMPOTENCY_NAMESPACE`, and must differ between staging and production so their emails never collide.

## Step 1: PostgreSQL database

Create one PostgreSQL 16+ database outside Cloudflare and keep its connection string as the `DATABASE_URL` secret. The backend refuses unencrypted or unverified database connections in its startup probe.

1. In Neon, create a project in the region closest to the users (for Nigeria: Europe, e.g. Frankfurt), PostgreSQL 16 or newer, database `pythagoras`.
2. Copy the **pooled** connection string (host contains `-pooler`).
3. Make the TLS part of it exactly `sslmode=verify-full&sslrootcert=system`, for example: `postgresql://<user>:<password>@<host>-pooler.<region>.aws.neon.tech/pythagoras?sslmode=verify-full&sslrootcert=system`
4. Build the backend image once from the `dev` checkout (the same image is used for all operator commands):

   ```bash
   git clone -b dev https://github.com/mssn-futa/pythagoras-backend.git && cd pythagoras-backend
   docker build --platform linux/amd64 -t pythagoras-backend:dev .
   ```
5. Create the tables. The `migrate` role only runs with an explicit opt-in:

   ```bash
   docker run --rm -e SECRET_KEY -e DATABASE_URL -e PYTHAGORAS_ALLOW_MIGRATE=yes pythagoras-backend:dev migrate
   ```

   Export `SECRET_KEY` and `DATABASE_URL` in the shell first; `-e NAME` without a value passes them through without printing them.

Neon's free compute sleeps after 5 minutes idle. The first request after a pause can take a few extra seconds; the API Worker waits up to 45 seconds for the database to be ready.

## Step 2: R2 buckets, public domain and CORS

Media uses two R2 buckets. Admin uploads go to a private bucket, and published files are copied to a public bucket served at `media.<domain>`. Until all R2 settings are present, uploads and publishing return 503; the rest of the app still works.

1. In R2, create two buckets, e.g. `pythagoras-staging-private` and `pythagoras-staging-media`.
2. On the **media** bucket: Settings, then Custom Domains, then add `media.<domain>`. Leave the r2.dev URL disabled; the backend rejects `*.r2.dev` outside local development.
3. On the **private** bucket, set the CORS policy (Settings, then CORS Policy). The `ETag` exposure is required: without it, browser uploads fail at the finish step.

   ```json
   [{"AllowedOrigins": ["https://app.<domain>"], "AllowedMethods": ["PUT"], "AllowedHeaders": ["content-type"], "ExposeHeaders": ["ETag"], "MaxAgeSeconds": 3600}]
   ```
4. On the **media** bucket, set CORS for playback:

   ```json
   [{"AllowedOrigins": ["https://app.<domain>"], "AllowedMethods": ["GET", "HEAD"], "AllowedHeaders": ["range"], "MaxAgeSeconds": 3600}]
   ```
5. On the **private** bucket, add a lifecycle rule that deletes objects under the prefix `staging/` after 1 day. Never add a rule for the whole bucket.
6. Under R2, then Manage API tokens, create a token with **Object Read & Write** limited to these two buckets. Save the Access Key ID and Secret Access Key; they become `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY`.
7. Optional: so deleted public files also vanish from Cloudflare's cache, create an API token with only **Zone, Cache Purge** on the zone. Set it as `CLOUDFLARE_PURGE_API_TOKEN`, with the zone ID as `CLOUDFLARE_ZONE_ID`.

Presigned upload URLs use `https://<account-id>.r2.cloudflarestorage.com`, never the media domain. The frontend build needs that host (Step 6).

Cleaning up abandoned uploads is not scheduled. Run it weekly, or after testing uploads, with the image from Step 1:

```bash
docker run --rm --env-file backend.env --entrypoint python pythagoras-backend:dev manage.py dawah_storage_cleanup
```

## Step 3: Email sending

Use Resend for the test deployment: it is the provider the backend already supports. Its free tier covers testing, as long as each day's broadcasts stay under 100 emails.

|  | Resend | Cloudflare Email Service |
| --- | --- | --- |
| Status | Generally available | Public beta since April 2026 |
| Works with the code today | Yes (`EMAIL_TRANSPORT=resend`) | No; needs a new transport in `pythagoras/mail`, a small backend change |
| Free allowance | 100/day, 3,000/month | 3,000/month to any recipient, with Workers Paid |
| Beyond free | Pro $20/month for 50,000 | $0.35 per 1,000 |
| Duplicate-send protection | `Idempotency-Key` header, which the backend uses | Not documented; the backend's own delivery records would have to carry it |
| Sending limits | Documented | New accounts start on an unpublished daily quota |
| Domain | DNS anywhere | DNS must be on Cloudflare |

Sources: [Resend pricing](https://resend.com/pricing), [Resend idempotency](https://resend.com/docs/dashboard/emails/idempotency-keys), [Cloudflare Email Service pricing](https://developers.cloudflare.com/email-service/platform/pricing/) and [limits](https://developers.cloudflare.com/email-service/platform/limits/).

Before real broadcasts to the whole membership (1,000+ students), upgrade to Resend Pro. Resend is the chosen provider; Cloudflare Email Service is an option to revisit once it leaves beta, and switching would mean changing `EMAIL_TRANSPORT`.

Resend setup:

1. In Resend, go to Domains and add the domain (or a subdomain such as `mail.<domain>`). Choose a region near the users (Europe, Ireland).
2. Add the DNS records Resend shows (DKIM, SPF and the return-path MX) in Cloudflare DNS, with the proxy turned **off**. Wait until Resend shows the domain as Verified.
3. Add a DMARC record if the domain has none: TXT `_dmarc` = `v=DMARC1; p=none; rua=mailto:<admin mailbox>`.
4. Create an API key with **Sending access** for that domain only. It becomes the `RESEND_API_KEY` secret.
5. Set `DEFAULT_FROM_EMAIL` to an address on the verified domain, e.g. `Pythagoras <noreply@<domain>>`. If it is missing, every send fails with `INVALID_MESSAGE`. Optionally set `EMAIL_REPLY_TO` to a monitored inbox.

Keep `OUTBOX_REQUESTS_PER_SECOND=1`. Resend allows about 2 requests a second, and this leaves room for welcome emails.

## Step 4: Backend on Workers and Containers

One `wrangler deploy` from `pythagoras-backend/cloudflare` builds the Docker image, pushes it to Cloudflare and deploys the API Worker at `api.<domain>`. The container never runs migrations; Step 1 did that.

1. Install and log in. Docker must be running, because the deploy builds the image:

   ```bash
   cd pythagoras-backend/cloudflare
   npm ci
   npx wrangler login
   ```
2. On the deploy machine, edit `cloudflare/wrangler.jsonc`. Do not commit environment values.
   - Add the custom domain at the top level: `"routes": [{ "pattern": "api.<domain>", "custom_domain": true }]`
   - Replace the `vars` placeholders and add the R2 names (full list in the reference section):

   ```json
   "vars": {
     "PUBLIC_API_HOST": "api.<domain>",
     "ALLOWED_HOSTS": "api.<domain>",
     "CSRF_TRUSTED_ORIGINS": "https://api.<domain>",
     "CORS_ALLOWED_ORIGINS": "https://app.<domain>",
     "FRONTEND_BASE_URL": "https://app.<domain>",
     "DEBUG": "false", "TRUST_CLOUDFLARE_PROXY": "true", "SECURE_SSL_REDIRECT": "true", "WEB_CONCURRENCY": "2",
     "DEFAULT_FROM_EMAIL": "Pythagoras <noreply@<domain>>",
     "EMAIL_IDEMPOTENCY_NAMESPACE": "staging",
     "AUTOMATION_TIMEZONE": "Africa/Lagos",
     "R2_ACCOUNT_ID": "<account-id>",
     "R2_PRIVATE_BUCKET": "pythagoras-staging-private",
     "R2_PUBLIC_BUCKET": "pythagoras-staging-media",
     "R2_PUBLIC_DOMAIN": "https://media.<domain>",
     "R2_CORS_ALLOWED_ORIGINS": "https://app.<domain>",
     "JOB_ROLE": "job-probe"
   }
   ```

   `JOB_ROLE=job-probe` is for the first deploy only. Step 5 removes it.
3. Deploy. The first run uploads a \~75 MB image and can take several minutes:

   ```bash
   npx wrangler deploy
   ```
4. Set the secrets. Each command prompts for the value, so nothing lands in shell history:

   ```bash
   npx wrangler secret put SECRET_KEY
   npx wrangler secret put DATABASE_URL
   npx wrangler secret put RESEND_API_KEY
   npx wrangler secret put R2_ACCESS_KEY_ID
   npx wrangler secret put R2_SECRET_ACCESS_KEY
   ```

   Until `SECRET_KEY` and `DATABASE_URL` exist, the API answers `503 service_misconfigured`; that is expected.
5. Check the API. The first call starts the container, so allow up to a minute:

   ```bash
   curl -s https://api.<domain>/healthz/
   curl -s https://api.<domain>/readyz/
   ```

   Both must return `{"status": "ok"}`. If `/readyz/` returns 503, the database URL or its TLS settings are wrong (see Troubleshooting).
6. Create the first admin. Admins are ordinary accounts that are then promoted. Once Step 6 is live, register at `https://app.<domain>`, then promote the account:

   ```bash
   docker run --rm --env-file backend.env --entrypoint python pythagoras-backend:dev manage.py provision_admin --email <their email> --staff
   ```

   `backend.env` is a git-ignored file on the deploy machine with `SECRET_KEY`, `DATABASE_URL` and, for the storage cleanup, the R2 settings. Delete it, or keep it in a password manager, when done.

The Worker is also reachable at its `workers.dev` address, but requests there get 400 because that host is not in `ALLOWED_HOSTS`. Use `api.<domain>`.

## Step 5: Outbox job (Cron) for emails and automations

A one-minute Cron Trigger on the API Worker starts a short-lived job container. With `JOB_ROLE` unset, the job is `outbox-once`. It sends queued broadcast emails and runs the scheduled automations: weekly digests and event reminders in `Africa/Lagos` time. Each run stops within 4 minutes, and only one runs at a time.

1. Confirm the first-deploy probe passed. Run `npx wrangler tail`, wait for the next minute, and look for `job_run_succeeded` with role `job-probe`. A `job_run_failed` here means the database TLS settings are wrong (Step 1).
2. Delete the `"JOB_ROLE": "job-probe"` line from `vars` and deploy again:

   ```bash
   npx wrangler deploy
   ```
3. In `wrangler tail`, the next ticks should show `job_run_started` with role `outbox-once`, then `job_run_succeeded`.
4. As an admin, send a test broadcast to yourself under Communication, and confirm it arrives within about 2 minutes.

`JOB_ROLE` accepts only `outbox-once` or `job-probe`. Any other value stops the job and logs `job_misconfigured`, so check the spelling if emails stop going out.

This job role and the forwarding of all mail settings landed in backend [pull request 34](https://github.com/mssn-futa/pythagoras-backend/pull/34). Deploy from a `dev` commit at or after `cd98fc7`, where it was merged. Older commits only ever ran the probe and sent no broadcast email.

## Step 6: Frontend on Workers Static Assets

The React app is built once with the public origins baked in, then served as static files from `app.<domain>`. Cloudflare now recommends Workers Static Assets over Pages for new projects ([migration guide](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)), and the repo is already configured for it.

1. Check out and install:

   ```bash
   git clone -b dev https://github.com/mssn-futa/pythagoras-frontend.git && cd pythagoras-frontend
   npm ci
   ```
2. Create `.env.production.local` (git-ignored). Only public values belong here: they end up in files anyone can download, and the build fails if it finds something that looks like a secret.

   ```bash
   VITE_API_URL=https://api.<domain>
   PUBLIC_MEDIA_ORIGIN=https://media.<domain>
   R2_S3_PRESIGN_ORIGIN=https://<account-id>.r2.cloudflarestorage.com
   # Optional, Step 7:
   # VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX
   ```

   `VITE_API_URL` has no trailing slash and no `/api/v1`.
3. Build. This runs the Vite build, writes the security headers (`dist/_headers`) and scans the bundle for secrets:

   ```bash
   npm run build:cloudflare
   ```

   Never deploy the output of plain `npm run build`: it has no security headers.
4. Deploy to the staging Worker with the custom domain. `--old-asset-ttl` keeps the previous release's files for a day, so open tabs don't break:

   ```bash
   npx wrangler login
   npx wrangler deploy --env staging --domain app.<domain> --old-asset-ttl 86400
   ```
5. Open `https://app.<domain>`, then reload a deep link such as `https://app.<domain>/dawah`. It should load the app, not a 404.

If the API origin changes, rebuild and redeploy the frontend: the origin is baked in at build time. The backend's `CORS_ALLOWED_ORIGINS`, `FRONTEND_BASE_URL` and `R2_CORS_ALLOWED_ORIGINS`, and the R2 bucket CORS policies, must all name `https://app.<domain>` exactly.

## Step 7: Analytics (GA4)

Analytics is optional and off unless a measurement ID is set at build time. When it is on, the app asks each visitor for consent and loads Google's script only after a yes.

1. In Google Analytics, create a GA4 property. Under Admin, then Data streams, add a Web stream for `https://app.<domain>`.
2. Copy the measurement ID (`G-…`). It is public, not a secret.
3. Add `VITE_GA_MEASUREMENT_ID=G-…` to `.env.production.local`, then rebuild and redeploy (Step 6, steps 3–4). The build adds the Google hosts to the security policy automatically.
4. Open the app, accept analytics in the banner, and confirm the visit in GA4's Realtime report.

See `docs/analytics.md` in the frontend repo for the property settings checklist (data retention, IP handling).

## Smoke test checklist

Run this after every deploy. Use a phone and a laptop, and tick each item as it passes. Any failure goes to the team with the time, the page and a screenshot.

Platform

- [ ] `https://api.<domain>/readyz/` returns `{"status": "ok"}`
- [ ] `https://app.<domain>` loads; reloading a deep link (e.g. `/dawah`) still loads the app
- [ ] `wrangler tail` on the API Worker shows `job_run_succeeded` for `outbox-once` every few minutes

Student

- [ ] Register a new account; the welcome email arrives (check spam)
- [ ] Log out and back in; reloading the page keeps you signed in
- [ ] Browse dawah content: audio plays, documents open, images show
- [ ] Take a published quiz and see the result
- [ ] Edit your profile

Admin (an account promoted in Step 4)

- [ ] The admin area opens; a student account cannot open it
- [ ] Upload an audio file, a document and an image, then publish them; each appears for students from `media.<domain>`
- [ ] Create, publish and close a quiz; results show the student's attempt
- [ ] Create an event; it appears for students
- [ ] Send a broadcast to a small test group; it arrives, and its status reaches Sent
- [ ] Cancel a scheduled broadcast; its status shows Cancelled
- [ ] Turn on the event reminder automation; the reminder arrives before the test event, and its link opens the event page

Privacy

- [ ] If GA4 is on: no Google requests before consent (browser dev tools, Network tab), and the Realtime report shows the visit after you accept

## Updating, rollback and troubleshooting

To ship a new `dev` commit: pull, run migrations if any changed, deploy the backend, then rebuild and deploy the frontend.

```bash
cd pythagoras-backend && git pull && docker build --platform linux/amd64 -t pythagoras-backend:dev .
docker run --rm -e SECRET_KEY -e DATABASE_URL -e PYTHAGORAS_ALLOW_MIGRATE=yes pythagoras-backend:dev migrate
cd cloudflare && npx wrangler deploy
cd ../../pythagoras-frontend && git pull && npm ci && npm run build:cloudflare && npx wrangler deploy --env staging --domain app.<domain> --old-asset-ttl 86400
```

To roll back, run `npx wrangler deployments list`, then `npx wrangler rollback <version-id>` in the same folder. Rollback does not undo database migrations; make migrations backward-compatible, or restore from Neon's point-in-time history (6 hours on the free plan).

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| API returns `503 service_misconfigured` | `SECRET_KEY` or `DATABASE_URL` secret missing | `npx wrangler secret list`; set the missing one |
| `/readyz/` returns 503, or the probe logs `tls_required` or `sslmode_must_be_verify_full` | Database URL wrong, or TLS not `verify-full` | Use the pooled Neon URL ending `sslmode=verify-full&sslrootcert=system` |
| API returns 400 Bad Request | Hostname not in `ALLOWED_HOSTS` | Add `api.<domain>` to `ALLOWED_HOSTS` and redeploy |
| Browser console shows a CORS error on API calls | `CORS_ALLOWED_ORIGINS` doesn't match the app origin exactly | Set it to `https://app.<domain>` (no trailing slash) |
| Uploads fail at 100% or on "finalize" | Private bucket CORS lacks `ExposeHeaders: ["ETag"]` or the app origin | Fix the bucket CORS (Step 2) |
| Uploads and publishing return 503 | An R2 setting is missing or `R2_PUBLIC_DOMAIN` is an r2.dev URL | Set all R2 values (reference section) |
| Images or audio blocked in the browser | `PUBLIC_MEDIA_ORIGIN` or `R2_S3_PRESIGN_ORIGIN` wrong at frontend build time | Fix `.env.production.local`, rebuild, redeploy |
| Broadcasts stay queued | Cron job not running `outbox-once` | `wrangler tail`; remove or fix `JOB_ROLE`; deploy from a commit that includes PR 34 |
| Deliveries fail with `INVALID_MESSAGE` | `DEFAULT_FROM_EMAIL` missing or not on the verified domain | Set it and redeploy |
| Deliveries fail after \~100 in a day | Resend free daily limit | Wait a day, or upgrade to Resend Pro |
| Reminder emails have no event link | `FRONTEND_BASE_URL` not set | Set `https://app.<domain>` and redeploy |
| Login works but users are signed out on reload | API origin changed without a frontend rebuild | Rebuild the frontend with the right `VITE_API_URL` |

Known limits of this test setup:

- Login and registration rate limits are counted per container process, not across the whole deployment. They are looser than configured, which is acceptable for testing. A shared cache is needed before production.
- `dawah_storage_cleanup` runs only when someone runs it (Step 2).
- Promote `dev` to `main` and set up a separate production environment only after testing signs off.

## Environment variable and secret reference

Backend values are set on the API Worker: secrets with `wrangler secret put`, everything else in `vars`. The Worker passes each container only the names it needs. Frontend values are build-time and public.

| Name | Where | Secret | Example or rule |
| --- | --- | --- | --- |
| `SECRET_KEY` | Backend | Yes | Random 64+ characters; required |
| `DATABASE_URL` | Backend | Yes | Neon pooled URL with `sslmode=verify-full&sslrootcert=system`; required |
| `RESEND_API_KEY` | Backend | Yes | Resend sending-only key |
| `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | Backend | Yes | R2 token, Object Read & Write on both buckets |
| `CLOUDFLARE_PURGE_API_TOKEN` | Backend | Yes | Optional; Zone Cache Purge only; set together with `CLOUDFLARE_ZONE_ID` |
| `PUBLIC_API_HOST`, `ALLOWED_HOSTS` | Backend | No | `api.<domain>` |
| `CSRF_TRUSTED_ORIGINS` | Backend | No | `https://api.<domain>` |
| `CORS_ALLOWED_ORIGINS`, `R2_CORS_ALLOWED_ORIGINS` | Backend | No | `https://app.<domain>` |
| `FRONTEND_BASE_URL` | Backend | No | `https://app.<domain>`; must be https |
| `DEBUG`, `TRUST_CLOUDFLARE_PROXY`, `SECURE_SSL_REDIRECT` | Backend | No | `false`, `true`, `true` |
| `WEB_CONCURRENCY` | Backend | No | `2` |
| `EMAIL_TRANSPORT` | Backend | No | `resend` (default) |
| `DEFAULT_FROM_EMAIL` | Backend | No | `Pythagoras <noreply@<domain>>`; required for any email |
| `EMAIL_REPLY_TO` | Backend | No | Optional monitored inbox |
| `EMAIL_IDEMPOTENCY_NAMESPACE` | Backend | No | `staging`; different per environment |
| `OUTBOX_REQUESTS_PER_SECOND` | Backend | No | `1` (default) |
| `RESEND_TIMEOUT_SECONDS`, `WELCOME_EMAIL_TIMEOUT_SECONDS` | Backend | No | `30`, `10` (defaults) |
| `R2_ACCOUNT_ID` | Backend | No | Cloudflare account ID |
| `R2_PRIVATE_BUCKET`, `R2_PUBLIC_BUCKET` | Backend | No | Two different buckets |
| `R2_PUBLIC_DOMAIN` | Backend | No | `https://media.<domain>`; never r2.dev |
| `R2_UPLOAD_INTENT_TTL_SECONDS`, `R2_PREVIEW_TTL_SECONDS` | Backend | No | `900`, `300` (defaults) |
| `CLOUDFLARE_ZONE_ID` | Backend | No | Optional; zone of `media.<domain>` |
| `AUTOMATION_TIMEZONE` | Backend | No | `Africa/Lagos` |
| `AUTOMATION_CATCH_UP_DAYS`, `AUTOMATION_REMINDER_GRACE_SECONDS` | Backend | No | `1`, `900` (defaults) |
| `AUTH_REGISTER_RATE`, `AUTH_LOGIN_RATE`, `AUTH_REFRESH_RATE`, `AUTH_REFRESH_IP_RATE` | Backend | No | `5/min`, `10/min`, `10/min`, `300/min` (defaults) |
| `JOB_ROLE` | Backend | No | Unset (`outbox-once`), or `job-probe` for the first deploy |
| `VITE_API_URL` | Frontend build | No | `https://api.<domain>`; no trailing slash |
| `PUBLIC_MEDIA_ORIGIN` | Frontend build | No | `https://media.<domain>` |
| `R2_S3_PRESIGN_ORIGIN` | Frontend build | No | `https://<account-id>.r2.cloudflarestorage.com` |
| `VITE_GA_MEASUREMENT_ID` | Frontend build | No | `G-…`; optional |

The deploy machine's Cloudflare login (or `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` in CI) is never given to the app. Every name is documented in each repo's `.env.example`.
