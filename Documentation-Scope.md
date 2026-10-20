# Documentation scope and verification

## 📅 October 20, 2026 — v1.1.4.0 refresh

Updated Home, sidebar, release history, installation and Docker downloads, FAQ distribution answers, GUI guidance, monitoring, troubleshooting and API release additions against [v1.1.4.0 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) and source revision `454557685deede82b21cc9a3e51f7ce6f0785595`. The official release is **v1.1.4.0**, not v1.1.4 or v1.1.3.0.

All five official assets were downloaded and matched GitHub's SHA-256 digests; the four package hashes also matched `SHA256SUMS.txt`. Windows desktop and headless executable metadata both report 1.1.4.0. The Docker manifest names `mysttiq-headless:1.1.4.0`; the Linux packaged notes identify v1.1.4.0. Screenshot links now point to the release revision; the Dashboard screenshot was visually checked for the version and Server update card.

The v1.1.1.3 dependency updates and v1.1.2.0 stop-reason/sign-in changes are documented as included changes based on the current source notes. This does not imply a separate published asset set for each intermediate version. The previous in-progress status is superseded.

This is a documentation and package-identity check, not an application, container or game-server acceptance run. Unchanged operational sections retain their explicitly dated earlier evidence.

## 📅 Historical October 19, 2026 refresh

The Home, release history, distribution instructions, FAQ distribution answers, Docker image examples, screenshot gallery and development credits were refreshed for **v1.1.1.2**, using [published release metadata](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2), source revision `35a220ebd0526bf9693085496443beb3b6422763`, and the supplied `MystTiqPalworldServer_v1.1.1.2_FullSource.zip`. GitHub lists Windows, Linux, Docker, FullSource and checksum assets. At that time, v1.1.1.3 was described as in progress; this status is superseded by the October 20 refresh.

The featured Dashboard, Players, Backups and MOD Library screenshots visibly show v1.1.1.2 and are byte-identical between the supplied archive and repository. Older screenshots were not added. Release history now lists v1.1.0.0 onward newest-first.

This was a documentation refresh, not a new acceptance run. Detailed operational pages and source citations retain their earlier baselines unless explicitly identified above. The historical observations below describe October 11, not the current release or a current audit of all features.

## 🗂️ Original October 11 baseline

This wiki was prepared on **October 11, 2026** from repository source revision **`57a75a31aea29a1a6eeb18d421151cfdf04208f3`**, the README, release notes, live GitHub release metadata and the existing wiki.

The v1.0.6.1 tag resolves to `828f9528539ed1bc78c2acd64ef4df636be75f6f`. The inspected revision differs from that tag only by README release-history cleanup; the application source is unchanged.

The existing wiki contained only an initial Home welcome message. The latest published release returned by GitHub was **v1.0.6.1**, with Windows-x64 ZIP, FullSource ZIP and `SHA256SUMS.txt`. The prior published stable release was v1.0.0.0; intermediate version notes exist in the source tree.

## Evidence policy

Each guide links to pinned source files so readers can inspect the implementation that supports it. Operational recommendations are guidance, not claims that this documentation author deployed or tested a production server.

No game server, container, save edit, restore, network exposure or acceptance suite was executed while authoring this wiki. Verification consisted of source/release inspection and documentation checks. Project-recorded test results are attributed to the repository rather than represented as fresh tests.

## Historical distinctions recorded on October 11

- Current manager schema is 3; the checked-in Linux example remains schema 2.
- Several Linux documents and scripts retain historical v0.3 headings even though current code implements later features.
- The mod browser's v1.0.5.0 refusal rules were expanded in v1.0.6.0 to allow additional layouts.
- Windows launcher fixes do not imply the Linux default argument list is identical.
- The Docker recipe is implemented, but there is no documented public image-registry address in the inspected release.
- A read-only browser exists; it is not a full browser administration UI.
- Inventory/Pal-box edits are constrained workflows, not arbitrary stat/item generation.
- Current source records outstanding validation for some scenarios: Xbox player discovery, a real Nexus install path, remote browser TLS acceptance and certain player-confirmed in-game edit checks. Later code availability should not be mistaken for universal acceptance evidence.
- Local archive verification is not an atomic live-save guarantee or proof of every in-game recovery outcome.

## Keeping the wiki current

For a later release, recheck release assets, CLI command parsing, configuration defaults/validation, route roles, desktop labels and destructive-operation guards. Update this baseline and affected pages together. Preserve stable page names and verify Home/sidebar links before publishing.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [README.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/README.md)
- [docs/architecture/v1.0.3.0-xbox-player-discovery.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.3.0-xbox-player-discovery.md)
- [docs/architecture/v1.0.3.0-packaging-and-read-only-access.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.3.0-packaging-and-read-only-access.md)
- [docs/architecture/v1.0.4.0-guarded-save-edits.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.4.0-guarded-save-edits.md)
- [docs/architecture/v1.0.5.0-mod-browser.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.5.0-mod-browser.md)
