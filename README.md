# Phonk Engine

Phonk Engine is a browser runtime bundle for building and running an isolated web proxy environment.

## Repository layout

- `core/` — core runtime and service-worker entry points
- `controller/` — controller API, injection, and service-worker bundles
- `corridor/` — client runtime and browser integration
- `net/` — network runtime
- `transport/` — Epoxy transport implementation
- `icons/` — bundled Lucide icons

The JavaScript bundles in this repository are distributed artifacts. Serve them with matching paths and versions instead of mixing files from different releases.

## Using the bundles

Load the runtime files from the same origin and in the order required by the host application:

1. Load `net/runtime.js`.
2. Load the Epoxy transport from `transport/index.js`.
3. Load the controller files from `controller/`.
4. Load `corridor/corridor.js` and the core files from `core/` when initializing the runtime.

The corridor bundle exposes `$corridor` globally. The controller bundles are identified by the `$corridorController` variable.

## Development

This repository is intentionally source-free: the checked-in assets are production bundles. Keep generated files together and verify them in a browser rather than editing minified output by hand.
