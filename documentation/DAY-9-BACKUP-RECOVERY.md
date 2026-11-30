# Day 9 — Backup, Recovery & Reliability

## Objective
Implement and test a PostgreSQL backup and recovery procedure for the multi-tier monitoring application.

## 1. Database Backup

Created a PostgreSQL logical backup using `pg_dump`:

```bash
sudo docker exec postgres-db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > backups/postgres-backup-day9.sql
```

- Backup format: SQL dump
- Database version: PostgreSQL 16.16
- Backup size: approximately 2.1 KB
- Backup location: `backups/postgres-backup-day9.sql`
- Backup file permissions: `600`

## 2. Backup Security

Restricted backup access:

```bash
chmod 600 backups/postgres-backup-day9.sql
```

Added `backups/` to `.gitignore` to prevent database contents from being committed to the public repository.

Production database credentials and backup data were not uploaded to GitHub.

## 3. Recovery Test

Created a separate temporary database:

```bash
sudo docker exec postgres-db sh -c 'createdb -U "$POSTGRES_USER" day9_restore_test'
```

Restored the SQL dump:

```bash
sudo docker exec -i postgres-db sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d day9_restore_test' < backups/postgres-backup-day9.sql
```

The restore completed without SQL errors.

## 4. Recovery Verification

Verified that the restored database contained the `public.users` table.

Compared record counts:

| Check | Result |
|---|---:|
| Restored database records | 2 |
| Production database records | 2 |
| Restore errors | None |
| Production data modified | No |

The matching record counts confirmed successful recovery for this test.

## 5. Data Protection

- Existing PostgreSQL persistent volume was preserved.
- Production database was not dropped or overwritten.
- Restore was performed in a separate test database.
- Backup directory was excluded from Git.
- No production credentials or database records were committed.

## Outcome

Successfully created a PostgreSQL logical backup, secured the backup file, restored it into an isolated test database, and verified the recovered table and records.

This demonstrates a basic database backup and recovery workflow for the application.
