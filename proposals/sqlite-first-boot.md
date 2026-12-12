# SQLite-first boot and host-provided storage for ZuZu

## Goal

A fresh ZuZu checkout can start with a local SQLite database and complete the normal account creation and sign-in flow. Hosted apps keep their Supabase path and can supply their storage driver or connection at server startup. Keep ZuZu’s schema and auth behavior.

## Before implementation

- Trace standalone ARK’s SQLite bootstrap and the Seravanna host’s Supabase wiring. Identify how each loads configuration, initializes storage, and supplies a connection to the runtime. Use those as reference patterns.
- Inventory ZuZu’s direct Supabase calls. Identify the minimum account, role, and session or verification operations needed by the current auth flow. Document which features still require Supabase after this slice.

## First implementation slice

1. Make the documented development command work from a clean checkout. The current `start` script references an untracked launcher.
2. Add a server boot seam that accepts a host-supplied storage driver or explicit backend configuration. Standalone development defaults to SQLite at a documented path. An explicitly selected backend with incomplete configuration stops with a clear error. Hosted production requires an explicit backend selection.
3. Move the auth flow onto a small storage interface and implement it for SQLite and Supabase. Keep the existing hosted auth behavior and configuration compatible. Store SQLite migrations in version control and initialize an empty database through the normal boot path. Document the schema prerequisites for the existing Supabase path.
4. Require real JWT signing secrets for hosted deployments. Any local development credential setup must be scoped to local development and allow sessions to persist across restarts when configured to do so.
5. Run an auth smoke test in CI through the normal server entry point.

## Acceptance criteria

- A fresh checkout can install dependencies, start locally using the documented command, create an account, sign in, and reach a protected route. Access is denied before sign-in.
- Local users and roles persist after restart. Reapplying migrations does not recreate accounts or lose data.
- The same core auth checks run against an explicitly configured Supabase driver using an isolated test database. Existing hosted callers continue using their configured backend.
- An explicit backend or driver failure never silently opens a local database. A supplied driver can be exercised with a fixture without reaching Supabase.
- Document which routes and features are available on SQLite. Features still requiring Supabase report that clearly when unavailable.

## Out of scope

Porting every feature to SQLite, splitting the whole repository into packages, and implementing a downstream software update mechanism. This slice establishes a boot and storage boundary that can support a reusable ZuZu base later.
