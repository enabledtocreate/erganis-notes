# Erganis Notes (`erganis-notes`)

> **GitHub:** `erganis-notes` · **Role:** Shared **Notes** domain — constructable documents, annotations, dialogue, bibliography — loaded by Core and consumed by **Studio**, **Client**, and **Lyceum**.

## Dependency graph

```text
Core (auth, RBAC, FileStore, envelope, search index, audit)
  └─ erganis-notes (module + contracts + optional packages)
        ├─ Studio / Client apps
        └─ Lyceum web
```

**Not** `Core → UI → Notes`. [`erganis-ui`](../ui/docs/UI-ARCHITECTURE.md) supplies render widgets; Notes owns domain data and operations.

## Layout

```
notes/
├── contracts/              # Notes-owned schemas (attach targets, kinds, Public ID types)
├── docs/                   # Architecture + implementation plan
├── modules/notes/          # Core-loaded module (handlers, migrations — future)
└── packages/typescript/    # @erganis/notes-contracts (types aligned with contracts)
```

## Status

**Documentation and repo scaffold only** — implementation not started. Core **audit** (operation log, C9) and **search** indexing cover platform-wide concerns; Notes will use those when built.

## Docs

| Document | Purpose |
|----------|---------|
| [NOTES-ARCHITECTURE.md](docs/NOTES-ARCHITECTURE.md) | Entity model, permissions, module boundaries |
| [NOTES-IMPLEMENTATION-PLAN.md](docs/NOTES-IMPLEMENTATION-PLAN.md) | Phased delivery (N0–N3) |

## Related

- [Product plan §11 Notes](../docs/erganis-product-plan.md#notes-erganis-notes)
- [Studio S-N1](../studio/docs/STUDIO-IMPLEMENTATION-PLAN.md#s-n1--notes)
- [SUBMODULES.md](../docs/SUBMODULES.md)
