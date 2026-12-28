# Release spec

Handles the `ACCEPTED` → `RELEASED` transition.

Checks the implementation is live in production, squash-merges the proposal
document and its `specification/` edits into the `latest/main` trunk, closes
the discussion thread, and assigns the proposal its number in
`proposals/INDEX.md`.

This is the point at which `latest/main` is updated to describe the new state
of the system. Everything before it is a proposal about a system that does not
yet behave that way.

## Interactivity

Interactive. Where the target proposal cannot be inferred from the checked-out
branch, the agent lists the open `#accepted` pull requests and asks which one
is meant, and it always confirms before merging. It is not suited to
away-from-keyboard workflows.

## How to invoke

> Release this proposal

> This proposal is live

> The implementation shipped

> Release user-session-timeout

> Release 42

## Outcomes

The proposal and its specification edits are merged into `latest/main` with the
status `RELEASED`, and the proposal has a number in the index. Its branch is
deleted and its discussion thread is closed. If the shipped system differs from
the specification, the agent reports the drift and doesn't merge.

## Recommended models

A mid-tier model is sufficient. The transition is procedural, but confirming
the specification edits still match what actually shipped calls for some
judgment.

## Suggested workflows

Run this only after the change is live for real users — not when it merges,
and not when it reaches a staging environment. Releasing early leaves
`latest/main` describing a system that does not exist.

```mermaid
flowchart LR
  %% Node labels and classes.
  before["🤖<br/>accept-spec"]:::agentic
  build["🧑<br/>design, build, ship"]:::anthropic
  this["🤖🧑<br/>release-spec"]:::interactive
  after["🤖<br/>supersede-spec"]:::agentic

  %% Main workflow sequence.
  before ==> build
  build ==> this
  this -.-> after

  %% Class definitions.
  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

## Related skills

- [**accept-spec**](../accept-spec/) — Records the approval that queues the
  implementation this skill lands.

- [**reject-spec**](../reject-spec/) — Lands a proposal that was decided the
  other way, reverting the specification edits first.

- [**supersede-spec**](../supersede-spec/) — Retires a released proposal once
  a later one replaces or removes its feature.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — Covers the lifecycle
  state machine, the squash-commit message form, and the numbering rule.
