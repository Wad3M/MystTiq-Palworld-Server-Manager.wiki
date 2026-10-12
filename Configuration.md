# Configuration

MystTiq has separate manager, game, and desktop settings. Editing one does not automatically change all three.

| Layer | Contents | Where to work |
| --- | --- | --- |
| Manager configuration | API listener, secret-file paths, lifecycle policy, server profiles, runtime paths | Service configuration / `mysttiq.json` |
| Palworld configuration | Gameplay options, server identity, administration settings | Desktop Configuration page / `PalWorldSettings.ini` |
| Desktop preferences | Connections, appearance, language and saved credentials | Desktop settings and per-user storage |

## Manager configuration paths

- Windows default: `%ProgramData%\MystTiqPalworldServer\mysttiq.json`.
- Linux default: `/etc/mysttiq/mysttiq.json`.
- An explicit `--config <path>` selects another file. The desktop or a deployed service can therefore use a different location; inspect the effective configuration before editing.

The current schema is **3**, with a `Servers` array and `FleetRoot`. `config/mysttiq.linux.example.json` in the repository is a **schema-2 legacy example**; generate a current file with the binary instead of copying that example as a complete modern configuration.

From the Linux headless executable's directory:

```bash
./mysttiq-server config-write-default --config /path/to/mysttiq.json
./mysttiq-server config-show --config /path/to/mysttiq.json
./mysttiq-server config-validate --config /path/to/mysttiq.json
```

Replace `/path/to` with a writable deployment directory. On Windows use `.\headless\mysttiq-server.exe` from the application folder. `config-write-default` refuses an existing file unless `--overwrite` is supplied; do not add that flag to an upgrade procedure. `config-migrate` persists a supported older configuration in the current schema. Preserve a copy first.

## Current manager fields

Property names are read case-insensitively; generated files use the model's property names.

| Field | Meaning / current default |
| --- | --- |
| `SchemaVersion` | `3` |
| `Api.Enabled` | `true` |
| `Api.BindAddress` | Literal IP, default `127.0.0.1` |
| `Api.Port` | `8213`; accepted range 1024–65535 |
| `Api.Authentication.Enabled`, `TokenFile` | Authentication switch and absolute secret-file path |
| `Api.Tls.Enabled`, `CertificatePath`, `CertificatePasswordFile` | TLS switch and absolute PFX/password-file paths |
| `Lifecycle.StartupTimeoutSeconds` | `90` |
| `Lifecycle.StopTimeoutSeconds` | `30` |
| `Lifecycle.ServicePollSeconds` | `5` |
| `Lifecycle.RecoveryBackoffSeconds` | `10` |
| `Lifecycle.MaximumRecoveryAttempts` | `5` |
| `Lifecycle.RecoveryWindowSeconds` | `300` |
| `Lifecycle.UnresponsiveRestartSeconds` | Omitted/null means 180; `0` disables; other values must be at least 60 |
| `Servers` | At least one profile; must include ID `default`; IDs unique ignoring case |
| `Servers[].Id`, `Name` | Stable profile identifier and display name |
| `Servers[].ServerRoot`, `SteamCmdPath`, `BackupRoot`, `RuntimeRoot` | Absolute paths on the service host |
| `Servers[].LaunchArguments` | Nonempty argument list; review platform-specific launch behavior |
| `Servers[].Runtime` | `WindowsNative` or `LinuxNative` |
| `FleetRoot` | Absolute shared-state directory |
| `FleetStaggerSeconds` | Default `5`, cannot be negative |

Non-loopback listeners require both authentication and TLS. Leave secret values in protected files, not in JSON. See [Security](Security).

## Default directories

| Purpose | Windows built-in default | Linux built-in default |
| --- | --- | --- |
| Server | `C:\GameServers\Palworld\Server` | `/opt/mysttiq/palserver` |
| SteamCMD | `C:\GameServers\Palworld\SteamCMD\steamcmd.exe` | `/opt/mysttiq/steamcmd/steamcmd.sh` |
| Backups | `C:\GameServers\Palworld\Server\Backups` | `/opt/mysttiq/backups` |
| Runtime | `%ProgramData%\MystTiqPalworldServer\runtime` | `/opt/mysttiq/runtime` |
| Fleet | `%ProgramData%\MystTiqPalworldServer\fleet` | `/opt/mysttiq/fleet` |

These are defaults, not required locations. The container deliberately places all persistent data under `/data`.

## Palworld settings and ports

Game settings normally live below `<ServerRoot>/Pal/Saved/Config/WindowsServer/` or `LinuxServer/`. Use the Configuration page to review, save, import, or export settings. Keep a copy before bulk changes and restart the game server when required for settings to take effect.

| Port | Purpose |
| --- | --- |
| UDP 8211 | Default game listener |
| TCP 8213 | MystTiq management API; HTTP locally or HTTPS when secured |
| TCP 8212 | Common Palworld REST API port, separate from MystTiq |

Actual game/REST/RCON ports follow your game settings. Give each local server its own ports and data directories. Exposing the game port does not require exposing administration services to everyone.

## Launcher and platform differences

Use **Server > Launcher** for launch settings. For the Windows wrong-character issue, v1.0.6.1 recommends **Like double-click**, then **Save Launcher Settings** and a restart. Its presets no longer add the implicated logging switches. The Linux configuration model still has Linux-specific arguments, including `-unattended` and `-log`; do not apply Windows launch assumptions to Linux by copying an entire argument list.

Stop conflicting management processes before manual configuration edits. Validate the file, restart/reload the relevant service as appropriate, and confirm the effective settings and selected profile afterward.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.Core/Models/HeadlessConfiguration.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Models/HeadlessConfiguration.cs)
- [src/MystTiq.Core/Services/HeadlessConfigurationService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Services/HeadlessConfigurationService.cs)
- [src/MystTiq.HeadlessHost/Program.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/Program.cs)
- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
