# Changelog

## 1.0.4 - 2026-12-09

- Package the patched React server components, Vinext and Cloudflare toolchain with a clean lockfile.
- Bound CMS delivery reads and return a real 404 when a published entry is absent.
- Keep Worker credentials in runtime bindings and make theme ZIP builds reproducible.
- Start the built Cloudflare Worker with Wrangler for local previews.
- Point distribution metadata to a version-specific release artifact with a detached digest.

## 1.0.3 - 2026-10-22

- Update the React, Vinext, Vite and Cloudflare toolchain to patched versions.
- Include the reviewed Braces depth guard with regression checks for parser, AST and glob-consumer paths.
- Ship the lockfile, vendor source and verification scripts in the installable ZIP so clean installations reproduce the tested dependencies.
- Require patched Node.js release lines while preserving the portable theme contract.
