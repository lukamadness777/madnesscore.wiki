# MadnessCore Wiki

Welcome to the MadnessCore wiki. MadnessCore is a multiloader (Fabric + NeoForge) mod library — this wiki documents its public APIs so you can build your own mod/addon on top of it without needing to read its internal source.

## Sections

### Multiloader Registry

Everything about registering content (items, blocks, fluids, entities, and more) in a way that works on both Fabric and NeoForge, without you needing to know the differences between the two loaders.

- **[Overview](Registry-Overview)** — how the Registry API is organized, core concepts (`Supplier<T>`, `RegistryHelperLoader`), IDs and namespaces.
- **[Basic Content](Registry-Basic-Content)** — Items, Blocks, Block Entities, Entities.
- **[Fluids](Registry-Fluids)** — the full fluid registration flow, and advanced `FluidType`/`SimpleFlowingFluid` control.
- **[Other Registries](Registry-Other-Registries)** — Menus, Creative Tabs, Recipes, World Generation, Sounds, Attributes, POIs/Villagers, Tags, and content types MadnessCore doesn't register yet (Mob Effects, Enchantments, Particles...).
- **[Datagen & Client-Side](Registry-Datagen-And-Client-Side)** — reusable datagen providers, and how purely visual registration (item colors, renderers, screens) is handled outside `RegistryHelper`.
- **[Bootstrap & Load Order](Registry-Bootstrap-And-Load-Order)** — how and when your catalog classes actually register their content, and the one asymmetry between Fabric and NeoForge you need to know about.
- **[What's Not Covered](Registry-Not-Covered)** — a quick-reference table of everything the Registry API deliberately doesn't abstract, and what to do instead.

### Entity Appearance

Query and apply server-side skin, hair, and eye colors through providers, including adapters for other mods' appearance systems.

- **[Overview](Entity-Appearance-Overview)** — core types, built-in providers, priority, and side behavior.
- **[Usage](Entity-Appearance-Usage)** — lookup, application, and a complete provider example.

### Dynamic Dimensions

Create and remove runtime dimensions through one server-side API shared by Fabric and NeoForge.

- **[Overview](Dynamic-Dimensions-Overview)** — API surface, lifecycle, and loader behavior.
- **[Usage](Dynamic-Dimensions-Usage)** — create/retrieve levels, queue removal, and inspect pending keys.
- **[Limits](Dynamic-Dimensions-Limits)** — persistence, registry constraints, removal behavior, and loader differences.

### Creative Sections

Add banner sections to creative-tab item lists and configure per-tab options such as the search bar. For selectable sub-categories, see [Bundled Tabs — Overview](Bundled-Tabs-Overview); bundled tabs and sections are separate features.

- **[Overview](Creative-Sections-Overview)** — APIs, sides, behavior, and limits.
- **[Usage](Creative-Sections-Usage)** — assignments, appearance JSON, tab options, and read methods.

### Bundled Tabs API

A client-only, 100%-`common` system for adding sub-category strips (bundled tabs) inside a `CreativeModeTab`, yours or another mod's — no server code, no per-loader implementation.

- **[Overview](Bundled-Tabs-Overview)** — what a bundled tab is, core concepts (`BundledTabsAPI`, `BundledTabGroup`, `BundledTab`).
- **[Usage](Bundled-Tabs-Usage)** — adding a tab to your own creative tab, adding one to another mod's tab, the `displayItems` output parameter, and the "computed once per client session" caveat.
- **[Customization](Bundled-Tabs-Customization)** — using your own texture for the tab strip.
- **[Limits & Not Covered](Bundled-Tabs-Limits-And-Not-Covered)** — known API limits (no remove/reorder, no datapack support, no nesting) and what you never need to do yourself.

### Dynamic Tab Buttons

A `common`-only system for adding your own dynamic button next to the inventory screen (same area as the Bundled Tabs strip) — the button appears only while some condition of yours is true, and opens whatever you want on click.

- **[Overview](Dynamic-Tab-Buttons-Overview)** — what it's for, core pieces (`DynamicTabButtonSource`, `DynamicTabButtonManager`).
- **[Usage](Dynamic-Tab-Buttons-Usage)** — implementing a source step by step, using Beyond the Sea's ODM inventory button as a real, working example.
- **[Known Issues & Limits](Dynamic-Tab-Buttons-Known-Issues)** — read this before relying on per-instance icons or an "active" state: there are real, documented gaps here.

### Identity API

Identity data combines a Species, an optional Bloodline, and an optional Family. Definitions are registered in Java; player identity state is server-side.

- **[Overview](Identity-Overview)** — core identity model, server-side access and mutation, and change notifications.
- **[Species](Identity-Species)** — registering Species definitions, weights, and lookup methods.
- **[Bloodlines & Families](Identity-Bloodlines-And-Families)** — compatibility rules, registration, lookup, and assignment.
- **[Name Visibility](Identity-Name-Visibility)** — let equipped items hide a living entity's vanilla name label.

### Damage And Player Events

Observe landed damage, modify or cancel incoming hits on the server, and listen for real player deaths and post-death respawns.

- **[Overview](Damage-And-Player-Events-Overview)** — event timing, side behavior, and API limits.
- **[Usage](Damage-And-Player-Events-Usage)** — registration and complete listener examples.

### Client Config

Integrate client configuration pages and options into the MadnessCore options screen through `ConfigEntryPoint`.

- **[Overview](Client-Config-Overview)** — scope, lifecycle, and client-only limits.
- **[Usage](Client-Config-Usage)** — a complete Fabric entry point example with a bound option.
### Equipment Queries

Query vanilla and MadnessCore equipment on a `LivingEntity` through `EquippedItems`.

- **[Equipment Queries](Equipment-Queries)** — source selection, slot filtering, item matching, and side behavior.
### Slot System

A multiloader (Fabric + NeoForge) system for giving any `LivingEntity` extra equipment slots, defined entirely by datapack and synced automatically between server and client — 100% identical API on both loaders.

- **[Overview](Slot-System-Overview)** — what a slot is, core concepts (`SlotGroup`, `SlotType`, `SlotReference`, `SlotInventory`, `SlotComponent`).
- **[Creating Slots](Slot-System-Creating-Slots)** — defining groups/slots and entity assignments via datapack JSON, and the vanilla-armor "mirror" mechanism.
- **[Accessing Slots](Slot-System-Accessing-Slots)** — reading, inserting, removing, and iterating slot contents from your own code.
- **[Properties & Restrictions](Slot-System-Properties-Restrictions)** — predicates, tag-based validation, dynamic slot size via attributes, attribute modifiers, and `Slottable`.
- **[Client / Server](Slot-System-Client-Server)** — what runs on each side, when sync happens automatically, and rendering equipped items.
- **[Networking](Slot-System-Networking)** — the real payloads involved and what's already abstracted for you.
- **[Fabric / NeoForge](Slot-System-Fabric-NeoForge)** — confirms the public API is identical on both loaders, and what's different only internally.
- **[Examples](Slot-System-Examples)** — five real, working code examples.
- **[Known Limitations](Slot-System-Known-Limitations)** — read this before assuming slots can be created/removed at runtime, or relying on per-slot sync.

More sections (Skills API, ...) will be added here as they're documented.
