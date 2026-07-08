# erganis.notes — Core module package

**Status:** Stub — implementation starts at phase **N1** ([plan](../../docs/NOTES-IMPLEMENTATION-PLAN.md)).

Future contents:

```
modules/notes/
├── erganis.module.json
├── migrations/
├── src/
│   ├── index.ts          # step handlers
│   └── ...
└── package.json
```

Core loads this package when enabled for an org. Studio and Lyceum apps render Surfaces; they do not embed Notes SQL.

**Module dependency example (Business):**

```json
"dependencies": {
  "modules": ["erganis.notes"]
}
```
