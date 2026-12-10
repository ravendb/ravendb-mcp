# RavenDB

Read-only diagnostics for RavenDB. Point it at a cluster and your agent can inspect cluster, database, index, task, storage, and performance state, read documents, and run read-only queries, across 21 tools. There are no write, patch, or delete tools.

## Install

In Claude Code:

```
/plugin marketplace add ravendb/ravendb-mcp
/plugin install ravendb-mcp@ravendb
```

## Setup

Enabling the plugin asks for:

- **RavenDB URL(s)**: the node URLs of one cluster, for example `http://localhost:8080`.
- **Client certificate path** and **certificate password**: only for a secured (HTTPS) cluster.

Then ask the agent *"list my RavenDB databases."*

Requires Node.js 18 or newer.

## What it runs

The plugin starts the RavenDB MCP server with `npx`, from the `@ravendb/mcp` package at this plugin's version. The first start downloads that package from npm.

The server connects only to the cluster URLs you configure. It sends no telemetry and no data to RavenDB or Anthropic. Query results and document contents you ask for are returned to your agent. Log exports and debug packages are written to a folder on your machine, and the tool returns the file path.

The server also serves the [ravendb agent skill](https://github.com/ravendb/skills) as `skill://ravendb/` resources.

Configuration reference, secured clusters, and troubleshooting are in the [repository](https://github.com/ravendb/ravendb-mcp). See also the [privacy policy](https://github.com/ravendb/ravendb-mcp/blob/main/PRIVACY.md).
