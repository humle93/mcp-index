# AGENTS.md — mcp-index

A curated, machine-readable index of Model Context Protocol (MCP) servers, clients,
frameworks and tools. Public repo, MIT-licensed, with CI.

## Source of truth

- **[`data/servers.json`](data/servers.json) is the only place to add or edit an entry.**
  `README.md`, `INDEX.md` and the category tables are *generated* from that file — never
  hand-edit the generated tables, the next generation run will overwrite manual changes
  and the inconsistency will look like a bug.
- Each entry must match [`schema/index.schema.json`](schema/index.schema.json). Validate
  before committing.
- Read [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full entry format and review process —
  this file does not duplicate it, only adds agent-specific notes.

## Rules

1. Do not invent an entry's `repo`, `install` command or `tags` — verify against the
   project's actual repository before adding it. A wrong `install` command is worse than a
   missing one.
2. Keep `official` accurate: only mark an entry `official` when it is maintained by the
   protocol authors or the vendor of the service it wraps, not by a third party.
3. Run whatever generation script lives in `scripts/` after editing `data/servers.json`, so
   `README.md`/`INDEX.md` and the entry counts in badges stay in sync — do not commit a
   JSON change without regenerating the docs.
4. CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) validates the schema and
   checks for drift between the JSON and the generated docs — fix failures there before
   merging, don't bypass them.
5. English throughout — this is a public, international reference, unlike the user's other
   (Danish) project repos.
