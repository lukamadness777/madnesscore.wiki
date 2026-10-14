# Identity API — Overview

The Identity API models a player's identity as one **Species**, a Bloodline value (normally the built-in `madnesscore:none`), and an optional **Family**. A Family belongs to a Bloodline; Bloodlines can restrict compatible Species. Definitions are registered from Java, while identity state is stored server-side.

> The APIs live in `dev.lukamadness.madnesscore.common.api.identity`, `.species`, `.bloodline`, and `.family`. Definition registration is common code. Player identity reads and writes require a `MinecraftServer` or `ServerPlayer`; there is no client-side player-identity lookup API.

## Main types

| Type | Purpose |
|---|---|
| `IdentityApi` | Read, mutate, reroll, and observe identities. |
| `PlayerIdentity` | Immutable value with a Species and optional Bloodline/Family values. |
| `SpeciesApi` / `SpeciesBuilder` | Register and look up Species definitions; `SpeciesApi` also provides low-level Species-only storage access. |
| `BloodlineApi` / `BloodlineBuilder` | Register/look up Bloodlines and check Species compatibility. |
| `FamilyApi` / `FamilyBuilder` | Register/look up Families associated with Bloodlines. |
| `IdentityChangeListener` | Observe completed changes made through the Identity flow. |

## Register definitions

Register definitions once during common mod initialization, before relying on generated identities. Definitions are static runtime registrations: these APIs have no datapack reload or unregister method.

```java
import dev.lukamadness.madnesscore.common.api.bloodline.BloodlineApi;
import dev.lukamadness.madnesscore.common.api.species.SpeciesApi;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;

ResourceLocation saiyanId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan");
ResourceLocation saiyanBloodId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan_blood");

SpeciesApi.speciesBuilder(saiyanId)
        .displayName(Component.translatable("species.examplemod.saiyan"))
        .humanLike(true)
        .weight(1.0)
        .register();

BloodlineApi.bloodlineBuilder(saiyanBloodId)
        .displayName(Component.translatable("bloodline.examplemod.saiyan_blood"))
        .allowedSpecies(saiyanId)
        .weight(65.0)
        .register();
```

See [Species](Identity-Species) and [Bloodlines & Families](Identity-Bloodlines-And-Families) for builder fields and defaults.

## IdentityApi reference

| Method | Behavior |
|---|---|
| `getIdentity(MinecraftServer, UUID)` / `getIdentity(ServerPlayer)` | Reads the identity; generates and persists one if missing. |
| `getSpecies(MinecraftServer, UUID)`, `getBloodline(MinecraftServer, UUID)`, `getFamily(MinecraftServer, UUID)` | Reads a component of the identity. Bloodline and Family return `Optional`. |
| `hasIdentity(MinecraftServer, UUID)` | Checks whether Species data is stored; does not generate an identity. |
| `setSpecies(MinecraftServer, UUID, ResourceLocation)` | Changes Species and revalidates dependent values. |
| `setBloodline(MinecraftServer, UUID, ResourceLocation)`, `setFamily(MinecraftServer, UUID, ResourceLocation)` | Returns `Optional.empty()` when the known value is incompatible; unknown IDs throw `IllegalArgumentException`. |
| `clearBloodline(MinecraftServer, UUID)`, `clearFamily(MinecraftServer, UUID)` | Clears the Family, or sets Bloodline to built-in `madnesscore:none` and clears Family. |
| `applyDeathReroll(MinecraftServer, UUID, boolean, boolean, boolean)` | Rerolls the selected Species/Bloodline/Family values and revalidates dependencies. |
| `rollSpecies()`, `rollBloodline(Species)`, `rollFamily(Bloodline)` | Rolls from registered definitions without a server argument. |
| `isCompatible(Species, Bloodline)`, `isCompatible(Bloodline, Family)` | Checks the corresponding relationship. |
| `onIdentityChange(IdentityChangeListener)` | Registers a server-side callback; there is no listener removal method. |

## Read and change an identity

`getIdentity` is not a read-only existence check: if the UUID has no stored Species, it generates and persists an initial weighted identity.

```java
import dev.lukamadness.madnesscore.common.api.identity.IdentityApi;
import dev.lukamadness.madnesscore.common.api.identity.PlayerIdentity;
import net.minecraft.server.level.ServerPlayer;

static PlayerIdentity readIdentity(ServerPlayer player) {
    return IdentityApi.getIdentity(player);
}
```

The normal data has `madnesscore:none` as a present Bloodline rather than an empty Bloodline. Use `bloodline().filter(b -> !b.isNone())` when you need a real Bloodline. Family is empty when none is assigned.

```java
import dev.lukamadness.madnesscore.common.api.identity.IdentityApi;
import dev.lukamadness.madnesscore.common.api.identity.PlayerIdentity;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.MinecraftServer;
import java.util.Optional;
import java.util.UUID;

static void changeIdentity(MinecraftServer server, UUID playerId,
                           ResourceLocation speciesId, ResourceLocation bloodlineId) {
    PlayerIdentity changedSpecies = IdentityApi.setSpecies(server, playerId, speciesId);
    Optional<PlayerIdentity> changedBloodline = IdentityApi.setBloodline(server, playerId, bloodlineId);
}
```

`setSpecies` keeps compatible Bloodline/Family values and rolls only dependent values that became invalid. `setBloodline` returns empty if the Bloodline is incompatible with the player's Species; on success it rolls a Family for the new Bloodline when one is available. `setFamily` returns empty when a known Family belongs to a different Bloodline. Unknown Bloodline/Family IDs throw `IllegalArgumentException`.

## Observe changes

```java
import dev.lukamadness.madnesscore.common.api.identity.IdentityApi;

IdentityApi.onIdentityChange((server, uuid, oldIdentity, newIdentity) -> {
    // Runs server-side after a normal identity mutation changes one or more IDs.
});
```

This callback is not fired by first-time generation in `getIdentity`, or by the low-level `SpeciesApi.setSpeciesRaw` method. Prefer this listener for normal identity changes.

## Side and lifecycle limits

- Mutate/read player identity on the logical server. The API has server + UUID overloads and one `ServerPlayer` convenience getter; it has no client cache or client mutation method.
- Definitions and roll helpers are common code. `rollSpecies`, `rollBloodline`, `rollFamily`, and `isCompatible` do not access player storage.
- Duplicate definition IDs throw `IllegalStateException`. Definitions cannot be removed or reloaded through these APIs.
- `SpeciesApi.setSpeciesRaw` writes only Species, bypasses Bloodline/Family revalidation, and notifies `SpeciesChangeListener` rather than the normal Identity listener. Use `IdentityApi.setSpecies` for consistent player changes.

Next: [Species](Identity-Species) · [Bloodlines & Families](Identity-Bloodlines-And-Families) · [Name Visibility](Identity-Name-Visibility)