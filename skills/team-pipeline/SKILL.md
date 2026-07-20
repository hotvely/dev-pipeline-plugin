---
name: team-pipeline
description: >
  Sets up a 3-role Agent Teams pipeline (lead → code-fix teammate → verification teammate →
  lead final report). Triggers on "파이프라인 시작", "파이프라인 시작해", "팀으로 작업해줘",
  "분석-수정-검증으로 진행해줘". Does not create a team for investigation-only requests with
  no code-change intent. If a team already exists and is relevant, reuses it; if unrelated,
  disbands it and creates a fresh one.
---

# team-pipeline

## 0. Decide whether this request needs a code change

Check whether the request contains code-change intent words: "수정", "변경", "고쳐", "바꿔",
"추가해", "삭제해", "리팩토링".

- **Absent** (e.g., root-cause analysis, code/logic investigation, data check) →
  Do not form a team. Investigate and answer directly in the current session, then stop.
- **Present** → proceed to step 1.

## 1. Check for an existing team + relevance

Check whether "코드수정 담당" and "검증 담당" teammates already exist in this session.

- **No team exists** → proceed to step 2.
- **Team exists** — decide whether this new request relates to what that team was (or is)
  working on.
  - **Related** → do not recreate. Tell the user "이미 팀이 꾸려져 있습니다" and stop.
  - **Unrelated** → disband the existing team first:
    1. Send each teammate a `SendMessage` with
       `{"type": "shutdown_request", "reason": "새로운 무관한 작업으로 팀 재구성"}`.
    2. Once a teammate replies `shutdown_response(approve: true)`, it terminates.
    3. If a teammate does not respond in a reasonable time, force-stop it with `TaskStop`
       using its name.
    4. After disbanding, proceed to step 2 to build a fresh team.

## 2. Roles

- **Lead (me, current session)**: analyzes the request, checks each stage's result, gives the
  user the final report.
- **Teammate "코드수정 담당"**: receives the lead's work order and actually modifies the source code.
- **Teammate "검증 담당"**: receives the code-fix result and verifies it (build/test + code review).

## 3. Create the team

Create 2 teammates with this intent:

> "코드수정 담당"과 "검증 담당" 역할로 팀원 2명을 만들어줘.

## 4. Branch safety check (required before instructing the code-fix teammate)

Before instructing "코드수정 담당", check the current branch:

```bash
git branch --show-current
```

- If the result is `main`, `master`, `dev`, `develop`, or an equivalent protected branch,
  **do not proceed with any code change.** Tell the user, in Korean:
  ```
  현재 보호 브랜치({branch명})에 있습니다. 새 브랜치를 만든 뒤 다시 실행해주세요.
  예: git checkout -b feature/작업명
  ```
- Otherwise, proceed to step 5.

## 5. Execution procedure

1. Turn the user's request (or the design report approved by `dev-pipeline`) into a concrete
   work order.
2. Hand the work order to "코드수정 담당" and instruct it to start.
   - If the work touches frontend/UI (HTML, CSS, JSP screens, React, etc.), check whether the
     `frontend-design` skill is currently available. If yes, instruct the teammate to follow it.
     If not, skip this and proceed as usual — **never auto-install it.** If relevant, just
     mention the install command for reference: `npx skills add anthropics/skills --skill frontend-design`.
   - If DB schema/data needs checking, instruct the teammate to use the `db-inspect` skill.
3. Once "코드수정 담당" finishes, it must **report to the lead first**, not directly to "검증 담당".
4. The lead reviews the result.
   - If it's clearly incomplete or diverges from the instructions, send it back to
     "코드수정 담당" for rework instead of forwarding it to verification.
   - Otherwise, forward the result to "검증 담당" and instruct it to verify.
5. Once "검증 담당" finishes, it reports to the lead. Verification always includes both:
   - Actually running the build/test (never guess the result)
   - A code review against the `code-review` skill's checklist
   - **No problems found** → the lead summarizes everything and gives the user the final report.
   - **Problems found** → the lead **asks the user first** whether to rework. Never loop
     rework automatically.
     - If the user approves: hand the issues from "검증 담당" to "코드수정 담당" for rework,
       then return to step 2.
     - If the user does not approve: report the found issues to the user as-is and stop.

## 6. Notes

- Instructions to teammates must include exact file paths and a concrete scope of change —
  never leave them ambiguous.
- "검증 담당" must always actually run the build/tests (never guess the outcome).
- The lead must always know the current stage of progress and be able to answer immediately
  if the user asks for a status update mid-way.
- If a query other than a read (INSERT/UPDATE/DELETE/DDL) seems necessary during any DB-related
  work, never run it on your own judgment — always get explicit user confirmation first.
