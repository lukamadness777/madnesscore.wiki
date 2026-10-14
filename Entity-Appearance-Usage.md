# Entity Appearance — Usage

Register providers during common mod initialization. Providers are checked in priority order, with the most recently registered provider first.

## Read an appearance

Pass a loaded entity and the active server, or look it up by UUID across all loaded server levels:

```java
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearance;
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearanceApi;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerPlayer;

import java.util.Optional;
import java.util.UUID;

public final class AppearanceQueries {
    private AppearanceQueries() {}

    public static Optional<EntityAppearance> forPlayer(MinecraftServer server, ServerPlayer player) {
        return EntityAppearanceApi.getAppearance(server, player);
    }

    public static Optional<EntityAppearance> forLoadedEntity(MinecraftServer server, UUID entityId) {
        return EntityAppearanceApi.getAppearance(server, entityId);
    }
}
```

`getAppearance` returns `Optional.empty()` when no provider resolves the entity. The UUID overload searches loaded levels only; an unloaded entity or offline player cannot be found by that overload.

## Apply an appearance

The API tries providers in priority order and returns `true` when one reports that it applied the value. The `colorsOnly` factory accepts RGB integers and forces each color opaque; it sets `hairLength` to `null`.

```java
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearance;
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearanceApi;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerPlayer;

import java.util.UUID;

public final class AppearanceWrites {
    private AppearanceWrites() {}

    public static boolean recolor(MinecraftServer server, ServerPlayer player) {
        EntityAppearance appearance = EntityAppearance.colorsOnly(
                0xD19A7C, // skin
                0x493124, // hair
                0x478CCB  // eyes
        );
        return EntityAppearanceApi.setAppearance(server, player, appearance);
    }

    public static boolean recolorLoadedEntity(MinecraftServer server, UUID entityId,
                                              EntityAppearance appearance) {
        return EntityAppearanceApi.setAppearance(server, entityId, appearance);
    }
}
```

The UUID overload returns `false` if no loaded entity has that UUID or if no provider accepts the write. `new EntityAppearance(skinColor, hairColor, eyeColor, hairLength)` can carry a hair length; use the enum values `BALD`, `SHORT`, `MEDIUM`, or `LARGE`. The record constructor does not normalize color channels; pass ARGB values when constructing it directly.

## Implement and register a provider

This complete example adds a provider for Villagers. It keeps colors in an in-memory map to demonstrate the API contract; replace that map with the backing data and persistence methods of your entity or the other mod you integrate with.

```java
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearance;
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearanceApi;
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearanceProvider;
import net.minecraft.server.MinecraftServer;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.npc.Villager;

import java.util.Map;
import java.util.Optional;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

public final class ExampleVillagerAppearanceProvider implements EntityAppearanceProvider {
    public static final ExampleVillagerAppearanceProvider INSTANCE =
            new ExampleVillagerAppearanceProvider();

    private final Map<UUID, EntityAppearance> appearances = new ConcurrentHashMap<>();

    private ExampleVillagerAppearanceProvider() {}

    @Override
    public boolean supports(Entity entity) {
        return entity instanceof Villager;
    }

    @Override
    public Optional<EntityAppearance> resolve(MinecraftServer server, Entity entity) {
        if (!supports(entity)) {
            return Optional.empty();
        }
        return Optional.ofNullable(appearances.get(entity.getUUID()));
    }

    @Override
    public boolean apply(MinecraftServer server, Entity entity, EntityAppearance appearance) {
        if (!supports(entity)) {
            return false;
        }
        appearances.put(entity.getUUID(), appearance);
        return true;
    }

    public static void register() {
        EntityAppearanceApi.registerProvider(INSTANCE);
    }
}
```

Call `ExampleVillagerAppearanceProvider.register()` once from common initialization. Then use the API to write or resolve a value:

```java
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearance;
import dev.lukamadness.madnesscore.common.api.appearance.EntityAppearanceApi;
import net.minecraft.server.MinecraftServer;
import net.minecraft.world.entity.npc.Villager;

import java.util.Optional;

public final class ExampleVillagerAppearance {
    private ExampleVillagerAppearance() {}

    public static void updateVillager(MinecraftServer server, Villager villager) {
        EntityAppearance value = EntityAppearance.colorsOnly(0xC58A70, 0x332411, 0x009611);
        boolean applied = EntityAppearanceApi.setAppearance(server, villager, value);
        Optional<EntityAppearance> current = EntityAppearanceApi.getAppearance(server, villager);
    }
}
```

Because this provider is registered ahead of the built-in vanilla mob provider, it handles Villagers first. If it has no stored value, `resolve` returns empty and the built-in provider can supply its default colors. The sample map is not persisted and does not change Minecraft's render output; an integration should use the target system's real storage and rendering/sync paths.

## Provider rules

- `supports(Entity)` decides whether the provider is considered for that entity.
- `resolve(MinecraftServer, Entity)` returns `Optional.empty()` to let a lower-priority provider try.
- `apply(MinecraftServer, Entity, EntityAppearance)` defaults to `false`; return `true` only after the provider has accepted/applied the data.
- Provider order is reverse registration order because each provider is inserted at index zero.