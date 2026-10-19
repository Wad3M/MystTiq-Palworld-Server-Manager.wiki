# Contributing

Read the repository's [contribution guide](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/main/CONTRIBUTING.md), code of conduct and security policy before proposing a change.

## 🤝 Development credits

MystTiq Palworld Server Manager was built through a combination of hand-written code and AI-assisted development with **Claude by Anthropic** and **ChatGPT by OpenAI**. Thank you to both tools for their assistance throughout development, alongside the human creativity, problem-solving and hands-on coding that bring the project to life.

The project's maintainers remain responsible for reviewing, testing and maintaining the code and deciding what ships.

## Issues

Search existing reports first. Include the application and service versions, OS (and Linux desktop environment if relevant), action performed, expected/actual result and exact error text. Redact tokens, passwords, public addresses, private player identifiers and personal logs. Do not attach production save files to a public issue.

## Code workflow

1. Fork the repository and create a focused branch.
2. Preserve the current architecture and supported appearance modes, responsive layouts, tooltip/button standards and accessibility behavior.
3. Keep long operations off the UI thread. Validate paths and handle files disappearing during live saves.
4. Preserve backup, transaction and rollback safeguards for destructive operations. Do not add an unguarded save-write path.
5. Update relevant documentation and release notes; versioned changes also update `Directory.Build.props` as required by the project.
6. Run the supported root build sequence in PowerShell 7:

   ```powershell
   ./Build.ps1 Clean
   ./Build.ps1 Validate
   ./Build.ps1 All
   ```

7. Test the affected workflow with the game stopped/running where applicable, using disposable data for mutation tests.
8. Open a pull request explaining the behavior change, risks and test results.

Use the .NET 10 SDK. Packaging and native Windows helper prerequisites are described in [Installation](Installation). Do not commit generated `artifacts`, `bin` or `obj` directories. Repository acceptance scripts can start/stop servers and mutate test worlds; inspect their parameters and target paths before running them.

## Translations

The project welcomes native-speaker review of its eleven non-English draft translations. Report the language, page/dialog, version, current wording, proposed wording and intended meaning. Preserve placeholders such as `{0}` and `{1}`. Do not translate user-entered names or paths. Mention OS/fonts for missing CJK glyphs.

Catalogs are under `src/MystTiq.Desktop/Assets/i18n/`; the repository provides a text inventory and a translation review/export workflow.

## Wiki maintenance

The GitHub Wiki is a separate Git repository ending in `.wiki.git`. Keep page filenames stable, update Home and `_Sidebar` together, and check local page links. Cite a source revision for version-specific behavior and distinguish release assets from historical release-note files.

When updating a page, inspect both current implementation and release notes. Do not promote roadmap intentions or an old architecture note into a supported-feature claim. If a workflow is implemented but its acceptance evidence is incomplete, say so.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [CONTRIBUTING.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/CODE_OF_CONDUCT.md)
- [Build.ps1](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/Build.ps1)
- [docs/i18n/TRANSLATION_REVIEW.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/i18n/TRANSLATION_REVIEW.md)
