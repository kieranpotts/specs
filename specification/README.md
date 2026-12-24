# Specification

The specification describes the production system. To change it, open a
[proposal](../proposals/) and follow the
[proposal lifecycle](../CONTRIBUTING.md#lifecycle).

- [**Context**](./context/) — descriptive background: the problem space the
  system operates in, and what the domain _is_.

- [**Requirements**](./requirements/) — the prescriptive contract: what the
  system must _do_, and how _well_ it must do it.

## Layout

```
specification/
├── context/                  ← descriptive: the problem space
│   ├── overview/             mission, problem, scope
│   ├── constraints/          regulatory/legal/business constraints
│   │                           + assumptions + dependencies
│   ├── glossary/             ubiquitous language
│   ├── model/                domain entities, relationships, ERD
│   └── actors/               participants + hierarchy
│                               (definitions only — no permissions)
└── requirements/             ← prescriptive: the contract
    ├── behaviors/            functional requirements
    │   ├── access/           permission matrix: which actors may
    │   │                       exercise which capabilities
    │   ├── rules/            invariants, policies, entity
    │   │                       lifecycle transitions
    │   ├── features/         Gherkin scenarios
    │   ├── journeys/         wireframes and/or call-sequences
    │   └── interfaces/       external contracts: operations,
    │                           resources, events
    └── qualities/            non-functional requirements, grouped
        │                       by ISO/IEC 25010 characteristic
        ├── performance-efficiency/
        │   ├── latency.md
        │   └── …
        └── …
```

## Context

- [**Overview**](./context/overview/): A high-level description of the system —
  its mission, the problem it solves, and its scope.

- [**Constraints**](./context/constraints/): The conditions imposed on the
  system from outside — regulatory, legal, and business constraints, standing
  assumptions, and external dependencies.

- [**Glossary**](./context/glossary/): The project's ubiquitous language — every
  domain term, briefly defined.

- [**Model**](./context/model/): The entities in the system's domain model, and
  how they relate to one another.

- [**Actors**](./context/actors/): The participants in the domain — people,
  organizations, and external systems — and the hierarchy between them.

## Requirements

### Behaviors — functional requirements

- [**Access**](./requirements/behaviors/access/): The permission matrix — which
  actors may exercise which capabilities.

- [**Rules**](./requirements/behaviors/rules/): Business rules, invariants, and
  policies that hold across features, including the lifecycle transitions of
  domain entities.

- [**Features**](./requirements/behaviors/features/): The system's functional
  requirements, expressed as scenarios in
  [Gherkin](https://cucumber.io/docs/gherkin/) notation.

- [**Journeys**](./requirements/behaviors/journeys/): How features combine into
  coherent flows — wireframes for user-facing systems, annotated call-sequences
  for headless ones.

- [**Interfaces**](./requirements/behaviors/interfaces/): The system's external
  contract — the operations, resources, and events it exposes to its consumers.

### Qualities — non-functional requirements

- [**Qualities**](./requirements/qualities/): The system's non-functional
  requirements: its quality attributes and performance targets.

## Why it's organized this way

### Context and requirements

[Context](./context/) explains the domain and its constraints.
[Requirements](./requirements/) state what the system must do and how
well it must do it. Readers can use this distinction to tell background
information from a commitment they can test.

### Actors and access

[Actors](./context/actors/) describe who participates.
[Access](./requirements/behaviors/access/) records what each role can do.
Document a feature once under the role that first gains access. Show all
roles that inherit that capability in the permission matrix.

### Rules and features

A [feature](./requirements/behaviors/features/) describes specific behavior.
A [rule](./requirements/behaviors/rules/) may apply to several features.
For example, a product has exactly one status at a time, whether a caller
reserves it or buys it. Use the rule ID to link scenarios to the same rule.

### Entity lifecycles

The [model](./context/model/) lists possible states such as `available`,
`reserved`, and `sold`. The [rules](./requirements/behaviors/rules/)
specify which transitions are allowed and who can trigger them.

### Glossary and model

The [glossary](./context/glossary/) defines terms such as _catalog_ and
_credential_ as well as entities such as _product_. For entities, link
to the [model](./context/model/) for attributes and relationships.

### Journeys and interfaces

[Journeys](./requirements/behaviors/journeys/) show how a user or client
completes a multistep task. Use wireframes for a user interface or an
annotated sequence of calls for a service.
[Interfaces](./requirements/behaviors/interfaces/) describe the operations,
resources, and events available to consumers. Include each section where
relevant. Record technical decisions about protocols, wire formats, and
endpoint names in [RFCs](https://github.com/kieranpotts/rfc).

### Qualities and performance

[Qualities](./requirements/qualities/) include compatibility, portability,
and idempotence as well as performance measures such as latency and
throughput.

### Constraints and obligations

Record external [constraints](./context/constraints/) such as contracts
and dependencies in context. If a constraint creates a testable obligation,
state it as a [rule](./requirements/behaviors/rules/) or
[quality requirement](./requirements/qualities/) and link to the constraint.
