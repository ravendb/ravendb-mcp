# Releasing

1. Bump the version with `node scripts/set-version.mjs <version>`, then open a PR and merge it.
2. Run the **Release** workflow from `main`. It publishes NuGet, npm, the GitHub release, and the MCP
   Registry, and can be re-run if it fails halfway. Tick **dry run** to build and test only.

One-time setup: the `NUGET_API_KEY` secret, and `release.yml` as a trusted publisher on npmjs.com for
`@ravendb/mcp` and its five platform packages.
