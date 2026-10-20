# GUI guide

The desktop is a client of a MystTiq service. Check the active connection and server tab before any action, especially when several servers have similar names. Labels below refer to the English UI; translations and responsive layouts can change their presentation.

## Main workflows

| Page or area | What to do there |
| --- | --- |
| Dashboard | Check status, world day, addresses, warnings, start/stop/restart controls, and the Server update card |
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

## Dashboard server updates (v1.1.4.0)

The **Server update** card beside LIFECYCLE shows the installed Palworld build and Steam's public build. Its status is **Up to date**, **Update available**, **Updating**, **Unavailable** or **Not installed**. Steam is checked on connection and every 15 minutes.

1. Select the intended server and choose **Update Server** with an Admin account.
2. Read the confirmation: it identifies running state and online players who will be disconnected.
3. The service stops the server, takes a safety backup, runs SteamCMD, and restarts it if it was running.
4. Follow progress on the card and inspect the activity log for the result.

Closing the desktop does not cancel this service-side job. If backup or update fails, the workflow stops, attempts to restart a previously running server, and reports the failure. A conflicting start, backup, mod change or save edit prevents the update from starting.

## Stop reasons and start at sign-in (included from v1.1.2.0)

While stopped, Overall Health shows **Last stop: <reason> · <time>**. The activity log also identifies the action, account, automation rule or service event responsible. Stops recorded before this feature can have no reason; a crash remains a crash.

In **Settings > Appearance**, **Start MystTiq when I sign in (opens in the tray)** is off by default. Enabling it starts the desktop and its helper at sign-in; Linux uses a desktop-session autostart entry. A previously running server can resume through crash recovery, while an intentionally stopped server stays stopped. Windows shutdown requests a world save and is no longer held up by hiding the window to the tray.

If you move the application folder, turn the startup setting off and on again to point it to the new location.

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

These screenshots are pinned to the official v1.1.4.0 source revision. Demo status and data are illustrative.

### 👥 Players

![Player Directory with saved characters, guild membership and notes](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/454557685deede82b21cc9a3e51f7ce6f0785595/docs/images/03-players.png)

### 💾 Backups

![Backup Center with verified archives, world days and retention controls](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/454557685deede82b21cc9a3e51f7ce6f0785595/docs/images/06-backups.png)

### 🧩 MOD Library

![Installed MODs, status, load order and profiles](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/454557685deede82b21cc9a3e51f7ce6f0785595/docs/images/07-mods.png)


---

[Home](Home) · [Documentation scope](Documentation-Scope)

Screenshot gallery, Dashboard update workflow and sign-in/stop-reason guidance refreshed for **v1.1.4.0** on October 20, 2026. See [v1.1.4.0 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) and [v1.1.2.0 notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/454557685deede82b21cc9a3e51f7ce6f0785595/v1.1.2.0.md). Other operational details retain the v1.0.6.1 source references below:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs)
- [CONTRIBUTING.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/CONTRIBUTING.md)
