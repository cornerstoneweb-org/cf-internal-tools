# CF Internal Tools

Read `docs/privacy.md` before adding any data, table, file or feature. The
short version, which is not optional:

- Everything in this repo and on the Pages site is public, sign-in or not.
- Personal or staff-only data lives only in Supabase behind RLS, never in
  `content.js`, `config.js`, JSON, PDFs, images, comments or commit messages.
- Every new table: RLS on, per-role policies, explicit GRANTs in the same
  migration, nothing for `anon`, tested signed out / as staff / as the role
  owner, then run the security advisor.
- Personal tables default to "own rows only" plus a named role.
- No secrets except the publishable key. Private files go in a private
  Storage bucket.
- When unsure whether something is public, treat it as private and ask Ryan.

Other conventions: `docs/conventions.md`. Architecture: `docs/architecture.md`.
Sheldon copies changes over from cf-internal-tools-preview and pushes here only after Ryan says "ship it".

## Work only: nothing from Ryan's personal life (Ryan's rule, 2026-12-08)
This is a Cornerstone Fellowship work repo. Nothing from Ryan's personal life goes in it: no family
members' names, kids' school or grades, health, home address, personal email or phone, personal
photos, household money, or personal projects and their names. That covers code, content, test data,
placeholders, comments, commit messages, pull requests, database rows and screenshots. Use neutral
placeholders ("Sample Staff"). Commit only as the church identity (`cfrbicker`, CF email). If you find
anything personal here, don't copy it anywhere; flag it to Ryan (or Sheldon). Staff and member data
follow the privacy rules in this file, which are separate from this one.
