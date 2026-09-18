[Home](Home) › Bundled Tabs API › **Overview**

# Bundled Tabs API — Overview

A **Bundled Tab** is a visual sub-category inside a `CreativeModeTab`: a strip of selectable icons on the left side of the tab that filters which items are shown. It doesn't register any new `Item`/`Block` — it only groups references to items that **already exist** (yours or any other mod's) inside a `CreativeModeTab` that's already registered.

It's 100% client-side: no server code is needed, and there's no difference between Fabric and NeoForge — the whole API lives in `common` with zero per-loader implementation, because the integration mechanism is Mixin on top of vanilla classes (`CreativeModeInventoryScreen`, `CreativeModeTab`), which behaves identically on both loaders.

## Core concepts

- **`BundledTabsAPI`** — the single entry point. `registerGroup(tab)` creates (or reuses) the bundled-tab group for a `CreativeModeTab`; `addTab(tab, bundledTab)` adds a tab to that group.
- **`BundledTabGroup`** — the bundled tabs belonging to one specific `CreativeModeTab`, plus the texture for the UI strip.
- **`BundledTab`** — an individual tab: title, icon, and the list of items it shows.

| Class | Responsibility |
|---|---|
| `BundledTab` | An individual tab: tooltip, icon, list of items to show (populated lazily, once), selection state. |
| `BundledTabGroup` | The bundled tabs that belong to one vanilla `CreativeModeTab`, plus the UI strip texture. |
| `BundledTabsAPI` | The public registry/entry point for creating groups and adding tabs. |
| `BundledTabSelector` | All the UI logic — widgets, scrolling, syncing which items are shown. You never touch this directly. |

---

Next: [Usage](Bundled-Tabs-Usage).
