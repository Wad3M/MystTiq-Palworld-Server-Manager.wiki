![An island world protected inside a luminous teal sphere — conceptual backup illustration](https://raw.githubusercontent.com/wiki/Wad3M/MystTiq-Palworld-Server-Manager/assets/world-backup.png)

# Backups and restore

## What a managed backup contains

The backup service creates `Palworld_<UTC timestamp>.zip` under the selected profile's `BackupRoot`, using the contents of its save tree (`Pal/Saved/SaveGames`). It does **not** archive the entire server installation, mods, game INI configuration, manager JSON, fleet/runtime state, or credentials.

For disaster recovery, preserve those separately and keep an independent backup copy outside the host. A local backup on the same disk does not protect against losing that disk.

## Create and verify

1. Select the intended server and open Backups.
2. Create a manual backup. If no save files exist yet, start and save a world first.
3. Confirm that the new archive appears and run the available verification action.
4. Record its timestamp, classification and world day when available.
5. Retain an independent copy before upgrades or destructive work.

Creation writes a temporary archive, checks readability, then moves it into place. It can be requested while a server runs, but the implementation archives files directly; it does not promise an atomic snapshot across simultaneous game writes. For a controlled recovery checkpoint, gracefully stop the server before backing up. Archive verification is not proof that the game will load the world; test recovery on a separate server when practical.

## Restore procedure

1. Notify players and stop the correct server. Also stop any instance started manually from the same server folder.
2. Choose the intended archive and verify it. Check the date and world day rather than relying on filename order alone.
3. Confirm the restore in the UI.
4. Wait for the final result before restarting. Check the reported restored world day and any leftover-folder warning.
5. Start the server and verify the expected world and player characters.

Restore refuses a running server, a conflicting world operation, an unreadable archive, or insufficient access to replace the save directory. If existing saves are present, a pre-restore safety backup must succeed first. The service extracts to a staging directory, moves the previous save tree aside, then swaps in the restored tree; failures during that swap trigger rollback handling.

If restoration succeeded but cleanup of the old copy failed, the result can name a leftover rollback folder. Do not treat this as a failed restore and repeat it blindly. Inspect the message and verify the world first.

## Classifications and retention

| Class | Typical purpose |
| --- | --- |
| Manual | Administrator-created checkpoint; also the fallback for unclassified archives |
| Scheduled | Routine automated backup |
| Emergency | Recovery-related checkpoint |
| Safety | Protection before a restore or guarded edit |

Routine retention defaults to **Scheduled** archives. Other classes participate only when explicitly selected. A candidate must be older than the age threshold and outside the newest retained count among the selected classes. The current code clamps the retained count to 1–1000 and age to 1–3650 days.

Preview cleanup first. It shows the exact files and space to reclaim. Apply uses a 15-minute preview token and checks that the inventory has not changed; if it has, preview again. Classification protects against default pruning, not deliberate deletion.

## Recovery problems

- **No save data:** confirm the profile and actual save path.
- **Stop PalServer first:** check for a manually launched process, not only the desktop's last-known state.
- **Access denied:** use the indicated save-folder access repair where appropriate; verify the service account owns the needed access.
- **Folder in use:** close the named process or handle and retry after it releases the directory.
- **Unexpected restore day:** verify the selected archive and current world; do not repeatedly overwrite it while investigating.

For save edits, see [Players and world tools](Players-and-World-Tools). For scheduled backups, see [Automation and monitoring](Automation-and-Monitoring).

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/HeadlessBackupService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessBackupService.cs)
- [src/MystTiq.HeadlessHost/SaveFolderAccess.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/SaveFolderAccess.cs)
- [release-notes/v1.0.0.4.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.0.4.md)
