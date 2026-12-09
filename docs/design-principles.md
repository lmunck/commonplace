# Design principles

*Agreed 2026-12-09 (D-013). Derived from the agreed success criteria.*

A principle is a rule for choosing between design options. It does not pick a
technology. When two options both meet the criteria, the principles decide.
Each principle names the criteria (SC) and decisions (D) it serves.

```mermaid
flowchart TB
  subgraph Core["Fixed core"]
    P1[P1 Plain files, plain git]
    P2[P2 One source, two readers]
    P3[P3 People authorize, AIs propose]
    P3a[P3a History is permanent]
  end
  subgraph Experience
    P4[P4 Git is plumbing, not UI]
    P5[P5 Same rules for every actor]
    P8[P8 Use-agnostic library]
  end
  subgraph Edges["Pluggable edges"]
    P6[P6 Pluggable at the edges]
    P7[P7 The container is home]
  end
  P9[P9 Adopt before build] -.-> Core & Experience & Edges
  P10[P10 Private by default] -.-> Core & Experience & Edges
```

## The principles

**P1. Plain files, plain git.** The vault's format is its contract: markdown
files with readable links, in an ordinary git repository. Nothing the vault
needs to make sense may live only in a database, an index or a plugin's
private store. Indexes and caches are allowed, but they must be rebuildable
from the files. *Serves SC-03, SC-11, SC-12, SC-20.*

**P2. One source, two readers.** People and AIs read the same files. There is
no AI-only summary or shadow copy that a person cannot see and edit. Anything
that helps an AI find context (search, link graph, summaries) is itself
visible, or derived from what is. *Serves SC-03, SC-04, SC-05.*

**P3. People authorize, AIs propose.** Every AI change is a proposal on its
own branch. The main vault changes only by a person's action: their own edit
or their approval of a proposal. No setting, role or shortcut lets an agent
skip this. *Serves SC-06, SC-08, D-006.*

**P4. Git is plumbing, not UI.** People never need to know words like
branch, commit or merge. A proposal is shown as suggested changes to a page,
history as "who changed what, when". Review must be quick enough to keep up
with the agents. *Serves SC-01, SC-09, D-005.*

**P3a. History is permanent.** Every edit, direct or approved, by a person
or an agent, lands in version history. No path saves a change outside it,
and history is never rewritten. *Serves SC-07, D-012.*

**P5. Same rules for every actor.** People and agents each have an identity,
the same per-area permissions and the same entry in history. An agent is a
named actor, never "the system". *Serves SC-06, SC-07, SC-15.*

**P6. Fixed core, pluggable edges.** The core is notes, links, history and
review. Everything that varies between users is a replaceable edge: sign-in
provider, backup remote, document converters, embeds and viewers. The core
never depends on any one edge. *Serves SC-13, SC-14, SC-18 to SC-20, D-004,
D-008.*

**P7. The container is home; remotes are copies.** The vault in the
container is the master. Backup flows one way, out. Restore from a remote is
a tested path, not a hope. *Serves SC-12, SC-17, D-007.*

**P8. A library, not an application.** The software knows nothing about what
a vault is used for. Structure comes from folders, links and metadata that
the users choose, so the same vault serves a project, a process manual or
policies. *Serves SC-13, D-010.*

**P9. Adopt before build.** For every part of the design, first ask which
established tool already does it. Build only what nothing adequate covers,
and say why in a decision. *Serves SC-00, D-009.*

**P10. Private by default.** A fresh install exposes nothing and sends
nothing anywhere. Every opening (remote backup, public access, outside AI
service) is a choice the owner makes. *Serves SC-16.*

## Tensions to watch

| Tension | Between | Why it matters |
|---|---|---|
| Review load | P3 and P4 | Many agents making many small proposals can bury the reviewer. Batching and clear diffs are a design problem, not a detail. |
| Plain files vs. rich features | P1 and P6 | Embeds, reference links and permissions all want metadata. It must live in the files, readable, or P1 breaks. |
| Per-area access vs. git | P5 and P1 | Git shares a whole repository. Hiding an area from a reader is hard if everyone gets the same files. This may shape the design more than anything else. |
