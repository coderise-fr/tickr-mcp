# Release checks — plugin `tickr` 0.4.5

Fix on top of [0.4.4](plugin-0.4.4.md): data already sent could fill the local database up to its
50 MB limit and pause recording for up to 90 days. Sent data is now kept 3 days and deleted at
once when the limit is reached; refused items and the task and description chosen for a session
are kept 30 days; every session start says when recording is paused. See the
[0.1.0 record](plugin-0.1.0.md) for the full checklist.

Date: 2026-12-18. To be released as tag `plugin-v0.4.5`.

| Check | Result | Notes |
| --- | --- | --- |
| Lint, typecheck, unit and protocol tests | pass | 355 tests, typecheck and lint clean, on Node 22.17.1 (Windows). |
| Hook tests (`npm run test:hook`) | pass | 601 tests, on Node 22.17.1 (Windows). CI runs them on Ubuntu, Windows and macOS; see the checks of the release pull request. |
| Bundle equals its source | pass | Rebuilt with `npm run build:hook` after the version bump. |
| `npm audit` | **4 advisories, not addressed here** | `cross-spawn` (critical) is a dependency of the MCP server, through `@modelcontextprotocol/sdk`. `vite` (critical), `minimatch` (high) and `semver` (moderate) are development dependencies. The plugin bundle has no dependency. |
| A paused instance over the limit resumes | pass | On a copy of a real paused database: 54 MB to 3.7 MB, pause lifted. |
| A session resumed after its data was deleted | pass (tests only) | Its earlier tokens are not counted again. |
| npm package | not published | `src/` is unchanged since `v0.2.1`, which the plugin's `.mcp.json` pins and npm holds. |
| Real Claude Code session against a Tickr | not run | No key was used for this check. |
