# dev-pipeline (work in progress)

*Read this in: English | [한국어](README.ko.md)*

Controls a full dev pipeline — request analysis → (depending on scope) design report approval
→ team-based code change → verification → final report — as a single Claude Code plugin.
Designed to be general-purpose, not tied to any specific company or project.

> Still being battle-tested in real use. Issues/suggestions are always welcome.

## Components

| Path | Role |
|---|---|
| `skills/dev-pipeline` | Full orchestration — request classification, design report/approval loop, completion report |
| `skills/team-pipeline` | Agent Teams execution engine — branch safety check, team management, code changes, verification |
| `skills/code-review` | Project-configured checklist + git blame + confidence scoring |
| `skills/db-inspect` | Auto-detects the DB engine, connects via MCP/CLI priority, read-only by design |
| `commands/dev-pipeline-setup` | First-time per-project setup (stack, DB engine, MCP check, checklist modules on/off) |
| `.mcp.json` | PostgreSQL MCP template (`${PROJECT_DB_URL}` placeholder, no credentials) |

---

## 1. Installation

### Right now (local source)

To use it across every project on your machine, install with the **user scope** (the default —
just omit `-s`).

```bash
claude plugin marketplace add "/path/to/dev-pipeline-plugin"
claude plugin install dev-pipeline@dev-pipeline-marketplace
```

Verify:
```bash
claude plugin list
claude plugin details dev-pipeline
```

### After it's on GitHub

Once the repo is on GitHub, anyone else just needs these two lines.

```bash
claude plugin marketplace add https://github.com/hotvely/dev-pipeline-plugin.git
claude plugin install dev-pipeline
```

#### Why do you always need both lines?

- **Line 1**: means "register this GitHub URL as a marketplace." At this exact moment, it
  actually connects to that GitHub repo, reads what plugins it has, and stores that
  information **only on your own machine**.
- **Line 2**: reads that information you just stored locally, and actually downloads and
  installs the plugin named `dev-pipeline`.

Running `claude plugin install dev-pipeline` by itself, without line 1 having ever been run on
that machine, **will always fail** — Claude Code has no global search that finds a plugin by
name across all of GitHub. That's why both lines always have to run together, in order.

> `npx skills add` only recognizes `skills/` — it won't install `commands/` or `.mcp.json`.
> This plugin must be distributed through Claude Code's own plugin marketplace mechanism.

---

## 2. Per-project setup

Installation happens once; per-project setup is needed **once per project, the first time
you use it there**.

1. Open a Claude Code session in the target project directory (e.g. `/path/to/my-project`)
   and run `/dev-pipeline-setup`.
   - It asks about the stack (Java/JSP/MyBatis or not), DB engine, and which checklist
     modules to enable.
   - It checks whether a matching MCP already exists for the DB engine, and if not, just
     suggests candidates (never auto-installs).
   - It writes the result to that project's `.claude/dev-pipeline.config.json` (safe to
     commit — holds no credentials).
2. **If you want to connect PostgreSQL via MCP**, register the actual connection string in
   that project's `.claude/settings.local.json` (`settings.local.json` isn't committed to git
   by default — credentials belong only here):
   ```json
   {
     "env": {
       "PROJECT_DB_URL": "postgresql://user:password@host:5432/dbname"
     }
   }
   ```
   MySQL/MSSQL/Oracle projects don't need this step — `db-inspect` reads directly from that
   project's own config file (properties/yml/.env, whatever it actually uses) or falls back to
   CLI tools (mysql/sqlcmd/sqlplus), and asks the user directly if it can't find either.
3. If this project has its own extra rules (naming/alias conventions, etc.), put them in the
   project's `CLAUDE.md` rather than `dev-pipeline.config.json` — `code-review` reads that file
   automatically.

---

## 3. Usage

### Trigger phrases

| Say this | This runs |
|---|---|
| "implement feature X", "fix this bug", "modify X" | `dev-pipeline` (starts from request classification) |
| "review the code", "check before I commit" | `code-review` alone |
| "start the pipeline", "work as a team" | `team-pipeline` alone (forms a team directly, without dev-pipeline) |
| Root-cause analysis, understanding code, checking data, etc. (no change-intent words) | Skips the pipeline entirely, just answers directly |

`db-inspect` isn't invoked directly by name — the skills above use it internally whenever they
need to check the DB.

### Full flow (when entering dev-pipeline)

```
Request received
  │
  ▼
Classify ── investigation-only ──▶ answer directly and stop (no team formed)
  │
  ├─ lightweight (uniform change, no core logic/DB schema, any file count) ──▶ just confirm "proceed?"
  │
  └─ full (non-uniform, or touches core logic/DB schema) ──▶ write a design report
                                                  │
                                            approval loop (3+ rejections → re-confirm requirements)
                                                  │
                                                  ▼
                        ┌──────────────────────────────────────┐
                        │   team-pipeline (shared execution)     │
                        │  branch safety check → team form/reuse │
                        │  → code-fixer → lead review            │
                        │  → verifier (build/test + code-review) │
                        │  → rework only after user approval     │
                        └──────────────────────────────────────┘
                                                  │
                                                  ▼
                        completion report (mandatory summary + full path also gets detail)
```

### Language handling

Responds **in whatever language the user is writing in**, with no separate language setting —
ask in Korean and it answers in Korean, ask in English and it answers in English. Trigger
keywords (e.g. "fix this" / "수정해줘") are also recognized regardless of language.

### Safety mechanisms, summarized

- **Branch protection**: on `main`/`master`/`dev`/`develop`, code changes are blocked and the
  user is told to create a new branch.
- **DB read-only**: the PostgreSQL MCP blocks writes at the engine level
  (`BEGIN TRANSACTION READ ONLY`); any other path requires a SELECT-only account.
- **No auto-install**: DB clients, external skills like `frontend-design`, and MCP servers are
  all detected and suggested — never installed automatically.
- **No unapproved auto-progress**: if verification finds a problem, it always asks the user
  before reworking; after 3 cumulative design-report rejections, it stops auto-revising.
- **Always reports a summary when done**: regardless of the lightweight or full path, a brief
  summary of what changed is always delivered.

---

## Design principles

- **Separating generic from project-specific**: this plugin only holds a generic
  checklist/engine — project-specific conventions (naming/alias rules, etc.) are read from
  each project's own `CLAUDE.md`.
- **Third-party MCP is never forced**: there's no official Anthropic MCP for MySQL/MSSQL, so
  the plugin doesn't bundle a specific vendor — `/dev-pipeline-setup` only detects and
  suggests. Whether to install one is each project's own decision.
- **Team token cost is a known blind spot**: in this harness, a named teammate's own token
  usage isn't exposed to itself or to the lead. `team-pipeline` can't report an accurate $/token
  figure for its own execution — judge and communicate its cost in terms of wall-clock time and
  task scope instead. Confirmed by direct A/B testing (see project issue history).
