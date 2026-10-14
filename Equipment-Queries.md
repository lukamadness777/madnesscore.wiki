# Equipment Queries

`EquippedItems` (`dev.lukamadness.madnesscore.common.api.equipment`) provides read-only helpers for asking which items a `LivingEntity` currently has equipped. It can inspect vanilla hands and armor, MadnessCore slots, or both.

> **Side:** this API is in the main `common` source set, not `common.client` or a server-only package. It can be called on either logical side for an entity available there. On a client, results reflect that client's current entity state and the slot data synchronized by MadnessCore; this API does not perform synchronization or make client results authoritative.

For how MadnessCore slot groups and slot types are defined, see [Slot System — Overview](Slot-System-Overview).

## Get equipped entries

```java
import dev.lukamadness.madnesscore.common.api.equipment.EquippedItems;
import net.minecraft.world.entity.LivingEntity;

for (EquippedItems.Entry entry : EquippedItems.getEquipped(entity)) {
    if (entry.isVanilla()) {
        // Vanilla hands or armor:
        // entry.vanillaSlot() is the EquipmentSlot.
    } else {
        // MadnessCore slot:
        // entry.slotTypeId() is e.g. "hand/ring".
        // entry.slotIndex() is the index within that slot type.
    }
    var stack = entry.stack();
}
```

The returned entries contain only non-empty stacks. `Entry` is a record with this exact shape:

```java
public record Entry(ItemStack stack, EquipmentSlot vanillaSlot, String slotTypeId, int slotIndex) {
    public boolean isVanilla();
}
```

For vanilla entries, `vanillaSlot()` is set, `slotTypeId()` is `null`, and `slotIndex()` is `-1`. For MadnessCore slot entries, `vanillaSlot()` is `null`, while `slotTypeId()` and `slotIndex()` identify the slot location.

## Choose which source to query

`Source` has three values:

| Source | Items included |
|---|---|
| `EquippedItems.Source.ANY` | Vanilla and MadnessCore slots |
| `EquippedItems.Source.VANILLA` | Main hand, off hand, head, chest, legs, and feet |
| `EquippedItems.Source.SLOTS` | MadnessCore slot component entries |

Use the overload with a source to restrict the family queried:

```java
var vanillaEntries = EquippedItems.getEquipped(
        entity, EquippedItems.Source.VANILLA, null);

var madnessCoreEntries = EquippedItems.getEquipped(
        entity, EquippedItems.Source.SLOTS, null);
```

The public query signatures are:

```java
List<EquippedItems.Entry> getEquipped(LivingEntity entity);
List<EquippedItems.Entry> getEquipped(
        LivingEntity entity, EquippedItems.Source source, String slotTypeId);
```

A `null` source is treated as `Source.ANY`. A `null` `slotTypeId` means no specific MadnessCore slot type is requested.

## Restrict to a MadnessCore slot type

Pass the slot type ID as `"group/name"`, matching `SlotType#getId`. This excludes vanilla entries, even when the source is `ANY`:

```java
var rings = EquippedItems.getEquipped(
        entity, EquippedItems.Source.ANY, "hand/ring");
```

The filter is an exact string match. With a non-null `slotTypeId`, use `ANY` or `SLOTS`; `VANILLA` plus a slot type ID yields no results because vanilla entries are excluded and the source excludes MadnessCore slots.

## Test whether a matching item is equipped

Use `isEquipped` when the result is a yes/no check. The predicate receives each non-empty `ItemStack`, and scanning stops as soon as it matches:

```java
import net.minecraft.world.item.Items;

boolean hasDiamondHelmet = EquippedItems.isEquipped(
        entity, stack -> stack.is(Items.DIAMOND_HELMET));

boolean hasGoldInRingSlot = EquippedItems.isEquipped(
        entity,
        EquippedItems.Source.SLOTS,
        "hand/ring",
        stack -> stack.is(Items.GOLD_INGOT));
```

Exact public signatures:

```java
boolean isEquipped(LivingEntity entity, Predicate<ItemStack> matcher);
boolean isEquipped(
        LivingEntity entity, EquippedItems.Source source, String slotTypeId,
        Predicate<ItemStack> matcher);
```

`Source.byName(String)` is also available when the source comes from a string. It accepts case-insensitive `"any"`, `"vanilla"`, `"slots"`, and `"madnesscore"` (the last two map to `SLOTS`); it returns `null` for a `null` or unrecognized value. Since a null source defaults to `ANY`, validate the result yourself if an unknown string should not broaden the query:

```java
EquippedItems.Source source = EquippedItems.Source.byName(configuredSource);
if (source == null) {
    return;
}
boolean found = EquippedItems.isEquipped(entity, source, null,
        stack -> stack.is(Items.DIAMOND_HELMET));
```

## Limits

- This class only reads the six vanilla equipment slots and the entity's MadnessCore `SlotComponent`. It does not query other mods' equipment APIs directly.
- The query returns live `ItemStack` references from the entity. It does not copy or modify them; treat results as read-only.
- `getEquipped` allocates and returns a new list. `isEquipped` scans directly and short-circuits at the first match.
- Only non-empty stacks are returned or passed to the predicate.
- A slot type filter is an exact `"group/name"` match and always excludes vanilla slots.
- The API does not synchronize equipment state. Client-side answers depend on the client entity's current state; use the server-side entity for authoritative gameplay decisions.

See [Slot System — Overview](Slot-System-Overview) for slot terminology and the slot system's data-driven definitions.
