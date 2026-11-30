# Agent Log

## 2026-11-30 — Antigravity (Gemini 4 Hydrogen)

- **Summary of changes**:
  - Consolidated repository guidance into root `AGENTS.md` as the single source of truth, fact-checked against `README.md`, `Subnautica-VRCheatMenu/README.md`, `Subnautica-VRCheatMenu/VRCheatMenu/VRCheatMenu.csproj`, `Plugin.cs`, and `MenuConfig.cs`.
  - Replaced `CLAUDE.md` with `@AGENTS.md` pointer and update notice.
  - Created `docs/AGENT_LOG.md` (this file) and updated `NOW.md`.
- **Current project state**:
  - `GameMods` contains one mod: `Subnautica-VRCheatMenu` (version `1.3.0` aligned across `VRCheatMenu.csproj` and `Plugin.cs` `[BepInPlugin]`), targeting `net472` with BepInEx 5, Harmony (`0Harmony`), SubmersedVR, SteamVR, and Subnautica managed assemblies.
  - Prebuilt binary `Subnautica-VRCheatMenu/dist/VRCheatMenu/VRCheatMenu.dll` is tracked in git; its correspondence to current source has not been verified or rebuilt here (`dotnet` and local Subnautica game assemblies are not present in this Linux environment).
  - No automated test suite, linter, CI workflow, `HANDOVER.md`, or nested instruction files exist in the repository.
- **Gotchas / Decisions**:
  - Dropped the previous `AGENTS.md`/`CLAUDE.md` byte-for-byte synchronization and conflict-pause rules because `AGENTS.md` is now the single source of truth and `CLAUDE.md` redirects via `@AGENTS.md`.
  - Retained root `NOW.md` session-bookmark rules and documented verified build/layout details in `AGENTS.md`.
  - `MenuConfig.Load` overwrites a single `.old` backup when a config file lacks the current `# defaults-version:` marker (unchanged from prior state).
- **Next steps**:
  - Review and merge `chore/unify-agent-docs` into `main` when ready.
  - If distributing a new release of `Subnautica-VRCheatMenu`, build on Windows with local Subnautica/BepInEx/SubmersedVR assemblies (`dotnet build -c Release`) and update `Subnautica-VRCheatMenu/dist/VRCheatMenu/VRCheatMenu.dll`.

## 2026-11-30 — Supervisor review corrections
- **Agent used:** Claude Opus 5.5 (Supervisor)
- **Summary of changes:**
  - Reverted `NOW.md` to the `main` version so the project bookmark is preserved (supersedes the `NOW.md` update noted above).
- **Gotchas/Decisions:** Applied after owner review; documentation only.
- **Next steps:** Review and merge `chore/unify-agent-docs`.
