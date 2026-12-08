# ADR-0014: Self-managed PostgreSQL on the EC2 instance with backups to Amazon S3

- **Status**: Accepted
- **Date**: 2026-12-07
- **Supersedes**: ADR-0012 (self-managed PostgreSQL on the Vultr server with backups to Cloudflare R2)

## Context
Hosting moved to one EC2 t4g.small instance in `us-east-1` paid by Free Tier credits (ADR-0013). PostgreSQL stays self-managed in Docker on that instance; only the backup target changes from Cloudflare R2 to Amazon S3. Everything else from ADR-0012 remains: PostgreSQL 17 (or latest major), one schema per module and no cross-schema foreign keys (ADR-0002), Spring Data JPA + Flyway (ADR-0009), recovery point objective at most 15 minutes, recovery time objective at most 4 hours, backups deleted after 35 days.

## Decision drivers
- Cheapest option that meets RPO 15 minutes and RTO 4 hours.
- Backups off the instance, encrypted.
- Stay within the Free Tier credit budget (ADR-0013).

## Options considered
### Option A – Amazon RDS db.t4g.micro
- Pros: managed backups, point-in-time recovery, patching.
- Cons: about USD 14 per month more (instance USD 0.016/h plus storage), pushing the 6-month total to about USD 204.
### Option B – WAL-G continuous archiving + weekly `pg_dump` to S3 Standard (chosen)
- Pros: point-in-time recovery with RPO of minutes; a few cents per month; off-instance and encrypted.
- Cons: restore procedure owned and rehearsed by the team.
### Option C – EBS snapshots with Data Lifecycle Manager only
- Pros: simple whole-volume restore.
- Cons: snapshots are periodic, so the RPO equals the snapshot interval (meeting 15 minutes would need very frequent snapshots); crash-consistent only; USD 0.05 per GB-month of changed blocks.
### Storage class for backups
S3 Standard (USD 0.023/GB-month) was preferred over Standard-IA and Glacier Instant Retrieval: they have 30- and 90-day minimum storage durations and per-GB retrieval fees, and WAL segments are many small objects deleted on a rolling 35-day window, so the savings on a few GB would be cents or negative.

## Decision
**Option B**, decided by the user on 2026-12-07 (technique chosen by the architect, as delegated):
- WAL-G sidecar with `archive_timeout` of 5 minutes, a daily base backup at 03:00 UTC-6 (delta backups allowed), libsodium client-side encryption (key in SSM Parameter Store), stored in a private S3 Standard bucket `vinilia-db-backups` (SSE-S3, Block Public Access, access only from the instance role); a weekly encrypted `pg_dump` in the same bucket.
- Retention: 35 days (WAL-G `delete retain` plus an S3 lifecycle expiration rule as a safety net).
- **No EBS snapshots by default**: they do not improve the RPO, and the instance is rebuilt from Terraform and cloud-init. An optional weekly DLM snapshot of the data volume (about USD 0.25-1 per month) can be enabled if restores prove slow.
- Monitoring: CloudWatch alarm if no successful base backup is reported for 26 hours or WAL archiving lags more than 15 minutes (custom metrics pushed by the backup job).
- PostgreSQL memory settings for a 2 GiB host (for example `shared_buffers` 256 MB, `max_connections` 30; API pool of 10), data on the encrypted gp3 volume.

### Restore procedure (scripted in `vinilia-infra`; rehearsed before inviting pilot users, then quarterly)
1. Provision or reuse the instance with Terraform; start Docker Compose without the `api` container.
2. Create an empty data volume and run `wal-g backup-fetch` for the latest base backup (or the one before the target time).
3. Configure `restore_command` with `wal-g wal-fetch` and, for point-in-time recovery, `recovery_target_time`; start PostgreSQL and let it replay WAL.
4. Verify row counts and run the API smoke tests.
5. Start the `api` container, re-associate the Elastic IP if the instance changed, and record the restore duration.
Fallback: `pg_restore` of the latest weekly dump (higher data loss).

### Trigger to move to Amazon RDS
Any of: the pilot opens to the general public; more than 1,000 monthly active users; the database exceeds about 5 GB or competes with the API for memory; a restore drill or incident exceeds the 4-hour RTO; the product starts charging users. Migration: `pg_dump`/`pg_restore` or logical replication into RDS db.t4g.micro (about USD 14 per month, ADR-0013 scale-up step 2), then change connection settings.

## Consequences
- Positive: RPO of minutes for cents per month; no managed database cost while on credits.
- Negative: the team owns PostgreSQL upgrades, disk monitoring and restore drills; database and API share one instance.
- Follow-up: script and rehearse the restore; alarm on disk usage above 80%.
