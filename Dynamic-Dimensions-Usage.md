# Dynamic Dimensions — Usage

Use the API from server-side code after MadnessCore's platform initialization. Build a `ResourceKey<Level>` for the dimension, provide a `Supplier<LevelStem>`, and retain the returned `ServerLevel` if you need it.

## Create or retrieve a dimension

This example reuses the world's Overworld stem as a minimal, concrete `LevelStem` source. For a distinct dimension, provide your own configured `LevelStem` instead.

```java
import dev.lukamadness.madnesscore.common.api.dimension.DynamicDimensionApi;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceKey;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.dimension.LevelStem;

public final class ExampleDimensions {
    private static final ResourceKey<Level> MOON = ResourceKey.create(
            Registries.DIMENSION,
            ResourceLocation.fromNamespaceAndPath("examplemod", "moon")
    );

    private ExampleDimensions() {}

    public static ServerLevel createOrGet(MinecraftServer server) {
        ResourceKey<LevelStem> overworldStemKey = ResourceKey.create(
                Registries.LEVEL_STEM,
                Level.OVERWORLD.location()
        );
        LevelStem stem = server.registryAccess()
                .registryOrThrow(Registries.LEVEL_STEM)
                .getOrThrow(overworldStemKey);

        return DynamicDimensionApi.get().getOrCreateLevel(server, MOON, () -> stem);
    }
}
```

`getOrCreateLevel` is idempotent for a loaded key: later calls return the existing `ServerLevel` and do not evaluate the supplied factory. The `LevelStem` is the vanilla dimension configuration (dimension type and chunk generator); creating a different world requires supplying the configuration your addon intends to use.
To check whether a key is currently loaded, use the server's vanilla lookup; it returns `null` when absent:

```java
ServerLevel moon = server.getLevel(MOON);
if (moon != null) {
    // The dimension is currently loaded.
}
```

## Schedule a dimension for removal

Removal is queued and processed by MadnessCore's server tick hook; this method does not synchronously unload the level.

```java
import dev.lukamadness.madnesscore.common.api.dimension.DynamicDimensionApi;
import net.minecraft.server.MinecraftServer;

public static void removeMoon(MinecraftServer server) {
    DynamicDimensionApi.get().markDimensionForUnregistration(server, MOON);
}
```

You may inspect a snapshot of queued keys:

```java
var pending = DynamicDimensionApi.get().getLevelsPendingUnregistration();
if (pending.contains(MOON)) {
    // The removal is queued, not necessarily completed yet.
}
```

If the level does not exist, the request is ignored. The API also ignores attempts to queue the vanilla Overworld, Nether, or End. A later tick removes queued dimensions unless the removal event vetoes them; see [Limits](Dynamic-Dimensions-Limits) for what happens to players and failed removals.

## Server-side use only

Call these methods from server code with the active `MinecraftServer`. Do not call them from client initialization or client-only code. MadnessCore sends connected clients an internal packet that adds or removes the key from the connection's known dimension set; that packet is not a public client API for constructing a level.