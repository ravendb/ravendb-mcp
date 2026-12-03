# Releasing

1. Bump the version with `node scripts/set-version.mjs <version>`, then open a PR and merge it.
2. Run the **Release** workflow from `main`.

The workflow builds the binaries, smoke-tests the staged npm packages against a RavenDB container,
then publishes NuGet and npm, creates the GitHub release, publishes to the MCP Registry, and moves
the `latest-release` branch to the released commit. Steps that already went out are skipped, so a
run that failed halfway can be re-run. Tick **dry run** to build and test without publishing.

A version is released from one commit. To release a later commit, bump the version first.

## The plugin follows `latest-release`

The Claude Code plugin lives in `plugin/` and runs `@ravendb/mcp` at an exact version. Both
`.claude-plugin/marketplace.json` and the Claude directory listing read the plugin from the
`latest-release` branch, so people get a plugin only once npm serves the version it pins. The
directory scans each new commit on that branch and publishes it after Anthropic's review, with
nothing to resubmit.

## One-time setup

- `NUGET_API_KEY` repository secret.
- npm trusted publishing: on npmjs.com, each of the six packages (`@ravendb/mcp` and the five
  `@ravendb/mcp-<os>-<cpu>` packages) lists this repository and the workflow file `release.yml`
  under **Settings > Trusted Publisher**. No npm token is stored.
