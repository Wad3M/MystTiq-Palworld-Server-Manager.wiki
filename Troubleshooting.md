# Troubleshooting

First record the desktop version, running service version, operating system, active profile and exact error. Use the Console, Doctor and Activity views to establish what happened. Do not repeatedly change several settings at once.

## Players get a new or wrong character

Use the current desktop and matching service, preserve world data and safety backups, and inspect the identity/player checks. The old **Like double-click** preset was removed in v1.1.1.0; instructions to select it apply only to historical versions.

Since v1.1.1.0, returning players sent to character creation receive recovery guidance, non-Steam accounts are covered, and **Players > Player IDs** can link an account to its character. Follow the displayed instructions and verify ownership before a guarded character move. See [Players and world tools](Players-and-World-Tools) and [v1.1.1.0 notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/454557685deede82b21cc9a3e51f7ce6f0785595/v1.1.1.0.md).

## Desktop cannot connect

- Confirm the selected address points to MystTiq, not the game's REST endpoint.
- For a package install, confirm the whole `headless` folder remains beside the desktop.
- Check whether another service already owns the API port and which version it is running.
- For remote access, inspect authentication, certificate trust/pin and firewall reachability.
- For Linux, inspect `systemctl status` and the journal for configuration or permission errors.

## Server does not start or becomes stuck

Check paths, executable/dependencies, disk space, port conflicts and a second manually launched server. Read the Console and Doctor finding before using a repair. If mods were changed, test the supported safe-start/mod-diagnostic workflow on a protected copy where appropriate.

A “ready” local process/port is not proof that internet clients can reach it. Verify the configured game UDP port, host firewall and router forwarding. Double NAT or provider-side NAT can prevent inbound access; a generic TCP port-check website does not verify a UDP game listener.

## SteamCMD reports Missing configuration

The Linux distribution implementation uses the Linux platform override for app `2394010`. Current installation logic also retries the specific first-install Missing configuration case after SteamCMD initializes. If it still fails, retain the exact SteamCMD log, verify network/disk/path permissions, and use the platform-specific generated `install-plan` to inspect the intended operation. `install-plan` itself does not download the server.

## Backup or restore fails

See [Backups and restore](Backups-and-Restore). Verify the profile, save data, free space, stopped state and file permissions. A manually launched PalServer can block restore even if the desktop thinks its managed process stopped. A cleanup warning after a successful restore should be read before another restore is attempted.

## Settings fail validation

Generate schema 3 with the current binary. The repository's schema-2 Linux example is historical. Check absolute paths, a `default` profile, unique IDs, literal API bind IP, valid port range and required TLS/authentication for remote binding. Use `config-validate` against the actual deployment file.

## A button is disabled or an action is forbidden

Read the role/capability/state hint. You may need a higher role, a supported provider, a stopped server, a fresh preview or completion of another operation. Browser sessions are intentionally read-only even for Owners. Whisper/promote are not enabled by the current desktop commands.

## Mods install but do not load

Check game/platform compatibility, UE4SS enabled/loaded state, installation layout and dependencies. LogicMods needs the relevant loader configuration; the installer warns rather than enabling `BPModLoaderMod` automatically. A PAK+script package has two parts. See [Mods and providers](Mods-and-Providers).

## Alerts never arrive or a frozen server never restarts

Inspect delivery history and pause/mute settings for alerts. For frozen detection, verify the game's REST configuration and whether it has answered at least once; unknown probe state does not trigger restarts. Inspect the recovery budget and any give-up alert.

## Browser sign-in or HTTPS fails

Use an existing named account and enable service authentication. Browser sign-in with authentication off is refused. A self-signed certificate accepted/pinned in the desktop may still be untrusted in the browser. Configure trust correctly rather than disabling verification globally.

## Report an issue

Search [existing issues](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/issues). Include versions, OS, exact steps, expected/actual behavior and redacted error text. Remove credentials, public addresses, private player identifiers and save files from public reports. Use the [Security](Security) process for vulnerabilities.

## Dashboard updates, stop reasons and multi-server warnings

- **Update Server unavailable:** check Admin permissions, the installed server and Steam build status, and whether a start, backup, mod change or save edit is already active.
- **Update failed:** inspect the card, notification and activity log. A backup or update failure stops the workflow and attempts to restart a previously running server; verify its actual state before retrying.
- **Unexpected stop:** inspect **Last stop** in Overall Health and the activity log. Stops recorded before v1.1.2.0 can lack a reason.
- **Another PalServer process:** v1.1.4.0 stops misidentifying another MystTiq-managed server as an unrelated process. A manually started PalServer at another path is still reported.
- **Startup points at an old folder:** turn **Start MystTiq when I sign in** off and on again after moving the application.


Source for these additions: [v1.1.4.0 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) and [v1.1.2.0 notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/454557685deede82b21cc9a3e51f7ce6f0785595/v1.1.2.0.md), reviewed October 20, 2026. Earlier sections retain the baselines below.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
- [src/MystTiq.HeadlessHost/HeadlessBackupService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessBackupService.cs)
- [src/MystTiq.HeadlessHost/HeadlessServerDistributionService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessServerDistributionService.cs)
- [CONTRIBUTING.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/CONTRIBUTING.md)
