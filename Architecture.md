# Architecture

MystTiq uses a headless-first architecture: server correctness and persistent operations belong to the service, while the desktop presents and invokes them.

```text
Avalonia desktop ───────┐
Read-only browser ─────┼── Management API / authentication / role checks
API clients ──────────┘                  │
                              MystTiq.HeadlessHost
                              fleet + per-server services
                                         │
                                  MystTiq.Core
                            lifecycle / paths / operations
                                         │
                     PalServer · SteamCMD · saves · providers
```

The CLI also invokes lifecycle/configuration/service operations directly. The browser is served by the same host but has a session-level write restriction.

## Main projects

| Project/area | Responsibility |
| --- | --- |
| `src/MystTiq.Desktop` | Avalonia UI, view models, connection profiles, themes, desktop-side mod catalogs |
| `src/MystTiq.HeadlessHost` | CLI entry point, Kestrel API, service composition, backup/player/mod/notification operations |
| `src/MystTiq.Core` | Shared models, platform services, lifecycle abstractions, validation and operation infrastructure |
| `native/MystTiqConsoleProxy` | Windows native console-capture helper |
| `scripts` | Build, packaging, deployment and acceptance tools |
| `deploy/docker` | Container build and persistent-data entrypoint |

The solution targets .NET 10. The former WPF application is historical; current desktop work belongs in the Avalonia project.

## Fleet and state

Schema 3 holds multiple server profiles. Each has its own server/SteamCMD/backup/runtime paths and native runtime kind. Shared fleet state lives beneath `FleetRoot`. The API maps explicit `/api/v1/servers/{id}` groups and keeps default-profile aliases for compatibility.

Profile scoping matters at every layer: a UI tab selects a connection/server, route authorization checks the scope, and operations use the selected profile's services. Direct CLI operations select `--server-id` or fall back to `default`.

## Operation safety

The coordinator prevents conflicting work such as concurrent world mutations. Backups have additional local serialization. Guarded edits issue expiring previews, check world hashes, take verified safety backups, journal operations, validate re-encoded results and replace files with rollback handling.

These are operation-specific guarantees. For example, normal ZIP backup creation directly reads the save tree; it should not be described as an atomic live-world snapshot.

## Supervision and integrations

Native Windows/Linux lifecycle implementations observe processes and readiness. Supervisors perform bounded recovery, with a REST responsiveness probe for frozen-server detection. Mods/providers can extend game administration; the core manager cannot assume every server exposes every capability.

The Docker recipe packages the Linux host and runs a native Linux server inside it. `ServerRuntimeKind` still has only `WindowsNative` and `LinuxNative`; the recipe does not add a generic Docker or Wine runtime provider.

## Where to trace behavior

Start with `Program.cs` for CLI and service construction, `LocalManagementApiHost.cs` for routes and role gates, `ServerProfileHost.cs` for per-profile composition, and the corresponding `Headless*Service.cs` for operations. Desktop behavior is in `MainWindowViewModel` and its partial files.

Architecture notes are valuable history but can describe superseded milestones. Verify behavior in current code before copying claims into documentation or changing an operation contract.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/Program.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/Program.cs)
- [src/MystTiq.HeadlessHost/LocalManagementApiHost.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/LocalManagementApiHost.cs)
- [src/MystTiq.HeadlessHost/ServerProfileHost.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/ServerProfileHost.cs)
- [src/MystTiq.Core/Models/HeadlessConfiguration.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Models/HeadlessConfiguration.cs)
- [PalworldServerManager.slnx](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/PalworldServerManager.slnx)
