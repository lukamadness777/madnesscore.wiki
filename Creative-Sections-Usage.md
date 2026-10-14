# Creative Sections — Usage

The APIs use `ResourceLocation` IDs. The tab ID must be the registry ID of the creative tab; a section ID is an independent ID used to locate its appearance JSON.

## Assign items to a section

You can declare a section before assigning items, or let `assign` declare it on first use. Assignments are scoped to a tab, so the same item may belong to different sections in different tabs.

```java
import dev.lukamadness.madnesscore.common.api.sections.CreativeSectionApi;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.item.Items;

public final class ExampleCreativeContent {
    private static final ResourceLocation TAB =
            ResourceLocation.fromNamespaceAndPath("examplemod", "gadgets");
    private static final ResourceLocation TOOLS =
            ResourceLocation.fromNamespaceAndPath("examplemod", "tools");

    private ExampleCreativeContent() {}

    public static void registerSections() {
        CreativeSectionApi.register(TAB, TOOLS);
        CreativeSectionApi.assignAll(TAB, TOOLS, Items.APPLE, Items.BREAD);
    }
}
```

For an item that is not registered yet, use its registry ID directly:

```java
CreativeSectionApi.assign(
        TAB,
        TOOLS,
        ResourceLocation.fromNamespaceAndPath("examplemod", "wrench")
);
```

For several item suppliers, `assignAll(ResourceLocation, ResourceLocation, Collection<? extends Supplier<? extends ItemLike>>)` resolves their IDs. This accepts supplier values such as `RegistryHelper.registerItem` results; a NeoForge `DeferredRegister` can also pass `ITEMS.getEntries()` after all entries have been declared. The varargs overload accepts already-registered `ItemLike` values, as shown above. Both bulk overloads resolve every ID before making assignments, so an invalid entry fails the call without partially assigning that collection.

For example, if these fields are the `Supplier<Item>` values returned by `RegistryHelper.registerItem`, pass them as a collection:

```java
CreativeSectionApi.assignAll(TAB, TOOLS, List.of(ModItems.WRENCH, ModItems.GADGET));
```

If an item is assigned to a different section in the same tab, the latest assignment wins and MadnessCore logs a warning. There is one section per item per tab.

## Define the banner appearance

Create `src/main/resources/assets/examplemod/madnesscore/sections/tools.json` for the ID `examplemod:tools`:

```json
{
  "priority": 10,
  "title": {
    "text": { "translate": "itemGroup.examplemod.tools" },
    "background": "#AA202020",
    "color": "#FFFFFF",
    "secondary_color": "#B0D8FF"
  },
  "sprite": "examplemod:section/tools_banner",
  "only_animate_on_hover": false
}
```

The JSON fields are optional. `priority` defaults to `0`; lower values come first. `title.text` is a Minecraft text component; without it, the title uses `madnesscore.section.<namespace>.<path>` (slashes in the path become dots). The default colors are background `#AA000000`, primary `#FFFFFFFF`, and secondary `#FFAAAAAA`. `sprite` defaults to MadnessCore's `madnesscore:section/default_banner` sprite. `only_animate_on_hover` defaults to `false`. Colors accept `#RRGGBB` or `#AARRGGBB`, with or without `#`.

Higher-priority resource packs can override the same section JSON ID. An invalid JSON definition is logged and skipped; an assigned section then renders with the default appearance. A section with no assigned items does not render a banner.

## Use sections with a bundled sub-category

A bundled sub-category has its own section scope. Its bundle ID must match the ID declared on that `BundledTab`:

```java
ResourceLocation bundleId = ResourceLocation.fromNamespaceAndPath("examplemod", "tools");
ResourceLocation bundleScope = CreativeSectionApi.subTab(TAB, bundleId);
CreativeSectionApi.assignAll(bundleScope, TOOLS, Items.APPLE, Items.BREAD);
```

For how to declare and populate the bundled tab itself, see [Bundled Tabs — Overview](Bundled-Tabs-Overview). Sections do not create a sub-category.

## Configure creative-tab options

Enable a search bar by the creative tab's registry ID. The flag is off by default and applies only to category tabs, not the vanilla search tab, inventory tab, or hotbar tabs.

```java
import dev.lukamadness.madnesscore.common.api.tabs.CreativeTabOptionsApi;
import net.minecraft.resources.ResourceLocation;

ResourceLocation tabId = ResourceLocation.fromNamespaceAndPath("examplemod", "gadgets");
CreativeTabOptionsApi.searchBar(tabId, true);
```

For NeoForge, call this before the creative tab is registered so its builder can receive `withSearchBar()`. Prefer declaring it while registering the tab or in your mod constructor. On Fabric, MadnessCore always uses its own search bar. If a tab has bundled tabs, declare that before tab registration too:

```java
CreativeTabOptionsApi.bundledTabs(tabId);
```

That declaration prevents NeoForge from adding its native search bar, which cannot restore the bundled-tab view; the MadnessCore search bar is used on both loaders instead. `bundledTabs` does not register a bundled group; see [Bundled Tabs — Overview](Bundled-Tabs-Overview).

The custom search bar matches the item's tooltip lines, case-insensitively and without formatting. It does not search item IDs or tags. NeoForge's native bar (for a tab without bundled tabs) also supports `namespace:path` item-ID queries and `#tag` queries. Searching displays a flat list without section banners.

## Read declarations

```java
ResourceLocation section = CreativeSectionApi.sectionOf(tabId, itemId); // null when unassigned
boolean hasItems = CreativeSectionApi.hasSections(tabId);
var itemToSection = CreativeSectionApi.assignmentsOf(tabId); // read-only map
var declaredSections = CreativeSectionApi.sectionsOf(tabId); // read-only set

boolean hasSearch = CreativeTabOptionsApi.hasSearchBar(tabId);
boolean hasBundles = CreativeTabOptionsApi.hasBundledTabs(tabId);
boolean useNativeSearch = CreativeTabOptionsApi.usesNativeSearchBar(tabId); // loader decision used by NeoForge
```

`sectionsOf` includes sections declared by `register` or implicitly by `assign`; it does not mean the section has items or has a valid appearance JSON. `hasSections` means at least one item assignment exists, not that an assigned item is currently visible in the tab.

## Limits

- There is no removal API for assignments, section declarations, or tab-option flags; registrations are process-global.
- The APIs store IDs and do not validate that a tab, section JSON, or item ID exists when the ID-based methods are called.
- Each item can be assigned to only one section within a given tab scope; last assignment wins.
- Section appearance and visual effects are client-side and are not synchronized by MadnessCore from the server.
- Section banners are only applied to category-tab item lists; searching temporarily hides the section layout.
- Search-bar behavior differs by loader as described above. Calling `searchBar` too late on NeoForge may prevent the native tab builder option from being set; MadnessCore falls back to its own bar if it detects no native bar.
- `CreativeTabOptionsApi.usesNativeSearchBar` is a loader decision helper used by NeoForge registration; it has no effect on Fabric.