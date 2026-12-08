# ADR-0012: Self-managed PostgreSQL on the pilot server with backups to Cloudflare R2

- **Status**: Superseded by ADR-0014
- **Date**: 2026-12-07
- **Supersedes**: ADR-0004 (PostgreSQL on Amazon RDS, Single-AZ)

## Context
ADR-0004 chose PostgreSQL on Amazon RDS (Single-AZ pilot). With hosting moved to a single Vultr server (ADR-0011) to minimize cost, the user decided that PostgreSQL runs **self-managed in Docker on the same server**, with **automated daily backups to Cloudflare R2**. Everything else from ADR-0004 remains valid: PostgreSQL as the database, one schema per module and no cross-schema foreign keys (ADR-0002), Spring Data JPA + Flyway (ADR-0009), ICU collations for sorting and duplicate matching.

## Decision drivers
- No managed database cost during the pilot.
- Bounded data loss and a documented, rehearsed restore.
- Backups encrypted and stored off the server.
- Backups deleted after 35 days (account erasure, platform spec).
- A clear path to a managed PostgreSQL later.

## Options considered
### Option A – Managed PostgreSQL (Vultr Managed Databases, Neon, Supabase, RDS)
- Pros: provider-run backups, patching and failover.
- Cons: adds a monthly cost comparable to or above the whole server budget; free tiers impose storage/compute limits or pausing.
### Option B – PostgreSQL in Docker on the server, nightly `pg_dump` to R2
- Pros: simplest; logical dumps are portable across versions and providers.
- Cons: recovery point objective of up to 24 hours.
### Option C – PostgreSQL in Docker on the server, WAL-G continuous archiving to R2 plus a weekly logical dump (chosen)
- Pros: point-in-time recovery with a recovery point objective of minutes; daily base backups and WAL segments go to R2 (S3-compatible) with client-side encryption; the weekly `pg_dump` keeps a portable copy for migration to a managed service.
- Cons: more moving parts than Option B; restore procedure must be rehearsed.

## Decision
**Option C**, decided by the user on 2026-12-07 (backup technique chosen by the architect, as delegated):
- **Database**: official `postgres` image (PostgreSQL 17, or the latest major at provisioning time) with a named Docker volume on the server's NVMe disk; reachable only on the internal Docker network; memory settings sized for a 2 GB host (for example `shared_buffers` 256 MB, `max_connections` 30); the API uses a small connection pool (10).
- **Backups**: WAL-G in a sidecar container, with `archive_timeout` of 5 minutes, a daily base backup at 03:00 server time (delta backups allowed) and libsodium client-side encryption, stored in a dedicated private R2 bucket (`vinilia-db-backups`). A weekly encrypted `pg_dump` is stored in the same bucket.
- **Retention**: 35 days for base backups, WAL and dumps (WAL-G `delete retain` plus an R2 lifecycle rule as a safety net), so erased accounts disappear from backups within 35 days.
- **Monitoring**: the backup job reports success to the uptime monitor (heartbeat); an alert fires if no successful base backup exists for 26 hours or WAL archiving lags more than 15 minutes.
- **Objectives**: recovery point objective at most 15 minutes; recovery time objective at most 4 hours (including rebuilding the server).

### Restore procedure (to be scripted in `vinilia-infra` and rehearsed before inviting pilot users, then quarterly)
1. Provision a server with Terraform (or reuse the existing one) and start Docker with the Compose files, without the `api` container.
2. Create an empty PostgreSQL data volume and run `wal-g backup-fetch` for the latest base backup (or the one before the target time).
3. Configure `restore_command` with `wal-g wal-fetch` and, for point-in-time recovery, `recovery_target_time`; start PostgreSQL and let it replay WAL until recovery completes.
4. Verify row counts and run the API's smoke tests against the restored database.
5. Start the `api` container, update DNS if the server changed, and record the restore duration.
Fallback: restore the latest weekly `pg_dump` with `pg_restore` (higher data loss).

### Trigger to move to a managed PostgreSQL
Any of: the pilot opens to the general public; more than 1,000 monthly active users; the database exceeds about 5 GB or competes with the API for memory; a restore drill or real incident exceeds the 4-hour recovery time objective; the product starts charging users. Migration path: `pg_dump`/`pg_restore` or logical replication into the managed service, then change the connection settings (no application change).

## Consequences
- Positive: zero additional cost; point-in-time recovery; backups off the server and encrypted.
- Negative: the team owns PostgreSQL upgrades, tuning, disk monitoring and backups; the database shares CPU and memory with the API; any server failure is also a database outage.
- Follow-up: script and rehearse the restore; alert on disk usage above 80%; plan PostgreSQL major upgrades (dump and restore) during low-traffic windows.
