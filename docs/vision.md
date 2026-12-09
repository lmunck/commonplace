# Vision

*Captured 2026-12-09 from the owner's description. Not a design.*

## The idea

A **knowledge vault in a Docker container** that both people and AIs can
manage: a bridge between traditional human document management and the new
world of AI context management.

The shape the owner has in mind, borrowed from Obsidian:

- Notes are **linked markdown files**, with editing and rendering on top.
- **Git** underneath as version control.
- A **web UI** for editing.
- **MCP** for external access, so AI agents can read and write the vault.
- **Integration** to back up or mirror to GitHub or Azure DevOps.
- **Entra ID** for authentication.

```mermaid
flowchart LR
  P[People<br/>web UI] --> V
  A[AI agents<br/>MCP] --> V
  V[(Vault<br/>linked markdown<br/>+ git history)] --> R[GitHub /<br/>Azure DevOps]
  E[Entra ID] -. who you are .-> V
```

## The problem it solves

Human documents (wikis, SharePoint, Word files) are written for people to read
and are hard for an AI to use as reliable context. AI context (prompt files,
`CLAUDE.md`, agent memory) is written for machines, scattered across tools and
rarely reviewed by people. Neither side can see or trust what the other
changed. The vault is one place both work in, with one history that says who
changed what and why.

## What it is not (yet)

There is no chosen stack, no data model and no hosting decision. Those come
after the success criteria (`success-criteria.md`) are agreed and turned into
design principles.
