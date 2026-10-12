# Players and world tools

The Players page combines online information, saved-player information and administrative tools. Bases describe places and workers; Guilds describe people, leaders and their bases. The world map shows available location data. Coverage depends on saves, online state and supported providers; a missing coordinate or name is not proof that the player or base does not exist.

## Routine player administration

Select the correct server and player identity before kicking, banning, unbanning or using other available actions. Steam IDs help distinguish accounts. Whitelist, temporary-ban and name-guard features have their own state and settings; review the action's result and Activity log.

The name guard treats names case-insensitively and supports reserved/blocked names. The identity guard is intended to catch a Steam player being mapped to a new character when the real character already exists. For the known launcher/service-version issue, follow [Troubleshooting](Troubleshooting#players-get-a-new-or-wrong-character).

Do not assume every displayed action is implemented for your provider: for example, the current desktop's whisper/promote commands are disabled. Live item/Pal commands and saved-world edits are different workflows.

## Guarded inventory edits

v1.0.6.1 includes adding/removing supported **plain item stacks** in a player's main saved inventory. It does not provide unrestricted creation of equipment, eggs or other items with their own dynamic records. An addable item must already be represented in the world as a plain stack.

Use the preview, inspect the item/count/player, stop the server, and confirm only the intended change. The service requires an unchanged world since preview, an operation lock, a fresh verified safety backup, and decode/edit/re-encode verification before replacing the world. A stale preview must be regenerated.

## Pal box edits

The Pal box workflow can add a copy of a species already present in a Pal box or remove an owned Pal from the selected player's box. It preserves game-written stats by copying an existing record rather than generating arbitrary stats.

It refuses a species with no suitable Pal-box example, a full box, a player with no guild, or a Pal in a party/base/another player's box. The linked world, slot and guild records are verified together. Preview tokens are single-use and expire after 15 minutes; the server must be stopped and the world must still match the preview.

## World operations

World import/clone, player recovery/copy/deletion, character migration and base/guild ownership tools are specialized workflows. Read the complete preview and target identity before confirming. Keep an independent backup, stop any instance using the affected world, and never use a live production world as a disposable experiment.

After any save change, start the intended server, verify the result in game, and retain the safety backup until the community confirms the world is correct. A successful file verification is valuable evidence but does not replace player validation across every game/platform combination.

The repository still records outstanding acceptance evidence for some combinations, including Xbox discovery and certain in-game edit/provider checks. See [Documentation scope](Documentation-Scope); do not infer universal platform support from the presence of a button.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/InventoryEdits.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/InventoryEdits.cs)
- [src/MystTiq.HeadlessHost/HeadlessInventoryEditService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessInventoryEditService.cs)
- [src/MystTiq.HeadlessHost/PalBoxEdits.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/PalBoxEdits.cs)
- [src/MystTiq.HeadlessHost/HeadlessPalBoxEditService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessPalBoxEditService.cs)
- [src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/ViewModels/MainWindowViewModel.cs)
