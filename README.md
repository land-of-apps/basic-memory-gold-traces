# basic-memory gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Basic Memory: database init and project reconciliation run in an MCP lifespan that the cloud recreates per request](controls/basic-memory-startup-work-in-per-request-mcp-lifespan/)

Basic Memory is a local-first knowledge base that AI clients reach over MCP. Its database set-up and project reconciliation ran in the MCP server's 'lifespan', which is meant to run once per process. In the cloud deployment the MCP server is recreated per request, so all of that start-up work, including database migrations checks and syncing every project, ran on every call. PR 320 moves it to real start-up. **Performance, resiliency, SQL.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/basic-memory-startup-work-in-per-request-mcp-lifespan/diagrams/issue-flow.svg)](controls/basic-memory-startup-work-in-per-request-mcp-lifespan/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

Details: [controls/basic-memory-startup-work-in-per-request-mcp-lifespan/](controls/basic-memory-startup-work-in-per-request-mcp-lifespan/).
<!-- cover:end -->

AppMap gold trace review cases for basic-memory: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/basic-memory-startup-work-in-per-request-mcp-lifespan`](controls/basic-memory-startup-work-in-per-request-mcp-lifespan) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
