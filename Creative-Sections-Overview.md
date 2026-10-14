# Creative Sections — Overview

MadnessCore's Creative Sections APIs add visual sections inside creative tabs and configure selected tab options. `CreativeSectionApi` assigns items to a section for a tab; `CreativeTabOptionsApi` configures the tab's search bar and declares tabs that use bundled tabs.

> Creative sections and tab options are declared through common code and are safe to call on a dedicated server, but their visible effects are client-side. There is no server-to-client sync for these declarations: clients need the addon that registers them.

## Different from Bundled Tabs

A section is a banner grouping items within a tab's item list; a bundled tab is a separate selectable sub-category. For bundled-tab behavior, see [Bundled Tabs — Overview](Bundled-Tabs-Overview).

## APIs at a glance

| API | Main methods | Purpose |
|---|---|---|
| `common.api.sections.CreativeSectionApi` | `register`, `assign`, `assignAll`, `subTab`, and read methods | Declare section IDs and map item IDs to sections for a creative-tab scope. |
| `common.api.tabs.CreativeTabOptionsApi` | `searchBar`, `bundledTabs`, and read methods | Enable a tab search bar and mark a tab as using bundled tabs. |

## Section appearance and rendering

The API stores membership by `(tabId, itemId)`; it does not define the banner's appearance. A resource pack provides optional JSON at `assets/<namespace>/madnesscore/sections/<path>.json`, where `<namespace>:<path>` is the section ID. The client loads these files during resource reload. A missing or invalid definition falls back to the default appearance when an assigned section is rendered; a declared section with no assigned items has no banner.

On the client, items in a category tab are grouped by section priority (ascending), then section ID; unassigned items follow the grouped items. While searching, the layout is shown as a flat item list without section banners. Non-category tabs and the vanilla search tab are not processed as section layouts.

## Side behavior

- `CreativeSectionApi` and `CreativeTabOptionsApi` contain no client classes and can be called from common initialization on either loader, including dedicated servers.
- Assignment declarations and tab-option flags are local static state. The visual section layout, resource-pack appearance, and search UI are applied by client code.
- `CreativeSectionApi.sectionOf`, `assignmentsOf`, `sectionsOf`, and `hasSections` expose declaration state; the section appearance definitions themselves are loaded on the client from resource packs.
- The creative search implementation is client-side. On Fabric it is MadnessCore's own search bar. On NeoForge, a tab without bundled tabs uses the native search bar when declared in time; tabs with bundled tabs use MadnessCore's own bar for consistent behavior.

See [Usage](Creative-Sections-Usage) for code and the JSON format.