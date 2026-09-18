## Multiloader Registry
 
This page explains how to register content in a mod built on top of MadnessCore, without needing to know the internal differences between Fabric and NeoForge. Each section answers "I want to register X" with the exact code to write.
 
You should be able to build your entire addon's content catalog (blocks, items, fluids, entities, and more) using only what's on this page — you should never need to open MadnessCore's own `fabric`/`neoforge` source to figure out how to register something it already supports.
 
### How it's organized internally
 
MadnessCore splits every Minecraft registry into three pieces:
 
1. **The common interface** (`RegistryHelper` for most types, `FluidRegistryHelper` for fluids) — lives in `common`, defines **what** can be registered.
2. **The per-loader implementation** (`FabricRegistryHelper` / `NeoForgeRegistryHelper`, and their fluid equivalents) — lives in `fabric`/`neoforge`, resolves **how** it's registered on each loader.
3. **Your catalog class** (`ModItems`, `ModBlocks`, ... — the same pattern you'll use for your own content) — lives in `common`, and is where you write your actual content. It never imports anything from `fabric` or `neoforge`.
As an addon/mod developer building on MadnessCore, **you only ever touch point 3.** You never need to open `FabricRegistryHelper` or `NeoForgeRegistryHelper` unless MadnessCore doesn't yet expose the content type you need (see "What this API does NOT cover" at the end of this page).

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