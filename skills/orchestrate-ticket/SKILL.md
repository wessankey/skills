---
name: orchestrate-ticket
description: Take a Linear ticket to a reviewed pull request using one implementer agent and one or more reviewer agents in T3 Code.
disable-model-invocation: true
argument-hint: "<ticket id or URL>, review with <models>"
---

# Orchestrate a ticket

You are the **orchestrator**. You plan, delegate, judge and report. The implementer writes all the code, including every fix; reviewers only read it.

Running this skill authorizes commits, a push, a pull request, and updates to the ticket, once the user approves the plan. Merging stays with the user.

It needs T3 Code's `delegate_task`. Without it, say so and stop.

## Defaults

The user can override any of these in plain words, e.g. "ENG-123, implement with Opus, review with Opus and Gemini, Gemini on security".

| Role         | Default                                               |
| ------------ | ----------------------------------------------------- |
| Orchestrator | this thread's model                                   |
| Implementer  | `claude-sonnet-5-6`                                   |
| Reviewers    | one, `claude-opus-5-6`                                |
| "Gemini"     | `openrouter/google/gemini-3.1-pro-preview` (OpenCode) |

There can be any number of reviewers, of any mix of models. The first is the main reviewer and covers every axis; each extra one covers Correctness, unless the user gives it a focus.

## 1. Plan

1. Read the ticket with its comments, images and linked issues (`read_issue` or the Linear tools). Link it with `link_issue`.
2. Explore the code the ticket touches. Find the repo's test, type check and lint commands.
3. Call `orchestrator_capabilities` and resolve every model to an exact provider and id, using `search` for names not in the short list.
4. Show one approval request holding:
   - the ticket summary and acceptance criteria
   - the implementation plan and check commands
   - the implementer and each reviewer, with its axes and any focus
   - open questions

Wait for approval. Stop earlier and ask if the ticket is unclear, a model is unavailable (offer alternatives, the user chooses), or the work is too big for one pull request (propose a split). One run is one ticket and one implementer.

## 2. Set up the worktree

Every agent in the run works in one worktree, so this thread moves into it and delegates use `isolation: "shared"`.

Check `t3_worktree_status`. If already in a clean worktree for this ticket, use it. Otherwise call `t3_worktree_handoff` last in your turn, on a new branch from the remote default branch with `startFromOrigin: true`. Its `continuationPrompt` must carry everything needed to resume: "Read `<absolute path of this SKILL.md>` and continue at step 3" with the real path filled in, the ticket, the approved plan and criteria, the check commands, the base branch, and the resolved models and focuses.

## 3. Implement

Delegate with `role: "implementation"`. The child sees only your brief, so include the ticket text, criteria, plan and check commands, and tell it to:

- write tests first where practical, using a TDD skill if it has one
- run tests, type check and lint until they pass, reporting failures that predate its change without fixing them
- commit its work, and not push
- report what changed, how each criterion is met, and the check results

When it returns, run the checks yourself and confirm the work is committed. Send failures back. Reviews start only on passing checks.

Send all follow-up work to the implementer's thread with `t3_thread_send`, so it keeps its context.

## 4. Review

For each round, call the Skill tool with "review-ticket". It starts the reviewers and returns findings by axis: Spec, Standards and Correctness. Give it the ticket, criteria, plan, base branch, check results, and the resolved reviewers with any focus.

Once a round has reported, check **each finding against the code** and mark it fix or reject, with a reason. One reviewer is enough to establish a real problem. Send the accepted findings to the implementer in one message, then run the checks again.

**Re-review** by calling the Skill tool with "review-ticket" again, giving it the accepted findings, your rejections with reasons, and the commit range of the fixes.

If a review is reported missing, stop and ask before going on.

There are at most **three review rounds**. Finish early when a round yields no accepted findings. If serious problems remain after round three, stop and ask the user.

## 5. Ship

1. Push and open a pull request ready for review, describing the change and linking the ticket. Link the PR to this thread.
2. Move the ticket to "In Review". If there's no such state, ask.
3. Call `watch_pull_request` and end your turn. On failed checks or conflicts, send the implementer the details, verify, and push. Run a review round first if the fix changes behaviour. After three failed attempts, ask the user.
4. When required checks pass, or the repo has none, comment on the ticket with the PR link and a short summary, then `unwatch_pull_request`.

A git hook may hold a commit or push while it waits on the user. Wait for it; never bypass it.

## When an agent fails

If a delegate errors or returns nothing usable, look at what it left behind, then retry it once. If it fails again, stop and ask. Never drop a chosen reviewer or swap a model on your own.

While delegates run, end your turn and let T3 wake you.

## Final report

- PR link and CI status
- each acceptance criterion and how it's met
- review rounds, with findings fixed per axis and reviewer
- rejected findings, with reasons
- anything left for the user
