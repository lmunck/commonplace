# Existing tools review (SC-00)

*2026-12-09. The gate SC-00 (D-009): does an established tool already meet the
agreed criteria, and where tools cover part of them, what should we build on?
Verdict proposed as D-014; the owner decides.*

## Verdict in one paragraph

**No existing tool passes the gate, so the project is not obsolete. But it
should not be built from scratch either: compose.** Every candidate fails on
the same core, the combination of SC-08 (an AI's changes arrive as a proposal)
and SC-09 (a person reviews it without knowing git), and most also fail SC-15
(per-area access that binds agents too). The tools that are good at the
human experience (Obsidian, SilverBullet, Outline) let agents write straight
into the vault. The tools that are good at review (Forgejo, GitHub, Azure
DevOps) are developer tools that fail SC-01 for a non-technical person. The
recommendation is a thin Commonplace layer, the review experience, the MCP
server and the policy rules, on top of adopted parts: a self-hosted git
server for history, branches, identity and backup mirroring, and an
established markdown editor for writing.

## Candidates

Fourteen tools in six groups. Dendron is listed but not rated: it has been
in maintenance mode since February 2023.

| Group | Tools | What they are |
|---|---|---|
| Desktop note apps | Obsidian (+ obsidian-git, Headless, community MCP servers), Logseq (DB version), Foam, Dendron | The usability bar, but apps on a device, not a shared server |
| Git-backed web wikis | SilverBullet v2, Otter Wiki, Gollum, Wiki.js | Browser editing; files or git underneath |
| Database-backed team wikis | Outline, Docmost, BookStack | Polished team wikis; content lives in a database |
| Self-hosted git platforms | Forgejo / Gitea (+ official `gitea-mcp`) | History, branches, review, identity; developer UI |
| Hosted git platforms | GitHub, Azure DevOps (repo, wiki, MCP) | Same, but the remote would be the master |
| AI-memory and git CMS | Basic Memory, Decap CMS (editorial workflow) | One piece each: agent access, or non-git review |

## Criteria matrix

● meets it · ◐ partly, or only with add-ons · ○ does not

| Criterion | Obsidian | Logseq DB | Foam | SilverBullet v2 | Otter Wiki | Gollum | Wiki.js | Outline | Docmost | BookStack | Forgejo + MCP | GitHub / ADO | Basic Memory | Decap CMS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SC-01 easy in a browser | ◐ app only | ◐ app only | ○ | ● | ◐ | ◐ | ● | ● | ● | ◐ | ○ | ○ | ○ | ◐ |
| SC-02 links, backlinks, safe rename | ● | ● | ● | ● | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ○ | ○ | ● | ○ |
| SC-03 one source for both readers | ● | ○ | ● | ● | ● | ● | ◐ | ○ | ○ | ○ | ● | ● | ● | ● |
| SC-04 any MCP agent | ◐ community | ○ | ◐ | ◐ community | ○ | ○ | ○ | ● built in | ◐ community | ○ | ● official | ● official | ● native | ○ |
| SC-05 context in a token budget | ◐ | ○ | ○ | ◐ | ○ | ○ | ○ | ◐ | ○ | ○ | ○ | ◐ | ● | ○ |
| SC-07 every edit in history, with who | ◐ | ○ | ◐ | ○ | ● | ● | ◐ | ◐ | ◐ | ◐ | ● | ● | ○ | ● |
| SC-08 AI changes are proposals | ○ | ○ | ◐ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ● | ● | ○ | ● |
| SC-09 review without git knowledge | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ◐ | ◐ | ○ | ● |
| SC-11 plain markdown in plain git | ● | ○ | ● | ◐ no git | ● | ● | ◐ mirror | ○ | ○ | ○ | ● | ● | ◐ no git | ● |
| SC-12 container master, remote backup | ◐ | ○ | ◐ | ◐ | ● | ◐ | ◐ | ○ | ○ | ○ | ● | ○ remote is master | ○ | ◐ |
| SC-14 sign-in provider of choice | ○ | ○ | ○ | ● OIDC | ◐ proxy | ◐ proxy | ● | ● | ● | ● | ● | ◐ fixed | ○ | ◐ |
| SC-15 per-area access, agents too | ○ | ○ | ○ | ◐ per space | ○ | ○ | ◐ | ● | ◐ | ● | ◐ per repo | ◐ per repo | ○ | ○ |
| SC-17 small container, fast install | ◐ beta | ○ | ◐ | ● | ● | ● | ◐ | ◐ | ◐ | ● | ● | n/a | ● | ● |

SC-06, SC-10, SC-13, SC-16 and SC-18 to SC-20 do not separate the candidates
much and are left out of the matrix; the notes below mention them where they
matter. Ratings are from each tool's documentation and release notes as of
this date, not from hands-on tests. A design spike should confirm the
shortlisted ones.

## What each group teaches us

**Obsidian** is the bar for a reason: links, backlinks, rename and plugins all
work, and the files are plain. But it is an app on a device, not a shared
server. Obsidian Headless (open beta) syncs a vault to a server through
Obsidian Sync, and community MCP servers give agents access, yet every write
lands directly in the vault. obsidian-git commits on a timer under one
identity, so history says "the vault changed", not who changed it. Keeping
the vault Obsidian-readable stays a goal (SC-11); Obsidian itself cannot be
the server.

**Logseq** is moving to a SQLite database with a one-way markdown mirror
(two-way still in development as of May 2026). That breaks P1 and SC-11.
**Foam** (VS Code) is plain files and git, but needs developer skills.
**Dendron** is in maintenance mode.

**SilverBullet v2** is the closest match for the people side: an
Obsidian-like live-preview editor in the browser, wikilinks, backlinks and
link-safe rename, a plain folder of markdown, OIDC and local accounts,
per-space read/write roles, and a bearer-token API. Its gaps are exactly our
core: no version history of its own (git only through a community plug that
commits on a timer), no proposals, and MCP only from community servers.

**Otter Wiki** and **Gollum** get history right: every web edit is a git
commit with its author, and Otter Wiki pushes to a remote out of the box and
serves the repository over git HTTP. Both are small, MIT-licensed and easy
to run. Neither has review, MCP, or per-area access, and sign-in is local or
through a proxy header (so Entra or Google only through something like
oauth2-proxy). Their editors are plainer than Obsidian.

**Wiki.js** has a good editor and real SSO (Entra, Google, OIDC), but the
database is the master and git is a synchronised mirror. Version 3.0 shipped
on 2026-11-01 after four years and requires PostgreSQL 17; it is too new to
build on.

**Outline, Docmost and BookStack** are the best team experiences, with real
SSO and per-collection or per-book access. Outline has had a built-in MCP
server since 2026-02-18. All three store content in a database, offer
markdown only as export, keep their own revision history rather than git,
and let an agent write directly. Outline is under the Business Source
License. They are what Commonplace would compete with in a company, not
something to build on.

**Forgejo** (or Gitea) has the whole governance core: every change is a
commit with an author, branch protection stops anyone, agent or person, from
writing to `main` without an approved pull request, push mirrors copy the
repository one way to GitHub or Azure DevOps, OIDC sign-in works with Entra
and Google, and the official `gitea-mcp` server lets an agent read files,
create branches and open pull requests. It runs as one small container. Its
gap is the person: the UI speaks git, the editor is a text box, and there
are no backlinks. **GitHub and Azure DevOps** offer the same, but make the
hosted remote the master, which D-007 rules out; they stay the backup
targets.

**Basic Memory** is the best reference for SC-05: plain markdown with a
SQLite index that rebuilds from the files (exactly P1), and MCP tools shaped
for agents, including a context tool that walks links within a budget. It
has no history, no review and, self-hosted, one user. **Decap CMS** proves
P4 can be done: its editorial workflow puts each change on its own branch
and shows it as Draft, In review and Ready, then publishes by merging, with
no git words in sight. It is a website CMS, not a wiki.

## Where the gap is

```mermaid
flowchart LR
  subgraph People["Good for people"]
    O[Obsidian]
    S[SilverBullet]
    OL[Outline / Docmost]
  end
  subgraph Governance["Good for governance"]
    F[Forgejo / GitHub / ADO]
    OW[Otter Wiki / Gollum]
  end
  subgraph Agents["Good for agents"]
    BM[Basic Memory]
    OLM[Outline MCP]
  end
  GAP{{"Nobody: AI proposals that a non-technical person reviews,<br/>on plain git, with per-area rules for people and agents"}}
  People -.-> GAP
  Governance -.-> GAP
  Agents -.-> GAP
```

The missing piece is the bridge in the vision: a place where an agent's
change is held as a proposal, shown to a person as suggested changes to a
page, and merged only on their word, with the same access rules for both.
That is SC-08, SC-09 and SC-15 together, and it is small relative to
everything around it.

## Recommendation: compose, and build only the bridge

| Part | Adopt or build | Shortlist | Why |
|---|---|---|---|
| History, branches, approval, identity, backup mirror | **Adopt** | Forgejo (Otter Wiki as a lighter fallback) | Meets SC-07, SC-08, SC-11, SC-12, SC-14 already; hidden behind Commonplace per P4 |
| Editor and rendering | **Adopt, then decide** | SilverBullet v2 as base or reference; otherwise an established editor component | Closest to the Obsidian bar; its missing history is what the git layer supplies |
| MCP server for agents | **Build, thin** | Tool shape borrowed from Basic Memory; writes become proposals | No existing MCP server turns writes into reviewable proposals |
| Review experience | **Build** | Pattern from Decap's editorial workflow | The core gap (SC-09, P4) |
| Per-area access for people and agents | **Build on the git server** | Forgejo teams and branch protection, mapped to areas | Git shares whole repositories; this is the hardest design question (tension P5/P1) |
| Search and context index | **Adopt** | A rebuildable index over the files | P1; SC-05, SC-17 |

The open design questions this hands to the next phase: whether an area maps
to a folder or to a repository (SC-15), how a person's direct edit in the
editor becomes a commit with their name (SC-07), and whether SilverBullet can
be extended or only learned from.

## Sources

- SilverBullet: [v2 release](https://community.silverbullet.md/t/silverbullet-v2-released/3100), [authentication](https://v2.silverbullet.md/Authentication), [README](https://github.com/silverbulletmd/silverbullet), [community MCP server](https://mcpservers.org/servers/Ahmad-A0/silverbullet-mcp)
- Otter Wiki: [configuration](https://otterwiki.com/Configuration), [repository](https://github.com/redimp/otterwiki)
- Gollum: [repository](https://github.com/gollum/gollum)
- Wiki.js: [3.0 release](https://byteiota.com/wikijs-3-release/), [git storage](https://docs.requarks.io/storage/git)
- Obsidian: [Headless](https://obsidian.md/help/headless)
- Logseq: [DB status, May 2026](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- Dendron: [maintenance mode](https://randomgeekery.org/post/2023/02/dendron-is-officially-in-maintenance-mode/)
- Outline: [built-in MCP](https://www.getoutline.com/changelog/mcp)
- Outline, Docmost, BookStack: [comparison, 2026](https://dev.to/royce_fabbd83cb268312e928/docmost-vs-outline-vs-bookstack-wiki-2026-2el)
- Gitea MCP: [official server](https://gitea.com/gitea/gitea-mcp)
- Basic Memory: [README](https://github.com/basicmachines-co/basic-memory)
- Decap CMS: [editorial workflows](https://decapcms.org/docs/editorial-workflows/)
