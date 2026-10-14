[Home](Home) › Identity API › [Overview](Identity-Overview) › **Name Visibility**

# Identity API — Name Visibility

`NameVisibilityApi` checks whether a `LivingEntity` currently wears an item that opts into hiding its name. Implement `NameHidingItem` on the item class; there is no registration call.

## Make an item hide its wearer's name

```java
import dev.lukamadness.madnesscore.common.api.identity.NameHidingItem;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;

public final class MaskItem extends Item implements NameHidingItem {
    public MaskItem(Item.Properties properties) {
        super(properties);
    }

    @Override
    public boolean hidesName(ItemStack stack) {
        return true; // Replace with the current stack state for a toggleable item.
    }
}
```

`hidesName(ItemStack stack)` runs when the API checks an equipped stack, so it can reflect per-stack state such as a raised hood.

## Query visibility

```java
import dev.lukamadness.madnesscore.common.api.identity.NameVisibilityApi;
import net.minecraft.world.entity.LivingEntity;

static boolean shouldHideName(LivingEntity entity) {
    return NameVisibilityApi.isNameHidden(entity);
}
```

`isNameHidden` returns `false` for `null`. It scans humanoid armor equipment slots and all equipped MadnessCore dynamic slots, returning `true` as soon as a non-empty stack implements `NameHidingItem` and its method returns `true`.

## Client and server behavior

- `NameVisibilityApi` and `NameHidingItem` are common-source APIs and the query can run on either logical side. It does not mutate stacks; looking up MadnessCore slots uses the lazy `SlotsApi.getSlotComponent` accessor and may create that component.
- Name-label suppression is client-side: MadnessCore's client mixin cancels `LivingEntityRenderer#shouldShowName` when the query returns `true`.
- When Jade compatibility is present, its client tooltip integration replaces the entity-name line with `???`.
- The API reports a boolean only. It does not rename entities, hide chat messages, or define a server packet for this state.

## Limits

- The scan covers humanoid armor slots and MadnessCore dynamic equipment slots. It does not scan hands or general inventory, and it has no built-in integration for other accessory APIs.
- An item must implement `NameHidingItem`; there is no registration API or per-entity hide flag.
- Other overlays must call `NameVisibilityApi.isNameHidden` themselves; only the vanilla label and the noted Jade integration are wired up by MadnessCore.

Back to [Identity API Overview](Identity-Overview).