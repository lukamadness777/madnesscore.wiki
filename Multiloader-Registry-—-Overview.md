[[Home](https://claude.ai/chat/Home)](Home) › Multiloader Registry › **Overview**

# Multiloader Registry — Overview

This section explains how to register content in a mod built on top of MadnessCore, without needing to know the internal differences between Fabric and NeoForge. Each page answers "I want to register X" with the exact code to write.

You should be able to build your entire addon's content catalog (blocks, items, fluids, entities, and more) using only these pages — you should never need to open MadnessCore's own `fabric`/`neoforge` source to figure out how to register something it already supports.

## How it's organized internally

MadnessCore splits every Minecraft registry into three pieces:

1. **The common interface** (`RegistryHelper` for most types, `FluidRegistryHelper` for fluids) — lives in `common`, defines **what** can be registered.
2. **The per-loader implementation** (`FabricRegistryHelper` / `NeoForgeRegistryHelper`, and their fluid equivalents) — lives in `fabric`/`neoforge`, resolves **how** it's registered on each loader.
3. **Your catalog class** (`ModItems`, `ModBlocks`, ... — the same pattern you'll use for your own content) — lives in `common`, and is where you write your actual content. It never imports anything from `fabric` or `neoforge`.

As an addon/mod developer building on MadnessCore, **you only ever touch point 3.** You never need to open `FabricRegistryHelper` or `NeoForgeRegistryHelper` unless MadnessCore doesn't yet expose the content type you need (see [[What's Not Covered](https://claude.ai/chat/Registry-Not-Covered)](Registry-Not-Covered)).

## Core concepts

### The `Supplier<T>` pattern

Every registration method returns a `Supplier<T>`, never `T` directly:

```java
public static final Supplier<Item> MY_ITEM = ModItems.register("my_item", () -> new Item(new Item.Properties()));
```

This is mandatory on NeoForge (the real object doesn't exist until `RegisterEvent` fires) and is followed on Fabric too for consistency, even though the object already exists at call time there. **Never call `.get()` on a registration `Supplier` during the static initialization of another registration class** (it may not be ready yet on NeoForge) — only inside another `Supplier` (lazy), or after the mod's bootstrap has finished. See [[Bootstrap & Load Order](https://claude.ai/chat/Registry-Bootstrap-And-Load-Order)](Registry-Bootstrap-And-Load-Order) for the full explanation.

### `RegistryHelperLoader.INSTANCE` and `FluidRegistryHelper.INSTANCE`

These are the real entry points. `ModItems`, `ModBlocks`, etc. are thin catalogs that delegate to them:

```java
RegistryHelperLoader.INSTANCE.registerItem("my_item", () -> new Item(...));
FluidRegistryHelper.INSTANCE.registerFluid("my_fluid", properties);
```

In practice **don't call these directly** — create your own `MyModItems`, `MyModBlocks`, etc. classes following the same pattern as MadnessCore's `ModItems`/`ModBlocks` (see [[Basic Content](https://claude.ai/chat/Registry-Basic-Content)](Registry-Basic-Content)). It keeps your content catalog readable and organized.

## IDs and Resource Locations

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

Next: [[Basic Content](https://claude.ai/chat/Registry-Basic-Content)](Registry-Basic-Content) — Items, Blocks, Block Entities, Entities.