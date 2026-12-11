# Interface theme lifecycle — preparation

The experimental data format is `.dragon-interface.json`, format 1 / engine API 1, for the Hub. It contains composition trees, appearance and scoped style overrides. It allows no arbitrary scripts, native commands or CSS selectors.

Supported container primitives are stack, columns and grid; application-owned capabilities include search, catalog, contexts, settings, site viewport and status. New primitives require a compatible signed feature release, not executable theme data. Safety controls and actual origin remain owned by the app.

Studio workflow: import a compatible composition, inspect inherited/effective values, recolor or override supported properties, restore inheritance, export and reimport. A new published variation needs immutable identity/version and provenance. Existing palette presets are not automatically interface themes.

Hot swap must validate compatibility and authenticated bytes, prepare offscreen, preserve application state, honor critical-operation guards, commit atomically, check health, persist and recover on failure. The current native client has not implemented this complete path yet. The local development demo is not a release or security qualification.

Before official availability, documentation will identify supported platform builds, exact tested capabilities, catalog compatibility, migrations and recovery procedures. Never use the preparation catalog as an update authority.
