## Configuration

The mod's configuration can be edited in the `dRandomSpawn.toml` file, located in your server's or instance's `config` folder.

---

### `MaxDistance`
This setting controls the maximum radius (in blocks) from the world spawn that a new player can be randomly teleported. This primarily applies to a player's very first join. Higher values may slightly increase the search time for a safe location.

*   **Default:** `500`
*   **Range:** `1` to `30000`

---

### `MaxTries`
This defines the maximum number of times the mod will attempt to find a safe spawn location within the `MaxDistance` radius. If all attempts fail, the player will be sent to the default world spawn.

*   **Default:** `10`
*   **Range:** `1` to `50`

---

### `useSpectatorLock`
If set to `true`, a player will be temporarily switched to spectator mode while the mod searches for a safe spawn location on their first join. This prevents them from moving and interacting with the world, and can also help hide world loading, providing a smoother transition.

*   **Default:** `true`
*   **Type:** Boolean (`true` or `false`)

---

### `biomeBlacklist`
A list of biome resource locations where new players are not allowed to spawn. This is useful for preventing spawns in oceans, dangerous modded biomes, or any other area you wish to exclude.

*   **Default:** (empty list) `[]`
*   **Format:** The list must contain strings in the format `"modid:biome_name"`.

Example:
```toml
biomeBlacklist = ["minecraft:ocean", "minecraft:deep_ocean", "biomesoplenty:wasteland"]
```

---

### `blockBlacklist`
A list of block resource locations that players cannot spawn directly on top of. The mod checks the block directly under the player's feet. This is useful for preventing spawns on dangerous blocks.

*   **Default:** `["minecraft:magma_block", "minecraft:cactus", "minecraft:lava", "minecraft:sweet_berry_bush"]`
*   **Format:** The list must contain strings in the format `"modid:block_name"`.

Example:
```toml
blockBlacklist = ["minecraft:magma_block", "minecraft:cactus", "minecraft:lava", "minecraft:sweet_berry_bush"]
```