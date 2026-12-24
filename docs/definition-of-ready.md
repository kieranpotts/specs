# Definition of Ready

Use the Definition of Ready (DoR) before moving a proposal from `PROPOSED`
to `ACCEPTED` in the [proposal lifecycle](../CONTRIBUTING.md#lifecycle).
A proposal MUST meet every criterion before acceptance.

Use the discussion thread to decide whether the change is worth making.
Use this checklist to decide whether the team can build and verify it.

## The checklist

A proposal's specification edits are ready when *all* of the following hold:

- **The requirements are clear and sufficiently unambiguous.** A reader can
  tell what the system must do without guessing at intent. The same terms mean
  the same things in the glossary, the model, and every scenario – using the
  project's ubiquitous language
  ([`specification/context/glossary/`](../specification/context/glossary/)).

- **Functional acceptance criteria are stated as testable Gherkin scenarios.**
  Each is a concrete, observable behavior checkable against the running
  system. The unhappy paths – empty results, not-found, unauthorized – are
  covered, too.

- **Quality requirements are stated as measurable thresholds.** Each
  non-functional requirement names a metric, a target, and the conditions it
  holds under. A quality that cannot be measured cannot be verified.

- **The stakeholders are known.** It is clear who is affected by the change
  and whose sign-off the acceptance represents.

- **The work is independent.** A single, atomic change implementable without
  waiting on parallel work – or, where it genuinely depends on other
  proposals, each of those is itself accepted (or further along) and linked
  via `Depends on`.

- **The work can ship in small increments.** The team can deliver the
  requirement in steps.

Apply these criteria to the requirements. The design and delivery plan
are outside the scope of this review.

## When a proposal is not ready

If any criterion is unmet, the proposal is not yet ready to accept. Report the
specific gap and pause. The author refines the proposal — sharpening an
ambiguous requirement, adding the missing scenarios, putting a number on a vague
quality — and brings it back through the gate.

The proposal stays in `PROPOSED` while it is being refined. A proposal MUST NOT
move backwards to `DRAFT`.

## Related

- [Best practices](./best-practices.md): How to write requirements that pass
  this checklist: scoping a proposal, writing testable scenarios, and setting
  measurable thresholds.

- [Contributing guide](../CONTRIBUTING.md): The full proposal lifecycle and the
  state machine this gate sits within.

- [`/accept-spec` skill](../.agents/skills/accept-spec/SKILL.md): The agentic
  workflow that verifies this checklist when moving a proposal from `PROPOSED`
  to `ACCEPTED`.

- [TS-1: Software Requirements Specification](https://kieranpotts.com/standards/001): The
  upstream standard these criteria derive from.
