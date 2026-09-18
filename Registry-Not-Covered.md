[Home](Home) › Multiloader Registry › **What's Not Covered**

# What the Registry API Does NOT Cover

Quick-reference summary — see the linked pages for the full explanation of each row.

| Not covered | Why | What to do |
|---|---|---|
| Auto-registering a `BlockItem` when you register a `Block` | Deliberate — not every block has an item (see [Basic Content](Registry-Basic-Content)) | Register it explicitly yourself |
| Custom Attribute, MobEffect/Potion, Particle, Villager Profession/PoiType | No use case in MadnessCore today | Replicate `RegistryHelper`'s pattern in your addon (standard code registration, no real Fabric/NeoForge difference) — see [Other Registries](Registry-Other-Registries) |
| Enchantment, Damage Type, Biome/Feature/Structure/worldgen | Dynamic datapack registries, not code registries — a fundamentally different mechanism | Datapack + your own `RegistrySetBuilder`; not MadnessCore's responsibility |
| Default attributes and renderer for `EntityType` | Loader-specific, no abstraction today | Register directly against each loader's API (`EntityAttributeCreationEvent`/`FabricDefaultAttributeRegistry`, `EntityRenderersEvent`/`EntityRendererRegistry`) |
| Tags, loot tables, `sounds.json`, blockstates/models | No content type has datagen for these in MadnessCore today | Write them by hand as datapack/resourcepack content, or build your own datagen provider — see [Datagen & Client-Side](Registry-Datagen-And-Client-Side) |
| Custom feature flag set on `MenuType` | Fixed internally to `FeatureFlags.VANILLA_SET` | If you need it, register the `MenuType` directly against the loader (real gap, low impact) |

---

[← Back to Home](Home)
