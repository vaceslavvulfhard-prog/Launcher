# KilmorRPG launcher

This branch contains the dedicated KilmorRPG launcher. It reuses the established Minecraft runtime and the native Modrinth pack importer while replacing the player-facing start screen.

## Home screen

- Dedicated KilmorRPG start screen instead of the visible Prism instance browser.
- Left navigation for Play, News, Profile and Settings.
- Local player nickname entry and server address.
- Bottom version/build panel and large Play control.
- Amethyst/stone styling and the bundled scene background resource.

## One-click setup and play

The player enters a local nickname once. Pressing Play downloads and imports the current `KilmorRPG.mrpack` release, creates or updates the dedicated KilmorRPG profile, verifies that the pack contains Minecraft 1.21.1 and Fabric before committing the new/update profile, then creates/reuses a matching local Offline account and launches the game against the configured server.

The local Offline account is saved in the launcher's account list and selected as the default profile. This prevents a clean installation with no Microsoft/Ely.by account from falling into demo mode.

Pack updates are performed before launch. The Modrinth pack format supplies file hashes and the existing importer verifies downloaded files (SHA-512), downloads changed files, preserves unchanged managed files, applies client overrides and removes files that were part of the previous managed pack but are no longer present.

## Client pack publication is still pending

The pack URL is configured as:

`https://github.com/vaceslavvulfhard-prog/Launcher/releases/latest/download/KilmorRPG.mrpack`

There are currently no published GitHub Releases in the repository. The first public release must include the real client pack asset named exactly `KilmorRPG.mrpack`. Until that asset exists, a clean installation cannot download the pack and will stop rather than launch an incomplete client.

See [kilmorrpg-pack/README.md](../../kilmorrpg-pack/README.md) for the required pack format and release steps.

## Windows packaging and verification

The Windows setup executable is configured as `KilmorRPG-Setup.exe` and the default install directory is KilmorRPG. The internal executable currently retains the upstream ElyPrismLauncher binary name while the display name is KilmorRPG.

The latest source changes still need a Windows CI build and a clean-install test. No new installer binary has yet been verified.
