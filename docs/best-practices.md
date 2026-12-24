# Best practices

Practical guidance for writing proposals and maintaining the specification.

## Scope each proposal to a single, atomic change

Each feature or quality proposal MUST describe one change that can be
reviewed and shipped independently. For a larger initiative, group related
proposals under an epic. Each child proposal names the epic in its own
`Depends on` field.

## Specify the end state, not a changelog

A proposal's specification edits SHOULD describe the system as it will be once
the change has shipped. It SHOULD NOT specify the steps necessary to get to that
end state.

The diff against `latest/main` already shows what is changing. The prose SHOULD
read as a description of the destination, so that when the proposal is released
the specification is simply true.

How the change is rolled out – migration steps, sequencing, feature flags – is
an implementation concern and does not belong in the SRS.

## Write from the perspective of users

Write "authenticated callers can filter the catalog by type," not "we will
add a type filter."

## Write functional requirements as testable scenarios

Functional requirements SHOULD be defined as
[Gherkin](https://cucumber.io/docs/gherkin/) scenarios. Each scenario is an
acceptance criterion – a concrete, observable behavior that can be checked
against the running system.

Keep scenarios concrete. Prefer "then the response contains at most 10 product
records" over "then a reasonable number of records is returned."

Define one behavior per scenario. If a scenario has two unrelated `Then`
outcomes, it is probably two scenarios. Aim for no more than five steps per
scenario, and no more than two `When` steps.

Use `Background:` to factor out `Given` steps repeated across a feature's
scenarios. Use `Scenario Outline:` with `Examples:` when the business rule
itself varies by input – not merely to enumerate UI permutations of an
otherwise-identical scenario.

`Then` steps assert on outcomes a consumer can observe – a response, a
rendered UI, a logged message, a state change visible in a downstream report –
never on internal state such as database rows, queue contents, or in-memory
structures. An assertion on internal state couples the specification to an
implementation.

Use the project's ubiquitous language. The same term should mean the same thing
in the glossary, the model, and every scenario.

Don't forget to cover the unhappy paths, too: empty results, not-found,
unauthorized, etc. The edge cases are where requirements are often the most
ambiguous.

Cross-cutting invariants that constrain many features ("a product has only
one status at a time") do not belong in any single scenario. Better to state them as
business rules and have the scenarios reference them.

## Specify the problem, not the solution

Describe observable outcomes. If an API is part of the product, document
its public contract under [interfaces](../specification/requirements/behaviors/interfaces/).
Keep implementation choices such as class names, database tables, and
frameworks in the design docs and RFCs.

Likewise, use the vocabulary of the business domain (customer, order, refund)
rather than the vocabulary of the codebase (entity, repository, DTO,
controller). The specification is a contract with business stakeholders, not
an implementation guide.

## State non-functional requirements as measurable thresholds

A quality requirement that cannot be measured cannot be verified, and an
unverifiable requirement is just a wish. Better to specify quality requirements
as concrete, testable thresholds, ideally at a named percentile and load: "list
responses within 300 ms at the 95th percentile under normal load," not "the API
should be fast."

These are the system's _dynamic_ qualities – what it must achieve at runtime,
observable to its users. _Static_ qualities of the code and design –
readability, modularity, and the like – are a design concern, so not something
the specification states.

Vague qualities give the false comfort of a requirement without the substance of
one.

## Keep the description and the reasoning in their proper homes

The specification artifacts say _what_ the system does, while the proposal
documents say _why_ this change was made. Don't smuggle rationale into the
specification – it is meant to read as a timeless description of the present.
Likewise, don't restate the full specification in the proposal – instead, link
to the artifacts it edits.

The proposal is the place to be honest about motivation, alternatives
considered, and trade-offs accepted. Focus on that – it's what makes the log
valuable years later.

## Use the discussion thread for debate

Every proposal has a discussion thread, and that is where review feedback,
disagreement, and negotiation belong.

It keeps the PR history a clean record of how the proposal and specification
documents evolved during that feedback period.

Summarize the decision in the proposal and close the thread after merging.

## Record rejections as carefully as acceptances

Explain why the team declined the change and which alternatives it considered.
Revert the specification edits before merging the proposal. Future readers
can then see why the system stayed as it was.

## Check readiness before acceptance

A proposal MUST meet the [Definition of Ready](./definition-of-ready.md)
before acceptance. If a proposal needs more detail, keep it in `PROPOSED`
while the author addresses the gaps.

## Check the specification against production

Compare the final implementation with the proposed requirements. Resolve
discrepancies before merging. Merge an accepted proposal only when the
change is live.

## Related

- [Definition of Ready](./definition-of-ready.md): The readiness checklist
  enforced at the `PROPOSED` → `ACCEPTED` gate.

- [Requirements](../specification/requirements/): The `behaviors/` and
  `qualities/` subdirectory READMEs describe where each kind of requirement
  belongs and the conventions specific to it.
