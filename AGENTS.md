# Repository Instructions

This file (`AGENTS.md`) is the single source of truth for agent guidance in this repository. `CLAUDE.md` redirects here via `@AGENTS.md`.

## Session Protocol

- At the start of every session, read root `NOW.md`, `docs/AGENT_LOG.md` (if present), `HANDOVER.md` (if present), relevant project `README.md` files, and any applicable nested instructions before making changes.
- Before ending a session, update root `NOW.md` (preserving relevant content, using fields: `Doing`, `State`, `Next step`, `Blocked by`, `Updated` as `YYYY-MM-DD`) and append a concise entry to `docs/AGENT_LOG.md`.
- Base all status entries and claims on verified findings and mark uncertainty explicitly.
- Leave nested instruction files (if any are added later) unchanged unless explicitly asked to modify them.

## Repository Layout

`GameMods` is a collection of small game mods and tools, each in its own subdirectory with its own `README.md`:

- `README.md` — Root overview (Danish).
- `Subnautica-VRCheatMenu/` — Subnautica VR cheat & spawn menu mod (BepInEx 5 + SubmersedVR, Danish UI/README).
  - `Subnautica-VRCheatMenu/README.md` — Installation, usage, config files, and build instructions.
  - `Subnautica-VRCheatMenu/VRCheatMenu/VRCheatMenu.csproj` — .NET Framework 4.7.2 (`net472`, `LangVersion: latest`, v`1.3.0`) project file.
  - `Subnautica-VRCheatMenu/VRCheatMenu/Plugin.cs` — BepInEx plugin entry point (`GUID = "swamp2k.vrcheatmenu"`), VR panel UI, Harmony patches, and SteamVR input handling.
  - `Subnautica-VRCheatMenu/VRCheatMenu/MenuConfig.cs` — Text config loader and versioned defaults (`# defaults-version: N` with `.old` backup on upgrade).
  - `Subnautica-VRCheatMenu/dist/VRCheatMenu/VRCheatMenu.dll` — Tracked prebuilt DLL for distribution.
- `docs/AGENT_LOG.md` — Append-only agent work log.
- `NOW.md` — Current session bookmark.

## Build & Verification

- **Build (`Subnautica-VRCheatMenu`)**:
  ```bash
  dotnet build -c Release
  ```
  Run inside `Subnautica-VRCheatMenu/VRCheatMenu/`. Pass `-p:SubnauticaDir=<path>` if Subnautica is not at the default `D:\SteamLibrary\steamapps\common\Subnautica\`.
- **Dependencies**: Compiling requires local Windows/Steam assemblies (`BepInEx.dll`, `0Harmony.dll`, `SubmersedVR.dll`, and Subnautica `Subnautica_Data\Managed\*.dll`) referenced via `HintPath` in `VRCheatMenu.csproj`, plus `Microsoft.NETFramework.ReferenceAssemblies` (`1.0.3`).
- **Tests / CI**: There is no automated test suite, linter, or CI configuration in the repository; runtime verification requires Subnautica with BepInEx 5, SubmersedVR, and SteamVR.
- **Tracked binary**: `Subnautica-VRCheatMenu/dist/VRCheatMenu/VRCheatMenu.dll` is tracked in git and is not automatically rebuilt on source edits—keep version metadata (`VRCheatMenu.csproj` `<Version>` and `Plugin.cs` `[BepInPlugin]`) aligned and note when `dist/` has not been rebuilt.
