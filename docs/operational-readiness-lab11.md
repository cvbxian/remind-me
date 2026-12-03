# Operational readiness checklist (Laboratory 11)

| Item | Status | Evidence |
|---|---|---|
| Deployment instructions (README, release workflow) | [PASS/FAIL/UNVERIFIED] | README Release process |
| Backup schedule and retention | [ ] | docs/backup-restore-lab11.md |
| Recovery targets (RPO 24 h, RTO 15 min) | [ ] | ops/lab11-measure.sh output |
| Access controls (backup location, restore account) | [ ] | [ ] |
| Monitoring and alerts | [ ] | monitor/check-health.sh, alert after 2 failures |
| Incident runbook | [ ] | docs/incident-runbook.md |
| Assigned owners | [ ] | [ ] |
| Original database preserved | [ ] | Counts unchanged |
| Restored application works | [ ] | Step 9 checks |

## Unresolved risks
| Risk | Owner | Planned action |
|---|---|---|
| [Backups are run by hand, not on a schedule] | [name] | [Schedule ops/lab11-backup.sh daily] |
| [One MySQL account is used for backup and restore] | [name] | [Create least-privilege backup and restore accounts] |