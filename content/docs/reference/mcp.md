---
title: MCP server
description: The Parlance MCP server — eighteen tools that let LLM agents search, read lore, pull focused graph/constraint bundles, validate character state and reveal gates, stage notes, and create, update and rename entities with every write validated before it lands.
---

# MCP server

`@parlance/mcp` exposes a Parlance project to LLM agents over the
[Model Context Protocol](https://modelcontextprotocol.io) — a stdio process, no
web server, no accounts. Agents write through the **same storage path as the
editor**: canonically serialized JSON, with locked writes to the shared
registry files. Every write is validated before anything touches disk. A write
that would give the entity a schema error is refused and nothing is written;
reference and other cross-entity issues are reported with the result, as the
editor reports them, but don't block the write.

## Get the server

The MCP server **ships inside the desktop app** — there is nothing else to
install, and no separate Node.js: it runs on the app's own runtime. (It is not
published to npm.)

With a project open, choose **Help ▸ Connect an AI Agent…**. The dialog shows the
configuration for *this* install and *this* project, ready to paste, with buttons
that copy it:

- **Copy JSON Config** — an `mcpServers` entry, the JSON most MCP clients read.
  Paste it into your client's MCP configuration.
- **Copy for Other Clients** — the command, arguments and environment as
  separate fields, for clients that configure a stdio server field by field.
- **Copy Claude Code Command** — the same server as one `claude mcp add` command,
  for registering it from a terminal with Claude Code.

If no project is open, the dialog still works, and says that `PARLANCE_ROOT` is a
placeholder for you to fill in.

## Setup

Any MCP client that can launch a stdio server can run it. The config the dialog
gives you has this shape — the app's own executable run as Node
(`ELECTRON_RUN_AS_NODE=1`), with the bundled server as its argument:

```json
{
  "mcpServers": {
    "parlance": {
      "command": "/Applications/Parlance.app/Contents/MacOS/Parlance",
      "args": ["/Applications/Parlance.app/Contents/Resources/mcp/parlance-mcp.mjs"],
      "env": {
        "ELECTRON_RUN_AS_NODE": "1",
        "PARLANCE_ROOT": "/path/to/your/project"
      }
    }
  }
}
```

Clients that read an `mcpServers` block take this entry as-is. For a client you
configure through a form, use the same three fields: **command** is the
executable, **args** is the path to `parlance-mcp.mjs`, and **env** sets
`ELECTRON_RUN_AS_NODE=1` and `PARLANCE_ROOT`. Where your client keeps that
configuration is up to the client; check its own documentation.

For example, Claude Code registers the same server from a terminal:

```bash
claude mcp add \
  --env ELECTRON_RUN_AS_NODE=1 --env PARLANCE_ROOT=/path/to/your/project \
  parlance -- /Applications/Parlance.app/Contents/MacOS/Parlance \
  /Applications/Parlance.app/Contents/Resources/mcp/parlance-mcp.mjs
```

On Windows the command is `Parlance.exe` and the server is under its
`resources\mcp\` folder; on Linux, `/opt/Parlance/parlance-desktop` and
`/opt/Parlance/resources/mcp/` for the `.deb`. Copy the paths from the dialog
rather than typing them: they are exact for your install. If you run the
AppImage, the command is the `.AppImage` file itself and the server is copied to
Parlance's settings folder, because the AppImage's own files only exist while it
is running. The paths point into the app, so after moving or reinstalling
Parlance, copy the config again.

The paths are specific to one machine, so a config file with them is a poor fit
for committing to a shared repository; each writer takes theirs from their own
dialog.

`PARLANCE_ROOT` is the project root: the directory that holds `data/` or
`parlance.config.json` ([root resolution](/docs/reference/config/)). Without it
the server uses the directory it was started in. The root is read once, when the
server starts.

## Tools

| Tool | What it does |
|---|---|
| `list_entities` | List entities of a type (`skills`, `variables`, `factions`, `characters`, `dialogues`, `quests`, `locations`, `endings`, `codex`, `items`, `portraits`, `cutscenes`, `routes`, `snapshots`), sorted by `id`; pass `limit` (1–1000, default 100 when paging) and `offset` to paginate with `total`, `returned`, `truncated`, and `next_offset` |
| `get_entity` | Full JSON for one entity by `type` + `id` |
| `entity_exists` | Existence check — decide create vs. update before writing |
| `generate_id` | Convert a human-readable name to a canonical id per the naming standards (with optional collision checking) |
| `validate_project` | Run the full validator, return every issue |
| `create_entity` | Write a new entity (`id` generated from `name` if omitted); refused if the entity fails its schema; supports `dry_run` |
| `update_entity` | Shallow merge patch on an existing entity (each top-level field in the patch replaces that field); refused if the result fails its schema, or if `base_hash` is stale; supports `dry_run` |
| `rename_entity` | Change an entity's id and rewrite every reference to it, as the editor's **Rename id** does. A quest stage or outcome is renamed within its quest with type `questStages` / `questOutcomes` and id `<quest>/<stage>`. `dry_run` returns the plan and a `plan_hash`; applying with that hash is refused if the project changed in between |
| `list_custom_types` | The project's [custom types](/docs/editor-guide/#custom-types--the-grid): fields, storage and row counts |
| `get_custom_rows` | A custom type's rows, each with the hash needed to change it; pass `ids` or page with `offset` / `limit` (default 200, max 2000) |
| `save_custom_rows` | Create, replace or delete custom rows in one write — all land or none do. A row changed on disk since it was read, or a row that fails its type's fields, refuses the whole batch; supports `dry_run` |
| `declare_custom_type` | Declare, redefine or delete a custom type, checked as the editor's Fields panel checks it; renaming a field rewrites every row |
| `search_project` | Case-insensitive search across entity ids, names, descriptions, prose, custom rows, and `lore/*.md` (`query`, `types`, `limit` default 25 / max 100, `offset`), or list inbound `references_to` an id; reports `truncated` and `next_offset` |
| `read_lore` | Strictly read-only access to `lore/*.md`: list file outlines when `file` is omitted (`summary_only`, `max_heading_level`), inspect headings with `outline_only`, or page a file or heading section via `anchor`, `max_chars` (default 8000, max 100000), and `offset` (`truncated`, `total_chars`, `remaining_chars`, `next_offset`) |
| `get_context_bundle` | Pull anchor entities (`characters`, `quests`, `dialogues`, `custom`, etc.), 0–2 hop graph neighbors (`max_related` default 25, `related_offset`), lore excerpts (`include_lore`, `max_lore_chars` default 4000), `lore_backlinks`, and optional constraint readiness (`system`, `active_constraints`, `capability_ids`); discloses any capped collection in `meta.truncated_collections` and `meta.omitted` (`total_related`, `offset`, `returned_related`, `remaining_after`, `next_offset`, `omitted_ids`) |
| `validate_character_state` | Check a character's `rules.systems` constraints, capability compatibility, blocked triggers, `stateTrack` level transitions, and quest continuity (`character_id`, optional `system`, `capability_id`, `proposed_state_level`, `scene_conditions`, `world_flags`); sets `isError: true` on `valid: false` |
| `check_reveal_gates` | Verify quest stage `reveal_gate` rules (`must_show`, `must_withhold`, `entry_flags`, `exit_flags`) against `active_flags` and `referenced_entities_or_topics` (`quest_id`, optional `stage_id`); sets `isError: true` on `valid: false` |
| `stage_note_to_draft_prep` | Normalize raw notes or a read-only `source_note_path` into Markdown confined strictly under `staging/` (`target_staging_subdir`, `output_filename`), without touching `lore/` or `data/`, and optionally propose draft entities (`propose_entities`) |

Five behaviors govern safety, pagination, and speed:

- **Lossless pagination & explicit capping.** `list_entities`, `get_custom_rows`,
  `search_project`, `read_lore` and `get_context_bundle` return explicit paging
  fields (`total`, `truncated`, `next_offset`, `remaining_chars`, or `meta.omitted`)
  whenever results exceed a page, so an agent never treats a capped slice as
  complete.
- **Stat-validated caching.** Read-heavy tools reuse mtime-validated caches for
  parsed project data, `lore/*.md` documents, and the reference index, and load
  only the needed collections on scoped `search_project` and
  `get_context_bundle` calls.
- **`dry_run`** on `create_entity`, `update_entity`, `save_custom_rows` and
  `rename_entity` reports what *would* happen — including validation results —
  without touching disk.
- **Schema errors are refused; cross-entity issues are reported.** `create_entity`, `update_entity` and
  `save_custom_rows` validate the result in memory first. If what is being
  written has a `SCHEMA` error of its own, the tool returns `written: false`
  with the issues and nothing on disk changes; staging writes through
  `stage_note_to_draft_prep` are confined strictly under `staging/`. Other issues, such as a `REF` to
  an id that doesn't exist yet, don't block the write.
- **Every result carries the project's issues.** After a write the tools re-run
  the project validator and return the issues, so the agent sees the
  consequences of its edit in the same turn and can fix its own `REF` errors.

## A typical agent loop

Batch-importing entities from an outline (or a Notion database, a spreadsheet,
anywhere):

1. `generate_id` for each name, with collision checking on.
2. `entity_exists` → decide create vs. update.
3. `create_entity` / `update_entity` with the mapped fields, `dry_run` first if
   the mapping is new.
4. One final `validate_project` to confirm a clean state.

Because everything lands as [canonical JSON in git](/docs/concepts/git-native/),
the agent's whole session is one reviewable diff — you read what it did in a
pull request, comment, and revert cleanly if the tone is off. Combined with
in-editor [AI drafting](/docs/integrations/#ai-drafting), this is Parlance's
answer to AI-assisted writing: agents propose through validated channels,
humans keep the merge button.
