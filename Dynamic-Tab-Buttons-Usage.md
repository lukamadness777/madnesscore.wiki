[Home](Home) › Dynamic Tab Buttons › **Usage**

# Usage

See [Overview](Dynamic-Tab-Buttons-Overview) first for the `DynamicTabButtonSource` contract used below.

## Worked example: an "open ODM inventory" button

This is a real, working source from Beyond the Sea — it shows a button whenever the player has ODM gear equipped, and opens the ODM inventory screen on click.

```java
package dev.lukamadness.beyondthesea.common.client.tabbutton;

import dev.lukamadness.beyondthesea.common.client.odm.OdmTickHandler;
import dev.lukamadness.beyondthesea.common.content.BSItems;
import dev.lukamadness.beyondthesea.common.odm.OdmGearLocator;
import dev.lukamadness.madnesscore.common.client.tabbutton.DynamicTabButtonManager;
import dev.lukamadness.madnesscore.common.client.tabbutton.DynamicTabButtonSource;
import net.minecraft.client.player.LocalPlayer;
import net.minecraft.network.chat.Component;
import net.minecraft.world.item.ItemStack;

import java.util.Collections;
import java.util.Map;

public final class OdmInventoryTabButtonSource implements DynamicTabButtonSource {

    private static final String SOURCE_ID = "odm_gear";
    private static final String INSTANCE_KEY = "equipped";

    public static void register() {
        DynamicTabButtonManager.register(new OdmInventoryTabButtonSource());
    }

    @Override
    public String sourceId() {
        return SOURCE_ID;
    }

    @Override
    public Map<String, ItemStack> getActiveInstances(LocalPlayer player) {
        ItemStack odmGear = OdmGearLocator.find(player);
        if (odmGear.isEmpty()) {
            return Collections.emptyMap();
        }
        return Collections.singletonMap(INSTANCE_KEY, odmGear);
    }

    @Override
    public Component label() {
        return Component.translatable("gui.beyondthesea.odm_inventory.tab");
    }

    @Override
    public ItemStack buttonIcon() {
        return new ItemStack(BSItems.ODM_ITEM.get());
    }

    @Override
    public void onClick(String instanceKey) {
        OdmTickHandler.sendOpenOdmInventory();
    }
}
```

Register it once, from your **client** bootstrap (never from common/server code — `DynamicTabButtonManager`/`DynamicTabButtonSource` live in the client source set):

```java
OdmInventoryTabButtonSource.register();
```

## Walking through the design choices

- **A fixed `INSTANCE_KEY`** ("equipped") is correct here because only one instance can ever be active at a time for this source (the player either has ODM gear equipped or doesn't). If your source can have several simultaneously-active instances (e.g. several equipped gadgets of the same kind), give each one a distinct, stable key instead — see [Known Issues & Limits](Dynamic-Tab-Buttons-Known-Issues) for why the key's stability matters more than you might expect.
- **`getActiveInstances` returning an empty map** is how you make the button disappear entirely — there's no separate "visible" flag.
- **`buttonIcon()` is static** (`new ItemStack(BSItems.ODM_ITEM.get())`), not the actual equipped `ItemStack` you returned from `getActiveInstances`. This is a deliberate simplification worth knowing about — see the next page for exactly what it means for anything that depends on per-instance item state (durability, enchantments, count).
- **`onClick` ignores its `instanceKey` parameter** here, which is fine when you only ever have one possible key. If you have multiple simultaneous instances, use the key to know which one was clicked.

---

Next: [Known Issues & Limits](Dynamic-Tab-Buttons-Known-Issues).
