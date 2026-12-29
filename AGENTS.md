# [Project Name] – Software Requirements Specification (SRS)

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for a software requirements specification (SRS), pairing a living
specification of what the production system does with an append-only log of
proposals to change it.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`specification/`** — Describes the current production system. There are
  two main parts to it:

  - **`context/`** — Problem space and domain model. Descriptive.

  - **`requirements/`** — Expected behaviors and qualities. Prescriptive.

- **`proposals/`** — Permanent archive of every proposed change. Each proposal
  is a subdirectory (`proposals/<slug>/`), each with its own `README.md` and
  any supporting artifacts. `INDEX.md` captures the numbered catalog of merged
  proposals. `TEMPLATE.md` is the starting point for creating a new proposal.

- **`docs/`** — General guidelines for humans to get the most out of the SRS
  process.

## Lifecycle

`DRAFT` → `PROPOSED` → `ACCEPTED` → `RELEASED` → `SUPERSEDED`, or `PROPOSED` →
`REJECTED`. No other transitions. Never skip or reverse a state.

State is recorded in the document's `Status` field and, from `PROPOSED` on, as a
PR label (`#proposed`, `#accepted`, etc.). To abandon a `DRAFT`, close its PR
unmerged and delete the branch.

## Workflow

1.  Branch off `latest/main` as `latest/proposal/<slug>`, or
    `latest/epic/<slug>` for an epic.

2.  Write `proposals/<slug>/README.md` from the template (rationale, impact,
    alternatives), and edit `specification/` to the intended final state.

3.  Commit and open a draft PR titled `behavior: <description>` (feature) or
    `create: <description>` (quality, epic), description all lowercase. Add one
    label: `BEHAVIOR`, `QUALITY`, or `EPIC`. Fill in the PR template above the
    horizontal rule, leaving the checklist.

4.  Open a GitHub discussion using the form for that type. Cross-link it with
    the PR and record it in `Discussion thread`.

5.  When complete, mark the PR ready and label it `#proposed`.

6.  Once decided, label `#accepted` or `#rejected`. If accepted, plan delivery
    in the product backlog. If rejected, revert the specification edits and
    merge.

7.  Once live in production, label `#released` and merge.

8.  When a later released proposal replaces or removes the feature, swap the
    original PR's `#released` label for `#superseded`, and set its `Status`.

Squash-merge with the message `<type>: <description> - RELEASED|REJECTED`, where
`<type>` is `behavior` (feature) or `update` (quality, epic). Then close the
discussion, and number the proposal in `proposals/INDEX.md` with a commit
direct to `latest/main`.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Write in American English.

- `latest/main` is the default branch. Its `specification/` contents MUST
  reflect production, so an accepted PR stays open until the change is live.

- `BEHAVIOR` and `QUALITY` proposals MUST be single, atomic changes. An `EPIC`
  MAY span several, each referencing it in `Depends on`.

- Removing a requirement MUST go through the same lifecycle.

- `Origin` MUST link to the product requirements document (PRD) that the
  proposal came from, if there is one. Link to an accepted PRD in the
  [ideas repository](https://github.com/kieranpotts/ideas). Only save a copy, as
  `product-requirements.md`, if the PRD came from anywhere else.

- The origin PRD, linked or copied, MUST NOT be edited. Record changed
  understanding in the proposal or specification.

- A proposal SHOULD NOT be `PROPOSED` until ready for review, and after that
  SHOULD NOT change materially except in response to feedback.

- A proposal MUST NOT be accepted unless it meets the
  [Definition of Ready](./docs/definition-of-ready.md).

- Merged proposals are immutable (except marking them superseded) and MUST NOT
  be deleted. To revisit one, open a new proposal, linking the two via
  `Supersedes` and `Superseded by`.

- The issue tracker is only for maintenance of this repository.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

The conventions for writing specification content itself – Gherkin scenarios,
requirement identifiers, the qualities taxonomy, deprecation marking – are
documented where that content lives: see
[`specification/requirements/`](./specification/requirements/) and its
subdirectory READMEs, and [`docs/best-practices.md`](./docs/best-practices.md).
Read and apply these directly when authoring or editing specification artifacts
– authoring is not itself a skill in this repository. The
[`Definition of Ready`](./docs/definition-of-ready.md) states what "ready to
accept" means, verified by
[`/accept-spec`](./.agents/skills/accept-spec/SKILL.md).

## Skills

The `.agents/skills/` directory provides on-demand skills for managing the
lifecycle of proposals. See the `README` in that directory for descriptions of
the available skills and their triggers. It is RECOMMENDED to use these skills
to drive state transitions.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-1: Software Requirements Specification**](https://kieranpotts.com/standards/001/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
