# GUI guide

The desktop is a client of a MystTiq service. Check the active connection and server tab before any action, especially when several servers have similar names. Labels below refer to the English UI; translations and responsive layouts can change their presentation.

## Main workflows

| Page or area | What to do there |
| --- | --- |
| Dashboard | Check status, world day, addresses, warnings, and start/stop/restart controls |
| Server setup / environment | Inspect installation paths and dependencies, install/verify components |
| Server > Launcher | Review launch settings, choose a preset, investigate stuck starts |
| Configuration | Edit game settings, inspect changes, save/import/export |
| Console | Inspect output and available console sources |
| Players | Inspect online/history information and supported player administration |
| Bases / Guilds / world map | Inspect places, workers, rosters, ownership and available positions |
| Backups | Create, verify, classify, restore and preview retention cleanup |
| MODs > MOD Library | Inspect installed mods/loaders and install checked archives |
| MODs > MOD Sources | Browse supported MOD sources (since v1.1.1.0) |
| Update Center | Review component versions and the action available for each component |
| Doctor / diagnostics | Review findings and proposed fixes before applying them |
| Host | Inspect resource usage/history and supported resource controls |
| Security | Manage authorized access, accounts and remote connection details |

## Typical operating session

1. Select the intended server and refresh its state.
2. Resolve service-version or environment warnings before changing the world.
3. Use Start, Stop or Restart and wait for the reported outcome. An operation in progress can temporarily disable other controls.
4. Check Console and Doctor when the server does not become ready.
5. Before updates, mod changes or save repairs, create a verified backup and record what you are changing.

Disabled controls can reflect your role, server state, missing dependencies, an unavailable provider or ongoing work. Read the displayed reason rather than assuming the button is broken.

## Closing and exiting

**Closing the window sends MystTiq to the tray**; a managed server continues running.

**Exit is a shutdown action.** When the desktop owns a local helper, its exit workflow attempts to stop all running servers in that helper's fleet, including ones without an open tab. Without an owned helper, the code falls back to the open tab's shutdown workflow. Servers on other computers are not stopped simply by closing this application. Prefer the safe shutdown path and inspect any warnings; force-stop is not equivalent to a graceful save.

For unattended hosting, use a deliberately configured service and verify behavior rather than relying on assumptions about the desktop window.

## Appearance and accessibility

Available appearance modes include Dark, Light, Midnight, High contrast and Follow system, with density and language preferences. Twelve language options are provided; the contribution guide describes non-English translations as drafts open to review.

Button colors communicate intent: red removes/deletes, purple opens, green verifies, blue saves/applies, teal refreshes, and amber restores/resets. Status tags use green for ready, amber for attention, red for missing/problem states and gray for disabled. Read labels and messages as well as colors.

<a id="screenshots"></a>

## 📸 Screenshots

These v1.1.1.2 demo-server images were visually checked against the supplied FullSource archive and match the repository files. Demo status and data are illustrative.

### 👥 Players

![Player Directory with saved characters, guild membership and notes](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/35a220ebd0526bf9693085496443beb3b6422763/docs/images/03-players.png)

### 💾 Backups

![Backup Center with verified archives, world days and retention controls](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/35a220ebd0526bf9693085496443beb3b6422763/docs/images/06-backups.png)

### 🧩 MOD Library

![Installed MODs, status, load order and profiles](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/35a220ebd0526bf9693085496443beb3b6422763/docs/images/07-mods.png)


---

[Home](Home) · [Documentation scope](Documentation-Scope)

Screenshot gallery and MOD Sources navigation refreshed for **v1.1.1.2** on October 19, 2026. Other operational details retain the v1.0.6.1 source references below:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs)
- [CONTRIBUTING.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/CONTRIBUTING.md)
