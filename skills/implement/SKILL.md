---
name: implement
description: "Implement a specification with one implementation agent or with parallel ticket agents on an integration branch."
---

Read the spec and find any attached tickets. For a GitHub spec, read its sub-issues and their native blocking relationships. Use the base branch selected for this session, which can be an existing feature branch.

The operator sets the model and reasoning effort when spawning each implementation agent. Use both settings on the spawn call itself. If either setting is missing or unsupported, ask the user for that setting before spawning the affected agent. Keep working on other ready tickets if their settings are known.

## Spec without tickets

Treat the spec as one implementation task. Use the model and reasoning effort supplied for the session. Ask for either value that is missing before spawning one fresh implementation agent. Give it the spec, the selected base, and a working branch. Have it implement, validate, and commit the changes. Use the review and delivery steps below on that branch.

## Spec with tickets

The goal is the entire spec implemented on a single **integration branch**.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

### Steps

1. Read the spec and tickets to understand the task graph, including blockers outside the spec. A ticket is ready when its in-scope blockers are already in the integration branch and any external prerequisites are satisfied. Report blockers that prevent further progress.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch from the selected base. When PR publication is authorized, use the `pr` skill to open a draft after the first merge in step 5. Link the spec and tickets with ordinary references at this stage.

4. Use a fresh **implementer subagent** for each ready ticket, each in its own worktree on its own branch. Set its spawn parameters from the ticket's **Model** and **Reasoning effort** fields. Each implementer subagent confirms its starting point includes the prerequisites, implements the ticket, runs relevant repository checks, commits the changes, and merges the integration branch tip into its own branch before reporting done.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. Serialize these merges and verify each succeeded before treating the ticket as complete. If the merge is blocked by a conflict, return it to the implementation agent to resolve and validate.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, review and deliver the integration branch as described below.

8. Clean up completed implementer worktrees once their commits are safely integrated. Preserve worktrees with unmerged work when blocked.

## Review and delivery

Run the repository's relevant validation on the delivery branch. Load the `code-review` skill and review that branch against the selected base and the spec. Use independent reviewers. Send actionable findings to an implementation agent, keeping the same worker for a ticketless spec. For a ticketed spec, use a fresh implementation agent for review fixes and use the affected ticket's model and effort when they apply. If fixes span tickets with different settings, use session settings or ask for the missing choice. Revalidate and re-review affected changes before delivery.

Load the `pr` skill for the description and any authorized publication. Once validation and review pass, update the draft and mark it ready, or open one PR for the completed spec if publication is authorized and no draft exists. If validation or independent review is pending, report the blocker and leave any existing PR in draft. Use closing references only under the `pr` skill's rules. Report the branch, validation, review results, and PR URL if published. When progress updates to GitHub issues are authorized, post at meaningful milestones or when a blocker needs attention. Leave merging into the selected base to the user.
