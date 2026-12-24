# PRD versus SRS

A **product requirements document (PRD)** and a **software requirements
specification (SRS)** both describe a system from the user's perspective, and
both stay light on implementation detail. What separates them is formality and
completeness.

A PRD captures _what_ a product should do and _why_ it matters — the problem,
the target users, the desired outcomes. It needs only enough detail to align
stakeholders on broad goals and scope.

An SRS turns product goals into testable requirements. Developers and
testers use its acceptance criteria to check whether the system meets
those goals.

A proposal can start without a PRD. If one exists, keep an unchanged copy
alongside the [proposal](../proposals/) so reviewers can compare the
original request with the specification.

| Comparison | PRD | SRS |
| ---------- | --- | --- |
| **Question answered** | What should the product do, in broad terms, and why? | What, _precisely_, does the system do? |
| **Primary audience** | Business stakeholders | Programmers and testers |
| **Author** | Product managers | Software architects, technical leads, testers |
| **Formality** | Just enough to align on broad business goals, scope, and priorities | Detailed and testable |
| **Typical contents** | Problem statement, resource constraints, prioritization, roadmap, user personas | Functional and non-functional requirements, user stories, success metrics and KPIs |

Describe requirements in business terms. Include interface details only
when a reader needs them to verify an acceptance criterion.
