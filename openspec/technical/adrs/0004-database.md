# ADR-0004: Database and backups

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
The backend stores accounts, one-time tokens, lockout counters, sessions, records, photo metadata and the outbox. It needs uniqueness and check constraints, transactions, case-insensitive collated sorting and a normalized duplicate lookup, and later search and filters. Hosting is one EC2 instance on AWS Free Tier credits (ADR-0007), so a managed database would consume much of the budget. Account erasure requires backups to be deleted after 35 days.

## Decision drivers
- Relational integrity, transactions and collations.
- Pilot cost within the Free Tier credits.
- Recovery point objective (RPO) at most 15 minutes, recovery time objective (RTO) at most 4 hours.
- Encrypted, off-instance backups; a path to a managed database.

## Options considered
### Option A – Amazon RDS for PostgreSQL db.t4g.micro (Single-AZ)
- Pros: managed backups, point-in-time recovery and patching.
- Cons: about USD 14/month more (USD 0.016/h plus storage), taking the 6-month pilot to about USD 204 of credits.
### Option B – PostgreSQL on a separate low-cost VPS provider (for example Vultr) with backups to Cloudflare R2
- Cons: a second provider and processor; hosting stays on AWS (ADR-0007).
### Option C – MongoDB or DynamoDB
- Cons: weaker relational guarantees; collated sorting, totals and ad-hoc filters are awkward.
### Option D – Self-managed PostgreSQL in Docker on the EC2 instance, WAL-G + weekly `pg_dump` to S3
- Pros: no extra cost; point-in-time recovery with RPO of minutes; backups cost cents.
- Cons: the team owns upgrades, disk monitoring and restore drills; database and API share one host.
### Option E – Same as D, but EBS snapshots (Data Lifecycle Manager) instead of WAL archiving
- Cons: RPO equals the snapshot interval; crash-consistent only; USD 0.05/GB-month of changed blocks.

## Decision
Recommended: **Option D**:
- **PostgreSQL 17** (or latest major at provisioning) in Docker on the EC2 instance, data on the encrypted gp3 volume, reachable only on the internal Docker network; one schema per module (ADR-0002); tuned for 2 GiB (`shared_buffers` 256 MB, `max_connections` 30, API pool 10).
- **Backups**: WAL-G with `archive_timeout` 5 minutes and a daily base backup, libsodium client-side encryption (key in SSM Parameter Store), to a private **S3 Standard** bucket `vinilia-db-backups`; a weekly encrypted `pg_dump` in the same bucket. S3 Standard is preferred over Standard-IA or Glacier Instant Retrieval (minimum storage durations and retrieval fees outweigh savings on a few GB).
- **Retention**: 35 days (WAL-G `delete retain` plus an S3 lifecycle rule).
- **Monitoring**: CloudWatch alarm if no base backup for 26 hours or WAL archiving lags more than 15 minutes.
- **Objectives**: RPO at most 15 minutes; RTO at most 4 hours including rebuilding the instance.
- No EBS snapshots by default (optional weekly snapshot if restores prove slow).

### Restore procedure (scripted in `vinilia-infra`, rehearsed before pilot users and then quarterly)
1. Provision or reuse the instance with Terraform; start Docker Compose without the `api` container.
2. Run `wal-g backup-fetch` into an empty data volume.
3. Set `restore_command` (`wal-g wal-fetch`) and, for point-in-time recovery, `recovery_target_time`; start PostgreSQL to replay WAL.
4. Verify row counts and run API smoke tests.
5. Start `api`, re-associate the Elastic IP if needed, record the duration.
Fallback: `pg_restore` of the latest weekly dump.

### Trigger to move to Amazon RDS
Any of: the pilot opens to the public; more than 1,000 monthly active users; database above about 5 GB or competing with the API for memory; a restore exceeding 4 hours; the product starts charging users. Migration by `pg_dump`/`pg_restore` or logical replication; only connection settings change.

## Consequences
- Positive: no database cost while on credits; point-in-time recovery.
- Negative: operational ownership of PostgreSQL; the database fails with the instance.
