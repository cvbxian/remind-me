# Backup and restore procedure (Laboratory 11)

Database: `remind_me_lab10` (local test copy, fictional data only). Engine: MySQL (InnoDB).

## Scope and method
- Backed up: the application database (users, requests, activities and framework tables).
- Uploaded files: not applicable (the application has no upload feature).
- Protected configuration (`.env`, `APP_KEY`): kept in a separate secret store. Never in the backup, the report or Git.
- Method: `mysqldump --single-transaction --quick` (consistent for InnoDB). Never copy a live data directory.

## Schedule, retention, access
- Schedule: daily at [02:00], and before every release. This matches the 24-hour RPO.
- Retention: [7 daily and 4 weekly] copies.
- Access: files stored outside the Git repository, readable only by the backup owner. `.sql` files are never committed.

## Backup
    bash ops/lab11-backup.sh <mysql_user> <source_database>
Writes `lab11_backup.sql` and a SHA-256 checksum, and records the recovery point.

## Restore (into a separate, empty database, never over the source)
    CREATE DATABASE lab11_restore CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    bash ops/lab11-restore.sh <mysql_user> lab11_restore <source_database>

## Verify
1. Checksum matches (checked by the restore script).
2. Table counts and the BACKUP-LAB-11 record match the baseline.
3. Restored app copy (own `.env`, same `APP_KEY`, different port) passes login, ownership, admin and readiness checks.
4. `bash ops/lab11-measure.sh` compares the recovery interval with the RTO and the data-loss window with the RPO.

## Targets
RPO 24 hours. RTO 15 minutes.