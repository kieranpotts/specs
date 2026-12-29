# 📋 Software Requirements Specification (SRS)

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for managing the lifecycle of software requirements**
via version control.

The software requirements specification (SRS) for [Project Name] describes
the system's behavior, business rules, quality requirements, and constraints.

Read the specification on `latest/main` to see what users can expect in
production. Merge changes once the corresponding release is live.

Read the proposal archive to understand why requirements changed and which
alternatives the team rejected. A proposal often starts with an accepted
[product idea](https://github.com/kieranpotts/ideas). It may also prompt a
[request for comments](https://github.com/kieranpotts/rfc) on a technical
decision. The [design docs](https://github.com/kieranpotts/design) describe
the resulting architecture.

> [!NOTE]
> This is a reference implementation of
> [TS-1](https://kieranpotts.com/standards/001),
> a technical standard for managing and documenting software requirements
> specifications (SRS).

## Contents

- [**Specification**](./specification/) — The domain model, behaviors, and
  quality requirements in production.

- [**Proposals**](./proposals/) — A permanent archive of every major proposed
  change to the specification, including those that were ultimately rejected.

  - The [`INDEX`](./proposals/INDEX.md) lists all merged proposals, whether
    released, rejected, or superseded. See
    [open proposals](https://github.com/kieranpotts/specs/pulls) for
    changes still under review or in development.

  - Use the [`TEMPLATE`](./proposals/TEMPLATE.md) to start a new proposal.

- [**Contributing**](./CONTRIBUTING.md) — Instructions for shepherding
  proposals through their lifecycle, and for maintaining the specification.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) — Guidance and
  reusable workflows for coding agents.

- [**Documentation**](./docs/) — General guidance on managing software
  requirements, including best practices for scoping product features and
  writing testable requirements.

## Ecosystem

Use these seven repositories to answer different questions about the same
system.

- [**💡 Product Ideas**](https://github.com/kieranpotts/ideas) — What should we
  build next, and why?

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs)
  (this repository) — What does the system do today? What changes have been
  proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) —
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) —
  Which tasks depend on each other, and what will ship next?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) —
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) —
  What structural problems did reviewers find in the code and data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) —
  Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
