---
description: Set up this project's dev-pipeline config (stack, DB engine, active checklist modules)
disable-model-invocation: false
---

# /dev-pipeline-setup

Always respond to the user in whichever language they are writing in — do not assume Korean
or English.

Run this once per project before using `dev-pipeline`/`code-review` for the first time
(or whenever the project's stack changes).

## 1. Check for an existing config

Look for `.claude/dev-pipeline.config.json` in the project root.
- If it exists, show its current contents and ask whether the user wants to keep it or redo
  the setup.

## 2. Ask the user about this project

Use the `AskUserQuestion` tool (or plain questions if unavailable) to confirm:
1. **Stack**: does this project use Java + JSP + MyBatis? (a common default to suggest, but
   let the user override if their project uses something else)
2. **DB engine**: PostgreSQL / MySQL / MSSQL / Oracle / other — for `code-review`'s
   MyBatis-module engine-portability checks and `db-inspect`'s connection priority
3. **Checklist modules to enable**: generic (always on), `mybatis`, `jsp` — let the user turn
   off modules that don't apply
4. **Any project-specific rules** the user wants `code-review` to also honor beyond the generic
   checklist (e.g. a naming/alias convention) — tell them these are best kept in the project's
   own `CLAUDE.md` rather than in this config, since `code-review` already reads that file.

## 3. Check for an existing DB MCP

For the DB engine chosen in step 2, check whether a matching MCP tool is already available in
this session (e.g. `mcp__postgres*`, `mcp__mysql*`, `mcp__mssql*`).

- **Found** → nothing else to do here; `db-inspect` will use it automatically at runtime.
- **Not found** → ask the user whether they want to set one up now.
  - If yes: PostgreSQL has an official Anthropic-maintained option
    (`@modelcontextprotocol/server-postgres`, already used in this plugin's `.mcp.json`
    template). MySQL/MSSQL have no official Anthropic option, but well-known community
    packages exist (e.g. `@benborla29/mcp-server-mysql` for MySQL — read-only by default;
    `@bilims/mcp-sqlserver` for MSSQL — read-only by design). Tell the user clearly these are
    **third-party, not Anthropic-maintained** — whether to trust and install one is the
    project's own decision, not something this setup does automatically.
  - If no (or the user wants to skip it): that's fine — `db-inspect` falls back to CLI tools
    (mysql/sqlcmd/sqlplus) with no MCP involved.
- **Never install or configure an MCP server on the user's behalf here** — only detect what
  exists and inform; the user sets it up themselves if they want it.

## 4. Check for a wiki-style knowledge base skill

Ask the user whether they use a wiki-style knowledge base skill in this project (e.g.
`team-wiki`, `llm-wiki`, or similar — check whether one is already available in this session
too). This is entirely optional and low-cost either way:

- **In use** → record its name in the config. `dev-pipeline`/`code-review` will then briefly
  consult it for relevant history (past decisions, known false-positive patterns) and may note
  new findings there — never a hard requirement, always skipped silently if unavailable.
- **Not in use / no such skill** → leave this field out. Nothing else to do.

## 5. Write the config

Write `.claude/dev-pipeline.config.json` at the project root:

```json
{
  "stack": ["java", "jsp", "mybatis"],
  "dbEngine": "postgresql",
  "checklist": {
    "mybatis": true,
    "jsp": true
  },
  "wikiSkill": "team-wiki"
}
```

Adjust the fields to match the user's answers. `checklist.generic` is not a field — the
generic module is always active regardless of this file. Omit `wikiSkill` entirely if not in use.

## 6. Confirm

Tell the user the config was written and which modules are active. Mention that this file is
project-local config, not part of the plugin package, and is safe to commit to the repo (it
holds no credentials — actual DB connection secrets belong in `settings.local.json`, never here).
