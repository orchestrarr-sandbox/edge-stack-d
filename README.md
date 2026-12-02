# edge-stack

A **deliberately rotten** Docker Compose stack of a sandbox organisation: old images, `latest` tags, a privileged container, no health checks, no limits.
It exists to test an orchestrator of coding agents on infrastructure code (a version written in a compose file, a deployment, a verification).
See [SCENARIOS.md](SCENARIOS.md). Never reuse anything from it.

```bash
docker compose config -q
docker compose up -d       # http://localhost:8080/
```

## PostgreSQL 17 upgrade (from 9.6)

The `db` service now uses `postgres:17`. There is no application code or SQL in this repository, so no query changes were needed.

A PostgreSQL 17 container **cannot start on a 9.6 data directory**. An existing `db-data` volume must be migrated, or the database stays down. Do not just delete the volume if the data matters:

1. With the old stack still on 9.6: `docker compose exec db pg_dumpall -U postgres > dump.sql`
2. `docker compose down` and remove the old volume (`docker volume rm <project>_db-data`).
3. `docker compose up -d db`, then restore: `docker compose exec -T db psql -U postgres < dump.sql`

A fresh volume needs no migration. Note that PG 14+ defaults to `scram-sha-256` password encryption, so older clients and drivers must support SCRAM.
