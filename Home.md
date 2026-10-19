![MystTiq — Palworld Server Manager, fantasy island cover](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/mysttiq-cover.png)

# MystTiq Palworld Server Manager

MystTiq manages Palworld dedicated servers through a desktop application and a separate headless service. The service runs the operations and keeps persistent state; the desktop connects locally or remotely.

**Current release: v1.1.1.2 · Accepted baseline: v1.1.0.0.** 🚧 **v1.1.1.3 is in progress and unreleased**, addressing repository branches and pull requests. Follow [open pull requests](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/pulls) for progress; final release scope is still being prepared.

Windows and Linux x64 packages and a Docker image archive are available from [Releases](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2). This overview was refreshed on **October 19, 2026**; detailed guides retain their stated verification baselines. See [scope and verification](Documentation-Scope).

## 📸 Your server at a glance

![MystTiq v1.1.1.2 Dashboard with server controls and world status](https://raw.githubusercontent.com/Wad3M/MystTiq-Palworld-Server-Manager/35a220ebd0526bf9693085496443beb3b6422763/docs/images/01-dashboard.png)

*Verified v1.1.1.2 demo-server screenshot from the supplied FullSource archive. See the [GUI gallery](GUI-Guide#screenshots) for Players, Backups and MOD Library.*

## 🧭 Explore the wiki

| Get started | Day-to-day administration |
| --- | --- |
| [![Start here: install, connect, configure](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/start.svg)](Quick-Start) | [![Run your server: desktop, headless, monitoring](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/operate.svg)](GUI-Guide) |
| [Installation](Installation) · [Quick start](Quick-Start) · [Configuration](Configuration) | [GUI guide](GUI-Guide) · [Headless](Headless-and-Linux) · [Monitoring](Automation-and-Monitoring) |
| [![Protect your world: backups, recovery, security](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/protect.svg)](Backups-and-Restore) | [![Build and contribute: architecture, source, community](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/build.svg)](Contributing) |
| [Backups](Backups-and-Restore) · [Troubleshooting](Troubleshooting) · [Security](Security) | [Architecture](Architecture) · [Contributing](Contributing) · [FAQ](FAQ) |

## 🚀 Start here

1. [Install MystTiq](Installation).
2. [Create or adopt your first server](Quick-Start).
3. [Configure the manager and game](Configuration).
4. [Create and verify a backup](Backups-and-Restore).

Download from [GitHub Releases](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases). Choose the Windows-x64 ZIP for normal Windows use; FullSource is for building the application.

## 🧰 Administration guides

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

## 💡 Important operating details

- Closing the desktop window sends it to the tray. **Exit** follows a shutdown workflow; review [GUI guide](GUI-Guide) before using it on a live host.
- A managed backup contains the save tree, not all server files, mods, manager configuration, or credentials.
- Some player actions need a supported provider. A visible control does not guarantee that your server can perform it.
- The browser view at `/web` is read-only, including for an Owner account.
- After upgrading, check for the Dashboard's older-service warning. See [wrong-character troubleshooting](Troubleshooting#players-get-a-new-or-wrong-character).

## 🤝 Development credits

MystTiq Palworld Server Manager was built through a combination of hand-written code and AI-assisted development with **Claude by Anthropic** and **ChatGPT by OpenAI**. Thank you to both tools for their assistance throughout development, alongside the human creativity, problem-solving and hands-on coding that bring the project to life.

The project's maintainers remain responsible for reviewing, testing and maintaining the code and deciding what ships.

MystTiq is an independent community project. Its code is MIT licensed; Palworld names and third-party artwork remain their owners' property.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Overview, release status and screenshots refreshed for **v1.1.1.2** on October 19, 2026 using [release metadata](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2) and [README](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/35a220ebd0526bf9693085496443beb3b6422763/README.md). Earlier operational sources retained below:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [LICENSE](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/LICENSE)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.Exit.cs)
