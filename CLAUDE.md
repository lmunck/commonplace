# CLAUDE.md

Orientation for AI agents (and humans) working on **Commonplace**, a knowledge
vault that people and AIs both manage. Read `docs/vision.md` for the idea,
`docs/success-criteria.md` for what it must achieve, and `docs/decisions.md`
for what has been decided.

## Status

**Phase 3: the gate (SC-00), under pressure test. Paused by the owner on
2026-12-09.** Success criteria and design principles are agreed (D-013). The
existing-tools review (`docs/research/existing-tools.md`) and the
feasibility check (`docs/research/feasibility.md`) are recorded, with
hands-on tests. Their verdict, SilverBullet 3 + Gitea with a thin built
layer, is proposed as D-015, amended by D-016; both stay open. The desk
checks in `docs/research/pressure-test.md` found that D-016's mechanism must
move inside SilverBullet and added XWiki as a contender.

To resume: get the owner's answers to questions A to E in
`pressure-test.md`, then run the hands-on tests there (existing tools only,
XWiki included). No prototype and no design until the gaps are closed. The
working order is: success criteria → design principles → decisions →
design → build.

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
