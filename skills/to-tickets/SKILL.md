---
name: to-tickets
description: Break a plan, spec, or the current conversation into GitHub issues with native blocking relationships, published after approval.
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**, each declaring the tickets that **block** it.

Resolve the target GitHub repository from an explicit reference or an unambiguous GitHub remote. Confirm the destination if it is ambiguous, especially in a fork.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft tasks

Use **tracer bullet** vertical slices where they fit. Use horizontal tasks where a scientific, technical, or infrastructure boundary yields a clearer, independently verifiable outcome.

<task-rules>

- Each task has a clear scope and acceptance criteria and can be implemented and verified on its own once its prerequisites are satisfied
- Each slice is sized to fit in a single fresh context window
- Sequence prerequisite prefactoring first when it genuinely gates later work

</task-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: this ticket's scope and verifiable outcome
- **Acceptance criteria**: observable conditions for completion
- **Model** and **Reasoning effort** for the implementation agent. Use the user's selections or recommend concrete settings suited to the task. Include both settings in the proposal for approval.

Show which tickets can start concurrently and how that changes as blockers complete. Include the destination repository and parent issue if applicable.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to GitHub

Publish one issue per approved ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use GitHub's native blocking relationships. If the source was an existing issue, make each ticket its native sub-issue. Apply `ready-for-agent` or its equivalent when established by the repository or requested by the user.

Use [GitHub relationships](references/github-relationships.md) for the native operations and partial publication handling. Keep the parent body and state intact. Return the issue URLs and report any missing relationships.

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The verifiable outcome and scope of this ticket. State an interface, data boundary, or operational result where that makes the work clearer.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

## Implementation agent

- **Model:** <model to use when spawning the agent>
- **Reasoning effort:** <reasoning effort to use when spawning the agent>

</issue-template>

Avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
