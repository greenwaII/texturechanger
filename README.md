# texturechanger

[Download the latest Windows executable](https://github.com/greenwaII/texturechanger/raw/refs/heads/main/texturechanger.exe)

## Version 1.7.4

- Solid Colors flattens recognized BedWars textures to their original RGB colors. Gray Colors deliberately uses grayscale.
- A local cache catalog recognizes 169 block texture fingerprints. Shop textures can be recognized by the bundled reference or marked manually in the cache browser.
- Unknown cached textures are excluded by default, including effects and trims. You can label additional block or shop textures or mark any texture Protected.
- Texture changes use the existing backup and restore workflow. No executor, connector, MCP server, or live client integration is required.
- FastFlags JSON editing, file and clipboard import, export, validation, and backups.
- FastFlags now detect the running or newest installed Windows player and write ClientAppSettings.json beside RobloxPlayerBeta.exe. A saved preset is retained for updates.
- The maximum FPS field accepts custom values, including 500, and an Unlimited preset (9999). It waits for the player to close, saves the request to Roblox's settings file, and checks the saved value. Roblox may reset values above its supported 240 FPS limit.
- Gray Sky flattens the six bundled sky textures and any manually marked custom sky faces, with original texture backups.
- The existing sound search, preview, replacement, and restore tools and cached-material browser remain available.

Join BedWars and let the map and shops load once. Scan the local Roblox cache, select the texture categories you want, and click Solid Colors or Gray Colors. Rejoin Roblox to see the cached changes.

Use View cached textures to preview unrecognized textures and mark additional blocks, shopkeepers or custom sky faces. Protected and unrecognized textures are excluded from automatic changes. Use Restore textures to recover backed-up originals. Cache entries that Roblox replaces or clears may need a fresh scan and apply.

The app has three tabs: Textures, Sounds, and FastFlags. Default Roblox material options are on the Textures tab.

Restart Roblox after saving FastFlags or applying the sky mode. The live client applies Roblox's [official FastFlag allowlist](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569). A custom 500 FPS value is outside Roblox's supported options and may be reset by the client.
