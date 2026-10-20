# Frequently asked questions

## Do I need to install .NET to run the Windows download?

The packaged Windows-x64 ZIP includes .NET. Building from source needs the .NET 10 SDK and PowerShell 7.

## Is there a current setup installer?

The v1.1.4.0 release provides Windows and Linux ZIPs, a Docker image archive, FullSource ZIP and checksums. See [Installation](Installation). The old WPF application/installer was removed. Extract the whole ZIP and retain `headless`.

## Does closing the window stop my server?

No: closing sends the desktop to the tray. Exit follows a shutdown workflow that can stop the local helper's whole fleet. See [GUI guide](GUI-Guide).

## Can I manage a server on another PC?

Yes, through a MystTiq service configured for authenticated HTTPS. Use an authorized desktop connection and verify its certificate. See [Remote access](Remote-Access-and-API).

## Can I start or restore a server from the browser?

No. `/web` provides read-only status, players and backups. Its sessions cannot perform management writes even for an Owner.

## Is every Linux distribution or mod supported?

No universal compatibility claim is made here. Linux and Docker downloads are available in v1.1.4.0, with source builds also supported. Use native Linux components and verify your platform/provider combination.

## Is a backup a copy of my complete installation?

No. Managed ZIPs contain the save tree. Preserve game settings, mods, manager configuration/state and secrets separately. See [Backups](Backups-and-Restore).

## Can I back up a running server?

The backup service can read the save tree while running, but it does not promise a single atomic live snapshot. Stop gracefully for a controlled checkpoint. Restore requires the server stopped.

## Why does a new desktop still show an old service?

An existing service can continue running after app files are replaced. v1.0.6.1 detects the local version mismatch and offers **Update Service To This Version**. Verify the backend version after upgrading.

## Why can I not add a particular item or Pal?

Saved inventory edits cover supported plain stacks; dynamic-record items are excluded. A Pal-box add needs a suitable species already present in a Pal box, space, and valid player/guild data. Live commands can additionally require providers. See [Players and world tools](Players-and-World-Tools).

## Does the mod browser search every GitHub repository?

No. It browses releases from repositories you add. Source restrictions and archive checks still apply.

## Why is a setting or button disabled?

Possible reasons include role, server state, another operation, missing dependencies or unavailable provider support. Read its hint. Some actions, including the current desktop's whisper/promote commands, are not enabled.

## Is bandwidth control an operating-system rate limiter?

No. It adjusts game-level settings, not OS traffic shaping.

## Does the watchdog restart every hung process?

No. Frozen detection needs usable REST observations, a prior answer and sustained no-answer state. Unknown observations do not trigger it, and recovery is bounded. See [Automation](Automation-and-Monitoring).

## Where should I get help?

Start with [Troubleshooting](Troubleshooting), then search repository issues. Redact sensitive evidence. For security problems use the private reporting process described in [Security](Security).

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Distribution answers refreshed for [v1.1.4.0](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) on October 20, 2026. Other answers retain their v1.0.6.1 verification baseline; sources:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [src/MystTiq.HeadlessHost/HeadlessBackupService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessBackupService.cs)
- [src/MystTiq.HeadlessHost/InventoryEdits.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/InventoryEdits.cs)
- [src/MystTiq.HeadlessHost/PalBoxEdits.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/PalBoxEdits.cs)
