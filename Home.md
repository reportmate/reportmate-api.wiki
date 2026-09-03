# reportmate-api

`reportmate-api` is the server side of ReportMate: a FastAPI application that
accepts telemetry from the macOS and Windows agents, stores each collection
module as JSONB in PostgreSQL, and serves it back over a versioned REST API.
It is the only component that talks to the database.

Everything ships as one container image. The same image runs on a laptop, on
Azure Container Apps, or on ECS — the only required configuration is a
database URL and a credential.

## Where it sits

```
macOS agent ──┐
              ├── POST /api/v1/events ──> reportmate-api ──> PostgreSQL
Windows agent ┘                               ▲
                                              │
                          dashboard, CLI, MCP server (GET /api/v1/...)
```

Agents post a full collection payload on each check-in. The API upserts the
device row, writes one JSONB row per module, records events, and accumulates
application usage. Readers — the dashboard, the CLI, anything else holding a
credential — query the same surface.

## Contents

| Page | What it covers |
|---|---|
| [[Getting-Started]] | Run the API against a local Postgres and make a first authenticated call |
| [[Architecture]] | Process layout, middleware stack, routers, caching, connection pool |
| [[API-Reference]] | Every route, its parameters, and its response shape |
| [[Configuration]] | Every environment variable, its default, and what it does |
| [[Data-Model]] | Tables, columns, indexes, and which component owns each one |
| [[Ingest-Pipeline]] | How a device payload becomes rows, and every way it can be rejected |
| [[Deployment]] | Container image, migrations on startup, probes, scaling notes |
| [[Development]] | Clone, run the tests, add a migration, regenerate the OpenAPI spec |
| [[Troubleshooting]] | Failure modes with their actual error text |
| [[Security]] | Credentials, scopes, OIDC, rate limiting, error masking |

## The rest of ReportMate

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |
