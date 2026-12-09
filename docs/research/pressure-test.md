# Pressure test: what the plan still lacks

*2026-12-09. The owner kept D-015 and D-016 open: no prototype until the plan
is solid. This document lists what is missing from a solid plan and how to
test each gap without building Commonplace code. Tests use the existing
tools only, in a throwaway sandbox, or are desk checks and questions for
the owner.*

## Where the plan is weak

The feasibility check (`feasibility.md`) tested the happy path: one person
edits, one agent proposes, one owner approves. A solid plan also has to
survive what happens around that path: the seams between two products,
restore after a loss, scale, sign-in at work, hostile content, and the
parts of the landscape the review did not cover. Twelve gaps follow, ranked
by whether the answer could change the verdict.

```mermaid
flowchart LR
  A["Tier 1<br/>could overturn D-015/D-016"] --> B["Tier 2<br/>could change the design"] --> C["Tier 3<br/>needed before build,<br/>unlikely to change the verdict"]
```

## Tier 1: could overturn the verdict

| # | Gap | Why it matters | How to test it |
|---|---|---|---|
| 1 | **The save recorder (D-016) is unproven.** It assumes every change reaches SilverBullet as one web request that shows who sent it. But pages also change through MCP, scripts that run inside a space, git sync pulls, the desktop app's sync and uploads. The recorder must also learn who sent a request, which SilverBullet keeps in its own session. And SilverBullet's timer commits would then compete with the recorder's commits in the same repository. | If the recorder cannot see every change with its author, SilverBullet cannot meet D-012 and the fallback (Otter Wiki) takes its place. | Desk: read SilverBullet's server source for every path that writes a file and how it authenticates. Sandbox: list every request type that changes a page, from the browser, MCP and the desktop app; check whether SilverBullet runs with its own commits off ("unmanaged") while still syncing with Gitea. |
| 2 | **Restore loses more than files.** The backup mirror carries the git repository only. Open proposals, review comments, who approved what and why, users and access live in Gitea's database, not in git. | SC-12 promises "lose nothing" from the backup alone, and SC-07 promises "why" for every change. Today the backup holds the "what" and "who" but not all of the "why". | Sandbox: delete everything, restore from the mirror alone, list what is gone. Owner question A below decides what "lose nothing" must cover. |
| 3 | **"Why" for a person's edit has no home.** SC-07 asks for who, when and why. An agent's proposal carries a reason; a person's autosave every few seconds does not, and nobody will type a reason per save. | Either SC-07 is met differently for people (for example a note per editing session), or the criterion is reworded. | Owner question B. Desk: how Wikipedia, Google Docs and Confluence handle edit summaries. |
| 4 | **The landscape scan missed tools that matter at work.** GitBook has change requests reviewed in a page view, git sync and MCP. SharePoint with Copilot agents and Confluence with Rovo are what a company already owns. | D-009 says the project is obsolete if a better tool exists. For the team-at-work case these are the real competitors, even though they fail "the container is the master". | Desk review of GitBook, SharePoint/Copilot, Confluence/Rovo, Notion and XWiki against the matrix, with an honest "good enough for whom" column. |

## Tier 2: could change the design

| # | Gap | How to test it |
|---|---|---|
| 5 | **Area = space = repository (SC-15) has side effects nobody has looked at.** Links between areas, search across areas, a person who works in five areas, an agent scoped to two. | Sandbox: two spaces, links between them, search from each, agent scoped to one; note what breaks and what feels clumsy. |
| 6 | **Scale (SC-17).** SilverBullet 3 copies a space's content to every browser that opens it. 10,000 notes, first load on a laptop and a phone, and search under one second are untested. | Sandbox: generate a 10,000-note vault, time first load, search, rename with 20 inbound links, and git operations. |
| 7 | **Content cached on devices.** The same browser copy means vault content sits on every device that opened it. Fine at home, a question at work. | Desk: what SilverBullet stores locally, the "encrypt local data" and "shared computer" options, and how to clear a device. Owner question C. |
| 8 | **Agents reading pages written by others (prompt injection).** SilverBullet itself warns that pages can steer an agent. An agent that reads a planted instruction could propose harmful changes or leak content into a proposal. Review catches bad writes, not what the agent reads and sends elsewhere. | Paper threat model for agents, then a sandbox test with a planted page. |
| 9 | **Conflicts pause sync for a whole space.** The merge guard is an idea, not a test. | Sandbox: approve proposals while people edit the same and other pages; measure how often sync pauses and who can resolve it. |
| 10 | **Areas that need review for everyone (D-012).** SilverBullet offers read or write, nothing in between, so people in such an area need somewhere else to propose. | Owner question D: is this needed in the first version? |

## Tier 3: needed before building, unlikely to change the verdict

| # | Gap | How to test it |
|---|---|---|
| 11 | **Sign-in at work (SC-14).** OIDC with Entra and Google in three parts (SilverBullet, Gitea, review screen), creating accounts, and a disabled account losing access at once, including sessions already open and agents' tokens. | Sandbox with a local test identity provider (for example Keycloak), then Entra once the owner registers an app. |
| 12 | **Running it.** Where it runs (the Mac mini under babo-sakugo's rules, or a work server), backing up Gitea's database as well as git, upgrades of two fast-moving products, hardened defaults (Gitea allows open registration out of the box, SC-16), and attachments growing the git repository (SC-20). | Desk: an operations sheet; sandbox: a default-settings scan. |

## Questions only the owner can answer

| | Question | Why it is needed |
|---|---|---|
| A | After restoring from GitHub or Azure DevOps alone, must open proposals and review comments survive, or only the vault and its history? | Decides whether Gitea's database must be backed up into git too (gap 2). |
| B | For a person's own edits, what counts as "why"? A note per editing session, an optional summary, or nothing? | SC-07 says every change has a why (gap 3). |
| C | Is it acceptable at work that vault content is cached in the browsers of people who open it? | Decides whether SilverBullet suits the team case (gap 7). |
| D | Do areas that need review for everyone have to be in the first version? | Decides whether a proposal editor is part of the first build (gap 10). |
| E | Who is the first team user, and in which identity provider? | Makes gap 11 concrete. |

## Proposed order

1. Desk checks for gaps 1, 3, 4 and 7 (no sandbox, a few hours).
2. Owner answers A to E.
3. Sandbox tests for gaps 1, 2, 5, 6 and 9 with the existing tools only.
4. Threat model and operations sheet (gaps 8 and 12).
5. Revise D-015 and D-016, or supersede them, with the results. The plan
   is solid when every tier 1 gap is closed and every tier 2 gap has a
   tested answer or an accepted risk.
