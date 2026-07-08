# Erganis Notes — Contracts

Notes-owned JSON Schema and OpenAPI fragments. Platform-wide rules (envelope, manifest, Public IDs) remain in **`core/contracts/`**.

## Planned contents

| Schema | Purpose |
|--------|---------|
| `attach-target.schema.json` | Registered target types (`client`, `product`, `presentationItem`, `lyceumLesson`, …) |
| `note-kind-capabilities.schema.json` | Capability pack definition for constructable document types |
| `note-entity.schema.json` | Note, Annotation, Dialogue, Reference shapes |
| `connection.schema.json` | Connection row + ACL inherit/override |

Types publish to `@erganis/notes-contracts` in `packages/typescript/`.

## Dependency

Consumes `@erganis/platform` and Core Public ID conventions — does not duplicate envelope or manifest base schemas.
