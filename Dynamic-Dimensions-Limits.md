# Dynamic Dimensions — Limits

`DynamicDimensionApi` performs runtime mutations to the server's dimension registry and level map. It is not a general persistent dimension-registration system; understand the lifecycle below before relying on it.

## Persistence and restart

- `getOrCreateLevel` does not save a declaration for the next server start. Your addon must recreate dynamic dimensions when the server starts or when its relevant world data is loaded.
- The creation call supplies a `LevelStem`; MadnessCore uses the Overworld seed and `DerivedLevelData` based on Overworld data when constructing the level. The API does not expose separate seed, level-data, or storage settings.
- The new level is saved through the world's normal level storage, but that alone does not persist the runtime dimension-registry entry across restarts.

## Creation constraints

- `getOrCreateLevel` must be called on the server. It returns an already-loaded level for an existing key and then ignores the supplied `dimensionFactory`. It does not reject a reserved key; if the vanilla level is already loaded, that existing level is returned.
- The API has no separate method to list or query loaded dimensions; use `MinecraftServer#getLevel` for a key lookup. `getLevelsPendingUnregistration` only reports a snapshot of queued removals.
- The implementation expects the runtime `LEVEL_STEM` registry to be a `MappedRegistry`; otherwise creation throws `IllegalStateException`. It forcibly unfreezes that registry to add the stem. This runtime registry mutation can conflict with other mods or fail if the target stem key is already occupied.
- Creation sends clients the new dimension key, not a serialized `LevelStem` or a new client-side `ServerLevel`. Only connected clients that have MadnessCore's payload channel receive the update.
- `setInstance` is exposed for loader bootstrap and should not be replaced by addons. Calling `get()` before the loader installs its implementation throws `IllegalStateException`.

## Removal behavior and failure cases

- `markDimensionForUnregistration` immediately calls `save` for an existing non-vanilla level, then defers unloading until the end-of-tick hook. It silently ignores missing levels and vanilla Overworld, Nether, and End keys.
- Before removal, the shared implementation fires `UnregisterDimensionEvent`. A listener can veto removal. Vetoed keys are removed from the pending set rather than automatically retried; the addon must queue the request again if appropriate.
- Players in a removed level are teleported to their respawn dimension when it remains available, or to the Overworld as fallback. A respawn point targeting any key in the removal batch is cleared and reset to the Overworld.
- If the runtime stem registry is no longer a `MappedRegistry`, or the composite registry access is no longer an `ImmutableRegistryAccess`, removal logs a warning and aborts the unload pass. Because the pending set has already been drained, those keys are not automatically retried.
- The pending-key result is an immutable snapshot, not a live view. The API does not offer cancellation or direct status callbacks for a queued removal.

## Fabric / NeoForge differences

The core algorithm is shared, but loader hooks differ:

- Fabric fires `ServerWorldEvents.LOAD` and `UNLOAD`; NeoForge posts `LevelEvent.Load` and `LevelEvent.Unload`.
- Fabric processes pending removals at `ServerTickEvents.END_SERVER_TICK`. NeoForge uses `ServerTickEvent.Post` at `EventPriority.LOWEST` and obtains the server through `ServerLifecycleHooks`.
- NeoForge additionally calls `MinecraftServer.markWorldsDirty()` when the server level map changes; Fabric's implementation has no corresponding extra call.
- Both implementations send the same add/remove key payload only to clients whose connection supports it, using their respective loader networking APIs.

The API itself is server-side on both loaders; there is no client-side create, query, or remove method.