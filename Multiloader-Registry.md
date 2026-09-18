## Multiloader Registry
 
This page explains how to register content in a mod built on top of MadnessCore, without needing to know the internal differences between Fabric and NeoForge. Each section answers "I want to register X" with the exact code to write.
 
You should be able to build your entire addon's content catalog (blocks, items, fluids, entities, and more) using only what's on this page — you should never need to open MadnessCore's own `fabric`/`neoforge` source to figure out how to register something it already supports.
 
### How it's organized internally
 
MadnessCore splits every Minecraft registry into three pieces:
 
1. **The common interface** (`RegistryHelper` for most types, `FluidRegistryHelper` for fluids) — lives in `common`, defines **what** can be registered.
2. **The per-loader implementation** (`FabricRegistryHelper` / `NeoForgeRegistryHelper`, and their fluid equivalents) — lives in `fabric`/`neoforge`, resolves **how** it's registered on each loader.
3. **Your catalog class** (`ModItems`, `ModBlocks`, ... — the same pattern you'll use for your own content) — lives in `common`, and is where you write your actual content. It never imports anything from `fabric` or `neoforge`.
As an addon/mod developer building on MadnessCore, **you only ever touch point 3.** You never need to open `FabricRegistryHelper` or `NeoForgeRegistryHelper` unless MadnessCore doesn't yet expose the content type you need (see "What this API does NOT cover" at the end of this page).
 
---
 
### Core concepts
 
#### The `Supplier<T>` pattern
 
Every registration method returns a `Supplier<T>`, never `T` directly:
 
```java
public static final Supplier<Item> MY_ITEM = ModItems.register("my_item", () -> new Item(new Item.Properties()));
```
 
This is mandatory on NeoForge (the real object doesn't exist until `RegisterEvent` fires) and is followed on Fabric too for consistency, even though the object already exists at call time there. **Never call `.get()` on a registration `Supplier` during the static initialization of another registration class** (it may not be ready yet on NeoForge) — only inside another `Supplier` (lazy), or after the mod's bootstrap has finished.
 
#### `RegistryHelperLoader.INSTANCE` and `FluidRegistryHelper.INSTANCE`
 
These are the real entry points. `ModItems`, `ModBlocks`, etc. are thin catalogs that delegate to them:
 
```java
RegistryHelperLoader.INSTANCE.registerItem("my_item", () -> new Item(...));
FluidRegistryHelper.INSTANCE.registerFluid("my_fluid", properties);
```
 
In practice **don't call these directly** — create your own `MyModItems`, `MyModBlocks`, etc. classes following the same pattern as MadnessCore's `ModItems`/`ModBlocks` (see examples below). It keeps your content catalog readable and organized.
 
---
 
### IDs and Resource Locations
 
Every registration method has two forms:
 
```java
register("my_item", ...)               // namespace = your MOD_ID by default...
register("my_addon", "my_item", ...)   // ...or explicit
```
 
**Important:** the default namespace on the short overloads of `RegistryHelper`/`ModItems`/`ModBlocks`/etc. is MadnessCore's own, **not yours**. If you're building your own mod/addon on top of MadnessCore, **always use the explicit-namespace form**, unless you deliberately want to register something under the `madnesscore` namespace (which shouldn't be your case):
 
```java
public static final Supplier<Item> MY_ITEM =
        RegistryHelperLoader.INSTANCE.registerItem("myaddon", "my_item", () -> new Item(new Item.Properties()));
```
 
To build a standalone `ResourceLocation` (for example, for a texture), use the static helper:
 
```java
RegistryHelper.id("myaddon", "item/my_item"); // -> myaddon:item/my_item
```
 
---
 
### Items
 
```java
public class MyAddonItems {
    public static final Supplier<Item> RUBY = register("ruby", () -> new Item(new Item.Properties()));
 
    public static <T extends Item> Supplier<T> register(String id, Supplier<T> item) {
        return RegistryHelperLoader.INSTANCE.registerItem("myaddon", id, item);
    }
 
    public static void init() { }
}
```
 
Call `MyAddonItems.init()` from your mod's bootstrap (see "Bootstrap and load order" below) to force the class to load.
 
#### Items with client-dependent rendering
 
If your item needs a different implementation on the client (e.g. a custom `HumanoidModel` for an armor piece — this is how `FormalSuitItem` works in MadnessCore), **do not** put renderer code inside the item class that lives in `common/src/main`. The pattern MadnessCore uses:
 
1. Define a "factory" interface in `common` (`FormalSuitItemFactory`), with no rendering dependency at all.
2. Implement that factory in `common/src/**client**` (the client source set), where render classes are actually available.
3. In your registration class, request the implementation via `ServiceLoader` and fall back to a "dumb" server-safe version if it isn't available:
```java
private static final Optional<MyItemFactory> FACTORY = loadClientFactory(MyItemFactory.class);
 
public static final Supplier<Item> MY_ITEM = register("my_item", () -> FACTORY
        .map(f -> (Item) f.create(new Item.Properties()))
        .orElseGet(() -> new MyItem(new Item.Properties())));
```
 
This keeps the dedicated server from ever trying to load render classes (which don't exist there) without needing mixins or manual side-checks.
 
---
 
### Blocks
 
```java
public static final Supplier<MyBlock> MY_BLOCK = register("my_block", () -> new MyBlock(
        BlockBehaviour.Properties.of()
                .mapColor(MapColor.STONE)
                .strength(3.5f)
                .requiresCorrectToolForDrops()));
```
 
**The `BlockItem` is not generated automatically.** MadnessCore does not abstract "register a block and its item in one call" — register it explicitly yourself in your items class:
 
```java
public static final Supplier<Item> MY_BLOCK_ITEM = register("my_block",
        () -> new BlockItem(MyAddonBlocks.MY_BLOCK.get(), new Item.Properties()));
```
 
This is intentional: not every block needs a `BlockItem` (e.g. a fluid's `LiquidBlock`, or a purely technical block with no inventory representation), so forcing that coupling would have been exactly the kind of "just in case" abstraction the API's design deliberately avoids.
 
---
 
### Block Entities
 
```java
public static final Supplier<BlockEntityType<MyBlockEntity>> MY_BLOCK_ENTITY = ModBlockEntities.register(
        "myaddon", "my_block_entity",
        MyBlockEntity::new,                              // BlockEntityFactory<T>: (BlockPos, BlockState) -> T
        () -> new Block[]{ MyAddonBlocks.MY_BLOCK.get() } // valid blocks for this BE
);
```
 
`validBlocks` is a `Supplier<Block[]>`, not a plain array — this is necessary because on NeoForge the block may not exist yet at the point where the `BlockEntityType` is defined (both are `DeferredRegister`s resolving in parallel). Never capture `MyAddonBlocks.MY_BLOCK.get()` outside the lambda.
 
---
 
### Entities
 
```java
public static final Supplier<EntityType<MyEntity>> MY_ENTITY = ModEntities.register(
        "myaddon", "my_entity",
        MyEntity::new,
        MobCategory.CREATURE,
        builder -> builder.sized(0.6f, 1.8f).clientTrackingRange(10)
);
```
 
Remember to also register **default attributes** (`DefaultAttributes.add(...)`) and the **client renderer** — neither goes through `RegistryHelper`: default attributes are registered via the `EntityAttributeCreationEvent` (NeoForge) / `FabricDefaultAttributeRegistry` (Fabric) event, and the renderer via `EntityRenderersEvent.RegisterRenderers` (NeoForge) / `EntityRendererRegistry` (Fabric) — both are genuinely loader-specific and MadnessCore doesn't abstract them today (see "What this API does NOT cover").
 
---
 
### Fluids
 
This is the longest flow because a fluid touches several registries at once, but MadnessCore already resolves everything that *can* be resolved in common code.
 
#### 1. Define the visual properties
 
```java
ModFluidProperties MY_FLUID_PROPS = ModFluidProperties.of(
                RegistryHelper.id("myaddon", "block/my_fluid_still"),
                RegistryHelper.id("myaddon", "block/my_fluid_flow"))
        .tintColor(0xFF3388CC)
        .luminosity(4)
        .density(1200)
        .viscosity(1500);
```
 
#### 2. Register it
 
```java
public static final FluidEntry<SimpleFlowingFluid> MY_FLUID = FluidRegistryHelper.INSTANCE.registerFluid(
        "myaddon", "my_fluid", MY_FLUID_PROPS,
        props -> props.strength(100.0f),  // tweaks to the LiquidBlock's BlockBehaviour.Properties
        true                               // generate a bucket?
);
```
 
`FluidEntry` gives you the four `Supplier`s you'll need elsewhere in your mod:
 
```java
MY_FLUID.source()  // Supplier<SimpleFlowingFluid> — the "source" fluid (level 8)
MY_FLUID.flowing() // Supplier<SimpleFlowingFluid> — the "flowing" fluid
MY_FLUID.block()   // Supplier<LiquidBlock>
MY_FLUID.bucket()  // Supplier<Item> — null if withBucket = false
```
 
If you don't need a bucket, use `registerFluidNoBucket(namespace, id, properties)` instead.
 
#### 3. Textures and assets
 
Place your textures at `assets/myaddon/textures/block/my_fluid_still.png` and `my_fluid_flow.png` (16 frames is typical for flow animation, same as any vanilla fluid). **You don't need** any blockstate or block model for the `LiquidBlock` — Minecraft renders fluids in code, not via a JSON model, on both loaders.
 
#### 4. What you *don't* need to do yourself
 
- You don't register the `FluidType` (NeoForge) — `registerFluid` does this internally.
- You don't register the render handler (Fabric) or the client extensions (NeoForge) — MadnessCore already listens for the relevant events on each loader using the `ModFluidProperties` you passed in step 1.
- You don't write any custom `Source`/`Flowing` class unless your fluid needs genuinely non-standard flow behavior (see next section).
#### 5. Tags
 
Fluid tags (e.g. so tools or mob behavior recognize it) are your responsibility, as datapack content: `data/myaddon/tags/fluid/...json`, same as any other tag in the project (MadnessCore doesn't generate tags for any content type today — see "Tags" below).
 
---
 
### Fluid Types (advanced control)
 
If your fluid needs something `ModFluidProperties` doesn't expose today (e.g. `canHydrate`, `motionScale`, a custom sound beyond `fillSound`/`emptySound` on `SimpleFlowingFluid.Properties`, or non-standard flow behavior), you have two options:
 
- **Extend `ModFluidProperties`** if it's something reusable across more than one fluid (recommended — keeps the pattern consistent).
- **Extend `SimpleFlowingFluid`** directly (instead of using it as-is) if you need to override a `FlowingFluid` method that `Properties` doesn't cover — the class is designed for this, see its overridable `protected` methods.
You don't need to touch `FabricFluidRegistryHelper`/`NeoForgeFluidRegistryHelper` for this: they still handle registration, you're only changing *what* gets registered.
 
---
 
### Mob Effects, Potions, Enchantments, Particles, Attributes, Villagers, Damage Types, Worldgen
 
**MadnessCore does not expose a registration API for any of these today**, because no system in the mod needs them yet. If your addon needs one:
 
- **Attribute, MobEffect/Potion, Particle**: these are standard code registries (`BuiltInRegistries.X`). If your addon needs one, the correct pattern is to replicate `RegistryHelper`'s shape exactly — a `registerX(namespace, id, supplier)` method with a Fabric implementation (direct `Registry.register`) and a NeoForge implementation (`DeferredRegister<X>`) — and if it's a genuinely reusable content type (not just for your addon), it's a good candidate to propose upstream in MadnessCore rather than reimplementing per-addon.
- **Enchantments, Damage Types, Biomes, Features, Structures**: these are **dynamic datapack registries** in 1.21.1, not registered with `Registry.register`/`DeferredRegister` from mod init code. They're defined as JSON under `data/<namespace>/enchantment/...`, `data/<namespace>/damage_type/...`, etc., optionally generated with a `RegistrySetBuilder` in datagen. This is your addon's responsibility, not MadnessCore's — there's no Fabric/NeoForge difference to abstract here.
- **Villager Profession/PoiType**: standard code registries, no difference between loaders; if your addon needs one, follow the same pattern as Attribute/MobEffect above.
---
 
### Menus
 
```java
public static final Supplier<MenuType<MyScreenHandler>> MY_MENU = ModMenus.register(
        "myaddon", "my_menu",
        (windowId, inv) -> new MyScreenHandler(windowId, inv, new SimpleContainer(3), new SimpleContainerData(2))
);
```
 
`MenuFactory<T>` is `(int windowId, Inventory inv) -> T` — the same functional type on both loaders, no difference to abstract here beyond the one already resolved (the feature flag set is internally fixed to `FeatureFlags.VANILLA_SET`; if you need a different one, that's a real gap today — not configurable from `RegistryHelper`, you'd need to call the loader directly).
 
Register the client-side `Screen` separately, with `MenuScreens.register(...)` — vanilla, common to both loaders, no helper needed.
 
---
 
### Creative Tabs
 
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
 
---
 
### Recipes
 
```java
public static final Supplier<RecipeType<MyRecipe>> MY_RECIPE_TYPE =
        RegistryHelperLoader.INSTANCE.registerRecipeType("myaddon", "my_recipe");
 
public static final Supplier<MyRecipe.Serializer> MY_RECIPE_SERIALIZER =
        RegistryHelperLoader.INSTANCE.registerRecipeSerializer("myaddon", "my_recipe", MyRecipe.Serializer::new);
```
 
The **content** of your recipes (which combinations exist) goes as datapack JSON under `data/myaddon/recipe/*.json`, with `"type": "myaddon:my_recipe"`. Only the `RecipeType`/`RecipeSerializer` (the recipe "class") is registered in code. If you also want to generate simple vanilla-style crafting-table recipes via datagen instead of writing them by hand, follow the pattern of MadnessCore's `ModRecipeProvider`.
 
---
 
### World Generation
 
MadnessCore doesn't register worldgen and isn't designed to abstract it (these are dynamic datapack registries, not code registries — see "Mob Effects, Potions..." above). If your addon adds world generation, use the standard vanilla flow: define your `ConfiguredFeature`/`PlacedFeature`/`Biome` as datapack content (by hand or generated with `RegistrySetBuilder` in your own datagen provider), and hook them up with `BiomeModifications` (NeoForge) / the Fabric Biome Modification API (Fabric) — both loader-specific, with no abstraction available in MadnessCore today.
 
---
 
### Sounds
 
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
 
---
 
### Attributes
 
There's no registration API in MadnessCore for custom attributes (see "Mob Effects, Potions..." above). To *use* (not register) vanilla attributes on items/equipment, MadnessCore does have a relevant API if you use its Slots system: `SlotAttributeModifiersComponent`/`SlotAttributes`, documented on the Slots API wiki page (out of scope for this page, which only covers the Registry).
 
---
 
### POIs / Villagers
 
There's no registration API in MadnessCore for these. Use the standard vanilla flow (see the section above) if your addon needs its own profession or POI.
 
---
 
### Tags
 
MadnessCore doesn't generate tags via datagen for any content type — every tag in the project itself (`data/madnesscore/tags/...`, `data/c/tags/...`) is hand-written. Your addon should follow the same pattern: `data/myaddon/tags/<registry>/my_tag.json`. If your catalog grows large enough that this becomes tedious, consider your own `TagsProvider` — that's independent of MadnessCore, there's nothing this framework needs to resolve for you here.
 
---
 
### Datagen
 
MadnessCore exposes two reusable providers as reference (not as a formal API — copy/adapt them, don't extend them by inheritance):
 
- `ModItemModelProvider` — generates single-texture `item/generated` models for simple items. Blocks, items with a custom model (parented, multipart), and items already covered by a client-side factory (armor with its own renderer) are automatically excluded.
- `ModRecipeProvider` — generates vanilla-style `Shaped`/`Shapeless` recipes. Recipes of a custom type (like yours, if you define your own `RecipeType`) aren't generated here — write them as datapack content by hand, or build your own provider.
Register your own providers like this:
 
```java
// Fabric — implements DataGeneratorEntrypoint, declared in fabric.mod.json under "entrypoints": { "fabric-datagen": [...] }
public class MyAddonFabricDataGen implements DataGeneratorEntrypoint {
    @Override
    public void onInitializeDataGenerator(FabricDataGenerator generator) {
        FabricDataGenerator.Pack pack = generator.createPack();
        pack.addProvider(MyItemModelProvider::new);
    }
}
```
 
```java
// NeoForge — @Mod.EventBusSubscriber or a direct call in your mod's constructor
@SubscribeEvent
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(event.includeClient(), new MyItemModelProvider(event.getGenerator().getPackOutput()));
}
```
 
---
 
### Client-side registration
 
Anything purely visual (item colors, block entity renderers, entity renderers, screens, HUD overlays) **does not go through `RegistryHelper`** — it's registered directly against each loader's client API, inside your module's `client` source set (`common/src/client`, if you use the same split-sources setup as MadnessCore, or directly in `fabric`/`neoforge` for non-shareable content). MadnessCore itself shows the recommended pattern in `MadnessCoreCommonClient`/`ModItemColors`: a common `registerAll(BiConsumer<ItemColor, ItemLike...> register)` function in `common/src/client`, invoked from each loader's specific event (`RegisterColorHandlersEvent.Item` on NeoForge, `ColorProviderRegistry` on Fabric).
 
---
 
### Bootstrap and load order — important note
 
The `public static final Supplier<T> X = register(...)` fields in your catalog class (`MyAddonItems`, etc.) **register when the JVM loads the class**, not when you call your `init()` method. `init()` is usually empty — its only job is to force the class to load in an explicit order, by calling it from your mod's bootstrap:
 
```java
public static void init() {
    MyAddonBlocks.init();  // must go first if your items do BlockItem(MyAddonBlocks.X.get(), ...)
    MyAddonItems.init();
    MyAddonBlockEntities.init();
    // ...
}
```
 
**Be aware of the asymmetry between loaders:** on Fabric, registration is immediate (load order = real insertion order); on NeoForge, real registration happens later, during `RegisterEvent`, so `init()` order almost never causes registration bugs by itself — but if your code calls `.get()` on a `Supplier` *during* the static initialization of another class (not inside a lambda), on NeoForge it can return `null` because that entry's `RegisterEvent` hasn't fired yet. Simple rule: **never call `.get()` outside a `Supplier`/lambda until the mod's bootstrap has finished.**
 
---
 
### What this API does NOT cover (summary)
 
| Not covered | Why | What to do |
|---|---|---|
| Auto-registering a `BlockItem` when you register a `Block` | Deliberate — not every block has an item (see "Blocks") | Register it explicitly yourself |
| Custom Attribute, MobEffect/Potion, Particle, Villager Profession/PoiType | No use case in MadnessCore today | Replicate `RegistryHelper`'s pattern in your addon (standard code registration, no real Fabric/NeoForge difference) |
| Enchantment, Damage Type, Biome/Feature/Structure/worldgen | Dynamic datapack registries, not code registries — a fundamentally different mechanism | Datapack + your own `RegistrySetBuilder`; not MadnessCore's responsibility |
| Default attributes and renderer for `EntityType` | Loader-specific, no abstraction today | Register directly against each loader's API (`EntityAttributeCreationEvent`/`FabricDefaultAttributeRegistry`, `EntityRenderersEvent`/`EntityRendererRegistry`) |
| Tags, loot tables, `sounds.json`, blockstates/models | No content type has datagen for these in MadnessCore today | Write them by hand as datapack/resourcepack content, or build your own datagen provider |
| Custom feature flag set on `MenuType` | Fixed internally to `FeatureFlags.VANILLA_SET` | If you need it, register the `MenuType` directly against the loader (real gap, low impact) |