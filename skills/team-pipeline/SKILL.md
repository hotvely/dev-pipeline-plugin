---
name: team-pipeline
description: >
  Sets up a 3-role Agent Teams pipeline (lead → code-fixer teammate → verifier teammate →
  lead final report). Triggers on requests like "start the pipeline", "work as a team",
  "파이프라인 시작해", "팀으로 작업해줘", or similar phrasing in any language. Does not create
  a team for investigation-only requests with no code-change intent. If a team already exists
  and is relevant, reuses it; if unrelated, disbands it and creates a fresh one.
---

# team-pipeline

Always respond to the user in whichever language they are writing in — do not assume Korean
or English. The step numbers/procedure below are internal instructions and stay in English
regardless of the user's language; only your actual replies to the user should match theirs.

## 0. Decide whether this request needs a code change

Check whether the request expresses an intent to change code (e.g. "fix", "change", "modify",
"add", "remove", "refactor" — or the equivalent in whatever language the user wrote in, such as
"수정", "변경", "고쳐", "바꿔", "추가해", "삭제해", "리팩토링" in Korean).

- **Absent** (e.g., root-cause analysis, code/logic investigation, data check) →
  Do not form a team. Investigate and answer directly in the current session, then stop.
- **Present** → proceed to step 1.

## 1. Check for an existing team + relevance

Check whether "code-fixer" and "verifier" teammates already exist in this session.

- **No team exists** → proceed to step 2.
- **Team exists** — decide whether this new request relates to what that team was (or is)
  working on.
  - **Related** → do not recreate. Tell the user a team is already assembled, and stop.
  - **Unrelated** → disband the existing team first:
    1. Send each teammate a `SendMessage` with
       `{"type": "shutdown_request", "reason": "reassembling the team for an unrelated new task"}`.
    2. Once a teammate replies `shutdown_response(approve: true)`, it terminates.
    3. If a teammate does not respond in a reasonable time, force-stop it with `TaskStop`
       using its name.
    4. After disbanding, proceed to step 2 to build a fresh team.

## 2. Roles

- **Lead (me, current session)**: analyzes the request, checks each stage's result, gives the
  user the final report.
- **Teammate "code-fixer"**: receives the lead's work order and actually modifies the source code.
- **Teammate "verifier"**: receives the code-fix result and verifies it (build/test + code review).

## 3. Create the team

Create 2 teammates with this intent:

> Create 2 teammates with the roles "code-fixer" and "verifier".

## 4. Branch safety check (required before instructing the code-fixer)

Before instructing "code-fixer", check the current branch:

```bash
git branch --show-current
```

- If the result is `main`, `master`, `dev`, `develop`, or an equivalent protected branch,
  **do not proceed with any code change.** Tell the user (translate to their language if not
  English):
  ```
  You're on a protected branch ({branch name}). Please create a new branch and re-run.
  Example: git checkout -b feature/your-work
  ```
- Otherwise, proceed to step 5.

## 5. Execution procedure

1. Turn the user's request (or the design report approved by `dev-pipeline`) into a concrete
   work order.
2. Hand the work order to "code-fixer" and instruct it to start.
   - If the work touches frontend/UI (HTML, CSS, JSP screens, React, etc.), check whether the
     `frontend-design` skill is currently available. If yes, instruct the teammate to follow it.
     If not, skip this and proceed as usual — **never auto-install it.** If relevant, just
     mention the install command for reference: `npx skills add anthropics/skills --skill frontend-design`.
   - If DB schema/data needs checking, instruct the teammate to use the `db-inspect` skill.
3. Once "code-fixer" finishes, it must **report to the lead first**, not directly to "verifier".
4. The lead reviews the result.
   - If it's clearly incomplete or diverges from the instructions, send it back to
     "code-fixer" for rework instead of forwarding it to verification.
   - Otherwise, forward the result to "verifier" and instruct it to verify.
5. Once "verifier" finishes, it reports to the lead. Verification always includes both:
   - Actually running the build/test (never guess the result)
   - A code review against the `code-review` skill's checklist
   - **No problems found** → the lead summarizes everything and gives the user the final report.
   - **Problems found** → the lead **asks the user first** whether to rework. Never loop
     rework automatically.
     - If the user approves: hand the issues from "verifier" to "code-fixer" for rework,
       then return to step 2.
     - If the user does not approve: report the found issues to the user as-is and stop.

## 6. Notes

- Instructions to teammates must include exact file paths and a concrete scope of change —
  never leave them ambiguous.
- "verifier" must always actually run the build/tests (never guess the outcome).
- The lead must always know the current stage of progress and be able to answer immediately
  if the user asks for a status update mid-way.
- If a query other than a read (INSERT/UPDATE/DELETE/DDL) seems necessary during any DB-related
  work, never run it on your own judgment — always get explicit user confirmation first.
- **Never spawn a placeholder/filler subagent just to "wait" for a teammate's response.**
  Waiting for a `SendMessage` reply is synchronous by nature — just wait for it. Spawning an
  extra agent for this reason wastes tokens (an idle one-turn subagent still costs the full
  fixed overhead of starting a fresh context) and does no real work.
- **Token cost of the team itself is not observable.** Named teammates don't expose their own
  token usage to themselves or to the lead in this harness. Don't report a token/cost figure
  for what "code-fixer"/"verifier" actually consumed — you don't have that number. Judge and
  communicate cost in terms of wall-clock time and task scope instead.
