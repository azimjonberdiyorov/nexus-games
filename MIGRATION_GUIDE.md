# Migration guide

## Existing state

No SQL migration files or Supabase project configuration exist in this
repository. There is therefore no migration history to apply, compare, or
roll back. Do not treat this guide as authorization to change a live database.

## Safe introduction order

1. Agree on the schema and access model. Record table ownership, relationships,
   constraints, RLS policies, grants, triggers, and Realtime needs.
2. Add a new, timestamped migration for the agreed baseline. Do not rewrite
   or renumber migrations after they have been applied to any shared database.
3. Review the SQL and generated types in a pull request. Confirm the migration
   is additive and has no unintended destructive statements.
4. Apply to a disposable local or non-production database first. Inspect the
   resulting schema and run RLS/security tests.
5. Back up the target and obtain deployment approval before applying to a
   shared or production project. Record the migration version and outcome.

Until that review is complete, do not run `supabase db push`, `supabase db
reset`, or ad-hoc SQL against a live project.

## Rollback and recovery

Prefer a reviewed forward corrective migration over undoing an applied
migration. For changes that could lose or transform data, take and verify a
backup before deployment and document a tested restore procedure for the
specific project. Do not use a destructive rollback as a substitute for
recovery planning. No rollback SQL is supplied because no schema or migration
history exists here.
