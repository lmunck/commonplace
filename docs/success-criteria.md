# Success criteria

*Draft 1, 2026-12-09. Every criterion is **draft** until the owner agrees it.*

A criterion says what must be true for the vault to count as a success, and
how we would check it. It says nothing about how to build it. Agreed criteria
are then turned into design principles, and those into decisions.

```mermaid
flowchart LR
  C[Success criteria<br/>what must be true] --> P[Design principles<br/>how we choose] --> D[Decisions<br/>D-xxx] --> X[Design & build]
```

## The criteria

### 1. People can work in it without knowing it is git

| ID | Criterion | How we check it |
|---|---|---|
| SC-01 | A person who has never used git or markdown can find, read, edit and link a note in the browser. | A non-technical tester does five set tasks unaided in under 10 minutes. |
| SC-02 | Links between notes are first-class: create by typing, follow by clicking, and see what links *to* a note. Renaming a note keeps its links working. | Rename a note with 20 inbound links; none breaks. |
| SC-03 | What a person sees rendered is what an AI reads: one source, no hidden second copy. | The rendered page and the MCP read of the same note come from the same file. |

### 2. AIs are full participants, through a standard interface

| ID | Criterion | How we check it |
|---|---|---|
| SC-04 | Any MCP-capable agent (Claude, others) can search, read, create and edit notes without custom code on the agent side. | Claude Code and one other MCP client complete the same task set. |
| SC-05 | An agent can get the context it needs for a question within a token budget, not the whole vault. | For 10 benchmark questions, the agent finds the right notes using under a set token budget. |
| SC-06 | Agents follow the same rules as people: no back door that skips permissions, history or review. | Every agent write appears in history and respects the same access rules as a human write. |

### 3. Every change is attributable, reviewable and reversible

| ID | Criterion | How we check it |
|---|---|---|
| SC-07 | Every change records who made it (person or named agent), when, and why. | Pick any line in any note; its history answers all three. |
| SC-08 | A person can see what an AI changed since they last looked, and undo it in one action. | Undo an agent's edit from the UI without touching other edits. |
| SC-09 | Two editors (human or AI) working at once never silently lose each other's work. | A concurrent-edit test ends with both edits kept or an explicit conflict shown. |

### 4. You can always leave

| ID | Criterion | How we check it |
|---|---|---|
| SC-10 | The vault is plain markdown files in a standard git repository, readable with no Commonplace software. | Clone the backup and open it in Obsidian or VS Code: notes and links work. |
| SC-11 | The full vault, history included, can be restored from the remote backup alone. | Delete the container and its data, restore from GitHub or Azure DevOps, lose nothing. |

### 5. Secure enough for work documents

| ID | Criterion | How we check it |
|---|---|---|
| SC-12 | People sign in with Entra ID; there are no separate local passwords. | Sign-in works with an Entra ID account; a disabled account loses access at once. |
| SC-13 | Access can be limited per area of the vault, and the same limits apply to agents. | An agent scoped to one area cannot read or write outside it. |
| SC-14 | Nothing is reachable from the internet unless the owner explicitly chooses it. | Port scan from outside finds nothing by default. |

### 6. Cheap to run, easy to rebuild

| ID | Criterion | How we check it |
|---|---|---|
| SC-15 | Runs as a container (or a small compose set) on modest hardware, such as the Mac mini. | Idle memory and CPU within a set budget; no cloud service required to run. |
| SC-16 | A fresh install, from nothing to a working vault, takes under 30 minutes by following the docs. | Someone other than the builder does it. |
| SC-17 | Works with a vault of realistic size without slowing down. | 10,000 notes: search and page load under 1 second. |

## Open questions for the owner

These change the criteria themselves, so they come before any design.

1. **Who is it for?** Personal (you, the home server), your team at work, or a
   product others could run? Entra ID points to work, the Mac mini points to
   home. The answer changes SC-12 to SC-14 and how high the security bar is. - It should be usable for both an individual and a team at work. I.e. the EntraID option should only be that: an option. Other options could be Google login, or other auth providers.
2. **Must the vault open in the Obsidian app too?** If yes, Obsidian's link
   and folder conventions become a hard constraint (SC-10, SC-02). - It is not a hard constraint, but it does put a requirement on the UI that it should be as easy to use as Obsidian.
3. **Do AI edits go straight in, or wait for a person to approve them?** A
   review step is safer but slower; it reshapes SC-06 and SC-08. - AI edits should go into a branch, and branches would require a human approval to be merged. No changes without human authorization should be allowed.
4. **Where is the master copy?** The container, with GitHub or DevOps as a
   backup, or the remote as the master with the container as a working copy? - The container is the master, the remote is the backup.
5. **What about non-markdown documents?** "Bridge to traditional document
   management" may mean Word, PDF and PowerPoint files. Store them, convert
   them, or leave them out? - The approach I had in mind is that they can come in two formats: 1) As reference docs - I.e. masters for the markdown content, or 2) Output docs - I.e. output auto-generated from the markdown. However, I am also considering a plugin system, like Obsidian, where you can have attachments (video, images) or embeds (Draw.io, Excalidraw, etc.) where the data is in the page, but the drawing sits outside the app. I am open to suggestions though. This is a hard question to settle without knowing complexities.
6. **Build, assemble or adopt?** Some existing tools cover parts of this.
   Should "clearly better than an existing tool for this need" be a criterion,
   so we do not build what we could adopt? - This is idea stage. If a better tool exists, this project is obsolete. If an existing tools cover parts of this requirement and is established enough, let's build on it.
7. **One vault or many?** One shared vault, or one per person, team or project? - One vault is one library. It can be used by one person or a team, but whether they use it for a project, process documentation, or policies, should be irrelevant.

## Gaps the draft does not cover yet

Mobile and offline editing, search quality beyond speed, and real-time
co-editing (Google Docs style) are not in the draft. Say if any of them
matter; otherwise they stay out of scope.
