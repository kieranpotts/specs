# Proposals

This directory is the permanent archive of every proposed change to the software
requirements specification — released, rejected, and superseded alike. Nothing
here is ever deleted; rejected proposals remain as a record of the decision and
its rationale, so that the same ground is not needlessly covered again later.

## Layout

Each proposal is a directory:

```
proposals/
├── INDEX.md          # the numbered catalog of merged proposals
├── TEMPLATE.md       # the starting point for a new proposal
└── <slug>/
    ├── README.md                 # the proposal document
    ├── product-requirements.md   # a copy of the PRD, if not in the ideas repo
    └── …                         # wireframes, mock-ups, or other supporting artifacts
```

A proposal's directory holds its `README.md` (the proposal itself, copied from
[`TEMPLATE.md`](./TEMPLATE.md)) plus any supporting artifacts.

If a proposal starts with a [product requirements document](../docs/prd.md) from
the [ideas repository](https://github.com/kieranpotts/ideas), link to it from
`Origin`. If the document came from anywhere else, save an unchanged copy as
`product-requirements.md` and link to that. Keep the original intact as the
proposal evolves. Omit `Origin` if there is no source document.

## How it works

1.  Open a draft pull request on `latest/proposal/<slug>` for a feature or
    quality proposal, or `latest/epic/<slug>` for an epic. Apply one type
    label (`BEHAVIOR`, `QUALITY`, or `EPIC`) and link the discussion thread.

2.  Follow the [proposal lifecycle](../CONTRIBUTING.md#lifecycle). Merge an
    accepted proposal when it ships. For a rejected proposal, revert the
    specification edits before merging.

3.  After merging, add the next sequential number to the
    [proposal index](./INDEX.md). Keep the original directory name.

4.  Preserve the merged record. If a later release supersedes it, update
    the [supersession details](../CONTRIBUTING.md#rules).

See the [contributing guide](../CONTRIBUTING.md) for the full process and
the [agent skills](../.agents/skills/) for help automating it.
