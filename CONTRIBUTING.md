# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Anyone with write access can propose a change to the software requirements
specification (SRS). Technical leads write and maintain the proposals and
specification with product managers. Product managers agree on acceptance
criteria and decide whether to accept or reject each proposal.

See the [requirements guide](./docs/) for help scoping and writing proposals.

See also [TS-1](https://kieranpotts.com/standards/001)
for the technical standard that underpins this process.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Lifecycle

The [specification](./specification/) on `latest/main` describes production.
Use a [proposal](./proposals/) to change it.

Record each proposal's state in `Status`. From `PROPOSED` onward, replace
the previous state label on the pull request (PR) as the proposal advances.
Keep the type label throughout.

- `DRAFT`: The proposal is being written.

- `PROPOSED`: The proposal is complete and open for formal review, negotiation,
  and a final decision in collaboration with relevant stakeholders (both
  technical and non-technical).

- `ACCEPTED`: The proposal has been approved by the product managers and
  delivery plans have been formulated in the product's backlog.

- `REJECTED`: The proposal will not be taken forward.

- `RELEASED`: An accepted change request is now live in production.

- `SUPERSEDED`: A previously released proposal that is no longer in effect,
  because a later proposal replaced or removed the feature.

The diagram and table show all permitted transitions.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> DRAFT
  DRAFT --> PROPOSED
  PROPOSED --> ACCEPTED
  PROPOSED --> REJECTED
  ACCEPTED --> RELEASED
  RELEASED --> SUPERSEDED
  REJECTED --> [*]
  SUPERSEDED --> [*]
```

| From       | To           | Condition                                 |
| ---------- | ------------ | ----------------------------------------- |
| _(new)_    | `DRAFT`      | The author starts a proposal.             |
| `DRAFT`    | `PROPOSED`   | Proposal and spec edits complete.         |
| `PROPOSED` | `ACCEPTED`   | Ready and approved by product managers.   |
| `PROPOSED` | `REJECTED`   | Product managers reject the proposal.       |
| `ACCEPTED` | `RELEASED`   | Implementation shipped to production.     |
| `RELEASED` | `SUPERSEDED` | Superseded by a later proposal.           |

Transitions not listed are not permitted. A proposal MUST NOT move backwards
and MUST NOT skip states.

To abandon a `DRAFT`, close the PR without merging and delete the branch.
Reserve `REJECTED` for a complete proposal that stakeholders reviewed and
declined.

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow. Using agents for state transitions is RECOMMENDED.

1.  Create a branch from `latest/main`. Use `latest/proposal/<slug>` for a
    feature or quality proposal and `latest/epic/<slug>` for an epic.

2.  Copy the [proposal template](./proposals/TEMPLATE.md) to
    `proposals/<slug>/README.md`. Explain the rationale, impact on the
    business and customers, and alternatives. If the change
    started with a [product requirements document (PRD)](./docs/prd.md), link
    to it from `Origin`. Link directly to an accepted PRD in the
    [ideas repository](https://github.com/kieranpotts/ideas). If the PRD came
    from anywhere else, preserve it verbatim alongside the proposal as
    `product-requirements.md` and link to that. If there is no PRD, remove
    the field.

3.  Edit the [specification](./specification/) to describe the system as
    it will work once the change ships.

4.  Commit and open a draft PR. Use a short lowercase description and
    exactly one type label. Fill in the PR template above the horizontal
    rule and leave the checklist in place.

    | Proposal | Type label | Draft PR title |
    | -------- | ---------- | -------------- |
    | Feature | `BEHAVIOR` | `behavior: <description>` |
    | Quality | `QUALITY` | `create: <description>` |
    | Epic | `EPIC` | `create: <description>` |

5.  Open a [discussion thread](https://github.com/kieranpotts/specs/discussions)
    using the appropriate form for the proposal type (feature, quality, or
    epic). Link the discussion and the pull request to each other, recording the
    thread in the proposal document's `Discussion thread` field.

6.  When the proposal and specification edits are ready for review, set
    `Status` to `PROPOSED`, mark the PR ready, and apply `#proposed`.

7.  Record the decision and replace the state label.

    - **Accepted.** Check the
      [Definition of Ready](./docs/definition-of-ready.md) before acceptance.
      Set `ACCEPTED` and apply `#accepted`. Plan delivery in the product
      backlog. Keep the PR open until the change is live, then set `RELEASED`
      and replace `#accepted` with `#released`.
    - **Rejected.** Set `REJECTED` and apply `#rejected`. Record the reason
      and revert the specification edits. Keep the proposal and its files.

8.  Squash-merge the PR and close the discussion. Assign the next proposal
    number in the [index](./proposals/INDEX.md) and commit the index change
    directly to `latest/main`.

9.  When a later release replaces or removes the requirement, change the
    original PR's label from `#released` to `#superseded`. Update the
    original proposal's status, date, successor link, and index entry.

## Rules

- All artifacts MUST be written in American English.

- The `latest/main` trunk MUST be treated as the default branch. The artifacts
  in the [`specification/`](./specification/) directory on `latest/main` are
  the authoritative record of the system as it exists in production right now.

- A `BEHAVIOR` or `QUALITY` proposal MUST be a single, atomic change – one
  requirement that can be reviewed, decided, and shipped independently of any
  other.

- An `EPIC` proposal MAY span multiple feature and quality requirements, for
  large-scale initiatives. Individual feature and quality proposals that are
  part of an epic MUST reference it via their `Depends on` field.

- Withdrawing a requirement MUST go through the proposal lifecycle like any
  other change. There is no lightweight path for removing behavior.

- The `Origin` PRD MUST be treated as immutable, whether it is linked or
  preserved as `product-requirements.md` – stricter than the proposal
  document, which stays editable while the PR is open. It records the
  requirement as it arrived, before specification. Capture any change of
  understanding in the proposal `README.md` or the spec edits, never by editing
  the PRD. If the goal or scope itself changes, write a new PRD.

- A proposal SHOULD NOT enter `PROPOSED` until it is ready for review.
  Authors MAY seek early feedback in the discussion while drafting.

- Once a proposal is `PROPOSED`, the author SHOULD NOT make material changes
  except in response to feedback.

- The discussion thread MUST be closed when the PR is merged.

- A proposal MUST NOT be accepted unless its requirement meets the [Definition
  of Ready](./docs/definition-of-ready.md). A sound-but-incomplete proposal is
  sent back for refinement, not accepted.

- Decisions MUST NOT be reversed. Only a released proposal can become
  `SUPERSEDED`.

- An accepted proposal's PR MUST stay open until the corresponding changes
  are live in production.

- A proposal MUST be assigned a sequential number after merge, recorded in
  [`proposals/INDEX.md`](./proposals/INDEX.md) in a direct-to-main commit.

- The message of the squash commit MUST take the form `<type>: <description> -
  RELEASED|REJECTED`, where `<type>` is `behavior` for a feature proposal, or
  `update` for a quality or epic proposal.

- Merged proposals MUST remain unchanged except when marking a released
  proposal as `SUPERSEDED`. Update only `Status`, `Last updated`, and
  `Superseded by` on the original. Link back from the new proposal using
  `Supersedes`.

- A proposal document MUST NOT be deleted, including rejected ones.

- The GitHub issue tracker MUST be used only for maintenance work on this
  repository itself.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to the
  public domain.

- You certify that your contribution is either created in whole by you and you
  have the right to distribute it under the designated license, or is based on a
  previous work with a compatible license that permits distribution and
  modification under the designated license.

- You understand and agree that your contribution is public and that a record of
  it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
