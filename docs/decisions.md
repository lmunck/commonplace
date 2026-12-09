# Decisions

Append-only. Never rewrite an entry; supersede it with a new one.

| ID | Date | Decision |
|---|---|---|
| D-001 | 2026-12-09 | Project knowledge lives in this repository |
| D-002 | 2026-12-09 | Working name "Commonplace" |
| D-003 | 2026-12-09 | Criteria before design |
| D-004 | 2026-12-09 | For individuals and teams; sign-in provider is a choice |
| D-005 | 2026-12-09 | Obsidian is the usability bar, not a format constraint |
| D-006 | 2026-12-09 | AI edits go to a branch; only a person can merge |
| D-007 | 2026-12-09 | The container is the master; the remote is a backup |
| D-008 | 2026-12-09 | Non-markdown documents: three roles, explored before decided |
| D-009 | 2026-12-09 | Adopt before build |
| D-010 | 2026-12-09 | One vault is one library, whatever it is used for |

## D-001 — Project knowledge lives in this repository

**Date:** 2026-12-09 · **Status:** decided by the owner

A separate private repository holds the project. Its `CLAUDE.md` and `docs/`
are the source of truth; chat threads are not.

## D-002 — Working name "Commonplace"

**Date:** 2026-12-09 · **Status:** working name, open to change

Named after the commonplace book: for centuries, the personal notebook where
readers copied, linked and re-read what they learned. It describes the purpose
(a shared place for knowledge) without tying the project to Obsidian, git or
any vendor, and it reads well for both a personal and a work setting.

## D-003 — Criteria before design

**Date:** 2026-12-09 · **Status:** decided by the owner

The project proceeds success criteria → design principles → decisions →
design. No technical choice is made until the criteria it serves are agreed.

## D-004 — For individuals and teams; sign-in provider is a choice

**Date:** 2026-12-09 · **Status:** decided by the owner

The vault must work for one person and for a team at work. Entra ID is one
sign-in option, not a requirement; Google and other standard providers are
equally valid. Shapes SC-13 and SC-14.

## D-005 — Obsidian is the usability bar, not a format constraint

**Date:** 2026-12-09 · **Status:** decided by the owner

The vault does not have to open in the Obsidian app, but the web UI must be
as easy to use as Obsidian. Shapes SC-01 and SC-11.

## D-006 — AI edits go to a branch; only a person can merge

**Date:** 2026-12-09 · **Status:** decided by the owner

An AI's changes go into a branch, and a person must approve a branch before it
is merged. No change reaches the vault without human authorization. Shapes
SC-08 and SC-09. Whether people's own edits also need review is open
(success-criteria.md, open question 2).

## D-007 — The container is the master; the remote is a backup

**Date:** 2026-12-09 · **Status:** decided by the owner

The vault in the container is the master copy. GitHub or Azure DevOps hold a
backup. Shapes SC-12. What happens to edits made directly on the remote is
open (success-criteria.md, open question 1).

## D-008 — Non-markdown documents: three roles, explored before decided

**Date:** 2026-12-09 · **Status:** direction from the owner, exploratory

Office and PDF files can play two roles: **reference** documents that are the
master for markdown content, and **output** documents generated from
markdown. A plugin system like Obsidian's may add **attachments and embeds**
(images, video, draw.io, Excalidraw), where the page holds the data and the
drawing tool sits outside the app. The owner is open to other approaches and
wants the complexity understood before deciding. Shapes SC-18 to SC-20, all
exploratory.

## D-009 — Adopt before build

**Date:** 2026-12-09 · **Status:** decided by the owner

This is the idea stage. If a better tool already exists, the project is
obsolete. Where established tools cover parts of the need, build on them.
Adds the gate SC-00.

## D-010 — One vault is one library, whatever it is used for

**Date:** 2026-12-09 · **Status:** decided by the owner

A vault is one library, used by one person or a team. Whether it holds a
project, process documentation or policies must make no difference to the
software. Shapes principle P8.
