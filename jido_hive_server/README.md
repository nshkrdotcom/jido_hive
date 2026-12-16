# JidoHiveServer

`jido_hive_server` is the authoritative room server for `jido_hive`.

If one rule should survive every refactor, it is this:

- the server owns room truth

Workers may execute elsewhere.
The headless operator client may reproduce operator flows without the TUI.
The Phoenix web UI may render those same flows without redefining them.
The worker runtime may execute assignments without the operator client.
The Switchyard TUI may render those flows interactively.
None of those surfaces define canonical room state.
The server does.

## Table of contents

- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Core responsibilities](#core-responsibilities)
- [Transport surfaces](#transport-surfaces)
- [Connector install and publication flow](#connector-install-and-publication-flow)
- [Developer guide](#developer-guide)
- [Deployment](#deployment)
- [Related docs](#related-docs)

## Quick start

Run the server locally:

```bash
bin/live-demo-server
```

Useful local checks:

```bash
setup/hive doctor
setup/hive server-info
setup/hive targets
```

Useful production checks:

```bash
setup/hive --prod doctor
setup/hive --prod server-info
setup/hive --prod targets
```

Local `iex` server debug:

```bash
cd jido_hive_server
iex -S mix phx.server
```

## Architecture

```mermaid
flowchart TB
    subgraph Surfaces[Clients and operator surfaces]
      Control[setup/hive and control scripts]
      Headless[jido_hive_client headless CLI]
      Console[Switchyard TUI]
      Web[jido_hive_web]
      Workers[jido_hive_worker_runtime]
    end

    subgraph Transport[Phoenix boundaries]
      API[REST API]
      Relay[websocket relay]
    end

    subgraph Core[Authoritative server core]
      Rooms[room reducer and snapshots]
      Policy[dispatch policy]
      RoomRuns[room run control]
      Connectors[connector install and connection state]
    end

    subgraph Extensions[Downstream consumers and extensions]
      Context[context graph and workflow projections]
      Publish[publication planning and execution]
    end

    subgraph External[External systems]
      GitHub[GitHub]
      Notion[Notion]
    end

    Control --> API
    Headless --> API
    Console --> API
    Web --> API
    Workers --> Relay
    API --> Rooms
    Relay --> Rooms
    Rooms --> Policy
    Rooms --> RoomRuns
    Rooms --> Context
    Publish --> Connectors
    Connectors --> GitHub
    Connectors --> Notion
```

### Practical model

- `POST /rooms/:id/contributions` is a server-owned truth mutation.
- publication execution now lives in explicit extension packages over canonical room resources.
- the client may shape or submit intent, but the server decides what lands.
- if a TUI bug and a headless client bug disagree, the server response is still the ground truth.

## Core responsibilities

The server is responsible for:

- room lifecycle and persistence
- participant registration and target discovery
- assignment dispatch
- contribution validation and reduction
- room-event replay and room-run control
- connector install and connection state

It is not responsible for being a terminal UI toolkit, a shell runner, or a second client runtime.

## Transport surfaces

### REST

Mounted under `/api`.

High-value routes include:

- `GET /rooms/:id`
- `PATCH /rooms/:id`
- `DELETE /rooms/:id`
- `GET /rooms/:id/participants`
- `POST /rooms/:id/participants`
- `GET /rooms/:id/assignments`
- `PATCH /rooms/:id/assignments/:assignment_id`
- `GET /rooms/:id/contributions`
- `GET /rooms/:id/events`
- `POST /rooms`
- `POST /rooms/:id/runs`
- `GET /rooms/:id/runs/:run_id`
- `DELETE /rooms/:id/runs/:run_id`
- `POST /rooms/:id/contributions`
- `GET /targets`
- `GET /policies`
- `POST /connectors/:connector_id/installs`
- `POST /connectors/installs/:install_id/complete`
- `GET /connectors/:connector_id/connections`

### Websocket room channels

`jido_hive_worker_runtime` connects through Phoenix Channels on
`room:<room_id>` topics to receive `assignment.offer`, catch up on room events,
and submit structured work.

## Connector install and publication flow

This area is the most common source of production operator confusion.

### Scope inference behavior

Manual installs no longer require explicit `--scope` flags to remain usable.

Current server behavior:

- `start_install` infers connector-defined requested scopes when omitted
- `complete_install` infers granted scopes from the install when omitted

That prevents the old failure mode where a connection appeared connected but execution was denied because the scope set was empty.

### Governed connector authority

The connector controller also accepts a governed authority packet for install
and completion requests. Governed mode materializes actor, subject, auth type,
environment, scope lists, external secret ref, credential ref metadata, and
redaction refs from that packet. Direct raw secret fields, manual secret-source
overrides, OAuth state fields, connection overrides, and request-body identity
overrides are rejected before the request reaches the integration store.

Standalone manual installs remain available through the documented token flow
below. Those env tokens are standalone operator inputs only; they do not satisfy
governed connector authority.

### Validated manual-install token types

Use these exact token types for current production manual installs:

- GitHub: `GITHUB_TOKEN`
- Notion: `NOTION_TOKEN`

Do not treat these as the default manual-install path unless revalidated:

- `GITHUB_OAUTH_ACCESS_TOKEN`
- `NOTION_OAUTH_ACCESS_TOKEN`

Observed live behavior on 2026-04-08:

- PAT-backed GitHub token worked for issue creation in `nshkrdotcom/test`
- GitHub OAuth access token connected previously but failed issue creation
- Notion internal integration token worked for page creation
- Notion OAuth access token was rejected by the provider

### Current validated targets

- GitHub repo: `nshkrdotcom/test`
- Notion data source: `49970410-3e2c-49c9-bd4d-220ebb5d72f7`

### Step-by-step production connector recipe

1. GitHub:
   - create a classic PAT with `repo` scope
   - export it as `GITHUB_TOKEN`
   - do not use `GITHUB_OAUTH_ACCESS_TOKEN` as the default manual-install token
2. Notion:
   - create an internal integration
   - share the target data source with that integration
   - export the token as `NOTION_TOKEN`
   - do not use `NOTION_OAUTH_ACCESS_TOKEN` as the default manual-install token
3. Reload your shell:
   - Load the required credentials from your secret store.
4. Start and complete the server-backed installs:
   - `setup/hive --prod start-install github --subject alice`
   - `setup/hive --prod complete-install <install-id> --subject alice --access-token "$GITHUB_TOKEN"`
   - `setup/hive --prod start-install notion --subject alice`
   - `setup/hive --prod complete-install <install-id> --subject alice --access-token "$NOTION_TOKEN"`
5. Verify both connections:
   - `setup/hive --prod connections github --subject alice`
   - `setup/hive --prod connections notion --subject alice`
6. Verify publish through either:
   - the headless client CLI, or
   - the Switchyard publish screen reached through the compatibility launcher

For the full site-by-site operator walkthrough, use:

- [examples/jido_hive_console/README.md](../examples/jido_hive_console/README.md)

## Developer guide

### Code map

High-value server areas:

- `lib/jido_hive_server/collaboration/`: rooms, reducers, dispatch, room events, and room runs
- `lib/jido_hive_server_web/controllers/`: REST boundary
- `lib/jido_hive_server/integrations_bootstrap.ex`: connector registration

Publication planning and execution live in the explicit
`jido_hive_publications` package.

### Design rules

When changing the server:

- keep room truth centralized
- keep the room core ontology-free
- reject malformed canonical resource writes at append time
- keep graph and publication behavior outside the room-core path
- do not move connector policy decisions into the client or console

### Debugging order

1. Confirm the server route returns the expected truth.
2. Reproduce through `jido_hive_client` headless CLI.
3. Only after that, inspect the Switchyard TUI.
4. Use local `iex` when reducer/controller internals matter.
5. Production remote `iex` is not yet a supported repo workflow; use Coolify logs, direct HTTP, and the headless client first.

If a bug appears only in the TUI, it is not a server bug.
If the server route is wrong, the client and TUI should not compensate for it.

General reproducible workflow:

- [../docs/debugging_guide.md](../docs/debugging_guide.md)
- keep machine-specific investigation notes outside the repo; this README stays
  repo-local and reproducible

### Quality loop

From `jido_hive_server/`:

```bash
mix test
mix credo --strict
mix dialyzer --force-check
mix docs --warnings-as-errors
```

Or from the repo root:

```bash
mix ci
```

## Deployment

Coolify tasks run from the server app with `MIX_ENV=coolify`:

```bash
scripts/deploy_coolify.sh
cd jido_hive_server
MIX_ENV=coolify mix coolify.latest --project server
MIX_ENV=coolify mix coolify.status --project server --latest
```

## Related docs

- Root guide: [README.md](../README.md)
- General debugging guide: [../docs/debugging_guide.md](../docs/debugging_guide.md)
- Client guide: [jido_hive_client/README.md](../jido_hive_client/README.md)
- Compatibility launcher guide: [examples/jido_hive_console/README.md](../examples/jido_hive_console/README.md)

## Persistence Documentation

See `docs/persistence.md` for tiers, defaults, adapters, unsupported selections, config examples, restart claims, durability claims, debug sidecar behavior, redaction guarantees, migration or preflight behavior, and no-bypass scope when applicable.
