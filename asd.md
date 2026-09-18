## Multiloader Registry
 
This page explains how to register content in a mod built on top of MadnessCore, without needing to know the internal differences between Fabric and NeoForge. Each section answers "I want to register X" with the exact code to write.
 
You should be able to build your entire addon's content catalog (blocks, items, fluids, entities, and more) using only what's on this page — you should never need to open MadnessCore's own `fabric`/`neoforge` source to figure out how to register something it already supports.
 
### How it's organized internally
 
MadnessCore splits every Minecraft registry into three pieces:
 
1. **The common interface** (`RegistryHelper` for most types, `FluidRegistryHelper` for fluids) — lives in `common`, defines **what** can be registered.
2. **The per-loader implementation** (`FabricRegistryHelper` / `NeoForgeRegistryHelper`, and their fluid equivalents) — lives in `fabric`/`neoforge`, resolves **how** it's registered on each loader.
3. **Your catalog class** (`ModItems`, `ModBlocks`, ... — the same pattern you'll use for your own content) — lives in `common`, and is where you write your actual content. It never imports anything from `fabric` or `neoforge`.
As an addon/mod developer building on MadnessCore, **you only ever touch point 3.** You never need to open `FabricRegistryHelper` or `NeoForgeRegistryHelper` unless MadnessCore doesn't yet expose the content type you need (see "What this API does NOT cover" at the end of this page).