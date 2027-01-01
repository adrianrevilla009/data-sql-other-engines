# sqlserver-notes

SQL Server 2022 Developer edition compose file with an Orders schema in T-SQL.

## Goal
Show the T-SQL form of the Orders table, its pagination and its `SKIP LOCKED` equivalent, with a container you can start locally.

## Run it
```
./verify.sh
```
Expected: `compose valid` and `sqlserver locking hint present`. The script only validates the compose file and checks that `schema.sql` contains `READPAST`.

To run it live (not run here, the Docker daemon was not available):
```
docker compose up -d
docker compose exec mssql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P Lab-only-Pass1 -i /schema.sql
```
The schema is mounted at `/schema.sql` but is not run automatically. `schema.sql` creates no database, so it runs in `master`.

## What it proves
- `schema.sql` uses `IDENTITY(1,1)`, `NVARCHAR` and `DATETIME2` with `SYSUTCDATETIME()`.
- Pagination is `OFFSET 1 ROWS FETCH NEXT 2 ROWS ONLY`, which requires `ORDER BY`.
- `SELECT TOP 1 * FROM orders WITH (UPDLOCK, READPAST) ORDER BY id` is the T-SQL counterpart of `FOR UPDATE SKIP LOCKED`.

## Trade-offs
- The check is static, so schema errors only show up when the container runs.
- The image needs `ACCEPT_EULA=Y` and is large; the password must meet SQL Server complexity rules.
- Developer edition is for non-production use only.

## When not to use it
- For production without a license budget; consider Express or another engine.
- When you need default row-versioning reads: this lab sets nothing beyond the engine defaults.

## Files
| File | Purpose |
| --- | --- |
| `compose.yaml` | SQL Server 2022 CU14 Developer edition, `ACCEPT_EULA=Y`, `schema.sql` mounted at `/schema.sql` |
| `schema.sql` | `orders` table, seed rows, `OFFSET/FETCH` query and the `UPDLOCK, READPAST` query |
| `verify.sh` | `docker compose config -q` plus a grep for `READPAST` |

## Requirements
Bash and Docker Compose v2 for `verify.sh`; a running Docker daemon and port 1433 only for the live run. `DB_PASSWORD`, if set, must also be passed to `sqlcmd` in place of the default `Lab-only-Pass1`.

## Related
- [`oracle-notes`](../oracle-notes) and [`mysql-vs-postgres`](../mysql-vs-postgres) for the same table in other dialects.
- [`db-engine-selection-matrix`](../db-engine-selection-matrix) for how SQL Server compares on license, isolation and best fit.
- Back to the [repository README](../README.md).
