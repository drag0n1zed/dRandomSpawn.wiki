## Configuration

The mod's configuration can be edited in the `dRandomSpawn.toml` file, located in your server's or instance's `config` folder.

---

### `MaxDistance`
This setting controls the maximum radius (in blocks) from the original spawn point where a new, random location will be chosen.

*   **Default:** `500`
*   **Range:** `1` to `10000`

---

### `MaxTries`
This is the number of times the mod will attempt to find a safe spawn location within the `MaxDistance` radius. If all attempts fail, the player will be sent to the default world spawn.

*   **Default:** `5`
*   **Range:** `1` to `20`

---

### `biome Blacklist`
A list of biome IDs where players should **not** be spawned. This is useful for preventing spawns in oceans, dangerous modded biomes, or any other area you wish to exclude.

*   **Default:** `["mod1:biome2", "mod3:biome4"]` (example placeholders)
*   **Format:** The list must contain strings in the format `"modid:biome_name"`.

Example:
```toml
"biome Blacklist" = ["minecraft:ocean", "minecraft:deep_ocean", "biomesoplenty:wasteland"]
```

---

### `block Blacklist`
A list of block IDs that a player should **not** spawn on top of. The mod checks the block directly under the player's feet.

*   **Default:** `["minecraft:magma_block", "minecraft:cactus", "minecraft:lava"]`
*   **Format:** The list must contain strings in the format `"modid:block_name"`.

Example:
```toml
"block Blacklist" = ["minecraft:magma_block", "minecraft:cactus", "minecraft:lava", "minecraft:sweet_berry_bush"]
```