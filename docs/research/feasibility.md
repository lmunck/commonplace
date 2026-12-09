# Feasibility of combining existing tools

*2026-12-09. Can Commonplace be assembled from the tools shortlisted in
`existing-tools.md`, and what would still have to be built? This is a
feasibility check, not a design: it was tested in a sandbox and names
options, and the design phase chooses between them once D-015 is decided.*

## Answer

**Yes, it is feasible, and most of it works today without writing code.** In
a sandbox, SilverBullet 3 (the editor people use) was synced to Gitea (the
engine that holds proposals and history), with Gitea's official MCP server
for agents. People's edits flowed to Gitea under their own names, an agent's
proposal was blocked from the vault until a person approved it, the approved
change appeared in the editor within a minute, and the whole history was
mirrored one way to a backup remote.

What does not work yet is the part that makes Commonplace worth building:
agents get a developer tool with 48 options instead of a note tool, and
people review proposals on a developer pull-request page. Those two pieces,
plus some glue around conflicts, are the build.

## The combination

```mermaid
flowchart LR
  subgraph Box["Commonplace container set (the master, D-007)"]
    SB["SilverBullet 3<br/>editor for people<br/>one space per area"]
    G[("Gitea<br/>history, proposals,<br/>approval, mirror")]
    MCP["Commonplace MCP<br/>BUILD: thin"]
    RV["Review screen<br/>BUILD"]
  end
  P[People] -->|edit directly, D-012| SB
  SB <-->|git sync, each person's commits| G
  A[AI agents] -->|search, read, propose| MCP
  MCP -->|branch + proposal, as the agent| G
  P -->|approve or reject| RV
  RV -->|merge, as the person| G
  G -->|push mirror, one way| R[GitHub / Azure DevOps<br/>read-only backup]
  IdP[Entra ID / Google / OIDC] -.-> SB & G & RV
```

## What was tested together

| Step | Result |
|---|---|
| A person edits a page in SilverBullet | ✔ Committed under their name, pushed to Gitea `main` within a minute |
| An agent writes straight to `main` through gitea-mcp | ✔ Refused |
| The agent proposes a change on its own branch | ✔ Proposal created, diff readable |
| The agent approves or merges its own proposal | ✔ Refused both |
| The owner approves and merges | ✔ Merge commit under the owner's name |
| The merged change reaches the editor | ✔ Pulled into SilverBullet within a minute, searchable |
| A person and a proposal both change the same line | ◐ Shown on the page with plain choices (below), but sync paused for the whole space until resolved, and the resolution was recorded as "SilverBullet" |
| Anyone rewrites history | ✔ Force-push refused |
| Backup | ✔ Push mirror to a second remote, one way |

![SilverBullet shows a clash between a person's edit and an approved proposal](img/silverbullet-conflict.png)

## Coverage, before and after the build

| Criterion | Assembled, no code | After the build | What closes the gap |
|---|---|---|---|
| SC-01 easy in a browser | ● | ● | SilverBullet; needs the non-technical tester |
| SC-02 links and rename | ● | ● | SilverBullet |
| SC-03 one source | ● | ● | Both read the same git files |
| SC-04 any MCP agent | ◐ git-shaped | ● | Commonplace MCP |
| SC-05 context in a budget | ○ | ● | Commonplace MCP with a link-aware index |
| SC-06 no back door | ◐ | ● | Agents never get SilverBullet write access |
| SC-07 every edit, with who | ◐ | ● | Save recorder: see gap 1 |
| SC-08 AI changes are proposals | ● | ● | Gitea branch protection |
| SC-09 review without git | ○ | ● | Review screen |
| SC-10 no silent loss | ◐ | ● | Merge guard: see gap 3 |
| SC-11 plain markdown in git | ● | ● | Both |
| SC-12 master here, backup there | ● | ● | Gitea push mirror |
| SC-13 one person or a team | ● | ● | Configuration only |
| SC-14 provider of choice | ● | ● | OIDC in all three parts; provisioning to verify |
| SC-15 per-area access | ◐ | ● at area level | One area = one space = one repository |
| SC-16 private by default | ● | ● | Nothing is published until a mirror is set |
| SC-17 small, fast install | ● | ● | About 200 MB of memory for both at rest in the sandbox |
| SC-18 to SC-20 documents | ○ | open | Exploratory; not part of this check |

## The gaps, and the options for each

| # | Gap | Options | Lean | Size |
|---|---|---|---|---|
| 1 | SilverBullet snapshots the folder into git on a timer (30 seconds at best) instead of recording each save. Two people on one page within that window share one history entry under one name; conflict resolutions are signed "SilverBullet". The page text itself is kept. | (a) A save recorder in front of SilverBullet: every save already arrives as one write with the person's identity, so commit each one, with its author, before passing it on. (b) Ask upstream for commit-per-save. (c) Per-person branches (rejected: turns every edit into a merge). (d) Otter Wiki, which already commits per save (fallback). | (a) now, (b) in parallel; never accept merged entries (D-012) | S |
| 2 | gitea-mcp is a developer tool: 48 tools, some destructive, no note search, links or backlinks. SilverBullet's own MCP writes directly and needs write access. | Build a thin Commonplace MCP: search, read with backlinks, context within a budget, propose, see my proposals. Reads from the files, writes only as proposals through Gitea | Build | M |
| 3 | Merging a proposal while a person edits the same page pauses sync for the whole space. | A merge guard that brings the proposal up to date and merges only when the space is in sync; or apply approved changes through SilverBullet's revision-checked write instead of a git merge | Try the merge guard first | S |
| 4 | Gitea's review page speaks git and once dismissed an approval as stale. | Build a review screen: proposals as suggested changes to the rendered page, with approve, reject and comment, acting as the signed-in person through Gitea | Build; Gitea's own page is the stopgap | M to L |
| 5 | Access is per space in SilverBullet and per repository in Gitea; nothing hides a folder inside one. | Make an area a space and a repository, set up once in both | Area = space = repository | S |
| 6 | Users and access live in two places. | A small sync job from the identity provider's groups to both; or manage by hand at first | By hand, then automate | S |
| 7 | D-012 lets an area require review for everyone, but SilverBullet only offers write or read. | For such an area, people get read access and propose through the review screen, which then needs a simple editor | Later; policies are not the first use | M |

Sizes are rough: S is days, M is one to three weeks, L is longer, for one
developer working with agents.

## Risks

**SilverBullet moves fast and has one main maintainer.** It went from v2 to
v3 within a year, and 3.0 removed single-space mode. Pin versions, and rely
on P1: the vault is plain files in git, so the editor can be replaced
without losing anything.

**Two systems hold state.** Users, access and a git copy exist in both. The
master is Gitea's repository; SilverBullet's folder is a working copy that
can be rebuilt from it.

**Forgejo was not tested.** Gitea stood in. Gitea is MIT and run by a
company; Forgejo is a community fork under GPL. Both have every feature
used here, but only gitea-mcp is official. Gitea is the safer pick unless
the owner prefers Forgejo's governance.

## Alternatives considered

| Combination | Gains | Loses | Verdict |
|---|---|---|---|
| **SilverBullet + Gitea + thin build** | Best editor, conflict screen, OIDC, links | Timer commits | Recommended |
| Otter Wiki + Gitea + thin build | A commit per save with the right name | Plainer editor, no backlinks, no conflict screen | Fallback |
| Own editor + Gitea | Full control over history and review | The largest build; the editor is the hardest part to get right | Only if both above fail |
| Outline or Docmost + export | The most polished team product | Database is the master; agents write directly | Rejected (P1, P3) |

## What it takes from here

1. The owner decides D-015.
2. Design: the Commonplace MCP, the review screen and the merge guard, on the
   assumptions above.
3. A spike on the Mac mini with real sign-in (Entra or Google), to check
   provisioning (gap 6) and to let a non-technical tester try SC-01.

Steps only the owner can do: decide D-015; register the Commonplace apps in
Entra or Google when the spike needs sign-in; find the non-technical tester.
