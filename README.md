# Archibase Cursor plugin

Connect Cursor to the Archibase models you can already open. The agent can list projects and read schemas, lineage, and migrations. It cannot edit them.

## Connect

The plugin points at `https://app.archibase.app/api/mcp` with no token. After you install it, click **Connect** and sign in with the same Archibase account you use in the app.

## What the agent can read

- `list_projects` — models you can open, with role and version
- `search`, `get`, `traverse`, `impact` — objects in one model
- `explain` — the printed mapping on a migration project

`conceptual`, `logical`, and `physical` are stages of a data model. `migration`, `lineage`, and `diagram` are project types.

## Install locally

In Cursor, open Customize and install this folder as a local plugin. Then Connect Archibase.

## Marketplace

This repo has to be public before it can be listed. Submit the repository URL at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish). Cursor reviews it before it appears in the marketplace.
