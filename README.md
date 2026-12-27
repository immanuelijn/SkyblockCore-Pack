# SkyblockCore-Pack

The resource pack of SkyblockCore: 3D relics, minions, green sky island menus, and icons for the scoreboard and chat.

**[Download the newest pack](https://raw.githubusercontent.com/immanuelijn/SkyblockCore-Pack/main/969a539601bbdfe42f1c772b4a15c0a2e88d4540.zip)** (Minecraft Java 1.21.11 and newer)

SkyblockCore sends it to players by itself and makes it mandatory, there is nothing to set up.

## Use your own version

1. Unzip the pack, change what you like, and zip it again. `pack.mcmeta` must be at the top level of the zip.
2. Upload the zip somewhere with a direct download link.
3. Put the link in `url` in `plugins/SkyblockCore/features/pack/settings.yml` and run `/isadmin reload`. Players get it when they join, or with `/resourcepack`.

`force: false` in the same file lets players say no.

Each zip here is named after its SHA-1. Don't rename or delete them: every SkyblockCore jar looks for its own one.
