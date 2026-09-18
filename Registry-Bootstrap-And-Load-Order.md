[Home](Home) › Multiloader Registry › **Bootstrap & Load Order**

# Bootstrap and Load Order — Important Note

The `public static final Supplier<T> X = register(...)` fields in your catalog class (`MyAddonItems`, etc.) **register when the JVM loads the class**, not when you call your `init()` method. `init()` is usually empty — its only job is to force the class to load in an explicit order, by calling it from your mod's bootstrap:

```java
public static void init() {
    MyAddonBlocks.init();  // must go first if your items do BlockItem(MyAddonBlocks.X.get(), ...)
    MyAddonItems.init();
    MyAddonBlockEntities.init();
    // ...
}
```

**Be aware of the asymmetry between loaders:**

- On **Fabric**, registration is immediate (`Registry.register` runs the moment the class loads) — load order = real insertion order.
- On **NeoForge**, real registration happens later, during `RegisterEvent` — so `init()` order almost never causes registration bugs by itself.

But if your code calls `.get()` on a `Supplier` *during* the static initialization of another class (not inside a lambda), on NeoForge it can return `null` because that entry's `RegisterEvent` hasn't fired yet.

> **Simple rule:** never call `.get()` outside a `Supplier`/lambda until the mod's bootstrap has finished.

---

Next: [What's Not Covered](Registry-Not-Covered).
