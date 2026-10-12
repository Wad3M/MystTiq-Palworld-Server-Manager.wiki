![MystTiq — Palworld Server Manager, fantasy island cover](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/mysttiq-cover.png)

# MystTiq Palworld Server Manager

MystTiq manages Palworld dedicated servers through a desktop application and a separate headless service. The service runs the operations and keeps persistent state; the desktop connects locally or remotely.

This wiki covers **v1.0.6.1**, the latest published release checked on **October 11, 2026**. Windows x64 has a downloadable self-contained package. Linux desktop/headless builds and a Docker build recipe are available from source. See [scope and verification](Documentation-Scope) for platform and testing limits.

## Explore the wiki

| Get started | Day-to-day administration |
| --- | --- |
| [![Start here: install, connect, configure](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/start.svg)](Quick-Start) | [![Run your server: desktop, headless, monitoring](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/operate.svg)](GUI-Guide) |
| [Installation](Installation) · [Quick start](Quick-Start) · [Configuration](Configuration) | [GUI guide](GUI-Guide) · [Headless](Headless-and-Linux) · [Monitoring](Automation-and-Monitoring) |
| [![Protect your world: backups, recovery, security](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/protect.svg)](Backups-and-Restore) | [![Build and contribute: architecture, source, community](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/build.svg)](Contributing) |
| [Backups](Backups-and-Restore) · [Troubleshooting](Troubleshooting) · [Security](Security) | [Architecture](Architecture) · [Contributing](Contributing) · [FAQ](FAQ) |

## Start here

1. [Install MystTiq](Installation).
2. [Create or adopt your first server](Quick-Start).
3. [Configure the manager and game](Configuration).
4. [Create and verify a backup](Backups-and-Restore).

Download from [GitHub Releases](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases). Choose the Windows-x64 ZIP for normal Windows use; FullSource is for building the application.

## Administration guides

| Task | Guide |
| --- | --- |
| Find controls and understand window/tray behavior | [GUI guide](GUI-Guide) |
| Run without a desktop or install a service | [Headless and Linux](Headless-and-Linux) |
| Connect another computer or use the browser view | [Remote access and API](Remote-Access-and-API) |
| Build and operate the container | [Docker](Docker) |
| Protect and recover worlds | [Backups and restore](Backups-and-Restore) |
| Install mods and understand loader requirements | [Mods and providers](Mods-and-Providers) |
| Manage players and guarded save edits | [Players and world tools](Players-and-World-Tools) |
| Schedule work and check alerts | [Automation and monitoring](Automation-and-Monitoring) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |
| Upgrade the app and matching service | [Updates and releases](Updates-and-Releases) |
| Manage accounts, credentials, and exposure | [Security](Security) |
| Understand or extend the code | [Architecture](Architecture) · [Contributing](Contributing) |
| Get a short answer | [FAQ](FAQ) |

## Important operating details

- Closing the desktop window sends it to the tray. **Exit** follows a shutdown workflow; review [GUI guide](GUI-Guide) before using it on a live host.
- A managed backup contains the save tree, not all server files, mods, manager configuration, or credentials.
- Some player actions need a supported provider. A visible control does not guarantee that your server can perform it.
- The browser view at `/web` is read-only, including for an Owner account.
- On v1.0.6.1, check for the Dashboard's older-service warning after upgrading. See [wrong-character troubleshooting](Troubleshooting#players-get-a-new-or-wrong-character).

MystTiq is an independent community project. Its code is MIT licensed; Palworld names and third-party artwork remain their owners' property.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [LICENSE](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/LICENSE)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs)
