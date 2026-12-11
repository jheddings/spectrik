---
title: Renovate's Go bumps leave the Station's Go pin and mise.lock behind
kind: fact
recorded: 2026-12-10
source: "Renovate PR #182 moved go.mod to go 1.27.5 and changed no other file"
verify: "`grep -cE 'customManagers|managerFilePatterns|fileMatch|regula:boiler'` prints 0
  for .github/renovate.json and for default.json and golang.json in jheddings/regula"
verified: 2026-12-10
tags: [renovate, boiler, station, go, mise, silent-failure]
---

When Renovate raises the `go` directive in `go.mod`, it does not touch
`.boiler/station.toml` or `.boiler/mise.lock`. Renovate's built-in mise manager matches
only mise's own config file names (`mise.toml`, `.mise.toml`, `.config/mise/...`), not
`.boiler/station.toml`, and neither this repository's `.github/renovate.json` nor the
`jheddings/regula` presets it extends adds a manager for that path. The Station's Go pin
therefore falls one release further behind on every bump, and nothing reports it.

The opt-in `github>jheddings/regula:boiler` preset does add one. Once this repository
extends it, this entry is false and should be deleted in the same change.

**Why it matters:** the drift is silent. CI installs Go from the same pin
(`.github/workflows/smoke.yaml`), so it is no independent check on it. A Station
hydrated with the older Go builds only if it can fetch the newer toolchain; with
`GOTOOLCHAIN=local`, or with no network, `go build` fails with `go.mod requires go >=
X`. Bumping the pin without the lock is not a fix either: hydration refuses a
`station.toml` whose `mise.lock` disagrees with it.

**What to do:** in the same change as any `go` directive bump, set `go` in
`.boiler/station.toml` to the new version and regenerate the lock from the repository
root:

```sh
MISE_OVERRIDE_CONFIG_FILENAMES=.boiler/station.toml mise lock
```

Commit both files. The lock's diff should touch only the `go` entries.
