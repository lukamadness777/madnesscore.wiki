# Dynamic Dimensions — Overview

`DynamicDimensionApi` (`dev.lukamadness.madnesscore.common.api.dimension`) abstracts the runtime creation and removal of server dimensions across Fabric and NeoForge. A caller supplies the dimension key and a `Supplier<LevelStem>`; MadnessCore creates a `ServerLevel`, updates server state, notifies clients about the dimension key, and provides scheduled removal.

> This API is server-only. Its methods require `MinecraftServer` and `ServerLevel`; clients only receive an internal update to their connection's set of known dimension keys. The API does not provide client-side dimension creation.

## Public surface

| Method | Purpose |
|---|---|
| `DynamicDimensionApi.get()` | Get the loader's installed implementation. |
| `getOrCreateLevel(MinecraftServer, ResourceKey<Level>, Supplier<LevelStem>)` | Return an existing server level for the key, or create/register it from the supplied stem. |
| `markDimensionForUnregistration(MinecraftServer, ResourceKey<Level>)` | Save and queue an existing non-vanilla level for removal at the loader's server tick hook. |
| `getLevelsPendingUnregistration()` | Return an immutable snapshot of queued level keys. The API has no method that lists all loaded dimensions. |

The static `setInstance(DynamicDimensionApi)` is public for platform bootstrap. Addons should use `get()` and should not replace the loader implementation.

## Lifecycle

Creation runs on the server: the implementation adds a `LevelStem` under the matching dimension key, constructs and inserts a `ServerLevel`, fires the platform's level-load hook, and sends an add-key update to connected clients that support MadnessCore's payload. If the key is already loaded, the existing `ServerLevel` is returned and the supplier is not used.

Removal is deferred. `markDimensionForUnregistration` immediately saves an existing level and adds its key to the pending set. At the end of a server tick, MadnessCore checks the removal event, moves players out, unloads and saves the level, removes its stem from the runtime dimension registry, and sends a remove-key update. Vanilla Overworld, Nether, and End keys are never queued.

## Loader behavior

Both loaders share the same dimension creation/removal algorithm in `AbstractDimensionManager`.

| Behavior | Fabric | NeoForge |
|---|---|---|
| Load/unload callbacks | Invokes Fabric `ServerWorldEvents.LOAD` / `UNLOAD`. | Posts NeoForge `LevelEvent.Load` / `LevelEvent.Unload`. |
| Removal tick | Runs at `ServerTickEvents.END_SERVER_TICK`. | Runs at `ServerTickEvent.Post` with `EventPriority.LOWEST`. |
| Mark server worlds dirty after map changes | No extra call in the Fabric implementation. | Calls `MinecraftServer.markWorldsDirty()` when the level map changes. |
| Client key update transport | Sends only when `ServerPlayNetworking.canSend` is true. | Sends only when the player's connection has the payload channel. |

See [Usage](Dynamic-Dimensions-Usage) for creation and removal examples, and [Limits](Dynamic-Dimensions-Limits) before relying on persistence or runtime edge cases.