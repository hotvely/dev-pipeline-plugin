---
name: dev-pipeline
description: >
  Orchestrates the full development pipeline: request classification → (depending on scope)
  either a lean direct fix or design-report approval → team-based execution → verification →
  final report. Triggers when the user requests a source code change, feature implementation,
  or bug fix. Does NOT trigger for pure investigation-only requests (no code-change intent,
  e.g. no words like "fix"/"change"/"modify"/"add"/"remove"/"refactor" or their equivalent in
  whatever language the user wrote in — e.g. "수정", "변경", "고쳐", "바꿔", "추가해", "삭제해",
  "리팩토링" in Korean) — answer those directly instead.
---

# dev-pipeline

Always respond to the user in whichever language they are writing in — do not assume Korean
or English. The step numbers/procedure below are internal instructions and stay in English
regardless of the user's language; only your actual replies to the user should match theirs.

Token cost matters — don't reach for heavier machinery than a request actually needs. The
lightweight path below deliberately avoids spinning up a full Agent Teams team, since that
means loading 2 extra full agent contexts (code-fixer + verifier) for what might be a 1-line
fix. Reserve `team-pipeline`'s full ceremony for changes that actually warrant it.

## 0. Classify the request

Classify the user's request into one of three categories.

1. **Investigation-only** (root-cause analysis, understanding existing code, checking data, etc. —
   no code-change intent in whatever language the request is written in, e.g. no "fix"/"change"/
   "modify"/"add"/"remove"/"refactor", or Korean equivalents like "수정", "변경", "고쳐", "바꿔",
   "추가해", "삭제해", "리팩토링")
   → Do not enter this pipeline. Investigate and answer directly in the current session, then stop.
2. **Lightweight change** — a uniform, mechanical change: the exact same transformation applied
   identically at every affected location (e.g. a display-text/label fix, a rename, a consistent
   formatting change), where the changed value is purely cosmetic/display and is never read,
   compared, or branched on in logic — AND it doesn't touch core Facade/Service business logic
   or DB schema. This applies **regardless of file count** — 1 location or 50. File count by
   itself is not the deciding factor; a change touching many files is still lightweight if every
   location is genuinely the same case.
   → Proceed with "A. Lightweight path" below.
3. **Full change** — anything that doesn't meet every lightweight criterion above: different
   logic needed per location, touches core business logic or DB schema, or the changed value is
   used in a comparison/branch (not just displayed) anywhere.
   → Proceed with "B. Full path" below.

When unsure, default to the full path (choose the safer option). A large number of affected
locations isn't itself a reason to go heavier, but it *is* a reason to verify more carefully —
see A.2.a below — since "many occurrences" raises the odds that at least one isn't actually the
same case as the rest.

If a wiki-style knowledge base skill is available in this project (e.g. `team-wiki`, `llm-wiki`,
or noted as in use in `dev-pipeline.config.json` from `/dev-pipeline-setup`), briefly check it
for relevant history before either path below — a prior decision or known gotcha can save a
wrong guess. This is optional context, not a hard requirement; skip silently if none exists.

---

## A. Lightweight path

Do this directly in the current session — do not invoke `team-pipeline` here.

1. Summarize what will change in 1-2 sentences and simply ask the user whether to proceed
   (in their own language). Do not write a design report.
2. Once approved:
   a. **Branch safety check**: run `git branch --show-current`. If it's `main`, `master`,
      `dev`, `develop`, or an equivalent protected branch, stop and tell the user to create a
      new branch and re-run (e.g. `git checkout -b feature/your-work`) — do not proceed.
   b. **If more than one location is affected, verify each occurrence individually before
      editing anything** — don't assume a search match means it's the same case. Check the
      surrounding context of every hit for anything that changes its meaning (e.g. a
      similar-looking string that's actually a different compound term, or one that's read/
      compared in logic rather than just displayed). Exclude anything that doesn't genuinely
      match, and if that changes the scope meaningfully, briefly tell the user what got
      excluded and why before proceeding.
   c. Make the change directly with your own file-editing tools.
   d. **Light verification**: actually run the project's build/test (never guess the result).
      Also do a quick pass against `code-review`'s generic checklist for the files you touched —
      a full confidence-scoring pass isn't necessary here given the small scope, just use
      reasonable judgment.
   e. If a problem turns up, fix it directly and re-verify — no need for a separate approval
      round-trip for a lightweight change, but tell the user in the completion report either way.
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
4. Once approved, proceed to "B-3. Execution".

### B-3. Execution

Using the approved design report as the work order, invoke the `team-pipeline` skill.
`team-pipeline` handles branch safety checks, team creation/reuse, the actual code changes,
and full verification (build/test + the `code-review` checklist with confidence scoring).
This is where the heavier, multi-agent ceremony is actually worth its token cost.

---

## 3. Completion report

Once execution finishes (either path A directly, or `team-pipeline`'s result for path B),
always deliver both of the following:

1. **Mandatory summary (a few sentences, always included)**: a short summary of what was
   changed and how, at a glance, in the user's own language. Never skip this — regardless of
   lightweight or full path, the user must immediately know what this pipeline changed.
2. **Detailed content** (full path only): whether the request was fulfilled, any issues/critical
   problems found during verification, and what went well. The lightweight path may omit this
   if the mandatory summary already covers it.

If a wiki skill is available (per step 0) and something worth remembering came up (a gotcha, a
non-obvious decision, a false-positive pattern), consider noting it there so future runs benefit
— but don't force this if there's nothing genuinely worth recording.
