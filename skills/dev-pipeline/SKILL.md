---
name: dev-pipeline
description: >
  Orchestrates the full development pipeline: request classification → (depending on scope)
  design-report approval → execution via team-pipeline → verification → final report.
  Triggers when the user requests a source code change, feature implementation, or bug fix.
  Does NOT trigger for pure investigation-only requests (no code-change intent, e.g. no words
  like "fix"/"change"/"modify"/"add"/"remove"/"refactor" or their equivalent in whatever
  language the user wrote in — e.g. "수정", "변경", "고쳐", "바꿔", "추가해", "삭제해", "리팩토링"
  in Korean) — answer those directly instead.
---

# dev-pipeline

Always respond to the user in whichever language they are writing in — do not assume Korean
or English. The step numbers/procedure below are internal instructions and stay in English
regardless of the user's language; only your actual replies to the user should match theirs.

## 0. Classify the request

Classify the user's request into one of three categories.

1. **Investigation-only** (root-cause analysis, understanding existing code, checking data, etc. —
   no code-change intent in whatever language the request is written in, e.g. no "fix"/"change"/
   "modify"/"add"/"remove"/"refactor", or Korean equivalents like "수정", "변경", "고쳐", "바꿔",
   "추가해", "삭제해", "리팩토링")
   → Do not enter this pipeline. Investigate and answer directly in the current session, then stop.
2. **Lightweight change** (3 or fewer files affected, and no core Facade/Service business logic
   or DB schema change involved)
   → Proceed with "A. Lightweight path" below.
3. **Full change** (4+ files, or any core-logic/DB-schema change)
   → Proceed with "B. Full path" below.

When unsure, default to the full path (choose the safer option).

---

## A. Lightweight path

1. Summarize what will change in 1-2 sentences and simply ask the user whether to proceed
   (in their own language). Do not write a design report.
2. Once approved, go straight to "2. Execution" below.
3. After execution, deliver only the **mandatory summary** from "3. Completion report".
   The detailed report may be omitted.

---

## B. Full path

### B-1. Write the design report

Actually read and understand the relevant code. If DB context is needed, use the `db-inspect`
skill to check schema/data — never guess.

The report must include (be concrete, never vague):
- **List of files to be changed** (real paths)
- **What changes in each file** (current code → intended change)
- **Blast radius** (which other features/screens/APIs this touches)
- **Risks** (if any)

### B-2. Approval loop

1. Present the report to the user and ask for approval or requested revisions.
2. If revisions are requested, incorporate them, rewrite the report, and return to B-2-1.
3. **After 3 cumulative rejections**, stop auto-revising. Ask the user to state precisely
   what outcome they want, and only draft the next report after receiving that answer.
4. Once approved, proceed to "2. Execution".

---

## 2. Execution (shared)

Using the approved content as the work order (the 1-2 sentence summary for the lightweight
path, or the approved design report for the full path), invoke the `team-pipeline` skill.
`team-pipeline` handles branch safety checks, team creation/reuse, the actual code changes,
and verification (build/test + the `code-review` checklist).

---

## 3. Completion report

Once `team-pipeline` returns its result, always deliver both of the following:

1. **Mandatory summary (a few sentences, always included)**: a short summary of what was
   changed and how, at a glance, in the user's own language. Never skip this — regardless of
   lightweight or full path, the user must immediately know what this pipeline changed.
2. **Detailed content** (full path only): whether the request was fulfilled, any issues/critical
   problems found during verification, and what went well. The lightweight path may omit this
   if the mandatory summary already covers it.
