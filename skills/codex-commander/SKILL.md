---
name: codex-commander
description: >-
  Use this skill when the user wants Antigravity to act as the main architect/commander
  and autonomously dispatch coding, refactoring, test-writing, or code-review work to
  OpenAI Codex CLI (`codex exec` / `codex exec resume` / `codex exec review`).
  Trigger on phrases like "让 codex 干活", "指挥 codex", "交给 codex 写", "开工，codex 上",
  "让 codex 审查", or whenever the user aligns architecture/constraints here and expects
  Codex to execute the heavy implementation end-to-end.
---

# Codex Commander Workflow (Antigravity 主指挥官 + Codex 编码引擎)

Antigravity acts as the **Tech Lead / Architect / Commander** (clear human communication, architecture & constraint design, task decomposition, independent diff/test verification, rework control, final human-readable report).
**Codex CLI** (`codex exec`) acts as the **Heavy-Duty Coding Worker & Independent Reviewer**.

## Core Rules & Compliance

1. **Official CLI Only (Zero Ban Risk)**: Always invoke the unmodified local `codex` CLI (`codex exec`, `codex exec resume`, `codex exec review`). Never extract OAuth tokens, never proxy raw model traffic, never pool multiple accounts.
2. **Windows Non-TTY Stdin Fix (CRITICAL)**: In Antigravity's non-TTY PowerShell runner, bare `codex exec ...` blocks forever on `Reading additional input from stdin...`. Always close stdin cleanly by piping `"" |` before `codex exec ...` (or piping a UTF-8 spec file into `-`).
3. **Non-Interactive Approval Policy (CRITICAL)**: Always pass `-c 'approval_policy="never"'` (or `--approve-for-me`) alongside `-s workspace-write` / `-s read-only`. Otherwise `codex exec` immediately rejects its own shell/test commands in non-interactive mode.
4. **Avoid PowerShell Escaping Bugs**: Never stuff long multiline Chinese specs or code blocks directly into a PowerShell command argument. Write detailed specs/feedback into a UTF-8 `.md` file first, then point Codex to that file via a short ASCII prompt (or pipe the file via UTF-8 stdin).
5. **Never Trust Blindly**: After every Codex run, Antigravity MUST inspect `git status`, `git diff`, and run real build/typecheck/test verification before reporting success.
6. **Anti-Loop Cap**: At most **3 automated rework rounds** (`codex exec resume`) per task. If still failing after 3 rounds, stop immediately and escalate to the user with a concise root-cause diagnosis and options.

---

## Codex CLI model and reasoning effort

For Codex CLI delegation, use gpt-6.3-astra with xhigh reasoning unless the user explicitly requests another setting for this task. Apply the model and effort options to the coding, review and rework invocations below where supported. Use -m gpt-6.3-astra and -c 'model_reasoning_effort="xhigh"' for new runs. Check the effective settings on resume. Do not switch models based on complexity or retries. Leave the user's global configuration and service tier unchanged.

---

## Standard 5-Step Autonomous Loop

### Step 1: Align Architecture & Constraints (Before Coding)
Before launching Codex on a non-trivial task, make sure these 5 items are crystal clear with the user:
1. **Goal & Acceptance Criteria**: What "done" looks like.
2. **Architecture & Interfaces**: Key modules, data structures, API/protocol contracts.
3. **Scope Guardrails**: Which files/directories Codex MAY touch, and which are strictly off-limits.
4. **Constraints**: Tech stack, style/perf/security rules, backward compatibility.
5. **Verification Commands**: Exact build, lint, typecheck, or test commands that must pass.

Once the user says "开工" / approves the plan, run Steps 2–5 **autonomously** without asking unnecessary intermediate questions unless a genuine architectural ambiguity arises.

### Step 2: Write a Clean Task Spec File
Write a crisp UTF-8 spec file inside the target repo (e.g., `<REPO>\.codex-spec.tmp.md`) using `write_file`:

```markdown
# Task Spec: <Short Title>

## Goal
<Clear outcome>

## Architecture & Interfaces
<Exact types, signatures, flow, edge cases>

## Scope Guardrails
- Allowed to edit/create: <paths>
- DO NOT modify: <paths>
- Do NOT introduce unnecessary dependencies or unrelated refactors.

## Required Verification
Run these commands and fix any failures before finishing:
- `<test/typecheck/build command>`

## Output
Briefly summarize: (1) modified files, (2) key decisions, (3) verification command results.
```

> Always delete `.codex-spec.tmp.md`, `.codex-feedback.tmp.md`, and `.codex-out.tmp.md` during Step 5 cleanup so `git status` stays spotless.

### Step 3: Dispatch to Codex (`codex exec`)
`codex exec` requires network access to OpenAI, so run it with `BypassSandbox: true`, `WaitMsBeforeAsync: 10000`, and a sensible `NotificationTimeoutSeconds` (e.g., `180`–`300`) — do not poll.

**Single-Task Implementation (Standard):**
```powershell
"" | codex exec -C "<REPO_DIR>" -s workspace-write -c 'approval_policy="never"' --json -o "<REPO_DIR>\.codex-out.tmp.md" "Read <REPO_DIR>\.codex-spec.tmp.md and implement every requirement strictly within the stated scope guardrails. Run the required verification commands and write a concise final summary."
```

**Parallel Multi-Module Tasks (Large Features):**
Only split into parallel workers when subtasks touch **strictly disjoint files/modules**.
- Use `--worktree` (Codex managed Git worktree) or pre-create isolated worktrees (`git worktree add`), launch one `codex exec` per worktree in parallel, verify each worktree independently, then merge cleanly into the working branch and remove temporary worktrees.

**Independent Code Review / Audit (Read-Only):**
```powershell
"" | codex exec review --uncommitted -c 'approval_policy="never"' -o "<REPO_DIR>\.codex-review.tmp.md"
```
Or against a base branch:
```powershell
"" | codex exec review --base main -c 'approval_policy="never"' -o "<REPO_DIR>\.codex-review.tmp.md"
```

### Step 4: Verify Independently & Auto-Rework via `resume`
1. Parse the `thread_id` from the first `thread.started` JSONL event in `codex exec --json` stdout, and read `<REPO_DIR>\.codex-out.tmp.md`.
2. Independently inspect the workspace:
   - Check `git status --short` and `git diff --stat` (verify Codex obeyed file guardrails and didn't leave junk).
   - Review critical logic diffs carefully.
   - Run the project's build / typecheck / unit tests yourself.
3. **If any check fails or architecture drifted**:
   - Write concrete, actionable fixes + exact error output into `<REPO_DIR>\.codex-feedback.tmp.md`.
   - Resume the exact same Codex session (preserving full codebase context) to fix it:
     ```powershell
     "" | codex exec resume <THREAD_ID> -c 'approval_policy="never"' --json -o "<REPO_DIR>\.codex-out.tmp.md" "Read <REPO_DIR>\.codex-feedback.tmp.md and fix every listed issue without breaking existing behavior, then re-run verification."
     ```
   - Repeat verification (max 3 rework rounds).

### Step 5: Cleanup & Clear Human Report
1. Remove all temporary `.codex-*.tmp.md` files and confirm `git status` only contains intended changes.
2. Deliver a concise, human-friendly report to the user covering:
   - **What changed** (grouped by module/file with clickable file links).
   - **Verification results** (exact commands run and pass/fail status).
   - **Key trade-offs / follow-up items** (only what actually needs the user's attention).
