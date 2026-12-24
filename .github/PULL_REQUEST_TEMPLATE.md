Copy the "Summary" section from the proposal document here.

- Discussion thread: [Link] (REQUIRED)

> [!IMPORTANT]
> Discuss the proposal in the linked thread. Use PR comments for edits
> to the documents.

----

## Checklist

The product managers will update this checklist as the proposal moves through
its lifecycle. They will merge this PR only when the proposal is released to
production, or when it is rejected. See the [contributing
guidelines](../CONTRIBUTING.md) for more details about state transitions.

### Open a draft PR

- [ ] Exactly one type label — `BEHAVIOR`, `QUALITY`, or `EPIC` — is applied.
- [ ] An associated discussion thread is opened and linked (both above and in
      the proposal document).

### Prepare for review

- [ ] Set `Status` to `PROPOSED`, mark the PR ready, and apply `#proposed`.
- [ ] The proposal document and specification edits are complete enough to
      invite stakeholder review.
- [ ] No generic template text or unfilled placeholders remain in the document.

### Accept the proposal (`#proposed` → `#accepted`)

- [ ] The proposal meets the [Definition of Ready](../docs/definition-of-ready.md).
- [ ] Feedback is gathered from all relevant stakeholders.
- [ ] The main points of contention are resolved.
- [ ] The proposed specification has stabilized and reflects the intended end
      state of the system.
- [ ] Final comments have been solicited for at least ___ days, with no material
      change during that time.
- [ ] The proposal document's status is set to `ACCEPTED`.
- [ ] Implementation trackers are captured in the `Implementation trackers`
      field.

### Release and merge (`#accepted` → `#released`)

- [ ] All blocking proposals (`Depends on`) are resolved.
- [ ] The implementation is released into production.
- [ ] The specification matches the final implementation in production.
- [ ] The proposal document's status is set to `RELEASED`.
- [ ] The PR is squash-merged, with subject `<type>: <description> - RELEASED`.
- [ ] The associated discussion thread is closed.
- [ ] _After the merge_, the proposal is added to `proposals/INDEX.md` on
      `latest/main` with the next sequential number.

### Reject and merge (`#proposed` → `#rejected`)

- [ ] Feedback is gathered from all relevant stakeholders.
- [ ] There is consensus that the proposal should not be implemented.
- [ ] Final comments have been solicited for at least ___ days.
- [ ] The updates to the specification artifacts are reverted.
- [ ] Only the proposal directory remains in the diff with `latest/main`.
- [ ] The proposal document's status is set to `REJECTED`, and it captures the
      rationale for that decision.
- [ ] The associated discussion thread is closed.
- [ ] The PR is squash-merged, with subject `<type>: <description> - REJECTED`.
- [ ] _After the merge_, the proposal is added to `proposals/INDEX.md` on
      `latest/main` with the next sequential number.

> [!IMPORTANT]
> Keep rejected proposals and their supporting files. Revert all changes
> to `specification/` so `latest/main` continues to describe production.
