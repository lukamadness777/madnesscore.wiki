[Home](Home) › Identity API › [Overview](Identity-Overview) › **Bloodlines & Families**

# Identity API — Bloodlines & Families

A player has at most one Bloodline and at most one Family. A Family belongs to exactly one Bloodline. Definitions are registered from Java during common mod initialization; per-player assignment goes through `IdentityApi` on the server.

## Register a Bloodline

```java
import dev.lukamadness.madnesscore.common.api.bloodline.Bloodline;
import dev.lukamadness.madnesscore.common.api.bloodline.BloodlineApi;
import net.minecraft.network.chat.Component;
import net.minecraft.network.chat.TextColor;
import net.minecraft.resources.ResourceLocation;

ResourceLocation saiyanId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan");
ResourceLocation saiyanBloodId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan_blood");
Bloodline saiyanBlood = BloodlineApi.bloodlineBuilder(saiyanBloodId)
        .displayName(Component.translatable("bloodline.examplemod.saiyan_blood"))
        .allowedSpecies(saiyanId)
        .weight(65.0)
        .color(TextColor.fromRgb(0xE34B4B))
        .register();
```

Builder defaults: translation key `bloodline.<namespace>.<path>`, `humanLike(false)`, `justHuman(false)`, no allowed/forbidden Species restrictions, `weight(1.0)`, and no color. The short form is `BloodlineApi.createBloodline(ResourceLocation id, Component displayName)`.

Compatibility is checked in this order: forbidden Species always wins; if `allowedSpecies` is non-empty, only listed IDs are allowed; otherwise `justHuman(true)` requires `madnesscore:human`; otherwise `humanLike(true)` requires `Species.isHumanLike()`; with none of those restrictions, every Species is accepted. `allowedSpecies(...)` and `forbiddenSpecies(...)` replace the builder's current sets.

The Bloodline weight is relative. On the weighted roll, non-positive values are excluded. The built-in `madnesscore:none` Bloodline is compatible with all Species and represents no real Bloodline. `IdentityApi.clearBloodline(server, uuid)` sets this value and clears Family.

## Register a Family

```java
import dev.lukamadness.madnesscore.common.api.family.Family;
import dev.lukamadness.madnesscore.common.api.family.FamilyApi;
import net.minecraft.network.chat.Component;
import net.minecraft.network.chat.TextColor;
import net.minecraft.resources.ResourceLocation;

ResourceLocation saiyanBloodId = ResourceLocation.fromNamespaceAndPath("examplemod", "saiyan_blood");
ResourceLocation familyId = ResourceLocation.fromNamespaceAndPath("examplemod", "royal");
Family royal = FamilyApi.familyBuilder(familyId)
        .displayName(Component.translatable("family.examplemod.royal"))
        .bloodline(saiyanBloodId)
        .weight(1.0)
        .color(TextColor.fromRgb(0xE34B4B))
        .defaultFamily(false)
        .register();
```

Builder defaults: translation key `family.<namespace>.<path>`, weight `1.0`, no colors, and `defaultFamily(false)`. `bloodline(...)` is required; `register()` throws `NullPointerException` if omitted. The builder checks that an ID was supplied but does not check that the referenced Bloodline definition exists, so register a valid Bloodline first.

A Family's `color` overrides its Bloodline's color for `FamilyApi.getDisplayColor(family, bloodline)`. If absent, that method uses the Bloodline color, then returns `null`. `secondaryColor` is stored on `Family` but is not used by the current identity display helper. A default Family remains stored but is omitted from spawn/rebirth messages.

## Definition lookup methods

+
|---|---|
| `BloodlineApi` | `bloodlineExists(ResourceLocation)`, `getBloodlineDefinition(ResourceLocation)`, `getAllBloodlines()`, `isCompatible(ResourceLocation, Species)`, `isCompatible(Bloodline, Species)` |
| `FamilyApi` | `familyExists(ResourceLocation)`, `getFamilyDefinition(ResourceLocation)`, `getAllFamilies()`, `getFamiliesForBloodline(ResourceLocation)`, `isCompatible(ResourceLocation, ResourceLocation)`, `isCompatible(Bloodline, Family)`, `getDisplayColor(Family, Bloodline)` |

The maps and per-Bloodline Family list are unmodifiable. Duplicate IDs throw `IllegalStateException`; these APIs have no removal or reload method. `BloodlineApi.isCompatible(id, species)` throws `IllegalArgumentException` for an unknown Bloodline ID; `FamilyApi.isCompatible(bloodlineId, familyId)` returns `false` for an unknown Family ID.

## Assign a player's Bloodline or Family

```java
import dev.lukamadness.madnesscore.common.api.identity.IdentityApi;
import dev.lukamadness.madnesscore.common.api.identity.PlayerIdentity;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.MinecraftServer;
import java.util.Optional;
import java.util.UUID;

static Optional<PlayerIdentity> assign(MinecraftServer server, UUID playerId,
                                      ResourceLocation bloodlineId, ResourceLocation familyId) {
    Optional<PlayerIdentity> withBloodline = IdentityApi.setBloodline(server, playerId, bloodlineId);
    if (withBloodline.isEmpty()) return Optional.empty();
    return IdentityApi.setFamily(server, playerId, familyId);
}
```

`setBloodline` returns empty when incompatible with the current Species; on success it rolls a Family for that Bloodline if any are registered. `setFamily` returns empty when the known Family belongs to another Bloodline. Unknown Bloodline or Family IDs throw `IllegalArgumentException`. `clearFamily` removes Family; `clearBloodline` sets `madnesscore:none` and removes Family.

Next: [Name Visibility](Identity-Name-Visibility)