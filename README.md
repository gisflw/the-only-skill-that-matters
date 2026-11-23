# Simple SWE skills adapted for structured consistency with minimal overhead

A personal collection adapted from Matt Pocock's Skills for Real Engineers at upstream commit `abeeaf9`. [Upstream collection](https://github.com/mattpocock/skills/tree/abeeaf95660ba9e8b7c753eb38f441ca707a8823)

## Skills

| Skill | When to use it | Adaptation |
| --- | --- | --- |
| [grill-me](skills/grill-me/SKILL.md) | Design decisions are still open. | Inlines upstream `grilling`. Inspect the repo first, ask questions in dependency order, and recommend answers. Scale questioning to the decision and keep the discussion in chat. |
| [to-spec](skills/to-spec/SKILL.md) | The requirements are agreed and should become a GitHub specification issue. | Keeps upstream's problem, solution, decisions, and scope sections. Uses requirements and acceptance criteria where user stories would be forced, and records validation without a mandatory test-seam discussion. Show the complete issue for approval before publishing. |
| [to-tickets](skills/to-tickets/SKILL.md) | A spec or plan needs multiple independently verifiable tasks. | Keeps the upstream ticket template, expand–contract guidance, and native GitHub sub-issues and blockers. Supports both vertical and horizontal tasks. Show the work that can run concurrently and propose a model and reasoning effort for each ticket before approval. |
| [implement](skills/implement/SKILL.md) | An agreed specification is ready for implementation. | Starts from upstream `implement-spec`. Spawn one implementation agent for a spec without tickets, or use an integration branch and isolated workers for a spec with tickets. Workers choose their implementation method and run repository checks before independent review. |
| [code-review](skills/code-review/SKILL.md) | Local changes, a branch, or a PR need independent review. | Keeps two fresh review contexts and separate Standards and Spec reports. Reviews the actual local or PR diff, uses linked requirements, and reports actionable findings. Review is read-only. |
| [pr](skills/pr/SKILL.md) | Reviewed changes need a PR description or authorized publication. | Keeps Summary, Evidence, and Merge Danger. Adds linked issues and material limitations. Use visuals when they help. Publish only when authorized. |

## Workflows

### From an open design to an agreed spec

Start with `$grill-me` when choices remain open. For example, a hydrology change might need agreement on the reference dataset and numeric tolerance before anyone can define what counts as a passing result.

Once the design is settled, use `$to-spec` to prepare a GitHub specification issue with those acceptance criteria and the validation method. After approval, the GitHub issue is the durable spec. If the requirements are already agreed, start with `$to-spec`. If a GitHub issue already serves as the spec, start from that issue.

### Implement a spec without tickets

Invoke `$implement` with the spec and the intended base branch. Supply a model and reasoning effort for the implementation agent, or the operator will ask for whichever value is missing. It spawns one implementation agent, then uses `code-review` for the independent Standards and Spec reviews. The worker addresses findings and the branch is revalidated before delivery.

For example, a spec to correct the units in a single export can go directly to `$implement` once it states the expected units and how to verify them.

### Implement a spec with tickets

1. Use `$to-tickets` with the spec issue. Review the scope, acceptance criteria, blockers, model, and reasoning effort for each ticket. On approval, the skill publishes the tickets and records GitHub's native relationships. [GitHub relationship operations](skills/to-tickets/references/github-relationships.md)
2. Use `$implement` with the spec issue and selected base. The operator creates an integration branch from that base and spawns the ready workers with the model and reasoning effort recorded on each ticket. Each worker gets its own branch and worktree. If a ticket's settings are missing or unavailable, the operator asks before starting that ticket.
3. As workers finish, their branches merge into the integration branch. Dependent tickets start once their prerequisites are available. For example, a numerical regression check can depend on both a reference-data ticket and an algorithm change, while those two tickets can run concurrently if they share an agreed interface.
4. If PR publication is authorized, `implement` uses `pr` to open one draft PR after the first worker merge. After integrated review, fixes, and validation, it updates the draft and marks it ready. The user decides whether to merge it into the selected base.

### Review or deliver existing changes

Invoke `$code-review` directly for staged or unstaged changes, a branch, or an existing PR. Provide a spec or issue when it is hard to infer from the change. The Standards reviewer checks correctness, architecture, maintainability, security, and regressions. The Spec reviewer checks requirements, acceptance criteria, scope, and test adequacy.

Invoke `$pr` to prepare a description with the actual validation evidence and merge risks. Explicitly authorize publication if you want it pushed and opened. Use ordinary issue references for partial work or a PR into a feature branch. Closing references apply only when the PR completes the issue and targets the default branch.

## Attribution

The collection carries Matt Pocock's MIT license. The PR visual guidance comes from Dex Horthy's `show-me` skill via Matt Pocock's upstream PR skill. [License](LICENSE) · [Upstream PR credits](https://github.com/mattpocock/skills/blob/abeeaf95660ba9e8b7c753eb38f441ca707a8823/skills/engineering/pr/CREDITS.md)
