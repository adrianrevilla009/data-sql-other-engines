# data-sql-other-engines

The same small `orders` table written for MySQL, PostgreSQL, Oracle, SQL Server and CockroachDB, so you can see where identity, pagination, locking and isolation differ between engines. It is a set of small labs, not a benchmark: each folder has a schema, usually a `compose.yaml`, and a `verify.sh` (or `verify.py`) that checks it.

## Repository layout

```
.
├── mysql-vs-postgres/          # compose (MySQL 8.4.3 + PostgreSQL 16.4), two schemas, queries.md, verify.sh
├── oracle-notes/               # compose (Oracle Free 23ai), schema.sql, verify.sh
├── sqlserver-notes/            # compose (SQL Server 2022 Developer), schema.sql, verify.sh
├── newsql-cockroachdb/         # compose (CockroachDB v24.2.3), schema.sql, verify.sh
├── db-engine-selection-matrix/ # matrix.csv + verify.py
├── LICENSE                     # MIT
└── .gitignore
```

## What is inside

| Folder | What it shows | Image / tool | Published ports | Run |
| --- | --- | --- | --- | --- |
| [`mysql-vs-postgres`](./mysql-vs-postgres) | Same schema and paged query on MySQL and PostgreSQL, plus a dialect table | `mysql:8.4.3`, `postgres:16.4` | 3306, 5432 | `./verify.sh` |
| [`oracle-notes`](./oracle-notes) | Identity column, `OFFSET ... FETCH` and explicit `COMMIT` | `gvenzl/oracle-free:23.5-slim` | 1521 | `./verify.sh` |
| [`sqlserver-notes`](./sqlserver-notes) | `IDENTITY`, `OFFSET/FETCH` and `READPAST` | `mcr.microsoft.com/mssql/server:2022-CU14-ubuntu-22.04` | 1433 | `./verify.sh` |
| [`newsql-cockroachdb`](./newsql-cockroachdb) | Single-node CockroachDB with a UUID primary key | `cockroachdb/cockroach:v24.2.3` | 26257, 8080 | `./verify.sh` |
| [`db-engine-selection-matrix`](./db-engine-selection-matrix) | A CSV comparison of the five engines with a checker script | Python 3 | none | `python3 verify.py [keyword]` |

## Dialect differences at a glance

Taken from the schemas and scripts in this repo:

| Concern | PostgreSQL 16 | MySQL 8.4 | Oracle 23ai | SQL Server 2022 | CockroachDB 24.2 |
| --- | --- | --- | --- | --- | --- |
| Primary key | `GENERATED ALWAYS AS IDENTITY` | `AUTO_INCREMENT` | `GENERATED ALWAYS AS IDENTITY` | `IDENTITY(1,1)` | `UUID DEFAULT gen_random_uuid()` |
| Paging | `LIMIT 2 OFFSET 1` | `LIMIT 2 OFFSET 1` | `OFFSET 1 ROWS FETCH NEXT 2 ROWS ONLY` | `OFFSET 1 ROWS FETCH NEXT 2 ROWS ONLY` | `LIMIT 2 OFFSET 1` |
| Skip locked rows | `FOR UPDATE SKIP LOCKED` | `FOR UPDATE SKIP LOCKED` | `FOR UPDATE SKIP LOCKED` (matrix only) | `WITH (UPDLOCK, READPAST)` | `FOR UPDATE SKIP LOCKED` (matrix only) |
| Default isolation | `READ COMMITTED` | `REPEATABLE READ` | `READ COMMITTED` | `READ COMMITTED` | `SERIALIZABLE` |

The full comparison, including license and best fit, is in [`db-engine-selection-matrix/matrix.csv`](./db-engine-selection-matrix/matrix.csv).

## Prerequisites

- Docker with Compose v2 (the four engine folders use it)
- Python 3 (for the selection matrix check)
- Bash

## Quick start

```bash
# Static checks, no Docker daemon needed
python3 db-engine-selection-matrix/verify.py
./oracle-notes/verify.sh
./sqlserver-notes/verify.sh

# These validate the compose file always, and run against live databases when a Docker daemon is up
./mysql-vs-postgres/verify.sh
./newsql-cockroachdb/verify.sh
```

`oracle-notes` and `sqlserver-notes` never start a container from `verify.sh`; their READMEs give the commands to run them live.

## Notes

- Passwords are lab-only defaults (`lab-only-pass`, `Lab-only-Pass1`) that can be overridden with the `DB_PASSWORD` environment variable. Do not reuse them anywhere real.
- Run one lab at a time: the published ports are fixed and can clash with local database servers or with each other.
- The live parts of the scripts were not executed when these READMEs were written, because no Docker daemon was available. The static checks (`compose valid`, the Oracle and SQL Server grep checks and the matrix script) do run.
- Each folder README follows the same outline: Goal, Run it, What it proves, Trade-offs, When not to use it.

## How to read it

Start with `mysql-vs-postgres`, then compare the other schemas side by side and finish with the matrix.

## License

MIT, see [`LICENSE`](./LICENSE).
