# OpenFlux Multi-Brand RGB Sync Feature Extension

OpenFlux SDK v1 cross-brand feature extension for 2D multi-layer RGB and audio sync via cap:rgb.live-frame@1.

## Extension Metadata (OpenFlux SDK v1)

- **Repository**: `OpenFlux-Hub/feat-rgb-sync`
- **Extension ID**: `feat-rgb-sync`
- **Type**: `feature`
- **Version**: `1.0.0`
- **SDK API Version**: `1`
- **Entry**: `./src/index.js`
- **Permissions**: `storage`, `audioSpectrum`, `notify`
- **Requires**: `cap:rgb.live-frame@1`

## Self-Contained Architecture

This repository is a standalone Git repository with zero parent-directory (`../../`) imports.
Shared host dependencies (`react`, `lucide-react`, and `@openflux/ui-kit`) are externalized by
`build-afext.mjs` and resolved at runtime via `globalThis.__ASTRAFLUX_HOST_SHARED__`.

## Build & Verify (Local)

From an OpenFlux-HUB workspace:

```bash
node source/tools/build-afext.mjs ../ext-repos/feat-rgb-sync
```

This compiles `src/index.js` into a single-file ESM `entry.mjs`, runs all 6 `verify-ext.mjs`
compliance gates, and packs a signed or unsigned `.afext` archive.
