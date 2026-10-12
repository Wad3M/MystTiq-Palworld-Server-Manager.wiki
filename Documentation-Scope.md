# Documentation scope and verification

This wiki was prepared on **October 11, 2026** from repository source revision **`57a75a31aea29a1a6eeb18d421151cfdf04208f3`**, the README, release notes, live GitHub release metadata and the existing wiki.

The v1.0.6.1 tag resolves to `828f9528539ed1bc78c2acd64ef4df636be75f6f`. The inspected revision differs from that tag only by README release-history cleanup; the application source is unchanged.

The existing wiki contained only an initial Home welcome message. The latest published release returned by GitHub was **v1.0.6.1**, with Windows-x64 ZIP, FullSource ZIP and `SHA256SUMS.txt`. The prior published stable release was v1.0.0.0; intermediate version notes exist in the source tree.

## Evidence policy

Each guide links to pinned source files so readers can inspect the implementation that supports it. Operational recommendations are guidance, not claims that this documentation author deployed or tested a production server.

No game server, container, save edit, restore, network exposure or acceptance suite was executed while authoring this wiki. Verification consisted of source/release inspection and documentation checks. Project-recorded test results are attributed to the repository rather than represented as fresh tests.

## Known distinctions retained in this wiki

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
