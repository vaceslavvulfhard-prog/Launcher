# KilmorRPG launcher

This branch contains the dedicated KilmorRPG launcher work. It reuses the existing Minecraft runtime and packaging pipeline while replacing the player-facing start screen.

## Home screen

- Dedicated KilmorRPG start screen instead of the visible Prism instance browser.
- Left navigation for Play, News, Profile and Settings.
- Top-right active profile and server address.
- Bottom version/build panel and large Play control.
- Existing scene art is loaded by the current Qt resource bundle when the CI artwork asset is available.

## First-run profile

Pressing the main Play control checks for a dedicated KilmorRPG profile. If it is missing, the launcher creates one using Minecraft 1.21.1 and a Fabric loader version compatible with that Minecraft version. The user does not need to choose a game version or mod loader manually.

The profile bootstrap is implemented using the launcher's existing task and version metadata systems.

## Not finished yet

- Client modpack synchronization is not implemented. Launch is deliberately blocked until the correct mods and configuration have been synchronized.
- The versioned pack manifest and a stable download location still need to be connected.
- Windows build verification against the latest source changes is pending.
- The original background asset is fetched by the build workflow from its configured Google Drive asset; the workflow still needs a fresh successful run to verify it.

## Implementation stages

1. Dedicated KilmorRPG home screen — source changes committed.
2. Automatic Minecraft 1.21.1 + Fabric profile creation — source changes committed.
3. Versioned modpack manifest, file downloads, SHA-256 verification and stale-file cleanup — pending.
4. Windows installer build and clean-install testing — pending.
