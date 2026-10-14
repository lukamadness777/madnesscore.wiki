[Home](Home) › Multiloader Registry › **Fluids**

# Fluids

This is the longest flow because a fluid touches several registries at once, but MadnessCore already resolves everything that *can* be resolved in common code.

## 1. Define the visual properties

```java
ModFluidProperties MY_FLUID_PROPS = ModFluidProperties.of(
                RegistryHelper.id("myaddon", "block/my_fluid_still"),
                RegistryHelper.id("myaddon", "block/my_fluid_flow"))
        .tintColor(0xFF3388CC)
        .luminosity(4)
        .density(1200)
        .viscosity(1500);
```

## 2. Register it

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

If you don't need a bucket, use `registerFluidNoBucket(String id, ModFluidProperties properties)`. To register without a bucket under another namespace, use `registerFluid(namespace, id, properties, false)`.

## 3. Textures and assets

Place your textures at `assets/myaddon/textures/block/my_fluid_still.png` and `my_fluid_flow.png` (16 frames is typical for flow animation, same as any vanilla fluid). **You don't need** any blockstate or block model for the `LiquidBlock` — Minecraft renders fluids in code, not via a JSON model, on both loaders.

## 4. What you *don't* need to do yourself

- You don't register the `FluidType` (NeoForge) — `registerFluid` does this internally.
- You don't register the render handler (Fabric) or the client extensions (NeoForge) — MadnessCore already listens for the relevant events on each loader using the `ModFluidProperties` you passed in step 1.
- You don't write any custom `Source`/`Flowing` class unless your fluid needs genuinely non-standard flow behavior (see below).

## 5. Tags

Fluid tags (e.g. so tools or mob behavior recognize it) are your responsibility, as datapack content: `data/myaddon/tags/fluid/...json`, same as any other tag in the project (MadnessCore doesn't generate tags for any content type today — see [Other Registries](Registry-Other-Registries)).

## Fluid Types (advanced control)

If your fluid needs something `ModFluidProperties` doesn't expose today (e.g. `canHydrate`, `motionScale`, a custom sound beyond `fillSound`/`emptySound` on `SimpleFlowingFluid.Properties`, or non-standard flow behavior), you have two options:

- `ModFluidProperties` is `final`, so it cannot be extended. The extensible class is `SimpleFlowingFluid` (abstract); extend it if you need behavior beyond the supplied properties.
- **Extend `SimpleFlowingFluid`** directly (instead of using it as-is) if you need to override a `FlowingFluid` method that `Properties` doesn't cover — the class is designed for this, see its overridable `protected` methods.

You don't need to touch `FabricFluidRegistryHelper`/`NeoForgeFluidRegistryHelper` for this: they still handle registration, you're only changing *what* gets registered.

---

Next: [Other Registries](Registry-Other-Registries).
