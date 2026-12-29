# Changelog

All notable changes to the Cairn documentation site are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/). Dates are
ISO-8601. The site version tracks the Cairn release it documents.

## [Unreleased]

## [0.8.3] — 2026-12-29

A release of the site only; it still documents Cairn core v0.8.1.

### Fixed
- The menu of small screens (the button at the top left) shows in dark
  mode. The blur of the navbar kept it within the navbar's height, where it
  could not be seen.

## [0.8.2] — 2026-12-29

A release of the site only; it still documents Cairn core v0.8.1.

### Added
- A snapshot for 0.8.1, which is now what the site shows at `/`: the
  multisport block and the event page were only under "Next" before. The
  release notes of 0.8.0 link to `/0.8.0/`.

## [0.8.1] — 2026-12-29

Documents Cairn core v0.8.1 (workers and SDKs stay at v0.8.0) and the
native app cairn-kmp 0.3.2. No snapshot of its own: the pages under `/`
describe it, the 0.8.0 snapshot stays.

### Added
- Release notes for core 0.8.1.
- Using Cairn → Activities, "Multisport events": the block of an event in
  the activity list and the page of an event (core 0.8.1).

### Changed
- Self-host → Docker: the compose configurator pins core v0.8.1 with the
  workers of v0.8.0.
- Clients → Native app: what recording gained in cairn-kmp 0.3.2 (warm-up,
  hints, notification actions, auto-pause, cues, data fields, Bluetooth
  sensors, review before upload, offline map). Also in the 0.8.0 snapshot.
- Clients → Native app: recording on Android (cairn-kmp 0.3.0), the scope
  it needs, and the compatibility rows for 0.2.x and 0.3.x. Also in the
  0.8.0 snapshot.

## [0.8.0] — 2026-12-27

Documents Cairn core v0.8.0 with the provider workers strava v0.8.0 /
garmin v0.8.0 and the SDKs v0.8.0. Covers core 0.7.6 and 0.7.7, which have
no snapshot of their own.

### Added
- Using Cairn → Activities: "Multisport events" (one activity per leg, the
  transition type, where events come from).
- Using Cairn → Importing activities: "What an uploaded file keeps" (laps,
  pauses, sport, recordings without a position, multisport files).
- Architecture → Provider contract: the multisport fields and the transition
  type in §5.
- Self-host → Providers → Garmin: "Multisport".

### Changed
- Release notes: 0.8.0, 0.7.7 and 0.7.6. The 0.7.5 entry links the frozen
  0.7.5 docs.
- Self-host → Overview: "Upgrading to 0.8.0" (core and workers together,
  migration 00078, accounts flagged for a new login).
- Self-host → Docker Compose: the configurator defaults to v0.8.0 for core
  and both workers.
- Architecture → Workers: the SDKs at 0.8.0.
- Snapshot 0.8.0.

### Fixed
- Build tooling: the high `npm audit` findings published since 0.7.5
  (GHSA-42h4-gpjh-8xhf and GHSA-67qx-9g9r-35qr in `domutils`,
  GHSA-wp8c-jm64-5g84 in `parse5`) are cleared by overriding both packages
  to their patched versions. Neither ships in the site.

## [0.7.5] — 2026-12-05

Documents Cairn core v0.7.5 with the provider workers strava v0.7.2 /
garmin v0.7.1 (unchanged).

### Changed
- Release notes: 0.7.5 (the web app's banner for an unreachable server,
  failed requests no longer shown as success, the first-run development
  setup). The 0.7.4 and 0.7.3 entries link the frozen 0.7.4 docs.
- Self-host → Overview: "Upgrading to 0.7.5" (the banner probes
  `/api/version` after a `502`, `503` or `504`).
- Self-host → Docker Compose: the configurator defaults to core v0.7.5.
- Snapshot 0.7.5.

### Fixed
- Build tooling: critical and high `npm audit` findings cleared by
  overriding `websocket-driver`, `cross-spawn` and `tar`.

## [0.7.4] — 2026-11-27

Documents Cairn core v0.7.4 (and 0.7.3, which has no snapshot of its own)
with the provider workers strava v0.7.2 / garmin v0.7.1.

### Changed
- Release notes: 0.7.3 (Go 1.27.4 security fixes) and 0.7.4 (server streams
  work over HTTP). The 0.7.1 and 0.7.2 entries link their frozen docs.
- The bundled object store is Silo (`pgsty/silo`), the community-maintained
  MinIO fork, in the Compose configurator, the Kubernetes page and the
  storage section, since `minio/minio` can no longer be pulled. NATS follows
  core's dev stack to 2.15.3.
- Self-host → Overview: "Upgrading to 0.7.4" (the streaming fix, swapping
  the MinIO image on an existing install).
- Self-host → Docker Compose: the configurator defaults to core v0.7.4 with
  strava v0.7.2 / garmin v0.7.1.
- Snapshot 0.7.4.

## [0.7.2] — 2026-11-07

Documents Cairn core v0.7.2 with the provider workers strava v0.7.1 /
garmin v0.7.1 (unchanged).

### Changed
- Integrations → MCP: the endpoint is an OAuth-protected resource with its
  own protected-resource metadata; tokens must be issued for `/mcp`.
- Integrations → OAuth: resource indicators (RFC 8707).
- Self-host → Overview: "Upgrading to 0.7.2" (migration 00076, MCP clients
  sign in once more).
- Release notes: 0.7.2. Compose configurator: core v0.7.2 with the 0.7.1
  workers.
- Snapshot 0.7.2.

## [0.7.1] — 2026-11-07

Documents Cairn core v0.7.1 with the provider workers strava v0.7.1 /
garmin v0.7.1 and the provider SDKs (Go, Python) v0.7.1.

### Added
- Architecture → Provider contract: metric event keys (data-type, reserved
  and provider-namespaced), `value_json`, the `external_id` dedup rule, and
  that a metric ref must name an account the result's pool serves.
- Architecture → Workers: the published provider SDKs; "Write your own
  provider" starts from them.
- Using Cairn → Metrics: the Health page's All metrics section.

### Changed
- Self-host → Overview: "Upgrading to 0.7.1". Release notes: 0.7.1.
- Snapshot 0.7.1.

### Fixed
- Compose configurator: a core-only patch offered worker images that do not
  exist (0.6.1 asked for strava and garmin v0.6.1). Versions whose worker
  tags differ from core's map them explicitly.

## [0.7.0] — 2026-11-05

Documents Cairn core v0.7.0 with the provider workers strava v0.7.0 /
garmin v0.7.0. The first tag that includes 0.6.1, which has no tag of its
own.

### Changed
- Architecture → Provider contract: `provider_meta` in the manifest (MUST for
  pools that link accounts), the pre-0.5 job subjects and lookup responder
  removed, creds reply fields, blob key rules, `import_metrics` on a
  schedule, the webhook path is the worker key, and the pool-side OAuth
  exchange (`cairn.oauth.<provider>.<pool>.exchange`).
- Self-host → Configuration: object storage is required;
  `CAIRN_STORAGE_DRIVER=none` is the opt-out. New "Choosing a store" section
  (MinIO, Garage, managed buckets) and the CORS rule browser uploads need.
  The configurator's "None" storage option emits the opt-out.
- Self-host → Providers and Administration: the admin provider registry
  endpoints, permission table, Strava webhook URL.
- Self-host → Overview: "Upgrading to 0.7.0". Release notes: 0.7.0.
- Snapshot 0.7.0.

### Fixed
- Build tooling: `joi` and `follow-redirects` past the audit advisories.

## [0.6.1] — 2026-10-30

Documents Cairn core v0.6.1 with the provider workers strava v0.6.0 /
garmin v0.6.0 (unchanged). Not tagged; first included in the v0.7.0 tag.

### Changed
- Release notes: 0.6.1. Compose configurator: core v0.6.1.
- The frozen 0.6.0 native-app page links the storage section
  version-relatively.
- Snapshot 0.6.1.

## [0.6.0] — 2026-10-29

Documents Cairn core v0.6.0 with the provider workers strava v0.6.0 /
garmin v0.6.0.

### Added
- Self-host → Docker Compose: a configurator that writes
  `docker-compose.yml` and `.env` for the chosen providers, proxy, storage,
  worker auth and email.
- Self-host → Administration; Using Cairn → Account & security and Health &
  athlete metrics.
- Clients → Native app (experimental): cairn-kmp 0.1, compatibility, install
  channels, sign-in, what an instance needs.
- Release notes page: one entry per core release with the worker releases,
  upgrade pointers and changelog links; linked from the footer, the version
  dropdown and the versions page.

### Changed
- Self-host → Providers is a category: an overview (enrollment, NATS
  auth-callout, worker management, permission template) and one page each
  for the Strava and Garmin workers.
- Integrations → OAuth: per-family scopes and the device authorization grant.
  Configuration: storage public endpoint, device grant.
- Native segments and custom best-effort windows, reimport previews, photo
  variants and signed content URLs.
- Self-host → Overview: "Upgrading to 0.6.0"; image tags v0.6.0.
- Snapshot 0.6.0.

### Fixed
- The pre-0.5 job subjects are still granted at 0.6.0; the pages no longer
  say they were removed.
- Titled admonitions use the `:::type[Title]` syntax, which Docusaurus 3
  renders; fixed in every snapshot.

## [0.5.1] — 2026-10-25

Documents Cairn core v0.5.1 with the provider workers strava v0.5.0 /
garmin v0.5.0 (unchanged).

### Added
- Architecture → Worker routing: job and result flows as Mermaid diagrams.

### Changed
- Sidebar categories are expanded by default.
- License allowlist: EPL-2.0 (elkjs) and Unlicense (robust-predicates), both
  pulled in by Mermaid.
- Snapshot 0.5.1.

## [0.5.0] — 2026-10-25

Documents Cairn core v0.5.0 with the provider workers strava v0.5.0 /
garmin v0.5.0.

### Changed
- Architecture → Provider contract, Pipeline, Workers: job routing per worker
  pool (core ADR 0006). Jobs, results and lookups use per-pool subjects; one
  pool is one provider app with one connection per provider account; the
  `worker_pools` registry; per-app rate budgets via the token's `app_id`;
  release, dataset and parser versions; the archive holds every parser
  input; the release compatibility rule from 1.0.
- Self-host → Providers: the pool-scoped permission template.
- Self-host → Overview: "Upgrading to 0.5.0" (core first, migrations
  00064–00066, re-parse of sources imported before 0.5.0).
- Snapshot 0.5.0.

## [0.4.0] — 2026-10-21

Documents Cairn core v0.4.0 with the provider workers strava v0.4.0 /
garmin v0.4.0.

### Added
- Using Cairn → Gear: provider gear, pending records, aliases.
- Architecture → Provider contract: the `import_gear` job and GEAR events.

### Changed
- Self-host → Overview, Kubernetes, Providers: images pinned to v0.4.0;
  "Upgrading to 0.4.0" (workers need core 0.4.0; existing gear is kept).
- Snapshot 0.4.0.

## [0.3.6] — 2026-10-20

Documents Cairn core v0.3.3 with the provider workers strava v0.3.2 / garmin
v0.3.2 (unchanged). Replaces 0.3.5, whose tag name became unusable on GitHub
after a release object was published and withdrawn; same content.

### Changed
- Favicon is the Cairn icon from cairn-core (SVG with PNG, ICO and
  apple-touch-icon fallbacks) instead of the Docusaurus default.
- Navbar logo uses the same Cairn icon as the favicon.
- Snapshot 0.3.6.

## [0.3.4] — 2026-10-19

Documents Cairn core v0.3.3 with the provider workers strava v0.3.2 / garmin
v0.3.2.

### Changed
- All repository links and image references point to the `opencairn-org`
  GitHub organization and `ghcr.io/opencairn-org`.
- Self-host → Overview, Kubernetes, Configuration, Providers: core pinned to
  v0.3.3, workers to v0.3.2; "Upgrading to 0.3.3" (the image registry move).
- Snapshot 0.3.4.

## [0.3.3] — 2026-10-15

Documents Cairn core v0.3.2 with the provider workers strava v0.3.1 / garmin
v0.3.1.

### Changed
- Self-host → Providers: any well-formed provider type (1–48 of
  `[a-z0-9_-]`) can be enrolled, not only `strava` and `garmin`; the admin
  sets it on the enrollment, and `providers` in the enrollment list are
  suggestions. The worker's configuration is `CAIRN_WORKER_NAME` plus the
  token from the admin. New section "Other providers": account linking for a
  new provider still needs core support.
- Architecture → Provider contract: the admin-set, format-checked provider.
- Self-host → Overview, Kubernetes, Configuration: core pinned to v0.3.2;
  "Upgrading to 0.3.2".
- Snapshot 0.3.3.

## [0.3.2] — 2026-10-15

Documents Cairn core v0.3.1 with the provider workers strava v0.3.1 / garmin
v0.3.1.

### Changed
- Self-host → Providers: both workers enroll with
  `CAIRN_WORKER_ENROLLMENT_TOKEN`; the Garmin section documents the token, and
  the static NATS user workaround for Garmin is gone (a short note keeps
  user/password for servers without the auth-callout). The auth-callout
  nats.conf drops the placeholder nkey user, which only Strava v0.3.0 and
  earlier need.
- Self-host → Overview, Kubernetes, Providers: worker images pinned to strava
  v0.3.1 and garmin v0.3.1; the Compose sketch passes one enrollment token per
  worker; upgrading to 0.3.1 covers the worker versions.
- Getting started: the Garmin worker's `CAIRN_WORKER_ENROLLMENT_TOKEN`.
- Architecture → Workers: auth-callout issues a provider-scoped user JWT.
- Snapshot 0.3.2.

## [0.3.1] — 2026-10-15

Documents Cairn core v0.3.1 with the provider workers strava v0.3.0 / garmin
v0.3.0.

### Added
- Self-host → Providers: NATS auth-callout setup (the nats.conf with the
  `auth_callout` block and the shared `CAIRN` account, the core settings, the
  static user for the Garmin worker) and the "re-enroll required" note.
- Self-host → Configuration: `CAIRN_NATS_AUTH_CALLOUT` and
  `CAIRN_NATS_WORKER_ACCOUNT`.
- Self-host → Overview: upgrading to 0.3.1.

### Changed
- Self-host → Providers: worker enrollments require `provider`; the API
  example and field list include it.
- Self-host → Kubernetes: the hardening steps for NATS auth now produce a
  working setup; core is pinned to v0.3.1.
- Snapshot 0.3.1.

## [0.3.0] — 2026-10-15

Documents Cairn core v0.3.0 and the provider workers strava v0.3.0 / garmin
v0.3.0.

### Added
- Self-host → Configuration: `cairn config help`, the request limits (4 MiB
  per Connect message, upload and attachment body caps, 1 MiB JSON and
  webhook bodies) and the outbound address guard with the ranges it refuses.
- Self-host → Providers: the NATS permission template auth-callout grants to
  enrolled workers, and the Garmin image's non-root user (uid/gid 10001) with
  the `/data` ownership note for mounted volumes.
- Self-host → Overview: upgrading from 0.2.x.
- Architecture → Pipeline: the full subject list and how core and the Strava
  worker pick JetStream or core NATS publish per subject.
- Versioned docs snapshot `0.3.0`.

### Changed
- Self-host → Configuration: only `CAIRN_`-prefixed variables are read, and an
  empty required variable fails startup; `CAIRN_NATS_URL=` disables NATS.
- Self-host: the Compose sketch, `docker run` examples and the Kubernetes
  image pins reference core, Strava and Garmin v0.3.0 instead of `latest`; the
  bundle's own pins lag behind and are overridden in `kustomization.yaml`.
- Architecture → Provider contract: job consumers filter on the exact
  `cairn.jobs.<job_type>.<provider>` subject, workers stay within the
  permission template, and publishes are routed per subject.
- Getting started: Go 1.27, and the Garmin worker runs with uv.

### Fixed
- `CAIRN_STORAGE_PRESIGN_TTL` and `CAIRN_STORAGE_TRANSFER_EXPIRY_DAYS`
  describe what the server uses them for, and the Garmin worker defaults for
  `CAIRN_WORKER_INSTANCE_ID`, `CAIRN_GARTH_HOME` and `CAIRN_PROTO_PATH` match
  its configuration, as does the Strava worker's instance id.

## [0.2.6] — 2026-10-15

Documents Cairn core v0.2.6 and the provider workers strava v0.2.4 / garmin
v0.2.2.

### Added
- Self-host → Providers: `POST /api/admin/worker-enrollments/{id}/prolong`,
  and the optional JSON bodies of revoke and prolong.
- Versioned docs snapshot `0.2.6`.

### Changed
- Self-host → Providers: a request body that is not valid JSON is answered
  with `400`; leaving the body out still works.
- `npm run check` gates every change and deploy: Prettier, ESLint, the full
  site build, dependency audit, licenses, gitleaks. Node is pinned in `.nvmrc`
  and npm install scripts are disabled.
- The deploy workflow pins its actions by commit and keeps no credentials on
  disk.

### Fixed
- The enrollment example uses the path and body the server accepts, the
  Garmin worker defaults match its configuration, and the export routes are
  named `export.gpx` / `.tcx` / `.fit` plus `export/options`.
- `CAIRN_STRAVA_CLIENT_ID`, `CAIRN_STRAVA_CLIENT_SECRET` and
  `CAIRN_NATS_STREAM_RETENTION_DAYS` are gone from the reference; nothing
  read them.
- Self-host → Kubernetes lists all twelve manifests and the Garmin token store
  volume.

### Security
- Build dependencies updated within their ranges; npm overrides lift
  `serialize-javascript` to 7.x, `uuid` to 11.x and `tinypool` to 2.x, which
  the bundler and the dev server pin below their patched releases.

## [0.2.5.1] — 2026-09-11

Site only, no content change: a version switch in the navbar (with an "All
versions" entry), the `/versions` overview page, and clearer banners on older
snapshots. The newest release is the default everywhere.

## [0.2.5] — 2026-09-11

Documents Cairn core v0.2.5 and the provider workers strava v0.2.3 / garmin
v0.2.1.

### Added
- Using Cairn: the page becomes **Activities, filters & heatmap** — the heatmap
  view (`/heatmap`), its shared filter bar, the `GET /api/activities/heatmap`
  request and its 5000-activity ceiling, and "Regenerate map snapshot" on the
  Manage page.
- Versioned docs snapshot `0.2.5`.

### Changed
- Social & federation: `CAIRN_FEDERATION_ENABLED=false` now keeps federation
  fully dormant (no remote activities in feeds, no "Federated" filter,
  `GET /api/instance/features` reports it disabled).
- The intro mentions the heatmap.

## [0.2.4] — 2026-09-11

Documents Cairn core v0.2.4 (2026-08-28).

### Added
- Activities → Manage: the export options (`?exclude=gps,heart_rate,…` on
  `GET /api/activities/{id}/export.gpx` / `.tcx` / `.fit`, and
  `GET /api/activities/{id}/export/options`) that strip data before download.
- Self-host → Configuration → Maps: `CAIRN_MAP_TILE_URL`,
  `CAIRN_MAP_USER_AGENT` and `CAIRN_MAP_TIMEOUT` for the server-rendered
  snapshot, which no longer uses a fixed basemap.
- Self-host overview mentions the map tile settings.
- Versioned docs snapshot `0.2.4`.

## [0.2.3] — 2026-09-11

Documents Cairn core v0.2.3 (2026-07-29). From this release on the site is
versioned: each core release gets a frozen snapshot selectable from the navbar,
unreleased edits live under **Next**. Snapshot `0.2.0` covers core 0.2.0
through 0.2.2 (0.2.1 and 0.2.2 were fix-only releases); snapshot `0.2.3` adds
the year filter.

### Added
- Using Cairn: **Activities & filters** — the filter bar (type, discipline,
  the year facet new in 0.2.3, date presets, ranges, flags, sort), paging via
  the URL, the interactive map and the static map snapshot, and the Manage page
  with GPX/TCX/FIT export.
- Self-host → Configuration: a complete reference of every `CAIRN_*` variable
  with defaults, grouped as the server reads them — including the previously
  undocumented Auth (session lifetimes, Argon2, OAuth server), OIDC sign-in
  providers, Maps, Geocoder, Instance, Scheduler and Federation groups and the
  HTTP rate limit.
- Self-host → Providers: variable tables for the Strava and Garmin workers.
- Social & federation: `CAIRN_FEDERATION_ALLOW_PRIVATE_HOSTS` for local
  testing between instances.

### Changed
- Getting started and the Compose sketch use the real dev ports (API `:8080`,
  web `:5173`) and the `dev.env.example` flow; the Garmin dev run shows the
  credential fallback.
- Self-host overview points at `CAIRN_INSTANCE_TRUSTED_PROXIES`.

## [0.2.0] — 2026-07-16

**First public release** of the documentation site (Docusaurus, served at
https://docs.opencairn.org), covering Cairn v0.2.0.

### Added
- Getting started and introduction.
- Self-hosting: overview (compose example), configuration reference,
  providers, Kubernetes.
- Using Cairn: import, merge, segments and efforts, social, training load.
- Architecture: overview, pipeline, workers, and the **normative provider
  worker contract**.
- Integrations: OAuth and MCP.

[0.3.6]: https://github.com/opencairn-org/cairn-docs/releases/tag/v0.3.6
[0.3.4]: https://github.com/opencairn-org/cairn-docs/releases/tag/v0.3.4
[0.2.0]: https://github.com/johnnycube/cairn-docs/releases/tag/v0.2.0
