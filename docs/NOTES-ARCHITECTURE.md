# Erganis Notes — Architecture

> **Repo:** `erganis-notes` · **Module id:** `erganis.notes` · **Product plan:** [§11 Notes](../../../docs/erganis-product-plan.md)

**Notes** is a **shared domain module** (like Agora’s org module pattern): one repo, multiple products enable it via Core’s module loader. Studio and Lyceum are different apps with different context; both consume the same Notes contracts and handlers.

---

## 1. Position in the platform

| Layer | Owns |
|-------|------|
| **Core** | Identity, RBAC, FileStore bytes, operation envelope, **operation audit log** (C9), **search index adapter** (C9), module loader |
| **erganis-notes** | Note kinds, connections, annotations, dialogue, bibliography, attachment metadata |
| **erganis-ui** | Editors, annotation overlays, dialogue UI — no domain tables |
| **Documents** (`studio/modules/documents/`) | Formal file vault (certs, signed PDFs) — **separate module** |
| **Business** (`studio/modules/business/`) | Client CRM records — **requires Notes** enabled |

```text
Core → erganis-notes → Studio | Client | Lyceum
```

---

## 2. Notes ≠ Documents

| | **Notes** | **Documents** |
|---|-----------|----------------|
| Artifact | Structured, constructable content | Formal **files** in vault |
| Examples | Meeting doc, research + citations, client dialogue, study guide | Resale cert, signed proposal PDF |
| Attachments | Inline via FileStore + Notes metadata; link to Documents when formal | Upload, version, client read-only vault |
| Promote path | Export → create Documents record + Public ID link (optional) | — |

A **file manager** UX in Studio may aggregate vault + note attachments; it is shell UI, not a reason to merge modules.

---

## 3. Entity model

All entities live in the Notes module schema (`notes.*`). Soft coupling to other modules uses **Public IDs** only — no cross-schema foreign keys.

| Entity | Purpose | Typical size |
|--------|---------|--------------|
| **Note** | Constructable document (kind-driven blocks/sections) | Full page |
| **Annotation** | Quick markup on a target; single author; optional reactions | One-liner to short paragraph |
| **Dialogue** | Multi-party thread on a target; images/attachments allowed | Thread of messages |
| **Reference** | Bibliography entry (Notes-owned) | Citation metadata |
| **Connection** | Typed link `{ targetType, targetPublicId, inheritAcl, overrides? }` | Join row |

**Annotation vs dialogue (decided):**

- **Annotation** — fast, personal or small-team; usually no thread; optional reactions by permission.
- **Dialogue** — conversation from the start (client Q&A on a proposal line); richer content; participation rules on the anchor.

Start as **dialogue** when multi-party discussion is expected; do not grow annotations into threads.

**Broken links:** Accepted. Archive connections (soft delete) for audit; Core audit trail records who changed what.

---

## 4. Constructable documents (kinds)

Users and module designers build **document types** from **capabilities** — not unconstrained freeform by default.

### Capability packs (v1 building blocks)

| Capability | Description |
|------------|-------------|
| `richBody` | Sections/blocks (text, headings, lists) |
| `checklist` | Checkable items (sticky-style) |
| `media` | Inline images via FileStore |
| `attachments` | File refs with role-based size/type limits |
| `bibliography` | Cite `Reference` entities |
| `connections` | Attach to registered target types |
| `dialogue` | Thread messages on anchor |
| `annotations` | Short markup mode |
| `revisions` | Snapshot history (restore version N) |
| `visibility` | `internal` \| `shared` \| `client_writable` |
| `reactions` | Optional on annotations |

**v1:** Ship all components needed to **compose** kinds in Studio management UI. **v2:** Ship **undeletable default kinds** (Meeting, Client, Research, Sticky, Study guide, Freeform, Dialogue preset) built from those components.

Environmental Psychology = **Research** kind + template sections/tags — not a separate module.

---

## 5. Permissions & ACL

**ACL (Access Control List)** — the set of rules that defines *who* can *read/write/admin* a resource. Core RBAC provides roles; modules apply **authorization** at resource and connection level.

### Connection-level inheritance (decided)

Each **Connection** to a target (`product_…`, `presentationItem_…`, `client_…`, …):

1. **Default:** inherit ACL from the target’s existing permissions.
2. **Override:** allowed only when actor has sufficient clearance.
3. **Granularity:** document → section → block (full model documented; implement when Notes ships).

Permissions are **always configured before** client/staff use — set by users with admin rights (Studio management area).

### Attachment policy (decided)

Per-role limits in Studio management when a kind uses `attachments`:

- Max file size, allowed MIME types
- Example: client role capped smaller than designer

### Client portal (v1 when Notes ships)

- Read firm-shared content
- **Author** dialogue and annotations where kind allows `client_writable`
- **Private client drafts** — v1 scope when implementation starts

---

## 6. Cross-module communication

Modules talk via **Public IDs + contracts + envelope/events** — loose coupling, no shared tables.

| Partner | Integration |
|---------|-------------|
| **Business** | Notes attach to `client_` Public IDs; **Business requires Notes** enabled (hard module dependency) |
| **Communications** | Email stays in Communications; optional **notify designer by email** when client posts dialogue (event → Communications job) |
| **Presentations** | Dialogue on proposal items; workflow (Core C14) for approval **state** separate from **conversation** |
| **Documents** | Formal files; Notes links or promotes to `document_` IDs |
| **Lyceum** | Study guides, personal notes — same module, `scope: study \| personal` (schema TBD at N0) |

---

## 7. Module dependencies (manifest)

Modules may declare **required modules** in manifest (enforced at enable time):

```json
"dependencies": {
  "modules": ["erganis.notes"]
}
```

**Decided:** `erganis.business` **requires** `erganis.notes`. Disabling Notes disables Business (not the reverse). Other modules may optionally use Notes without requiring it.

---

## 8. Core services Notes will use (not reimplement)

| Core capability | Notes usage |
|-----------------|-------------|
| **Operation audit log** (C9) | Who executed envelope saves |
| **Search index** (C9) | Index note body, dialogue text, reference metadata via module registration |
| **FileStore** (C6) | Bytes for attachments and inline media |
| **Outbox / events** (C9) | `note.created`, `dialogue.message.added` → Communications email, etc. |

**Revisions** for reconstructing document history are Notes-owned (`notes.revisions`); distinct from Core operation audit.

---

## 9. Contracts layout

Follow Core consistency:

| Location | Content |
|----------|---------|
| `core/contracts/` | Platform envelope, manifest schema, Public ID rules |
| `notes/contracts/` | Attach target type registry, kind capability schema, Notes OpenAPI fragments |
| `@erganis/platform` | Shared orchestration types |
| `@erganis/notes-contracts` | Generated/ hand-maintained types from `notes/contracts/` |

---

## 10. Loader / deploy

Core scans `MODULES_ROOT` (default `studio/modules/`). The Notes module package lives at **`notes/modules/notes/`**.

**Deploy options (pick one at implementation):**

- Add `notes/modules` to module discovery paths (env `MODULE_EXTRA_PATHS`)
- Symlink `studio/modules/notes` → `notes/modules/notes`
- Monorepo dev: configure `MODULES_ROOT` parent that includes both trees

No loader change required for documentation phase.

---

## 11. Repo vs module

| Piece | Path |
|-------|------|
| **Git submodule** | `notes/` → `erganis-notes` |
| **Core-loaded module** | `notes/modules/notes/` |
| **Contracts** | `notes/contracts/` |
| **Shared types package** | `notes/packages/typescript/` |

Studio **S-N1** wires Studio/Client UI to Surfaces exposed by the module; Lyceum adds study-specific Surfaces and kinds using the same package.
