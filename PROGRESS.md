# Progress

Current state, rewritten before each commit. Released changes are in `CHANGELOG.md`, history in git.

_Last rewritten 2026-12-10._

**Repository:** github.com/Discovery-Systems/DiscoveryN8n since 2026-12-10. It moved from jared-discovery/DiscoveryN8n,
and GitHub redirects the old address. Published on npm as `n8n-nodes-discoveryone`; the last version is 0.1.3.

## Before the next release

- **npm trusted publisher.** On npmjs.com, the package's trusted publisher still names jared-discovery/DiscoveryN8n.
  Change it to Discovery-Systems/DiscoveryN8n (workflow `publish.yml`) before tagging the next version, or the staged
  publish is refused. `package.json` and the documentation links already name the new home (`1adebca`).

## Some day: Dependabot alerts (noted 2026-12-10)

35 open: 1 critical, 11 high, 18 medium, 5 low. Alerts came on with the move into Discovery-Systems.

**None ships in the package.**
- It declares no dependencies of its own.
- The one alert marked runtime, `zod` (high, GHSA-mrhx-c7xc-m3w5), arrives only through `n8n-workflow`, which n8n
  itself supplies.
- The critical one is `cross-spawn`, and 8 of the highs are `undici`: both build and test tools.

**The fix:** `npm update` (or `npm audit fix`) and a green CI should clear most.
The list: github.com/Discovery-Systems/DiscoveryN8n/security/dependabot.
