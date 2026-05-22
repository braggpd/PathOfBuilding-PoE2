# PathOfBuilding-PoE2 — Claude Code Context

This is a fork of `PathOfBuildingCommunity/PathOfBuilding-PoE2`, the Path of Exile 2
offline build planner. The fork adds a **native macOS Apple Silicon (arm64) port**.

## Repo roles

| Repo | Role |
|---|---|
| `braggpd/PathOfBuilding-PoE2` (this repo) | Lua game logic + macOS runtime directory + manifest |
| `braggpd/PathOfBuilding-SimpleGraphic` | C++ engine — all native platform code lives there |

**The Lua layer (`src/`) needs zero macOS-specific changes.** Do not modify anything
under `src/` for macOS purposes. All engine-level platform work is in SimpleGraphic.

## Active branch: `macos-port`

All macOS work is on the `macos-port` branch. `master` stays clean for upstream rebasing.

## Current phase

**Phase 2 — Runtime Integration** (after Phase 1 SimpleGraphic build work completes)

The immediate open task is **Issue #6: runtime-macos directory layout**.
Full spec: `docs/macos/issue-6-runtime-layout.md` in this repo.

For the full cross-repo plan and all issues, see:
https://github.com/braggpd/PathOfBuilding-SimpleGraphic/blob/macos-port/MACOS_PORT.md

## What this repo contributes to the macOS port

1. `runtime-macos/` — populated by CI with macOS dylibs from SimpleGraphic builds
2. `manifest.cfg` — `[runtime-macos]` section drives the release tooling
3. `manifest.xml` — `platform="darwin"` source + file entries for the auto-updater
4. `src/UpdateApply.lua` — needs `chmod +x` on new binary after download (Issue #13)

## Key decisions

| Decision | Value |
|---|---|
| Platform string in manifest | `"darwin"` |
| Runtime directory name | `runtime-macos/` |
| Lua module naming | `lcurl.so`, `lzip.so`, `socket.so`, `lua-utf8.so` (no `lib` prefix, `.so` ext) |
| Min macOS version | 13.0 (Ventura) |

## Manifest system

`manifest.cfg` is the input to the release tooling that generates `manifest.xml`.
`manifest.xml` is what the running app downloads to check for updates.

`UpdateCheck.lua` uses the `platform` attribute to filter entries:
- `platform="win32"` entries → only downloaded on Windows
- `platform="darwin"` entries → only downloaded on macOS
- No `platform` attribute → downloaded on all platforms

`GetRuntimePath()` (C function in SimpleGraphic) returns the runtime directory path.
On macOS this will return the path containing the dylibs.

## Conventions

- Branch naming: `macos/issue-N-description`
- PR title: `[macOS] description (closes #N)` — PRs opened against this repo
- When a task is done: close the issue on the SimpleGraphic repo tracker, tick MACOS_PORT.md
- Do not modify `runtime/` — that is the Windows runtime, leave it untouched

## Upstream sync

```bash
git fetch upstream
git rebase upstream/dev   # PoE2 uses dev as the primary branch
```
