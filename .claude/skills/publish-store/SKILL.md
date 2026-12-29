---
name: publish-store
description: Use when the user asks to publish to the store, list an app in the deco store or registry, change how an app appears there, or asks why an app is missing from the store.
---

# Listing an app in the Studio store

The store is a file: Studio reads
[`registry.json`](https://github.com/decocms/mcps/blob/main/registry.json) from
the `main` branch of `decocms/mcps` and caches it for a few minutes. There is no
publish endpoint, API key or approval queue, and nothing to run in this repo.
Listing an app is a pull request there.

## Before

- The app answers at its public URL. The entry points at it, so list it only
  after the deploy works.
- A store install brings no secret of yours. Check the Studio token each call
  carries (`x-mesh-token`) with Studio; `@decocms/runtime` decodes it but does
  not verify the signature.

## Steps, in `decocms/mcps`

1. Create `<app>/app.json` and `<app>/README.md`. The code stays in its own repo;
   the folder only lists it. `ab-report/` is an example.
2. Run `bun run build:registry` and commit the regenerated `registry.json`.
   CI fails when it is stale (`bun run check:registry`).
3. Open the PR. After the merge the app shows up within minutes.

## `app.json`

| Field | What |
|---|---|
| `scopeName`, `name` | The id, `<scopeName>/<name>`. Must be unique; do not change it later |
| `friendlyName` | The title in the store |
| `description` | One or two sentences |
| `icon` | Image URL |
| `connection` | `{ "type": "HTTP", "url": "https://<app>/api/mcp" }` |
| `unlisted` | `true` keeps it out of `registry.json` |
| `metadata.categories` | The first one is used |
| `metadata.tags` | For search |
| `metadata.short_description` | One line, up to 160 characters |
| `metadata.mesh_description` | Longer text, also read by agents |

This repo's own `app.json` is not read by the store. When the name, description
or URL changes, change the entry in `decocms/mcps` too.
