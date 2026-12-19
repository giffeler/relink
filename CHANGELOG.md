# Changelog

## 0.2.11 - 2026-12-19

- Update Zod to 4.6.7 and refresh Astro, its Node adapter, Vitest and affected transitive dependencies across the workspace and examples.
- Reuse the workspace dependency policy for the isolated package test.

## 0.2.10 - 2026-12-19

- Keep untitled Grokipedia articles with usable introductions in the competition for a match. They cannot become destinations or justify a missing-topic draft. Close competitors and matching search labels still require review.
- Distinguish incomplete candidate retrieval, unavailable search, missing sections and local scoring failures in diagnostics and the admin UI.
- Record unchanged encyclopedia destinations as rechecks. Log the result, status and reason of separate destination checks so an archive rate limit remains visible alongside a broken original.
- Page through history with indexed counts for unfiltered and narrow requests. Broad filters retain only the requested page during scanning.

## 0.2.9 - 2026-10-24

- Reject oversized local scorer responses and timeouts immediately before destroying the HTTP stream. This closes a Node 24 event-order race detected by the cross-version CI matrix; a late response end cannot resolve a rejected request.

## 0.2.8 - 2026-10-24

- Add optional local CPU semantic matching over a Unix socket, with offline model integrity checks, resource limits and no paid inference fallback.
- Discover Wikipedia canonical titles, redirects and typo candidates; search Grokipedia title and full-text indexes before scoring verified article evidence.
- Require corroborating title/alias evidence, language, fragments and a clear candidate margin for automatic changes. Preserve uncertain cases for editorial review and remove automatic rules when revalidation becomes inconclusive.
- Persist candidate decisions and scores in link details and history; retain published paragraph context for conservative source-title repair.
- Prepare missing-article suggestion drafts only after successful searches. Opening Grokipedia and marking a draft submitted are explicit editorial actions; the plugin never submits an article-generation request.
- Retain the existing matching provider when no local service is configured. Node-only local matching is opt-in.

## 0.2.7 - 2026-10-24

- Read Grokipedia's visible article-body TTS spans as paragraph evidence while retaining language, canonical identity, content-overlap and section checks.
- Retry previously rejected Grokipedia candidates on the regular healthy-link schedule instead of permanently caching a negative result.
- Log Grokipedia discovery outcomes and rejection reasons, and include the effective feature setting in completed-run diagnostics.
- Treat missing Grokipedia targets separately from temporary provider failures.
- Apply three/seven-day backoff to repeated unverifiable responses even when the server keeps supplying a short `Retry-After`; retain a longer server-requested delay.
- Verify installed-package storage, scheduler and admin integration on both production EmDash 1.3.1 sites. The historical automated compatibility matrix remains unchanged.

- Record maintainer-confirmed compatibility with EmDash 1.3.0 on 2026-10-15. The existing automated matrix and package peer dependencies cover 0.38.0 through 0.42.0; this is a documentation-only update.

## 0.2.6 - 2026-09-28

- Test EmDash and matching admin packages from 0.38.0 through 0.42.0; add an explicit compatibility matrix and use 0.42.0 in development and installation fixtures.
- Use a single GET for ordinary checks and inspect complete HTML up to 2 MiB by default, with a configurable ceiling of 4 MiB. Preserve HTTP status and final URL when the body exceeds the limit.
- Persist host-wide cooldowns after HTTP 429 and HTTP 503 with `Retry-After`, including redirected destinations and archive providers. Retain prior link evidence when a scheduled check is deferred.
- Back off repeated inconclusive checks to one, three and seven days, while respecting explicit retry times and keeping blocked links out of automatic archive eligibility.
- Recognize Cloudflare challenge headers regardless of HTTP status and support a configurable crawler identity with an operator contact URL.

## 0.2.5 - 2026-09-23

- Add compatibility with EmDash and `@emdash-cms/admin` 0.39.0.
- Update the dependency and package-install test fixtures, including the patched devalue release.

## 0.2.4 — 2026-09-18

- Verify native-plugin compatibility with EmDash and `@emdash-cms/admin` 0.38.0, including SQLite/D1 persistence, scheduling, installed-package SSR and admin integration.
- Record correlated maintenance starts, completions, failure stages, scan batches, commands and link outcomes through EmDash's logger. Add optional Node JSON Lines files with size-based rotation and restricted permissions.
- Keep URL paths, query strings, article content and raw exception messages out of operational logs. Log-destination failures do not interrupt maintenance.
- Wait for all in-flight checks before reporting a failed batch; preserve the previous successful completion time and original error when persistence fails.
- Fix CI setup by reading the pnpm version from `package.json`.

## 0.2.3 — 2026-09-15

- Add compatibility with EmDash 0.38.0.

## 0.2.2 — 2026-09-10

- Show the original URL for every history event, with a keyboard-accessible action to open link details.
- Correct history pagination so legacy events receive the matching target metadata. Preserve original URLs in new history records without requiring a migration.
- Label replacement destinations separately and localize event counts in English and German.
- Prepare package metadata and installation guidance for the first npm release.

## 0.2.1 — 2026-09-10

- Support explicit content route aliases, including trailing-slash and legacy article routes, without duplicating link occurrences.
- Revalidate publication and source links when rendering through an alias.
- Update the development and isolated-install TOML dependency to the patched release.

## 0.2.0 — 2026-09-10

- Introduce the Relink Noncommercial License 1.0 for otherwise unlicensed additions and changes, with free noncommercial use and separate commercial agreements through gekko mbH.
- Preserve the original 0.1.0 MIT notice and all existing permissions in the MIT baseline. This transition does not retroactively restrict commercial use of that material.
- Add commercial-licensing guidance, a contribution-rights policy, and third-party licensing notices.
- Update release metadata to distinguish the licensing transition from the MIT release. No link-maintenance functionality changes.

## 0.1.0 — 2026-09-10

- Initial native EmDash 0.37.0 plugin and Astro output integration.
- Published-link indexing, shared checks, persistent scheduling and review history.
- Verified Wayback recovery and optional conservative Grokipedia matching.
- Manual destinations, exclusions and persistent undo exceptions.
- English/German admin pages, dashboard/editor extensions and scoped RTL settings.
- Strict TypeScript declarations, runtime validation, SQLite/D1 tests and installation examples.

This version is built and distributed from the source repository. npm publication and production deployment are separate release steps.
