# Changelog

All notable changes to `@yawlabs/lemonsqueezy-webhook-sink` are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.7] -- 2026-12-23

### Changed
- Maintenance release; no changes since v0.2.6.

## [0.2.6] -- 2026-12-21

### Changed

- **TypeScript `^7.0.2` -> `^7.1.2`** (devDependency; this repo has no oam launcher and no floor scripts). `tsc --noEmit` clean, `biome` lint clean, `npm run build` exit 0, all 85 tests pass across the suites.

## [0.2.5] -- 2026-11-29

### Changed

- **README: LemonSqueezy is shutting down, and the README now says so.** LemonSqueezy stopped accepting new stores on 2026-11-16 and stops processing transactions, renewals included, on 2027-03-31 ([migration guide](https://docs.lemonsqueezy.com/migration)). The sink keeps working until then and nothing in `src/` changes. Its webhook contract was rechecked against the current docs on 2026-11-29 and still matches: HMAC-SHA256 hex digest of the raw body in `X-Signature`, `meta.event_name` in the body, success only on `200`, up to three retries with exponential backoff. The sink stores any `event_name` without an allow-list, so all 17 current event types, `customer_updated` and `affiliate_activated` included, need no code change.
- **`better-sqlite3` moves from `^12.9.0` to `^13.2.0`.** 13.x is the first line built on N-API and ships prebuilt binaries inside the package, `win32-arm64` included, so `prebuild-install` and a per-Node-version rebuild are gone. Nothing changed in the API this server uses (`engines` is still `node >= 22`). This repo skips 13.1.0, which upstream marks as not viable because its Windows ARM64 build was broken.
- **`hono` moves from `^4.13.18` to `^4.13.23` and `@hono/node-server` from `^2.1.7` to `^2.1.11`.** `npm audit` was already clean, and none of the advisories fixed in this range reach this server. hono's GHSA-656w-x92q-369m needs arbitrary HTTP method names (HTTP/2 or `method-override`), and this server is HTTP/1.1 with no `method-override`. GHSA-586x-c76g-h528 is in `except()` and GHSA-mhwf-w6q6-q58w is Bun-only. @hono/node-server's GHSA-8wcc-wqxr-28qp and GHSA-qhm2-7mpr-ghjp need the `websocket` option, which `serve()` is not given. The floors go up anyway so that a consumer cannot resolve an advised version.
- **Toolchain: TypeScript `^6.0.3` -> `^7.0.2` (the native compiler), Biome `^2.4.13` -> `^2.6.9`, `@types/node` `^26.0.1` -> `^26.6.11`.** TypeScript 7 emits the same `.js` for `src/` as 6.0.3 (diffed file by file), and only the source maps differ. `biome.json` now uses `"$schema"` 2.6.9 and `"preset": "recommended"`, replacing the `"recommended": true` that Biome 2.6 deprecates. Do not run `biome migrate` for this change. In 2.6.9 it rewrites `"recommended": true` as `"preset": "none"`, which silently turns off every lint rule. That was measured: a file containing `debugger;` passes lint under `"none"` and fails under `"recommended"`.
- Verified on these versions under Node 26.13.1 on Windows ARM64: `tsc --noEmit` is clean, all 85 tests pass across 8 suites, and the built server boots, answers `GET /healthz` with 200 and stores a signed `customer_updated` delivery.

## [0.2.4] -- 2026-11-11

### Security

- **`@hono/node-server` moves from `^2.0.10` to `^2.1.3` and `hono` from `^4.13.5` to `^4.13.11`, the first versions patched for GHSA-rmxm-3fg6-px4f and GHSA-5r4p-p66f-jhc7; `npm audit` is clean again.** The lockfile resolves `@hono/node-server` 2.1.7 and `hono` 4.13.18. Both advisories are the same flaw: `serveStatic` decoded the request path a second time, letting a crafted static path bypass middleware. This server never loads `serveStatic`, so it was not exposed, but both are runtime dependencies and the raised floors keep consumers from resolving an advised version.

## [0.2.3] -- 2026-09-16

### Changed
- test: cover the gaps surfaced by /yaw-coverage

## [0.2.2] -- 2026-09-15

### Security

- **`hono` moves from `^4.6.0` to `^4.13.5` and `@hono/node-server` from `^2.0.4` to `^2.0.10` -- the first versions patched for every open advisory against them -- and `npm audit` is clean again (it reported 2 moderate findings covering 11 advisories).** The lockfile moves `hono` 4.12.26 -> 4.13.7 and `@hono/node-server` 2.0.5 -> 2.1.1; `better-sqlite3` stays at 12.11.1. Both are runtime dependencies, so the raised floors reach every install of this package, not just this repo's toolchain: nothing is bundled (`dist/` is plain `tsc` output with bare imports, and there is no shrinkwrap), so a fresh `npx` or `npm i` already resolves the patched versions today, but the old ranges still admitted every advised version, and an existing npx cache, global install or consumer lockfile stays on one until a release with the new floors forces re-resolution. Of the eleven advisories, only GHSA-crvj-82cr-hjcx (the query parser read parameters after the URL fragment) touches an API this server uses: `c.req.query()` on `GET /events`, which sits behind the `WEBHOOK_SINK_ADMIN_TOKEN` bearer check (404 when unset), has no cache middleware in front of it, and makes no security decision on its parameters. The one observable change is that query parsing now stops at `#` -- a literal `#` does reach Hono through the Node adapter, so `GET /events?limit=1#&since=7` used to be a 400 (`limit` parsed as `1#`) and now parses as `limit=1`. The other nine `hono` advisories (GHSA-xgm2-5f3f-mvvc AWS API Gateway adapter, GHSA-w62v-xxxg-mg59 `css` `cx()`, GHSA-hvrm-45r6-mjfj and GHSA-f23p-vx2j-j53r `jsx` context and `memo()`, GHSA-8j4g-w8fx-2239 `cors`, GHSA-54fx-42gc-7vw4 `languageDetector`, GHSA-79qm-7rj5-m7r9 `proxy`, GHSA-g6gw-c38x-mqfc `parseBody()` dot notation, GHSA-gqvv-2mrq-wpjv `toSSG()`) and the `@hono/node-server` one (GHSA-9mqv-5hh9-4cgg, memory leak on an aborted WebSocket handshake) are in modules or options this server never loads: it uses `Hono` routing, `bodyLimit`, `c.req.text()` / `header()` / `query()` / `param()` and `c.json()` / `c.text()`, and `serve()` is called without a `websocket` option, so the upgrade listener that leaks is never wired. Verified on the new versions: `tsc --noEmit` clean, 64/64 tests across 7 suites, and the built server boots and answers `GET /healthz` 200.

## [0.2.1] -- 2026-09-14

### Changed

- npm and MCP Registry listing metadata: homepage, bugs URL and keywords
- `release.sh` writes a `## [x.y.z]` changelog entry for every release -- promoting `[Unreleased]` when it has content, otherwise generating one from the commit subjects since the previous tag -- keeps Keep-a-Changelog compare links current where a file uses them, and takes the GitHub release notes from that entry instead of from `git log` subjects. Before this, a release with nothing under `[Unreleased]` got no entry at all (0.2.0 below is backfilled), and every GitHub release page showed raw commit subjects.

## [0.2.0] -- 2026-09-13

Tooling and docs only -- `src/` is untouched across the range, so the published package (`files: ["dist/", "schema.sql"]`) carries no behavior change.

### Added

- **`scripts/lint.mjs`, which `npm run lint` and `lint:fix` now route through (#19).** Some `@biomejs/cli-win32-arm64` builds crash on any real check -- measured: 2.5.4 exits 139, while 2.4.16, 2.5.13 and the 2.5.1 this repo installs run correctly -- and nothing cheap tells a good build from a bad one, since the broken one still answers `--version`. On Windows ARM64 the script provisions the x64 build of the same version into `node_modules/.cache/` and runs it under emulation; on every other host it is a passthrough to the platform binary. The version comes from `package-lock.json` (what the repo installs), not from `biome.json`'s `$schema`, which only says what the config validates against. The exit code is Biome's own, so a non-zero result from `release.sh` step 1 is a real finding -- and with no CI in this repo, it is the only lint signal before `npm publish`. Escape hatches: `YAWLABS_BIOME_BIN=<path>` and `YAWLABS_BIOME_NATIVE=1`.
- **README: a "Follow @TokenLimitNews on X" badge**, added to the top badge row (#18) and then moved to the bottom, under License, so the description leads on npm and GitHub (#21).

### Changed

- **`release.sh` promotes `[Unreleased]` to `## [<version>] -- <date>` before the bump commit and stages `CHANGELOG.md` in it.** The script never touched the heading before, so documented work accumulated under `[Unreleased]` while shipped versions went out with no entry of their own -- the cause of the backfilled entries in this file. The separator is detected from the existing headings rather than hardcoded, and `assert_changelog_promoted` fails the release when a version has no entry while `[Unreleased]` still has content.
- **`release.sh`: the `SKIP_LINT` comment rewritten** to stop asserting things that are not true of this repo -- there is no CI to "catch lint regressions anyway", and the crash the hatch worked around is a per-build Biome defect, not the npm run-script wrapper (#19). The hatch itself is unchanged and remains a last resort.
- **`biome.json` `$schema` 2.5.0 -> 2.5.1**, matching the Biome version `package-lock.json` installs, so editor validation and the linter agree (#20).
- **CHANGELOG: the missing 0.1.8 entry backfilled**, reconstructed from the release range and checked against the shipped code rather than paraphrased from commit subjects.

## [0.1.9] -- 2026-08-23

### Fixed
- **The test suite is bounded by `--test-timeout`, so a hang cannot wedge a release.** `node:test` has no default per-test timeout, so a test awaiting an event that never arrives runs forever -- and `npm test` runs unattended inside `release.sh`, which turns a wedged release rather than a failed one. 300000ms is deliberately generous (files measure ~7.5s worst case) and converts an infinite hang into a reported failure. Note the flag is per-FILE until Node 24, and requires Node >= 20.11.0.

## [0.1.8] -- 2026-07-21

Maintenance only -- `src/` is untouched across the range, so the published package (`files: ["dist/", "schema.sql"]`) carries no behavior change. Runtime dependency ranges are unchanged too; only the lockfile and one dev-dependency floor moved.

### Added

- **`CODEOWNERS` at the repo root (`* @jeffyaw`)** for SOC 2 compliance. The wildcard rule gives every path a named owner, so review requests auto-assign and an auditor has one file to point at for "who approves changes here" instead of having to reconstruct it from commit history. Landed 2026-06-15, five weeks ahead of the rest of this release. Root is one of the three locations GitHub reads for this file, so it survives the `.github/` removal below -- nothing in the commit suggests that was the reason for the placement. Not listed in `files`, so it does not ship in the npm tarball.

### Changed

- **`@types/node` bumped `^25.6.0` -> `^26.0.1` (major, devDependency)**; the resolved version moved 25.9.3 -> 26.0.1 and pulled `undici-types` `7.24.6` -> `8.3.0` with it (the `@types/node` range on that package widened from `>=7.24.0 <7.24.7` to `~8.3.0`). `engines.node` stays at `>=22`, leaving the type surface four majors above the supported floor -- a gap that predates this bump, since `^25.6.0` was already three above. Safe here because `src/` imports only long-stable builtins (`node:crypto`, `node:fs`, `node:path`, `node:url`, `node:os`, `node:test`, `node:assert/strict`) and nothing Node 26-only. Verified under the new types: `tsc --noEmit` clean, 64/64 tests pass across 7 suites.
- **Runtime dependencies moved by lockfile only:** `@hono/node-server` 2.0.4 -> 2.0.5, `better-sqlite3` 12.10.0 -> 12.11.1, `hono` 4.12.25 -> 4.12.26. The declared ranges (`^2.0.4`, `^12.9.0`, `^4.6.0`) are untouched and `package-lock.json` is not published, so consumers see no floor change and resolve exactly what they resolved on 0.1.7.
- **`@biomejs/biome` 2.5.0 -> 2.5.1**, also lockfile-only -- the existing `^2.4.13` range already covered it. Carries its eight `@biomejs/cli-*` platform packages along.

### Removed

- **`.github/dependabot.yml`, and with it the `.github/` directory entirely.** This stops live automated dependency PRs rather than cleaning up a dead file: the config was still opening them on its declared weekly-Monday npm schedule right up to the removal (#12 on 2026-06-15, #13 and #14 on 2026-06-22, #15 and #16 on 2026-06-29), and the three bumps merged in this release came from it. Note the commit subject -- "remove GitHub Actions workflows and dependabot config" -- overstates the diff on the Actions half: no workflow file was left to remove, 0.1.2 having deleted all of them when releases moved to a local-only `release.sh` flow, and 0.1.5 having dropped the orphaned `github-actions` updater. The npm updater was the only thing still under `.github/`. #16 is the last Dependabot PR merged into this repo to date.

## [0.1.7] -- 2026-06-13

Maintenance only -- no runtime or API changes; internal config and doc cleanups.

### Changed

- **`tsconfig.json` `module`/`moduleResolution`: Node16 -> NodeNext** to match the `>=22` engine floor. Emitted output is unchanged -- the code already uses explicit `.js` import extensions.

### Fixed

- **`biome.json` `$schema`** bumped to 2.5.0 to match the installed Biome (the 2.x migration had pinned 2.4.13).
- **`schema.sql` comment** aligned: the inline `event_key` note now matches the actual fallback hash (`event_name + data.type + data.id + data.attributes.created_at`), consistent with the file header and `handler.ts`.

## [0.1.6] -- 2026-06-13

Dependency maintenance. The published change is the `@hono/node-server` major bump; the server was boot-tested under it.

### Changed

- **`@hono/node-server` bumped 1.19.14 -> 2.0.4 (major).** This is the HTTP adapter `src/index.ts` boots via `serve()`. Verified the server starts and `GET /healthz` returns 200 under 2.x. `hono` (4.12.25) and `better-sqlite3` (12.10.0) also moved up by patch; dev tooling (`@biomejs/biome` 2.5.0, `@types/node` 25.9.3) by minor.

### Fixed

- **`.gitignore` now ignores SQLite WAL sidecars** (`*.db-shm`, `*.db-wal`). The store runs in WAL mode, so running the app left two untracked files the prior `*.db` / `*.db-journal` patterns missed.

## [0.1.5] -- 2026-06-13

Maintenance. The only change to the published package is the Node engine floor; the rest is repo hygiene.

### Changed

- **`engines.node` raised from `>=20` to `>=22`.** Node 20 reached end-of-life, so the supported floor moves up to the current active LTS.

### Removed

- Stale leftovers from the 0.1.2 move to a local-only release flow (none are in the published package): the orphaned Dependabot `github-actions` updater, the dead CI-handoff branch in `release.sh`, and the unused `test:ci` npm script.

## [0.1.4] -- 2026-06-13

Dependency maintenance. No changes to the runtime HTTP contract or behavior -- every bump type-checks clean and passes the full test suite.

### Changed

- **Runtime dependencies bumped:** `hono` 4.12.14 -> 4.12.23 (patch) and `better-sqlite3` 11.10.0 -> 12.9.0 (major; API-compatible for the prepared-statement and `pragma`/`exec` surface this package uses).
- **Dev/build toolchain bumped:** `typescript` 5.9.3 -> 6.0.3, `@types/node` 22.19.17 -> 25.6.0, and `@biomejs/biome` 1.9.4 -> 2.4.13. The Biome 2.x bump required migrating `biome.json` to the 2.x schema (top-level `organizeImports` moved under `assist.actions.source`).

### Fixed

- **Line endings normalized via `.gitattributes`** (`* text=auto eol=lf`). Files now check out as LF regardless of `core.autocrlf`; previously Biome (which expects LF) flagged formatting on files Git had rewritten with CRLF on Windows checkouts.

## [0.1.3] -- 2026-06-02

Testability refactor plus release-script hardening. No runtime behavior change.

### Added

- **Unit tests for the boot-time env validators** (`parsePort`, `requireEnv`) -- port range/format rejection and required/blank-value handling.

### Changed

- **`parsePort` and `requireEnv` extracted into `src/env.ts`** from `index.ts`, so they can be unit-tested without triggering `index.ts`'s import-time side effects (reading env, opening the DB, starting the HTTP server, registering signal handlers).
- **`release.sh`: `SKIP_LINT=1` escape hatch** for the MINGW64-ARM64 `npm run` segfault, and the confirmation prompt is now TTY-gated so non-interactive runs proceed instead of hanging.

### Fixed

- **`release.sh` tag-drift guard.** The script refuses to push if origin already has the version tag pointing at a different commit (rewound tag / parallel-release race), rather than letting `git push --follow-tags` silently skip the tag and link a GitHub release to a stale commit. The guard compares dereferenced tag-object SHAs, so resuming an interrupted release no longer false-aborts.

## [0.1.2] -- 2026-05-28

Release-pipeline change: moved from GitHub Actions to a local-only release flow. No changes to the published package.

### Changed

- **Removed all GitHub Actions workflows** (`ci.yml`, `release.yml`, and unused siblings). Releases now run entirely from the workstation via `release.sh` -- lint, build, test, version bump, tag, npm publish, and GitHub release creation -- authenticated with a local npm automation token. CI-on-tag-push is no longer part of this repo's flow.

## [0.1.1] -- 2026-05-15

Hardening pass before active use. No breaking changes to the happy-path HTTP contract; behavior changes are limited to error responses on previously-loose input.

### Added

- **1 MB body-size limit on `POST /webhook`** via Hono's `bodyLimit` middleware. Oversized bodies return 413 before the HMAC is computed -- attackers can't make the sink buffer arbitrary payloads.
- **`/healthz` now pings the DB** via a cached `SELECT 1` prepared statement. Returns 503 if the handle is unhealthy instead of falsely reporting OK.
- **PORT validation** at startup -- the process refuses to boot with a non-integer or out-of-range port rather than silently binding to NaN.
- **Bounded shutdown timeout** (10s force-exit fallback) so a stuck connection during `SIGTERM`/`SIGINT` no longer hangs the process indefinitely.
- **`ls_sink_*` MCP tool bridge.** The companion [@yawlabs/lemonsqueezy-mcp](https://github.com/YawLabs/lemonsqueezy-mcp) 0.10.0 ships `ls_sink_events_list`, `ls_sink_event_mark_processed`, and `ls_sink_stats` that talk to this sink over HTTP using `LEMONSQUEEZY_SINK_URL` + `LEMONSQUEEZY_SINK_ADMIN_TOKEN`.
- Tests covering the new 413 / 503 / 400-on-bad-since-or-limit paths, the timing-safe-compare same-length branch, the admin-disabled body-leak check, and the `EventStore.ping()` happy/closed cases.

### Changed

- **Admin bearer check is now timing-safe.** `timingSafeEqual` on equal-length byte buffers; falls through to 401 on length mismatch. Matches the discipline already used in `verify.ts` for the HMAC compare.
- **Admin-disabled response is now a plain `404 Not Found`** with no informative body. Previously returned `{"error":"admin endpoints disabled"}`, which leaked the fact that an admin surface exists. Indistinguishable from any unknown route to an unauthenticated caller.
- **`GET /events` rejects non-finite or negative `since`/`limit` with 400** and a JSON error body. Previously silently returned an empty result for `?since=abc` etc., which made the failure mode invisible to consumers with a typo.
- **`EventStore` prepared statements are cached on the instance** rather than re-prepared on every call. Reduces GC pressure under sustained load.
- **`release.sh` now creates annotated tags** (`git tag -a -m`) and pushes with `--follow-tags` instead of `--tags`. Matches the YawLabs annotated-tag rule -- lightweight tags would be silently skipped by `--follow-tags`.

### Fixed

- **`schema.sql` header comment** corrected to describe the actual dedupe key (`event_id` alone when present, else SHA-256 hash of `event_name | data.type | data.id | data.attributes.created_at`). Previously said "event_name + custom_data.event_id" which didn't match the handler.
- **`README.md`** now lists the full response-code matrix for `POST /webhook` (200/400/401/413) and notes that the admin endpoints return 404 indistinguishably from unknown routes when no token is configured.

## [0.1.0] -- 2026-04-20

Initial release.

### Added

- **HMAC signature verification** (`src/verify.ts`) using `createHmac("sha256", ...)` + `timingSafeEqual`. Length-checks before comparing to avoid leaking info to mismatched signatures of different length.
- **SQLite event store** (`src/store.ts`) with WAL mode. `event_key UNIQUE` constraint makes `insert()` an atomic dedupe -- duplicate deliveries return the existing `id` with `duplicate: true` and do not write.
- **Stable dedupe key** (`src/handler.ts`). Prefers `meta.custom_data.event_id` when the sender provides one; otherwise SHA-256 of `event_name | data.type | data.id | data.attributes.created_at`, which is stable across LemonSqueezy's "same event retried" deliveries because the payload doesn't change between retries.
- **HTTP endpoints** via Hono (`src/app.ts` + `src/index.ts`):
  - `POST /webhook` -- HMAC-verified ingress. Always returns 200 for both new and duplicate events so LemonSqueezy doesn't needlessly retry a duplicate.
  - `GET /healthz` -- liveness.
  - `GET /events?since=<ts>&type=<name>&limit=<n>` -- pull interface for consumers. Admin-token gated.
  - `POST /events/:id/processed` -- mark an event consumed. Admin-token gated.
  - `GET /stats` -- totals for monitoring. Admin-token gated.
- **Safe admin default.** When `WEBHOOK_SINK_ADMIN_TOKEN` is unset, the admin endpoints return 404 rather than being exposed unauthenticated.
- **Graceful shutdown** on `SIGTERM`/`SIGINT` -- closes the HTTP server and the SQLite handle.
- **`createApp({ store, signingSecret, adminToken })` factory** (`src/app.ts`), extracted from `src/index.ts` so the Hono app can be constructed in tests without starting a real HTTP server.
- End-to-end HTTP tests in `src/app.test.ts` exercising every endpoint via `app.fetch()`.
- Release pipeline (`.github/workflows/release.yml` + `release.sh`) -- tag `vX.Y.Z` to publish via the org-level `NPM_TOKEN` secret.
- CI across Node 20 and 22. Biome lint, TypeScript strict, `node --test`.

[0.1.7]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.7
[0.1.6]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.6
[0.1.5]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.5
[0.1.4]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.4
[0.1.3]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.3
[0.1.2]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.2
[0.1.1]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.1
[0.1.0]: https://github.com/YawLabs/lemonsqueezy-webhook-sink/releases/tag/v0.1.0
