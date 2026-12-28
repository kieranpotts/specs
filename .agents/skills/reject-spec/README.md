# Reject spec

Handles the `PROPOSED` → `REJECTED` transition.

Reverts the `specification/` edits, records the decision and its rationale on
the proposal document, squash-merges that document into the `latest/main` trunk,
closes the discussion thread, and assigns the proposal its number.

The rejected proposal is archived permanently in `proposals/`. Nothing is ever
deleted: the value of merging a rejection is that a future reader can see what
was turned down and why.

## Interactivity

Interactive. The agent asks the user outright to confirm the decision is to
reject before it touches anything, presents the specification edits for
confirmation before reverting them, and confirms again before merging. It is
not suited to away-from-keyboard workflows.

## How to invoke

> Reject this proposal

> This proposal was not approved

> Reject user-session-timeout

> Reject 42

## Outcomes

The proposal document is merged into `latest/main` with the status `REJECTED`,
and has a number in the index. The specification is unchanged. The branch is
deleted and the discussion thread is closed.

## Recommended models

A mid-tier model is sufficient. The steps are procedural, but reverting the
specification edits precisely — and only those edits — calls for care.

## Suggested workflows

Run this once stakeholders have concluded the proposal will not be taken
forward. There is no path to rejection from `DRAFT`: an unwanted draft is
simply abandoned and its branch closed, with nothing merged.

```mermaid
flowchart LR
  %% Node labels and classes.
  before["🤖<br/>propose-spec"]:::agentic
  review["🧑<br/>stakeholder review"]:::anthropic
  this["🤖🧑<br/>reject-spec"]:::interactive

  %% Main workflow sequence.
  before ==> review
  review ==> this

  %% Class definitions.
  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

## Related skills

- [**propose-spec**](../propose-spec/) — Opens the proposal for the stakeholder
  review that this skill concludes.

- [**accept-spec**](../accept-spec/) — Records the opposite decision at the
  same gate.

- [**release-spec**](../release-spec/) — Lands an accepted proposal, keeping
  its specification edits rather than reverting them.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — Covers the lifecycle
  state machine, the squash-commit message form, and the numbering rule.
