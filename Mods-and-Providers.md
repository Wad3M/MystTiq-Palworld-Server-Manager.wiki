# Mods and providers

Use **MODs** to inspect installed components and **MOD Library** to find/install archives. Stop the selected server before changing loaded files and create a recovery checkpoint first. A mod's compatibility still depends on the game version, platform, loader and the mod itself.

## Source browser

| Source | Scope and limitations |
| --- | --- |
| Downloads / selected folders | Finds suitable local ZIPs; `.7z`/`.rar` are not equivalent supported install ZIPs |
| Thunderstore | Palworld package catalog; incompatible layouts/tools may be refused |
| CurseForge | Uses the user's key; some files are available only through its website |
| GitHub | Release assets from repositories you explicitly add; not an unrestricted repository search |
| Nexus Mods | Uses the user's account/key; download behavior depends on account/provider policy |

Sources are queried from the desktop. The downloaded archive is sent to the service, which repeats the archive checks. Install is an administrative operation and requires confirmation; finding a result does not install it.

On Windows, the optional Nexus `nxm://` handler is registered only when requested. If another application owns that handler, review the prompt before replacing it. Receiving an `nxm://` link fills the Nexus workflow; installation still waits for confirmation.

## Supported archive layouts

Current code recognizes ordinary PAK mods, UE4SS roots with `Scripts/main.lua` or `dlls/main.dll`, LogicMods PAK packages, and a PAK combined with one UE4SS script root. The latter two were added after the initial v1.0.5.0 browser, so its historical refusal list is not the final v1.0.6.1 behavior.

LogicMods packages are placed below `Pal/Content/Paks/LogicMods/<package>`. A PAK plus scripts installs as two parts; the MODs page exposes those parts separately for removal/rollback. Both game-folder layouts require UE4SS. If `BPModLoaderMod : 1` is absent from `mods.txt`, the result warns that LogicMods will not load; MystTiq does not silently enable it.

Unsafe paths, executable/script installer payloads, inappropriate loader DLL packages, unsupported shimloader layouts and ambiguous multi-mod archives can be refused. Do not bypass an archive rejection by renaming it: read the reason and use the appropriate component-specific workflow. The download/service size limit is 512 MB.

## Loaders and providers

PalDefender and the UE4SS loader have their own status/version and enable controls. When UE4SS is disabled, dependent UE4SS mods are marked as not loading. Use the component's dedicated update/install action instead of treating every loader ZIP as an ordinary mod.

Provider-backed player actions, kits, item/Pal tools and teleports are only usable when the server reports a supported capability. A mod listing or enabled file is not proof that it loaded or supplies a particular command. Check status, logs and the action's reason when disabled.

## Safe change workflow

1. Back up saves and preserve the current mod/configuration files separately.
2. Stop the selected server and install one change at a time.
3. Read the detected layout, dependencies and confirmation preview.
4. Start and inspect load status and logs; test with a client.
5. If startup fails, use the available safe-start/mod diagnostic workflow or restore the prior mod snapshot. Keep save rollback separate from mod rollback.

A rollback snapshot is not an assurance that an older mod can load a world already changed by a newer mod. Test on a copied world when compatibility is uncertain.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.Core/Services/ModArchivePlanner.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Core/Services/ModArchivePlanner.cs)
- [src/MystTiq.Desktop/Services/ModSources.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.Desktop/Services/ModSources.cs)
- [src/MystTiq.HeadlessHost/HeadlessModManagementService.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/HeadlessModManagementService.cs)
- [docs/architecture/v1.0.6.0-pal-box-and-mod-layouts.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.6.0-pal-box-and-mod-layouts.md)
