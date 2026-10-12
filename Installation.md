# Installation

## Choose a distribution

| Distribution | Use |
| --- | --- |
| `MystTiqPalworldServer_v1.0.6.1_Windows-x64.zip` | Windows desktop and matching headless service, with .NET included |
| `MystTiqPalworldServer_v1.0.6.1_FullSource.zip` | Developer source |
| `SHA256SUMS.txt` | Compare release ZIP checksums |
| Linux build from source | Linux desktop or headless deployment |
| Repository Docker recipe | Build a Linux service container yourself |

The v1.0.6.1 release inspected for this wiki has the three named release assets above. Do not look for a current MSI/setup executable, downloadable Linux asset, or a documented public container registry image in that release.

## Windows package

1. Open [v1.0.6.1](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.0.6.1) and read the release notes.
2. Download the Windows-x64 ZIP and `SHA256SUMS.txt` from the same release.
3. Optionally calculate the ZIP checksum in PowerShell and compare the complete value with its entry in the checksum file:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\MystTiqPalworldServer_v1.0.6.1_Windows-x64.zip
   ```

4. Extract the entire ZIP into an application folder. Keep `headless` beside `MystTiq.Desktop.exe`; it contains the matching service.
5. Run `MystTiq.Desktop.exe` and continue with [Quick start](Quick-Start).

Keep game data and backups outside the application folder so replacing the application does not replace your world. The manager's package includes .NET; the SDK is only needed for development. Palworld server files, SteamCMD, optional loaders, and save-tool dependencies are separate components. Use the setup/environment controls to inspect and install what the selected workflow requires.

## Build from source

Install the .NET 10 SDK and PowerShell 7. From the repository root:

```powershell
dotnet build PalworldServerManager.slnx -c Release
pwsh ./scripts/Package-GitHubRelease.ps1 -Runtime win-x64
```

For Linux:

```powershell
pwsh ./scripts/Package-GitHubRelease.ps1 -Runtime linux-x64
```

Packages are written under `artifacts/`. The packaging script refuses to replace an existing package of the same name. Use a fresh checkout or preserve the existing artifact before rebuilding.

After extracting a Linux package:

```bash
chmod +x MystTiq.Desktop headless/mysttiq-server
```

Windows native console capture additionally requires MSVC x64 and `scripts/Build-ConsoleProxy.ps1`. A public Windows package should include the helper; a source build can otherwise warn that it is omitted. Linux CJK display requires suitable fonts, such as Noto Sans CJK.

See [Headless and Linux](Headless-and-Linux) for service setup and [Docker](Docker) for container builds. The repository's Ubuntu reference environment is test evidence, not a hardware sizing recommendation or a guarantee for every Linux distribution.

## Existing installation

Follow [Updates and releases](Updates-and-Releases). Back up the world and configuration first, extract into a fresh application folder, preserve your configured data paths, and verify that the running service version matches the new desktop.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [scripts/Package-GitHubRelease.ps1](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/scripts/Package-GitHubRelease.ps1)
- [release-notes/v1.0.6.1.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/release-notes/v1.0.6.1.md)
- [docs/linux/TESTED_ENVIRONMENT.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/linux/TESTED_ENVIRONMENT.md)
