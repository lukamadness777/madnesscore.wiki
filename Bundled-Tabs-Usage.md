[Home](Home) › Bundled Tabs API › **Usage**

# Usage

See [Overview](Bundled-Tabs-Overview) first for the core concepts used below.

## Adding a bundled tab to your own creative tab

```java
BundledTabsAPI.addTab(MyModCreativeTabs.MY_TAB, BundledTab.builder()
        .title(Component.translatable("bundledTab.mymod.gems"))
        .icon(() -> new ItemStack(MyModItems.RUBY.get()))
        .displayItems((registries, output) -> {
            output.accept(MyModItems.RUBY.get());
            output.accept(MyModItems.SAPPHIRE.get());
            output.accept(MyModItems.EMERALD.get());
        })
        .build());
```

Call this from the `init()` of your **client** bootstrap (the equivalent of `MadnessCoreCommonClient.init()`) — never from the common/server bootstrap. `BundledTab`/`BundledTabsAPI` live in the client source set and must never be referenced from code that also runs on the dedicated server.

`MyModCreativeTabs.MY_TAB` must be the same `Supplier<CreativeModeTab>` you used when registering your tab (see the Registry API's [Other Registries](Registry-Other-Registries) page, "Creative Tabs" section) — `registerGroup`/`addTab` resolve that `Supplier` immediately (`tab.get()`), so make sure you call them **after** your tab is already registered. In practice: from your client `init()`, never during the static loading of your own creative-tabs class.

### The `displayItems` `output` parameter

It accepts both `ItemLike` (`output.accept(MyItem.get())`) and an already-built `ItemStack` with specific NBT/components (`output.accept(new ItemStack(...))`), just like vanilla's `CreativeModeTab.Output`. The first parameter (`registries` / `HolderLookup.Provider`) gives you access to the current world's dynamic registry if your item list depends on datapack content — **with the important caveat below.**

### ⚠️ The item list is computed once per client session

`displayItems(...)` runs the first time the player opens any creative inventory with your tab selected (or the first time Minecraft builds the search tab), and never again — not on `/reload`, not when switching worlds or servers, not when reopening the inventory.

If your item list is static (a direct reference to your own `Item`/`Block`, like every example on this page), this doesn't affect you. **If you need the list to depend on something that changes** (server-specific datapack content, a dynamic registry that differs between worlds), this API doesn't support that today — you'd have to rebuild your own `BundledTab` on every new server connection instead of reusing the same static instance, which the current API doesn't make easy.

## Adding a bundled tab to ANOTHER mod's creative tab

The exact same method, pointing at the other mod's `Supplier<CreativeModeTab>`. You need that mod to expose its `CreativeModeTab` somehow (a public field, or by looking it up by id in the vanilla registry if you don't have a compile-time dependency on it):

```java
BundledTabsAPI.addTab(
        () -> BuiltInRegistries.CREATIVE_MODE_TAB.get(ResourceLocation.fromNamespaceAndPath("othermod", "their_tab")),
        BundledTab.builder()
                .title(Component.translatable("bundledTab.mymod.compat_gems"))
                .icon(() -> new ItemStack(MyModItems.RUBY.get()))
                .displayItems((registries, output) -> output.accept(MyModItems.RUBY.get()))
                .build()
);
```

This **adds** a new sub-category — it doesn't replace or edit any existing one from that mod. There's no way to modify a `BundledTab` another mod has already added (see [Limits & Not Covered](Bundled-Tabs-Limits-And-Not-Covered)).

---

Next: [Customization](Bundled-Tabs-Customization).
