[Home](Home) › Multiloader Registry › **Other Registries**

# Other Registries

## Mob Effects, Potions, Enchantments, Particles, Attributes, Villagers, Damage Types, Worldgen

**MadnessCore does not expose a registration API for any of these today**, because no system in the mod needs them yet. If your addon needs one:

- **Attribute, MobEffect/Potion, Particle**: these are standard code registries (`BuiltInRegistries.X`). If your addon needs one, the correct pattern is to replicate `RegistryHelper`'s shape exactly — a `registerX(namespace, id, supplier)` method with a Fabric implementation (direct `Registry.register`) and a NeoForge implementation (`DeferredRegister<X>`) — and if it's a genuinely reusable content type (not just for your addon), it's a good candidate to propose upstream in MadnessCore rather than reimplementing per-addon.
- **Enchantments, Damage Types, Biomes, Features, Structures**: these are **dynamic datapack registries** in 1.21.1, not registered with `Registry.register`/`DeferredRegister` from mod init code. They're defined as JSON under `data/<namespace>/enchantment/...`, `data/<namespace>/damage_type/...`, etc., optionally generated with a `RegistrySetBuilder` in datagen. This is your addon's responsibility, not MadnessCore's — there's no Fabric/NeoForge difference to abstract here.
- **Villager Profession/PoiType**: standard code registries, no difference between loaders; if your addon needs one, follow the same pattern as Attribute/MobEffect above.

## Menus

```java
public static final Supplier<MenuType<MyScreenHandler>> MY_MENU = ModMenus.register(
        "myaddon", "my_menu",
        (windowId, inv) -> new MyScreenHandler(windowId, inv, new SimpleContainer(3), new SimpleContainerData(2))
);
```

`MenuFactory<T>` is `(int windowId, Inventory inv) -> T` — the same functional type on both loaders, no difference to abstract here beyond the one already resolved (the feature flag set is internally fixed to `FeatureFlags.VANILLA_SET`; if you need a different one, that's a real gap today — not configurable from `RegistryHelper`, you'd need to call the loader directly).

Register the client-side `Screen` separately, with `MenuScreens.register(...)` — vanilla, common to both loaders, no helper needed.

## Creative Tabs

```java
public static final Supplier<CreativeModeTab> MY_TAB = ModCreativeTabs.register(
        "myaddon", "my_tab",
        () -> RegistryHelperLoader.INSTANCE.creativeTabBuilder()
                .title(Component.translatable("itemGroup.myaddon.my_tab"))
                .icon(() -> new ItemStack(MyAddonItems.RUBY.get()))
                .displayItems((params, output) -> output.accept(MyAddonItems.RUBY.get()))
);
```

Always use `RegistryHelperLoader.INSTANCE.creativeTabBuilder()` instead of `CreativeModeTab.builder(...)` directly — this is the one place where Fabric and NeoForge genuinely differ (Fabric requires `FabricItemGroup.builder()` for your tab to register items dynamically via `ItemGroupEvents`; using the vanilla builder directly on Fabric compiles, but silently loses that integration).

## Recipes

```java
public static final Supplier<RecipeType<MyRecipe>> MY_RECIPE_TYPE =
        RegistryHelperLoader.INSTANCE.registerRecipeType("myaddon", "my_recipe");

public static final Supplier<MyRecipe.Serializer> MY_RECIPE_SERIALIZER =
        RegistryHelperLoader.INSTANCE.registerRecipeSerializer("myaddon", "my_recipe", MyRecipe.Serializer::new);
```

The **content** of your recipes (which combinations exist) goes as datapack JSON under `data/myaddon/recipe/*.json`, with `"type": "myaddon:my_recipe"`. Only the `RecipeType`/`RecipeSerializer` (the recipe "class") is registered in code. If you also want to generate simple vanilla-style crafting-table recipes via datagen instead of writing them by hand, follow the pattern of MadnessCore's `ModRecipeProvider` (see [Datagen & Client-Side](Registry-Datagen-And-Client-Side)).

## World Generation

MadnessCore doesn't register worldgen and isn't designed to abstract it (these are dynamic datapack registries, not code registries — see above). If your addon adds world generation, use the standard vanilla flow: define your `ConfiguredFeature`/`PlacedFeature`/`Biome` as datapack content (by hand or generated with `RegistrySetBuilder` in your own datagen provider), and hook them up with `BiomeModifications` (NeoForge) / the Fabric Biome Modification API (Fabric) — both loader-specific, with no abstraction available in MadnessCore today.

## Sounds

```java
public static final Supplier<SoundEvent> MY_SOUND = ModSounds.register("myaddon", "my_sound");
```

This only registers the `SoundEvent`. You'll still need:

1. An `assets/myaddon/sounds/my_sound.ogg` file.
2. An entry in `assets/myaddon/sounds.json`:
   ```json
   { "my_sound": { "sounds": ["myaddon:my_sound"] } }
   ```

MadnessCore doesn't generate `sounds.json` via datagen yet — write it by hand for now.

## Attributes

There's no registration API in MadnessCore for custom attributes (see above). To *use* (not register) vanilla attributes on items/equipment, MadnessCore does have a relevant API if you use its Slots system: `SlotAttributeModifiersComponent`/`SlotAttributes`, documented on the Slots API wiki page (out of scope for the Registry section).

## POIs / Villagers

There's no registration API in MadnessCore for these. Use the standard vanilla flow (see above) if your addon needs its own profession or POI.

## Tags

MadnessCore doesn't generate tags via datagen for any content type — every tag in the project itself (`data/madnesscore/tags/...`, `data/c/tags/...`) is hand-written. Your addon should follow the same pattern: `data/myaddon/tags/<registry>/my_tag.json`. If your catalog grows large enough that this becomes tedious, consider your own `TagsProvider` — that's independent of MadnessCore, there's nothing this framework needs to resolve for you here.

---

Next: [Datagen & Client-Side](Registry-Datagen-And-Client-Side).
