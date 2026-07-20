---
name: code-review
description: >
  Reviews changed files for security vulnerabilities, quality issues, and convention
  violations, using a project-configured checklist. Triggers on requests like "review the code",
  "check before I commit", or the equivalent in any language (e.g. Korean "코드 리뷰해줘",
  "리뷰해줘", "코드 검수해줘", "커밋 전 확인해줘", "변경사항 점검해줘").
---

# code-review

Always respond to the user in whichever language they are writing in — do not assume Korean
or English. The step numbers/procedure below are internal instructions and stay in English
regardless of the user's language; only your actual replies/output tables should match theirs.

## 0. Load project configuration

Look for `.claude/dev-pipeline.config.json` in the project root (written by the
`/dev-pipeline-setup` command).

- **Found** → use its `checklist` section to decide which modules below are active.
- **Not found** → tell the user once (in their language): "No project config found. Run
  `/dev-pipeline-setup` first to pick the checklist that fits this project." Then fall back to
  these defaults and continue: `java: true, mybatis: true, jsp: true`.
- Project-specific rules beyond the generic checklist (e.g. a team's own naming/alias
  conventions) are NOT hardcoded here — read them from the project's own `CLAUDE.md` if present,
  and apply them in addition to the modules below.

## 1. Find changed files

```bash
git status --porcelain
```

Review modified (M), staged-added (A), and new (??) files among `.java`, `.jsp`, `.xml`.
If there are 10+ files, prioritize the larger/riskier ones.

## 2. Checklist by file type

### Generic (always active)
- [ ] SQL injection risk — building queries via string concatenation
- [ ] XSS risk — echoing user input unescaped
- [ ] Missing null checks — code that can NPE
- [ ] External calls (mail, SMS, API) without try-catch
- [ ] `@Transactional` scope appropriateness
- [ ] Hardcoded values (IPs, passwords, paths, etc.)
- [ ] Unused imports / commented-out code

### `mybatis` module (if enabled) — MyBatis XML (MapperAppend)
- [ ] Use of `${}` — SQL injection risk (prefer `#{}`)
- [ ] Column names actually exist in the schema — **never guess**; if `db-inspect` is
      available, verify against the real schema instead of assuming
- [ ] Missing `LEFT JOIN` causing potential data loss
- [ ] Any DB-engine-specific function usage that may not port across engines
      (e.g. a MySQL/Oracle-only function used where the project targets PostgreSQL, or vice versa)

### `jsp` module (if enabled)
- [ ] XSS risk when outputting `${}` (is `c:out` / `fn:escapeXml` used?)
- [ ] Hardcoded URLs (context path not used)
- [ ] Use of scriptlets (`<% %>`) — prefer JSTL/EL
- [ ] Unused variables/functions

## 3. History check (git blame)

Before including a suspected issue in the final result, check it with:
```bash
git blame -L <start>,<end> <file>
```
- If the line was newly added/changed in this diff, keep it as a genuine finding.
- If the line predates this diff, classify it as a "pre-existing issue" — this will lower its
  confidence score in step 4.
- If the commit message explains intent (e.g. "temporary workaround", "PostgreSQL migration
  fix"), use that context when judging false positives.
- If a wiki-style knowledge base skill is available in this project (e.g. `team-wiki`,
  `llm-wiki`), briefly check whether this exact pattern was already flagged before and judged
  a false positive — skip this if no such skill exists, it's optional context.

## 4. Confidence scoring (false-positive filter)

If step 2 found 2 or fewer issues total, skip the scoring below and just include them directly
with your best judgment on severity — the overhead of scoring isn't worth it at that volume.
Otherwise, re-score every issue found in step 2 from 0-100:
- **0**: false positive — pre-existing issue not introduced by this change, or code that looks
  buggy but isn't
- **25**: somewhat confident — may be real but unverified; for style issues, not explicitly
  called out in the checklist
- **50**: moderately confident — verified real, but minor or low-frequency
- **75**: highly confident — likely to occur in practice and affects functionality
- **100**: certain — clear evidence, will definitely occur

Drop anything scoring below 80. Treat these as false positives:
- Pre-existing issue per step 3's git blame check
- Code that looks buggy but isn't actually a problem
- Syntax/formatting issues an IDE or compiler would already catch
- An intentional change per the commit message or code comments
- An issue found on a line the user did not modify in this change

## 5. Output

List only issues scoring 80+, per file, as a markdown table (translate the header/labels to
the user's language, keeping this structure):

| File | Line | Severity | Category | Description |
|------|------|----------|----------|--------------|

Severity levels:
- **High**: security vulnerability, data-loss risk
- **Medium**: likely bug, performance issue
- **Low**: convention violation, suggested improvement

If there are no issues, say so plainly (e.g. "Review complete — no issues found"), in the
user's language.

## Notes
- Never modify code directly — this skill only reviews.
- Never run a commit command.
- Auto-generated files (e.g. `ext/generator/`) are out of scope — confirm the project's
  generated-file paths via its `CLAUDE.md` if unclear.
