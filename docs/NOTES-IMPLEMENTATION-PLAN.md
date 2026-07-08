# Erganis Notes — Implementation Plan

> **Status:** Not started (documentation + repo scaffold only).  
> **Architecture:** [NOTES-ARCHITECTURE.md](./NOTES-ARCHITECTURE.md) · **Index:** [IMPLEMENTATION-PLANS](../../../docs/IMPLEMENTATION-PLANS.md)

**GitHub:** `erganis-notes` · **Path:** `notes/`

---

## Overview

| Phase | Name | Delivers | Depends on |
|-------|------|----------|------------|
| **N0** | Contracts + scaffold | `notes/contracts/`, Public ID prefixes, attach target registry, kind capability schema | Core C0–C16 |
| **N1** | Module kernel | `notes.*` schema, Note + Connection + Reference, envelope handlers, Surface load | N0, C2, C6, C7 |
| **N2** | Annotations + dialogue | Annotation entity, Dialogue threads, connection ACL inheritance | N1, Core RBAC |
| **N3** | Constructable kinds UI | Kind builder (capability packs), attachment policy admin, revisions | N2, erganis-ui, Studio S0 |

**v2 follow-on:** Undeletable default kinds (Meeting, Client, Research, Sticky, Study guide, Freeform); Lyceum study scope; Communications email notify on dialogue.

---

## N0 — Contracts + scaffold

- `notes/contracts/schemas/` — attach targets, note-kind capabilities, entity shapes
- `@erganis/notes-contracts` package stub in `packages/typescript/`
- Document Public ID prefixes: `note_`, `annotation_`, `dialogue_`, `reference_`
- Module manifest skeleton at `modules/notes/erganis.module.json` (stub only)

**No database migrations in N0.**

---

## N1 — Module kernel

| Unit | Purpose |
|------|---------|
| `notes.notes` | Core note rows (kind id, body JSON, scope, soft delete) |
| `notes.connections` | Target links + ACL inherit/override flags |
| `notes.references` | Bibliography entries |
| Step handlers | `save`, `load`, `archive` |
| Surface | `notes` — list/filter by connection |

Uses Core **search** registration and **audit** on envelope operations.

---

## N2 — Annotations + dialogue

| Unit | Purpose |
|------|---------|
| `notes.annotations` | Short markup on targets |
| `notes.dialogues` + `notes.dialogue_messages` | Threads, participants, attachments |
| Events | `dialogue.message.added` → outbox (Communications email notify) |
| Client portal | Read shared + author where `client_writable`; private drafts (v1) |

---

## N3 — Constructable kinds

| Unit | Purpose |
|------|---------|
| `notes.note_kinds` | Org-defined kinds = capability pack + optional `fieldsSchema` |
| Studio management | Kind builder UI; per-role attachment limits |
| Revisions | `notes.revisions` snapshots per kind capability |
| Promote to Documents | Envelope step + link `document_` Public ID |

**v1 goal:** All **components** to build kinds — not necessarily all preset kinds shipped (presets land v2 as undeletable defaults).

---

## Product consumers

| Product | Phases | Notes usage |
|---------|--------|-------------|
| **Studio / Client** | S-N1 (after N1+) | Meeting, client, research, presentation dialogue |
| **Lyceum** | L-Notes1 (TBD) | Study guides, personal notes — same module, different Surfaces |
| **Business** | S-Bus1 | Requires `erganis.notes` enabled |

---

## Test map (future)

| Area | Location |
|------|----------|
| Contracts validation | `notes/contracts/**/*.spec` |
| Module unit | `notes/modules/notes/**/*.spec.ts` |
| E2E | Core services test harness + enabled Notes module |

---

## Explicitly deferred

- OpenAPI SDK codegen for Notes (follow Core C15 reserved path)
- Block-level ACL UI (document-level + connection-level first)
- Real-time dialogue websockets (async envelope save first)
