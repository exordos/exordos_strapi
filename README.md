<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos Strapi

Exordos wrapper for Strapi.

- Element name: `strapi`
- Element version: `5.65.0`
- Upstream source: `https://github.com/strapi/strapi/archive/refs/tags/v5.65.0.tar.gz`

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The repository contains the Exordos wrapping;
the build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the element version from Git. No release tag was
created for this export. Create a version tag only when preparing an
intentional release.

## GitHub Actions

`.github/workflows/exordos-element.yml` uses the shared Exordos CI workflow.
It runs on pushes to branches other than `master`, on tags, and by manual
dispatch. Tag builds are marked as `latest`. Configure the repository secret
`PUSH_CFG` for publishing.
