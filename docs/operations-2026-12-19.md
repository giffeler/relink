# Production review, 19 December 2026

Space and GPT were running EmDash 1.8.0 and Relink 0.2.9. Both now run Relink 0.2.10. The local CPU scorer remains available to both service accounts over a Unix socket with network access disabled for the scorer. Article retrieval still uses the host HTTP bridge. No paid inference or external topic submissions were used.

## Retained maintenance logs and inventory

The review covers the logs retained from 12 November 18:21 UTC on Space and 11 November 08:28 UTC on GPT through 19 December 12:30 UTC, before deployment. Counts of targets are per site. The same destination on two sites counts twice.

| Metric                                |  Space |    GPT |
| ------------------------------------- | -----: | -----: |
| Paired maintenance runs               | 52,924 | 54,958 |
| Link checks                           |  3,274 |  4,027 |
| Grokipedia discoveries                |     90 |     30 |
| Published documents checked           |    253 |    321 |
| Indexed link occurrences              |    753 |    857 |
| Active targets                        |    684 |    781 |
| Healthy originals                     |    542 |    685 |
| Unverifiable originals                |    101 |     81 |
| Broken originals                      |     41 |     15 |
| Broken originals with archive rules   |     10 |      9 |
| Broken originals without replacements |     31 |      6 |

Every retained start had a completion. Space also had one completion at the start of its retained log without a corresponding start. There were no malformed log records, failed runs, overdue targets or discrepancies between the latest logged checks and stored outcomes. The largest interval between run starts was 200.208 seconds. Independent extraction from published content reproduced every indexed occurrence without stale or missing records.

Access blocks (121), rate limits (33), response size limits (20), soft errors (5), authentication (2) and an unsupported response (1) account for the 182 unverifiable originals. One rate-limited original retains an archive rule. Of the 37 broken originals without a replacement, 24 returned HTTP 404, seven had connection failures, five timed out and one had a DNS failure. Prioritize the 404s for editorial review. The four Wikipedia 404s are Baffle (fluid), Psychological effects of spaceflight, Isolation and loneliness, and Convergence of algorithms. Their proposed corrections lacked sufficient evidence for automatic repair.

## Matching and public output

Five consecutive GPT discoveries reported an unavailable search for Explainable artificial intelligence. Both search endpoints responded successfully during investigation. A secondary article had no visible heading. Version 0.2.10 keeps such an article in the comparison if it has usable introductory text. It cannot be selected or justify a missing-topic draft. A similar label or close score still blocks automatic selection. The acceptance thresholds remain unchanged.

The scheduled GPT worker then selected [Explainable artificial intelligence](https://grokipedia.com/page/Explainable_artificial_intelligence) for [Unsolved challenges in AI](https://gpt.gekko.de/posts/unsolved-challenges-in-ai-2024). The score was 0.848, the runner-up scored 0.753 and the untitled alternative scored 0.577. A scheduled Space recheck of SpaceX Merlin confirmed the existing rule and logged a check instead of a new application. Separate replacement probes now also log their result, reason and HTTP status independently of the original.

| Post-deployment result         | Space | GPT |
| ------------------------------ | ----: | --: |
| Wikipedia targets              |    18 |   6 |
| Matched automatically          |     6 |   1 |
| Pending review                 |    10 |   3 |
| Missing-topic drafts           |     2 |   2 |
| Public pages checked           |    26 |  13 |
| Grokipedia link occurrences    |     9 |   1 |
| Retained Wikipedia occurrences |    12 |   5 |
| Archive occurrences            |    13 |   9 |

All 39 pages returned HTTP 200. All 49 expected links were present and replaced originals were absent. All seven Grokipedia destinations had valid article evidence. Wayback returned HTTP 429 on the first direct archive probe. The host cooldown prevented further requests. The rendered archive links were verified, but current availability of the 20 snapshots remains unconfirmed.

Dynamic stability fell from 0.790 in October to 0.775 for five weekly checks, below the 0.780 cutoff. Richard Christopher Carrington scored 0.779. These are candidates for individual review. Machine learning has competing candidates. The four draft topics remain Dietrich Dörner, Light Verse (short story), Spaceflight-associated neuro-ocular syndrome and Bioastronautics. A bounded search cannot prove absence.

## History performance and deployment

On the same Space SQLite backup, the first unfiltered 50-row admin history request took 86.615 seconds with 0.2.9 and 0.931 seconds with 0.2.10. The first and last IDs and the total agreed. History reads fell from 370 batches containing 36,931 entries to one batch containing 50 entries plus a count. These were single measurements. Filters matching more than 50 but fewer than all link IDs still scan history for the total, retaining only the requested page.

Local type checks, lint, build, 135 tests and 12 installed-package browser tests passed. The Validate Relink GitHub workflow was manually disabled and remained disabled. Both host builds, peer checks, compatibility tests, migration checks, EmDash doctor and SQLite quick checks passed. Both homepages returned 200 and anonymous admin requests returned 302. Table digests for posts, pages and revisions match the backups.

Source commit `6892faf`, Space `42baf07` and GPT `6c3c5cc` were pushed to main. Both sites use the same vendored package with SHA-256 `1b86a2fa957fb97c544a5655ea24e8840b1164d6ecd8341c0db529060f6ff2b8`. No package was published to npm. Unrelated site changes were preserved and excluded from the commits. Frozen lockfile checks passed for the staged site manifests. Backups and deployment records are in `/var/backups/relink-20261219`. Previous builds remain under `/var/www/.relink-{space,gpt}-0.2.10-previous`.

Both host dependency audits reported two moderate semver advisories before and after deployment and no high or critical findings. A separate query of the repository's open Dependabot alerts returned 85 records. All three critical records were classified as development dependencies (cross-spawn, Vite and proxy-addr). Of 21 high records, 19 were classified as development dependencies. The other two referred to the same Zod advisory in the manifest and lockfile (GHSA-mrhx-c7xc-m3w5). The repository pins 4.5.4. Both sites override Zod 4 and resolve 4.6.7 from the installed plugin, above the 4.6.6 fix. Update the repository dependencies before distributing a standalone release and review the host semver overrides separately.

## Dependency remediation with 0.2.11

The follow-up on 19 December replaced the earlier audit baseline. Relink commit `4a6605e` updates Zod to 4.6.7 and refreshes the build, test and example dependencies. The workspace and the clean package-install fixture share dependency overrides. Local pnpm audit findings dropped from 99 to zero across the workspace. The isolated package installation also had zero findings. GitHub independently marked all 85 original Dependabot alerts as fixed, including all three critical alerts. No alerts were dismissed.

The type check, lint, 135 tests, package build, isolated scheduled maintenance run, 12 browser tests and Cloudflare example build passed locally. The manually disabled validation workflow remained disabled.

Space `c253045` and GPT `217a448` use the same vendored 0.2.11 package (SHA-256 `b2230900ac8bfd3ebd9e66ac210e6a13a14eb361f718fc1276a8949efad6760b`). Both sites resolve semver 6.3.2 and 7.8.6 within their original major lines, with Zod 4.6.7 verified from the plugin. Each site went from two moderate pnpm audit findings to zero. GitHub marked both original alerts in each site repository as fixed. There were no open alerts across the three repositories at verification time.

The site builds, test scripts, peer checks, frozen lockfiles, migration checks and EmDash doctor passed. The public check found all 49 expected links on 39 pages. Posts, pages and revisions matched the pre-update backups. Recovery files and verification logs are under `/var/backups/relink-sec-20261219`. The previous builds are in the respective `{space,gpt}/previous` subdirectories. Both scheduled workers completed a run on 0.2.11 after restart. No npm publication was made.
