# Release checks — plugin `tickr` 0.4.4

Fixes to the flusher on top of [0.4.3](plugin-0.4.3.md): a segment whose creation was sent but
never answered survives `409 entry_locked`, and a refused rename is forgotten once Tickr accepts
the same task and description, with or without a rename probe. The lockfile moves `hono` and
`@hono/node-server` to versions without the two reported advisories. See the
[0.1.0 record](plugin-0.1.0.md) for the full checklist.

Date: 2026-11-30. To be released as tag `plugin-v0.4.4`.

| Check | Result | Notes |
| --- | --- | --- |
| Lint, typecheck, unit and protocol tests | pass | 355 tests, typecheck and lint clean, on Node 22.17.1 (Windows). |
| Hook tests (`npm run test:hook`) | pass | 597 tests, on Node 22.17.1 (Windows). CI runs them on Ubuntu, Windows and macOS; see the checks of pull request #36. |
| Bundle equals its source | pass | Rebuilt with `npm run build:hook` after the version bump. |
| `npm audit` | pass | 0 vulnerabilities. |
| A creation sent without an answer survives `409 entry_locked` | pass (fake server only) | The segment stays queued and its next send reconciles it. |
| Rename A→B refused, then B accepted from another mapping | pass (fake server only) | By a rename probe, or by the creation of a segment that took B before its first revision: the next segment opened after an idle gap carries B. The refusal stays while the accepted revision does not carry B. |
| npm package | not published | `src/` is unchanged since `v0.2.1`, which the plugin's `.mcp.json` pins and npm holds. |
| Real Claude Code session against a Tickr | not run | No key was used for this check. |
