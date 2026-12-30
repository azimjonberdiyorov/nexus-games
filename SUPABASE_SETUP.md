# Supabase setup

## Current state

This repository has no Supabase migrations, Edge Functions, database types,
application code, or `supabase/config.toml`. No Supabase project has been
connected or verified. The setup below is preparatory; it does not provision
or modify a project.

## Before provisioning

1. Decide and review the game data model, expected table list, relationships,
   access rules, and admin operations. Do not infer the reported 11-table
   schema from this repository; it is not present.
2. Create a non-production Supabase project for initial development. Keep
   production credentials out of local files and source control.
3. Install and pin the Supabase CLI using the team's approved toolchain.
4. Add and review the initial migrations before linking or applying anything.

## Client configuration

Copy `.env.example` to the frontend's local environment file only after the
frontend build tool and Supabase client are added. Set the project URL and
publishable/anon key there. These values are browser-visible and must not be
treated as authorization secrets; database access must be constrained by RLS.

Never put `BOT_TOKEN`, `OWNER_TELEGRAM_ID`, or a service-role key in client
code, browser environment variables, logs, or committed files. Once reviewed
Edge Functions exist, configure server-only secrets through the Supabase
secrets interface/CLI. Do not paste secret values into shell history or docs.

## Verification

There is currently no code or project configuration to verify. Do not claim
authentication, RLS, Realtime, migrations, or deployment works until each has
been tested against an explicitly selected non-production project.
