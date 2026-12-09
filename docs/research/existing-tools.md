# Existing tools review (SC-00)

*First pass 2026-12-09 from documentation (D-014). Second pass the same day
with hands-on tests of the shortlisted tools, which changed the shortlist
(D-015). The owner decides. How the pieces would fit together is in
`feasibility.md`.*

## Verdict

**No existing tool passes the gate, so the project is not obsolete. Most of
it can be assembled from two established tools; what is left to build is
small.** Every candidate fails on the same core: SC-08 (an AI's changes
arrive as a proposal) together with SC-09 (a person reviews it without
knowing git). The tools that are good for people let agents write straight
into the vault. The tools that are good at review are developer tools.

The second pass found that SilverBullet 3.0, released on 2026-11-26, covers
far more than the first pass credited: git-backed history attributed to each
person, sync with a git remote, its own MCP server, OIDC and per-space
access. It is now the shortlisted base for the people side, with Gitea as
the proposal and review engine behind it.

## How the review was done

| Pass | What | Tools |
|---|---|---|
| Documentation | Docs, changelogs and release notes, as of 2026-12-09 | All fourteen |
| Hands-on | Ran in Docker in a sandbox and tested the criteria that separate them | SilverBullet 3.0.1, Gitea 28.4, gitea-mcp 1.13, Otter Wiki 2 |

Forgejo could not be pulled in the sandbox (its registry was not reachable),
so Gitea, the project Forgejo forked from, stood in for it. Every feature
tested exists in both. The hands-on results are marked ✔ (passed) or ✘
(failed) in the notes below.

## Candidates

| Group | Tools | What they are |
|---|---|---|
| Desktop note apps | Obsidian (+ obsidian-git, Headless, community MCP servers), Logseq (DB version), Foam, Dendron | The usability bar, but apps on a device, not a shared server |
| Git-backed web wikis | SilverBullet 3, Otter Wiki, Gollum, Wiki.js | Browser editing; files or git underneath |
| Database-backed team wikis | Outline, Docmost, BookStack | Polished team wikis; content lives in a database |
| Self-hosted git platforms | Gitea / Forgejo (+ official `gitea-mcp`) | History, branches, review, identity; developer UI |
| Hosted git platforms | GitHub, Azure DevOps | Same, but the remote would be the master |
| AI memory and git CMS | Basic Memory, Decap CMS (editorial workflow) | One piece each: agent access, or review without git words |

Dendron is not rated: it has been in maintenance mode since February 2023.

## Criteria matrix

● meets it · ◐ partly, or only with add-ons · ○ does not · **bold** = tested hands-on

| Criterion | Obsidian | Logseq DB | Foam | **SilverBullet 3** | **Otter Wiki** | Gollum | Wiki.js | Outline | Docmost | BookStack | **Gitea + MCP** | GitHub / ADO | Basic Memory | Decap CMS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SC-01 easy in a browser | ◐ app only | ◐ app only | ○ | ● | ◐ | ◐ | ● | ● | ● | ◐ | ○ | ○ | ○ | ◐ |
| SC-02 links, backlinks, safe rename | ● | ● | ● | ● | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ○ | ○ | ● | ○ |
| SC-03 one source for both readers | ● | ○ | ● | **●** | **●** | ● | ◐ | ○ | ○ | ○ | **●** | ● | ● | ● |
| SC-04 any MCP agent | ◐ community | ○ | ◐ | **●** built in | **○** | ○ | ○ | ● built in | ◐ community | ○ | **●** official | ● official | ● native | ○ |
| SC-05 context in a token budget | ◐ | ○ | ○ | ◐ | ○ | ○ | ○ | ◐ | ○ | ○ | **○** | ◐ | ● | ○ |
| SC-07 every edit in history, with who | ◐ | ○ | ◐ | **◐** | **●** | ● | ◐ | ◐ | ◐ | ◐ | **●** | ● | ○ | ● |
| SC-08 AI changes are proposals | ○ | ○ | ◐ | **○** | ○ | ○ | ○ | ○ | ○ | ○ | **●** | ● | ○ | ● |
| SC-09 review without git knowledge | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | ○ | **◐** | ◐ | ○ | ● |
| SC-10 no silent loss of work | ◐ | ◐ | ◐ | **◐** | ◐ | ◐ | ◐ | ● | ● | ◐ | **●** | ● | ○ | ● |
| SC-11 plain markdown in plain git | ● | ○ | ● | **●** | **●** | ● | ◐ mirror | ○ | ○ | ○ | **●** | ● | ◐ no git | ● |
| SC-12 container master, remote backup | ◐ | ○ | ◐ | **●** | ● | ◐ | ◐ | ○ | ○ | ○ | **●** | ○ remote is master | ○ | ◐ |
| SC-14 sign-in provider of choice | ○ | ○ | ○ | ● OIDC | **◐** proxy | ◐ proxy | ● | ● | ● | ● | ● | ◐ fixed | ○ | ◐ |
| SC-15 per-area access, agents too | ○ | ○ | ○ | **◐** per space | ○ | ○ | ◐ | ● | ◐ | ● | **◐** per repo | ◐ per repo | ○ | ○ |
| SC-17 small container, fast install | ◐ beta | ○ | ◐ | **●** | **●** | ● | ◐ | ◐ | ◐ | ● | **●** | n/a | ● | ● |

SC-06, SC-13, SC-16 and SC-18 to SC-20 do not separate the candidates much
and are left out. Unbolded ratings come from documentation only.

## The tools, one by one

### Tested hands-on

**SilverBullet 3.0.1** (MIT, one main maintainer). A browser editor with
Obsidian-like live preview, wikilinks, backlinks and link-safe rename (3.0
fixed rename in folder moves and short links). A server holds several
*spaces*, each a plain folder of markdown that is also a git repository.
Accounts are local or OIDC (Google Workspace, Pocket ID, any OIDC provider),
and each space gives each account read, write or no access.

- ✔ Edits by two people in the same interval became separate commits, each
  with the right author's name and email.
- ✘ History is made on a timer (30 seconds to 5 minutes), not per save. The
  editor saves every few seconds of typing and each save reaches the server
  as a separate write with the person's identity, but the server does not
  record it; every interval it takes one snapshot of the folder into git
  and names each changed page after one person. Tested with two people
  typing on the same page at once: the page kept both people's text (the
  editor merges them live), but history held one entry, credited to Alice,
  containing Bob's line too. Nothing is lost from the page; what is lost is
  each save as its own entry and who made it. That breaks D-012.
  (The development version after 3.0.1 adds the others as co-authors of the
  same entry; see `pressure-test.md`, gap 1.)
- ✔ Git sync pushed people's commits to a remote with their names, and pulled
  changes merged on the remote into the editor within a minute.
- ✔ A clash between an edit in the editor and a change merged on the remote
  was shown on the page as "This space / Remote repository / Keep both /
  Edit manually", in plain words. ✘ Until someone resolved it, sync stopped
  for the whole space, and the resolution was recorded as "SilverBullet",
  not as the person who resolved it.
- ✔ The built-in MCP server works with OAuth: each agent signs in as an
  account, a person approves it and picks its spaces on a consent page, and
  its commits carry that account's name. Its `write` and `edit` tools take a
  revision, so an agent with a stale copy is refused instead of overwriting.
- ✘ An agent's MCP edit lands directly in the vault. There is no proposal.
- ✘ MCP is only offered for spaces the account can *write* to: an agent with
  read-only access gets no MCP at all. So SilverBullet's MCP cannot be used
  as a safe read-only channel with proposals going elsewhere.
- ✔ A file changed on disk by another process was indexed and searchable
  within seconds.
- ✘ Through the raw file API, a write based on a stale copy silently
  replaced a newer one. The browser client and MCP check revisions; the raw
  API does not.

**Gitea 28.4 with the official gitea-mcp 1.13** (both MIT; Forgejo is the
community fork with the same features).

- ✔ With branch protection on `main`, the agent's direct write was refused,
  it could create a branch, commit and open a pull request, and it could
  neither approve nor merge its own pull request, nor delete the protection.
- ✔ Force-push to `main` was refused even for an allowed pusher, so history
  cannot be rewritten (P3a).
- ✔ Every commit carries its author; the merge commit carries the approver.
- ✔ A push mirror copied the repository one way to a second remote, the
  shape of a GitHub or Azure DevOps backup (D-007, D-011).
- ✘ The review is a developer pull-request page: branch, diff, merge.
  Approvals were dismissed as stale once and had to be given again.
- ✘ gitea-mcp exposes 48 tools, including package deletion and Actions
  secrets. An agent needs perhaps six. It knows files, not notes: no link
  graph, no backlinks, no note search.
- ✘ Access is per repository. Branch protection can guard file patterns
  from changes, but nothing hides a folder from a reader.

**Otter Wiki 2** (MIT).

- ✔ An edit made through proxy-header sign-in became its own commit, with
  the person's name, email and edit message. Per-save history, exactly.
- ✘ No API and no MCP; no backlinks page; access is wiki-wide.

### From documentation

**Obsidian** is the bar for a reason, but it is an app on a device, not a
shared server. Obsidian Headless (open beta) syncs a vault to a server
through Obsidian Sync, and community MCP servers give agents access, but
every write lands directly, and obsidian-git commits on a timer under one
identity. Keeping the vault Obsidian-readable stays a goal (SC-11).

**Logseq** is moving to SQLite with a one-way markdown mirror (two-way still
in development as of May 2026), which breaks P1. **Foam** needs VS Code
skills. **Gollum** is close to Otter Wiki, with an older interface and no
sign-in of its own. **Wiki.js** keeps the database as master and git as a
mirror; 3.0 shipped on 2026-11-01 after four years and needs PostgreSQL 17.

**Outline, Docmost and BookStack** are the best team experiences, with real
SSO and fine-grained access, and Outline has had a built-in MCP server since
2026-02-18. All three keep content in a database, offer markdown only as
export, and let agents write directly. Outline is under the Business Source
License. They are what Commonplace would compete with at work, not a base.

**GitHub and Azure DevOps** offer what Gitea offers, but make the hosted
remote the master, which D-007 rules out. They remain the backup targets.

**Basic Memory** is the reference for SC-05: plain markdown with an index
rebuilt from the files, and agent tools shaped around notes, including a
context tool that follows links within a budget. No history or review.
**Decap CMS** shows that P4 is achievable: each change is its own branch,
shown as Draft, In review and Ready, and published by merging, with no git
words. It is a website CMS, not a wiki.

## What changed from the first pass

| Finding | First pass (docs) | Second pass (tested) |
|---|---|---|
| SilverBullet version | v2 | 3.0.1, released 2026-11-26 |
| SilverBullet history | None of its own | Git commits per author, on a timer |
| SilverBullet MCP | Community only | Built in, OAuth, but writes directly and needs write access |
| SilverBullet backup | Partial | Git sync to a remote, tested both ways |
| Engine for proposals | Forgejo, by docs | Gitea tested; Forgejo equivalent but untested |
| Size of the build | Review, MCP, rules | Same, plus fixing the gaps in `feasibility.md` |

## Sources

- SilverBullet: [3.0 announcement](https://no.silverbullet.md/3), [changelog](https://docs.silverbullet.md/CHANGELOG), [authentication](https://v2.silverbullet.md/Authentication), [repository](https://github.com/silverbulletmd/silverbullet)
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
