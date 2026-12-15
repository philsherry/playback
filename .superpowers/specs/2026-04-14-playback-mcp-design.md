# playback-mcp design

**Date:** 2026-04-14  
**Status:** Draft  
**Author:** Phil Sherry

---

## Overview

`playback-mcp` is a Model Context Protocol server for the Playback project. It lets AI assistants (Claude Code, Cursor, and others) understand, validate, and draft Playback tapes without the user having to run CLI commands manually.

It is the third binary in the Playback monorepo, alongside:

- `playback` — the pipeline CLI
- `playback-tui` — the Go timing editor
- `playback-mcp` — the MCP server (this document)

The server is **entirely opt-in**. Users who want it register it in their MCP client config; everyone else is unaffected. Nobody accidentally uses an MCP server — you have to explicitly register it.

---

## Goals

- Let AI assistants validate, inspect, and draft Playback tapes as first-class operations.
- Expose the tape schema as a resource so an AI can write valid YAML without trial and error.
- Keep the tool surface small and fast — no heavy subprocesses by default.
- Ship in the same npm package as the CLI, as a separate opt-in binary.

## Non-goals

- Replacing the `playback-runner` agent (that remains a conversational guide; this is an action surface).
- Forcing MCP on any user.
- Hosting infrastructure — local-first; hosted variant is a future consideration.
- Running the full pipeline by default — `run_tape` is capability-gated.

---

## Distribution

`playback-mcp` ships as part of the existing npm package with its own entry point in `tsup.config.ts`. It produces a third binary alongside `playback`.

The server imports directly from `src/` — the same parser, schema, timeline, voices, and config modules used by the pipeline CLI. No duplication.

### Registration (Claude Code)

```json
{
  "mcpServers": {
    "playback": {
      "command": "playback-mcp",
      "args": ["/path/to/your/project"]
    }
  }
}
```

The project root is passed as a CLI argument at startup. The server is scoped to that root and does not traverse outside it.

### Transport

- **Local:** stdio (standard for local MCP servers, no networking required)
- **Hosted (future):** SSE (Server-Sent Events) — the MCP SDK supports both from the same codebase with a flag

---

## Tools

### Inspection tools (read-only, no side effects)

| Tool | Description |
|---|---|
| `validate_tape` | Parses and validates `tape.yaml` + `meta.yaml` for a given directory. Returns structured errors or a success summary. |
| `describe_tape` | Returns the parsed tape as structured JSON — steps, voices, timing estimates, total duration. |
| `get_timing_report` | Returns the timing audit table (overlap detection) as structured data, not raw text. |
| `list_voices` | Returns the merged voice catalogue (XDG + project-local) with model availability status. |
| `list_tapes` | Scans `tapesDir` and returns all discovered tapes with their metadata. |

### Write actions (fast, no heavy subprocesses)

| Tool | Description |
|---|---|
| `scaffold_tape` | Generates `tape.yaml`, `meta.yaml`, and `PROMPT.md` in a new directory from a description. Output is validated against the schema before writing. |
| `apply_nudge` | Writes timing adjustments back to `tape.yaml` — the same operation the TUI's `h`/`l` nudge + `s` save performs, but callable programmatically. |

### Capability-gated tools

| Tool | Description | Gate |
|---|---|---|
| `run_tape` | Triggers the full pipeline for a tape directory. Streams progress as MCP log messages. | `"enablePipelineRun": true` in server config |

The gate is explicit — the user must opt in to pipeline execution. This keeps the default server safe and low-cost.

---

## Resources

Resources are static or dynamic content an AI client can read without calling a tool. They are cheaper than tools (no execution overhead) and useful for grounding the AI in the project's structure before any conversation begins.

| Resource URI | Description |
|---|---|
| `playback://schema/tape` | Tape schema as JSON Schema (converted from the Valibot definition). Lets an AI validate its own tape drafts before calling `scaffold_tape`. |
| `playback://schema/meta` | Same for `meta.yaml`. |
| `playback://voices` | Merged voice catalogue (same data as `list_voices` but as a resource, loaded once at session start). |
| `playback://tapes` | Index of all discovered tapes in the project — titles, episodes, output paths. |
| `playback://output/{tape}` | Manifest JSON for a rendered tape — poster path, caption files, audio tracks. Useful for post-production queries. |

The schema resources are the highest-value entry: an AI assistant reads `playback://schema/tape` at session start and can write valid tape YAML from that point on, without needing to call `validate_tape` to check its work.

---

## Error handling

MCP has a defined error response format. Every tool returns either a success result or a structured error with a code and message.

The server maps Playback's existing error types directly to MCP error responses:

| Playback error | MCP mapping |
|---|---|
| `ParseError` | `INVALID_PARAMS` with Valibot issue details |
| `WorkspaceError` | `INVALID_PARAMS` with path details |
| `VhsError` | `INTERNAL_ERROR` (only relevant when `run_tape` is enabled) |
| `PiperError` | `INTERNAL_ERROR` (only relevant when `run_tape` is enabled) |
| `FfmpegError` | `INTERNAL_ERROR` (only relevant when `run_tape` is enabled) |

No new error hierarchy is needed — the existing types map cleanly.

---

## Long-running tools

`run_tape` (when enabled) can take minutes. The server:

1. Returns an immediate acknowledgement
2. Streams progress as MCP log messages
3. Kills the subprocess cleanly if the client disconnects

---

## Security

- **No auth** for local stdio transport — the OS process model handles isolation.
- **Project root scoping** — the server operates only within the directory passed at startup.
- **Hosted variant** would require auth, but that is out of scope for this design.

---

## Source layout (proposed)

```text
src/
└── mcp/
    ├── index.ts          # Entry point — starts the MCP server
    ├── server.ts         # Server setup, transport selection, tool/resource registration
    ├── tools/
    │   ├── validate.ts   # validate_tape
    │   ├── describe.ts   # describe_tape
    │   ├── timing.ts     # get_timing_report
    │   ├── voices.ts     # list_voices
    │   ├── tapes.ts      # list_tapes
    │   ├── scaffold.ts   # scaffold_tape
    │   ├── nudge.ts      # apply_nudge
    │   └── run.ts        # run_tape (capability-gated)
    └── resources/
        ├── schema.ts     # playback://schema/tape and playback://schema/meta
        ├── voices.ts     # playback://voices
        ├── tapes.ts      # playback://tapes
        └── output.ts     # playback://output/{tape}
```

Each tool and resource module exports a single registration function. `server.ts` composes them.

---

## Relationship to playback-runner agent

The `playback-runner` agent (installed via `playback init-agent`) is a **conversational guide** — it reads docs and answers questions about how Playback works.

`playback-mcp` is an **action surface** — it lets AI assistants operate the pipeline directly.

They are complementary. A user might have both registered: the agent for guidance, the MCP server for execution. Neither replaces the other.

---

## Open questions

- **Schema serialisation:** Valibot schemas do not natively emit JSON Schema. A conversion step is needed for the `playback://schema/*` resources. The `@valibot/to-json-schema` package is the natural choice — needs evaluation.
- **Hosted transport:** SSE transport for a hosted variant is architecturally straightforward but needs auth design. Deferred.
- **`init-agent` integration:** Should `playback init-agent` also register the MCP server in the user's Claude Code config? Probably opt-in with a `--mcp` flag. Not in scope for the first version.
