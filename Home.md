# MadnessCore Wiki

Welcome to the MadnessCore wiki. MadnessCore is a multiloader (Fabric + NeoForge) mod library — this wiki documents its public APIs so you can build your own mod/addon on top of it without needing to read its internal source.

## Sections

### Multiloader Registry

Everything about registering content (items, blocks, fluids, entities, and more) in a way that works on both Fabric and NeoForge, without you needing to know the differences between the two loaders.

- **[[Overview](https://claude.ai/chat/Registry-Overview)](Registry-Overview)** — how the Registry API is organized, core concepts (`Supplier<T>`, `RegistryHelperLoader`), IDs and namespaces.
- **[[Basic Content](https://claude.ai/chat/Registry-Basic-Content)](Registry-Basic-Content)** — Items, Blocks, Block Entities, Entities.
- **[[Fluids](https://claude.ai/chat/Registry-Fluids)](Registry-Fluids)** — the full fluid registration flow, and advanced `FluidType`/`SimpleFlowingFluid` control.
- **[[Other Registries](https://claude.ai/chat/Registry-Other-Registries)](Registry-Other-Registries)** — Menus, Creative Tabs, Recipes, World Generation, Sounds, Attributes, POIs/Villagers, Tags, and content types MadnessCore doesn't register yet (Mob Effects, Enchantments, Particles...).
- **[[Datagen & Client-Side](https://claude.ai/chat/Registry-Datagen-And-Client-Side)](Registry-Datagen-And-Client-Side)** — reusable datagen providers, and how purely visual registration (item colors, renderers, screens) is handled outside `RegistryHelper`.
- **[[Bootstrap & Load Order](https://claude.ai/chat/Registry-Bootstrap-And-Load-Order)](Registry-Bootstrap-And-Load-Order)** — how and when your catalog classes actually register their content, and the one asymmetry between Fabric and NeoForge you need to know about.
- **[[What's Not Covered](https://claude.ai/chat/Registry-Not-Covered)](Registry-Not-Covered)** — a quick-reference table of everything the Registry API deliberately doesn't abstract, and what to do instead.

More sections (Skills API, Slots API, ...) will be added here as they're documented.