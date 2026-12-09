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
| D-011 | 2026-12-09 | The backup remote is read-only |
| D-012 | 2026-12-09 | People edit directly; every edit stays in history |
| D-013 | 2026-12-09 | Success criteria and design principles agreed |
| D-014 | 2026-12-09 | Gate SC-00: no tool passes; compose, build only the bridge (proposed) |
| D-015 | 2026-12-09 | Gate SC-00 after hands-on tests: SilverBullet 3 + Gitea, build MCP and review (proposed, supersedes D-014) |
| D-016 | 2026-12-09 | Every save is its own history entry; Commonplace records saves (proposed, amends D-015) |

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

## D-011 — The backup remote is read-only

**Date:** 2026-12-09 · **Status:** decided by the owner

Follows D-007. Nobody edits the vault through the backup remote. Anything
that lands there anyway is brought in as a proposal, never merged silently.

## D-012 — People edit directly; every edit stays in history

**Date:** 2026-12-09 · **Status:** decided by the owner

People with edit rights change the vault directly; an area such as policies
can require review for everyone. Whatever the path, version history is
retained at all times: every edit by a person or an agent is kept, and
history is never rewritten. Shapes SC-07 and principle P3a.

## D-013 — Success criteria and design principles agreed

**Date:** 2026-12-09 · **Status:** decided by the owner

The owner agreed success criteria draft 2 (with D-012 folded into SC-07) and
design principles draft 1 (with P3a added). SC-18 to SC-20 remain
exploratory. Next is the gate SC-00: a review of existing tools.

## D-014 — Gate SC-00: no tool passes; compose, build only the bridge

**Date:** 2026-12-09 · **Status:** proposed, awaiting the owner

The existing-tools review (`docs/research/existing-tools.md`) rated fourteen
tools against the agreed criteria. None meets them: every one fails the
combination of SC-08 and SC-09 (AI changes held as proposals that a
non-technical person reviews), and most fail SC-15. The project is therefore
not obsolete (D-009), but it should not be built from scratch. Commonplace
adopts a self-hosted git server for history, branches, approval, identity and
backup mirroring (shortlist: Forgejo), adopts an established markdown editor
(shortlist: SilverBullet v2, as base or reference), and builds only the
bridge: the review experience, a thin MCP server whose writes become
proposals, and per-area rules that bind people and agents alike. The
shortlist is confirmed or changed by a design spike, not by this entry.

## D-015 — Gate SC-00 after hands-on tests: SilverBullet 3 + Gitea, build MCP and review

**Date:** 2026-12-09 · **Status:** proposed, awaiting the owner · supersedes D-014

The owner asked for a closer look at each tool and at whether they can be
combined. The shortlisted tools were run and tested in a sandbox
(`docs/research/existing-tools.md`), and the combination was tested end to
end (`docs/research/feasibility.md`). The verdict of D-014 stands: no tool
passes, so the project is not obsolete, and it should be assembled rather
than built from scratch. The shortlist changes:

- **Editor for people: SilverBullet 3** (released 2026-11-26). It now keeps
  git history attributed to each person, syncs with a git remote, shows
  conflicts in plain words, and supports OIDC and per-space access.
- **Proposals, history, approval and backup: Gitea** (Forgejo as the
  alternative). Tested: agents cannot write to the vault, approve or merge
  their own proposals, or rewrite history; the backup mirror works.
- **Build:** a thin Commonplace MCP whose writes become proposals, a review
  screen without git words, and a merge guard against conflicts.
- **Accepted for v1:** SilverBullet commits on a timer, so edits by two
  people to one page within about 30 seconds are attributed to the second.
- **An area is a space and a repository.** Per-folder access inside one is
  not offered.

## D-016 — Every save is its own history entry; Commonplace records saves

**Date:** 2026-12-09 · **Status:** proposed, awaiting the owner · amends D-015

D-015 proposed accepting SilverBullet's timer-based history for v1. That
conflicts with D-012 (every edit is kept), as the owner pointed out. A
second test showed the page text is never lost when two people edit at
once, but history merges their saves into one entry under one name.
Commonplace therefore records each save itself: every save already reaches
the SilverBullet server as one write carrying the person's identity, so a
small recorder in front of it commits each save with its author before the
write goes through. Commit-per-save is also requested upstream. Two
people's changes are never combined in one history entry. The rest of
D-015 is unchanged.

