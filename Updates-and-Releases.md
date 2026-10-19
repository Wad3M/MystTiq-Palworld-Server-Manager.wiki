# 📦 Updates and releases

**Current release: v1.1.1.2 · Accepted baseline: v1.1.0.0.** 🚧 **v1.1.1.3 is in progress and unreleased**, addressing repository branches and pull requests. Follow [open pull requests](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/pulls) for progress; final release scope is still being prepared.

Confirmed on October 19, 2026: [v1.1.1.2](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2) includes Windows-x64, Linux-x64, Docker-linux-x64, FullSource and checksums.

## ⬆️ Upgrade checklist

1. Read the target release notes and relevant intervening notes.
2. Create and verify a save backup; preserve game configuration, mods, manager configuration and state separately.
3. Download the appropriate platform package and checksums from the same release, or build the matching source version.
4. Extract into a fresh application folder. Keep the matching `headless` directory alongside the desktop.
5. Keep existing configuration/data locations and reconnect to the intended service.
6. Check the **running service version**, not just the desktop title. On the documented local mismatch, use **Update Service To This Version**.
7. Verify the selected world, connection, language and administrative operations before resuming normal work.

The v1.1.1.2 notes say no conversion is needed when upgrading from v1.1.1.1. Do not generalize that to every older release or to downgrades. Downgrading the program is not an automatic rollback of game/save/configuration changes.

## Update Center behavior

Every component row has an update action, but the action is not identical for all components:

- MystTiq can download/check its new version.
- Palworld server, UE4SS, PalDefender, pip and Save Tools have in-place update workflows.
- Other rows can open the official download page.
- SteamCMD updates itself, so its update button is disabled.

Read the row's action/result and stop the game where required. Updating the desktop files does not prove an already-running service has been replaced.

## 📚 Release history

| Release | Status | Focus |
| --- | --- | --- |
| v1.1.1.3 | 🚧 In progress — unreleased | Branch and pull-request follow-up; final release scope is still being prepared |
| v1.1.1.2 | Current release | The Players, Guilds, Bases and Map pages show the world as it is now; new MOD Sources and Launcher icons |
| v1.1.1.1 | Delivered | Downloads without .NET's unused crash-dump helper (online scanners ran it instead of MystTiq) |
| v1.1.1.0 | Delivered | MOD Sources under MODs; player checks run without the desktop; players on the new-character screen told what to do; Xbox accounts covered; link an account to its character; faster tab switching; Linux and Docker downloads |
| v1.1.0.3 | Delivered | A character move leaves nothing behind: old files removed (the safety backup keeps them) and the player list tidied |
| v1.1.0.2 | Delivered | Every join checked; a character the game moved to a new player ID is moved back to its owner automatically, with a safety backup |
| v1.1.0.1 | Delivered | Fixed: an error notice ("Something went wrong") that could appear when the desktop started |
| v1.1.0.0 | Accepted baseline | A documentation pass over every page, and everything since 1.0 as one release |

Full historical notes remain in the [changelog](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/35a220ebd0526bf9693085496443beb3b6422763/CHANGELOG.md).

The former Windows WPF application and installer were removed in v0.8.26.0. Old installer instructions and screenshots should not be used as instructions for the current Avalonia package.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Release overview refreshed on October 19, 2026 from [v1.1.1.2](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2) and [README](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/35a220ebd0526bf9693085496443beb3b6422763/README.md). Update Center details retain the earlier source references below:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
- [docs/architecture/v1.0.1.0-update-every-component.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.1.0-update-every-component.md)
- [docs/architecture/v0.8.26.0-repository-cleanup.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v0.8.26.0-repository-cleanup.md)
