# CLAUDE.md

Orientation for AI agents (and humans) working on **Commonplace**, a knowledge
vault that people and AIs both manage. Read `docs/vision.md` for the idea,
`docs/success-criteria.md` for what it must achieve, and `docs/decisions.md`
for what has been decided.

## Status

**Phase 2: design principles.** Success criteria are in draft 2 and design
principles in draft 1, both awaiting the owner's agreement. Nothing is
designed or built yet. The working
order is: success criteria → design principles → decisions → design → build.
Do not propose a technical design, stack or product choice until the criteria
are agreed and the principles derived from them.

## Where knowledge lives

- This repository is the only place project knowledge lives. A decision made
  in chat does not exist until it is in `docs/decisions.md`.
- `docs/vision.md`: the idea in the owner's words, and the problem it solves.
- `docs/success-criteria.md`: what "done and good" means, with a status per
  criterion (draft, agreed, dropped). Change a criterion's status only on the
  owner's word.
- `docs/design-principles.md`: rules for choosing between design options,
  each traced to criteria and decisions.
- `docs/decisions.md`: append-only log, `D-001`, `D-002`… Never rewrite an
  entry; add a new one that supersedes it.

## Rules

- The owner (Anders) is the architect: he decides goals and approves criteria.
  Make routine, reversible choices yourself and record them.
- Keep the repository free of secrets, tenant IDs, tailnet names and personal
  data.
- Dates are absolute: `YYYY-MM-DD`.
- Docs are prose with tables where rows help. Keep them short.
