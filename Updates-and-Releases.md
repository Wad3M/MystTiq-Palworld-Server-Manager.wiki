# Updates and releases

The latest published release checked on October 11, 2026 is [v1.0.6.1](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.0.6.1). The prior published stable baseline is v1.0.0.0. The repository also contains notes for intermediate versions; a notes file does not imply that a matching GitHub release asset was published.

## Upgrade checklist

1. Read the target release notes and relevant intervening notes.
2. Create and verify a save backup; preserve game configuration, mods, manager configuration and state separately.
3. Download the Windows ZIP and checksums from the same release, or build the matching source version.
4. Extract into a fresh application folder. Keep the matching `headless` directory alongside the desktop.
5. Keep existing configuration/data locations and reconnect to the intended service.
6. Check the **running service version**, not just the desktop title. On the documented local mismatch, use **Update Service To This Version**.
7. Verify the selected world, connection, language and administrative operations before resuming normal work.

The v1.0.6.1 notes say no conversion is needed when upgrading from v1.0.6.0. Do not generalize that to every older release or to downgrades. Downgrading the program is not an automatic rollback of game/save/configuration changes.

## Update Center behavior

Every component row has an update action, but the action is not identical for all components:

- MystTiq can download/check its new version.
- Palworld server, UE4SS, PalDefender, pip and Save Tools have in-place update workflows.
- Other rows can open the official download page.
- SteamCMD updates itself, so its update button is disabled.

Read the row's action/result and stop the game where required. Updating the desktop files does not prove an already-running service has been replaced.

## Changes included after the stable baseline

| Version notes | Area |
| --- | --- |
| 1.0.0.1–1.0.0.6 | Launcher/identity/tray behavior, unique names, loader visibility, restore day, Bases/Guilds and button intent |
| 1.0.1.0 | Component update actions |
| 1.0.2.0 | Frozen-server watchdog and notification delivery evidence |
| 1.0.3.0 | Read-only browser view and Docker recipe |
| 1.0.4.0 | Guarded plain-stack inventory edits |
| 1.0.5.0 | Mod source browser |
| 1.0.6.0 | Pal box edits and additional mod layouts |
| 1.0.6.1 | Older-service warning/replacement and launcher identity fix |

The former Windows WPF application and installer were removed in v0.8.26.0. Old installer instructions and screenshots should not be used as instructions for the current Avalonia package.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
- [docs/architecture/v1.0.1.0-update-every-component.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.1.0-update-every-component.md)
- [docs/architecture/v0.8.26.0-repository-cleanup.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v0.8.26.0-repository-cleanup.md)
