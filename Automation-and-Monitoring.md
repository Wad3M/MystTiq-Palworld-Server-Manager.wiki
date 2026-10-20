# Automation and monitoring

The headless service performs ongoing work; a disconnected desktop cannot substitute for a stopped service. Configure and verify the service before relying on scheduled operations or recovery.

## Scheduled work

MystTiq provides automation for routine server work, including scheduled backups and restarts. Configure the intended profile, review the schedule shown by the UI, and inspect the operation/activity results after the first run. Avoid overlapping a maintenance window with manual restore or save-edit work.

Time-of-day rules use **UTC** (`TimeOfDayUtc`), with optional day-of-week selection; interval rules use elapsed intervals. Convert your intended local time explicitly, including daylight-saving changes. The service also supports idle-empty triggers; those depend on observed player state rather than a fixed clock time.

Keep retention separate from successful backup creation: use the [retention preview](Backups-and-Restore#classifications-and-retention) and retain independent recovery copies.

## Crash recovery and frozen servers

The lifecycle supervisor has a recovery budget: by default 5 attempts in a 300-second window, with a 10-second backoff. Inspect [Configuration](Configuration) for the current fields.

The frozen-server watchdog is more specific than a simple process check. It probes the game's local REST API and only treats a server as frozen after it previously answered and then gives no answer for the configured interval while ready. A new process resets that observation. Any HTTP response, including an authorization error, counts as an answer for responsiveness.

If REST is disabled, its admin password is missing, or settings cannot be read, the result is unknown and does not count toward a frozen restart. Thus, a running process is not proof of a healthy game, and a configured timeout is not proof that the watchdog can observe your server.

`Lifecycle.UnresponsiveRestartSeconds` defaults to 180 when omitted/null; use 0 to disable, or at least 60 seconds. Repeated recovery can be suppressed when the budget is exhausted. Investigate the cause and alerts instead of indefinitely raising the restart limit.

## Notifications

Supported destinations include Discord, email and webhooks. Configure the destination and routing, send a test using the relevant UI action, then inspect actual delivery history. The current service records attempted sends and their result. Dashboard warnings identify failed last sends or configured channels without delivery for a week.

Distinguish an alert existing in MystTiq from successful delivery to an external service. Check mute/pause settings, endpoint credentials, connectivity and provider rejection details when a message is missing. Treat webhook URLs and bot/email credentials as secrets.

Discord bot control has separate configuration and authorization; receiving notifications does not automatically enable administrative commands.

## Host and server metrics

The UI includes CPU, memory, disk/network information and seven-day host history. Some server metrics depend on the game's APIs or providers. Missing data should be investigated rather than interpreted as zero usage.

Priority, eco mode, processor-core and bandwidth controls have platform/game-specific limits. The bandwidth feature changes game settings; it is not operating-system traffic shaping.

## Release additions through v1.1.4.0

Stopped-server status includes the last stop reason and time. Activity records distinguish desktop actions, Discord users, named automation rules, service shutdown and API callers. Interrupted stop requests now leave a **Server stop interrupted** record.

Optional start-at-sign-in is configured in Settings > Appearance and starts in the tray. A server running before shutdown can restart through recovery; one deliberately stopped stays stopped. Dashboard server updates execute on the service and continue without an open desktop; see [GUI guide](GUI-Guide).


Source for these additions: [v1.1.4.0 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) and [v1.1.2.0 notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/454557685deede82b21cc9a3e51f7ce6f0785595/v1.1.2.0.md), reviewed October 20, 2026. Earlier sections retain the baselines below.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/HeadlessAutomationService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessAutomationService.cs)
- [src/MystTiq.Core/Models/HeadlessConfiguration.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Models/HeadlessConfiguration.cs)
- [src/MystTiq.HeadlessHost/PalworldRestResponsivenessProbe.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/PalworldRestResponsivenessProbe.cs)
- [docs/architecture/v1.0.2.0-unattended-reliability.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.2.0-unattended-reliability.md)
- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
