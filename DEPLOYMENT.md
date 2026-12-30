# Deployment

## Current status

There is no application build, Supabase configuration, migration, or Edge
Function in this repository. No deployment has been attempted, and no live
Supabase credentials were used. This repository is not currently deployable
as a working game or backend.

## Future deployment checklist

1. Add the approved frontend, package manifest, lockfile, tests, and CI checks.
2. Add reviewed, ordered migrations and test them on a disposable/non-production
   database. Confirm RLS behavior with anonymous, user, and admin test cases.
3. Implement and test Telegram verification and each explicit admin operation.
   Keep owner identity and bot credentials in server-side secret storage.
4. Configure frontend project URL and anon/publishable key as public build
   configuration. Do not configure service-role keys or bot secrets in the
   frontend host.
5. Back up the target database and follow `MIGRATION_GUIDE.md` before applying
   migrations to a shared project.
6. Deploy only the reviewed Edge Functions and frontend. Verify function
   logs do not disclose tokens or raw authentication payloads.
7. Smoke-test sign-in, authorization boundaries, expected RLS denials, and
   admin access on the deployed non-production environment before promotion.

Do not report a successful deployment or operational Supabase backend until
the relevant environment has been tested directly.
