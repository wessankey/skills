---
name: review-ticket
description: Review a ticket's code changes with parallel reviewer agents in T3 Code, on three axes - Spec, Standards and Correctness. Use when the user asks to review work against a ticket, or when another skill needs a review round.
argument-hint: "<ticket id or URL>, against <base>, with <models>"
---

# Review a ticket

Run **one review round** and return its findings. The round is read-only: whoever called this skill decides what to fix.

Three **axes**, each a separate review so that passing one can't mask failing another:

| Axis        | Question                                        | Brief                                        |
| ----------- | ----------------------------------------------- | -------------------------------------------- |
| Spec        | Does it do what the ticket asked, and no more?  | [axes/spec.md](axes/spec.md)                 |
| Standards   | Does it follow this repo's conventions?         | [axes/standards.md](axes/standards.md)       |
| Correctness | Does it work, safely, with tests that prove it? | [axes/correctness.md](axes/correctness.md)   |

It needs T3 Code's `delegate_task`. Without it, say so and stop.

## 1. Gather the inputs

Use what the caller gave you. Fill any gap like this:

- **Ticket**: from the branch name, commits or PR, read with its comments and images. If there's none, ask; if the user says there is no spec, skip the Spec axis and report it as skipped.
- **Acceptance criteria**: from the ticket.
- **Base**: the remote default branch.
- **Reviewers**: one, on this thread's model.
- **Check results**: "not run".

Resolve each model to an exact provider and id with `orchestrator_capabilities`, unless the caller already did. If one is unavailable, ask.

The change must be in this checkout. The diff is `git diff --merge-base <base>` plus untracked files (`git ls-files --others --exclude-standard`). Confirm that the base resolves and the diff isn't empty before starting any reviewer. Pass the base as a commit SHA.

For the Standards axis, list every file in the repo that documents how code should be written, such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md` and ADRs.

## 2. Assign the reviews

**First round**:

- The **main reviewer**, the first model named, gets one child per axis. A focus adds emphasis to the matching axis.
- Every **extra reviewer** gets one child, on Correctness. A focus or axis named by the user replaces that.

**Re-review**, when the caller supplies fixes to check: one child per model, covering only the fixes.

## 3. Start the reviewers

Start every child at once, each a new `delegate_task` with `role: "review"`, `isolation: "shared"` and a title naming the axis and model. Start them all yourself; children start no agents of their own.

A child sees only its brief, and some providers can't read files outside the checkout, so paste everything in. Every brief holds:

- the ticket text, acceptance criteria, approved plan if any, and check results
- the base SHA, both diff commands, and `git log <base>..HEAD --oneline`
- any focus
- these rules:
  - Read the diff and the surrounding code. Leave every file, commit and branch as it is, since other agents share the checkout.
  - Do the review yourself, without subagents.
  - Report each finding with file and line, a severity (high, medium or low), and the evidence your brief asks for. If you find nothing, say so.

Then add, for the **first round**, the full text of the axis brief, plus the standards file list for Standards.

For a **re-review**, add instead the commit range of the fixes, the accepted findings, and the rejected findings with reasons. Ask whether each accepted finding is really fixed, whether the fixes broke anything or strayed from the ticket, and whether any rejection is wrong.

Reviewers work independently: in the first round, never show one another's findings.

End your turn and let T3 wake you. If a child errors or returns nothing usable, retry it once. If it fails again, report that review as **missing**.

## 4. Report

The round is done when every assigned review has reported or is marked missing.

Group findings under `## Spec`, `## Standards` and `## Correctness`, each naming the reviewer that raised it. Put a re-review's findings under the axis they belong to. Merge duplicates only within an axis, and don't rank across axes. End with the count and worst finding per axis, and any skipped or missing reviews.

If another skill called this one, carry on with that skill's next step. Otherwise give the user the report.
