# Basic Memory: database init and project reconciliation run in an MCP lifespan that the cloud recreates per request

<!-- cover:start -->
## At a glance

Basic Memory is a local-first knowledge base that AI clients reach over MCP. Its database set-up and project reconciliation ran in the MCP server's 'lifespan', which is meant to run once per process. In the cloud deployment the MCP server is recreated per request, so all of that start-up work, including database migrations checks and syncing every project, ran on every call. PR 320 moves it to real start-up. **Performance, resiliency, SQL.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       basicmachines-co/basic-memory
    what it is     Local-first knowledge base exposed to LLM clients over MCP; a FastMCP
                   server plus a FastAPI app, SQLite via SQLAlchemy/Alembic, a file watcher
                   that syncs markdown into the database
    stack          Python, FastMCP, FastAPI, SQLAlchemy async, Alembic, SQLite
    BASE           324844a670d874410c634db520a68c09149045ea   parent of the fix
    HEAD           ea2e93d9265bfa366d2d3796f99f579ab2aed48c   "fix: rework lifecycle management to
                                                              optimize cloud deployment (#320)",
                                                              2025-09-28
    pull request   https://github.com/basicmachines-co/basic-memory/pull/320
    taxonomy       AI-Q14  startup work moved into the request path, a model load or schema
                           compile now runs on every call
    crawl record   files/crawl-record.json (agent: Claude_Code, kind: fixes, confidence: medium)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE.

## The defect, read from the code at BASE

`src/basic_memory/mcp/server.py`:

```python
@asynccontextmanager
async def app_lifespan(server: FastMCP) -> AsyncIterator[AppContext]:
    app_config = ConfigManager().config
    migration_manager = await initialize_app(app_config)
    try:
        yield AppContext(watch_task=None, migration_manager=migration_manager)
    finally:
        pass

mcp = FastMCP(name="Basic Memory", lifespan=app_lifespan)
```

`initialize_app` (`services/initialization.py`) opens or creates the database
(`db.get_or_create_db`, which runs Alembic migrations on first use) and then
`reconcile_projects_with_config`, which opens a session and synchronises every configured
project with the `project` table. That is process-start work: it is idempotent, it touches
the database several times, and it is only meaningful once.

It is placed in the FastMCP `lifespan`, on the assumption that a lifespan runs once per
process. The PR states that in the cloud deployment the MCP server instance is recycled
per request, so the lifespan, and all of `initialize_app`, runs on every MCP call. The
stdio transport, which most local users run, does not show this: one process, one
lifespan. That is why the shape is "startup work moved into the request path" and not
"slow startup": the work is the same, the boundary it was attached to is not the one that
runs once.

What is read from the code: the lifespan does the initialisation. What is read from the
PR and not verified here: that the hosting platform runs that lifespan per request.

## The fix

The MCP lifespan is deleted. `initialize_app(app_config)` moves into the FastAPI
`lifespan` in `api/app.py`, whose docstring on HEAD says "Not called in stdio mcp mode",
and `cli/commands/mcp.py` hoists its `threading`/`initialize_file_sync` imports to module
level (no behaviour change). Full diff of the two crawled files in `files/fix.diff`
(+7 −39 across three files upstream).

## Why nothing names it

There is no weakness entry for "correct work attached to the wrong lifecycle hook". The
code is right at every line. Only the cardinality is wrong, and cardinality is a property
of the runtime, not the text. A profiler on the hosted deployment would show
`initialize_app` hot, but nothing static knows how often a FastMCP lifespan fires under a
given host. In a recording it is `initialize_app → get_or_create_db → reconcile_projects`
appearing under every request instead of once before the first.

## Reproduction plan (not run)

The claim to reproduce is the cardinality, so the probe has to make the lifespan run more
than once, the way the platform does, without the platform.

1. `uv sync` (the project uses uv. Check `pyproject.toml` at BASE). A temporary
   `BASIC_MEMORY_HOME`/config with one project pointing at an empty directory. SQLite, no
   services.
2. Probe: construct the FastMCP server as the cloud does, per request: for N=3 iterations,
   open the server's lifespan (`async with mcp._mcp_server.lifespan(...)`, or drive the
   streamable-http ASGI app through `httpx.ASGITransport` with a fresh app object each
   time, whichever matches how the deployment recycles it), and issue one trivial MCP call
   (`list_tools`).
   BASE: `initialize_app` is entered N times. N × (`get_or_create_db`,
   `reconcile_projects_with_config`, the project `SELECT`/`UPDATE`s).
   HEAD: 0 times through the MCP server. Once through the FastAPI app's lifespan when the
   API app is started, on both stdio and HTTP.
3. Control: a stdio-style single lifespan with N calls inside it. Both sides then show
   `initialize_app` exactly once, so the difference is the boundary, not the work.
4. Record with `appmap-python` around the pytest probe. `appmap.yml` records
   `basic_memory`, SQLAlchemy shallow. Count `initialize_app` events per recording. That
   count is the finding.

Expected: BASE N, HEAD 0 (MCP side) and 1 (API side). Control 1 on both.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-Q14 crawl record, verbatim
    files/fix.diff            the fix, src/basic_memory/mcp/server.py and api/app.py only
