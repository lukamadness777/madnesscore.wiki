[Home](Home) › Identity API › [Overview](Identity-Overview) › **Species**

# Identity API — Species

A `Species` is the base identity type. Definitions are registered through `SpeciesApi` during common mod initialization; a player's selected Species is stored server-side.

## Register a Species

```java
import dev.lukamadness.madnesscore.common.api.species.Species;
import dev.lukamadness.madnesscore.common.api.species.SpeciesApi;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;

ResourceLocation saiyanId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan");
Species saiyan = SpeciesApi.speciesBuilder(saiyanId)
        .displayName(Component.translatable("species.examplemod.saiyan"))
        .humanLike(true)
        .weight(1.0)
        .noBloodlineWeight(0.0)
        .register();
```

`displayName` defaults to `Component.translatable("species.<namespace>.<path>")`. Builder defaults are `humanLike(true)`, `weight(1.0)`, and `noBloodlineWeight(0.0)`. The direct form is `SpeciesApi.createSpecies(ResourceLocation id, Component displayName, boolean humanLike, double weight, double noBloodlineWeight)`.

## `SpeciesApi` methods

| Method | Behavior |
|---|---|
| `createSpecies(ResourceLocation, Component, boolean, double, double)` | Registers and returns a Species. |
| `speciesBuilder(ResourceLocation)` | Creates a `SpeciesBuilder`; `register()` returns the Species. |
| `speciesExists(ResourceLocation)` | Checks definition registration. |
| `getSpeciesDefinition(ResourceLocation)` | Returns the definition, falling back to built-in Human for an unknown ID. |
| `getAllSpecies()` | Returns an unmodifiable map of definitions. |
| `human()` | Returns the built-in Human Species. |
| `getSpecies(MinecraftServer, UUID)` / `getSpecies(ServerPlayer)` | Reads stored Species; missing/unknown IDs resolve to Human. |
| `isSpecies(MinecraftServer, UUID, ResourceLocation)` / `isSpecies(ServerPlayer, ResourceLocation)` | Compares the resolved Species ID. |
| `isHumanLike(MinecraftServer, UUID)` / `isHumanLike(ServerPlayer)` | Checks the resolved Species flag. |
| `hasStoredSpecies(MinecraftServer, UUID)` | Checks whether a Species ID is stored; does not generate an identity. |
| `setSpeciesRaw(MinecraftServer, UUID, ResourceLocation)` | Stores only Species, without identity revalidation. See warning below. |
| `onSpeciesChange(SpeciesChangeListener)` | Listens only for calls to `setSpeciesRaw`; normal Identity changes do not invoke it. |

Example server-side lookup:

```java
import dev.lukamadness.madnesscore.common.api.species.Species;
import dev.lukamadness.madnesscore.common.api.species.SpeciesApi;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.MinecraftServer;
import java.util.UUID;

static Species readSpecies(MinecraftServer server, UUID playerId, ResourceLocation saiyanId) {
    boolean hasStoredValue = SpeciesApi.hasStoredSpecies(server, playerId);
    boolean isSaiyan = SpeciesApi.isSpecies(server, playerId, saiyanId);
    return SpeciesApi.getSpecies(server, playerId);
}
```

This low-level Species lookup does not create a full identity. In contrast, `IdentityApi.getIdentity` can generate and persist one; see [Overview](Identity-Overview).

## Weight and compatibility fields

- `weight` is a relative Species roll weight. Positive weights are normalized against other registered Species and need not sum to 100. Non-positive weights are excluded. If no positive candidate remains, the roll falls back to Human.
- `noBloodlineWeight` affects the later Bloodline roll for this Species. If positive, it is the relative weight for the built-in “none” Bloodline. If zero or negative, “none” receives the remaining weight up to 100 after compatible real Bloodlines.
- `humanLike` is used by Bloodlines that require a human-like host. `Species.isHuman()` separately checks the built-in `madnesscore:human` ID.

## Low-level write warning

`setSpeciesRaw(server, uuid, id)` writes only Species. It can leave the stored Bloodline or Family incompatible with the new Species. When the Species actually changes, it fires `SpeciesChangeListener`; normal identity mutations do not call this method. Use `IdentityApi.setSpecies` for player-facing changes and `IdentityApi.onIdentityChange` to observe those changes.

Next: [Bloodlines & Families](Identity-Bloodlines-And-Families)