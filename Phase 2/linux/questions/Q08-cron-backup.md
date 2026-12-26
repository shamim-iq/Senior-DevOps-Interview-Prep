# Q08 | Cron reports success with a 20-byte backup

27 December 2026 · 6.5/10 · Subjective answer acceptance 60%

**Incident.** Ubuntu EC2 runs `/opt/scripts/backup.sh` at 02:00. An administrator gets 4 GB manually. Cron produces 20 bytes. The script checks `$?` after `pg_dump -U backupuser orders | gzip > /backup/orders.sql.gz`. Logging stopped after rotation. Should the job run as root?

**Interview answer.** Keep a dedicated backup account and protect the last known good copy. A tiny gzip can contain an empty stream. Bash normally reports the last command's status, so gzip can mask a database login failure. Zero means success and any nonzero status signals failure. Check both commands and prove recovery with a restore.

```mermaid
flowchart TD
    A["Check cron user and stderr"]:::start --> B{"Dump and gzip succeeded?"}:::decision
    B -->|No| C["Alert and preserve good archive"]:::caution
    B -->|Yes| D["Restore into isolated database"]:::inspect
    D --> E{"Schema and data verified?"}:::decision
    E -->|No| C
    E -->|Yes| F["Mark backup verified"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;
```

- **Identity.** Check `sudo journalctl -u cron` for the user and launch time, then `sudo crontab -u <user> -l`. Compare PATH, HOME, database authentication, script access and destination permissions under that account. Capture stderr separately. A fresh archive from this run suggests the script started.
- **Rotation.** Each echo opens the path again. Check `namei -l /var/log/backup.log` and logrotate creation owner and mode. Verify the next entry as the job user.
- **Failure handling.** Use a unique staging file. The following Bash excerpt assumes a securely created temporary path and a configured PATH. Alert on failure and publish only validated backups. A final successful echo can otherwise mask failure again.

```bash
set -o pipefail
if ! pg_dump -U backupuser orders | gzip > "${tmp:?}"; then
    echo "Backup failed" >&2
    exit 1
fi
```

- **Recovery.** Check compression integrity with `gzip -t`. Restore into an empty, isolated test database with `gzip -dc "$tmp" | psql -X -v ON_ERROR_STOP=1 -d orders_restore_test` under pipefail. Check expected tables, recent orders and representative counts. Verify the next scheduled run.
- **Optional timer.** A systemd timer can catch missed calendar runs with `Persistent=true` and expose service logs and exit status through the journal.
