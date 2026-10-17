---
name: archibase
description: >-
  Read the user's Archibase models, schemas, lineage, and migrations.
  Use when they ask about Archibase, a saved model, tables, columns,
  mappings, or what depends on an object.
---

# Archibase

Use the `archibase` MCP server. It is read-only. Do not invent writes, diffs, or saves.

If a call is unauthorized, ask the user to Connect Archibase and sign in. Do not ask for a pasted token.

## Projects

Call `list_projects` before guessing a model. Use the returned `id` as `modelId`.

`phase` is doing two jobs until `projectType` is present:

- `conceptual`, `logical`, and `physical` are stages of a data model.
- `migration`, `lineage`, and `diagram` are project types and have no stage.

When `projectType` is present, use it. `phase` is then null for migration, lineage, and diagram.

Mappings live on a migration project. Call `explain` with that model's id. Derivation edges live on a lineage project.

## Inside a model

- `search` finds objects by name, id, or qualified name. Pass `modelId` and `query`.
- `get` loads objects by id and the relationships that touch them.
- `traverse` walks from one object. `direction` is `out`, `in`, or `both`. `depth` defaults to 1.
- `impact` lists what depends on one object.
- `explain` prints the mapping and its transforms.

Pass ids from tool results. Names are labels. A hidden model and a missing model both come back as not found.
