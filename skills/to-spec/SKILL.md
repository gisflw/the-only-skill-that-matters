---
name: to-spec
description: "Turn the current conversation into a spec and publish it as a GitHub issue after approval: no interview, just synthesis of what you've already discussed."
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

Resolve the target GitHub repository from an explicit reference or an unambiguous GitHub remote. Confirm the destination if it is ambiguous, especially in a fork.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec when available, and respect any ADRs in the area you're touching.

2. Write the spec using the template below. Show the full issue title, body, and destination in the conversation and obtain human approval before publishing.

3. Publish the approved spec as a GitHub issue and return its URL. Apply `ready-for-agent` or its equivalent when established by the repository or requested by the user. Use an authenticated GitHub tool. With `gh issue create`, pass the destination with `--repo` and the body with `--body-file`. Keep the GitHub issue as the durable spec.

<spec-template>

## Problem Statement

The problem the work addresses and why it matters, from the relevant user, system, or research perspective.

## Solution

The solution to the problem and the intended outcome.

## Requirements and Acceptance Criteria

List the agreed requirements and observable success criteria. Use user stories when they fit. For technical, scientific, or infrastructure work, state relevant system behavior, numerical tolerances, data invariants, or operational constraints directly.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Validation

Record agreed validation decisions and evidence of success, including relevant tests, reference datasets, reproducibility checks, or operational verification. Refer to prior art where useful.

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
