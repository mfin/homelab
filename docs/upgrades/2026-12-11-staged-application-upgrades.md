# Staged application upgrade plan — 2026-12-11

## Status and approval

- Assessment completed on 2026-12-11. All five applications were Synced and Healthy at assessment.
- The user approved starting with Bichon on 2026-12-11.
- Bichon backup correction, consistent pre-upgrade backup, isolated restore verification, the `2.4.8` upgrade, required reindex, browser validation, and a verified post-upgrade backup are complete.
- The approved Bichon pre-upgrade restore point was `backup-2026-12-11T09:15:22`. It was subsequently pruned during the manual post-upgrade backup and is no longer available.
- Bichon is healthy and user-validated on `2.4.8`. The user explicitly waived further rollback testing on 2026-12-11 because the new version works and no rollback is intended. **Bichon does not have a verified rollback path.**
- The old Bichon indexes remain retained. Removing them and re-enabling the suspended borgmatic schedule remain separate, pending decisions.
- Paperless-ngx, Navidrome, multi-scrobbler, and Koito have not yet been upgraded and remain at their assessed versions.
- Paperless target preference is `3.6.0`; `3.5.1` remains the conservative alternative and must be confirmed before that stage.
- Multi-scrobbler authentication recommendation is `AUTH_MODE=disabled`, conditional on the complete external HTTPRoute remaining protected by Envoy/Pocket ID OIDC. Native authentication remains the alternative and must be confirmed before that stage.
- Bichon may proceed as a version-only upgrade on its existing direct-NFS storage. That storage configuration is unsupported by Bichon and remains a separately tracked risk; do not silently combine this upgrade with a storage migration.

## Sequence

| Order | Application | Current | Target/path |
|---|---|---|---|
| 1 | Bichon | `2.4.8` (upgraded and validated; rollback waived) | `2.4.8`, including the required index rebuild |
| 2 | Paperless-ngx | `2.20.15` | `3.6.0` preferred, or conservative `3.5.1` |
| 3 | Navidrome | `0.62.0` | `0.65.0` |
| 4 | multi-scrobbler | `0.14.1` | `0.21.0` → `0.21.7` |
| 5 | Koito | `v0.1.7` | `v0.2.1` → `v0.3.2` |

Multi-scrobbler must precede Koito. Its `0.21.7` client is compatible with both the existing Koito `0.1.7` and target Koito `0.3.2`, avoiding the unverified old-multi-scrobbler/new-Koito combination.

For Paperless, `3.6.0` performs the v3/Tantivy migration once. Version `3.5.1` avoids adopting a same-day release, but moving to `3.6.0` later causes another Tantivy rebuild.

## Common execution rules

For each application:

1. Confirm the current deployment and Argo CD health.
2. Take and verify fresh application and database backups.
3. Change only that application and review the rendered diff.
4. Deploy and validate logs, storage, authentication, and real functionality.
5. Stop immediately on failure; do not proceed to the next application.
6. Retain pre-upgrade backups until all five upgrades are validated.
7. Keep Forgejo excluded. Do not reintroduce Forgejo backups or resources.
8. Keep VolSync repository configuration and credentials sourced from Bitwarden, not chart values, and retain `AWS_REGION: garage`.
9. Keep PostgreSQL backups targeted at `https://s3.mfin.app`, bucket `postgres-backups`, using Bitwarden keys `S3_POSTGRES_BACKUP_KEY` and `S3_POSTGRES_BACKUP_SECRET`.

The backup baseline is 41 VolSync ReplicationSources and nine PostgreSQL backups. Garage borgmatic was verified separately with a 7.25 GB archive and clean repository/integrity checks.

## 1. Bichon — `2.0.2` → `2.4.8`

### Current facts and risks

- Live NFS export: `synology.mtl.mfin.internal:/volume1/data/emails`, mounted at `/data`.
- The suspended borgmatic profile originally mounted the stale `/volume1/data/bichon`; it was corrected on 2026-12-11 to `/volume1/data/emails`, mounted at `/data/bichon`.
- After the upgrade, live `/data` contains `STORAGE_VERSION=2`, 175,810,968 bytes of active indexes, and the retained 156,489,933-byte previous indexes.
- `migrate-v2-job.yaml` is obsolete and uses the wrong storage path. Do not rerun it.
- Bichon's official documentation states direct NFS writes are unsupported. This is an existing risk and a separate future storage-migration decision.
- Bichon `2.3.0` requires index format 4. Start `2.4.8` in maintenance mode, run `bichon-admin reindex --yes --bichon-root-dir /data`, then restart normally.
- Bichon `2.4.5` irreversibly converts stored bearer tokens to BLAKE3 digests. Rollback requires the pre-upgrade data backup, not only an image downgrade.

### Backup correction and verification (approved starting point)

1. Correct the borgmatic NFS source to `/volume1/data/emails`, mounted at `/data/bichon`, matching the configured source directory.
2. Keep the backup covering all active `/data` content required for recovery: `STORAGE_VERSION`, `bichon-indices`, `bichon-storage`, `eml`, `envelope`, `mailbox.db`, `meta.db`, and `memdb`. Logs/caches may remain excluded.
3. Render/test the chart and deploy only the backup-profile correction.
4. Run a manual borgmatic job and inspect its logs. Confirm the source path is non-empty and the archive contains the expected live data.
5. Stop Bichon for a consistent backup.
6. Restore the archive into an isolated temporary NFS mount/path. Never restore over `/volume1/data/emails`.
7. Verify the restored files, storage version, expected sizes, and database readability. Keep the restore artifacts isolated.
8. Restart Bichon on the original version and verify health before proceeding.
9. Take a final fresh consistent backup immediately before the version migration.

### Manifest changes applied

In `/Users/mfin/VC/mfin/censored/k8s/apps/bichon/values.yaml` (censored commit `8b3d339`):

- Image tag is `2.4.8`.
- Liveness is `/healthz`.
- Readiness is `/api/status`.
- Startup is `/healthz`, allowing Bichon to remain in maintenance mode without a probe-triggered restart during the manually run reindex.
- `BICHON_TRUSTED_PROXIES=10.42.0.0/24`, restricted to the actual Envoy pod network; never `*`.
- `BICHON_ROOT_DIR=/data` and the existing direct-NFS mount remain unchanged.

### Migration and validation

1. Ensure at least 1.15× the index size is free; current indexes are about 152 MiB, so the minimum is about 175 MiB plus operational headroom.
2. Start `2.4.8` in its documented maintenance mode.
3. Run `bichon-admin reindex --yes --bichon-root-dir /data`.
4. Confirm successful completion and index format 4, then restart normally.
5. Keep `bichon-indices.old-*` until validation and a post-upgrade backup are complete.
6. Validate `/healthz`, `/api/status`, OIDC/login, mailbox/message counts, search, message bodies/attachments, and ingestion.

### Rollback

Scale down, restore the complete pre-upgrade `/data` backup, then run `2.0.2`. Do not rely on an image-only rollback after the token migration.

### Completed backup checkpoint — 2026-12-11

- Corrected the borgmatic profile from `/volume1/data/bichon` to `/volume1/data/emails`, mounted at `/data/bichon`. Censored commit: `ef4a0d1`.
- Reconciled the borgmatic application and confirmed the live CronJob uses the corrected NFS path. It remains suspended pending the version migration to avoid overlapping backup and reindex work.
- Temporarily scaled Bichon to zero through GitOps for a consistent backup (`9534a6f`), then reverted that change (`49e78e2`). Bichon is running one ready replica on `docker.io/rustmailer/bichon:2.0.2`; the Argo CD application is Synced/Healthy and the HTTPRoute redirects to Pocket ID as expected.
- Created consistent archive `backup-2026-12-11T09:15:22` in the Hetzner borg repository.
  - Fingerprint: `5fdf77085686bc22742f1881dfcd59ebd38d83c8b0c87fd7db819aefebd40336`.
  - 10.62 GB original, 9.53 GB compressed, 8.09 MB newly deduplicated.
  - Borg repository check passed; cryptographic verification checked 4,643 chunks with zero integrity errors.
- Extracted that archive to an isolated `emptyDir`; the live NFS dataset was mounted read-only only for comparison.
  - Compared 346 restored files totaling 10,624,957,419 bytes.
  - No missing, extra, or SHA-256-mismatched files.
  - `STORAGE_VERSION` is `2`; `mailbox.db` and `meta.db` have valid `redb` headers.
  - Restore log: `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-restore-test.log`.
- Backup log: `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-consistent-backup.log`.

### Completed version migration checkpoint — 2026-12-11

- Deployed Bichon `2.4.8` through censored commit `8b3d339`. Helm rendered the expected image, environment, and probes before deployment.
- Bichon entered its documented maintenance mode because the indexes required a one-time format-4 rebuild. `/healthz` returned `ok`, `/api/status` was unready, and the startup/liveness configuration avoided a probe-triggered restart.
- Ran `bichon-admin reindex --yes --bichon-root-dir /data` successfully in 140.4 seconds:
  - 91,632 email documents examined and 91,632 unique email `(account, uid)` pairs validated.
  - 5,858 attachment documents examined and validated.
  - Both email and attachment indexes are marked `INDEX_FORMAT=4`.
  - Zero documents were skipped/dropped.
  - 362 documents have empty bodies and are listed in `/data/reindex-skipped.ndjson`; all 362 records have kind `blob_missing`.
  - Previous indexes were retained at `/data/bichon-indices.old-20261211-084949`.
  - Reindex log: `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-reindex.log`.
  - The skip report copy at `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-reindex-skipped.ndjson` contains archive metadata and must be treated as sensitive.
- Restarted Bichon normally after the rebuild. The pod is ready with zero restarts, `/healthz` returns `ok`, `/api/status` reports version `2.4.8`, and recent logs contain no errors or warnings.
- The Bichon Argo CD application is Synced/Healthy at revision `8b3d3397d4d71cb54c663b0751e26b981e7efe38`.
- The external route remains protected by Pocket ID OIDC and redirects to the expected authorization endpoint.
- Post-restart index sizes are 175,810,968 bytes active and 156,489,933 bytes for the retained previous indexes.
- The user completed WebUI validation on 2026-12-11 and reported that all requested checks passed: login, search, sender names/aliases, contact pickers, attachment preview, tags, message content, and ingestion, including representative checks for the `blob_missing` caveat.

### Completed post-upgrade backup checkpoint — 2026-12-11

- Temporarily scaled Bichon to zero through GitOps for a consistent backup (censored commit `0facd9a`), then restored one running replica with the pushed revert `6d4505c`.
- Created post-upgrade archive `backup-2026-12-11T10:15:44`.
  - Fingerprint: `30a035936521b23ba694bdd0603202d4b2cb91c5c37c765eb59c59b4ed759802`.
  - Restore-verified in an isolated `emptyDir`: 370 files totaling 10,801,101,609 bytes.
  - No missing, extra, or SHA-256-mismatched files; `mailbox.db` and `meta.db` have valid `redb` headers.
  - Borg repository check verified 4,724 chunks with zero integrity errors.
  - Backup log: `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-post-upgrade-backup.log`.
  - Restore log: `/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/bichon-post-upgrade-restore-test.log`.
- Confirmed `borgmatic create --dry-run --stats -v 1` runs only the create action. The legacy `borgmatic --create ...` form unexpectedly ran create, prune, compact, and check.
- The manual legacy invocation pruned `backup-2026-12-11T09:15:22`, the pre-upgrade rollback archive. The user confirmed there are no Hetzner or Synology snapshots. Surviving Bichon archives are `backup-2026-08-31T04:00:04`, `backup-2026-09-06T06:19:40`, and `backup-2026-12-11T10:15:44`.
- Future manual create-only jobs must use `borgmatic create`; do not use the legacy `--create` form.

### Rollback decision — 2026-12-11

An exploratory isolated test established that Bichon `2.0.2` can start when a copy of the v3 blob metadata is converted back to the v2 layout. It did not complete authenticated content/search/attachment validation, so this is **not** a verified rollback procedure. The reconstructed WebUI bearer tokens were also older than Bichon's normal 168-hour idle expiry.

The user then explicitly waived further rollback testing because `2.4.8` is working and no rollback is intended. Rollback validation must not be represented as complete. The incident affected recovery archives, not the healthy live dataset. Temporary rollback test pods, jobs, ConfigMaps, and secrets were removed; the old indexes were not deleted.

The 362 `blob_missing` records remain a documented caveat: metadata is indexed but the corresponding bodies are empty. Successful representative UI checks do not prove that all 362 blobs are healthy.

Remaining Bichon decisions, intentionally separate from the upgrade:

1. Decide whether to remove `/data/bichon-indices.old-20261211-084949`.
2. Before re-enabling borgmatic, add and validate protective retention such as `keep_within: 30d`; then decide whether to resume the schedule.

## 2. Paperless-ngx — `2.20.15` → v3

Take fresh PostgreSQL and Paperless VolSync backups before the v3 migration. `PAPERLESS_SECRET_KEY` is already present and must remain unchanged.

In `k8s/selfhosted/paperless-ngx/values.yaml`:

- Set the image tag to the selected v3 target.
- Rename `PAPERLESS_CONSUMER_POLLING` to `PAPERLESS_CONSUMER_POLLING_INTERVAL`, retaining value `60`.
- Add `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true`.

In `k8s/selfhosted/paperless-ngx/templates/pushover-notifier.yaml`, remove all assignments that overwrite `DOCUMENT_*` environment variables from `$1`–`$8`. The v3 post-consume script must consume the supplied environment variables directly; the existing `DOCUMENT_URL` construction can remain.

Migration expectations:

- Direct v2 → v3 migration from `2.20.15` is supported.
- Task history is cleared.
- Saved searches/views are migrated.
- Whoosh indexes are rebuilt as Tantivy indexes.
- `3.6.0` upgrades Tantivy to `0.27` and performs another rebuild.

Validate login/remote-user authentication, document/tag/correspondent counts, OCR, full-text search, saved views, previews/downloads, consumption, and Pushover notification content.

Rollback requires the old image plus the pre-upgrade database/PVC restore. Do not simply downgrade the image after v3 migrations.

## 3. Navidrome — `0.62.0` → `0.65.0`

Take a fresh `/config`/database backup. Version `0.64.0` re-encodes all internal IDs, so clients caching IDs may need to re-sync.

The manifest requires only the image-tag change. Retain:

```yaml
ND_AGENTS: "plexsonic,apple-music,deezer,lastfm,listenbrainz"
```

This preserves Last.fm even though it is no longer a default agent in `0.65.0`.

After deployment:

- Confirm the `0.64.0` ID migration completes successfully.
- Trigger/allow a full library scan to populate movement-number/count metadata.
- Validate login, library counts, search, playback, transcoding, playlists, artwork, and external clients.
- Verify Now Playing/scrobbling reaches multi-scrobbler through the internal ListenBrainz endpoint.
- Re-sync clients that cache Navidrome item IDs.

For rollback, restore the pre-upgrade database and then run `0.62.0`; the ID re-encoding makes image-only rollback unsafe.

## 4. multi-scrobbler — `0.14.1` → `0.21.0` → `0.21.7`

### Preserve identities and settings

Add:

```yaml
LASTFM_ID: unnamed-lfm
LZ_ID: unnamed-lz
KOITO_ID: unnamed-koito
LZE_ID: unnamed
```

These match the live component identities. New IDs would detach stored plays and queues.

Keep `MB_PRESETS=default,sensible,native`, `LZE_TRANSFORMS=musicbrainz`, and `LZE_TOKEN`. No `DATA_DIR` migration is needed because config/data remain under `/config`.

### Required `0.21.0` migration boundary

Before starting `0.21.0`:

- Quiesce multi-scrobbler and back up the complete `/config`, especially `ms.db`, `ms-scrobble.cache`, and `currentCreds-lastfm-unnamed-lfm.json`.
- Remember that the `0.20.0` metadata migration is irreversible; image rollback alone is not database rollback.
- Migrate `/config` ownership from `abc` to distroless UID/GID `65532:65532`, preferably with a one-shot ownership job.
- Explicitly configure a compatible user/securityContext and verify `ms.db` and credentials are writable. Do not rely on old LinuxServer `PUID`/`PGID` behavior.

Deploy `0.21.0` and validate migrations, permissions, all four component IDs, retained queues/history, Last.fm credentials, OIDC access, transforms, and a complete Navidrome → multi-scrobbler → clients scrobble.

Take another `/config` backup and deploy `0.21.7`. Repeat end-to-end validation for the ListenBrainz client, Koito client against Koito `v0.1.7`, Last.fm client, internal ListenBrainz ingress, MusicBrainz transform, and dashboard through Pocket ID OIDC.

There are no additional mandatory stops between `0.21.0` and `0.21.7`.

### Authentication

Recommended value:

```yaml
AUTH_MODE: disabled
```

This is conditional on the complete external HTTPRoute remaining protected by Envoy/Pocket ID OIDC and no alternate public ingress bypassing it. It avoids double authentication while retaining the token-protected internal ListenBrainz workflow. Native multi-scrobbler authentication remains a valid defense-in-depth alternative.

### Rollback

At either stage, scale down, restore the corresponding pre-stage `/config` snapshot, and restore the previous image. Do not run an old image directly against a migrated `ms.db`.

Free-key Last.fm live scrobbling remains supported; history/source features may be unavailable without Last.fm Pro.

## 5. Koito — `v0.1.7` → `v0.2.1` → `v0.3.2`

### Stage A — mandatory PostgreSQL → SQLite bridge

Immediately before migration:

- Take a fresh PostgreSQL backup.
- Take a fresh `/config` VolSync backup.
- Recount PostgreSQL listens. The review count was 758 and must be refreshed.
- Retain the PostgreSQL database and backup after migration.

In `k8s/media/koito/values.yaml`:

- Set the image to `v0.2.1`.
- Remove obsolete `KOITO_ALLOWED_HOSTS`.

Keep `KOITO_DATABASE_URL` rendered for exactly one successful `v0.2.1` startup. This triggers automatic migration to `koito.db`. Do not add deprecated `KOITO_SQLITE_ENABLED`.

Start `v0.2.1` once and verify:

- Migration logs complete successfully.
- `/config/koito.db` exists and is healthy.
- SQLite listen count matches PostgreSQL.
- Historical listens, statistics, login, and images are correct.

Before any restart, remove `KOITO_DATABASE_URL` from the ExternalSecret template and remove its `postgresUrl` remote reference. Force/wait for secret reconciliation and verify the rendered secret no longer contains the variable.

If migration fails, stop rather than repeatedly restarting. Restore the clean pre-migration `/config`, remove any partial SQLite database, and retry only after correcting the failure.

### Stage B — `v0.3.2`

Take another fresh `/config` backup, including SQLite and `image_cache`, then deploy `v0.3.2`. The later image-cache migration can lose uploaded images, making this second backup essential.

`KOITO_DATABASE_URL` must remain absent: `v0.3.x` does not support PostgreSQL and will fail to start if it is present.

Validate:

- Listen count and history after both migrations
- Login and API keys
- Artist/album/custom images
- Multi-scrobbler → Koito `validate-token` and `submit-listens`
- Koito web stats/listens endpoints used by multi-scrobbler
- Relay/import functionality

Rollback to the prior image requires the corresponding pre-stage `/config` backup. After Koito has accepted new SQLite writes, an image-only rollback is insufficient.

## Reference material

Release notes and migration material collected during assessment are under:

`/private/var/folders/_3/cpywpwlx0r115458flmc_zs40000gn/T/opencode/changelogs/`

This temporary path is supporting research only; this document is the durable upgrade plan.
