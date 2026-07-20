---
name: db-inspect
description: >
  Detects a project's DB engine and connection info from its config file and inspects
  schema/data on demand for other skills (dev-pipeline's design phase, team-pipeline's
  code-fix/verification teammates, code-review's MyBatis column check). Read-only by design —
  never used to run INSERT/UPDATE/DELETE/DDL.
---

# db-inspect

Always respond to the user in whichever language they are writing in — do not assume Korean
or English. The step numbers/procedure below are internal instructions and stay in English
regardless of the user's language; only your actual messages to the user should match theirs.

## 0. Locate connection info

Search the project for common config file patterns that might hold DB connection info —
do not assume any single filename. Look broadly by extension/convention, e.g.:
```
**/*.properties
**/application.yml
**/application.yaml
.env
.env.*
```
(and, if present, ORM/framework config such as `prisma/schema.prisma`, `ormconfig.json`,
a `knexfile`, etc. — check whatever actually exists in this project rather than expecting
a fixed name).

If a candidate file is found, look for connection-related keys — names vary by project and
ecosystem, so match on substrings rather than one fixed key set (skip commented-out lines,
use only active values; collect all datasources if there are several — cross-check any
ORM/mapper config for datasource-to-session mapping):
```
*url*, *host*, *port*, *user*, *pass*, *driver*, *database*/*db*
```
Common examples: `jdbc.url` / `jdbc.username` / `jdbc.password` (Java-style properties),
`DATABASE_URL` / `DB_HOST` / `DB_USER` / `DB_PASS` (.env-style).

**If nothing matching is found**, do not guess or invent a connection. Some projects
deliberately keep DB credentials out of any local file (secrets manager, CI/CD-injected env
vars, vault, etc.). In that case, stop and ask the user directly how they'd like to proceed:
- provide the connection info themselves, or
- point to an already-configured MCP server to use, or
- skip the DB-dependent part of the current task

## 1. Detect the engine

Infer the engine from the connection string's scheme/prefix, whichever style the project uses:
- `jdbc:postgresql:` or `postgresql://` / `postgres://` → PostgreSQL
- `jdbc:mysql:` or `mysql://` → MySQL
- `jdbc:sqlserver:` or `mssql://` / `sqlserver://` → MSSQL
- `jdbc:oracle:thin:` → Oracle

## 2. Connection priority: MCP → CLI → ask the user and wait

**Never auto-install a DB client.** Admin-rights restrictions or company policy may make
installation impossible.

| DB | 1st: MCP available? | 2nd: node package | 3rd: CLI available? |
|---|---|---|---|
| PostgreSQL | `mcp__postgres*` exists? | `node -e "require('pg')"` | `psql --version` |
| MySQL | `mcp__mysql*` exists? | `node -e "require('mysql2')"` | `mysql --version` |
| MSSQL | `mcp__mssql*` exists? | `node -e "require('mssql')"` | `sqlcmd -?` |
| Oracle | - | `node -e "require('oracledb')"` | `where sqlplus` |

If none of these are available, **do not install anything yourself.** Show this (translated to
the user's language) and wait for their choice:
```
No {DB engine} connection tool found. Please choose one:

1. Set up an MCP server (recommended) — add one to settings.local.json
2. Install the CLI yourself — here's the command to run
3. Skip this DB for now
```

## 3. Read-only is mandatory — never run a mutating statement

This skill exists only to look things up. Regardless of which connection path is used:

- **PostgreSQL via the official `@modelcontextprotocol/server-postgres`**: already safe by
  construction — every query is wrapped in `BEGIN TRANSACTION READ ONLY` and always rolled
  back, so the database engine itself rejects any write even if one is attempted. No extra
  guard needed for this specific server.
- **Any other engine, MCP server, or CLI path**: the connection **must** use a dedicated
  read-only DB account (`SELECT`-only grants), not the same credentials used elsewhere for
  schema changes. If you cannot confirm the credentials are read-only, ask the user before
  proceeding.
- Regardless of connection method, only ever issue `SELECT`-class queries from this skill.
  Never run `INSERT` / `UPDATE` / `DELETE` / `DROP` / `ALTER` / `TRUNCATE` here, even if asked —
  that request belongs to a human-confirmed step outside this skill's scope, not this lookup.

## 4. Query patterns (batch, not per-table)

Always fetch the full table/column list in one or two batched queries — never loop
per-table `DESCRIBE`/`SHOW COLUMNS` calls, which burns context on large schemas for no benefit.

### MySQL
```sql
SELECT TABLE_NAME, COLUMN_NAME, ORDINAL_POSITION, COLUMN_TYPE, IS_NULLABLE, COLUMN_KEY,
       COLUMN_DEFAULT, COLUMN_COMMENT
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = '{db_name}'
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

### PostgreSQL
```sql
SELECT c.table_name, c.ordinal_position, c.column_name, c.data_type,
       c.character_maximum_length, c.is_nullable, c.column_default
FROM information_schema.columns c
WHERE c.table_schema = 'public'
ORDER BY c.table_name, c.ordinal_position;
```

### MSSQL
```sql
SELECT TABLE_NAME, COLUMN_NAME, ORDINAL_POSITION, DATA_TYPE, IS_NULLABLE, COLUMN_DEFAULT
FROM INFORMATION_SCHEMA.COLUMNS
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

### Oracle
```sql
SELECT T.TABLE_NAME, C.COLUMN_NAME, C.COLUMN_ID, C.DATA_TYPE, C.NULLABLE
FROM USER_TABLES T
JOIN USER_TAB_COLUMNS C ON T.TABLE_NAME = C.TABLE_NAME
ORDER BY T.TABLE_NAME, C.COLUMN_ID;
```
If the DB uses `KO16MSWIN949` encoding and you're going through `sqlplus`, set
`NLS_LANG=KOREAN_KOREA.KO16MSWIN949` first or Korean comments will come back garbled.

## 5. Output

Report findings plainly to whichever skill/step invoked `db-inspect` (table/column existence,
types, nullability) — this skill does not produce its own document. If the user explicitly
wants a full, formatted DB spec document generated, that's a separate, larger task outside
this skill's scope — just say so rather than attempting it here.
