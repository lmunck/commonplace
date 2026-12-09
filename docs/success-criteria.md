# Success criteria

*Draft 2, 2026-12-09. Revised from the owner's answers (D-004 to D-010).
Every criterion is **draft** until the owner agrees it; SC-18 to SC-20 are
**exploratory**, because the owner wants to know the complexity first.*

A criterion says what must be true for the vault to count as a success, and
how we would check it. It says nothing about how to build it. Agreed criteria
become design principles (`design-principles.md`), and those become decisions.

```mermaid
flowchart LR
  C[Success criteria<br/>what must be true] --> P[Design principles<br/>how we choose] --> D[Decisions<br/>D-xxx] --> X[Design & build]
```

## 0. The gate

| ID | Criterion | How we check it |
|---|---|---|
| SC-00 | No existing tool already meets these criteria well enough. Where an established tool covers part of them, we build on it instead of rebuilding it (D-009). | A landscape review, recorded in this repo, before any design work. |

## 1. People can work in it without knowing it is git

| ID | Criterion | How we check it |
|---|---|---|
| SC-01 | A person who has never used git or markdown can find, read, edit and link a note in the browser, at least as easily as in Obsidian (D-005). | A non-technical tester does five set tasks unaided in under 10 minutes, and rates it no harder than Obsidian for the same tasks. |
| SC-02 | Links between notes are first-class: create by typing, follow by clicking, and see what links *to* a note. Renaming a note keeps its links working. | Rename a note with 20 inbound links; none breaks. |
| SC-03 | What a person sees rendered is what an AI reads: one source, no hidden second copy. | The rendered page and the MCP read of the same note come from the same file. |

## 2. AIs are full participants, through a standard interface

| ID | Criterion | How we check it |
|---|---|---|
| SC-04 | Any MCP-capable agent (Claude, others) can search, read and propose changes to notes without custom code on the agent side. | Claude Code and one other MCP client complete the same task set. |
| SC-05 | An agent can get the context it needs for a question within a token budget, not the whole vault. | For 10 benchmark questions, the agent finds the right notes within a set token budget. |
| SC-06 | Agents follow the same rules as people: no back door that skips permissions, history or review. | Every agent write appears in history and respects the same access rules as a human write. |

## 3. Nothing changes without a person's authorization

| ID | Criterion | How we check it |
|---|---|---|
| SC-07 | Every change records who made it (person or named agent), when, and why. | Pick any line in any note; its history answers all three. |
| SC-08 | An AI's changes arrive as a proposal, never directly in the vault. A person sees what it changes, then approves or rejects it; only approval brings it in (D-006). | An agent with full write access cannot change the main vault without a person's approval. |
| SC-09 | Reviewing proposals is fast enough that people keep doing it. | A reviewer clears 10 typical proposals in under 5 minutes, without git knowledge. |
| SC-10 | Two editors (human or AI) working at once never silently lose each other's work. | A concurrent-edit test ends with both edits kept or an explicit conflict shown. |

## 4. You can always leave

| ID | Criterion | How we check it |
|---|---|---|
| SC-11 | The vault is plain markdown files in a standard git repository, readable with no Commonplace software. Obsidian compatibility is welcome but not required (D-005). | Clone the backup and open it in VS Code or Obsidian: notes and links are readable. |
| SC-12 | The container holds the master copy; GitHub or Azure DevOps hold a backup. The full vault, history included, can be restored from the backup alone (D-007). | Delete the container and its data, restore from the remote, lose nothing. |

## 5. Secure enough for work, simple enough for one person

| ID | Criterion | How we check it |
|---|---|---|
| SC-13 | The same software serves one person and a team at work (D-004). | One install runs as a personal vault and as a team vault, by configuration only. |
| SC-14 | Sign-in uses an identity provider the owner chooses: Entra ID, Google or another standard one. None is required (D-004). | Two different providers work; a disabled account loses access at once. |
| SC-15 | Access can be limited per area of the vault, and the same limits apply to agents. | An agent scoped to one area cannot read or propose changes outside it. |
| SC-16 | Nothing is reachable from the internet unless the owner explicitly chooses it. | A port scan from outside finds nothing by default. |

## 6. Cheap to run, easy to rebuild

| ID | Criterion | How we check it |
|---|---|---|
| SC-17 | Runs as a container (or a small compose set) on modest hardware, such as the Mac mini; a fresh install takes under 30 minutes by following the docs; 10,000 notes search and load in under 1 second. | Idle resources within budget; someone other than the builder installs it; a 10,000-note test vault. |

## 7. Bridge to traditional documents (exploratory)

| ID | Criterion | How we check it |
|---|---|---|
| SC-18 | **Reference documents.** A Word, PDF or PowerPoint file can be the master for a markdown note, and the vault keeps the link between them (D-008). | Update the reference file; the vault shows the note is out of date. |
| SC-19 | **Output documents.** A note can produce a Word or PDF output on demand. The output is never edited as a master (D-008). | Generate an output from a note; it matches the note. |
| SC-20 | **Attachments and embeds.** Images, video and drawings (e.g. draw.io, Excalidraw) show inline in a page and travel with the vault in backup and restore (D-008). | Restore a vault with embeds; every embed still shows. |

## Open questions

1. **Can anyone write to the backup remote?** Under D-007 the remote is a
   copy. An edit made directly on GitHub (as your answers were) would then
   conflict with the master. Recommendation: the remote is read-only by
   convention, and anything that lands there anyway comes in as a proposal.
2. **Do people's edits also need approval?** D-006 covers AI edits.
   Recommendation: people with edit rights change the vault directly; an
   area can require review for everyone, e.g. policies.
3. **Out of scope unless you say otherwise:** mobile and offline editing,
   real-time co-editing (Google Docs style).
