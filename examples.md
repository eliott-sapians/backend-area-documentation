# Examples

## Unified domain README (preferred)

Use a real domain README in your repo as the template (e.g. `convex/campaigns/README.md` or `packages/backend/convex/<domain>/README.md`).

Skeleton:

```markdown
# My domain

One-line ownership. Read [parent README](../README.md). Flows: [below](#flows).

## Index

- [Surfaces](#runtime-surfaces)
- [Flows](#flows)
- …

## Runtime surfaces

…

## Flows

### Covered code

- `…/queries.ts` …

### Flow A: …

```mermaid
sequenceDiagram
  …
```

Short note on anything non-obvious.

### Flow B: …

…
```

## Link style

Repo-relative paths: `[ledger](../ledger/README.md)`, `[crons](../crons.ts)`, anchor to flows: `[campaigns — flows](../campaigns/README.md#flows)`.
