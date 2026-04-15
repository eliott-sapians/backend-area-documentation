---
name: backend-area-documentation
description: Documents each backend area in a single README.md—orientation plus a ## Flows section (one subsection per path, Mermaid, links)—with judgment on detail level. Use when writing Convex/backend domain docs or root-level cross-domain maps.
---

# Backend area documentation

## Canonical shape: one `README.md`

**Gold standard:** A domain README with inventory up top (surfaces, tables, rules, failure), then a **`## Flows`** section with *one subsection per meaningful path* (Flow A, B, …), diagrams, covered files, side effects. In a Convex/backend monorepo, mirror patterns like `convex/<domain>/README.md`. **Do not** split flows into a second markdown file per domain; keep one `README.md`.

## Principles

1. **Simple first.** Short prose; prefer diagrams over repeating types and imports.
2. **Mermaid where it clarifies.** Overview or per-flow: `flowchart` for structure, `sequenceDiagram` when call order matters, `stateDiagram` for state machines—only where they earn their space.
3. **Code wins.** Update docs in the same change as behavior (unless the code is wrong).
4. **Index at the top.** Link to major `##` sections (including `Flows`) so the doc is scannable.
5. **References = repo links.** Bullet or inline links to other modules, `http.ts`, `crons.ts`, schema, parent READMEs.

## The right level of detail

A reader should answer **where to start debugging** and **what crosses a domain boundary** without reading every implementation file.

**Too precise:** Line-by-line replay of the code; every helper named; documenting renames with no behavior change; separate flows for tiny variants on the same path.

**Too loose:** Multiple entrypoints or cross-domain writes but no flows; silent on crons/webhooks/side effects; surprising rules (fail-closed, money, idempotency) only in code.

**About right:** A **small, named set of flows** you’d use in conversation. Each flow: **entry → main steps → data or external system**, plus a sentence or two for non-obvious rules. Link **files**, don’t paste them.

When unsure, prefer **shorter prose + more links + fewer, sharper diagrams**.

## System-wide

Cross-domain “how the backend hangs together” lives at the **backend root** (one file for the whole tree). Link from there into each area’s `README.md` (e.g. `campaigns/README.md#flows`)—not a separate flow file per folder.

## Examples

See [examples.md](examples.md).
