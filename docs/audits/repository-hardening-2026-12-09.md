# CMS Field Notes Theme dependency hardening

Reviewed `main` at `e42ea0d71c14f71b53ea03fc8eaa47b7104e6480` and verified code commit `5f3bfa4f90792ab8f3c0012c091ed93dd3985c0c`. The theme packages a React and Vinext frontend for Kujo CMS, with Cloudflare tooling for its development build.

| ID | Priority | Area | Finding and action | Status |
| --- | --- | --- | --- | --- |
| THEME-01 | P1 | Build dependency | Upgrade the affected cross-spawn lock resolution within its existing major line. | Fixed |
| THEME-02 | P2 | Build dependency | Upgrade the affected minimatch lock resolution. | Fixed |
| THEME-03 | P2 | Build dependency | Upgrade the affected Terser lock resolution. | Fixed |
| THEME-04 | P1 | Cloudflare tooling | Align the Vite plugin, Wrangler and Workers types to a compatible patched tree that resolves the WebSocket dependency alert. | Fixed |

The dependency graph changed only for development tooling. The portable theme manifest, routes, CSS, runtime React versions and package configuration remain compatible. No deploy, performance claim or production exploitability claim was made. The existing audit gate was preserved, including its low-severity threshold.

| Command | Result |
| --- | --- |
| `npm test` before the update | Existing regression checks, lint, and the build passed. Dependency audit reported seven affected package entries, including one critical and four high. |
| `npm test`, `npm run typecheck` on Node.js 26.13.1 after clean install | Passed. Audit reported zero vulnerabilities. |
| `git diff --check` | Passed. |
