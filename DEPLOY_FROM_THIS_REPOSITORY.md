# Deploy the updated BriefReady application

This repository contains the full existing Next.js application, Round 3 improvements, public assets, tests, lockfile, SQL migrations and development history. Deploy from the repository root. The application is not inside a `studio` subdirectory here.

Destination: [Dheekshith-1818/Breafready](https://github.com/Dheekshith-1818/Breafready). `main` contains the updated website; `feat/round3-development` preserves the development branch. This copy retains the original project's history and attribution. The original repository and its production site remain separate.

## 1. Check the source locally

Use Node 24 and the pnpm version pinned in `package.json`.

```sh
git clone https://github.com/Dheekshith-1818/Breafready.git
cd Breafready
pnpm install --frozen-lockfile
pnpm lint
pnpm test
pnpm build
pnpm typecheck
pnpm start --hostname 127.0.0.1 --port 3001
```

Open `http://127.0.0.1:3001`. Guest projects work without registration. Account collaboration and external AI need the existing owner's service configuration. Source code alone does not transfer access to a Supabase project, Gemini credentials or Vercel settings.

For local service configuration, copy `.env.example` to the ignored `.env.local`, fill the relevant values privately and rebuild/restart. Keep `APP_ORIGIN=http://127.0.0.1:3001` for that local server. Never commit a populated environment file.

## 2. Import into Vercel when ready

Select this GitHub repository with the following settings:

- Production branch: `main`.
- Framework preset: Next.js.
- Root directory: repository root (`./`).
- Node.js: 24.x (also pinned in `package.json` to keep builds on the tested major).
- Install command: `pnpm install --frozen-lockfile`.
- Build command: `pnpm build`.
- Output directory: framework default. Do not set it to `dist` or `out`.

The pinned pnpm version and lockfile are included. Add `ENABLE_EXPERIMENTAL_COREPACK=1` to the Vercel build environment so it uses `pnpm@11.25.0` from `package.json` rather than inferring an older pnpm from the lockfile format. [Vercel Corepack configuration](https://vercel.com/docs/builds/configure-a-build#corepack), [Node versions](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions) and [package manager configuration](https://vercel.com/docs/package-managers) describe these hosting settings. Importing or connecting a production branch can deploy it; perform that hosting action only when the owner is ready to publish.

## 3. Set environment values privately

Use Vercel's environment variable settings. Copy values from the existing authorized BriefReady services; actual credentials are deliberately absent from this repository.

- `APP_ORIGIN`: the exact chosen HTTPS website origin, without a trailing slash. Replace the localhost value for hosting.
- `NEXT_PUBLIC_SUPABASE_URL`: the existing BriefReady Supabase project URL.
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`: that project's modern `sb_publishable_…` key. The current browser integration expects this format.
- `GEMINI_API_KEY`: the existing provider key, server-only, when enabling the AI features.
- `GEMINI_MODEL`: the existing owner-approved model available on that provider project. The repository includes the Round 2 Flash-Lite allowlist fix, but an allowlist entry does not establish current provider access or free entitlement.
- `GEMINI_LIVE_MODEL`: the existing approved live model when using BriefVoice. Its route currently accepts `models/gemini-4-live` (or the same ID without `models/`). Verify access on the configured project before advertising voice availability.
- Keep `AI_PRIMARY_PROVIDER=gemini`, `AI_FALLBACK_PROVIDER=none`, `AI_ALLOW_PAID_MODELS=false` and `APINEX_ENABLED=false`.

The public Supabase URL/key are needed at build time as well as for server account routes. Provider keys must never use a `NEXT_PUBLIC_` name. This application does not need a Supabase service-role key or database password. Environment changes require a new deployment to take effect; see [Vercel environment variables](https://vercel.com/docs/environment-variables).

If the provider key is absent or unavailable, manual guest editing/export remains available; this is not a successful live AI/voice verification. Configure preview deployments with their own exact origin and callbacks rather than silently pointing all previews at the production origin.

## 4. Preserve the existing Supabase project

Copying the repository does not require recreating the database. Reconcile the hosted migration history against `supabase/migrations/`; do not blindly replay migrations on an existing project. This Round 3 update adds no database migration.

Before testing Auth on a new hostname, the service owner must allow its exact HTTPS `/account` and `/recover` callbacks. Preserve the original site's callback entries. Change the primary Auth Site URL only as part of an approved hosting switch, since the existing site may still depend on it. Keep email confirmation and the existing private-schema/RPC security controls. See [Supabase redirect configuration](https://supabase.com/docs/guides/auth/redirect-urls).

## 5. Verify the deployed result

After an owner-authorized deployment, verify the homepage, `/api/health`, guest Describe → Clarify → Review, copying/export, source quotations and layout. Health indicates process liveness only. Use disposable identities for account recovery, client invitations, independent approvals and cross-account isolation. Exercise provider failure recovery and test human speech in the advertised languages before claiming those integrations work on the new hostname.

`ROUND3_TEST_RESULTS.md` records 88 passing unit/integration tests and the local/CI browser checks for the application update. Live multilingual quality, this revised hosted collaboration flow, native PDF/DOCX generation, guest visual persistence and durable cross-instance AI quotas remain documented limitations. This repository is prepared for deployment setup; copying it does not remove those release gates.

Use `DEPLOYMENT.md` for the existing backup/rollback and release procedure. No production deployment, database operation or paid service is performed by publishing this source copy.
