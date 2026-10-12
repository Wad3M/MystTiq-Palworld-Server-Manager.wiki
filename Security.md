# Security

## Local and remote trust boundaries

The default service binds to loopback with authentication/TLS disabled. In that mode, local access is effectively fully trusted; it is not protection against other software or users on the same host. The desktop-owned sidecar explicitly uses this local mode.

Non-loopback configuration is rejected unless authentication and TLS are enabled. Use the enrollment workflow in [Remote access](Remote-Access-and-API), restrict access to intended administrators, and verify certificates. Do not forward the management API or game REST/RCON ports merely because players need the game UDP port.

## Accounts and roles

Roles are ordered **Viewer < Operator < Admin < Owner**, with route-level checks and optional server scope.

| Role | Typical responsibility |
| --- | --- |
| Viewer | Read permitted status and observations |
| Operator | Routine permitted lifecycle/operational actions |
| Admin | Configuration, mods and higher-impact server changes |
| Owner | Accounts, grants and fleet ownership-level administration |

This table is an overview; individual routes can require a higher role. Use the UI's role hint and server response as the authority. A scoped grant is restricted to its selected server. The legacy shared token has full-fleet Owner access, so use named accounts/scoped grants for routine team access.

An Owner can create/manage named accounts from Security. The service stores salted PBKDF2 password hashes and hashed session/principal tokens. Disabling an account or resetting its password ends its sessions. These measures do not replace filesystem protection for the service's stored state and bootstrap credentials.

Browser sessions are separately restricted to reads and logout; an Owner browser login is not a management console.

## Protect credentials and data

- Keep bearer tokens and certificate passwords in protected secret files, not embedded in `mysttiq.json`.
- On Linux, the documented expectation is mode 0700 for secret directories and 0600 for secret files, with ownership/access appropriate for the service account.
- Protect PFX private keys, service account state, webhook URLs, bot/email credentials and provider API keys.
- Windows desktop credentials use current-user DPAPI protection. The inspected non-Windows credential-store implementation does not persist those secrets; expect to re-enter them after restarting.
- Do not upload world saves or diagnostic exports without checking for private player information and secrets.

If a credential was exposed, revoke/rotate it. Deleting it from a later commit does not remove it from history.

## Mods and save operations

Archive path checks and host restrictions reduce installation risks but do not certify third-party code as safe. Use trusted sources and platform-compatible mods. Keep independent recovery copies before running mods or applying world changes. The guarded save-edit workflow uses a preview, stopped-server check, verified safety backup and validation; it is not blanket support for arbitrary save editing.

## Privacy

The project's privacy policy states that it collects no telemetry/analytics and sends no data to its authors. Operational connections still occur: component update checks, SteamCMD/game traffic, configured integrations, and public-address discovery. These reveal the connecting IP to the contacted provider under its policy. The Dashboard can use router discovery and an external public-IP service; “no telemetry” does not mean “never connects to the internet.”

## Report a vulnerability

Security fixes target the latest public release. Follow [SECURITY.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/main/SECURITY.md) and use GitHub private vulnerability reporting when enabled. Include affected version, reproduction, impact and redacted evidence. Do not post active credentials, private saves or exploitable details in a public issue.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [SECURITY.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/SECURITY.md)
- [PRIVACY.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/PRIVACY.md)
- [src/MystTiq.Core/Security/RbacModels.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Security/RbacModels.cs)
- [src/MystTiq.HeadlessHost/HeadlessUserAccountService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessUserAccountService.cs)
- [src/MystTiq.Desktop/Services/CredentialStore.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/Services/CredentialStore.cs)
- [src/MystTiq.HeadlessHost/LocalManagementApiHost.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/LocalManagementApiHost.cs)
