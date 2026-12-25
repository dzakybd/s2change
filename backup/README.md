# Backup

The live site s2change.dzaky.ai.id was shut down on 2026-12-25. This folder holds what was only on the server; everything else it needs is in this repository.

| File | What |
|---|---|
| `s2cd.sql.gz` | Full database dump: schema and every row of the 4 tables |
| `analyst_starters.json` | The assistant's saved answers to its starter questions |

## Bring it back

```bash
# 1. A Postgres with PostGIS, reachable from this machine only
docker run -d --name portfolio-db --restart unless-stopped --memory 768m -p 127.0.0.1:5442:5432 \
  -e POSTGRES_PASSWORD=<choose-one> -v portfolio-db-data:/var/lib/postgresql/data postgis/postgis:16-3.4

# 2. The data, then the read-only role and its password
docker exec portfolio-db createdb -U postgres -T template0 s2cd
gunzip -c backup/s2cd.sql.gz | docker exec -i portfolio-db psql -U postgres -v ON_ERROR_STOP=1 -q -1 -d s2cd
docker exec -i portfolio-db psql -U postgres -v ON_ERROR_STOP=1 -q -d s2cd < pipeline/sql/schema_app.sql
docker exec portfolio-db psql -U postgres -c "ALTER ROLE s2cd_reader PASSWORD '<choose-one>'"

# 3. .env from `webapp/api/.env.example` with READER_DATABASE_URL=postgresql+psycopg://s2cd_reader:<password>@127.0.0.1:5442/s2cd
# 4. bash webapp/deploy/deploy.sh, then the site block from webapp/deploy/Caddyfile.s2change
```

Optional: `mkdir -p .cache && cp backup/analyst_starters.json .cache/` before step 4. Answers saved under another model or data version are ignored.
