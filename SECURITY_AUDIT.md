# Security audit

## Scope and result

The read-only repository audit found only `README.md` in the initial commit.
The reported migrations, 11 database tables, Edge Functions, TypeScript
database types, Supabase client, Telegram helper, environment template, and
`App.tsx` are absent. No package manifest or application/tooling configuration
is present either.

No concrete vulnerability could be established from the available source.
This is not a security approval: database access, RLS, authentication, admin
authorization, and secret handling could not be evaluated. Nothing in this
repository establishes that Supabase is operational.

## Required controls before handling real users

- Verify Telegram Mini App `initData` server-side using the documented
  Telegram HMAC-SHA256 procedure. Parse and validate the signed data, compare
  signatures using a timing-safe method, and reject stale `auth_date` values.
- Derive identity only from successfully verified signed data; never accept a
  client-supplied Telegram ID as authenticated identity.
- Treat usernames as display data only, never as authorization credentials.
- Keep `BOT_TOKEN`, `OWNER_TELEGRAM_ID`, and Supabase service-role credentials
  in server-only secret storage. Never return them to a client or log them.
- Enforce owner access on every admin operation server-side using the
  verified Telegram ID and `OWNER_TELEGRAM_ID`. Deny by default and do not
  permit requests to set or impersonate the owner identity.
- Enable RLS on every user-data table. Add narrowly scoped policies and
  verify anonymous, authenticated, cross-user, and admin access separately.
- Review grants, foreign keys, uniqueness/check constraints, indexes,
  triggers, Realtime publication membership, and migration ordering once the
  schema is provided.
- Add tests for invalid/tampered/expired Telegram data, owner and non-owner
  requests, malformed bodies, and denied table access before deployment.

These are requirements for future implementation, not claims that the
controls currently exist.
