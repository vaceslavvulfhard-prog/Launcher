# KilmorRPG client pack publishing

The launcher downloads one versioned Modrinth-format client pack from the latest public GitHub Release:

`https://github.com/vaceslavvulfhard-prog/Launcher/releases/latest/download/KilmorRPG.mrpack`

No pack archive is currently published in this repository. Until a release contains this exact asset name, the launcher cannot complete its first installation and will show the download error instead of starting Minecraft with an incomplete mod list.

## Required pack properties

- Export the client pack as a standard Modrinth `.mrpack` archive.
- Set the Minecraft dependency to `1.21.1`.
- Set the Fabric Loader dependency to a version compatible with Minecraft `1.21.1`.
- Include only client-required mods in the `files` list. Server-only mods must not be sent to players.
- Put client configuration, resource packs, shader packs and other client overrides in the pack's `overrides` or `client-overrides` folders.
- Mark files required unless the launcher should ask the player to choose optional mods during a first install.

The launcher validates the Minecraft and Fabric versions after import. A pack that does not contain both will not be launched.

## Publish or update

1. Create a public GitHub Release in this repository.
2. Upload the exported `.mrpack` file and name the release asset exactly `KilmorRPG.mrpack`.
3. Publish the release (not just a draft or prerelease).

The existing launcher build uses the `releases/latest/download` URL, so publishing a newer release automatically makes the new pack available. Players do not need to download the pack manually.

## Update behaviour

The launcher uses the bundled Modrinth pack importer. It verifies downloaded files against the hashes in `modrinth.index.json` (SHA-512), avoids downloading unchanged files when updating an existing pack, applies client overrides, and removes pack-managed files that are no longer in the new version. Player saves are protected by the importer's built-in update handling.

Do not publish an empty/test pack as the production release. The asset must contain the actual client mods and configuration required by the server.
