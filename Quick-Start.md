# Quick start

## Before starting

Decide whether you are creating a new world, adopting an existing server, or connecting to a service on another computer. For an existing world, stop the server and make an independent copy of its saves and configuration before changing management tools.

Keep the application, server installation, and backup locations distinct. A remote connection's server paths refer to the machine running the service.

## Local server

1. Start `MystTiq.Desktop.exe` from the extracted package.
2. Use the add/new-server flow and choose the local connection option. Local detection looks for a service and can start the packaged helper when appropriate.
3. For a new server, follow the wizard's choices for world source, server identity and ports, settings, installation directory, components/mods, and final confirmation. Start with a new unmodified world if this is your first deployment.
4. Review the actual installation directory at confirmation. If a configured folder already contains a server, the new-server workflow can choose a separate sibling directory; it is not permission to overwrite the existing world.
5. Use the setup/environment actions to install or verify required components. Allow the SteamCMD operation to finish and inspect any reported errors.
6. Review [Configuration](Configuration), including server name, passwords, game port, and any REST/RCON settings needed for administration.
7. Start the selected server. Wait for readiness and inspect the Dashboard and Console.
8. Connect a game client and verify the expected world. Once it has produced save data, create and verify a backup on the Backups page.

The wizard also exposes clone/import workflows. Those change world data: inspect their preview, target server, and safety-backup results before confirming. See [Players and world tools](Players-and-World-Tools).

## Adopt an existing server

Connect to the local service and use the existing-server/adoption workflow. Check the detected server root and save location rather than creating a new world over that installation. Avoid running the same server from both a manual launcher and MystTiq. Verify the world and player characters after the first managed start.

If a player unexpectedly receives a new character, stop repeated experiments and use the [v1.0.6.1 recovery steps](Troubleshooting#players-get-a-new-or-wrong-character).

## Remote service

The service must already be installed on the host. Configure authenticated HTTPS there, then add a remote connection using its service address and the appropriate credentials. Verify the certificate fingerprint through a trusted channel. See [Remote access and API](Remote-Access-and-API).

## Before inviting players

- Check the selected server tab and its game address.
- Use unique ports for multiple servers; do not confuse game UDP with the manager's API port.
- Verify a real player connection; a local readiness check does not prove internet reachability.
- Create a backup and retain an independent copy outside the host.
- Configure an alert destination if you rely on unattended operation, then check its delivery result.
- Close the window to leave it in the tray; understand the Exit workflow before using it.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs)
- [src/MystTiq.Desktop/Services/LocalManagementBootstrapper.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/Services/LocalManagementBootstrapper.cs)
- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
