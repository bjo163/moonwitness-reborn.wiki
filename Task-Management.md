# Task Management

GitHub Issues are the single canonical task register for MoonWitness. The project does not use a local task tracker, generated TODO list, GitHub Project, or milestone as a second status authority. Human-authored project specifications and governance are maintained in this Wiki.

The repository retains `CHANGELOG.md` only as a release-workflow-generated artifact. It is not a task register or a second project-documentation authority.

## One task, one Issue

Every task has one stable `MW-NNNN` identifier in its Issue title and body. Its contract records the goal, owner, acceptance criteria, dependency IDs and links, evidence, and any execution constraints. The Issue body also retains the original tracker row as an immutable migration snapshot where applicable; that snapshot is provenance, not current status.

## Status

- Every task Issue has the `type:task` label.
- An open task has exactly one status label: `status:proposed`, `status:pending`, `status:in-progress`, or `status:blocked`.
- A completed task is closed and has no status label. Closing a task is not a release claim.
- Dependencies are direct Issue references (`#<number>`) and stable task IDs in the contract. CI verifies uniqueness, references, and acyclic dependencies.

## Autonomous task selection

Start only an open `status:pending` task whose dependencies are all closed and whose contract permits autonomous implementation. A blocked status, unresolved rights/security evidence, owner ratification, manual verification, exact-SHA approval, or release gate prevents autonomous execution. A status transition or any other Issue write requires explicit authorization in the active user request.

## Navigation

- [Open GitHub Issues](https://github.com/bjo163/moonwitness-reborn/issues)
- [Project phase index](Project-Roadmap)
- [GitHub governance](docs-governance-GITHUB_GOVERNANCE)
- [Requirements traceability](docs-governance-REQUIREMENTS_TRACEABILITY)
