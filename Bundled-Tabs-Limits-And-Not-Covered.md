[Home](Home) › Bundled Tabs API › **Limits & Not Covered**

# Known API Limits (Not Implemented Today)

- **No `removeTab` and no reordering** — once added, a `BundledTab` stays fixed in the order `addTab` was called. If you need a specific order between tabs from different mods, you have to coordinate init order yourself (there's no "insert before X" or "after Y").
- **No way to edit a `BundledTab` that's already built** — neither yours nor another mod's. You can only add new tabs to an existing group.
- **No datapack/JSON support** — a bundled tab can only be defined in Java code, never via resourcepack or datapack.
- **No nesting** — a `BundledTabGroup` is a flat list; there's no such thing as a bundled tab inside a bundled tab.

None of these are on a roadmap — they're the real limits of the API as it stands today. If your use case runs into one of them, the alternative is to build your own independent strip instead of extending `BundledTabsAPI`.

## What you never need to do yourself

- **No mixins to write** — MadnessCore's `MixinCreativeModeInventoryScreen`/`MixinCreativeModeTabBundledItems` already cover the integration with the creative screen and with the search tab for **any** `CreativeModeTab` that has a registered group, whether it's yours or not.
- **No per-loader code** — the whole API lives in `common`, with no Fabric/NeoForge-specific implementation at all.
- **No need to worry about mods that replace the creative inventory screen non-standardly** (e.g. `VanillaBackport`) — MadnessCore already has a compat point (`VanillaBackportBundledTabCompat`) that detects those cases by registry id, without depending on that mod's jar.

---

[← Back to Home](Home)
