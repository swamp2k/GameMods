# Session bookmark

## Doing
Completed unifying agent documentation on `chore/unify-agent-docs` (awaiting review/merge).

## State
- Unified agent documentation on `chore/unify-agent-docs` (branched from `main` at `9da870f`): consolidated verified repository layout, build instructions, and session rules into `AGENTS.md` as the single source of truth; replaced `CLAUDE.md` with the `@AGENTS.md` pointer; created `docs/AGENT_LOG.md`.
- Dropped the previous rule requiring `AGENTS.md` and `CLAUDE.md` to remain byte-for-byte identical, as `CLAUDE.md` now points to `AGENTS.md`.
- The repository contains one mod: `Subnautica-VRCheatMenu`, targeting `.NET Framework 4.7.2` (`net472`) with BepInEx 5, `0Harmony`, `SubmersedVR`, `SteamVR`, and local Subnautica managed assemblies (`D:\SteamLibrary\steamapps\common\Subnautica\` by default, overridable via `-p:SubnauticaDir=...`).
- `Plugin.cs` `[BepInPlugin]` and `VRCheatMenu.csproj` `<Version>` both declare `1.3.0`. A prebuilt DLL is tracked at `Subnautica-VRCheatMenu/dist/VRCheatMenu/VRCheatMenu.dll`; its correspondence to current source remains unverified and unrebuilt.
- `MenuConfig.Load` replaces config files whose `# defaults-version:` marker is missing and overwrites the single `.old` backup; custom entries require manual copying, as documented in `Subnautica-VRCheatMenu/README.md`.
- No `HANDOVER.md`, nested instruction files, checked-in test suite, linter, or CI configuration exist in the repository.

## Next step
Review `chore/unify-agent-docs` and merge to `main` if approved.

## Blocked by
None for documentation work. Build (`dotnet` + Windows game/BepInEx assemblies) and SteamVR runtime validation remain unverified in this environment and out of scope.

## Updated
2026-11-30
