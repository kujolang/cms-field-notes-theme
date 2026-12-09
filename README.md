# Field Notes for Kujo CMS

[![Version](https://img.shields.io/badge/version-1.0.4-black)](https://github.com/kujolang/cms-field-notes-theme)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built for Kujo](https://img.shields.io/badge/built%20for-Kujo-white.svg)](https://github.com/kujolang/kujo)

Field Notes is the default editorial theme bundled with the Kujo CMS showcase. It lives here as an independent, forkable project so creators can copy it, remix it, ship client variants, and distribute installable ZIP packages without carrying the administration application with it.

## Try it

```bash
cp .env.example .env
npm ci
npm run dev
```

The theme reads published content from `CMS_BASE_URL`. Start Kujo CMS on `http://127.0.0.1:4200`, or point the variable at another instance. Use an ignored `.env` or `.dev.vars` in development. Configure `CMS_BASE_URL` and `SITE_URL` as runtime variables for the deployed theme.

To preview the built Worker locally, use the locked Wrangler runtime after
building:

```bash
npm run build
npm start -- --port 3000 --var CMS_BASE_URL:http://127.0.0.1:4200 --var SITE_URL:http://127.0.0.1:3000
```

## Make it yours

Fork this repository, change the presentation components under `app/`, and update the identity and distribution fields in `kujo-theme.json`. Public theme code uses only CMS delivery routes and never needs an administration token.

## Package and install

```bash
npm run package
CMS_API_TOKEN=... bash /path/to/cms/scripts/cms-extensions.sh theme:install-zip dist/cms-field-notes-theme.zip active
```

For a versioned release artifact, copy that ZIP to `cms-field-notes-theme-1.0.4.zip`
and publish its detached SHA-256 alongside it. Record and check that digest before
installing an artifact obtained from the release catalog.

The package command produces a reproducible ZIP from the theme source and lockfile. Administrators can also upload the same ZIP from **CMS Studio → Themes & plugins**. The installer checks archive paths, size, expanded size, file count, manifest integrity, and schema before registration.

Theme activation selects the presentation package. A hosted installation can connect that lifecycle to its deployment adapter while self-hosted teams retain control of their build environment.

## Verification

Use Node.js 22.23.5+, 24.22.3+, or 26.13.1+ within the supported release lines. Run `npm test` before packaging. The package includes its lockfile and reviewed private Braces depth guard; see `vendor/braces/SECURITY-PATCH.md`. The dependency regression tests remain enabled alongside lint, type checking, build, and audit checks.
