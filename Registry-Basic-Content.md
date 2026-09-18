[Home](Home) › Multiloader Registry › **Basic Content**

# Basic Content: Items, Blocks, Block Entities, Entities

See [Overview](Registry-Overview) first for the `Supplier<T>` pattern and namespace rules used below.

## Items

```java
public class MyAddonItems {
    public static final Supplier<Item> RUBY = register("ruby", () -> new Item(new Item.Properties()));

    public static <T extends Item> Supplier<T> register(String id, Supplier<T> item) {
        return RegistryHelperLoader.INSTANCE.registerItem("myaddon", id, item);
    }

    public static void init() { }
}
```

Call `MyAddonItems.init()` from your mod's bootstrap (see [Bootstrap & Load Order](Registry-Bootstrap-And-Load-Order)) to force the class to load.

### Items with client-dependent rendering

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

## Blocks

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

## Block Entities

```java
public static final Supplier<BlockEntityType<MyBlockEntity>> MY_BLOCK_ENTITY = ModBlockEntities.register(
        "myaddon", "my_block_entity",
        MyBlockEntity::new,                              // BlockEntityFactory<T>: (BlockPos, BlockState) -> T
        () -> new Block[]{ MyAddonBlocks.MY_BLOCK.get() } // valid blocks for this BE
);
```

`validBlocks` is a `Supplier<Block[]>`, not a plain array — this is necessary because on NeoForge the block may not exist yet at the point where the `BlockEntityType` is defined (both are `DeferredRegister`s resolving in parallel). Never capture `MyAddonBlocks.MY_BLOCK.get()` outside the lambda.

## Entities

```java
public static final Supplier<EntityType<MyEntity>> MY_ENTITY = ModEntities.register(
        "myaddon", "my_entity",
        MyEntity::new,
        MobCategory.CREATURE,
        builder -> builder.sized(0.6f, 1.8f).clientTrackingRange(10)
);
```

Remember to also register **default attributes** (`DefaultAttributes.add(...)`) and the **client renderer** — neither goes through `RegistryHelper`: default attributes are registered via the `EntityAttributeCreationEvent` (NeoForge) / `FabricDefaultAttributeRegistry` (Fabric) event, and the renderer via `EntityRenderersEvent.RegisterRenderers` (NeoForge) / `EntityRendererRegistry` (Fabric) — both are genuinely loader-specific and MadnessCore doesn't abstract them today (see [What's Not Covered](Registry-Not-Covered)).

---

Next: [Fluids](Registry-Fluids).
